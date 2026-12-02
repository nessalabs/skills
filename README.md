# skills

[![skills.sh](https://skills.sh/b/nessalabs/skills)](https://skills.sh/nessalabs/skills)

Skills that teach coding agents how to design a system, write a change, and
find and prove things. Each one is a folder with a `SKILL.md` the agent reads
when a task fits. You can also call one by name, such as `/trace`.

The rules come from reading the code, history and reviews of long-lived open
source projects (async runtimes, databases, compilers, UI libraries and more)
and keeping only what came up in several of them.

## Install

Pick one way. Installing two gives you every skill twice.

**Claude Code plugin** (updates when we ship):

```bash
/plugin marketplace add nessalabs/skills
/plugin install nessalabs-skills
```

**Codex or any other agent** (copies files you can edit):

```bash
npx skills@latest add nessalabs/skills     # later: npx skills update
```

**By hand** (symlinks, so `git pull` keeps them current):

```bash
git clone https://github.com/nessalabs/skills.git
for s in coding system-architect spec-test pull-requests method trace test-gaps wdym; do
  ln -sfn "$PWD/skills/skills/engineering/$s" ~/.claude/skills/$s
done
```

Use `~/.agents/skills` instead of `~/.claude/skills` for Codex and other
agents. This loop installs the engineering skills only.

## Engineering skills

| Skill | Use it when you |
| --- | --- |
| [coding](skills/engineering/coding/SKILL.md) | write or change code. |
| [system-architect](skills/engineering/system-architect/SKILL.md) | design a module, draw boundaries, or see a change spreading too wide. |
| [spec-test](skills/engineering/spec-test/SKILL.md) | plan a feature or stateful change and want the plan checked before coding. |
| [pull-requests](skills/engineering/pull-requests/SKILL.md) | open, describe, split or review a pull request. |
| [method](skills/engineering/method/SKILL.md) | chase a bug or a slowdown, or decide what to test. |
| [trace](skills/engineering/trace/SKILL.md) | want the real path a feature takes at runtime. |
| [test-gaps](skills/engineering/test-gaps/SKILL.md) | want tests for what recent bugs slipped past. |
| [wdym](skills/engineering/wdym/SKILL.md) | write anything a person will read. |

How the set is organised, and how to add a lesson, is in the
[engineering index](skills/engineering/README.md).

## Nessa skills

For working on and with [Nessa](skills/nessa/README.md):

| Skill | Use it to |
| --- | --- |
| [build-artifacts](skills/nessa/build-artifacts/SKILL.md) | write a brief, design doc or report as one styled HTML page. |
| [change-guide](skills/nessa/change-guide/SKILL.md) | write the review guide for a change you made. |
| [connect-a-computer](skills/nessa/connect-a-computer/SKILL.md) | add another computer that runs agents for a Nessa hub. |
| [install-ios-over-the-air](skills/nessa/install-ios-over-the-air/SKILL.md) | put the iPhone app on a phone from a link. |
| [nessa-docs](skills/nessa/nessa-docs/SKILL.md) | write a project's system map and statecharts. |

## Contributing

Read [AGENTS.md](AGENTS.md) first. A rule earns its place by having been
learned the hard way somewhere real: say in the pull request where it came
from and what it cost. The skill keeps only the general idea. Change a rule
that is too absolute instead of adding an exception beside it.

MIT licensed.
