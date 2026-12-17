---
name: design
description: Design rules for code here (boundaries, a pure core, types, money, invariants, errors, retries, concurrency, limits, secrets, dependencies, data, doors, UI, tests, screenshots, visual quality) and the Rust review checklist. Use when writing a spec's design, building a module, changing how two parts talk, reviewing a diff, or running the audit's design lens.
---

# Design

When two rules pull apart: **people's money and data, then security, then
correctness, then simplicity, then speed.** Build the smallest thing that
works, and make it impossible to break quietly. A finding cites the rule's
number.

## 1. Build only what is asked, but leave the seams

- No option, layer, trait or setting for a case nobody asked for (YAGNI).
- Each outside thing (database, network service, clock, random source, file
  system, payment or signing service) sits behind one narrow interface a test
  can stand in for.
- Share logic at the third copy; shared code steered by flags is worse than
  two copies.

*Check:* every public function, type and setting has a caller and a test;
every outside call goes through one place.

## 2. Boundaries: one owner for each thing

- Each piece of state has one owner; others use its contract (a function, an
  event, a door), never its tables, files or memory. No product reads another
  product's database; no module names another's internals.
- Dependencies point inward: the domain imports no web framework, database
  driver or HTTP client.

*Check:* no other module's tables or private paths in the diff; no I/O crate
in a domain file.

## 3. A pure core, a thin shell

Decisions are pure functions over values; the clock and random source are
passed in. The shell does the I/O with as little logic as possible.

*Check:* the interesting branches have unit tests needing no container, socket
or sleep.

## 4. Types that refuse bad states

- Parse outside input once at the edge into a checked type (an email, an
  amount, an id); inner code never takes the raw string.
- An enum for anything with states, every arm matched; newtypes for ids.
- Make the invalid combination unrepresentable, not an optional field and a
  comment.

*Check:* no `String`, `bool` or `u64` parameter whose meaning lives only in its
name; no `Option` that is "always set after step 2".

## 5. Money, quantities and numbers

- Money is a decimal with its currency, never a float; a quantity carries its
  unit; mixing them is a type error.
- Arithmetic that can fail returns a `Result`; never a panic, never a silent wrap.
- Each rounding names its rule and places, in one shared function that the
  database and the screen both use, held equal by a test.
- Totals are computed once, where the data lives.
- External amounts arrive in base units and are converted at the edge with
  the asset's decimals.

*Check:* no `f32`/`f64` near money or quantities; no `as` cast on an amount;
every rounding call names its rule.

## 6. Invariants are written, enforced and tested

Each product lists every invariant, its enforcer and its test in
`docs/invariants.md`. Prefer the database, then the type system, then the
code path. In production, periodically check every invariant not enforced
at write time. Raise an alarm on failure and never auto-repair.

*Check:* a change to stored state names the invariants it touches; their
tests pass.

## 7. Errors

- Typed, with context: what was being done, with which ids, and the cause.
- No `unwrap`, `expect` or `panic!` on a production path; allowed in tests, in
  `main` before the service starts, and where a comment proves it impossible.
- Fail closed where money, security or people's data are involved: when in
  doubt, refuse and say why. Fail open only for conveniences.
- A person sees a plain sentence in their language and a reference; the log
  holds the detail. Neither ever holds a secret, a key, a token or a URL that
  carries one.
- An error that is retried is logged once with its count, not on every try.

*Check:* grep the diff for `unwrap()`, `expect(`, `panic!`, `todo!`,
`unimplemented!`, and for `{:?}` of a request, a URL or a config in a log line.

## 8. Calls to the outside: timeouts, retries, idempotency

- Every outside call has a timeout.
- Retry only reads and writes with an idempotency key the other side honours:
  backoff and jitter, a small fixed count, named error kinds (closed
  connection, 429, 503 with Retry-After), never a 4xx that means "you are wrong".
- A write that may arrive twice carries a key from who, what and which
  version, so the second does nothing.
