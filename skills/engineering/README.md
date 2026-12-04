# Engineering

How to design a system, how to write a change, and how to find and prove
things.

All of these are **model-invoked**: the agent reaches for them when a task
fits, and you can also invoke them by name.

- **[coding](./coding/SKILL.md)**: the working method for any code change. The
  problem-solving loop (restate, locate, hypothesise, refute, smallest change,
  prove, describe, hold), what to settle before writing, how to write,
  failure-first design, performance method, and how to report what you did.
  Reach for it whenever you are about to write or modify code.
  - References: [Rust](./coding/references/rust.md) and
    [React & TypeScript](./coding/references/react-typescript.md), each opening
    with how to think in that language before the specifics;
    [testing](./coding/references/testing.md), which owns every rule about
    what to test and how;
    [contracts and state](./coding/references/contracts-and-state.md),
    [failure-first catalogue](./coding/references/failure-first.md), and
    [performance details](./coding/references/performance.md).
- **[system-architect](./system-architect/SKILL.md)**: how to structure a
  codebase so the next change stays cheap. Information ownership, boundaries,
  mechanism from policy, a small core with capability composed on top,
  invariants and authority-shaped state first. Reach for it before adding a
  module or a dependency between two parts of a system, or when a change
  starts touching more files than it should.
  - References: [core rule examples](./system-architect/references/core-rule-examples.md),
    [structure](./system-architect/references/structure.md),
    [patterns](./system-architect/references/patterns.md),
    [velocity](./system-architect/references/velocity.md),
    [decision records](./system-architect/references/adr.md),
    [review and smells](./system-architect/references/review-and-smells.md).
- **[pull-requests](./pull-requests/SKILL.md)**: how to describe a change and
  how to review one. The description template (background, problem,
  solution, checks, tradeoffs, rollout), what evidence each kind of claim
  needs, commit conventions, sizing and splitting, and the review standard
  including what blocks and what does not. Reach for it when opening,
  splitting, or reviewing a pull request, or writing a commit message.
  - References: [writing details](./pull-requests/references/writing-details.md),
    [review checklist](./pull-requests/references/review-checklist.md),
    [diagrams](./pull-requests/references/diagrams.md),
    [the template](./pull-requests/references/pull_request_template.md).
- **[method](./method/SKILL.md)**: how defects get found, how a hypothesis gets
  verified, what counts as evidence, and which artefact holds a fix in place.
  Reach for it when investigating a bug, chasing a performance problem, or
  deciding what to automate or run in CI.
  - References: [instruments](./method/references/instruments.md),
    [anti-drift](./method/references/anti-drift.md).
- **[trace](./trace/SKILL.md)**: reconstruct the real runtime path of a
  feature from source, one hop at a time through the syntax tree, with locks,
  waits, handoffs, and state writes marked. In debugging mode it starts from
  a symptom and ends with ranked suspects, probes, invariants, and where a
  test goes. Reach for it when someone asks how something flows, where a
  delay or hang could come from, or invokes `/trace`.
  - References: [format](./trace/references/format.md). Script:
    [expand.py](./trace/scripts/expand.py), which prints a function's callees
    with file and line so the walk never reads a whole file.
- **[test-gaps](./test-gaps/SKILL.md)**: go back over the fixes that landed
  recently (the last 24 hours by default), work out what each bug needed that
  no test looked at, and add that as tests in one pull request. Reach for it
  for a retro on recent bugs, from a daily scheduled job, or when
  `/test-gaps` is invoked.
  - References: [git and automation](./test-gaps/references/git-and-automation.md).
- **[spec-test](./spec-test/SKILL.md)**: capture the user's intent, check for
  composable primitives and preparatory refactoring, and send the plan to an
  independent adversarial review agent that formally verifies it against the
  user's intent before any code is written. Reach for it before implementing a
  feature, refactor, or stateful change, when reviewing a plan, or when
  `/spec-test` is invoked.
  - References: [adversarial review](./spec-test/references/adversarial-review.md), [rules and evidence](./spec-test/references/rules-and-evidence.md).
