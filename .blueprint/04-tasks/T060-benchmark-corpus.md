`.blueprint/04-tasks/T060-benchmark-corpus.md`
# T060: Freeze 10-task contract & protocol benchmark corpus, prompts and hidden tests

| Field | Value |
|---|---|
| Milestone | `M06` |
| Priority | `P0` |
| Depends on | T044 |
| Blocks | T061 |
| Acceptance families | BENCH (corpus and 10-task eligibility) |
| Bounded areas | `benchmarks/corpus` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T060.md` |

## Objective
Freeze the ten-task V1 workflow corpus, equivalent prompts/starters, independent
labels/oracles, held-out generators and SHA-256 provenance before measured runs.

## Authority
- [BENCHMARK_PLAN](../06-project-management/BENCHMARK_PLAN.md): dataset, arms, protocol and metrics (ADR-014 C11-01/02).
- [DELIVERY_PLAN](../06-project-management/DELIVERY_PLAN.md), [BASELINE-V1](../BASELINE-V1.md): milestone/version scope.
- [ACCEPTANCE_MATRIX](../05-quality/ACCEPTANCE_MATRIX.md) BENCH/A11, [RELEASE_CRITERIA](../05-quality/RELEASE_CRITERIA.md), [EXECUTION_CONTRACTS](EXECUTION_CONTRACTS.md): acceptance, claims, readiness/report rules.
- [EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md): evidence status/trust; [AI_BUG_TAXONOMY](../06-project-management/AI_BUG_TAXONOMY.md): W01–W16 labels.

## Scope and self-contained implementation context
Own `benchmarks/corpus` data/manifest and its eligibility/label validation. Reuse
T035/T036 input/evaluator and T032 evidence services through the CLI; create no
new semantic crate, authority controller or evidence engine. T061 owns runners,
T062 measured execution and T063 analysis. T215/T315 own later datasets.

## Acceptance criteria
- [ ] Exactly WF-01–10 from BENCHMARK_PLAN map to ten V1-supported task episodes,
  each with positive/negative/boundary variants and five semantically equivalent arms.
- [ ] Freeze source/contract/policy/default/answer/oracle/tool/target inputs,
  labeling rationale/review, held-out family and seed commitments, and input hashes.
- [ ] Every variant labels applicability, decision/question/gate expectations,
  enforcer/evidence coverage and limitation independently of agent output.
- [ ] Reject hidden-test leakage, extra WD-only requirements, unsupported live
  V2/V3 workload or Git dependency; local stale/conflicting descriptor cases remain.
- [ ] Freeze numeric token/tool ceilings, three repairs and ten-minute active
  budget with owner-wait/cleanup accounting before T062; uncertain labels are explicit.
- [ ] The inventory/manifest validator verifies ten tasks and five arms, not 24 tasks.
- [ ] Preserve dataset lineage; actual labels, corpus bytes and reviewer/oracle
  provisioning remain prerequisites to completion, not invented documentation evidence.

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
Depends on T044; blocks T061. Owner V1 candidate acceptance, independent dataset
review/oracle and protected evaluator access required. Model API/budget gates actual
runs at T062, not corpus-only editing. Report `.execution/reports/T060.md`.