- Moving value: record the intent before sending and the outcome after; a
  crash between is settled by reading the other side.

*Check:* each new outside call shows its timeout, retry rule and idempotency
key, or a comment says why it needs none.

## 9. Concurrency

- One writer per piece of state, or a transaction or lock, named in a comment.
- No lock across an `.await` that does I/O unless a comment says it is the point.
- Bounded queues and channels; values passed rather than state shared.
- Tests run writers together: two at once, a restart mid-way, a kill mid-write.

*Check:* every lock says what it protects; no `unbounded_channel` without a reason.

## 10. Limits, guards and their override

- A safety limit (a maximum trade, a daily cap, a rate, a payout ceiling) is
  named data with a value and a reason, in one place; a refusal names it.
- A guard the program cannot change (a signer, a gateway, a database rule)
  checks again.
- A limit the owner may need to lift has a designed override: named, used only
  on the owner's word, logged with who, when and why, as narrow as the case.
- Raising a limit is a decision dated in a comment or an ADR, with who decided.

*Check:* a new limit names its override, or says why it has none.

## 11. Secrets and privilege

- Secrets live in files or a key service, are read at the moment of use, and
  never appear in a log, a page, an error, a chain, a commit or a chat.
- A key is sent only where it belongs (`Authorization: Bearer`), never in a
  URL or a query string.
- Each process gets the least it needs: a read-only database user for readers,
  a signer that only signs what its rules allow, a token scoped to one action.
- Personal data is shown at the moment of reading and kept nowhere it is not
  needed; an identifier that is not an e-mail or a name is used in logs.

*Check:* grep the diff for key names, `password`, `token`, `secret` in log and
format strings; every new credential names its file and its scope.

## 12. Dependencies

Few, pinned, each with its reason where declared; a new one starts at its
current release, read from its changelog, and a move reads the changelog
first. The standard library or a crate already built before a new one; one
version of a library across the lock.

*Check:* every new line in `Cargo.toml`/`package.json`/`pubspec.yaml` has its
reason; `docs/upstream.toml` watches it.

## 13. Data and its changes

The schema is in version control; a change is a forward migration tested on
real-shaped data, undone by the backup. Data has one owner (rule 2): others
read it through the owner or an event. Nothing
destructive without a backup and a rehearsed restore. Times in UTC with the
zone named; days that matter to people as dates in their defining zone.

## 14. Doors and APIs

Versioned paths (`/door/v1/…`), documented beside the code. Every write takes
an idempotency key, every read pages by cursor. No internal ids, e-mail
addresses or stack traces in answers; refusals are named codes with a plain
sentence. A door answers in its time budget or says it cannot; silence means
"unavailable", not "no".

## 15. Interfaces for people

Phone width first, walked at 390 and 1280 px. Loading, empty, error and
success states designed. One primary action per screen; a destructive or
money-moving action confirms by naming what happens. Labels, contrast, focus
order, 44 px targets. Plain words in the product's language, one name per
thing.

## 16. Tests

Test behaviour a caller relies on, not implementation. One test per acceptance
line and per invariant, named so the spec can cite it. Fakes at the seams, the
real thing in an integration test and a walk before a release. Property or
differential tests where the input space is large. A bug fix starts with the
test that fails without it.

## 17. Change discipline

