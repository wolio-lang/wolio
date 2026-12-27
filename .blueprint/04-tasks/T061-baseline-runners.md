`.blueprint/04-tasks/T061-baseline-runners.md`
# T061: Implement isolated Wolio, Go, Rust and TypeScript benchmark runners

| Field | Value |
|---|---|
| Milestone | `M06` |
| Priority | `P0` |
| Depends on | T060 |
| Blocks | T062 |
| Acceptance families | BENCH (equivalent capabilities and budgets) |
| Bounded areas | `benchmarks/runners` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T061.md` |

## Objective
Implement the reusable isolated five-arm workflow runner and independent scoring
harness with reproducible budget enforcement and redacted raw telemetry.

## Authority
- [BENCHMARK_PLAN](../06-project-management/BENCHMARK_PLAN.md): dataset, arms, protocol and metrics (ADR-014 C11-01/02).
- [DELIVERY_PLAN](../06-project-management/DELIVERY_PLAN.md), [BASELINE-V1](../BASELINE-V1.md): milestone/version scope.
- [ACCEPTANCE_MATRIX](../05-quality/ACCEPTANCE_MATRIX.md) BENCH/A11, [RELEASE_CRITERIA](../05-quality/RELEASE_CRITERIA.md), [EXECUTION_CONTRACTS](EXECUTION_CONTRACTS.md): acceptance, claims, readiness/report rules.
- [EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md): evidence status/trust; [AI_BUG_TAXONOMY](../06-project-management/AI_BUG_TAXONOMY.md): W01–W16 labels.

## Scope and self-contained implementation context
Own `benchmarks/runners`; use conventional strict Go/Rust/TypeScript tools and
Wolio CLI/local profile-4 services from T044 (including T047). Reuse T025 admission,
T046 authority and T032 evidence. Keep scoring/hidden oracle outside candidate
write rights. No new compiler crate/dependency or Wolio semantic implementation.
T062 owns measured runs, T063 analysis; T215/T315 extend this harness later.

## Acceptance criteria
- [ ] Five-arm smoke checks prove equivalent semantic requirements, authentic
  scripted-owner answer access, oracle specification, docs and tool permissions.
- [ ] WC retains the same owner obligations without third-party attachments; WD
  attaches equivalent metadata. Baselines may use normal validation/test libraries.
- [ ] Pin model/settings/tools/hardware/pricing and enforce frozen token/tool,
  three-repair/ten-minute ceilings; record question/decision/review/intervention counts.
- [ ] Record deterministic paired arm order, evaluator seeds/inputs, immutable
  corpus IDs, actual output, cost, latency, required evidence and all failure states.
- [ ] Reject mismatched input hashes, unpinned settings, swapped writable harness,
  hidden-test leakage and guest self-published pass; cancel/quota/crash cleanup tested.
- [ ] Unavailable required tool/host/model/service is blocked/not_run; a denial
  test can pass without making the missing positive workload pass.
- [ ] Primary M06 uses interpreter/local descriptors, no T053/T071/T309 dependency.
  Native stratum is optional only when T053 really exists; keep results separate.

## Compatibility and limitations
Dataset `workflow-v1-r3` replaces the four-arm V1 design; no schema/language/ABI or
persisted-data change. Compare strict Go/Rust/TypeScript, Wolio core and Wolio with
equivalent domain contracts; all receive the same requirements, oracle, decisions,
tool access and budget. Compiler diagnostics or Critic success are not business
correctness. V1 planning/denial tests do not execute live payments, Decimal, Git
package management or V3 services. Human source/diff/implementation code review and deployment authority are strictly excluded (`ADR-015`).

## Verification
For changed Rust runner/validator code run common fmt/clippy/workspace tests.
For dataset/report-only edits validate manifests, labels, arm parity, hidden-test
isolation, recorded inputs and the task-specific acceptance above. Store commands,
exit codes, hashes and limitations in this task's `.execution/reports/Tnnn.md`
(using its actual ID). These are implementation-time requirements, not checks run
by this documentation amendment. Missing prerequisites never permit simulated pass.

## Dependencies and open items
Depends on T060; blocks T062. Owner baseline acceptance, installed strict baseline
toolchains, protected host/evaluator/controller, model access and budget for end-to-end
smoke runs are required. No production credentials. Report `.execution/reports/T061.md`.
