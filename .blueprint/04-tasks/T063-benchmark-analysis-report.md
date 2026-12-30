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

## Revision 3.0 Session 10 nineteen-metric analysis (`M01`–`M19`), seven-arm contrasts, `B-RULE-01`/`B-RULE-02`, and conjunctive non-regression gate (`ADR-020` / `ADR-024`)

- **Prior boundary:** 10,000-resample paired bootstrap 95% intervals over 10 tasks × 5 arms (`250` runs) with single-dimension correctness + `<= 2×` cost/time improvement threshold (`C48-02`).
- **New boundary:** Upgrades `benchmarks/analysis` and the M06 evaluation report per `ADR-024` and `BENCHMARK_PLAN` `r4` to analyze all **7 primary arms** (`350` primary runs: `WC`, `WD`, `GO`, `RUST`, `TS`, `SPARK`, `OAC`, plus separate non-blocking tables for optional `formal-r4` `WF`, `OAC-TS`, and native-V1 strata) across all **19 metrics (`M01`–`M19`)** using deterministic 10,000-resample task-clustered paired bootstrap 95% intervals; publishes **every predeclared pairwise contrast** (`WC`/`WD` vs each of `GO`, `RUST`, `TS`, `SPARK`, `OAC`; `WD` vs `WC`; `RUST` vs `OAC` governance-isolation contrast; and `WF` vs `SPARK`/`WC`/`WD` when `formal-r4` runs) with zero best-baseline cherry-picking; enforces **`B-RULE-01`** (fails report validation if any diagnostic/lint/Critic count is used as a correctness metric; raw diagnostic counts permitted solely as `non_correctness_telemetry: true`), **`B-RULE-02`** (blocks any victory/improvement claim unless all five freeze SHA-256 manifests verified prior to execution and 100% of scheduled cells executed), and the **`C48-02` conjunctive non-regression gate** (positive 95% CI lower bound on `M01` / zero-code-review valid acceptance + strict non-regression and zero hard-invariant violations on `M05`/`M06`/`M11`/`M14`/`M18`/`M19` + median `M15` time & `M16` cost `<= 2×` the named baseline + explicit multiplicity disclosure); and publishes all baseline wins (explicitly including `SPARK` V1 pure deductive-proof wins when `M07-F` is not in core `M06`, and `GO`/`TS` speed/token wins), right-censored survival times, amortized cost per valid accepted episode, 3-table FP/FN matrices (`uncertain` excluded & counted), and pretraining-familiarity limitations.
- **Owner:** `T063` (`benchmarks/analysis`, report validator, `.execution/reports/T063.md`).
- **Excluded owner:** Does not alter `T060` labels/corpus, execute `T061`/`T062` runs, implement a second evidence engine (`T032`), own V2/V3 reports (`T215`/`T315`), or grant `G4-TOOLCHAIN` / `G5` deployment authority.
- **Dependency:** Depends on `T062`; blocks `T201` (alongside `T074` and owner V2 gate acceptance; unchanged).
- **Diagnostic/response:** No new compiler diagnostic codes; analysis validator fails closed on missing freeze hashes (`S10-01`), diagnostic-count correctness proxies (`S10-02`), incomplete campaign claims (`S10-12`), omitted pairwise contrasts, `$0` fallback for missing pricing, or hidden-oracle/obligation denominator shrinking (`S10-05`).
- **Evidence:** Deterministic pinned analysis script digest, bootstrap RNG seed, all five verified freeze SHA-256 digests, full 7-arm × 19-metric tables & CIs, and negative-finding register in `.execution/reports/T063.md`.
- **Acceptance impact:** Extends `BENCH` and `A11-12` with `S10-01`, `S10-02`, `S10-04`, `S10-06`, `S10-07`, `S10-08`, `S10-09`, `S10-10`, `S10-11`, and `S10-12` report verification tests.
- **Prerequisites:** Accepted revision-3.0 baseline and complete, hash-verified `T062` 350-cell raw archive (zero external LLM calls required during deterministic analysis).
- **Compatibility rule:** Preserves technical-release independence from negative comparative results (`RELEASE_CRITERIA`), zero DAG/schema changes, and historical `r3` lineage (`C48-01`/`C48-02`). Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-024](../01-architecture/decisions/ADR-024-professional-vibe-coding-benchmark-and-success-metrics.md), [BENCHMARK_PLAN](../06-project-management/BENCHMARK_PLAN.md), [PREP-0048-benchmark-conflicts](../../.execution/blockers/PREP-0048-benchmark-conflicts.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T063` (`benchmarks/analysis` pinned statistical scripts & M06 comparative report, `.execution/reports/T063.md`).
- **Excluded owner:** Corpus freezing (`T060`), runners (`T061`), raw execution (`T062`), V1 toolchain release packaging (`T074`), and V2/V3 analysis (`T215`, `T315`).
- **Semantic scope:** 10,000-resample task-clustered paired bootstrap 95% confidence intervals across all 19 metrics (`M01`–`M19`) and all predeclared pairwise contrasts across all 7 primary arms, enforcing `B-RULE-01`, `B-RULE-02` (Five-Artifact Pre-Claim Freeze Gate), and `C48-02` conjunctive non-regression + `<= 2x` time/cost rules.
- **Diagnostic/response:** No new compiler diagnostic code; report validator fails closed on diagnostic-count correctness claims (`B-RULE-01`), missing/mismatched freeze hashes (`B-RULE-02`), incomplete campaigns, cherry-picked baselines, or non-regression failures (`C48-02`, `S10-01`/`02`/`12`).
- **Evidence:** Reproducible analysis script digest + bootstrap seed, all 5 verified SHA-256 freeze manifests, full pairwise CI tables, baseline wins (including `SPARK` V1 pure-proof wins), and negative-finding register in `.execution/reports/T063.md`.
- **Positive acceptance:** Publishes complete reproducible 19-metric 95% CI comparisons across all 7 arms with honest baseline wins, negative/inconclusive findings, and verified Five-Artifact Freeze hashes.
- **Negative acceptance:** Any victory claim violating `B-RULE-01`, `B-RULE-02`, or `C48-02` (e.g., regressing `M05`/`M06`/`M11`/`M14`/`M18`/`M19` or omitting `SPARK`/`OAC` wins) is rejected.
- **Limitations:** Empirical evaluation of V1 10-task scope only—negative/inconclusive results do not block `G4-TOOLCHAIN` technical release, and positive results never prove soundness or grant `G5` deployment.
- **External prerequisites:** Accepted Revision 3.0 baseline, completed 100% `T062` raw archive with all 5 verified SHA-256 freeze manifests.
- **Dependency:** Depends on: `T062`; blocks: `T201` (with `T074` and owner V2 gate acceptance).
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
