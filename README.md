# skills

[![skills.sh](https://skills.sh/b/nessalabs/skills)](https://skills.sh/nessalabs/skills)

Engineering skills for agents and people: **how to design a system, how to write
a change, and how to find and prove things.**

They were distilled by reading the source, the commit history, and the pull
request discussions of long-lived, high-performance open source projects — async
runtimes, HTTP stacks, regex and search engines, concurrency libraries,
analytical databases, media frameworks, React renderers, compilers, and
component libraries — and keeping only what recurred across several of them.
Nothing here is one project's style guide restated. Where a rule exists, someone
had to learn it the expensive way first.

## Installation

Two ways in. **The Claude Code plugin** installs the set as a managed bundle
that updates when we ship. **[skills.sh](https://skills.sh/nessalabs/skills)**
copies editable files into your project so you can adapt them. Pick one;
installing both gives you every skill twice.

<details>
<summary><strong>Claude Code plugin</strong></summary>

```bash
/plugin marketplace add nessalabs/skills
/plugin install nessalabs-skills
```

</details>

<details>
<summary><strong>Codex, and any other agent</strong></summary>

```bash
npx skills@latest add nessalabs/skills
```

Choose which skills to take and which agents to install them on. Pull later
changes with `npx skills update`.

</details>

<details>
<summary><strong>Manually</strong></summary>

```bash
git clone https://github.com/nessalabs/skills.git
for s in coding system-architect spec-test pull-requests method trace test-gaps wdym; do
  ln -sfn "$PWD/skills/skills/engineering/$s" ~/.claude/skills/$s
done
```

Symlinks, so `git pull` keeps them current. Use `~/.agents/skills` instead for
Codex and other Agent Skills harnesses.

</details>

## The skills

All eight are model-invoked: the agent reaches for them when a task fits, and
you can also type them.

| Skill | Reach for it when |
| --- | --- |
| **[coding](skills/engineering/coding/SKILL.md)** | You are about to write or modify code. The problem-solving loop, what to settle before writing, how to write, failure-first design, performance method, and how to report what you did. |
| **[system-architect](skills/engineering/system-architect/SKILL.md)** | You are designing a module, adding a dependency between two parts of a system, arguing about boundaries or layering, or a change has started touching more files than it should. |
| **[spec-test](skills/engineering/spec-test/SKILL.md)** | You are about to implement a feature, refactor, or stateful change, or reviewing a plan. Captures User Intent, checks composable primitives and preparatory refactoring, and runs an independent adversarial review agent to formally verify the plan before coding. `/spec-test`. |
| **[pull-requests](skills/engineering/pull-requests/SKILL.md)** | You are opening, describing, splitting, or reviewing a pull request, or writing a commit message. The description template, evidence per kind of claim, what blocks and what does not. |
| **[method](skills/engineering/method/SKILL.md)** | You are investigating a defect, chasing a performance problem, weighing evidence, or deciding what to automate, test, or run in CI. |
| **[trace](skills/engineering/trace/SKILL.md)** | You want the real runtime path of a feature, or where a delay, hang, or duplicate could come from. Walks the syntax tree one hop at a time; marks locks, waits, handoffs, and state; ends a debugging trace with suspects and probes. `/trace`. |
| **[test-gaps](skills/engineering/test-gaps/SKILL.md)** | You want to know why the tests let recent bugs through. Reads the fixes that landed recently (the last 24 hours by default), names what each bug needed that no test looked at, and adds that as tests in one pull request. Works on any repository; runs on a schedule. `/test-gaps`. |
| **[wdym](skills/engineering/wdym/SKILL.md)** | You are writing anything a person reads: a reply, a status update, a question, or an explanation; or the user says they don't follow. Plain version first, sentences easy to follow, asks easy to answer. `/wdym`. |

Each carries references that load only when the skill needs them: how to
think in Rust and in React/TypeScript, and the testing rules, under `coding`;
structure, concrete patterns, velocity diagnostics and decision records under
`system-architect`; adversarial plan review under `spec-test`; diagram conventions under `pull-requests`; call-path
format and a parser-driven expand script under `trace`.

Every lesson has exactly one owner among these files; the others point at it.
Each skill opens with how to think before it gives rules, so an agent can
handle the case the rules did not anticipate. The owner table and the rules
for adding a lesson are in the
[engineering index](skills/engineering/README.md#how-the-set-is-organised).

Skills are grouped into buckets under `skills/`, each with its own index:
[`engineering`](skills/engineering/README.md), the eight above, and
[`nessa`](skills/nessa/README.md), for Nessa itself.
**[connect-a-computer](skills/nessa/connect-a-computer/SKILL.md)** gets another
computer running agents for a Nessa hub over Tailscale.
**[nessa-docs](skills/nessa/nessa-docs/SKILL.md)** writes a project's system
map and statecharts, and checks a risky flow with a small model before the
page is stamped.
**[build-artifacts](skills/nessa/build-artifacts/SKILL.md)** writes briefs,
design docs and reports as one polished HTML page, themed by project, user or
the Nessa default.
**[install-ios-over-the-air](skills/nessa/install-ios-over-the-air/SKILL.md)**
puts a signed nessa-ios build on a registered iPhone from a link.
New buckets get their own folder and their own index.

## The idea

> Build the smallest system where each piece has a clear reason to exist, owns
> the information it needs, and can evolve independently.

Responsibility goes where the information is. Machinery stays separate from
rules, intent from execution, definition from running state. The core stays
small and knows nothing about the product built on it. Design starts at the
crash, the retry, and the race — not at the happy path. Flexibility is bought
only when a requirement forces it. The rules that matter most are stated as
absences — the imports and couplings that must never exist — which is why they
need tests. And a finding with no artefact holding it in place has a half-life
of about two refactors.

Velocity is not typing speed. It is how many changes can happen in parallel
without coordination, and that is a property you design for directly.

## Contributing

A rule earns its place by having been learned expensively somewhere real. If
you add one, say in the pull request where it came from and what it cost: the
citation, the numbers, and the case stay in the pull request, and the skill
gets the general idea in the voice of the file that owns the topic. Amend a
rule that is too absolute rather than appending an exception beside it. Rules
that are merely reasonable get cut; there are already too many of those in
circulation.

MIT licensed.
