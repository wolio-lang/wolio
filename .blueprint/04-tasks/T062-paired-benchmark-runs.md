`.blueprint/04-tasks/T062-paired-benchmark-runs.md`
# T062: Execute five paired seeds per task across five arms and archive raw records

| Field | Value |
|---|---|
| Milestone | `M06` |
| Priority | `P0` |
| Depends on | T061 |
| Blocks | T063 |
| Acceptance families | BENCH (complete runs including failures) |
| Bounded areas | `benchmarks/results` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T062.md` |

## Objective
Execute the ten-task × five-seed × five-arm paired workflow campaign (250 primary
runs) and archive every scheduled cell, actual input, transcript and outcome.

## Authority
- [BENCHMARK_PLAN](../06-project-management/BENCHMARK_PLAN.md): dataset, arms, protocol and metrics (ADR-014 C11-01/02).
- [DELIVERY_PLAN](../06-project-management/DELIVERY_PLAN.md), [BASELINE-V1](../BASELINE-V1.md): milestone/version scope.
- [ACCEPTANCE_MATRIX](../05-quality/ACCEPTANCE_MATRIX.md) BENCH/A11, [RELEASE_CRITERIA](../05-quality/RELEASE_CRITERIA.md), [EXECUTION_CONTRACTS](EXECUTION_CONTRACTS.md): acceptance, claims, readiness/report rules.
- [EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md): evidence status/trust; [AI_BUG_TAXONOMY](../06-project-management/AI_BUG_TAXONOMY.md): W01–W16 labels.

## Scope and self-contained implementation context
Own `benchmarks/results` and run/archive validation; consume frozen T060 dataset and
T061 harness, no compiler changes or new diagnostic codes. Paired arm order comes
from recorded seeds; hidden acceptance runs only in protected post-run scoring.
T063 alone owns comparative analysis/claim publication.

## Acceptance criteria
- [ ] All 10 × 5 × 5 = 250 scheduled primary cells have verifiable hashes and
  records; task completion additionally requires actual execution of required cells.
- [ ] Each record binds case/variant/seed/arm/order, full input closure, model/tool
  versions, answers/authority receipts, repair transcript, label verdicts, evidence
  children, token/tools/time/cost and limitations; redact secrets and private data.
- [ ] Retain compile errors, timeout, exhausted repair, unsafe repair, unresolved
  or invalid choices and unsupported-target outcomes; no selective seed replacement.
- [ ] Missing infrastructure is not_run/blocked, distinct from candidate failure;
  an incomplete campaign cannot pass completion or produce improvement claims.
- [ ] Corpus mutation, unknown seeds, missing/duplicate cells or hidden-test
  leakage fail archive validation. Infrastructure reruns retain originals separately.
- [ ] Archive actual held-out inputs and fault schedules for replay; no promise of
  deterministic regeneration from an external model alone.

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
Depends on T061; blocks T063. Owner baseline, pinned five toolchains, protected
harness/host, real model credentials/access and approved budget for 250 primary
runs are execution prerequisites. Missing access is recorded in `.execution/blockers/`;
never fabricate results. Report `.execution/reports/T062.md` with archive manifest.