- **[wdym](./wdym/SKILL.md)**: write every message a person reads so they get
  it on the first read: the plain version first, sentences that are easy to
  follow, and asks that are easy to answer. Reach for it for any reply, status
  update, question or explanation to a person, and whenever `/wdym` is
  invoked.

## How the set is organised

**One owner per lesson.** Each rule lives in exactly one file; other files
point at it with a sentence and a link rather than a second copy. When two
files disagree, the owner is right and the other is a bug. The owners:

| Lesson | Owner |
| --- | --- |
| The problem-solving loop; failure-first checklist; performance method; reporting | `coding` |
| What to test, how, and what not to; test seams; model-test conditions | `coding/references/testing.md` |
| Language-specific thinking and practice | `coding/references/<language>.md` |
| The core rules (one authority per fact; a check only holds for what it looked at) and their examples | `system-architect` §1 |
| Design decisions, boundaries, core, invariants, authority-shaped state | `system-architect` |
| Layout, absences, process boundaries, architecture map | `system-architect/references/structure.md` |
| Concrete techniques: seams, gating, accelerators, concurrency protocols | `system-architect/references/patterns.md` |
| Decision-record history, delivery evidence, lifecycle and inventory reconciliation | `system-architect/references/adr.md` |
| Pre-implementation plan review, user intent, advising against weak guidance, adversarial formal verification | `spec-test` |
| Description format, evidence per claim, commit shaping, review standard, what blocks | `pull-requests` |
| Finding instruments, verification, evidence classes, holding a fix in place, CI cadence | `method` |
| Walking a runtime path, its markers, and the debugging-mode ending | `trace` |
| Reviewing recent fixes for why tests missed them | `test-gaps` |

**The general idea, not the case.** A rule is written as the transferable
principle. The project it came from, its pull request numbers, its line
counts, and its measured percentages stay in the pull request that added the
rule, where a reviewer can check them; they do not go into the skill, which is
read in full every time it loads.

**Meta before specifics.** Each skill and each language reference opens with
how to think, then gives the rules. An agent that has the way of thinking can
rederive most of the rules; one that has only the rules cannot handle the case
the rules did not anticipate.

## Adding a skill here

A skill earns a place by being a *procedure someone follows*, not a topic
someone reads. If the content is reference material for an existing skill, it
belongs in that skill's `references/` folder instead; references load only
when the skill needs them, which keeps the skill short enough to be read.

Every skill directory carries:

```
<name>/
  SKILL.md              name + description frontmatter, then the procedure
  agents/openai.yaml    display_name and short_description, for Codex
  references/           optional; loaded on demand by SKILL.md
  scripts/              optional; tools the procedure runs, self-contained
```

The `description` is what makes the agent reach for the skill, so it states
what the skill covers *and* when to use it. Add the path to `skills` in
[`.claude-plugin/plugin.json`](../../.claude-plugin/plugin.json).

## Adding a lesson

1. Ask which [core rule](./system-architect/SKILL.md#core-rule-1-every-fact-has-one-authority)
   the lesson is an example of first: one fact with two places in charge, or
   a check trusted beyond what it looked at. If one fits, add a row to that
   rule's table, with a link to the detail. A lesson becomes a new principle
   only when no row fits.
2. Find the owner in the table above and put it there, in the surrounding
   voice, at the same length as its neighbours. A rule that takes a paragraph
   reads as more important than the ones around it, and it rarely is.
3. If an existing rule is too absolute, amend that rule; do not append an
   exception beside it and leave the absolute version authoritative.
4. State the applicability and the exception in the rule itself, so it reads
   as a probe rather than a ban.
5. Where another file would benefit from knowing, add one sentence and a
   link, never a restatement.
6. Put the source, the cost it was learned at, and the measurements in the
   pull request description.
