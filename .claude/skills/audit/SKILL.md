---
name: audit
description: Audit a finished phase or a release candidate with many agents, every finding verified before the maintainer reads it, the agent count said and approved first. Use at the end of a phase, before publishing for the first time, and before a release. Covers lenses, verdicts, severity, the rehearsal and the cost.
---

# Audit

One reviewer produces plausible claims, most of them wrong (one audit: 112
claims, 11 real). So: many lenses, and every finding argued against before
anybody is asked to read it.

## When

At the end of a phase, with the maintainer's approval (it is expensive);
before publishing a repository for the first time; before a release. Never on
a commit, never on a schedule.

**An audit is not a rehearsal.** It reads code, and the costliest defects are
found only by running the thing (a database function that does not exist, a
stream that goes quiet). Do both at the end of a phase; the rehearsal is step 7.

## Steps

1. **Read the lenses** in `docs/audit-lenses.md`. Missing: `just audit-lenses`
   writes five and design beside them; fill it in. The design lens reads the
   code against the design skill (`.agents/skills/design/SKILL.md`) and its
   Rust review checklist. The rest come from this project's own seams: a lens
   is a question about this codebase, not a category like "security".
2. **Write the ground rules once**, the same block for every agent: what the
   project is, where its parts live, its rules, that reviewers may run
   commands but never edit a file, and which commands (no build: see Rules).
