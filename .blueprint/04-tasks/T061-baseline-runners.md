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

## Revision 3.0 Session 10 seven-arm isolated runner (`SPARK` & `OAC`), `M01`–`M19` instrumentation, and `C46-02` enforcement (`ADR-020` / `ADR-024`)

- **Prior boundary:** Isolated 5-arm workflow runner (`WC`, `WD`, `GO`, `RUST`, `TS`) enforcing `"three-repair/ten-minute ceilings"` (`C46-02`) and capturing legacy `r3` telemetry.
- **New boundary:** Extends `benchmarks/runners` in place (retaining stable legacy task filename) per `ADR-024` and `BENCHMARK_PLAN` `r4` to execute all **7 primary arms** (`WC`, `WD`, `GO`, `RUST`, `TS`, **`SPARK`** with pinned `GNAT` + `GNATprove` and equivalent reference packet, and **`OAC`** ordinary best-practice coding-agent loop on strict Rust with non-cheating system prompts and deterministic neutral refusal on code-review requests) plus optional non-blocking **`formal-r4`** (`WF` consuming `T075`–`T079` via `T032` `wolio.verifier-receipt.v1` only when installed), **`OAC-TS`** (strict TypeScript ordinary-agent sensitivity arm), and V1 native (`T053`) runners; resolves `C46-02` by enforcing identical **`max_candidate_evaluations = 16`**, **`max_active_wall_clock = 600s`** (with `owner_wait_time_s` tracked separately and prover/translation/cleanup time included inside active time), frozen numeric `max_tokens`/`max_tool_calls`, and `T025` parent-inclusive host quotas across all arms; instruments structured telemetry and independent post-run scoring hooks for all **19 metrics (`M01`–`M19`)**, including 5-category `M17` human-decision counters, `M18` 5-category forbidden-human-code-ask detector, `M07` verified-proof vs `M08` authorized runtime-guard fallback scorer (with `unauthorized_silent_downgrades`), `M14` unknown anti-laundering auditor, `M19` unsupported-capability honesty scorer, and hard rejection of diagnostic-count correctness scoring (`B-RULE-01`).
- **Owner:** `T061` (`benchmarks/runners`, isolated scoring & telemetry harness reused by `T062`, `T215`, `T315`, `.execution/reports/T061.md`).
- **Excluded owner:** Does not own corpus freezing (`T060`), full campaign execution/archiving (`T062`), statistical bootstrap analysis (`T063`), `T025` host admission internals, `T032` evidence normalization, `T046` authority controller, or `T075`–`T079` proof verifier implementation.
- **Dependency:** Depends on `T060`; blocks `T062` (unchanged).
- **Diagnostic/response:** No new compiler diagnostic codes; runner harness fails closed on freeze-manifest hash mismatch (`B-RULE-02`), hidden-test/oracle write-access violation, unpinned model/toolchain/prover/pricing config, missing `GNATprove`/tool (marking affected cells infrastructure `not_run`/`blocked`, never `pass`), diagnostic-count proxy scoring (`B-RULE-01`), or guest self-certified stdout pass.
- **Evidence:** Seven-arm smoke-test receipts, freeze-manifest verification logs, `T025` admission/quota/cleanup receipts, `M01`–`M19` telemetry schema validation, and `OAC` code-review refusal & hidden-oracle isolation proofs in `.execution/reports/T061.md`.
- **Acceptance impact:** Extends `BENCH` and `A11-01`–`12` with `S10-02`, `S10-03`, `S10-04`, `S10-05`, `S10-06`, `S10-07`, `S10-08`, `S10-09`, `S10-10`, and `S10-11` harness enforcement fixtures.
- **Prerequisites:** Accepted revision-3.0 baseline, `T060`, installed pinned `wolio`/Go/Rust/Node-TS/**`GNAT`+`GNATprove`** toolchains, protected `T025`/`T046` host controls, pinned pricing table, and smoke-run LLM API access.
- **Compatibility rule:** Preserves `M06` independence from `M05`/`M07`/`M07-F`, closed `evidence: 2` and `evidence: 3` envelopes (`T032`), zero new workspace crates, and historical `r3` provenance. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-024](../01-architecture/decisions/ADR-024-professional-vibe-coding-benchmark-and-success-metrics.md), [BENCHMARK_PLAN](../06-project-management/BENCHMARK_PLAN.md), [PREP-0048-benchmark-conflicts](../../.execution/blockers/PREP-0048-benchmark-conflicts.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T061` (`benchmarks/runners` isolated 7-arm paired harness & `M01`–`M19` telemetry/anti-gaming validator, `.execution/reports/T061.md`).
- **Excluded owner:** Corpus freezing (`T060`), measured execution (`T062`), bootstrap analysis (`T063`), core evidence aggregation (`T032`), and host isolation primitives (`T025`).
- **Semantic scope:** Reproducible isolated runner harness enforcing identical model settings, `max_candidate_evaluations = 16`, `600s` active wall-clock, frozen numeric token/tool ceilings, `T025` parent-inclusive quotas, hidden-test isolation, `SPARK` (`GNATprove`) & `OAC` (strict Rust + neutral code-review refusal) execution, and `M01`–`M19` telemetry (`B-RULE-01`).
- **Diagnostic/response:** No new compiler diagnostic code; runner/validator rejects diagnostic-count correctness scoring (`B-RULE-01`), hidden-test leakage, unequal arm budgets, self-certified `M07`/`M13` credit, or missing `T025` isolation (`S10-02`–`S10-11`).
- **Evidence:** Harness conformance & isolation fixture logs, dry-run validation across all 7 primary arms, and anti-gaming check transcripts in `.execution/reports/T061.md`.
- **Positive acceptance:** Dry-run harness executes all 7 primary arms (and optional `formal-r4`/`OAC-TS` hooks) hermetically under `T025` quotas, logging all 19 metrics, 5-counter `M17`, 3-table FP/FN inputs, and stage timing (`owner_wait_time_s` separate).
- **Negative acceptance:** Hidden-test access by agent, unequal evaluation/wall/token/tool budgets, diagnostic-count correctness scoring (`S10-02`), guest stdout fake-pass (`M13`), fuzz-to-`M07` spoofing (`S10-07`), or undetected human code-review asks (`S10-08`) fail harness validation.
- **Limitations:** Runner verification only—does not execute the full 350-run measured campaign (`T062`) or assert comparative superiority; missing `GNATprove` or model API marks affected cells `not_run`/`blocked`.
- **External prerequisites:** Accepted Revision 3.0 baseline, `T060`, `T025` host isolation, and pinned `GO`/`RUST`/`TS`/`GNAT`+`GNATprove` toolchains.
- **Dependency:** Depends on: `T060`; blocks: `T062`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
