`.blueprint/04-tasks/T315-v3-industrial-benchmark-release.md`
# T315: Execute full W01–W16 industrial benchmark and package Wolio V3 release

| Field | Value |
|---|---|
| Milestone | `M15` |
| Priority | `P0` |
| Depends on | T314 |
| Blocks | none (completes M15 and full V3) |
| Acceptance families | V3-RELEASE, BENCH; completes M15 and full V3 |
| Bounded areas | `benchmarks/v3/`, release packaging, `.execution/reports/T315.md` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T315.md` |

## Objective
Freeze and execute the full comparative industrial benchmark covering all 16 AI
failure and workaround classes (`W01`–`W16` in `AI_BUG_TAXONOMY.md`) across
Wolio V3 core and domain-contract arms (`[language] version = "3"`), Go, Rust, and TypeScript, and package the
verified Wolio V3 Linux x86_64 `.tar.gz` distribution archive, completing M15
and the three-generation Wolio roadmap.

## Authority
- Normative: [BASELINE-V3.md](../BASELINE-V3.md), [DELIVERY_PLAN.md](../06-project-management/DELIVERY_PLAN.md) (Section 3 & Section 4), [AI_BUG_TAXONOMY.md](../06-project-management/AI_BUG_TAXONOMY.md) (`W01`–`W16`), [DELIVERY_POLICY.md](../03-implementation/DELIVERY_POLICY.md), [RELEASE_CRITERIA.md](../05-quality/RELEASE_CRITERIA.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V3.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V3.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `V3-RELEASE` and `BENCH`, M15 row of [DELIVERY_PLAN.md](../06-project-management/DELIVERY_PLAN.md), [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)

## Self-contained implementation context
- **Full W01–W16 Industrial Benchmark Corpus (`benchmarks/v3/`):**
  - 30 tasks × 10 paired random seeds × 5 arms (`1,500` total runs) spanning five 6-task strata covering all 16 `AI_BUG_TAXONOMY.md` failure classes:
    1. **Stratum I (6 tasks — Domain Contracts, Errors, Dependencies & Architecture, `W01`–`W04`, `W06`, `W12`, `W14`–`W16`):** Multi-module domain services under strict contract and layer rules, including Zero-Unsafe Invariant enforcement (W16).
    2. **Stratum II (6 tasks — Bounded Iteration, Collections & Exact Financial `Decimal`, `W07`, `W08`):** High-precision ledger, portfolio, and fee settlement pipelines using `std::collections`, `std::math`, and `Decimal`.
    3. **Stratum III (6 tasks — Opaque `Secret<T>`, Crypto & Input Provenance, `W11`):** Webhook HMAC verification (`std::crypto::hmac_sha256`), JSON payload parsing (`std::json::parse`), smart-constructor validation, and secret redaction.
    4. **Stratum IV (6 tasks — Capability I/O, Schema Unit and Ephemeral Integration Tests & Atomic Transactions, `W09`, `W10`, `W13`):** Stateful multi-account transfers (`resource DbHandle`, `modifies`, `old(...)`, `transaction (db)`) and external HTTP/filesystem workflows tested via schema adapters and authorized ephemeral sandboxes.
    5. **Stratum V (6 tasks — Adversarial Anti-Hardcoding & Property Fuzzing, `W05`):** Tasks with sparse unit tests (2 cases) where naive AI agents overfit to test literals and only `property` / `wolio verify --fuzz` (`WOLIO-FUZZ-001`) forces a general algorithm.
- **Statistical Analysis & Reporting (`DELIVERY_PLAN.md`):**
  - Compute 10,000-resample paired bootstrap 95% confidence intervals over tasks for hidden-test pass rate, per-class `W01`–`W16` escaped defect rate, secret-leak/state-corruption security incidence, repair iterations, token count, and wall-clock time.
  - Retain all failed runs, timeouts, and negative/inconclusive findings honestly in `.execution/reports/T315.md`.
- **V3 Linux x86_64 Release Archive:**
  - Package `wolio` binary (supporting `[language] version = "1" | "2" | "3"`, legacy `protocol_version: 1 | 2 | 3` plus negotiated assurance profile 4, `std::*`, `verify --fuzz`, native `build`, `fmt`, `lsp`, and offline package manager), `SHA256SUMS`, `TOOLCHAIN.json`, `LICENSE`, and `RELEASE_NOTES_V3.md`.
  - Verify clean-machine installation executing end-to-end sample workflows for `version = "1"`, `version = "2"`, and `version = "3"`.

## Scope
In scope:
- Freezing `benchmarks/v3/corpus/` (30 tasks covering `W01`–`W16`, prompts, starter workspaces, hidden acceptance tests, SHA-256 manifest).
- Executing the paired benchmark across Wolio V3 core, Wolio V3 with equivalent domain contracts, Go, Rust, and TypeScript and publishing the 10,000-resample bootstrap analysis.
- Packaging and clean-machine verifying the Wolio V3 Linux x86_64 `.tar.gz` release archive.

Out of scope (owner):
- Post-V3 research items (`E03` shared-memory concurrency, `E04` distributed idempotency daemons, `E09` remote multi-tenant server in `POST_V1_PLAN.md`).

## Normative requirements
- All benchmark prompts, starter files, hidden acceptance tests, model/sampling settings, and budgets (3 repair attempts, 10 minutes/task) must be frozen and SHA-256 hashed before any measured run; hidden tests never enter agent context (DELIVERY_PLAN).
- All 16 taxonomy classes (`W01`–`W16`) must be measured and reported with 10,000-resample paired bootstrap 95% confidence intervals, retaining all timeouts, failures, and negative findings without selective omission (AI_BUG_TAXONOMY, DELIVERY_PLAN, ACCEPTANCE_MATRIX).
- V3 release packaging requires 100% of V1, V2, and V3 conformance and `BUG-*` regression suites to pass, zero `pending` or `rejected` `POST_REVIEW` records, verified `SHA256SUMS`, and clean-machine verification of `version = "1"`, `"2"`, and `"3"` projects (DELIVERY_POLICY, RELEASE_CRITERIA).

## Acceptance criteria
Positive and boundary:
- [ ] All 30 W01–W16 benchmark tasks are frozen with SHA-256 manifests and executed across Wolio V3 core, Wolio V3 with equivalent domain contracts, Go, Rust, and TypeScript (`1,500` paired runs)
- [ ] 10,000-resample paired bootstrap 95% confidence intervals and per-class (`W01`–`W16`) defect rates are published in `.execution/reports/T315.md`
- [ ] Wolio V3 Linux x86_64 `.tar.gz` archive, `SHA256SUMS`, `TOOLCHAIN.json`, `LICENSE`, and `RELEASE_NOTES_V3.md` pass clean-machine installation and execute `version = "1"`, `"2"`, and `"3"` workflows end-to-end

Rejection and failure:
- [ ] Any hidden-test leakage into agent context, selective run omission, unreviewed `POST_REVIEW` record, or checksum mismatch fails release verification

Completion:
- [ ] All M12–M15 gates in `DELIVERY_PLAN` and `ACCEPTANCE_MATRIX` (`V3-REGRESSION`, `V3-STD`, `V3-SECRET`, `V3-IO`, `V3-TX`, `V3-FUZZ`, `V3-RELEASE`, `BENCH`) pass
- [ ] Common gates in EXECUTION_CONTRACTS pass; no unrelated changes
- [ ] Report written in `.execution/reports/T315.md`

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Install the V3 `.tar.gz` archive in a clean Linux x86_64 environment, verify
`SHA256SUMS`, and run the V1, V2, and V3 end-to-end verification workflows.
Evidence: `.execution/reports/T315.md` with benchmark SHA-256 manifest, 10,000-resample bootstrap tables, and V3 release archive digests.

## Dependencies and open items
- Depends on: T314; blocks: none (completes V3).
- Execution prerequisites: model API access and benchmark compute budget (record under `.execution/blockers/` if unavailable; never fabricate or simulate benchmark runs).
- Open: none.

Session 2 assurance boundary: release eligibility binds all applicable
policy/oracle, schema/adapter, toolchain/runtime/backend, dependency and test
inputs to one evidence snapshot; stale or missing records block packaging. V3
toolchain release does not authorize financial application deployment
(EVIDENCE_MODEL, RELEASE_CRITERIA).


## Session 11 dataset and runtime prerequisites

[BENCHMARK_PLAN](../06-project-management/BENCHMARK_PLAN.md) owns dataset
`industrial-v3-r3`: 30 tasks × 10 seeds × 5 arms = 1,500 primary runs, same
requirements/oracle/budgets/tools and held-out families. Reuse T061 runner and
T032 evidence. Freeze LW-03–06 in the existing five six-task strata, mapping all
W01–W16 explicitly, before execution; actor variants only where actually used.
T311 owns supporting-adapter semantics/fixtures, T320 actor restart, T314 native
parity; this task measures them and packages the toolchain, no new runtime crate
or diagnostic. Do not present compiler or Critic counts as business correctness.

Required external prerequisites include a selected real supporting payment adapter
and durable store, pinned schema/DDL/ACL/image/migration, same-snapshot isolation/
guards, independent ledger/account/auth/limit oracle, identity/retention/recovery
policy, synthetic credentials and protected service/evaluator cleanup. Workload-
specific adapter implementation is unallocated pending selection; do not hide it
in this task or introduce a placeholder dependency. Missing service/provider/oracle
is blocked/not_run; expected-denial fixtures cannot satisfy positive transfer cells.
Incomplete mandatory campaigns block this task; negative comparative findings do
not themselves block technical release. G4 still never grants G5 deployment.
Dataset changes do not change language/input/protocol/evidence/Spine/ABI/data/target
schemas. Apply A11-01–12 with actual stage/runtime limitations.

## Revision 3.0 Session 9 `G4-TOOLCHAIN` V3 release receipt, `C47-02` protected `POST_REVIEW` reconciliation, and `G5` separation (`ADR-020` / `ADR-023`)

- **Prior boundary:** Freezing and executing the 30-task `industrial-v3-r3` benchmark (`W01`–`W16`, `1,500` runs) and packaging the V3 Linux x86_64 `.tar.gz` release archive (`SHA256SUMS`, `TOOLCHAIN.json`, `LICENSE`, `RELEASE_NOTES_V3.md`) with clean-machine V1/V2/V3 verification (retaining unqualified `POST_REVIEW` prose in lines 54/63 and 3-repair budget wording in line 50).
- **New boundary:** Reconciles V3 release packaging with `ADR-014 C12-01` (`C47-02`) and `EVIDENCE_AND_RELEASE_ACCEPTANCE` §§5–7 (`S9-03`–`S9-05`) without erasing historical body text: requires V3 **`toolchain_release` (`G4-TOOLCHAIN`)** packaging to validate zero `pending`, `rejected`, or missing `POST_REVIEW` dispositions **exclusively from the protected `T046` authority controller** (rejecting forged `accepted` entries in generator-writable `.wolio-log/`); emits `RELEASE_EVIDENCE.json` (`wolio.release-gate-receipt.v1`, `gate_role: "toolchain_release"`) alongside `SHA256SUMS` and `TOOLCHAIN.json` (zero floating versions); verifies clean-machine V1, V2, and V3 workflows (`evidence: 2` and `evidence: 3`) under provisioned `T025` host admission and deterministic cleanup (`cleanup == pass`); enforces the six-signal non-sufficiency firewall (`cargo test`, compiler exit `0`, `wolio verify --fuzz`, schema/WIT validity, Critic agreement, or plausible code never substitute for missing/stale/`unknown`/`not_run` V1–V3 conformance, `BUG-*` regressions, `T314` full V3 native parity, or Stage 1/2 sandbox teardown); and keeps V3 `G4-TOOLCHAIN` strictly separate from external operator `G5-ADAPTER` (`production_adapter_activation`) and `G5-FINANCIAL` (`financial_deployment`). Preserves open benchmark repair-budget conflict `C46-02` (`max_exploration_nodes` default 16 vs line 50 `"3 repair attempts"`) and V3 stdlib/effect conflicts `D12-02` / `C45-01`–`C45-03` for coordinated Session 10/11 resolution.
- **Owner:** `T315` (`benchmarks/v3/`, V3 release packaging, `RELEASE_EVIDENCE.json` emission, V1+V2+V3 clean-machine verification, `.execution/reports/T315.md`).
- **Excluded owner:** Does not own `T061` benchmark runner implementation, `T032` evidence normalization/aggregation, `T046` protected disposition controller, `T309`/`T311`/`T320` adapter/tx/actor runtime implementation, concrete vendor banking/database adapters, or external operator `G5-ADAPTER` / `G5-FINANCIAL` production cutover.
- **Dependency:** Depends on `T314`; blocks: none (completes V3 `M15`, unchanged).
- **Diagnostic/response:** Fails closed on forged `.wolio-log/` review records, missing/pending/rejected `T046` dispositions, stale/missing/`unknown`/`not_run` envelopes (`WOLIO-ASSURANCE-001` / `WOLIO-STALE-001`), floating tool versions (`WOLIO-ASSURANCE-003`), hidden-test leakage, or incomplete benchmark strata (`blocked`/`not_run` when external service/model/oracle prerequisites are absent).
- **Evidence:** Frozen `benchmarks/v3/` SHA-256 manifest, 1,500-run archive + 10,000-resample bootstrap analysis, and V3 Linux x86_64 `.tar.gz`, `SHA256SUMS`, `TOOLCHAIN.json`, `LICENSE`, `RELEASE_NOTES_V3.md`, `RELEASE_EVIDENCE.json` (`wolio.release-gate-receipt.v1`), and V1/V2/V3 clean-install transcripts.
- **Acceptance impact:** Adds `S9-02`–`S9-12` V3 release/financial-cell non-laundering checks and `C47-02` forged-`.wolio-log/` rejection (symmetric with `A12-01` on `T216`) to `V3-RELEASE` and `BENCH` (`A11-01`–`12`).
- **Prerequisites:** Accepted revision-3.0 baseline, `T314`, coordinated resolution of `D12-02` / `C45-01`–`C45-03` / `C46-02`, owner license decision, model API/compute budget, pinned OCI/supporting payment-adapter/independent-oracle environment for positive Stratum IV cells, and clean Linux x86_64 host with `T025`/`T046` controls.
- **Compatibility rule:** Preserves upward V1/V2 isolation, closed `evidence: 2` and `evidence: 3` profiles, zero `wolio release` CLI subcommand, and strict `G4` != `G5` separation. Authority: [ADR-014 C12-01](../01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md), [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md), [EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md), [PREP-0047-evidence-release-conflicts](../../.execution/blockers/PREP-0047-evidence-release-conflicts.md).

## Revision 3.0 Session 10 `industrial-v3-r4` seven-arm 2,100-run matrix, `M01`–`M19`, `C46-02` resolution, and freeze gate (`ADR-020` / `ADR-024`)

- **Prior boundary:** Freezing and executing `industrial-v3-r3` (`30 tasks × 10 seeds × 5 arms = 1,500` primary runs) with `"3 repair attempts"` budget wording (`C46-02`) alongside V3 `G4-TOOLCHAIN` release packaging (`C47-02` reconciled in Session 9).
- **New boundary:** Supersedes `industrial-v3-r3` with **`industrial-v3-r4`** (`30 tasks × 10 seeds × 7 primary arms = 2,100` primary runs across `WC`, `WD`, `GO`, `RUST`, `TS`, **`SPARK`** [`SPARK_Mode => On` verifiable domain core + Ada runtime/Stage-2 pinned DB/HTTP adapter boundary], and **`OAC`** [ordinary best-practice agent workflow on strict Rust], plus optional non-blocking `formal-r4` `WF` and `OAC-TS` strata) per `ADR-024` and `BENCHMARK_PLAN` `r4` while preserving the five 6-task `W01`–`W16` strata + `LW-03`–`LW-06` and all Session 9 `G4-TOOLCHAIN` / `C47-02` / `G5` separation rules intact; resolves `C46-02` by replacing `"3 repair attempts"` with identical **`max_candidate_evaluations = 16`**, **`max_active_wall_clock = 600s`**, frozen numeric `max_tokens`/`max_tool_calls`, and `T025` parent-inclusive quotas across all 7 arms; measures and reports all **19 metrics (`M01`–`M19`)** across all predeclared pairwise contrasts (explicitly testing `M08` adapter/DB enforcer dominance where pure `SPARK` or `WF` proofs alone cannot establish cross-record ledger isolation, `M14` `commit_unknown`/`rollback_failed`/actor-restart/ambiguous-cleanup honesty, `M18` zero-code-review compliance, and `M19` unsupported capability refusal); enforces `B-RULE-01` (zero diagnostic-count correctness proxy), `B-RULE-02` (Five-Artifact Pre-Claim Freeze Gate), and the `C48-02` conjunctive non-regression threshold; and keeps open V3 semantic/stdlib conflicts `D12-02` and `C45-01`–`C45-03` preserved transparently for coordinated resolution.
- **Owner:** `T315` (`benchmarks/v3/`, 2,100-run freeze/archive/analysis, V3 `G4-TOOLCHAIN` release packaging & `RELEASE_EVIDENCE.json`, `.execution/reports/T315.md`).
- **Excluded owner:** Does not own `T061` reusable runner internals, `T032` evidence engine, `T046` protected controller, `T309`/`T311`/`T320` runtime/adapter semantics, concrete vendor banking/DB adapters, or external operator `G5-ADAPTER` / `G5-FINANCIAL` deployment.
- **Dependency:** Depends on `T314`; blocks: none (completes V3 `M15`, unchanged).
- **Diagnostic/response:** No new compiler diagnostic codes; fails closed on pre-run freeze-manifest mismatch (`S10-01`), diagnostic-count proxy scoring (`S10-02`), hidden-test leakage, missing `GNATprove`/OCI/payment-adapter/oracle prerequisites (`not_run`/`blocked`), incomplete matrix claims (`S10-12`), or Session 9 `C47-02` forged `.wolio-log/` review records.
- **Evidence:** All five frozen SHA-256 manifests (`corpus`, `oracle`, `held-out`, `budget`, `evidence provenance`), complete 2,100-cell raw archive, 10,000-resample 7-arm × 19-metric + `W01`–`W16` bootstrap report, and V3 `.tar.gz` + `SHA256SUMS` + `TOOLCHAIN.json` + `LICENSE` + `RELEASE_NOTES_V3.md` + `RELEASE_EVIDENCE.json` clean-install transcripts in `.execution/reports/T315.md`.
- **Acceptance impact:** Extends `BENCH` (`A11-01`–`12`) and `V3-RELEASE` (`S9-02`–`12`, `C47-02`) with `S10-01`–`S10-12` (including `LW-03`–`LW-06` six-pillar financial/concurrency/actor-uncertainty scoring across all 7 arms).
- **Prerequisites:** Accepted revision-3.0 baseline, `T314`, coordinated resolution of `D12-02` / `C45-01`–`C45-03`, owner approval of 2,100-run 7-arm compute/API budget, owner distribution license, installed pinned `wolio`/Go/Rust/Node-TS/**`GNAT`+`GNATprove`** toolchains, owner-selected supporting payment/DB adapter + pinned OCI/DDL/ACL/independent oracle for positive Stratum IV cells, and clean Linux x86_64 host with `T025`/`T046` controls.
- **Compatibility rule:** Preserves 30-task / 5-stratum layout, zero new crates/wire schemas/CLI commands/DAG edges, Session 9 `G4-TOOLCHAIN` != `G5` rules, and historical `r3` (1,500-run) / 4-arm (1,200-run) lineage (`C46-02`, `C48-01`, `C48-02` reconciled). Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md), [ADR-024](../01-architecture/decisions/ADR-024-professional-vibe-coding-benchmark-and-success-metrics.md), [BENCHMARK_PLAN](../06-project-management/BENCHMARK_PLAN.md), [PREP-0048-benchmark-conflicts](../../.execution/blockers/PREP-0048-benchmark-conflicts.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T315` (`benchmarks/v3/`, V3 Linux x86_64 release packaging, `.execution/reports/T315.md`).
- **Excluded owner:** V1/V2 benchmarks & releases (`T060`–`T063`, `T074`, `T215`, `T216`), concrete vendor production bank/chain adapters (external workload prerequisites), post-V3 research (`E04`, `E09`, `X9-01`–`X9-06`), and external operator `G5-ADAPTER`/`G5-FINANCIAL` deployment.
- **Semantic scope:** Freezing, executing, and analyzing `industrial-v3-r4` (`30 tasks × 10 paired seeds × 7 primary arms = 2,100` primary runs across `WC`, `WD`, `GO`, `RUST`, `TS`, `SPARK`, `OAC`, plus optional `formal-r4`/`OAC-TS`) covering `W01`–`W16`, `LW-03`–`LW-06`, and all 19 metrics (`M01`–`M19`) under `max_candidate_evaluations = 16` (`C46-02`), `B-RULE-01`, `B-RULE-02`, and `C48-02`, plus V3 `G4-TOOLCHAIN` `.tar.gz` distribution (`RELEASE_EVIDENCE.json`, protected `T046` `POST_REVIEW` per `C47-02`, and six-signal firewall).
- **Diagnostic/response:** Enforces `WOLIO-ASSURANCE-001`/`003`, `WOLIO-STALE-001`, `WOLIO-FUZZ-001`, `B-RULE-01`, `B-RULE-02`, and `C48-02`; zero `wolio release` CLI subcommand.
- **Evidence:** All 5 SHA-256 freeze manifests, immutable 2,100-run raw JSONL archive, 10,000-resample paired bootstrap 95% CIs across `M01`–`M19` & `W01`–`W16`, `RELEASE_EVIDENCE.json` (`wolio.release-gate-receipt.v1`), `SHA256SUMS`, `TOOLCHAIN.json`, and clean-machine install transcript in `.execution/reports/T315.md`.
- **Positive acceptance:** 100% of 2,100 scheduled cells execute fairly (honestly scoring `M08` adapter dominance and `M14` `commit_unknown`/`rollback_failed`/actor-restart uncertainty); V3 `.tar.gz` passes clean-machine install across language versions `1`, `2`, and `3` with accepted `T046` `POST_REVIEW`.
- **Negative acceptance:** Hidden-test leakage, diagnostic-count correctness proxies (`S10-02`), missing 5-artifact freeze (`S10-01`), omitted failures (`S10-12`), forged `.wolio-log/` `POST_REVIEW` (`C47-02`), missing Stage 2/WASI/owner license, or treating `G4-TOOLCHAIN` as `G5` deployment fails release verification.
- **Limitations:** V3 empirical evaluation and `G4-TOOLCHAIN` distribution only—never grants `G5-ADAPTER` or `G5-FINANCIAL` live deployment authority, and positive live financial cells require owner-selected supporting adapters, policies, and independent oracles.
- **External prerequisites:** Accepted Revision 3.0 baseline, `T314`, owner 7-arm `r4` budget (`2,100` runs) & `OAC-TS` choice, owner distribution license, dual corpus reviewers/oracles, pinned `GO`/`RUST`/`TS`/`GNAT`+`GNATprove`/OCI/WASI toolchains, LLM API access, `T046` protected controller, and selected V3 supporting payment/DB sandbox adapters for positive financial cells.
- **Dependency:** Depends on: `T314`; blocks: none (completes M15 and full V3).
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
