# Bounded problem solving — Double Diamond + Stop

The four Double Diamond phases separate discovering/defining the problem from developing/delivering the solution. STOP, budgets and exit checks are Human First additions. For an obvious low-risk task, compress this to one focused action and verification. Do not turn the process itself into a deliverable.

## Phase transitions

| Phase | Necessary work | Exit condition |
|---|---|---|
| Discover | Observe current vs expected; inspect actual evidence, constraints, known decisions and owners. | Enough evidence to define the gap and a useful next action; material unknowns stated. |
| Define | State outcome, delivery boundary, owner, non-goals, risk, acceptance and effort ceiling. | Small falsifiable set of essential criteria, scoped owner and shared budget. |
| Develop | Compare genuinely distinct viable options, including existing behavior/configuration, removal, delegation or no change. | Simplest sufficient safe option selected; reasons for rejecting materially simpler options known. |
| Deliver | Execute scoped action; verify requested outcome and affected failure/regression paths. | Acceptance demonstrated, or precise outstanding check/blocker recorded. |
| Stop | Return DONE, PARTIAL or BLOCKED. Separate optional opportunities. | No further changes/research under this task without material invalidating evidence or authorized new scope. |

Exit as soon as the condition is satisfied, even before the budget ceiling. Reopen only the affected phase on material contrary evidence. Preserve scope, evidence, remaining budget and attempts. Do not force divergence for obvious fixes or block urgent authorized containment on full diagnosis. Containment is not permanent resolution.

## Shared effort ceiling

For substantial tasks use explicit user/owner constraints first. Otherwise start with the following conservative Human First defaults for a bounded task, not a universal productivity metric:

| Counter | Default ceiling |
|---|---:|
| Decision-oriented investigation rounds (cumulative across Discover/Define/Develop and reopened phases) | 3 |
| Targeted evidence actions per investigation/reassessment round | 6 |
| Live hypotheses/options | 3 |
| Failed materially distinct fixes before circuit breaker | 2 |
| Reassessment rounds after circuit breaker | 1 |
| Additional fix attempts after reassessment | 1, only with new falsifiable evidence and remaining authority/budget |
| Final review correction passes | 1, followed by verification of affected criteria |

An investigation round answers one specific decision question through a bounded set of relevant reads/checks; it is not every individual tool call. Count additional rounds when the decision question changes or a bounded check set is exhausted. An evidence action is a targeted read/search/test or delegated equivalent; count distinct actions even if batched. The six-action default applies to each investigation/reassessment round unless a different finite limit was set before work. Set separate finite build/test/tool ceilings for expensive or repeated execution as appropriate. Do not hide open-ended browsing or subagent activity inside a round. A fix attempt is a materially distinct intervention tested against the failed outcome; failed verification counts even when CI passes. A final review pass addresses identified material defects only. A failed essential check after the last allowed pass is PARTIAL/BLOCKED, not DONE.

A large authorized task may need a different ceiling. Set it before execution using the task's size, risk and explicit constraints. If exhausted, stop and request a new owner-authorized bounded tranche, or report a useful partial result. Do not self-authorize extension, rename rounds, split the same issue into artificial tasks or reset on a new phase, branch, handoff, delegation or repeated 'continue'. A genuinely new requested outcome may have its own budget; carry prior evidence and open blockers forward. Required safety/verification checks are not waived by a budget. If an essential check cannot be done within it, do not claim completion. Urgent authorized containment follows the relevant incident policy.

A budget is a ceiling, not a quota. For each additional check: name the decision, prediction and action for possible results. Stop if none could materially change the next step. Prefer independent evidence and high-information reversible tests. Avoid repeated searches/CI runs with no changed input or bounded transient-failure hypothesis. After two failed distinct fixes, freeze patching; examine evidence, architecture/owner, side effects, and whether earlier changes should be safely reverted. Continue only on a new evidence-backed falsifiable hypothesis, not a cosmetic variation. If no safe discriminating action remains, report the blocker.

## Scope and ownership

Separate each discovered item into: required for current acceptance, existing mandatory constraint, or optional follow-up. Only the first two may enter the current task; material scope/ownership changes require appropriate authorization. An unrelated critical risk should be disclosed and routed to its owner; do not silently implement an unrelated project. Never weaken security, accuracy, accessibility, integrity or recovery to simplify. Treat reviewer comments as evidence to assess against acceptance, not automatic new requirements. A failing relevant regression is an essential defect, not polish.

For debugging/architecture use the [engineering boundaries](engineering-boundaries.md) reference. Reuse an existing specialist workflow and evidence rather than running this one twice.

## Minimal state and acceptance

Keep a compact record in the existing issue/PR/session only for substantial tasks. Record outcome, delivery boundary (e.g. diagnosis, code, merged change, deployed runtime), owner/non-goals, essential acceptance criteria, phase, shared ceilings and used counters, evidence, next action. Reuse existing records on handoff. No new service, state store or mandatory report is needed.

For each criterion distinguish PASS (direct evidence at required boundary), FAIL, NOT VERIFIED and N/A (with rationale when needed). Do not change criteria merely because a test fails. Evidence at a lower boundary (diff, unit test, CI, merge, deployment) cannot establish a higher-boundary outcome (correct runtime behavior, user success). If the request is a code-only change, runtime deployment is not automatically required; state what has actually been verified. In operational debugging, the actual target operation is the criterion unless the user requested diagnosis only.

- DONE: all essential checks for the requested boundary demonstrated; no material in-scope blockers. Stop; optional ideas may be mentioned separately if useful.
- PARTIAL: useful portion completed, but an essential check or requested stage remains unverified or failed. State impact, evidence and next action.
- BLOCKED: no safe, authorized, meaningful next action within budget. State the blocker and smallest decision/check needed to resume.

Use A3-style gap reasoning, Shape Up's appetite/circuit breaker and PDCA-style verification as complementary tools, not sequential ceremony. These are instructions to an agent, not a deterministic execution engine.
