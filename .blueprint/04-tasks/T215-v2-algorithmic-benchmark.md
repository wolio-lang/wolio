`.blueprint/04-tasks/T215-v2-algorithmic-benchmark.md`
# T215: Execute 24-task V2 algorithmic, collection and architecture benchmark (`W04`, `W07`, `W08`)

| Field | Value |
|---|---|
| Milestone | `M11` |
| Priority | `P0` |
| Depends on | T214 |
| Blocks | T216 |
| Acceptance families | V2-BENCH, BENCH |
| Bounded areas | `benchmarks/v2/`, `.execution/reports/T215.md` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T215.md` |

## Objective
Freeze and execute the 24-task × 10-seed paired comparative V2 benchmark across
Wolio V2 core and domain-contract arms (`[language] version = "2"`), Go, Rust, and TypeScript, measuring AI
defect prevention on finite iteration via Functional Stream Combinators (`W07`),
exact `Decimal` financial rules and reusable predicates (`W08`), and multi-module
`[architecture]` boundaries (`W04`).

## Authority
- Normative: [DELIVERY_PLAN.md](../06-project-management/DELIVERY_PLAN.md) (Section 2 & Section 4: Benchmark protocol), [BASELINE-V2.md](../BASELINE-V2.md), [AI_BUG_TAXONOMY.md](../06-project-management/AI_BUG_TAXONOMY.md) (`W01`–`W08`, `W12`, `W14`, `W15`)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `V2-BENCH` and `BENCH`, [RELEASE_CRITERIA.md](../05-quality/RELEASE_CRITERIA.md), [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)

## Self-contained implementation context
- **Corpus structure (`benchmarks/v2/`):**
  - 24 tasks divided across four 6-task strata:
    1. **Stratum A (6 tasks — Functional Stream Combinators & Pagination, `W07`):** Aggregation, filtering, chunking, pagination, and range folding via `Stream` combinators where off-by-one or infinite loop bugs commonly occur.
    2. **Stratum B (6 tasks — Immutable Collections `List<T>`, `NonEmptyList<T>`, `Map<K, V>`, & `Set<T>` with Turbofish, `W06`/`W07`):** Canonical-order key aggregation, deduplication, lookup joins, and inventory reconciliation.
    3. **Stratum C (6 tasks — Exact Financial `Decimal` with Explicit `RoundingMode` & Reusable `predicate`s, `W08`):** Multi-tier tax, fee splitting, invoice reconciliation, and basis-point rounding where IEEE-754 float drift or silent truncation fails hidden tests.
    4. **Stratum D (6 tasks — Multi-Module Architecture & Agent Protocol v2, `W04`/`W12`/`W15`):** Adding domain/application modules and imports under `[architecture]` `allow_imports`/`deny_imports` rules via `protocol_version: 2`.
- **Execution & statistical protocol (`DELIVERY_PLAN.md`):**
  - Freeze all 24 task prompts, starter workspaces, and hidden independent acceptance tests (with SHA-256 manifest) before running any measured trial.
  - Run 24 tasks × 10 paired random seeds × 5 arms (`1,200` total runs), budget max 3 repair attempts and 10 minutes per task.
  - Compute 10,000-resample paired bootstrap 95% confidence intervals over tasks for hidden-test pass rate, escaped `W01`–`W08` defect rate, repair iterations, token usage, and wall-clock time.

## Scope
In scope:
- Freezing `benchmarks/v2/corpus/` (prompts, starter workspaces, hidden tests, SHA-256 hash manifest).
- Executing the 1,200 paired runs across Wolio V2 core, Wolio V2 with equivalent domain contracts, Go, Rust, and TypeScript.
- Computing the 10,000-resample bootstrap statistical analysis and publishing all raw run records and negative/inconclusive findings in `.execution/reports/T215.md`.

Out of scope (owner):
- V2 Linux x86_64 release packaging (T216); V3 stateful/I/O/fuzzing benchmark strata `W09`–`W11`, `W13` (V3 `T315`).

## Normative requirements
- Corpus prompts, comparable documentation allowances, starter files, hidden acceptance tests, model ID, sampling parameters, and budgets (3 repair attempts, 10 minutes/task) must be frozen and SHA-256 hashed before any measured run (DELIVERY_PLAN).
- Hidden acceptance tests never enter agent context; run order is randomized; all timeouts, crashes, and failed runs are retained in the raw dataset without selective omission (DELIVERY_PLAN, ACCEPTANCE_MATRIX).
- Improvement claims require a positive 95% bootstrap confidence interval lower bound for paired correctness difference and median cost/time `<= 2x` baseline; negative or inconclusive findings must be reported honestly and do not block technical release (DELIVERY_PLAN, RELEASE_CRITERIA).

## Acceptance criteria
Positive and boundary:
- [ ] All 24 V2 tasks (`W04`, `W07`, `W08` plus V1 regression classes) have frozen starter projects, prompts, hidden tests, and SHA-256 manifest hashes across Wolio V2 core, Wolio V2 with equivalent domain contracts, Go, Rust, and TypeScript
- [ ] All 24 × 10 × 5 paired runs complete (with timeouts/failures recorded) and raw JSONL transcripts are archived
- [ ] 10,000-resample paired bootstrap 95% confidence intervals and negative findings are published in `.execution/reports/T215.md`

Rejection and failure:
- [ ] Any leakage of hidden tests into agent context or selective omission of failed runs is rejected by benchmark verification checks

Completion:
- [ ] Common gates in EXECUTION_CONTRACTS pass; no unrelated changes
- [ ] Report written in `.execution/reports/T215.md`

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Evidence: `.execution/reports/T215.md` with frozen corpus SHA-256 manifest, raw run archive hashes, and 10,000-resample bootstrap tables.

## Dependencies and open items
- Depends on: T214; blocks: T216.
- Execution prerequisites: model API access and benchmark compute budget (record under `.execution/blockers/` if unavailable; never fabricate or simulate benchmark runs).
- Open: none.


## Session 11 dataset handoff

[BENCHMARK_PLAN](../06-project-management/BENCHMARK_PLAN.md) owns dataset
`algorithm-v2-r3`, five-arm information parity, held-out inputs and metrics. Keep
the four six-task strata; map LW-01 pure Decimal policy into stratum C and LW-02
Git contract/default/lock drift into stratum D before freeze. Reuse T061 runner
and T032 evidence engine, no new crates/diagnostic codes. Exact arm requirements,
oracle, three-repair/ten-minute and frozen token/tool ceilings must match.
Report workflow/repair safety, labeled FP/FN, necessary/repeated questions, code
reviews, cost/latency and trusted evidence coverage as well as algorithmic results.
Missing tool/model/budget/held-out oracle remains blocked/not_run; no live transfer
or V3 sandbox dependency. Corpus/lock version changes invalidate comparisons;
language/protocol/ABI/data semantics do not change. A11-01–12 apply at this stage.

## Revision 3.0 Session 10 `algorithm-v2-r4` seven-arm 1,680-run matrix, `M01`–`M19`, `C46-02` resolution, and freeze gate (`ADR-020` / `ADR-024`)

- **Prior boundary:** Freezing and running `algorithm-v2-r3` (`24 tasks × 10 seeds × 5 arms = 1,200` primary runs) across `WC`, `WD`, `GO`, `RUST`, and `TS` with `"three-repair/ten-minute"` budget wording (`C46-02`).
- **New boundary:** Supersedes `algorithm-v2-r3` with **`algorithm-v2-r4`** (`24 tasks × 10 seeds × 7 primary arms = 1,680` primary runs across `WC`, `WD`, `GO`, `RUST`, `TS`, **`SPARK`** [Ada fixed-point/`GNATprove`], and **`OAC`** [ordinary best-practice agent workflow on strict Rust], plus optional non-blocking `formal-r4` `WF` and `OAC-TS` strata) per `ADR-024` and `BENCHMARK_PLAN` `r4` while preserving the four 6-task V2 strata (`W04`/`W06`/`W07`/`W08`) + `LW-01`/`LW-02` and historical body prose intact; permits pinned industrial decimal/validation libraries in `GO`/`RUST`/`TS`/`OAC` (`S10-04`); resolves `C46-02` by replacing `"three repair attempts"` with identical **`max_candidate_evaluations = 16`**, **`max_active_wall_clock = 600s`**, frozen numeric `max_tokens`/`max_tool_calls`, and `T025` parent-inclusive quotas across all 7 arms; measures and publishes all **19 metrics (`M01`–`M19`)** across all predeclared pairwise contrasts (`WC`/`WD` vs each baseline, `WD` vs `WC`, `RUST` vs `OAC`); and enforces `B-RULE-01` (zero diagnostic-count correctness proxy), `B-RULE-02` (Five-Artifact Pre-Claim Freeze Gate), and the `C48-02` conjunctive non-regression improvement threshold.
- **Owner:** `T215` (`benchmarks/v2/`, V2 corpus freeze, 1,680-run archive, 10,000-resample bootstrap analysis, `.execution/reports/T215.md`).
- **Excluded owner:** Does not reimplement `T061` reusable runners, `T032` evidence aggregation, `T046` authority controller, V2 compiler/runtime semantics (`T204`–`T214`), V2 release packaging (`T216`), or V3 live external transactions (`T315`).
- **Dependency:** Depends on `T214`; blocks `T216` (unchanged).
- **Diagnostic/response:** No new compiler diagnostic codes; fails closed on pre-run freeze-manifest mismatch (`S10-01`), diagnostic-count correctness proxy (`S10-02`), hidden-test leakage, missing `GNATprove`/toolchain/model prerequisites (`not_run`/`blocked`), or incomplete matrix claims (`S10-12`).
- **Evidence:** All five frozen SHA-256 manifests (`corpus`, `oracle`, `held-out`, `budget`, `evidence provenance`), complete 1,680-cell raw archive, 10,000-resample task-clustered 7-arm × 19-metric tables, and explicit negative/inconclusive findings in `.execution/reports/T215.md`.
- **Acceptance impact:** Extends `V2-BENCH` and `BENCH` (`A11-01`–`12`) with `S10-01`–`S10-12` (including `LW-01` exact `Decimal`/Ada fixed-point proof-vs-fallback checks and `LW-02` Git `wolio.lock` v2 integrity checks).
- **Prerequisites:** Accepted revision-3.0 baseline, `T214`, owner approval of 1,680-run 7-arm compute/API budget, installed pinned `wolio`/Go/Rust/Node-TS/**`GNAT`+`GNATprove`** toolchains, independent dual corpus reviewers, protected `T025`/`T046` host controls, and controlled local Git fixtures.
- **Compatibility rule:** Preserves 24-task / 4-stratum layout, zero new crates/wire schemas/DAG edges, and historical `r3` (1,200-run) and 4-arm (960-run) lineage (`C46-02`, `C48-01`, `C48-02` reconciled). Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-024](../01-architecture/decisions/ADR-024-professional-vibe-coding-benchmark-and-success-metrics.md), [BENCHMARK_PLAN](../06-project-management/BENCHMARK_PLAN.md), [PREP-0048-benchmark-conflicts](../../.execution/blockers/PREP-0048-benchmark-conflicts.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T215` (`benchmarks/v2/`, reusing `T061` runner & `T063` bootstrap analyzer, `.execution/reports/T215.md`).
- **Excluded owner:** M06 V1 workflow corpus/runner creation (`T060`–`T063`), V2 release packaging (`T216`), V3 stateful/I/O/fuzzing benchmark (`T315`), and live banking adapters (`ADR-021`).
- **Semantic scope:** Freezing, executing, and analyzing `algorithm-v2-r4` (`24 tasks × 10 paired seeds × 7 primary arms = 1,680` primary runs across `WC`, `WD`, `GO`, `RUST`, `TS`, `SPARK`, `OAC`, plus optional `formal-r4`/`OAC-TS`) covering streams, collections, `Decimal`/`RoundingMode`, `[architecture]`, Git lock-2 (`LW-01`/`LW-02`), and all 19 metrics (`M01`–`M19`) under `max_candidate_evaluations = 16` (`C46-02`), `B-RULE-01`, `B-RULE-02`, and `C48-02`.
- **Diagnostic/response:** No new compiler diagnostic code; corpus/runner/report validators fail closed on diagnostic-count correctness proxies (`B-RULE-01`), missing 5-artifact freeze hashes (`B-RULE-02`), unequal evaluation budgets, or non-regression failures (`C48-02`).
- **Evidence:** All 5 SHA-256 freeze manifests, immutable 1,680-run raw JSONL archive, 10,000-resample paired bootstrap 95% CIs across `M01`–`M19`, baseline wins, and negative findings in `.execution/reports/T215.md`.
- **Positive acceptance:** 100% of 1,680 scheduled cells execute fairly (with pinned industrial decimal/validation libraries in baseline arms and pinned `GNAT`/`GNATprove` in `SPARK`) and publish reproducible 19-metric CIs.
- **Negative acceptance:** Omitted timeouts/failures, hidden-test leakage, diagnostic-count correctness claims (`S10-02`), incomplete campaigns (`S10-12`), or claiming live V3 DB/payment support from pure V2 `Decimal` runs fails validation.
- **Limitations:** Pure V2 algorithmic/collection/policy evaluation only—never tests live V3 database transactions, actors, or external payment settlement; negative performance does not block `T216` technical release.
- **External prerequisites:** Accepted Revision 3.0 baseline, `T214`, owner 7-arm `r4` budget approval (`1,680` runs) & `OAC-TS` choice, dual corpus reviewers/hidden oracles, pinned `GO`/`RUST`/`TS`/`GNAT`+`GNATprove` toolchains, and LLM API access.
- **Dependency:** Depends on: `T214`; blocks: `T216`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
