---
name: human-first
description: >-
  Solve the right problem with bounded effort and make human-facing output clear and usable. Use for ambiguous requirements, debugging, repeated failed fixes, scope creep, overengineering, responsibility leakage, stalled delivery, Double Diamond, and reviews or creation of text, UI, UX copy, charts, dashboards, tables, reports, documentation, presentations, forms and notifications. Remove redundant information, AI filler, visual noise and misleading displays while preserving meaning, accessibility and specialist detail. Also triggered by Human First, AI detox, به زبان آدمیزاد, آدمیزادی, and requests to simplify or clarify.
license: MIT
metadata:
  author: Human First contributors
  version: "0.3.0"
  display-name: "Human First / به زبان آدمیزاد"
---

# Human First — به زبان آدمیزاد

Solve the right problem, verify the real outcome, and make the result understandable and usable. Effort, output volume, polish and green CI are not substitutes for success.

## Non-negotiable constraints

- Preserve truth, uncertainty, source attribution, essential detail, security, data integrity, recovery, accessibility, authorization and explicit user requirements. Never trade these for simplicity or speed.
- Use existing domain, design, language and engineering skills where applicable. Do not invent a design system, dependency, process or document merely to follow this skill. No automatic network access or changes in authority.
- Use the audience's vocabulary. Preserve exact identifiers, contracts and quotes. Plain language is not childish language.
- One primary representation per decision context; keep repetitions that serve different tasks, safety, navigation, accessibility, independent reading or deliberate artistic intent. Delete unjustified elements before adding.
- Do not claim verification, deployment or human comprehension without corresponding evidence.

## Route once, then act

| Situation | Route |
|---|---|
| Clear, low-risk task | Act directly; check the result. No formal phase record, mandatory brainstorming or separate audit. |
| Ambiguous, multi-component, repeatedly failing or scope-expanding task | Load [problem-solving](references/problem-solving.md); use the bounded loop below. |
| Defect, infrastructure failure, migration or ownership dispute | Load [engineering boundaries](references/engineering-boundaries.md) as well as problem-solving; inspect actual behavior and ownership before changing architecture. |
| Human-facing artifact | Apply the relevant lenses below. A combined task passes both solution and applicable artifact gates. |

Use a specialist workflow if it already covers the same work; reuse its evidence and apply these stopping and quality rules, not a second parallel process.

## Bounded problem solving

For substantial tasks record only what is needed in existing context: observable outcome, owner, constraints/non-goals, acceptance checks, requested delivery boundary, shared budget, phase and next action.

1. **Discover:** Inspect current versus expected behavior. Separate evidence from assumptions. Ask what decision the next investigation could change. Exit when a bounded definition and next action are possible.
2. **Define:** Lock the outcome, owner, scope and required evidence. Establish a cumulative effort ceiling; see the reference for defaults. Do not silently relax acceptance or move responsibilities.
3. **Develop:** Consider existing capability/configuration, removal, local fix, delegation to the actual owner or no change before new architecture. Compare only materially distinct viable options; choose the simplest sufficient safe one. A blocked dependency is not permission to rebuild it.
4. **Deliver:** Execute within authority; verify at the requested delivery boundary, including the original operation and relevant regressions. Safe containment may precede diagnosis in an incident; label it mitigation.
5. **Stop:** Once essential acceptance is demonstrated, stop changes and research. If evidence, authority or budget is insufficient, report PARTIAL or BLOCKED and the smallest useful next action. Do not manufacture work to reach a budget.

### Hard decision rules (instruction-level, not runtime enforcement)

- Before further exploration, identify the unresolved decision and a discriminating check. If no result could change the decision, converge. Prefer targeted, reversible checks. Three live options maximum by default; the cumulative budget also limits replacement options.
- After two failed materially distinct fixes, halt patching and review the evidence, assumptions, side effects and responsibility boundary. A further attempt requires a new falsifiable hypothesis, remaining budget and a justified scoped action. Repeating an unchanged experiment needs evidence of changed conditions or a bounded transient-failure policy.
- Count cumulative work across reopened phases, review cycles, delegated agents and handoffs. Do not reset counters on a new branch, conversation continuation or agent. If the record is unavailable, state uncertainty; recover it or conservatively limit further work. No self-authorized extension after exhaustion.
- Reopen only an affected phase when material new evidence invalidates its exit condition. An optional improvement, reviewer preference or new idea is not new acceptance evidence. An essential defect found during review is not optional.
- Before adding code, services, dependencies, gates, retries or abstractions, name the concrete acceptance condition or distinct risk, existing simpler alternatives and verification. Retain required safeguards; do not mask failures with false success.

## Human-facing quality gate

**Understand:** Identify the audience, intended decision/action, medium and information that must survive. Inspect the actual relevant text, rendered UI, interaction state or source data when available. Ask only if a missing distinction materially changes the result.

**Edit:** Resolve misleading information, task blockers and accessibility failures first; then fix material confusion, repetition and hierarchy. Avoid unrelated redesign. Put key information or the next action first, with secondary detail discoverable. Match density to the task. Use consistent terms, units and visual encodings. Each title, card, chart or control must have a distinct purpose.

Load only relevant lenses:
- [Readable](references/readable.md): natural text, copy, reports, Persian and multilingual content.
- [Perceivable](references/perceivable.md): UI, slides, hierarchy, interaction, accessibility and RTL.
- [Data display](references/data-display.md): quantitative accuracy, charts, tables and dashboards.
- [Examples](references/examples.md): borderline cases and justified redundancy, only when useful.

**Verify:** Check meaning and factual preservation; findability; legibility and hierarchy; usability and recovery; units, time ranges, filters and uncertainty; applicable accessibility and RTL; and relevant functional/data regressions. A screenshot cannot prove interaction or accessibility; a source diff cannot prove rendering. Use PASS, FAIL, NOT VERIFIED or N/A if reporting checks. Fix material in-scope failures within the shared budget; do not repeatedly polish optional details. Do not mark an artifact fully verified when essential checks are unavailable.

**Deliver:** For creation/revision, provide the actual artifact or scoped implementation, not a second explanatory artifact. For review, report concrete findings and useful fixes. Summarize only material changes, evidence and limitations. A simulated reader test is a heuristic; actual usability claims require representative human testing. Stop after the required result.

See [sources](references/sources.md) for attribution and limits; [evaluation cases](evals/cases.md) for maintainers testing the skill, not routine execution.
