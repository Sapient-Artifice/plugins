# mage-scheduler: real Windows support (fix plan)

> **Plan** (2026-12-18). An adversarial audit of this plugin's Windows
> posture ran from the mage-memory session (full findings recorded
> there; the dogfood rig's Windows push is the driver). Verdict: the
> syscall-level dual-pathing is genuinely clean — no unguarded
> fork/fcntl/pty/pwd/grp/AF_UNIX/killpg anywhere — but the Windows
> branches have NEVER executed on real Windows (the deleted
> 2026-03-31 spec achieved "coverage" by mocking `sys.platform`), and
> several behaviors are wrong in ways mocks cannot catch. This plan
> fixes all of them. Build order is the slice order; each slice is its
> own PR; nothing merges on mocked-platform evidence again — slice W5
> is the gate.

**Owner decision honored throughout:** plan first (this doc), then
build on review.

## Findings → slices

### Slice W1 — correctness anywhere (not Windows-specific; do first)

These bite on every OS and are prerequisites for trusting anything
later:

1. `run_command.py` runs tasks with **no `timeout`** and a bare
   `subprocess.run` — add a per-action `timeout_seconds` (default
   3600, overridable), kill + status `failed: timeout` on expiry.
2. Output capture uses `text=True` with **no encoding** — on Windows
   that decodes with the ANSI codepage: mojibake, or a
   `UnicodeDecodeError` AFTER the row was committed `running`. Fix:
   `encoding="utf-8", errors="replace"` (the backend spawn already
   does this; the task path must match), AND wrap the execution in
   try/except → status `failed` with the error text.
3. **Stuck-`running` rows are unrescuable**: reconcile only sweeps
   `scheduled`. Add a startup sweep: `running` rows older than their
   timeout (or from a previous process lifetime) → `failed: orphaned`.
4. Task commands share the 10-thread APScheduler pool with the beats —
   ten hung tasks starve recurring-check/dependency-check/reconcile.
   Split: beats on their own small executor; task commands on a
   bounded separate pool.

### Slice W2 — honest permissions (both OSes, worse on Windows)

5. `api.key` gets `chmod(0o600)` and LOGS "mode 0600" — on Windows
   chmod flips a read-only bit and sets no ACL; the log is false.
   Add `secure_private_file(path)` / `secure_private_dir(path)`:
   chmod on POSIX; on win32 `icacls <path> /inheritance:r /grant:r
   <user>:(F)` (subprocess; this plugin takes no ctypes security code —
   the heavyweight verified door lives in mage-memory and this is
   best-effort hardening, logged per-OS honestly).
6. `mage_scheduler.db` (every task's command line, cwd, env), the log,
   and the dashboard wrapper get NO permission handling on any OS —
   apply the same helpers: `~/.mage_scheduler` created 0700-equivalent,
   files 0600-equivalent.

### Slice W3 — scheduling and execution correctness on Windows

7. **Default timezone silently collapses to UTC** on Windows (the
   resolution chain needs `/etc/localtime` or a `.key`; Windows has
   neither) — "every day at 9am" fires at 9am UTC with no warning.
   Fix: depend on `tzlocal` (pure-python, exists for exactly this) as
   the win32 resolution step; if resolution STILL fails, refuse to
   default — creating a recurring task without an explicit `tz`
   returns a clear 400 naming the fix. A silent-UTC fallback is the
   one unacceptable outcome.
8. **The quote/rewrite round-trip is wrong in both directions**: the
   Windows quoter leaves `& | < > ^ %` live for `cmd.exe`, while the
   POSIX rewrite destroys intended shell operators (`shlex.quote('>')`
   makes it a literal). Decision: **stop rewriting commands entirely.**
   The command string is an opaque shell line (it runs under
   `shell=True` anyway); validation resolves and checks the FIRST
   token without ever re-emitting the line. Kills both bugs; documents
   that `%VAR%` expansion under cmd is the operator's semantics.
9. **cmd builtins are unschedulable** (`echo`, `type`, `copy`, … have
   no .exe so `shutil.which` fails) — on win32, a known-builtin first
   token passes validation (the shell runs it fine).
10. `os.access(X_OK)` is meaningless on Windows (always true for
    readable files) — skip that clause on win32; `which` + `PATHEXT`
    already did the real work.

### Slice W4 — survival and shutdown on Windows (the structural one)

11. **Nothing keeps the backend alive** on any OS, and on Windows the
    detach flags (`CREATE_NO_WINDOW | CREATE_NEW_PROCESS_GROUP`) do
    NOT break out of a parent Job object — and Mage's own Windows
    launcher wraps its children in a kill-on-close Job, so the
    MCP-spawned backend most likely DIES WITH MAGE, taking every
    recurring task with it, silently. Fix, two parts:
    - **Supervision**: a `scheduler install-service` command (and the
      seat installer calls it) registering the backend as a per-user
      Scheduled Task (`schtasks /create /sc onlogon`, restart on
      failure) — survival stops depending on detach-flag folklore.
      launchd/systemd variants later if wanted; Windows is the gap.
    - **Breakaway attempt**: add `CREATE_BREAKAWAY_FROM_JOB`, caught
      and dropped when the job forbids it (then supervision carries
      it). Fix the README drift (it documents `DETACHED_PROCESS`,
      the code uses different flags).
12. **`terminate_process` always hard-kills on Windows** (psutil
    `terminate()` is `TerminateProcess`), so shutdown hooks never run
    and the WAL is cut mid-flight on every restart. Fix portably:
    graceful stop = an authenticated shutdown route (`POST
    /api/admin/shutdown`, bearer-gated) that lets FastAPI/APScheduler
    close cleanly; escalation to kill after a grace window. (Console
    ctrl-event tricks are NOT trusted until proven on the real box —
    `CREATE_NO_WINDOW` and console sharing interact badly.)

### Slice W5 — the real-machine gate + honesty sweep

13. The full plugin test suite runs ON the lab Windows box — the win32
    branches execute for real; mocked-`sys.platform` tests remain as
    unit guards but no longer count as Windows evidence.
14. Live checks on the box, each scripted: a recurring task fires
    after logoff/logon (supervision proof); the backend survives Mage
    exit (job-object proof); a 9am local task fires at 9am local (tz
    proof); a task emitting unicode + cp1252-hostile bytes round-trips
    (encoding proof); restart leaves no stuck `running` rows.
15. UX honesty sweep: login page and README say `type
    %USERPROFILE%\.mage_scheduler\api.key` on Windows instead of
    `cat`; dashboard placeholders stop being `/usr/bin/echo`; the
    data-home stays `~/.mage_scheduler` (documented choice — move to
    `%LOCALAPPDATA%` only if sync/backup tooling bites).

## Cross-repo note (not this repo's work)

The dogfood rig registers actions with hardcoded POSIX venv paths
(`.venv/bin/python` in `schedule_import.py`); a Windows seat needs
`.venv/Scripts/python.exe`. That fix rides the seat-installer win32
branch in mage-memory (slice 2 of the windows-store-door sequencing),
not this plan. The scheduler's HTTP/auth layer needed no changes —
the audit found it fully OS-agnostic.

## Order and sizing

W1 and W2 are small, OS-independent, and land first (they also make
W5's live checks meaningful). W3 is behavior-visible (tz default,
validation semantics) — its PR calls out the two user-facing changes.
W4 is the structural slice and the only one needing design judgment at
review time (Scheduled Task shape; shutdown route auth). W5 is the
gate and produces the recorded evidence. Estimate: W1+W2 one PR each,
small; W3 one PR, medium; W4 one PR, medium; W5 is a checklist run on
the lab box, recorded in the final PR.
