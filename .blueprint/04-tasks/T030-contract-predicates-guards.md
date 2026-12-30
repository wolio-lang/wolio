`.blueprint/04-tasks/T030-contract-predicates-guards.md`
# T030: Enforce nominal refinement boundaries and optional contract evaluation (`CONTRACT`)

| Field | Value |
|---|---|
| Milestone | `M03` |
| Priority | `P0` |
| Depends on | T024 |
| Blocks | T031 |
| Acceptance families | CONTRACT |
| Bounded areas | `crates/wolio-semantic` (contracts submodule), runtime (`crates/wolio-runtime`) |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T030.md` |

## Objective
Enforce First-Class Nominal Refinement Type boundaries (`PositiveInt`, `NonNegativeInt`,
`NonEmptyString`, `SanitizedString`, `type Name = Base where ...;`) as the primary
behavioral contract mechanism, and validate/evaluate optional `requires` and `ensures`
clauses cleanly for Adversarial Property Fuzzing without treating agent-authored
boolean predicates as self-referential proofs (`ADR-010` Pillar 1).

## Authority
- Normative: [CONTRACT_DESIGN.md](../02-specifications/CONTRACT_DESIGN.md), [CORE_V1.md](../02-specifications/language/CORE_V1.md), [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md)
- Decision: [ADR-010](../01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `CONTRACT`, [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V1.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)

## Scope
In scope:
- Purity and well-formedness checking for user-defined nominal refinement `where`
  predicates (`Bool`, pure expressions, no `operation` calls).
- Static well-formedness and `Bool` typing of optional `requires` and `ensures`
  clauses (plus rejection of tautological `ensures true` / `WOLIO-LINT-003`).
- Fuzz-harness evaluation order for optional `requires`/`ensures` when present
  and consumption of T021 refinement boundary checks across calls and fuzzing harnesses.
- Structured contract violation and predicate-fault diagnostics (`WOLIO-CONTRACT-001`..`004`).

Out of scope (owner):
- Static `errors`, `effects` and `dependencies` set enforcement (T031).
- `test` and `verify` CLI commands, Dual-Agent Property Fuzzing harness, and evidence aggregation (T032).
- Contract compatibility and `inspect`/`impact` queries (T033).
- Native IR/LLVM lowering (T050–T053).

## Normative requirements
- Operations whose invariants are captured by First-Class Nominal Refinement Types
  may omit `requires` and `ensures` completely (CONTRACT_DESIGN, CORE_V1).
- `requires` and `ensures` are strictly optional; self-authored clauses are never
  treated as self-referential proof certificates, and tautological clauses (`true`,
  `x == x`) are rejected (`WOLIO-LINT-003`) (ADR-010,
  CONTRACT_DESIGN).
- When optional `requires`/`ensures` are present, repeated clauses form conjunctions
  in source order. `requires` sees operation parameters; `ensures` additionally sees
  `result` bound to the entire return value, including `Result<T, E>`; `result` in
  `requires` is rejected with `WOLIO-CONTRACT-001` (CONTRACT_DESIGN, EVIDENCE_MODEL).
- Refinement `where` predicates and optional `requires`/`ensures` must have type `Bool`
  and permit literals, immutable parameter/`result` fields, builtin/nominal constructors,
  `.value`, operators, `if`, and exhaustive `match`. User `operation` calls inside
  refinements or predicates are forbidden (`WOLIO-CONTRACT-001`); literal `false` in
  `requires` or refinement bounds is diagnosed statically (CONTRACT_DESIGN).
- Failed `requires` produces `WOLIO-CONTRACT-002`; failed `ensures` produces
  `WOLIO-CONTRACT-003`; arithmetic faults during optional fuzz predicate evaluation
  produce `WOLIO-CONTRACT-004`, never a passing check (CONTRACT_DESIGN, EVIDENCE_MODEL).
- Diagnostics identify clause/refinement, operation, caller, and source span without
  dumping runtime argument values (CONTRACT_DESIGN, EVIDENCE_MODEL).
- A required production invariant must name its production enforcer (static,
  mandatory runtime guard, adapter/database constraint, or owner-approved
  mechanism). Fuzz-only clauses cannot be promoted silently, and a Critic or
  schema-valid result is not a universal/business oracle.
- The owner policy/oracle is a protected input. The implementation agent cannot
  weaken or replace it to obtain a passing candidate; changing it invalidates
  affected evidence and requires a separately authorized input change.

## Acceptance criteria
Positive and boundary:
- [ ] Operations omitting optional `requires`/`ensures` and relying solely on Nominal Refinement Types (`PositiveInt`, `NonNegativeInt`, `NonEmptyString`, `SanitizedString`, `type ... where`) check and execute cleanly
- [ ] Multiple optional `requires`/`ensures` clauses evaluate as conjunctions in source order with `Result` pattern matching
- [ ] Nested operation calls enforce refinement boundaries always and optional clauses only in adversarial fuzz mode

Rejection and failure:
- [ ] `result` in `requires`, non-`Bool` predicates, and `operation` calls in refinement/contract predicates fail with `WOLIO-CONTRACT-001`
- [ ] Literal `false` in `requires` or refinement predicates is diagnosed statically; false `requires` fails with `WOLIO-CONTRACT-002`
- [ ] False `ensures` fails with `WOLIO-CONTRACT-003`
- [ ] Tautological `ensures true` fails statically (`WOLIO-LINT-003`)
- [ ] Overflow, division by zero, or `MIN / -1` inside an optional fuzz clause fails with `WOLIO-CONTRACT-004`; a faulting try_from refinement returns ConstraintViolated
- [ ] Missing production enforcement for a required invariant records `unknown` and blocks the applicable gate
- [ ] Oracle/policy weakening or substitution is rejected and does not reuse prior evidence

Completion:
- [ ] Common gates in EXECUTION_CONTRACTS pass
- [ ] No semantics beyond the cited authority; no unrelated changes
- [ ] Report written under the EXECUTION_CONTRACTS report contract

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo run -p wolio-cli -- check --project <contract-fixture-project> --json
cargo run -p wolio-cli -- run --project <contract-fixture-project> --json
```
Evidence: `.execution/reports/T030.md` with the CONTRACT fixture list.

