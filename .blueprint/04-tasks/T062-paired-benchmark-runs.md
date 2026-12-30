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

## Revision 3.0 Session 10 `workflow-v1-r4` 350-run paired execution and immutable evidence provenance archive (`ADR-020` / `ADR-024`)

- **Prior boundary:** Executing and archiving `10 × 5 × 5 = 250` primary runs (`workflow-v1-r3`) across five arms.
- **New boundary:** Supersedes the `250`-run primary matrix with **`10 tasks × 5 seeds × 7 primary arms = 350` scheduled primary cells (`workflow-v1-r4`: `WC`, `WD`, `GO`, `RUST`, `TS`, `SPARK`, `OAC`)** per `ADR-024` and `BENCHMARK_PLAN` `r4` (while preserving separate non-blocking archive manifests for optional `formal-r4` `WF`, `OAC-TS`, and native-V1 strata when executed); enforces pre-run verification of all four pre-execution freeze manifests (`corpus`, `oracle`, `held-out`, `budget`) and emits the fifth freeze artifact (`evidence_provenance_sha256`, `B-RULE-02`); records per-cell raw transcripts, stage timings (`owner_wait_time_s` separate), pinned pricing/cost (`unknown` if missing), `max_candidate_evaluations <= 16` (`C46-02`), `T025`/`T046` receipts, `T032` `wolio.evidence-envelope` v3 / schema-2 digests, `GNATprove` VC logs for `SPARK`, and complete `M01`–`M19` per-cell raw observations; and strictly separates candidate failures/timeouts from infrastructure `not_run`/`blocked` (e.g., absent `GNATprove` blocks `SPARK` cells and fails campaign completeness rather than being omitted or simulated).
- **Owner:** `T062` (`benchmarks/results`, archive integrity validator, `.execution/reports/T062.md`).
- **Excluded owner:** Does not modify frozen `T060` corpus/labels, reimplement `T061` runners, perform `T063` statistical bootstrap analysis/claims, or invent simulated passes for unavailable tools/models.
- **Dependency:** Depends on `T061`; blocks `T063` (unchanged).
- **Diagnostic/response:** No new compiler diagnostic codes; archive validator fails closed on missing/duplicate cells (`!= 350` primary cells), corpus/oracle/budget hash drift after freeze (`S10-01`), hidden-test leakage, selective seed replacement, overwritten original failure attempts, or missing cleanup receipts (`S10-12`).
- **Evidence:** Immutable 350-cell redacted JSONL archive, `evidence_provenance_sha256`, matched pre-run freeze manifest digests, scheduled vs executed denominators, and per-cell `T025`/`T032`/`T046` receipts in `.execution/reports/T062.md`.
- **Acceptance impact:** Extends `BENCH` and `A11-01`–`12` with `S10-01` (Five-Artifact Freeze), `S10-03` (7-arm 16-eval budget), and `S10-12` (incomplete-campaign & non-omission archive checks).
- **Prerequisites:** Accepted revision-3.0 baseline, `T061`, all seven pinned toolchains (including `GNAT`+`GNATprove`), protected host/evaluator, real model API credentials, and owner-approved compute/API budget for `350` primary runs (plus optional strata if elected).
- **Compatibility rule:** Preserves immutable append-only rerun policy (reruns never overwrite originals), zero production credentials in archives, and historical `250`-run `r3` lineage (`C48-01`). Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-024](../01-architecture/decisions/ADR-024-professional-vibe-coding-benchmark-and-success-metrics.md), [BENCHMARK_PLAN](../06-project-management/BENCHMARK_PLAN.md), [PREP-0048-benchmark-conflicts](../../.execution/blockers/PREP-0048-benchmark-conflicts.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T062` (`benchmarks/results` raw paired-run archive & 5th freeze manifest `evidence_provenance_sha256`, `.execution/reports/T062.md`).
- **Excluded owner:** Corpus design (`T060`), harness implementation (`T061`), statistical bootstrap reporting (`T063`), and V2/V3 measured campaigns (`T215`, `T315`).
- **Semantic scope:** Randomized execution and immutable archiving of all `10 × 5 × 7 = 350` primary runs (`workflow-v1-r4`, plus optional `formal-r4`/`OAC-TS` if provisioned) verifying pre-run freeze manifests and emitting `evidence_provenance_sha256` (`B-RULE-02`).
- **Diagnostic/response:** No new compiler diagnostic code; archive validator rejects pre-run manifest hash drift, omitted timeouts/failures, selective seed reruns, or infrastructure `not_run`/`blocked` cells misclassified as passes (`S10-01`, `S10-12`).
- **Evidence:** Immutable raw JSONL archive of all 350 scheduled cells (retaining every failure, timeout, and `not_run`/`blocked` record) + `evidence_provenance_sha256` in `.execution/reports/T062.md`.
- **Positive acceptance:** 100% of scheduled cells execute in randomized order against verified `T060` freeze manifests and produce complete redacted per-cell `M01`–`M19` telemetry and `evidence_provenance_sha256`.
- **Negative acceptance:** Any post-freeze corpus/oracle/budget drift (`S10-01`), selective omission or replacement of failing seeds (`S10-12`), or simulated/mocked execution for missing tools/API fails archive validation.
- **Limitations:** Raw empirical data collection only—never asserts statistical significance, language soundness, or deployment authority; incomplete campaigns block `T063` improvement claims.
- **External prerequisites:** Accepted Revision 3.0 baseline, `T061`, frozen `T060` manifests, owner 7-arm `r4` compute/LLM API budget approval, and provisioned pinned toolchains + LLM API.
- **Dependency:** Depends on: `T061`; blocks: `T063`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
