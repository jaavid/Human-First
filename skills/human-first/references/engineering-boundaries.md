# Engineering boundaries and failure loops

## Ownership test before any new capability

Identify the existing source of truth, runtime owner, orchestrator and consumer. Check actual contracts and configuration. Ask: Is the requested responsibility already provided? Can its existing interface/config solve the issue? Is the failure in the provider, consumer, or handoff? What happens on failure? Avoid duplicate state, lifecycle control and policy ownership. Do not move responsibility across boundaries without an explicit decision and trade-off. Defense in depth is legitimate only when a distinct failure mode/requirement justifies each layer.

Prefer in this order where sufficient: use existing behavior; correct configuration/integration; remove an obstruction; make a localized fix; change architecture only when evidence rules out simpler safe paths. For new dependencies, services, abstractions, orchestration, gates, retries or tests, name the concrete acceptance condition or risk, existing alternatives, and verification. No unsupported fallbacks that mask errors or return false success. Do not delete existing safeguards unless their required protection is preserved by a verified alternative.

## Change impact and regression containment

Before a permanent fix, trace the affected contract and direct consumers: inputs/outputs, configuration, state, failure propagation and operational owner. Check the smallest relevant regression surface; do not audit the entire system by default. When safe and feasible, capture a failing check before the fix and confirm it passes after it. If reproduction is unavailable, identify the strongest alternative evidence and label the gap. A fix that causes a new essential regression is not success. Revert or contain unsuccessful changes safely rather than stacking speculative patches. Do not revert unrelated user changes or execute destructive rollback without authority. Review loops use the shared budget in problem-solving.md.

## Debugging

1. Reproduce or obtain reliable observed failure. Compare actual vs expected. Trace across boundaries with targeted logs and exact error evidence; distinguish symptom from cause.
2. Form a falsifiable hypothesis and predict test outcomes. Run a focused experiment. Change one material factor where feasible; avoid confounded tests. Do not patch blindly. Safe incident containment may precede full diagnosis, but is labeled mitigation rather than a permanent fix.
3. Fix at the correct owner, preserve required behavior, and verify the original operation plus affected failure modes. Check repeated attempts for accidental scope expansion; after two failed distinct fixes invoke the circuit breaker in problem-solving.md.
4. Keep CI/build activity proportional; batch related changes when appropriate. Do not skip required tests or bypass safety/approval controls. Avoid repeated heavy pipelines that add no evidence.

## Regression case: database migrations and backups

Generalized example: a migration runner accumulates backup-management responsibility and additional checks instead of reliably migrating. The agreed architecture assigns backup policy to the deployment platform and schema migrations to the application migration runner. This example does not prescribe that split for every architecture.

Outcome: the intended migration applies to the target database; genuine migration failure is visible. Non-goals: build backup orchestration inside the migration runner, duplicate platform backup policy, invent extra gates or redesign unrelated services. Owner: deployment platform for configured backup policy; application migration runner for applying schema changes; deployment orchestrator for sequencing according to the agreed policy.

Investigate: existing deployment policy, actual migration command, exit status, target database identity, migration state, relevant schema check, application compatibility, and the actual blocker. Verify backup/recovery prerequisites through the existing owner if required; do not assume configuration alone proves recoverability. If the agreed policy requires pre-deployment recovery readiness and it is not verified, block unsafe execution or report the gap rather than silently bypassing it or rebuilding backup management in the migration runner.

Acceptance (adapt to actual architecture and approved environment): run the intended migration through its supported path; confirm intended migration state and schema against the correct database; ensure failure propagation and relevant app startup/health checks; preserve required backup and recovery controls. Use a safe staging/test target where possible and obtain required authorization before production or destructive changes. A passing shell wrapper, green CI, backup success, extra logging or a running container alone is insufficient. Remove obsolete duplicate checks only after confirming they are not the sole protection. Stop after acceptance; put independent improvement ideas outside scope.
