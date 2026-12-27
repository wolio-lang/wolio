`.blueprint/04-tasks/T063-benchmark-analysis-report.md`
# T063: Compute paired bootstrap intervals and publish the M06 evaluation report

| Field | Value |
|---|---|
| Milestone | `M06` |
| Priority | `P0` |
| Depends on | T062 |
| Blocks | T201 |
| Acceptance families | BENCH (intervals, negative findings); completes M06 |
| Bounded areas | `benchmarks/analysis`, evaluation documentation |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T063.md` |

## Objective
Analyze the paired workflow dataset reproducibly, publishing acceptance, repair
safety, question quality, human effort, evidence coverage, cost and negative findings.

## Authority
- [BENCHMARK_PLAN](../06-project-management/BENCHMARK_PLAN.md): dataset, arms, protocol and metrics (ADR-014 C11-01/02).
- [DELIVERY_PLAN](../06-project-management/DELIVERY_PLAN.md), [BASELINE-V1](../BASELINE-V1.md): milestone/version scope.
- [ACCEPTANCE_MATRIX](../05-quality/ACCEPTANCE_MATRIX.md) BENCH/A11, [RELEASE_CRITERIA](../05-quality/RELEASE_CRITERIA.md), [EXECUTION_CONTRACTS](EXECUTION_CONTRACTS.md): acceptance, claims, readiness/report rules.
- [EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md): evidence status/trust; [AI_BUG_TAXONOMY](../06-project-management/AI_BUG_TAXONOMY.md): W01–W16 labels.

## Scope and self-contained implementation context
Own `benchmarks/analysis` and evaluation report, consuming T062 raw archives and
independent T060 labels. Reuse BENCHMARK_PLAN metrics; do not implement a second
assurance evaluator. T062 owns execution; T215/T315 own later-version analyses.
No new compiler diagnostic code; invalid archive/unsupported claim fails report check.

## Acceptance criteria
- [ ] Reproduce tables/intervals from saved artifacts with pinned analysis version
  and seed: 10,000-resample paired bootstrap 95% intervals over tasks, keeping all
  seeds/variants clustered within task, across all ten tasks and five arms.
- [ ] Publish acceptance/limitations, safe versus unsafe repairs, FP/FN confusion
  counts/denominators on resolved labels, necessary/repeated questions, business
  decisions, zero-code-review compliance (recording any non-zero human source/diff inspection as a workflow violation per `ADR-015`), and business-only `POST_REVIEW` dispositions separately.
- [ ] Report latency/cost including translation/harness/cleanup and owner-wait
  separately, trusted evidence coverage against independent expected requirements,
  missing/stale/failed/unknown/not_run records and uncertain label counts.
- [ ] Report all WC/WD and named conventional-baseline contrasts; no best-baseline
  selection, selective failure omission or diagnostic-count proxy for correctness.
- [ ] Improvement requires complete data, positive paired correctness 95% lower
  bound and median cost/time <= 2× that baseline; multiplicity/scope limitations
  explicit. Incomplete/undefined comparison is inconclusive.
- [ ] Publish baseline wins, overblocking, failures and negative/inconclusive
  results; these do not block technical release, but missing required evidence does.
- [ ] Compiler/Critic/benchmark success never grants business correctness or G5
  deployment. Training familiarity, ten-task sample and non-determinism limit claims.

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
Depends on T062; blocks T201 alongside T074 and owner V2 gate acceptance. Owner baseline and complete valid raw corpus
are required. No model calls needed for deterministic analysis of saved records.
Report `.execution/reports/T063.md` with archive links, analysis command and claims.