AGENTS.md's spec-first, docs-follow-code and no-refactor-in-a-feature rules
hold. An ADR for a decision hard to reverse (a database, a protocol, a key's
custody, a limit's raise). Small commits, each with its tests and docs. Names
say what a thing is; comments say why, and what was measured.

## 18. A UI change is accepted after its screenshots are seen

A green headless run is not a look. The walk screenshots every touched screen
at 390 and 1280 px, light and dark where both exist; the session looks at them
before accepting. Where the test API allows (Playwright does), the walk checks
WCAG AA contrast (4.5:1 body, 3:1 large text and controls) and clipped text
(`scrollWidth` or `scrollHeight` over a box that hides overflow).

*Check:* the review names the screenshots (screen, width, theme) and what it
checked (cut-off text, contrast, the primary action, the states); one citing
only a green run is not accepted.

## 19. Visual quality: no generic AI look

Usability and accessibility come before novelty.

- **The floor:** WCAG AA contrast; a visible focus ring, in keyboard order;
  `prefers-reduced-motion` honoured; no sideways scroll at 390 px; no invented
  numbers, logos, quotes or a fake "sent".
- **The tells**, a model's defaults, named in review: a label above every
  heading or tracked all-caps everywhere; one coloured or gradient headline
  word; one default sans or a stock palette (purple-to-blue, near-black with
  one neon); glows, gradients and blurred shapes as filler; a card in a card,
  or rows of three icon cards; grey on colour, or text touching its edge;
  heading levels skipped or picked for size; an icon or emoji on every line;
  praise ("seamless") instead of what it does. A script finds most of them
  (fonts, heading order, nested boxes, gradients, letter-spacing); the eye,
  the rest.
- **Tokens:** each product writes its own `docs/DESIGN.md` (colours with
  roles, type scale, radii, spacing, rules of use, what is never done), never
  a brand's copy. A new screen uses its tokens; a missing value goes there
  first, with its reason, in the same change.
- **Motion** shows origin, destination or work under way; it stops under
  reduced motion; never a moving background on a work screen.
- **A blind critic** may review: a fresh agent given only screenshots (1440 px,
  390 px throttled, reduced motion) and measurements (LCP, CLS, axe, focus,
  hover), never code or spec. It scores usability and accessibility, then
  clarity, fit with DESIGN.md and craft; a score naming no screenshot or
  number is struck. It ranks fixes P0 (floor) to P3; P0 and P1 are fixed
  before acceptance.

*Check:* the floor passed, the tells named (or none), DESIGN.md cited for every
new value.

## Rust review checklist

The design lens and every Rust review go through this; each yes is justified
in the code.

1. `unwrap()`, `expect()`, `panic!`, `todo!`, `unimplemented!` on a production
   path?
2. `unsafe` without a decision? The workspace denies it (`unsafe_code = "deny"`,
   clippy's `undocumented_unsafe_blocks = "deny"`, every member
   `[lints] workspace = true`); a required use carries `#[allow(unsafe_code)]`
   on the smallest item with a reason, and a `// SAFETY:` comment proving the
   conditions (spec 053).
3. A `#[must_use]` value (a `Result`, a future, a guard) dropped or bound to `_`?
4. An error returned without context? Use `.context(...)` or a typed error.
5. `String` or `Box<dyn Error>` as a library error callers must branch on?
6. An `as` cast on an amount, length or index that can truncate or change
   sign? Use `try_from`.
7. Blocking work (file I/O, a CPU-heavy loop, `std::thread::sleep`) inside
   `async` without `spawn_blocking`?
8. A lock guard held across an `.await`?
9. An unbounded channel, queue or `Vec` fed from the outside?
10. An outside call with no timeout?
11. `clone()` of a large value inside a loop, or a collection rebuilt per item?
12. A float near money or a quantity?
13. A secret, token or keyed URL in a `Debug` derive, a log or an error?
14. A public item with no caller and no test?
15. `cargo clippy --all-targets -- -D warnings` clean, with any `allow` carrying
    its reason?
16. A source file over 800 lines, or a baseline one that grew? Split it; a test
    module goes to `<name>/tests.rs` (`#[cfg(test)] mod tests;`) (spec 053).
17. Any public item missing docs, a `Result`-returning function missing
    `# Errors` or a panicking function missing `# Panics`? Their count may
    only fall (spec 053).

## Using this skill

A spec's design paragraph names the rules it touches and how it keeps them. A
review reads the diff against those rules' *Check* lines and this checklist;
a UI change also needs rules 18 and 19. In an audit, design is one lens. A rule
wrong for a case: say so in a comment with the reason, and propose the change
here through the backbone; never ignore it quietly.
