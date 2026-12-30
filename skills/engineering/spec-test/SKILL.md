---
name: spec-test
description: "Write a cohesive User Intent and formal plan, check for composable primitives and preparatory refactoring, and send the plan to an independent adversarial review agent that formally verifies it against the user's intent and challenges weak guidance before any code is written. Use before implementing a feature, refactor, or stateful change, when reviewing a plan, or when /spec-test is invoked."
---

# Spec-Test: Plan Review and Formal Verification

Verify a plan against what the user actually needs before writing code. Catching
a missing invariant, a duplicated authority, or a thousand-line bolt-on in the
plan takes minutes; untangling it after implementation takes days.

This skill owns pre-implementation plan review and formal verification. System
design principles live in [`system-architect`](../system-architect/SKILL.md),
single-change execution in [`coding`](../coding/SKILL.md), and post-diff code
review in [`pull-requests`](../pull-requests/SKILL.md#reviewing).

## How to think about it

Plans fail in three predictable ways:

- **Drifting from user intent.** The plan quietly solves a narrower or easier
  problem than what the user asked for, or follows a literal suggestion the user
  made offhand even though it undermines their real goal.
- **Bolting on instead of composing.** Instead of finding the right small
  primitive or refactoring existing logic so the new behaviour fits cleanly, the
  plan stacks a parallel code path and hundreds of new lines on top of the
  codebase.
- **Author blind spots.** The agent that wrote a plan is biased to believe its
  own invariants hold. A fresh adversarial reviewer reading the User Intent and
  the plan independently will find the gaps, counterexamples, and shortcuts the
  author missed.

## Procedure

### 1. Write the User Intent section

Open the plan with a short, cohesive **User Intent** section that captures what
the user actually asked for in plain words:

- State the real outcome the user wants, the constraints they named, and why
  this matters to them.
- Separate **the goal** from **any implementation approach the user suggested**.
  Quote or paraphrase their actual message accurately so the reviewer can check
  the plan against the real ask, rather than a softened rewrite.
- Name explicit **Non-goals / Deferred follow-ups** from the issue or request so
  the plan does not quietly pull later work into the same change.

### 2. Search for primitives, reuse, and preparatory refactoring

Before designing new types or modules, inspect the existing codebase:

- **Find the right primitive.** When similar needs repeat, look for the small,
  general building block whose composition solves all of them cleanly
  ([`system-architect`](../system-architect/SKILL.md#6-small-core-composable-pieces)).
  Build with composable pieces that each have one authority rather than adding
  one-off copies or mode switches.
- **Reuse or refactor existing logic first.** Ask whether reshaping existing
  code in a small preparatory step makes the new feature trivial ("make the
  change easy, then make the easy change"). A smaller codebase with cleaner
  existing primitives beats bolting on hundreds of new lines to learn.
- **Keep one authority per concept.** If a class, service, or module already
  owns this fact or rule, extend or refactor that owner instead of creating a
  second place that decides the same thing
  ([core rule 1](../system-architect/SKILL.md#core-rule-1-every-fact-has-one-authority)).
  Before modelling a new state machine, do that search for the machines that
  already own its record or lifecycle, and model the change on them.

### 3. Advise against the user's guidance when warranted

Treat the user's suggested implementation as a hypothesis, not an order. If
reading the codebase shows that their proposed approach would duplicate an
authority, break an invariant, add unnecessary complexity, or miss a much
simpler primitive or refactor:

- Say so directly in the plan under **Pushback / Alternatives**.
- Explain the concrete cost of their suggested approach and show the cleaner
  alternative that still meets their **User Intent**.
- Let the user make the final call once the tradeoff is on the table.

### 4. Write the plan and formal specification

Keep the plan concrete enough to verify:

- **Architecture and reuse:** which existing authorities/primitives you reuse,
  any preparatory refactoring step (separate from the behaviour change), and
  what new composable pieces you add.
- **Authority table:** for every mutable fact the change touches, write a row
  `Fact | Single owner (path) | Other processes/layers (none or read-only cache)`.
  Search the repo for existing owners first; an unsearched "new" owner is a gap.
- **Contracts and invariants:** explicit inputs, preconditions, postconditions,
  and the "must always hold" invariants
  ([contracts & state](../coding/references/contracts-and-state.md)).
- **Failure and concurrency cases:** what happens if the flow stops halfway,
  runs twice, races, or times out
  ([failure-first](../coding/SKILL.md#3-failure-first)).
- **Time and space complexity:** record expected bounds for core operations
  ([time and space complexity](../system-architect/SKILL.md#time-and-space-complexity)).
- **Rules and their checks:** write the plan as a feature file whose rules
  each name the kind of check that will prove them: a model with a negative
  control for interleavings, a Kani proof for a pure decision, tests for
  what a person sees. See [rules and evidence](references/rules-and-evidence.md).

### 5. Send to an adversarial review agent

Dispatch the **User Intent**, the **Plan**, and the **Formal Spec** to a fresh,
independent subagent (never the author's own context). Its job is to try to
break the plan, not rubber-stamp it. See
[references/adversarial-review.md](references/adversarial-review.md) for the
reviewer rubric, formal-verification checklist, and handoff prompt.

The adversarial reviewer must:

1. **Verify against User Intent directly.** Write formal invariants, property
   assertions, or a small state model from the **User Intent** (not by copying
   the author's assumptions) and check whether the plan actually satisfies them.
2. **Hunt for counterexamples and gaps.** Construct concrete sequences
   (interruption, retry, concurrency, bad input, stale check) that break the
   plan's claims or leave part of the user's intent uncovered.
3. **Challenge structure and bloat.** Flag places where the plan bolts on new
   logic instead of reusing or refactoring existing code, duplicates an
   authority, or misses a cleaner composable primitive.
4. **Challenge the user's guidance if needed.** If the plan faithfully follows
   a user instruction that introduces structural debt or a trap, flag it as an
   advisory recommendation with a better option.

### 6. Resolve findings before coding

- Fix every blocking gap or counterexample in the plan and re-run the formal
  check on the changed part.
- If a finding involves pushing back on the user's original guidance or a
  product tradeoff, present the concise options and recommendation before
  writing code (read [`wdym`](../wdym/SKILL.md#asking-a-person-to-decide) only
  if you have not already loaded it).
- Once the plan clears review, hand off to [`coding`](../coding/SKILL.md) to
  implement (landing any preparatory refactoring commit first).

## Greenfield bootstrap (opt-in)

When starting a new repository or service—not when editing an existing one—you
can scaffold the spec-test and DDD boundaries from day one so proofs and
evidence stay cheap as the codebase grows:

- **Feature specs:** keep plans under `design/features/<area>/<feature>.md`
  with rule IDs and check kinds
  ([rules and evidence](references/rules-and-evidence.md)).
- **DDD bounded-context layout:** separate the functional core from the
  imperative shell from day one
  ([DDD functional core and imperative shell](../system-architect/SKILL.md#ddd-functional-core-and-imperative-shell)).
- **CLI prerequisite:** install a tested `spec-test` CLI commit that supports
  `receipt` and `verify --evidence` (older tags such as `v0.4.0` lack
  `receipt`), e.g.
  `pipx install "git+https://github.com/Varuas37/spec-test@58adaf909a5573b5df0b03c89940677e7c9efd4f"`.
- **Evidence runner:** add a single `scripts/spec-evidence.sh` entrypoint that
  runs the checks matching the service's language—unit/property tests plus Kani
  harnesses for Rust `*-core` crates, Vitest BFS for TypeScript `**/model/**`
  cores, and action-tagged TLA+ trace replay for every applicable `[model]` spec
  in any language—emits receipts via `spec-test receipt`, and finishes with
  `spec-test verify --evidence <receipt>...` passing every generated receipt.
- **CI workflow:** cache toolchain dependencies (including `~/.kani` and
  `~/.rustup/toolchains` when the service has Rust `*-core` crates), run the
  verification checks (Kani on Rust `*-core`, Vitest BFS on TypeScript
  `**/model/**`, and action-tagged TLA+ trace replay for every applicable
  `[model]` spec in any language), and gate merges on
  `spec-test verify --evidence <receipt>...`
  ([rules and evidence](references/rules-and-evidence.md#cached-kani-ci)).

## Output checklist

- [ ] **User Intent** states the actual user request cohesively, separating goal from suggested implementation, and names explicit **Non-goals / Deferred follow-ups**
- [ ] Existing authorities, composable primitives, and preparatory refactoring opportunities were checked before adding new code, with an **Authority table** (`Fact | Single owner | Other processes/layers`) for every mutable fact
- [ ] Any pushback against the user's guidance is stated plainly with a concrete tradeoff and alternative
- [ ] Core invariants, state transitions, and failure/concurrency paths are explicit
- [ ] Expected time and space complexity is stated for core operations ([time and space complexity](../system-architect/SKILL.md#time-and-space-complexity))
- [ ] Every rule has an ID and names its check: model, proof, property or test
- [ ] An independent adversarial review agent verified the plan against the User Intent and checked for counterexamples and unnecessary complexity
- [ ] Every blocking finding is resolved or escalated to the user before implementation begins
