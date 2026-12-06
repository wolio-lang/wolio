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
