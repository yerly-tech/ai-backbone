---
name: session
description: How to start and end a work session in a repo built on ai-backbone. Use at the beginning of every session, before the first edit, and before the last save. Covers just session-start, the journal, just session-end, a full context, upstream pins newer than what you know, and the version, changelog and commit standards.
---

# Session

## Start

1. Run `just session-start`. Near the top, a FRESHNESS block: what is behind
   (pin to newest), which pins moved, the backbone's version, ideas to read,
   packages with no watch row (`not watched:`), and one first job (on the
   desk, `git config --local ai-backbone.desk true`, also the machine's sweep
   list). Then the last two journal entries, recent commits, the working tree,
   what the project is built on, and whether the backbone has updates. When
   `main` is 10 or more commits ahead of `origin/main` and
   `ai-backbone.publish-on-save` is unset or `false`, a line names the count
   and the fix (`git config ai-backbone.publish-on-save true; just publish`);
   those send the work to GitHub, so say the line to the person first.
2. Read the journal before touching code. A note marked `status: abandoned`
   is history, not a plan.
3. A dirty working tree: ask what it is before building on it.
4. A test that fails in a parallel run and passes alone is neither ignored nor
   chased yet: `just _flaky <test> "note"` writes it to `brain/flaky.md`, and
   session-start lists it under FLAKY. Its second failure prints "second
   failure: ... now a task" and a line for the journal's next steps: put it
   there and find the cause.
5. On a topic the maintainer raises, `just recall <words>` first and say what
   earlier work exists (journal, research and its `status:`, owner notes). The
   map reads code; this reads `brain/`.

## Replies on GitHub

`inbox: N waiting on us` counts the GitHub threads, in every repository, whose
next word is ours; `just inbox` lists them. A comment or review on our own pull
request or issue is answered the same day. An issue or pull request a stranger
opens in our repository gets a first reply within one working day (thanks, a
label, the next step); the fix follows on its own schedule. A thread that
misses its time gets a journal line saying why. A reply is drafted, checked and
approved like any other post; a worker's claim is never posted unchecked.
`just inbox --new` prints only what changed since the last `--new`, for a loop
to wake on.

## Before a long build

Before a command that compiles a lot (the tests, a release build, lint over a
workspace), look for a build already running and wait for it to end: two at
once can run the machine out of memory when they link. `just _build-wait` does
that for the compilers the language layer names, oldest first; the Rust
layer's heavy recipes call it, and `BUILD_WAIT_MINUTES=0` switches it off.

A Rust build folder keeps itself under a cap (60 GB a project unless
`git config ai-backbone.build-cap` says otherwise; `off` stops it;
`just trim-build` runs it now): the pieces unused longest go first, never one
the newest builds of the last day reach. Under 15% free disk, a trim also
empties the folders of projects unbuilt for a week, longest idle first, until
20% is free. `just doctor` says when the caps add up past half the disk;
lowering the global cap is the person's call. When session-start says the
disk is nearly full, run `just trim-build`, and ask before deleting anything
else.

RUST ADVISORIES in session-start: a crate in Cargo.lock has a published
vulnerability. Tell the person, with the fixed version, before other work
(`just doctor` has the whole list). One that cannot be updated (only tests
build it, a dependency pins it, the flaw does not touch how it is used) gets a
`[[triaged]]` block in `docs/advisories.toml`: `id`, `crate`, `why` in one
line, `fixed` as doctor prints it after "fixed in" (or `"none"`), and `until`,
at most 90 days ahead. session-start is then quiet about it until that day,
until RustSec's fixed versions move, or while the row is wrong; doctor still
lists it. A ship can ask
`.ai-backbone/upstream.py --advisories gate --triaged docs/advisories.toml <Cargo.lock>...`:
0 all covered, 1 one is not, 2 could not tell.

## What you know ends on a date

A version released after your training is one you do not know, and you will
answer from the version before without saying so. So nothing this project
pins (`docs/upstream.toml` first, a lockfile pin too) is used from memory.

