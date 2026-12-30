`.blueprint/04-tasks/T021-nominal-record-enum-types.md`
# T021: Check nominal, record and enum types

| Field | Value |
|---|---|
| Milestone | `M02` |
| Priority | `P0` |
| Depends on | T020 |
| Blocks | T022 |
| Acceptance families | SEM (constructors, types) |
| Bounded areas | `crates/wolio-semantic` (types submodule), semantic support |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T021.md` |

## Objective
Statically type every non-generic `CORE_V1` expression and declaration —
nominal types, First-Class Nominal Refinement Types, records, closed enums,
operators, lets, blocks, branches and operation calls — rejecting mismatches
with structured diagnostics.

## Authority
- Normative: [CORE_V1.md](../02-specifications/language/CORE_V1.md) (types, nominal refinements, values, Zero-Unsafe Invariant), [CONTRACT_DESIGN.md](../02-specifications/CONTRACT_DESIGN.md), [DIAGNOSTIC_SPEC.md](../02-specifications/verification/DIAGNOSTIC_SPEC.md) (Tier 1 `TYPE_RESOLUTION` and Tier 5 `WOLIO-LINT-006`), [SEMANTIC_MODEL.md](../02-specifications/SEMANTIC_MODEL.md) (interned types), [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md) (code registry)
- Decision: [ADR-010](../01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `SEM`, [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V1.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)

## Scope
In scope: builtin `Bool`, `Int`, `String`, `Unit`; First-Class Nominal
Refinement builtins (`PositiveInt`, `NonNegativeInt`, `NonEmptyString`,
`SanitizedString`, `RefinementError`); unrefined nominal declarations and user
refinement declarations (`type Name = Base where (v) => expr;`); `R::try_from`
smart constructors and static constant checking on `R(const_expr)`; `.value`
extraction; records; closed enums and their constructors; operator, let, block,
if-branch and call typing; recursive value-type rejection.

Out of scope (owner):
- `Option`/`Result`, other builtin generics, `unit()`, match and Result-handling
  obligations (T022); persistent identity hashing (T023); entry signature
  checks at run (T024); optional `requires`/`ensures` and Adversarial Property
  Fuzzing (T030, T032); error/effect sets (T031).

## Normative requirements
- `type CustomerId = Int;` creates an unrefined nominal type, not an alias;
  `CustomerId(1)` constructs it; `.value` extracts the representation; distinct
  nominal types do not coerce. Recursive value-type declarations are rejected
  (CORE_V1).
- First-Class Nominal Refinement Types (`PositiveInt`, `NonNegativeInt`,
  `NonEmptyString`, `SanitizedString`, and `type Name = Base where (v) => expr;`)
  enforce pure `Bool` constraints without `operation` calls (`WOLIO-CONTRACT-001`):
  - `R::try_from(base_val) -> Result<R, RefinementError>` is the total runtime
    boundary constructor (checking wrapped base refinements transitively).
  - Direct `R(const_expr)` is permitted only on compile-time constant
    expressions statically proven to satisfy the refinement; falsifiable constants
    (e.g., `PositiveInt(0)`) and unvalidated runtime expressions passed to `R(...)`
    fail static type checking with `WOLIO-TYPE-001` (CORE_V1, CONTRACT_DESIGN).
- Records require exactly their declared named fields; declaration order does
  not affect construction. Enum variants have zero or one payload and are strictly
  closed algebraic sums; constructors are `E::V` and `E::V(x)` (CORE_V1).
- `+ - * / %` and ordering accept Int; equality accepts identical types
  recursively, including records/enums; logical operators accept Bool. No
  implicit conversions, truthiness, null, float or string concatenation (CORE_V1).
- Lets are immutable; a block's final expression is its result; branch results
  must have the same type. Operation signatures are explicit (CORE_V1).
- **Statement expression `Unit`-only rule:** A statement expression (`expr;`)
  inside a block is permitted only if `expr` has type `Unit`. Discarding any
  non-`Unit` expression without binding is a type error (`WOLIO-TYPE-001`) and
  lint error (`WOLIO-LINT-006`) (CORE_V1, DIAGNOSTIC_SPEC).
- Types are interned semantic nodes, not text aliases; nominal identity is the
  declaration, not its name text (SEMANTIC_MODEL).
- Incompatible types use `WOLIO-TYPE-001` (EVIDENCE_MODEL).

## Acceptance criteria
Positive and boundary:
- [ ] Nominal construction, `.value` extraction, and `PositiveInt`/`NonNegativeInt`/`NonEmptyString`/`SanitizedString` constant construction type-check
- [ ] User `type Name = Base where (v) => expr;` and `R::try_from(...) -> Result<R, RefinementError>` type-check and validate constants statically
- [ ] Records construct with fields in any order; field access types correctly
- [ ] Enum constructors with zero and one payload type-check
- [ ] Recursive structural equality on records/enums type-checks

Rejection and failure:
- [ ] Nominal mismatch, including two nominals over the same representation or refinement base
- [ ] Invalid constant refinement (`PositiveInt(0)`, `NonEmptyString("")`) or direct non-constant `R(expr)` without `try_from` fails with `WOLIO-TYPE-001`
- [ ] Missing, extra or duplicate record fields
- [ ] Bad call arity and argument types
- [ ] Recursive value-type declarations
- [ ] Non-Bool conditions, mismatched branches, implicit conversions
- [ ] Non-`Unit` statement expression (`expr;`) discarding a value is rejected with `WOLIO-TYPE-001` / `WOLIO-LINT-006`

Completion:
- [ ] Common gates in EXECUTION_CONTRACTS pass
- [ ] No semantics beyond the cited authority; no unrelated changes
- [ ] Report written under the EXECUTION_CONTRACTS report contract

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo run -p wolio-cli -- check --project <sem-fixture-project> --json
```
Evidence: `.execution/reports/T021.md` with the SEM fixture list.

