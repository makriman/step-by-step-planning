# step-by-step-plan

A [Claude Code](https://claude.com/claude-code) skill for writing dependency-ordered
execution plans — build plans, migrations, rollouts, refactors, teardowns.

The premise: a great plan is **compressed verification**. Every step is safe to execute
because someone already checked the facts it stands on. The skill enforces that in five
phases — earn the facts, settle the decisions, write the steps, format them so the skim
is safe, then attack your own draft.

## What it produces

One markdown file that a person or a fleet of agents can execute top-to-bottom without
access to your head:

- a **decisions ledger** headed "all settled — do not relitigate"
- **verified facts** cited as `path:line`, plus dated corrections where investigation
  overturned prior belief
- **steps ordered by dependency, not calendar** — each names what it needs, so any
  number of executors can work in parallel without a scheduler
- **lockstep groups** stating exactly what breaks if changes ship separately
- **keep-lists** inside the steps that would otherwise delete load-bearing code
- **approval fences** around anything irreversible
- **compatibility notes** and an **owner-blockers list** naming the steps each item blocks

## Install

For all your projects:

```bash
git clone https://github.com/makriman/step-by-step-planning.git ~/.claude/skills/step-by-step-plan
```

For a single project:

```bash
git clone https://github.com/makriman/step-by-step-planning.git .claude/skills/step-by-step-plan
```

Claude triggers it automatically on planning requests, or invoke it directly with
`/step-by-step-plan`.

## Contents

| File | Purpose |
|---|---|
| `SKILL.md` | The method — five phases, voice rules, and when *not* to use it |
| `references/template.md` | Annotated plan skeleton with commentary on each section |

## When not to use it

Don't build this machinery for a task you could just do, a TODO list, or a plan nobody
else will execute. It earns its cost when the work spans multiple sessions, people, or
agents; touches production or data; or has enough steps that ordering mistakes are
expensive. For a small task, three verified bullet points beat a ledger.
