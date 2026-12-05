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
| A pure decision gives a wrong answer for some input | `[provable]` | A Kani proof of the real function, when its values are numbers and enums |
| The same, but the step carries text (ids, names) | `[property]` | Every state and event of a small finite domain, enumerated in a test |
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
state that holds the invariant: that covers runs of every length.

Kani's solver slows down badly on heap values. A step whose state holds
strings can take many minutes for a single transition; enumerate a small
finite domain (two ids, two versions) in an ordinary test instead, or make the
step generic over its id types so Kani can use integers.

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
