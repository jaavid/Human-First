# Human First

[فارسی — به زبان آدمیزاد](README.fa.md) · [Skill](skills/human-first/SKILL.md) · [Contributing](CONTRIBUTING.md) · [Acknowledgments](ACKNOWLEDGMENTS.md)

**Solve the right problem. Make the result useful to people. Stop when it is done.**

Human First is an open Agent Skill for people who work with AI agents. It helps agents avoid endless analysis, unnecessary engineering, repetitive writing, noisy interfaces and misleading dashboards. It is not a human impersonation tool or an AI-detection bypass.

## Why this exists

An agent can produce technically correct output that nobody can understand, or spend hours improving a solution that does not solve the original problem. More code, charts, headings and green checks do not necessarily mean more progress.

Consider a database migration runner that starts taking responsibility for backups already managed by a deployment platform. The runner grows more complex, yet the migration still fails. The better response is to inspect the actual failure, preserve required recovery safeguards, respect the ownership boundary, and verify that the intended migration runs against the right database.

Human First brings that discipline to both problem solving and human-facing output.

## What it does

| Area | Expected effect |
|---|---|
| Problem solving | Bound discovery, define acceptance, compare a few viable options, select the simplest sufficient safe fix, verify the outcome and stop. |
| Writing and reports | Remove filler and repetition; put useful information first; preserve evidence, uncertainty, technical detail and the author's voice. |
| UI and UX | Reduce unnecessary visual containers and repeated labels; make tasks, actions, errors and recovery understandable; preserve accessibility. |
| Charts and dashboards | Start from the question; use appropriate encodings, meaningful units and comparisons; retain source fidelity and uncertainty. |

The intended result is less unnecessary work, fewer misleading artifacts and easier human decisions. These are goals, not measured performance claims.

## Installation

The skill follows the [Agent Skills format](https://agentskills.io/specification). With Node.js and the [skills CLI](https://github.com/vercel-labs/skills), run from your project directory:

```bash
npx skills add jaavid/Human-First --skill human-first
```

Choose the agent and installation scope when prompted. To install globally for supported agents:

```bash
npx skills add jaavid/Human-First --skill human-first -g
```

For manual installation, clone the repository and copy the entire `skills/human-first` directory into your agent's supported skills directory (not just SKILL.md). Consult your agent's documentation for the path and refresh behavior.

```bash
git clone https://github.com/jaavid/Human-First.git
```

No runtime packages, credentials or external services are required by the skill itself. The installer requires network access. Review the instructions before installing. Compatibility depends on your agent's skill support.

## Use it

If your agent supports automatic skill discovery, the description helps it select Human First for relevant work. You can also explicitly ask for it:

- "Use Human First to debug why this migration fails. Do not expand scope without evidence. Verify the migration itself."
- "Use Human First to simplify this dashboard. Keep units, thresholds and accessibility."
- "Use Human First to edit this report for a decision-maker. Preserve facts and caveats."

For an obvious low-risk change, the agent should act directly, not generate a formal process.

## How it works

The four [Double Diamond](https://www.designcouncil.org.uk/resources/the-double-diamond/) stages are adapted into a bounded workflow with an explicit stop:

1. **Discover** — inspect evidence; investigate only when it can change a decision.
2. **Define** — set outcome, owner, non-goals, acceptance checks and cumulative budget.
3. **Develop** — compare distinct options, including existing functionality and removal.
4. **Deliver** — execute and verify at the requested boundary, not just a successful build.
5. **Stop** — report DONE, PARTIAL or BLOCKED and end the current task.

Three investigation rounds, up to six evidence actions per round, three live options and a circuit breaker after two distinct failed fixes are default ceilings, not mandatory quotas. A bounded reassessment, one justified additional attempt and one final correction pass prevent review loops. Budgets carry across handoffs. Larger tasks can have explicitly scoped budgets. Safety and required checks are never waived.

For human-facing work, the relevant reading, visual and data lenses are loaded only as needed. Do not use a second review process when an existing specialist workflow already provides the necessary evidence.

## Before and after

| Before | After |
|---|---|
| "The connection is currently in a disconnected state. Please initiate a reconnection attempt." | "Connection lost. Try again." |
| A card, subtitle, badge and helper repeating the same status | A single useful status; keep separate labels or warnings where they serve accessibility or another task. |
| Several large charts with duplicate time controls | Related aligned charts with a shared time range when valid; explicit units and independent scales where necessary. |
| A migration runner that manages unrelated backup policy | A focused migration path that respects existing ownership and verifies schema changes while preserving recovery controls. |

These are illustrative examples, not measured benchmark results.

## Repository layout

```text
skills/human-first/
  SKILL.md
  references/
    problem-solving.md
    engineering-boundaries.md
    readable.md
    perceivable.md
    data-display.md
    examples.md
    sources.md
  evals/cases.md
```

## Evidence and limitations

Version 0.3.0 includes [28 manual evaluation scenarios](skills/human-first/evals/cases.md). They are test definitions, not completed benchmarks. We need paired evaluations with and without the skill, comparing verified task success, attempts, scope changes, tokens, tool/CI calls and real usability. Prompt-level rules do not guarantee compliance; deterministic limits require the host harness. Human comprehension should be evaluated with real people where feasible.

## Contribute

If an agent continues researching, creates unnecessary complexity, removes useful information or stops prematurely, share a reproducible case. Improvements, translations, test results and better stopping rules are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) and open an [issue](https://github.com/jaavid/Human-First/issues) or submit a pull request. Smaller evidence-backed improvements are preferred over new layers of process.

Human First builds on the work of many practitioners and open-source authors. See [Acknowledgments](ACKNOWLEDGMENTS.md) and the [source-by-source notes](skills/human-first/references/sources.md). Original project material is available under the [MIT license](LICENSE); upstream projects retain their own licenses.
