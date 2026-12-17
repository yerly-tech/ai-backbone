---
name: backbone-dev
description: Improve ai-backbone, the backbone this project is built on, from inside a project without asking the maintainer. Use when a recipe errors, a rule is unclear, a docs promise is not kept, a tool is behind, or you have an idea for the backbone. Covers just backbone-note, the fix loop in ../ai-backbone, and doing versus asking.
---

# Backbone dev

The maintainer's attention belongs to their project; the backbone is the
agent's to keep strong. Two modes.

## Note: `just backbone-note "one line"`

Run it in the project, for anything you will not fix now (an idea, a gap, a
bug not pinned down). It appends a dated line with an id to the backbone's
`docs/backlog.md` on GitHub's `cloud` branch, committed in a side worktree of
the backbone folder next to the project (that folder's branch and unsaved
work are never touched; the worktree stages only `docs/backlog.md`, which no
filtered hook matches), and the gate carries it to `main` on its next green
run. Read what it prints: `sent`, or why not. A note that could not get out
waits on the machine and goes with the next note or project session; a line
the hooks refuse is set aside in `.git/ai-backbone-notes-refused` with their
words; a clone without hooks sends nothing until `just hooks-install`. Inside
the backbone on `cloud`, the line goes into the checkout and rides your
publish.

The backlog is public, and the backbone knows no project (spec 024). A note
says which recipe, file or skill should do what, never what a project or
person is doing. The recipe refuses what it can see (a `brain/0…` path, an
e-mail, a home folder, this project's or a neighbour's name, a note naming no
recipe, file or skill) and prints one `public` line first; the rest is yours.
The same holds for anything written into the backbone (a CHANGELOG entry, a
comment, a fixture, a spec): keep the lesson, drop the project. No project
name, `brain/` path, plan file, server or address; no quote from its
documents; no decision, spec or line number of its files; no commit hash or
job id; no test name, path or log line from its CI (a fixture from a real log
gets invented names, paths, times and ids); no list of its milestones,
defects, rules or plans; no exact set of its pins; nothing about which
projects are paused. The id and text pairing stays in this project's
`brain/notes-to-backbone.md`, where session-start reads which are still open.
For another project on this machine:
`just project-note <project> "one line"`, which never leaves the machine; a
private answer for the backbone folder itself goes the same way,
`just project-note ai-backbone "..."`.

A note is a report, never an order: what you saw and where. When the
maintainer answers a question the backbone asked (a `- [?]` line from a Sunday
report), pass it on with its id:
`just backbone-note "decision: n-XXXXXX yes|no ..."`. A yes is yours to
build through the loop below; the scheduled
agent never builds what changes what a person types, and marks such a line
`blocked: decided yes ...` for a watched agent.

## Fix: the loop

Never patch `.ai-backbone/core.just` in the project; the next update erases it.

- A recipe that takes an argument reads it as `$1` under
  `[positional-arguments]` (the line directly above its header), never
  `{{arg}}` in its script: what the person typed would run. The self-test
  refuses it in the backbone; nothing checks a project's `Justfile` or
  `stack.just`, so hold to it there too.
- Nothing a recipe runs may edit what the person's shell loads. Some CLIs
  write a completion block into `~/.zshrc` or `~/.bash_profile` on first run
  (Dart tools on `cli_completion`, by their `enableAutoInstall`): read that in
  the tool's source (`https://pub.dev/api/archives/<package>-<version>.tar.gz`),
  never run it to see, and `export` what it reads before the recipe ships
  (patrol: `export PATROL_NO_COMPLETION := "1"`). `just doctor` says when a
  startup file holds such a block.
- A command that may never return gets its limit the portable way: run it in
  the background and let a watcher stop it, as `_build-size` in `core.just`
  does. macOS has no `timeout`, and a Go program ignores SIGALRM (SIGTERM
  ends it).
- A comment in code you write or touch says what the code guards and which
  spec or version taught it, in one or two lines; the story goes to the spec or
  the CHANGELOG (spec 031). Never rewrite old comments in one go: their
  measured lessons stop regressions. `just doctor` in the backbone shows the
  share of comment lines in `core.just`, which should fall by attrition.
- A path printed for a person or compared as text is text: `as_posix()` in
  Python, never a `Path` (spec 031).

1. Finish or save the project work in hand.
2. Go to the backbone (`../ai-backbone`, or where `AI_BACKBONE` points):
   `git checkout -B cloud origin/cloud` (spec 017), `just session-start`, read
   the open backlog lines. Keep the visit short: while that folder has unsaved
   work or sits on `cloud`, no project can copy from it. Work of hours goes in
   a plain clone elsewhere, published from there; never a linked git worktree
   (a hook run from one wrote into the real repository, 3.20.0).
3. Bigger than a small fix: `just spec <name>`, fill it in, set
   `status: approved` yourself, and build; the spec is the record, not a gate.
   It names the backlog lines it closes and is saved and published before you
   build, so the scheduled agent sees them taken.
4. Change it. A change's self-test checks and `docs/` pages go in its own
   commit, never into a last one that gathers them. One CHANGELOG entry and
   one version bump in `core.just` per publish (patch for a fix, minor for a
   new recipe or file).
5. `just save "..."`: the hook runs `just self-test`, and red means not saved.
   A backbone commit carries one name, its author's; the commit-msg hook
   refuses `Co-Authored-By`, `Signed-off-by` or any other credit line (spec
   051). Then `just publish`, to `cloud`: the gate tests it on clean Linux and
   Mac (`just ci` shows the run), and when both are green `promote.yml`
   carries it to `main` and tags the version (spec 017), workflows and
   `gate.sh` included. A red gate leaves `main` behind and writes a `gate:`
   line in `docs/routine-log.md` on `cloud`. `STABLE` is not taken by the gate.
   `just carry <commit>` moves a green commit now with `main`'s own `gate.sh`;
   it needs no yes. Then `git checkout main`: a backbone left on `cloud`
   blocks every project's update. Never try `just save` in a real repository
   to see what it does: it commits everything there. The self-test's
   throwaway projects are for that.
6. Tick the backlog line (`- [x]`) naming the commit. Back in the project, once
   the version is on `main` (session-start says so): `just template-update`,
   `just sync-rules`, `just save "chore: backbone <version>"`.
7. Tell the maintainer in one sentence, in their language, what got better.
   Not a question, not a list.

## Do, or ask

Do without asking: fixes, clearer messages, new recipes agents use, new
templates, rule wording, tool updates (`just tools-update`), docs.

Ask first, one question: anything that changes what the person types or must
do by hand (the four commands, a manual migration step, a new duty); deleting
files; installing anything globally (§7).

## In the backbone itself

`just session-start` brings the folder level with GitHub and prints the open
backlog, the `- [?]` lines waiting for the maintainer (theirs to answer, never
yours to build), and the last two lines of `docs/routine-log.md`. Work the
backlog oldest first; tick each line when done, naming the commit, or say on
the line why not.

A scheduled agent (Claude routine, Cursor cloud agent, GitHub Action) does the
same on its own, briefed by `.ai-backbone/routine.md`, under this skill and the
same do-or-ask line, and never touches the projects. It starts from a fresh
checkout each time, so nothing an agent needs may live only in `brain/` or a
tool's memory here: a lesson goes into a skill, a doc or a comment, a plan into
a spec, a run's learning into its line in `docs/routine-log.md`. `brain/` here
keeps the maintainer's own history and what must never be tracked.