## Dependencies and open items
- Depends on: T020; blocks: T022.
- Open: none.


Checked-constructor detail: try_from accepts the immediate declared base type;
false or faulting constraints return RefinementError::ConstraintViolated.
Malformed constraints fail static checking (WOLIO-CONTRACT-001); invalid direct
constant construction fails WOLIO-TYPE-001. Distinct nominal wrappers with equal
base representations/refinement bounds remain distinct valid domain identities.

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T021` (`crates/wolio-semantic`, `types` submodule).
- **Excluded owner:** `Option`/`Result`/`unit()`/exhaustive `match` (`T022`), persistent `sym_` graph (`T023`), runtime `try_from` execution (`T024`), optional `requires`/`ensures` fuzzing (`T030`), and state-transition legality proofs (`T077`/`T078`, per `C28-01`).
- **Semantic scope:** Static typing of `CORE_V1` scalars, nominal types, First-Class Nominal Refinement Types (`PositiveInt`, `NonNegativeInt`, `NonEmptyString`, `SanitizedString`, user `where`, `R::try_from`, static constant validation), records, closed enums, operators, lets, blocks, and non-`Unit` statement discard checks.
- **Diagnostic/response:** Emits `WOLIO-TYPE-001` (type/nominal/arity/constant-refinement/recursive-value errors), `WOLIO-CONTRACT-001` (malformed/non-pure refinement predicates), and `WOLIO-LINT-006` (non-`Unit` statement discard).
- **Evidence:** Type-checker tests and `SEM` nominal/refinement/record/enum fixture results recorded in `.execution/reports/T021.md`.
- **Positive acceptance:** Valid nominal constructors, `.value`, built-in and user `where` refinements on valid constants, `R::try_from(...) -> Result<R, RefinementError>`, records, and closed enum variants type-check deterministically.
- **Negative acceptance:** Nominal mismatches, invalid constant refinements (`PositiveInt(0)`), direct non-constant `R(expr)` without `try_from`, malformed/impure `where` predicates (`WOLIO-CONTRACT-001`), recursive value types (`WOLIO-TYPE-001`), and discarded non-`Unit` statements (`WOLIO-LINT-006`) fail.
- **Limitations:** Static type and variant membership only (`A02`); closed enums do not automatically prove domain state-transition legality (`C28-01`), and refinements do not enforce cross-record ledger invariants (`S3-11`).
- **External prerequisites:** Accepted Revision 3.0 baseline and completed `T020`.
- **Dependency:** Depends on: `T020`; blocks: `T022`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
