---
name: delegate
description: How a session hands one task to a worker with just delegate, then accepts, fixes or drops the branch. Use when WORKER is grok, claude, opencode, kimi or agy and the session manages instead of writing the product code.
---

# Delegate

`WORKER` unset, `off`, or naming a worker that is not installed (the default on
a new machine): no delegation, do the work yourself. With `WORKER` set to
`grok`, `claude`, `opencode`, `kimi` or `agy`, this session is the manager.

1. Write no product code. One task at a time.
2. `just delegate "<task>"`. The worker runs on `delegate/<date>-<slug>`, in
   this folder, and commits with `just save`. A line `Title: ...` in the task
   is the slug; the same slug on the same day becomes `…-2`, then `…-3`. The
   recipe prints the worker's report (at most 15 lines), the commits, whether
   the tree is clean, and the exit. The log stays outside the repo.
   The preamble tells the worker: long test and walk output goes to a file and
   only its summary is read; no `python3 -c` or `node -e` (a recipe or a test
   file instead); no file the task does not ask for; the narrowest test while
   working and the full suite once at the end; wait on a long command, never
   poll its log; what to use instead of refused commands (`--no-verify`,
   `git checkout --`, `rm -rf`, `env VAR=`, `cd … && bash`); when it started
   and its limits (`DELEGATE_TIMEOUT`, and `DELEGATE_IDLE` when on); no
   sub-agents or parallel tasks; close what it opens (a `trap` shuts the
   simulator, emulator, browser or app it booted unless it was already running;
   a load helper such as `yes` or `stress` is stopped by its PID in the same
   command).
   In a fleet lane (a linked worktree) the main checkout's `graphify-out/` is
   copied in and kept out of commits, and the worker uses `graphify query`
   only when a map is there.
   In a `layout = "forks"` shell: `just delegate <fork-name> "<task>"`, after
   you read and acknowledge that fork's upstream rules. The worker runs only in
   `repos/<fork-name>/`, gets the root and nearer rule text, uses the
   upstream's toolchain, commits with git and never pushes or posts. A changed
   rules digest stops the job before a branch is created.
   In a `layout = "group"` shell: `just delegate <project-name> "<task>"`, in
   that project's `repos/<name>/`. Locks are per working tree: two projects
   run at once, a second job in one project folder is refused, and each fleet
   worktree holds its own lock.
   The task includes `docs/rules/<name>.md` (the stub reads as "none written
   yet"), and the worker is told the shell's AGENTS.md is the desk's and to
   follow its repository's own AGENTS.md: its session protocol, `just save`,
   `just publish` and `brain/` are not the worker's, it commits with
   `git commit`, and a recipe the shell's rules name may not exist in the
   repository, so it searches with `rg -n`. Every adapter lets the worker read
   only its repository, its own specs, ADRs, notes and rules, the shell's shared
   rules and shared skills; other projects, secrets, stack/account notes and
   credential paths are denied. Writes are limited to `repos/<name>/`. A group
   fork also carries the acknowledged upstream rules, and a changed digest stops
   the job. Its acknowledgement state lives in that project's `brain/<name>/`.
   Before a branch is created, the recipe refuses under 60 GB free on the
   work-tree volume (`DELEGATE_DISK_FLOOR_GB`; 0 turns it off); a drop below
   the floor during a run puts one warning in the log and the worker goes on.
   At most three cargo builds run at once, the workers' and the fleet gates'
   together (`DELEGATE_BUILD_CAP`): a build past the cap waits and says so. A
   worker that is not Claude and whose shell finds another `cargo` first holds
   a slot for its whole job, and only such a job is refused at the cap.
   `DELEGATE_WAIT=1` waits and retries instead of refusing.
   Lines the report may end with: `cost: $<sum> on <model>, <n> steps`
   (opencode); `left listening: <pid> <command> <port>`, a server the worker
   left, named and not killed (it holds a port the next walk needs);
   `stopped opencode service <pid> this run started`, or
   `left opencode service <pid> running, it was there before`. Nothing is
   stopped by name.
   A walk recipe in `stack.just` runs under `just _walk-lock <command>`: one
   walk at a time on the machine, and its servers closed when it ends.
   A red walk that passes alone is load: re-run it alone before calling it a bug.
3. Read that. Then `just delegate-accept`; or another `just delegate` with the
   fix and `DELEGATE_BASE` set to the delegate branch (the same branch: a new
   one would drop the first round's commits); or `just delegate-drop`, which
   asks once (`--yes` or `DELEGATE_YES=1` with no terminal). With
   `DELEGATE_BASE` unset, a job on a `delegate/*` branch not accepted yet is
   refused before a worker starts: accept it first, or check out the default
   branch (n-58df00).
   Never fast-forward a delegate branch by hand: `just delegate-accept` signs
   the worker's commits before the base moves, also when run from the delegate
   branch itself. When a hand merge cannot be avoided, re-sign first:
   `git rebase -S -f main` on the delegate branch, then
   `git merge --ff-only <branch>` on main.
4. `just publish` and a release stay here. They are not the worker's.
5. Two failed tries at one job (for opencode: past the ladder's last model):
   stop and tell the maintainer. Do not do the job yourself instead.
6. A spec still goes to the maintainer for a yes. A draft of one may be delegated.

`.claude/settings.json` is the project's own file. When `WORKER` is `grok`,
`claude`, `opencode` or `kimi`, a new project and `just template-update` add
allow rules for `just delegate`, `just delegate-status`, `just delegate-accept`
and `just delegate-drop`; a rule the project wrote stays. Do not add them by
hand. With `WORKER` unset or `off`, nothing is added.

## Queue

Related small jobs are one task text: one round, one report. Independent jobs
in one project go back to back: hand the next one when the report comes,
without making the owner wait. In parallel only across projects, or in
separate worktrees of one repository started with `DELEGATE_BASE`; one
delegate job per working tree (spec 034). A script that chains these jobs
must print the failure word its watcher matches. A line that says FAILED is
missed by a watcher that looks for DESK FAIL.

`just delegate-status`: whether a job of this project is running, the last
report, the last opencode run's model and cost, and the open `delegate/*`
branches. `DELEGATE_TIMEOUT` is minutes for one job (180 if unset).
`DELEGATE_BASE` is a long-lived branch to start from instead of the default:
the branch records it, accept fast-forwards onto it, drop returns to it. On a
`delegate/*` branch not accepted yet, set it to that same branch for a fix
round; unset or another branch, `just delegate` refuses in one line naming the
branch and the ways out. A base recorded as the branch itself is ignored and
accept moves the default instead; with no default branch, accept refuses
(n-466fdf).

Accept moves the base where it is checked out and never switches a worktree
on main onto the lane. Fast-forward mode uses `git branch -d`, never `-D`.
A branch checked out in another worktree stays, with a note.
`just branches-clean`, also run by `just session-end`, deletes merged
`delegate/*` and `lane/*` branches except one checked out in a worktree or the
branch or recorded base of a live job (a fresh base at the default tip looks
merged but is in use). `just delegate-accept` lists the files the branch adds
that the task text does not name, and refuses, before signing or moving the
base, when one is a new top-level file; other unnamed additions may be
accepted.

Before changing anything, accept checks the lock PID. If alive, it stops with
`refuses: a job is running`. Never remove or bypass a live job's
`reference-transaction` hook. Only after confirming no job is running may
accept use empty hooks and clear a dead job's stale `core.hooksPath` so it
cannot block a multi-commit fast-forward. Accept rolls back a failed
fast-forward. If the tree is dirty after a successful one, accept reports
the changes and stops without resetting them.

Some repositories take one commit per change on main: for them accept
squashes. The mode is `DELEGATE_ACCEPT=squash|ff` (the desk sets it; a person
does not type it), else `accept = "squash"` in the repository's own
`.ai-backbone/project.toml`, else that key in the group shell's
`[repos.<name>]` table; the default is `ff`. A squash runs the same checks and
makes one commit on the base of the branch tip's tree, with the repository's
identity and a signature when `commit.gpgsign` is on. Its message is the
branch's subject (one commit) or the task title with the squashed subjects
below. It says `squashed N commits into <sha>`. If no worktree has the
branch checked out, `git update-ref -d` deletes it only if its tip still
matches the original branch tip. An unknown mode is refused before anything
moves.

`WORKER_MODEL` pins one model: passed through for `claude`, used on every
round instead of the ladder for `opencode`. `WORKER_LADDER` is that ladder,
comma-separated `opencode-go/<id>`; unset, it is
`opencode-go/deepseek-v4.1-flash,opencode-go/glm-5.3`. A branch's first try
uses the first model. A later round stays on that model when the previous
round finished or stopped at `DELEGATE_TIMEOUT`; only a round whose worker
failed moves the next round to the next model. Past the last, the job refuses.
`WORKER_BIN` names the binary; otherwise the name on `PATH`, then the worker's
usual install folder. grok runs in auto mode with web search and fetch off, and
its deny list names the shell wrappers `sh`, `bash`, `zsh`, `eval`, `xargs` and
`env`, and `just delegate-accept` and `just delegate-drop`. claude gets the
same deny list, and grok's allow list plus `Read`, `Edit` and `Write`, so
headless work includes `just self-test` and `just save`. Every opencode
command passes `--standalone`, including `opencode stats`: without it opencode
starts `serve --service` and resumes interrupted sessions.
`just delegate-status` warns when `opencode service status` (which takes no
`--standalone`) is not `stopped`.
A worker's own opencode call can still start one, so the delegate stops each
service that appeared during the run by its PID (TERM, then KILL) and leaves
the others; `just review-week` does the same. The run is called with
`OPENCODE_CONFIG` pointing at a file outside the project. That file turns
autoupdate off and gives the worker only shell, read, edit and write. It
denies push, merge, rebase, checkout, switch, reset, branch deletion, tag,
publish, ship, deploy, release, undo, gh, curl, ssh and rm, the wrappers
`sh`, `bash`, `zsh`, `eval`, `xargs` and `env`, web fetch, and paths outside
the project. `kimi` is called as `kimi -p … --output-format stream-json`,
and `-m` when `DELEGATE_MODEL` is set. It does not read `WORKER_MODEL` and
does not climb the ladder. kimi-code 2.4.0 has no per-run config file, and
`KIMI_CODE_HOME` would move the login, so the same deny list, plus `just carry`,
is a marked block in the user config, rewritten each run. A machine that is
not logged in stops with `kimi is not logged in: run kimi login` and leaves
no branch. The report is the last 15 lines of the assistant text in that
stream-json log.

`agy` is Antigravity CLI, found on `PATH` or at `~/.local/bin/agy`, with the
model `DELEGATE_MODEL` or `gemini-4-neon-high`. A headless run ends when a step
needs an approval it cannot ask for, so permissions are skipped and the deny
list does the refusing: explicit deny rules still apply (measured). The list is
a settings file outside the project, read for that run only and never saved:
the same commands as kimi's, and `read_file`, `write_file` and `edit_file` of
the secret folders by absolute path (a path rule covers everything under it;
`*` and `**` match nothing). `command(sh)` matches the word, not `shasum`. Web
search and subagents could not be denied by rule (measured); the preamble
forbids them. A machine not signed in stops with `agy is not signed in`. The sandbox is no boundary: in the first
trial (2026-11-20) it refused `.git/index.lock` and the worker ran that one
command outside it on its own, which skipped permissions approve. The deny
list is what holds; it refused `git push` and a read of `~/.ssh/config` there.

The job does not share the machine's sccache (n-301ae6). The worker starts
with `RUSTC_WRAPPER` and `SCCACHE_SERVER_UDS` unset and its own
`SCCACHE_SERVER_PORT`, whose server is stopped when the job ends, killed or
not: a server first started inside the sandbox keeps the sandbox's file rights
and fails later builds. A sandboxed job whose caller builds through sccache
uses the machine's server, started outside the sandbox; when the sandbox
cannot reach it, the job runs with `RUSTC_WRAPPER` empty and the report says
so (n-31cb42).

## The weekly review

`just delegate` records each round's worker on the branch, and
`just delegate-accept` writes one line per commit that reached the base (the
commit, the worker or workers, the branch) into `.git/ai-backbone/accepted`. A
branch started before that record existed takes the desk's `WORKER`.

`just review-week` (spec 042) reads that ledger. A commit it names is that
worker's; any other commit on `main` is the desk's model, claude. The reviewer
is the first name in `review.toml`'s `reviewers` that wrote none of the range,
from `docs/reviews/.last-review` (or the last 7 days) to `main`. `security`
sends the security lens to one reviewer and the other lenses to the next. A
security reviewer that wrote part of the range is refused, as is a list where
every name did; the refusal says who wrote what. `--dry-run` prints that table
and the choice, and calls nobody. Before any call, `_publish-scan review` and,
when it is installed, `gitleaks dir` over the lines the range adds look for a
secret; a hit ends the run with exit 1.

With `cadence = "weekly"` in `review.toml` (the default), `just session-start`
prints `Review: a weekly review is due … -> just review-week` once the commit
in `docs/reviews/.last-review` is over seven days old or no longer resolves,
and a first-review line when the file is missing. `per-release`, no
`review.toml`, or a fresh review print nothing.

Each lens is one read-only call. claude runs with `--tools Read,Grep,Glob`,
those three allowed and every write, shell and web tool denied, plus the secret
paths (flags read from `claude --help` on 2026-11-24). kimi runs as
`kimi -p … --output-format stream-json` under a block in its user config that
denies `Write`, `Edit`, `Bash`, `WebSearch`, `FetchURL` and the secret paths,
placed before the person's own rules. The file is put back when the review
ends; a block a killed review leaves carries the delegate's markers, so the
next delegate run replaces it. opencode runs with `OPENCODE_CONFIG` denying
edit, write and shell. glm is that opencode call with the project's GLM model:
`glm_model = "<provider>/<model>"` in `review.toml`, or `REVIEW_GLM_MODEL` for
one run. With neither, or a model whose name holds no `glm`, glm is refused
before anything is sent.
chatgpt runs `codex exec` (flags read from `codex --help` and `codex exec
--help` on codex-cli 0.172.0, 2026-11-28) with `--ephemeral
--ignore-user-config --ignore-rules`, `approval_policy="never"`, web search,
apps, plugins, hooks, computer and browser use off, and a permissions profile
of its own: the disk readable, nothing writable, and each secret path, written
`/**/<pattern>`, set to `none`. `-s` is not passed: it replaces the profile,
and the path denies with it. Codex's own sandbox, given those overrides,
refused a write in the repository, a read of `.env` and a DNS lookup (macOS;
its Linux sandbox was not measured). The answer is codex's last message
(`-o`), never a command's output. grok has no read-only review adapter and is
refused when chosen. `REVIEW_BYTES` is one call's
diff (120000 bytes; a larger range is split by top-level directory), and
`REVIEW_TIMEOUT` the minutes per call (20). The report goes to
`docs/reviews/<YYYY>-W<ww>-<reviewer>.md`, every finding unverified. Verify
each the way the audit skill does before it becomes a `just delegate` task;
`.last-review` moves to the reviewed tip only when every call finished.

## Crates

A grok worker's sandbox cannot download crates. Never vendor a crate, and
never patch crates-io with a path. If a download is refused, stop and say
which crate. `just delegate` runs `cargo fetch` outside the sandbox before
the worker starts, when the project has Rust (n-c4e0f1).

## One MCP server

`DELEGATE_MCP` is one name (letters, digits, `_`, `-`) and one http(s) url for
one run, for example `context7 https://mcp.example.com/mcp`. `just delegate`
writes it into `./.grok/config.toml` for the job and removes it when the job
ends, however it ends. The grok worker is trusted for that run only
(`--trust` on that command); trust is never saved (n-a5924b). `.grok/` is in
the template `.gitignore`.

## Pin bumps

The worker has no network. Before a task that bumps a pin, the desk installs
the package in the lane and writes the release notes into `target/`. The
worker reads that file. It does not run npm, gh or `just upstream`.

## What a worker cannot do

The deny list is command text and can be reworded. These hold another way:

- A merge, a rebase or a reset does not move the branch. The ref update is
  refused unless the new tip's first parent is the old tip.
- `DELEGATE_TIMEOUT` (minutes) and `DELEGATE_IDLE` (minutes) kill the worker's process group.
  The idle end fires only when the worktree has also been clean for that
  whole window. A quiet log with uncommitted changes keeps the job.
- opencode cannot read a path outside the project. kimi denies reads and
  writes of `~/.aws`, `~/.appstoreconnect`, `brain/03-stack` and `.env` by
  pattern. It has no blanket deny of every path outside the project.
- curl, ssh and gh are denied. A firewall for every outbound call is not this list.
- The task text has no zero-width character, bidi mark or HTML comment.

Grok's delegate run denies `Read` of the secret paths and the keystore
commands, `ssh-add`, and the agent socket, and denies `Write` and `Edit` of
`.grok/sandbox.toml`. It also denies `just delegate-accept` and
`just delegate-drop`, as do opencode and kimi. It writes a sandbox profile
`ai-backbone-delegate` (or `ai-backbone-delegate-job` when
`~/.grok/sandbox.toml` already has the first name) whose `deny` lists the
same paths. The profile is written to the project's `.grok/sandbox.toml`,
and only when the spliced content differs. The shared
`~/.grok/sandbox.toml` is not written: Grok's guide names both files, and
writing the shared one closes every session already running (seen
2026-11-07 23:28). `grok --help` (1.0.62) gives `--sandbox` a profile name,
not a file. A per-run profile file would not be read, so this is the file
the run uses (n-a6542a). The guide says a
non-empty `deny` is kernel-enforced. That enforcement was not opened on a
live file in this session. `Read(**/.env)` is the Read-deny form the same
guide and `grok --help` describe (measured 2026-11-12, grok 1.0.62): `**`
crosses `/`, and a leading `~/` in a Read pattern is literal text. The
profile sets `restrict_network = true`. The guide says that blocks child
network on Linux and is a no-op on macOS. A live socket was not opened
(n-5b9b58). When the job ends, the recipe compares that file's hash with the
hash from before the worker started, and says
`sandbox profile changed: .grok/sandbox.toml` if the worker changed it. After
every run, new files in `~/.grok/bin` fail the run: they would precede the
real tools on a later `PATH`. The same profile grants write access to
`~/.docker/buildx`, where `docker buildx` keeps its state, as the full path
(`read_write` does not expand `~`; n-9e0540), and to
`~/Library/Caches/org.swift.swiftpm` and
`~/Library/Developer/Xcode/DerivedData` as those directories' full paths,
so `xcodebuild` is not refused on the Swift package cache (exit 74) or on
DerivedData, which is the same kind of path outside the workspace
(n-3510d4). The worker still
cannot read `~/.ssh`. A worker never signs. When `commit.gpgsign` is on,
the job turns signing off in this worktree and marks the branch
`delegateUnsigned`. The worktree's own settings come back when the job ends.
Accept signs after the desk has read the work, with `rebase -S -f`: a plain
`rebase -S` on a branch already ahead of its base never calls the signer.
There is no `key::` signing key from the agent socket (n-afbc90). A failed
`rebase -S -f` is aborted: the mark and the branch stay, the base stays
where it was, and accept says `refuses: could not sign`. Every commit that
would move onto the base has to carry a signature first. The mark is
cleared only after the base has moved. opencode denies the
same commands after the shell allow, and
denies the same paths in its `read` object, each `**/` one also without
that prefix: opencode matches a pattern as a regex against the path relative
to the project, so `**/.env` alone let a `.env` at the root be read
(measured on opencode 2.4.1, n-14ec53). The list is review.py's
`SECRET_READS`, held equal by the self-test. The per-path `read` schema was
not in the checkout on 2026-10-31 (pin 2.1.2). Claude's denies are merged
into `.claude/settings.json` when `WORKER` is set. The command list is still
not a security boundary. opencode's rule above covers a path outside the project.

A run that pushed, moved the default branch (or the base, when one is set), or
changed the branch list prints `BREACH:` first and exits non-zero. Not a
breach: a fetch that moves a remote ref, someone else pushing a commit this
branch does not contain, or a branch another worktree of the repository has
checked out (a parallel lane making or dropping its own). A `lane/` name alone
does not skip the branch, and a branch the worker creates and leaves unchecked
out still is one. Do not accept a branch that breached.

The harness may stop a command after two hours (Claude Code's limit for a
background command), and the job with it. Start a longer job on its own:
`nohup just delegate "<task>" > <file outside the repo> 2>&1 &`, then
`just delegate-status` says when it is done and shows the report.
