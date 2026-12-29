# Human First

[فارسی](README.fa.md) · [Skill](skills/human-first/SKILL.md) · [Contributing](CONTRIBUTING.md) · [Acknowledgments](ACKNOWLEDGMENTS.md)

**Solve the right problem. Make the result useful to people. Stop when it is done.**

Human First is an Agent Skill. Install it once, then ask for the work in ordinary language. The agent uses it for debugging, unclear tasks, and human-facing writing, UI and charts.

## Install

Need [Node.js](https://nodejs.org/) 22.20 or newer.

For your user, in every project:

```bash
npx skills add jaavid/Human-First -g -y
```

For the current project only, from that project folder:

```bash
npx skills add jaavid/Human-First -p -y
```

The installer finds your agents and copies the whole skill. Restart the agent if the skill does not appear. `-p` keeps the install in the project even if your skills config defaults to a global scope.

To try it once, with no install:

```bash
npx skills use jaavid/Human-First@human-first
```

That command prints a prompt. Paste it into your agent, or start a supported agent with `--agent`, for example `--agent cursor`.

## Use

Talk to the agent as usual. Name the skill only when you want to force it:

- `/human-first`
- "Use Human First"
- «به زبان آدمیزاد»

Examples:

- "Find why this migration fails and verify the migration itself."
- "Simplify this dashboard. Keep units, thresholds and accessibility."
- "Edit this report for a decision-maker. Keep the facts and caveats."
- «این خطا را آدمیزادی بنویس.»

A clear, low-risk request should be done directly.

## Update or remove

```bash
npx skills update human-first -g -y
npx skills remove human-first -g -y
```

Use `-p` instead of `-g` for a project install. `npx skills check` looks for updates and local changes. To confirm version `0.4.0`, read `version` in the installed `SKILL.md`.

## Manual install

Copy the entire `skills/human-first` folder into a skills directory your agent reads. The folder name must stay `human-first`.

| Agent | Project | User |
|---|---|---|
| Most agents, including Codex | `.agents/skills/human-first` | `~/.agents/skills/human-first` |
| Cursor / Grok Build | `.agents/skills/human-first` or `.cursor/skills/human-first` | `~/.agents/skills/human-first` or `~/.cursor/skills/human-first` |
| Claude Code | `.claude/skills/human-first` | `~/.claude/skills/human-first` |

```bash
git clone https://github.com/jaavid/Human-First.git
```

The skill itself needs no packages, credentials or external services. Review [SKILL.md](skills/human-first/SKILL.md) before installing.

## What it does

| Area | Result |
|---|---|
| Problem solving | Bound discovery, pick the simplest sufficient safe fix, verify the real outcome, stop. |
| Writing and reports | Put the useful point first. Keep facts, caveats, technical detail and the author's voice. |
| UI and UX | Make the task, action, error and recovery clear. Keep accessibility. |
| Charts and dashboards | Start from the question. Keep units, comparisons, source data and uncertainty. |

## How it works

Clear work is done and checked. Harder work follows a short loop:

1. **Discover** — inspect evidence; investigate only when it can change a decision.
2. **Define** — set outcome, owner, scope and acceptance checks.
3. **Develop** — compare a few viable options, including existing behavior and removal.
4. **Deliver** — do the work and verify the requested outcome.
5. **Stop** — report DONE, PARTIAL or BLOCKED.

Default ceilings for a substantial task: three investigation rounds, six evidence actions per round, three live options, and a halt after two distinct failed fixes. These are limits, not quotas. Details live in the skill references.

## Examples

| Before | After |
|---|---|
| "The connection is currently in a disconnected state. Please initiate a reconnection attempt." | "Connection lost. Try again." |
| A card, subtitle, badge and helper repeating the same status | One useful status; keep a second label when accessibility or another task needs it. |
| Several large charts with duplicate time controls | Related charts with a shared time range when valid, explicit units and separate scales where needed. |
| A migration runner that also manages backup policy | A focused migration that respects existing ownership and verifies the schema change. |

These examples illustrate the method.

## Repository layout

```text
skills/human-first/
  SKILL.md
  references/
  evals/cases.md
```

## Evidence and limitations

Version 0.4.0 includes [29 manual evaluation scenarios](skills/human-first/evals/cases.md). They are test definitions. Paired runs, with and without the skill, are still needed. Prompt rules do not guarantee compliance; hard limits belong in the host agent.

## Contribute

Share a reproducible case when an agent keeps researching, adds needless complexity, drops useful information or stops too early. Read [CONTRIBUTING.md](CONTRIBUTING.md), then open an [issue](https://github.com/jaavid/Human-First/issues) or a pull request.

See [Acknowledgments](ACKNOWLEDGMENTS.md) and [source notes](skills/human-first/references/sources.md). Original material is [MIT](LICENSE). Upstream projects keep their own licenses.
