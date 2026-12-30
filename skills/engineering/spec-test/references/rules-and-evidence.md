# Rules and Evidence

A plan is checkable when every part of the user's intent is a rule, and every
rule says how it will be checked. A rule nothing checks is a hope. Writing the
check's kind next to the rule, before any code, is what lets a reviewer, and
CI, see the gap.

## The feature file

Put the plan where the repository already keeps feature plans; spec-test's
default is `design/features/<area>/<feature>.md`. It holds **User intent**,
**Requirements**, **Plan**, **Adversarial review**. Each requirement has a
stable ID, one sentence that can be true or false, and the cases it needs:

```markdown
- **GATE-001** [model]: An entry has one owner at a time.
  Model rules: gateway-entry#OneOwner
- **GATE-002** [provable]: Applying an event never gives an entry two owners.
- **GATE-003**: A second window opening the same entry waits for the first.
  Required scenarios: two-windows, owner-closes
```

Keep an existing ID when you change an existing rule. Whatever already owns
the state chart and its model (a state page, a spec folder) keeps owning them;
the feature links to it and does not copy it.

## Pick the check by what could go wrong

| What could go wrong | Tag | Checked by |
|---|---|---|
| Steps from several parties interleave, retry or race | `[model]` | A TLA+ invariant, named on `Model rules:`, that a negative control breaks |
| A pure Rust domain decision gives a wrong answer for some input | `[provable]` | A Kani proof of the real function (default opaque IDs to `<Id = String>` and prove with `u8`) |
| A pure TypeScript domain decision, or a step that parses text | `[property]` | Action-tagged TLA+ trace replay + Vitest BFS over a small finite domain, or finite enumeration in Rust |
| Too many inputs to prove, but a law should hold | `[property]` | A generated-input test |
| A person or caller sees the wrong thing | none | A test per required scenario; stress steps for app behavior |

A model proof is not a proof of the code. Pair each `[model]` rule with a
`[provable]` or tested rule for the code that implements it.

## Make the decision provable

Put each decision in a pure step: state and event in, new state or refusal
out, with no I/O, clock or randomness
([contracts and state](../../coding/references/contracts-and-state.md)). The
shell around it does the I/O and stays thin. A pure step can be proved with
Kani over every input in a small domain. Check it one step at a time from any
state that holds the invariant: that covers runs of every length. Never prove
a step under an assumed invariant that public callers can bypass—keep
invariant-bearing fields private behind validated constructors and read-only
accessors, and have the proof construct states through that public boundary.

Kani's solver slows down badly on heap values, so do not fall back to `prop_*`
tests just because a Rust domain state machine carries IDs. Default pure Rust
domain state machines to generic opaque IDs (`struct State<Id = String>`) and
instantiate them with `u8` under `#[cfg(kani)]` so Kani proves the real
transition function in seconds. Because `u8` represents at most 256 distinct
IDs, state that cardinality bound explicitly and confirm the property depends
only on ID equality/identity within the bound (use another check for properties
that depend on >256 distinct IDs). Fall back to finite-domain enumeration
(`prop_*`) when the step inspects or parses string contents.

Pair any `[model]` TLA+ spec with **bounded correspondence testing via
action-tagged trace replay** against the real pure transition function (in
Rust, TypeScript, or any other language). Emit an explicit action tag (such as
`lastAction`) and its arguments in the TLA+ spec so the replay adapter never
guesses actions or arguments from state diffs, and state the trace count, depth,
and finite bounds because passing replays check only the explored traces and do
not prove correspondence on unvisited branches or inputs outside the finite
model. In TypeScript `**/model/**`, also pair with **Vitest BFS** (bounded
breadth-first exploration over a small finite domain, stating the explored state
and input bounds).

A Kani harness proves nothing if its assumptions leave no input. Give every
harness a `kani::cover!` for each case it is written for; spec-test does not
count a harness whose cover was never reached.

## Name checks after their rule

| Check | Name |
|---|---|
| Rust test | `spec_gate_003_two_windows` (`prop_gate_003` for a property) |
| TypeScript or Playwright test | `[GATE-003|test|two-windows] opens once` |
| Kani harness | `proof_gate_002` |

`spec-test receipt junit | kani | model` turns each runner's output into
evidence, and `spec-test verify --evidence ...` fails when a rule has no
passing check of its kind. Skipped, retried or vacuous checks do not count.

## Cached Kani CI

Cache `~/.kani`, the Kani binaries, and `~/.rustup/toolchains` keyed on OS,
architecture, and the pinned verifier version so CI restores both Kani and its
symlinked Rust toolchain without reinstalling on every run:

```yaml
- uses: actions/cache@v4
  id: kani-cache
  with:
    path: |
      ~/.kani
      ~/.cargo/bin/cargo-kani
      ~/.cargo/bin/kani
      ~/.rustup/toolchains
    key: ${{ runner.os }}-${{ runner.arch }}-kani-0.61.0
- if: steps.kani-cache.outputs.cache-hit != 'true'
  run: cargo install --locked kani-verifier --version 0.61.0
- run: |
    test -d ~/.kani/kani-0.61.0/toolchain/bin || cargo kani setup
    cargo kani -p <domain>-core --output-format terse
```
