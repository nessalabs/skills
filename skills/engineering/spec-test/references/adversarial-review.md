# Adversarial Plan Review and Formal Verification

Reference rubric and handoff prompt for the independent reviewer subagent in
[`spec-test`](../SKILL.md).

## Why a separate reviewer

The agent that drafted a plan shares the exact assumptions that created its
blind spots. Running a fresh subagent with read access to the repo—and giving
it the **User Intent**, the **Plan**, and the relevant source paths—lets it
derive formal checks from the user's goal independently and try to break the
plan.

## Reviewer handoff prompt

Use this structure when invoking the adversarial review subagent:

```text
You are an adversarial plan reviewer. Your job is to find gaps, broken
invariants, unnecessary complexity, and missed reuse in the plan below BEFORE
any code is written.

Inputs:
1. User Intent: <paste cohesive User Intent + original user message>
2. Proposed Plan & Spec: <paste plan, invariants, and files to touch>
3. Repo root: <path>

Do the following:
1. Derive formal checks from the User Intent itself (invariants that must
   always hold, state transitions, liveness/cleanup properties, and negative
   controls). Do not just restate the plan's own assumptions.
2. For stateful, concurrent, or protocol changes, write a small formal spec
   (TLA+, property-based specification, or exhaustive transition table) and
   check whether any sequence of events—interruption, retry, duplicate, race,
   timeout, or stale check—violates an invariant.
3. Inspect the actual codebase around the files the plan touches. Check:
   - Does the plan's Authority Table match the repo, or does it create a second
     authority for a fact that already has one?
   - Could reusing or refactoring existing logic first make the change much
     smaller and simpler instead of adding a parallel path?
   - Are there repeating patterns that call for one clean composable primitive?
4. Check the user's own guidance critically. If the user suggested an approach
   that fights the codebase's architecture, adds long-term debt, or misses a
   cleaner primitive, explicitly advise against it and propose the better
   option.

Return:
- Formal invariants checked (derived from User Intent) and any counterexamples
- Gaps between User Intent and the plan
- Reuse / refactoring / primitive opportunities missed
- Advisory pushback on user guidance (only if genuinely warranted)
- Verdict: PASS (ready to code) or BLOCK (list exact items to resolve first)
```

## Formal verification checklist

Match the weight of formal verification to the risk of the change:

- **Pure business rules / parsing / validation:** state exact preconditions,
  postconditions, and property invariants (round-trip, idempotency,
  monotonicity, equivalence against a simple oracle). Check that validation runs
  before any lossy transform.
- **Stateful workflows / lifecycles / concurrency:** write a small finite-state
  model (transition table or TLA+ module with `INVARIANT` and `PROPERTY`
  checks). Keep state spaces small so every reachable state is checked.
- **Negative controls are mandatory.** Deliberately remove one guard or break
  one transition in the model and confirm the invariant actually fails. A model
  that passes even when the guard is removed proves nothing.
- **Never weaken an invariant to make the check pass.** Fix the plan or surface
  the real limitation to the user.

## What blocks vs. what is advisory

- **Blocking:**
  - A concrete counterexample showing an invariant or User Intent requirement
    can be violated (halfway failure, duplicate run, race, stale check).
  - A silent gap where part of the User Intent is unhandled or contradicted.
  - Pulling in work explicitly listed under **Non-goals / Deferred follow-ups**
    instead of keeping it in a follow-up.
  - A missing Authority Table entry or a second source of authority for an
    existing fact or rule.
  - A large parallel code path where a small preparatory refactor of existing
    code would solve the same problem cleanly.
- **Advisory (surface to user, do not silently override):**
  - Pushing back on an implementation approach the user explicitly asked for
    when a cleaner primitive or refactor exists.
  - Tradeoffs between scope now and future extensibility.

## Example: catching a gap and pushing back

- **User Intent:** "Users lose unsaved edits when their session expires
  mid-form; add a separate `DraftBackupService` with its own timer and local
  storage key to snapshot every form every 5 seconds."
- **Adversarial review findings:**
  1. *Reuse / authority (Blocking):* `SessionStore` already persists form state
     on input change. Adding `DraftBackupService` creates a second authority
     that can overwrite newer edits on restore (counterexample: user edits at
     `t=4s`, token expires at `t=4.5s`, restore loads stale `t=0s` snapshot).
  2. *Pushback on user guidance (Advisory):* Advise against a separate timer
     service. Refactor `SessionStore` to preserve its existing draft buffer
     across session-expiry redirects and re-attach on re-auth—fewer than 40
     lines changed instead of a new service and timer lifecycle.
  3. *Formal invariant (from User Intent):* `NoLostCommittedEdit`: any edit
     accepted before expiry is still present after re-authentication, and a
     stale snapshot can never overwrite a newer edit.
