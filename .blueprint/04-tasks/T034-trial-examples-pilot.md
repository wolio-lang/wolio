`.blueprint/04-tasks/T034-trial-examples-pilot.md`
# T034: Deliver M03 trial examples, user documentation and pilot benchmark

| Field | Value |
|---|---|
| Milestone | `M03` |
| Priority | `P0` |
| Depends on | T033 |
| Blocks | T040, T050 |
| Acceptance families | TRIAL; completes M03 |
| Bounded areas | examples, user documentation, `benchmarks/pilot` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T034.md` |

## Objective
Ship the three runnable M03 trial examples, three sequential change cycles,
fresh-user trial documentation and the six-task pilot benchmark with raw
results, completing the M03 trial stop point.

## Authority
- Normative: [DELIVERY_PLAN.md](../06-project-management/DELIVERY_PLAN.md) (Trial stop point and Benchmark protocol), [RELEASE_CRITERIA.md](../05-quality/RELEASE_CRITERIA.md) (M03 trial), [CORE_V1.md](../02-specifications/language/CORE_V1.md), [CONTRACT_DESIGN.md](../02-specifications/CONTRACT_DESIGN.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `TRIAL`, M03 row of [DELIVERY_PLAN.md](../06-project-management/DELIVERY_PLAN.md), [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)
- Taxonomy & Implementation: [AI_BUG_TAXONOMY.md](../06-project-management/AI_BUG_TAXONOMY.md), [IMPLEMENTATION_SPECIFICATION_V1.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)

## Scope
In scope:
- Three runnable examples: bounded discount calculation (using First-Class Nominal
  Refinement Types `type DiscountPct = Int where ...;` / `NonNegativeInt`),
  nominal-ID lookup returning typed errors, and a multi-operation order total.
- Fixture demonstrating a wrong implementation that passes type checking but
  fails Adversarial Property Fuzzing / `ensures`, plus three sequential change cycles
  with `impact`/`verify`.
- Fresh-user installation and usage documentation covering `init`, `check`,
  `run`, `test`, `inspect`, `impact` and `verify` without LLVM or agent
  orchestration, stating actual V1 limitations.
- Six-task, three-run-per-language descriptive pilot comparing Wolio and
  TypeScript (with optional Go/Rust arms) and publishing raw run records.

Out of scope (owner):
- Local agent mutation protocol (T040–T044); native LLVM backend (T050–T053);
  10-task expanded workflow evaluation (T060–T063); V2 24-task evaluation (T215).

## Normative requirements
- M03 ships three runnable examples (bounded discount, nominal-ID lookup with
  typed errors, multi-operation order total), a type-valid implementation that
  fails `ensures`, and three sequential contract/implementation change cycles
  (DELIVERY_PLAN).
- A fresh user can `init`, `check`, `run`, `test`, `inspect`, `impact` and
  `verify` from pinned Cargo source without LLVM or agent tooling; documentation
  states actual limitations and makes no claim of universal proof
  (DELIVERY_PLAN, RELEASE_CRITERIA).
- Pilot benchmark runs 6 tasks (implement, edge-case fix, wrong nominal ID,
  missing error branch, contract change, multi-operation regression) × 3 runs
  per language (Wolio and strict TypeScript; Go/Rust optional) under a frozen
  prompt/budget/model configuration (3 repair attempts, 10 minutes/task),
  retaining all failures, timeouts, hashes and raw outputs (DELIVERY_PLAN).
- Pilot results are descriptive only; negative findings are published without
  selective omission. Missing model API access/budget makes the pilot BLOCKED,
  never simulated (DELIVERY_PLAN, EXECUTION_CONTRACTS).

## Acceptance criteria
Positive and boundary:
- [ ] All three trial examples pass `check`, `run`, `test`, `inspect`, `impact` and `verify` from a clean directory
- [ ] Three sequential change cycles produce expected `impact` diffs and updated `verify` evidence
- [ ] Six-task × three-run pilot harness records prompts, tool/model versions, hashes and raw outcomes

Rejection and failure:
- [ ] Wrong implementation fixture passes `check` (types) and fails `ensures` (`WOLIO-CONTRACT-003`) under adversarial fuzzing
- [ ] Unsuccessful pilot runs, timeouts and limitations are retained and documented without omission

Completion:
- [ ] All M03 DELIVERY_PLAN and RELEASE_CRITERIA trial gates pass
- [ ] Common gates in EXECUTION_CONTRACTS pass; no unrelated changes
- [ ] Report written under the EXECUTION_CONTRACTS report contract

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Execute every documented trial command (`init`, `check`, `run`, `test`,
`inspect`, `impact`, `verify`) from a fresh directory and run the six-task,
three-run-per-language pilot defined in `DELIVERY_PLAN.md`.
Evidence: `.execution/reports/T034.md` with trial command transcripts and raw pilot records.

## Dependencies and open items
- Depends on: T033; blocks: T040, T050.
- Execution prerequisites: pinned Rust toolchain; model API access and budget
  for pilot benchmark runs (record a blocker under `.execution/blockers/` if
  unavailable).
- Open: none.

## Revision 3.0 candidate integration

Keep the original three runnable examples, pilot and change cycles. Add a local-data acceptance walkthrough for owner requirement→authorized provisioned decision→contract composition→missing implementation→repair→evidence. It requires T035/T036/T032, not Git PM or interactive M04 adoption. Live Decimal/payment/runtime and AI question transport are not M03 results; full dialogue is tested after T047. Fixtures use illustrative policy/oracles without production authority.

Authority: [ADR-014](../01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md),
[CONTRACT_DESIGN](../02-specifications/CONTRACT_DESIGN.md),
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md),
[ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md).
These are required fixture designs, not executed evidence; status remains solely
in `.execution/task-status.md`.

## Revision 3.0 Session 10 descriptive pilot boundary and anti-gaming alignment (`ADR-020` / `ADR-024`)

- **Prior boundary:** Six-task × 3-run descriptive pilot (`pilot-r3`) comparing Wolio and strict TypeScript (optional Go/Rust) under 3 linear CLI repair attempts and 10-minute active budget, publishing raw records without comparative superiority claims.
- **New boundary:** Reconciles `T034` with `ADR-024` (`S10-01`–`S10-04`) and `C46-02`: explicitly retains `3` linear CLI repair attempts for `pilot-r3` because `M03` predates `M04` (`T044`) MCTS exploration (`max_candidate_evaluations = 16` starts at `M06` `T060`–`T063`); allows optional `SPARK` and `OAC` descriptive pilot columns (+18 runs each) without expanding mandatory `36`-run M03 scope; prohibits raw diagnostic counts as a correctness metric (`B-RULE-01`); records the pre-`M04` descriptive subset of `M01`–`M19` (`M01`, `M05`, `M06`, `M08`, `M11`, `M12`, `M13`, `M14`, `M15`, `M16`, `M18`, `M19`; `M02`–`M04`/`M07` marked `not_applicable` / `not_run` before `M04`/`M07-F`); and forbids comparative victory claims prior to `M06` Five-Artifact Pre-Claim Freeze (`B-RULE-02`).
- **Owner:** `T034` (`examples/`, trial user docs, `benchmarks/pilot`, `.execution/reports/T034.md`).
- **Excluded owner:** Does not own `M04` interactive dialogue (`T047`) or MCTS repair (`T044`), the 7-arm reusable comparative harness (`T061`), `M06`/`M11`/`M15` comparative benchmarks (`T060`–`T063`, `T215`, `T315`), or optional `M07-F` formal verification (`T075`–`T079`).
- **Dependency:** Depends on `T033`; blocks `T040`, `T050` (unchanged).
- **Diagnostic/response:** No new compiler diagnostic codes; pilot validation rejects missing raw failure/timeout logs or diagnostic-count correctness proxies (`B-RULE-01`).
- **Evidence:** Frozen `pilot-r3` manifest hashes, trial command transcripts, raw 36-run JSONL archive retaining all failures/timeouts, and explicit descriptive limitations.
- **Acceptance impact:** Adds `B-RULE-01` (zero diagnostic-count correctness proxy) and `M18` zero-code-review compliance checks to `TRIAL` without altering mandatory M03 example or run counts.
- **Prerequisites:** Accepted revision-3.0 baseline, `T033`, pinned Rust toolchain, and real model API access/budget (missing access makes pilot `BLOCKED`, never simulated).
- **Compatibility rule:** Preserves `pilot-r3` 36-run mandatory scope and 3-attempt pre-MCTS pilot budget while resolving `C46-02` cleanly against `M06`+. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-024](../01-architecture/decisions/ADR-024-professional-vibe-coding-benchmark-and-success-metrics.md), [BENCHMARK_PLAN](../06-project-management/BENCHMARK_PLAN.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T034` (`examples/`, trial user documentation, `benchmarks/pilot`, `.execution/reports/T034.md`).
- **Excluded owner:** M04 JSONL agent/MCTS protocol (`T040`–`T047`), M05 LLVM native backend (`T050`–`T053`), M06 7-arm `workflow-v1-r4` comparative benchmark (`T060`–`T063`), and V2/V3 runtime features.
- **Semantic scope:** M03 standalone trial checkpoint delivering three runnable V1 examples, a contract-failing wrong-implementation fixture, three change cycles, fresh-user documentation, and the 6-task pre-`M04` descriptive pilot (`pilot-r3`: 36 mandatory runs, 3 linear CLI repair attempts, `C46-02` preserved).
- **Diagnostic/response:** Consumes M01–M03 diagnostics (`WOLIO-CONTRACT-003`, `WOLIO-VERIFY-002`, `WOLIO-ASSURANCE-001`..`003`); no new compiler diagnostic code.
- **Evidence:** Runnable example/change-cycle transcripts and archived 36-run pilot JSONL telemetry (reporting available `M01`–`M19` subset without diagnostic-count correctness proxies, `B-RULE-01`) in `.execution/reports/T034.md`.
- **Positive acceptance:** Fresh users install from pinned Rust sources and run `init`/`check`/`run`/`test`/`inspect`/`impact`/`verify` across all three examples and three change cycles without LLVM; pilot archives all 36 raw runs honestly.
- **Negative acceptance:** Deliberately wrong implementation fails adversarial fuzzing/`ensures`; missing model API/budget marks pilot runs `blocked`/`not_run` (never simulated); raw diagnostic counts cannot be reported as correctness (`S10-02`).
- **Limitations:** Descriptive M03 trial only—proves neither comparative superiority over Go/Rust/TS/SPARK/OAC (`T060`–`T063`) nor live payment/database/native support.
- **External prerequisites:** Accepted Revision 3.0 baseline, `T033`, pinned Rust toolchain, and LLM API access/budget for the 36-run pilot (blocker recorded if absent).
- **Dependency:** Depends on: `T033`; blocks: `T040`, `T050`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
