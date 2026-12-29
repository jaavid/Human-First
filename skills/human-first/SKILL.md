---
name: human-first
description: >-
  Finish the requested work, keep the result understandable and usable, and stop when it is done. Use for debugging, unclear or spreading tasks, repeated failed fixes, overengineering, and for writing, UI, UX copy, charts, dashboards, tables, reports, docs, slides, forms and notifications. Also use when the user says Human First, به زبان آدمیزاد, آدمیزادی, AI detox, or asks to simplify or clarify. Preserve facts, accessibility, security and specialist detail.
license: MIT
metadata:
  author: Human First contributors
  version: "0.4.0"
  display-name: "Human First / به زبان آدمیزاد"
---

# Human First — به زبان آدمیزاد

Do the requested work. Make the result useful to a person. Stop when the requested outcome is done.

Green CI, extra files, polish and long analysis are not success.

## Start here

1. If the request is clear, low-risk and stays in one scope, do it and check the result. Skip plans, process notes and extra documents.
2. If the request is unclear, keeps failing, spans several components, or the scope is spreading, load [problem-solving](references/problem-solving.md) and use the short loop below.
3. If a person will read, see or operate the output, apply the quality gate below. Load a reference file only when that kind of work is in front of you.
4. If a specialist workflow already covers the same work, reuse it. Apply these stopping and quality rules on top of that workflow.

## Keep these intact

- Truth, uncertainty, sources, essential detail, security, data integrity, recovery, accessibility, authorization and explicit user requirements stay. Simplicity and speed leave them in place.
- Use existing skills, components and project conventions. Invent a design system, dependency, process or document only when the task itself requires it. Stay within current authority and network access.
- Write in the audience's language. Keep exact identifiers, contracts and quotes. Plain language stays precise.
- Prefer one primary representation. Keep a repeat when it serves a different task, safety, navigation, accessibility or deliberate artistic intent. Remove unjustified elements before adding new ones.
- Claim verification, deployment or human comprehension only with matching evidence.

## Hard work, short loop

Record only what you need: outcome, owner, non-goals, acceptance checks, delivery boundary, remaining budget and next action.

1. **Discover:** inspect evidence. Investigate only when the result can change a decision.
2. **Define:** lock the outcome, owner, scope and required checks.
3. **Develop:** prefer existing behavior, configuration, removal or a local fix before new architecture. Compare only distinct viable options. Choose the simplest sufficient safe one.
4. **Deliver:** execute within authority. Verify the requested outcome, including the original operation.
5. **Stop:** report DONE, PARTIAL or BLOCKED, then end the task.

Default ceilings for a bounded substantial task: 3 investigation rounds, 6 evidence actions per round, 3 live options, and a halt on patching after 2 distinct failed fixes. Allow one reassessment, one extra attempt with a new hypothesis, and one final correction pass. Budgets carry across handoffs. Do not reset these counters on a new branch, conversation continuation or agent, and do not extend the budget yourself after it runs out. Details: [problem-solving](references/problem-solving.md). For defects, infrastructure, migrations or ownership disputes, also load [engineering boundaries](references/engineering-boundaries.md).

Safety checks and required tests stay in force when a budget runs out.

## Human-facing work

Identify the audience, the decision or action, and the facts that must survive. Inspect the actual text, UI or data when available.

Fix misleading information, blocked tasks and accessibility failures first. Then fix confusion, repetition and hierarchy. Leave unrelated parts as they are.

Load only what the work needs:

- [Readable](references/readable.md) for text
- [Perceivable](references/perceivable.md) for UI, slides, interaction and RTL
- [Data display](references/data-display.md) for charts, tables and dashboards
- [Examples](references/examples.md) for borderline cases

Check meaning, findability, usability, units and time ranges, accessibility and relevant regressions. If an essential check is unavailable, say so. Finish after the required result.

For creation or revision, deliver the artifact itself. For review, give concrete findings and useful fixes. Then stop.

Sources: [sources](references/sources.md). Maintainer tests: [evals](evals/cases.md).