session-start lists the watched pins released in the last twelve months, with
dates. No list prints nothing, which means nobody is watching:
`just upstream-init` starts one. If your training ended before those twelve
months, or you cannot say when, treat every pin as newer than you; so too a
pin `not known yet`, until `just upstream` reaches its source. Three ways to
know, cheapest first:

1. `just upstream <name>`: its releases since the pin, and where the pinned
   version can be read on this machine (source, changelog, docs; a watch may
   carry `docs = "url"`).
2. That source. Find a signature, default or behaviour there before relying
   on it; if it is not there, the memory was of another version.
3. A test, run against the pinned version and kept.

The decision says so in the ADR, `measured on <name> <version>` with the date
(the template has the line).
A claim without it is a memory, and a memory is older than the pin.

## When something upstream has moved

The FRESHNESS block reads `docs/upstream.toml` (an `[[unwatched]]` row is left
out on purpose). The online check runs at most once a day per machine;
`just upstream --refresh` asks again. Do not report a version number:

1. Read the release notes `just upstream <name>` prints.
2. Say, one short paragraph per thing that moved: what changed, whether it
   touches this project (the row's `check` line says what to look at), and
   what following it would cost.
3. Nothing is upgraded because it is newer. An upgrade gets a spec or a task in
   the open one, and a test that proves what it changed still holds.
4. `MOVED`: the file no longer holds that version. Fix the watch list first.
5. A release that matters and cannot be taken yet goes in the journal or the
   spec, not the chat.
6. An idea under "To read" (`kind = "idea"`, `why`, `look_for`) is not behind:
   the worker writes ten lines on what it added and means here, and the
   maintainer hears it only when worth a decision.

### Before following one upstream, pin what would break in silence

A compiler catches a rename, not a library that compiles and now computes
something else. Before changing the version, write the test that would fail if
the behaviour changed, and see it pass on the version you have:

- **What is already stored** (a password hash, a signature, a saved document):
  a real one made by today's version, verbatim in the test, still read by the
  new one.
- **What was computed and written down** (a digest, an id, a rounded total):
  the exact value, checked against something other than the library (another
  implementation, a published vector, a hand calculation).
- **What somebody else holds** (a protocol version, a wire shape, a file
  format): if older clients or files must keep working, a test says so first.

Then upgrade, and keep the tests: they record what the project promised.

## End

1. Run `just session-end`. It creates today's journal file from the template,
   and copies `brain/` to this machine's place for second copies
   (`<place>/<project>/`, nothing is ever deleted there). Secrets live in
   `brain/secrets/`; a secret still outside is copied beside it under `secrets/`.
   When it says the machine has no place yet, ask the maintainer once for a folder (a
   folder in a cloud drive, a second disk), then
   `git config --global ai-backbone.vault-copy "<folder>"`. They type nothing.
   A project that must not be copied says
   `git config ai-backbone.vault-copy off`, or names its own place; doctor
   says which. `just delegate-accept`
   copies that project's vault after a successful accept (a failed copy does
   not fail it). `just vault-sweep` copies every sibling project (one turned
   off stays off) and says copied, off or failed, and the age before;
   `just vault-sweep-install` has Claude Code run it at most every 3 hours
   from the user settings (a scheduled job cannot read the Desktop), and
   `just vault-sweep-remove` takes those two hooks out and no other. A copy
   older than 24 hours is named by doctor and session-start. session-end also runs
   `just branches-clean` (delegate skill); nothing is force-deleted.
2. Fill the journal in `brain_lang`: what changed, why this way, open
   questions, next steps.
3. Docs follow code. `just stale` lists doc lines naming a path no longer
   here. A rename or move goes into `docs/renames.toml` (`[[rename]]` with
   `old`, `new`, `date`) so stale finds lines using the old name; a planned
   layout that changes before it was ever committed goes there too (stale
   knows only paths git once held). A decision that changes an earlier one:
   `just adr <name> --amends NNNN`.
4. The backbone is public. Before reporting or fixing a problem there,
   exclude project names, quotes from project documents, decision or spec
   numbers, line numbers, commit hashes, test names, CI logs, plans, defects,
   pins and anything known only from the project's own files.
   For each problem, name the backbone recipe or file in
   `just backbone-note "one line"` (the id pairing stays in
   `brain/notes-to-backbone.md`) or fix it now (backbone-dev skill). Do not
   ask. For another project on this machine, use
   `just project-note <project> "one line"`.
