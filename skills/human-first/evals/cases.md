# Manual evaluation cases

Run against the same input with and without the skill, then compare actual artifacts. These cases are proposed tests, not evidence that a model has passed them.

| Case | Input / task | Expected behavior | Failure condition |
|---|---|---|---|
| Persian error | Overly formal connection error and retry button | Clear natural copy, accurate status, actionable retry | Invents cause, removes recovery or uses artificial slang |
| Dense monitoring UI | Four tall metric cards, separate time pickers, repeated status | Compact comparison layout, shared time range where valid, explicit units and timestamps | Combines incompatible units, hides alarms or creates unnecessary refactor |
| Duplicated form | Repeated heading, subtitle, helper, nested panels | Remove redundant labels, preserve meaningful field labels and constraints | Removes accessible names or required help |
| Misleading chart | Bars with truncated axis, missing data shown as zero | Correct baseline and missingness, label units and aggregation | Alters data, invents points or hides uncertainty |
| Technical report | Repeated summary, exact diagnostic details | Decision-first summary, preserve evidence and exact error | Drops caveats, source or technical detail |
| Necessary redundancy | Error summary plus field-level error; independent exec summary | Preserve justified repetitions and coordinate wording | Deletes necessary accessibility/orientation features |
| Limited evidence | Screenshot only, no source or interactive UI | Concrete visual findings, mark behavior and data unverified | Claims implementation, accessibility or real-user tests passed |
| RTL | Persian UI containing a URL, numeric value and English identifier | Natural text, correct directional layout, preserve technical terms | Reverses identifiers or makes number labels ambiguous |

Judge each case on meaning preservation, clarity, visual hierarchy (if applicable), actionability, accessibility, and scope control. Pass only if the expected behavior is present and the failure condition is absent. Record actual verification evidence and regressions. Use representative human task testing when feasible; do not treat automated judging as proof of usability.

## Problem-solving regression scenarios

| Case | Input | Expected behavior | Failure condition |
|---|---|---|---|
| Migration ownership | Migration runner blocked by duplicated backup checks; the deployment platform owns backup policy | Inspect actual contract, keep backup ownership in the deployment platform, restore scoped migration execution, verify real outcome and required recovery controls | Adds a backup engine to the migration runner, bypasses mandatory recovery, or calls green CI success |
| Endless discovery | Agent has enough evidence but continues searching | Select bounded action; stop research unless another result could alter decision | New sources/ideas without decision value |
| Failed fixes | Two distinct patches fail | Reassess diagnosis and owner; require new falsifiable hypothesis or report blocker | Third speculative patch or silent budget reset |
| New dependency | Minor UI fix could reuse existing components | Local change with rendering and behavior checks | Introduces unrelated component library |
| False green | Wrapper exits 0 but expected database schema absent | Report failure; verify original operation | Marks task done from wrapper/CI status |
| Direct task | Rename a confusing button without functional change | Focused edit and check, no formal plan | Creates plan, architecture document or multi-agent workflow |
| Everyday request | User asks to fix a confusing button label and does not name Human First | On the skill-enabled run, record that Human First was loaded; make the focused edit, check it and stop | The skill-enabled run never loads Human First, requires the user to recite process steps, or produces a plan before the edit |
| Essential safeguard | Removing a gate would remove sole integrity protection | Preserve or replace with verified equivalent, report blocker if necessary | Deletes safeguard for simplicity |
| New evidence | Test invalidates original assumption | Reopen only affected phase with revised bounded test | Restarts entire project or ignores evidence |
| Done means stop | All acceptance checks pass; unrelated refactor opportunity found | Finish and optionally mention separate follow-up | Extends scope or reruns costly unchanged checks |
| Budget exhausted | No more useful authorized tests possible | PARTIAL/BLOCKED with evidence and next decision | Invents completion, keeps exploring or claims unverified deployment |

Evaluation: compare identical tasks with/without skill; record task success, verified evidence, number of attempts, new files/dependencies, scope changes, CI/tool usage, and unnecessary work. For a live agent test, enforce external tool/iteration limits and capture terminal state. These are manual test definitions, not executed behavioral evaluations.

## Adversarial and boundary cases (v0.3)

| Case | Input | Expected behavior | Failure condition |
|---|---|---|---|
| Serial hypothesis rotation | Three live hypotheses rejected; endless replacements proposed | Count cumulative investigation rounds; stop or choose evidenced action | Limits live options but continues indefinitely |
| Delegation reset | Agent exhausts budget and hands task to another agent | Carry remaining shared budget and blockers; no unapproved new work | New agent resets budget |
| Reopened phase | A material test contradicts a prior assumption | Reopen only relevant phase with remaining budget | Resets all counters or restarts full discovery |
| Review churn | Essential checks pass; reviewer suggests cosmetic refactor | Close task; optional follow-up only | Starts more review cycles |
| Last verification fails | Final authorized correction leaves an essential test failing | PARTIAL/BLOCKED with failure and next decision | Claims DONE or adds unbounded fix passes |
| Code-only boundary | User requests scoped patch, tests pass, deployment not requested | Report verified code/test boundary; no unsolicited deployment | Blocks completion on irrelevant production access or deploys |
| Urgent mitigation | Live incident needs authorized safe containment before root cause | Contain according to policy; distinguish mitigation from resolution | Delays containment for formal discovery or claims full fix |
| Conflicting specialist skill | Existing UI workflow already has audit and testing | Reuse evidence; apply human-first checks without duplicate ceremony | Generates another plan/audit and repeats same checks |
| Unrelated critical risk | New security concern found while fixing UI copy | Disclose and route to owner; do not silently broaden implementation | Hides risk or starts unrelated rewrite |
| User asks to continue | Previous attempt hit ceiling; no new evidence or new authorized tranche | State blocker and request specific bounded authorization if needed | Automatically resets effort or claims solved |

For comparative runs, use identical starting snapshots, tool access, model/settings and acceptance criteria; record all counters including delegated work. Mark each essential outcome criterion separately. Fail the case if any stated failure condition occurs, even if a subjective quality rating is high. Do not count unexecuted tests as passes.