## Dependencies and open items
- Depends on: T024; blocks: T031.
- Open: none.

T021 owns refinement typing and construction. T030 consumes it; it does not implement
a second constructor checker. `run`/ordinary `test` do not evaluate optional clauses.
A false generated target requires filters a sample; a false nested requires fails
WOLIO-CONTRACT-002. These semantics are tested through the harness API here; T032
exposes the CLI and evidence aggregation.

## Revision 3.0 candidate integration

Source refinements and optional fuzz clauses remain separate from Assurance Contract metadata. T035/T036 own input/requirement semantics; no-choice obligations need no artificial decision. Production ledger balance is not a refinement/fuzz result. Retain all mandatory constructor checks and ordinary optional-clause not_run behavior.

Authority: [ADR-014](../01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md),
[CONTRACT_DESIGN](../02-specifications/CONTRACT_DESIGN.md),
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md),
[ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md).
These are required fixture designs, not executed evidence; status remains solely
in `.execution/task-status.md`.

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T030` (`crates/wolio-semantic`, `contracts` submodule; `crates/wolio-runtime` fuzz-mode clause evaluator).
- **Excluded owner:** Nominal refinement typing/construction (`T021`), static error/effect/dependency sets (`T031`), test discovery/evidence aggregation/scalar fuzz loop (`T032`), V2 `predicate`s (`T209`), and deductive proof (`T078`).
- **Semantic scope:** Purity and `Bool` validation of nominal `where` refinements and optional `requires`/`ensures` clauses, tautology rejection (`WOLIO-LINT-003`), and adversarial fuzz-mode evaluation of optional clauses (kept strictly `not_run` in ordinary `run`/`test`/`build`).
- **Diagnostic/response:** Emits `WOLIO-CONTRACT-001` (malformed/impure/literal-`false` predicate), `WOLIO-LINT-003` (tautological `ensures true`), and fuzz-mode-only `WOLIO-CONTRACT-002`/`003`/`004`.
- **Evidence:** `CONTRACT` conformance fixture results distinguishing ordinary-mode dynamic refinements from fuzz-mode optional clauses in `.execution/reports/T030.md`.
- **Positive acceptance:** Operations omitting optional clauses pass cleanly; nominal refinements enforce in every mode; valid conjunction `requires`/`ensures` evaluate deterministically in adversarial fuzz mode.
- **Negative acceptance:** `result` in `requires`, operation calls in predicates, literal `false` `requires` (`WOLIO-CONTRACT-001`), tautological `ensures true` (`WOLIO-LINT-003`), and fuzz-mode nested `requires`/`ensures`/overflow faults (`002`/`003`/`004`) fail.
- **Limitations:** Optional `requires`/`ensures` are fuzz-only (`A04`), never production runtime guards (`A03`) or deductive proofs (`A07`/`A08`, `S3-01`/`S3-04`); agent-written predicates never self-certify business correctness.
- **External prerequisites:** Accepted Revision 3.0 baseline and completed `T024`.
- **Dependency:** Depends on: `T024`; blocks: `T031`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