5. `just save "<message in code_lang>"`. Never leave uncommitted work.
6. When step 1 said `brain/ copied`, run `just session-end` once more: the
   copy was taken while the entry was still empty.

## When the context fills up

After each task, look at how full the context is (`/context` in Claude Code).
At about 70%, or when the tool says it will soon summarize:

1. Finish the task in hand, or stop at its last safe point. Start no new one.
2. Write the handover into today's journal: done, half done and where it
   stands, the next step, and what this session learned that the code does
   not say.
3. `just save`, then `just session-end`.
4. Tell the maintainer in one line, in their language, that the work is saved
   and the next step belongs in a new chat, which starts from the journal.
   Then stop.

Do not compact on your own (`/compact`): a summary keeps what it guesses
matters, the journal what you chose. If the tool compacts anyway, read the
day's journal before going on. A night spec is the exception (spec skill,
"Night specs").

## Before many agents

Every subagent draws on the session's weekly limit. The first line of
session-start says about what percent of the week is used (and how old the
reading is), the days to the reset, and how many subagents this session may
start: a cap a hook enforces for the day, the person's setting (8 unless
changed) or less when the week runs ahead of pace. Past it the next one is
refused and the refusal says to ask. Before starting more than a few, say how
many and roughly what share of the week, in the person's language, and wait.
A yes lifts the cap for this session (`just _agent-cap <cap> <folder>`, the
folder is in the refusal); for every session on this machine,
`git config --global ai-backbone.agent-cap`. The work pattern,
`ai-backbone.weekend`, is asked once: `rest` (the default: the days left are
weekdays) or `work`. No effort setting or mode lifts the cap
or the ask. Prefer a reviewer that verifies its own findings: it costs half of
one skeptic per finding and finds the same (measured).

## Public standards

Versions follow CalVer `YY.M.PATCH` (https://calver.org): two-digit year,
month without a leading zero, patch from 0. October 2026 is
`26.10.0`, then `26.10.1`; January 2027 is `27.1.0`. It is valid Semantic
Versioning (https://semver.org) and higher than any `0.x`, `1.x` or `3.x`
before it, so an old SemVer project simply releases the CalVer of the day.
From its first version the project keeps a root `CHANGELOG.md` after
https://keepachangelog.com, newest first, for whoever uses the thing.

A version is the project's own, cut at a meaningful point: `just release` when
a spec is done, `just release patch` for a fix between specs (`patch`, `minor`
and `major` all mean the next CalVer). The first run drafts `## [Unreleased]`
from the feat, fix, perf, refactor, revert and breaking commits it does not
cover yet, shows it and stops: show it to the person. The next run tags
`vYY.M.PATCH` with what `[Unreleased]` then says (notes that already cover
every commit release at once); the tag goes to GitHub with the backup. The
person types none of it. A spec naming a SemVer version (a first `0.1.0`):
`just release 0.1.0`, taken only above every version tag, from its own
`## [0.1.0]` section when written (`[Unreleased]` then empty), else from
`[Unreleased]`. A plain `just release` after it is CalVer again and says so;
`versions = "semver"` at the top of `.ai-backbone/project.toml` makes it ask
for the version.

Commit messages follow https://www.conventionalcommits.org: the hook refuses a
message without its kind (`feat`, `fix`, `docs`, `chore`, `test`, `refactor`,
`style`, `perf`, `build`, `ci`, `revert`), and `just save` writes `chore:`
when none is named.

## Rules

- When auto mode blocks a command the maintainer already approved (a deletion,
  most often), ask them to type that exact command in the chat, then run it.
  Never offer a `!` line: in the VS Code extension it runs nothing.
- The journal is the only memory between sessions. (The backbone's scheduled
  agent has none; the backbone-dev skill says where its memory is.)
- A managing repository keeps in its memory only what concerns the company or
  several projects; an entry about one project goes into that project's.
