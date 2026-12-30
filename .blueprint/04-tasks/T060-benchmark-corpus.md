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

## Revision 3.0 Session 10 `workflow-v1-r4` seven-arm corpus, `M01`–`M19` labels, `C46-02` budget, and pre-claim freeze manifests (`ADR-020` / `ADR-024`)

- **Prior boundary:** Freezing the 10-task × 5-seed × 5-arm (`250`-run) `workflow-v1-r3` corpus across `WC`, `WD`, `GO`, `RUST`, and `TS` with `"three repairs"` / `10`-minute budget wording (`C46-02`).
- **New boundary:** Supersedes `workflow-v1-r3` with **`workflow-v1-r4`** (`10 tasks × 5 seeds × 7 primary arms = 350` runs) per `ADR-024` and `BENCHMARK_PLAN` `r4` while preserving historical `r3` prose intact: adds **`SPARK`** (pinned Ada/SPARK `GNAT` + `GNATprove` starter, equivalent idiom reference packet, and `SPARK_Mode => On` pure / `Off` boundary specs) and **`OAC`** (best-practice ordinary coding-agent workflow on strict Rust with non-cheating system prompts, plus optional `OAC-TS` and optional `formal-r4` `WF` corpus mappings without adding any `M06` dependency on `M07-F`); enriches `WF-01`–`WF-10` mandatory variants to label all **19 metrics (`M01`–`M19`)**, explicitly including independent pre-frozen requirement (`M01`) and obligation (`M06`/`M13`) denominators, `M07` proof eligibility vs `M08` policy-authorized runtime-guard fallback (and unauthorized silent downgrade traps in `WF-02`/`WF-05`), `M14` unknown conditions, `M18` zero-code-review pressure, and `M19` unsupported capability honesty; resolves `C46-02` by freezing `max_candidate_evaluations = 16` (matching `T044` `max_exploration_nodes = 16`), `max_active_wall_clock = 600s`, exact numeric `max_tokens`/`max_tool_calls`, and dated currency pricing tables across all 7 arms; and produces the four pre-run freeze manifests (`corpus_manifest_sha256`, `oracle_manifest_sha256`, `held_out_commitment_sha256`, `budget_manifest_sha256`) required by `B-RULE-02`.
- **Owner:** `T060` (`benchmarks/corpus`, corpus/label/parity/freeze-manifest validators, `.execution/reports/T060.md`).
- **Excluded owner:** Does not implement baseline/Wolio execution runners (`T061`), execute measured runs (`T062`), perform bootstrap statistical analysis (`T063`), implement `M07-F` verifiers (`T075`–`T079`), or own V2/V3 corpora (`T215`/`T315`).
- **Dependency:** Depends on `T044`; blocks `T061` (unchanged).
- **Diagnostic/response:** No new compiler diagnostic codes; corpus/manifest validator fails closed on missing 7-arm semantic equivalence maps, WD-only hidden requirements, hidden-test leakage, missing `M01`–`M19` independent labels/denominators, unpinned toolchain/prover/pricing tables, or non-`16` evaluation ceilings (`S10-01`, `S10-03`–`S10-06`).
- **Evidence:** Frozen SHA-256 manifests (`corpus_manifest_sha256`, `oracle_manifest_sha256`, `held_out_commitment_sha256`, `budget_manifest_sha256`), dual-reviewer labeling & `uncertain`-label logs, and 7-arm equivalence audit in `.execution/reports/T060.md`.
- **Acceptance impact:** Extends `BENCH` and `A11-01`–`12` with `S10-01`, `S10-03`, `S10-04`, `S10-05`, `S10-06`, `S10-07`, and `S10-10` corpus/label/freeze checks.
- **Prerequisites:** Accepted revision-3.0 baseline, `T044`, owner approval of 7-arm `r4` budget (and `OAC-TS` optional-vs-primary choice), independent dual corpus reviewers, independent hidden oracle authoring, and pinned `GO`/`RUST`/`TS`/`GNAT`+`GNATprove` versions.
- **Compatibility rule:** Preserves 10-task count, zero new crates/wire schemas, and `M06` independence from `M05`/`M07`/`M07-F`; historical `workflow-v1-r3` (250-run) and 4-arm (200-run) designs remain dated history (`C46-02` and `C48-01` reconciled). Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-024](../01-architecture/decisions/ADR-024-professional-vibe-coding-benchmark-and-success-metrics.md), [BENCHMARK_PLAN](../06-project-management/BENCHMARK_PLAN.md), [PREP-0048-benchmark-conflicts](../../.execution/blockers/PREP-0048-benchmark-conflicts.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T060` (`benchmarks/corpus`, pre-run corpus/oracle/held-out/budget freeze validators, `.execution/reports/T060.md`).
- **Excluded owner:** Isolated runner harness (`T061`), measured campaign execution (`T062`), statistical analysis (`T063`), `M07-F` verifiers (`T075`–`T079`), and V2/V3 datasets (`T215`, `T315`).
- **Semantic scope:** Freezing the 10-task × 5-seed × 7-arm (`WC`, `WD`, `GO`, `RUST`, `TS`, `SPARK`, `OAC` = `350` primary runs, plus optional `formal-r4`/`OAC-TS`) `workflow-v1-r4` corpus, arm-equivalent starters/oracles, independent `M01`–`M19` labels/denominators, `max_candidate_evaluations = 16` (`C46-02`), and 4 pre-run SHA-256 freeze manifests (`B-RULE-02`).
- **Diagnostic/response:** No new compiler diagnostic code; corpus/manifest validator fails closed on missing 7-arm equivalence maps, WD-only leakage, unpinned toolchains/pricing, non-`16` ceilings, or missing independent denominators (`S10-01`, `S10-03`–`S10-06`).
- **Evidence:** Frozen `corpus_manifest_sha256`, `oracle_manifest_sha256`, `held_out_commitment_sha256`, `budget_manifest_sha256`, dual-reviewer label logs, and 7-arm equivalence audit in `.execution/reports/T060.md`.
- **Positive acceptance:** All 10 `WF-01`–`WF-10` episodes map cleanly across all 7 primary arms with independent pre-frozen `M01`–`M19` denominators, `SPARK` idiom packet + `GNATprove` specs, and verified SHA-256 freeze manifests.
- **Negative acceptance:** Hidden-test leakage, extra WD-only requirements, unpinned toolchains/pricing (`$0` fallback), unequal evaluation ceilings (`!= 16`), or V2/V3/Git scope creep into M06 fails validation (`S10-01`, `S10-03`–`S10-05`, `S10-10`).
- **Limitations:** V1 corpus freeze only—produces zero measured run results, zero comparative victory claims, and zero live V2 `Decimal`/Git or V3 database/payment runtime evidence.
- **External prerequisites:** Accepted Revision 3.0 baseline, `T044`, owner approval of 7-arm `r4` budget & `OAC-TS` cohort choice, independent dual corpus reviewers/hidden oracle authoring, and pinned `GO`/`RUST`/`TS`/`GNAT`+`GNATprove` versions.
- **Dependency:** Depends on: `T044`; blocks: `T061`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