3. **Say the count, and wait.** Before the first agent: how many, and what
   that is of the week (session-start's line). A lens is usually one agent,
   two small ones may share, step 5 is one more or you. "This audit is 9
   agents, about a day's share; go?" A yes raises this session's cap for
   exactly that many (`just _agent-cap`); without one, nothing starts. A mode
   the person turned on (max, ultra, "go wide") is not a yes to a number: say
   the count and its share anyway, and wait for a yes to that number (spec
   031). More than about eight lenses is too many: merge two.
4. **Run the lenses in parallel; each verifies its own findings.** At most
   about six findings per lens, each with a concrete failure scenario (inputs
   or state, then the wrong outcome). The same agent then tries to make it
   happen (run it, or read the guard that would stop it) and gives a verdict.
   This found the same real findings as three skeptics per finding, at half
   the cost.
5. **Ask what was missed.** One more agent, or you, given the surviving list
   and the lens names, looks only for what nobody looked at: two subsystems
   interacting, the second day, an upgrade, a restore. Not a second round of
   lenses: the count holds.
6. **Fix what was confirmed, each with a test that catches it.** What needs
   validation waits for its check.
7. **Rehearse** (below): the product against the real services it ships with,
   not the tests' in-memory ones, under load. Then tell the maintainer, in this
   order: confirmed
   findings and their severity, what needs validation and the check for each,
   the hardening notes, how many were refuted, and what you changed.

## Verdicts

Every finding a lens hands back carries one of three verdicts.

- **Confirmed.** The whole path is in the code, and the outcome was made to
  happen: the test ran red, the bad request was accepted, the row was read.
- **Needs validation.** The code path is real, but a fact that decides it is
  not in the repository or cannot be seen from this machine: a deployment
  setting, a proxy in front, the provider, the browser, a secret. Name that
  fact, and write the safe check that settles it, one the maintainer can look
  at or one an agent can run here. It gets no severity. It is not where a guess
  goes to wait: when the code contradicts the claim, the verdict is refuted.
- **Refuted.** Counted, never deleted, and the count goes to the maintainer.

## Severity

Only a confirmed finding gets one, each level with an anchor:

| Severity | Anchor |
|---|---|
| critical | someone who is not signed in runs code, reaches the whole data store, or takes over any account they choose |
| high | an explicit security control is bypassed completely, with a real consequence: signing in without credentials, reading or writing another tenant's data, a stored script that runs for other users, a signed-in user running code, a shared service taken down remotely by someone not signed in |
| medium | a real boundary is crossed, but the reach is narrow or the preconditions are rare |
| low | internal information that is not a secret leaks, or much effort buys little |
| informational | minimal effect, most often a precondition of a bigger finding |

**The severity never exceeds the impact shown:** what it could lead to if
three other things were true is not what it showed. High or medium is one
question: does the outcome shown bypass an explicit control completely, on an
action with a real consequence, or only weaken it? With no concrete harm to
name, it is lower than it feels. Findings of other lenses (a lost row, a wrong
total, a failed restore) are placed by the same two rules.

## A flag is not a finding

A missing header, a cookie flag, a rate limit, a best practice: none is a
finding on its own. A finding names who or what is affected and shows a bad
request that was accepted. When one layer already stops the attack, the
missing second layer is a hardening note, listed for the maintainer after the
findings, never mixed into them.

## A Rust lens

When the project is Rust, the design lens reads the review checklist in the
design skill, and these hazards beside it (a hit is a finding only with a
verdict):

- `unwrap` or `expect` on a path a user can reach
- `unsafe` without a `SAFETY` comment on the block
- a `must_use` result that is ignored
- an error returned with no context about what failed
- `panic`, `todo` or `unreachable` where the program could recover
- `std::process::Command` built from input that was not checked
- a path from the user that is not canonicalized, then checked to stay under its root
- deserialize with no limit on size or depth

## Checklists for a security lens

Optional: a security lens may read Cloudflare's security-audit-skill
checklists, one per kind of boundary, at the pinned commit, never the head:

`https://github.com/cloudflare/security-audit-skill/blob/c1c8a8c/skills/security-audit/<FILE>.md`

`<FILE>` is one of `WEB-PROTOCOL-AND-AUTH`, `CLIENT-SIDE`,
`PROTOCOLS-RPC-AND-MESSAGING`, `DATA-ISOLATION-AND-LIFECYCLE`,
`CLOUD-AND-DEPLOYMENT`, `SUPPLY-CHAIN-AND-RELEASE`, `AI-AND-LLM`,
`DESKTOP-MOBILE-AND-LOCAL-IPC`, `MEMORY-SAFETY-AND-BINARY` and
`RESOURCE-EXHAUSTION-AND-AVAILABILITY`. Pick one only for a boundary the
project really owns (each opens with "When to use this file"). Read them;
never `npx skills add`. The verdicts, severity anchors and "a flag is not a
finding" are adapted from that skill (MIT, commit c1c8a8c).

## The rehearsal

What the audit cannot replace: defects between two processes, or in the
second minute. Each rehearsal is a recipe, `just rehearse <name>`, never chat
commands: it is run again while the defect is fixed. Four that found
something real:

- **Two servers, one database:** the product twice against one real database,
  a hundred writes each at once. Anything held per connection fails here.
- **Open and close, many times:** every long-lived thing (live queries,
  streams, subscriptions, watchers), fifty at a time, then closed. Count what
  the service holds before, during and after: after equals before.
- **The documented install, on a clean machine:** the guide's commands in
  order, in a container or fresh VM, nothing from the development machine.
- **The restore:** back up, restore into a new name, then use the copy for
  real: sign in, open a screen, save a row.

Each ends with a count (entries, rows, open queries, the exit code), not a
read of the log: a rehearsal with no number is a rehearsal that passes.

## With a workflow tool

Where the agent has one (Claude Code's Workflow tool), one call runs the
lenses side by side, behind the same yes as step 3 and with no more agents
than the count said. Without one, run them as subagents one after another:
the same discipline, no finding without a verdict, no agent not counted.

## Rules

- **Reviewers never edit, and never build.** They read, may run tests and
  queries, and report; you fix afterwards. A build fetches what it lacks into
  the machine (a Gradle trial once installed an Android SDK platform unasked,
  which §7 of `AGENTS.md` forbids; Flutter, Xcode and `cargo` do the same).
  Whether the app builds is the rehearsal's question, with a person watching.
- **A reviewer who copies the repo to try a change has a build folder of its
  own, inside `target/`.** Rust: `CARGO_TARGET_DIR=target/audit-<lens>`,
  seeded with `cp -c -R target/release target/audit-<lens>/`. A shared one
  mixed two reviewers' builds (cargo judges freshness by relative path and
  time). Never beside `target/`: that folder is untracked and unignored, so
  the next `just save` adds gigabytes and the large-file check refuses every
  save after.
- **Refuted findings are counted, never deleted**, and the count goes to the
  maintainer: it is the reason to keep verifying.
- **The count said in step 3 is the count.** One more agent is asked for again.
- **A confirmed finding with no test is not finished.**
- **A phase with no rehearsal is not audited.** Say which ran and what each
  counted.
- Findings about the backbone itself go to `just backbone-note`, not into the
  project.
