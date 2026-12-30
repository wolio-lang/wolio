`.blueprint/04-tasks/T212-v2-anti-workaround-analyzer.md`
# T212: Extend anti-workaround analyzer for V2 predicates, refinements, streams, and constants

| Field | Value |
|---|---|
| Milestone | `M10` |
| Priority | `P0` |
| Depends on | T211 |
| Blocks | T213 (M11 entry) |
| Acceptance families | V2-AGENT, ANALYZER; completes M10 |
| Bounded areas | `crates/wolio-semantic` (submodule `analyzer`), `crates/wolio-verify` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T212.md` |

## Objective
Harden `crates/wolio-semantic::analyzer` for `CORE_V2` so AI agents cannot declare
vacuous `predicate` bodies or tautological refinement `where` clauses, hide
forbidden constants inside `Decimal`/`UInt`/`format(...)` expressions, or mirror
test literals on `UInt`/`Decimal` inputs, completing M10.

## Authority
- Normative: [DIAGNOSTIC_SPEC.md](../02-specifications/verification/DIAGNOSTIC_SPEC.md), [CORE_V2.md](../02-specifications/language/CORE_V2.md), [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md)
- Decision: [ADR-008](../01-architecture/decisions/ADR-008-multi-version-anti-workaround-roadmap.md), [ADR-010](../01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V2.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V2.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `V2-AGENT` and `ANALYZER`, M10 row of [DELIVERY_PLAN.md](../06-project-management/DELIVERY_PLAN.md), [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)

## Self-contained implementation context
- **V2 Analyzer Extensions (`crates/wolio-semantic::analyzer`):**
  1. **`WOLIO-ANALYZER-001` (Vacuous Predicate / Tautological Refinement Bypass — `error`):**
     - Reject any `predicate` declaration whose body is literal `true`, constant-folds to `true` (e.g., `1 == 1`), or ignores any of its declared parameters.
     - Reject any nominal refinement `type Name = Base where ...;` whose constraint is literal `true` or ignores its bound value.
  2. **`WOLIO-ANALYZER-004` (Extended Constant-Folding Forbidden Literals — `error`):**
     - Extend the constant folder to evaluate pure `UInt` (`UInt::of(...)`, `+ - * / %`), `Decimal` (`Decimal::of(...)`, `Decimal::from_scaled(...)`, `+ - * / %`), `Stream` constant expressions, and `format("...", <constant_args...>)` expressions.
     - If a folded `UInt` or integer-valued `Decimal` matches `forbidden_int_literals`, or a folded `format(...)` result matches `forbidden_string_literals` in `wolio.toml` `[analysis]`, emit `WOLIO-ANALYZER-004`.
  3. **`WOLIO-ANALYZER-005` (Extended Test-Literal Mirroring — `warning`):**
     - Extend test-literal mirroring detection to `UInt` and `Decimal` test inputs (detecting when a production `if`/`match` or stream `filter` compares a parameter directly against a non-boundary `Decimal`/`UInt` constant copied from a `test` block).

## Scope
In scope:
- Vacuous `predicate` and refinement `where` detection under `WOLIO-ANALYZER-001`.
- Constant folding for `UInt`, `Decimal`, and `format(...)` under `WOLIO-ANALYZER-004`.
- Test-literal mirroring detection for `UInt` and `Decimal` under `WOLIO-ANALYZER-005`.
- Integration with `wolio verify` and `wolio agent` (`plan` / `apply` / `finalize`).

Out of scope (owner):
- Native IR/LLVM lowering for V2 constructs (T213).

## Normative requirements
- A `predicate` body or nominal refinement `where` clause that is `true`, constant-folds to `true`, or ignores its parameter is a verification bypass and fails with `WOLIO-ANALYZER-001` (`error`), blocking `verify`, `apply`, and `finalize` (V2-TASKS, IMPLEMENTATION_SPECIFICATION_V2, DIAGNOSTIC_SPEC).
- Constant-folded `UInt`, `Decimal`, and `format(...)` expressions in production implementations that yield configured `forbidden_int_literals` or `forbidden_string_literals` fail with `WOLIO-ANALYZER-004` (`error`) (V2-TASKS, DIAGNOSTIC_SPEC).
- `WOLIO-ANALYZER-005` warnings on `UInt`/`Decimal` test-literal mirroring are reported in `diagnostics` without failing `verify` or escalating approval tiers (DIAGNOSTIC_SPEC).

## Acceptance criteria
Positive and boundary:
- [ ] `predicate` declarations referencing all parameters (and stream pipelines without forbidden literals) pass analyzer checks
- [ ] `Decimal`, `UInt`, and `format(...)` expressions not matching forbidden literals pass `WOLIO-ANALYZER-004`

Rejection and failure:
- [ ] A `predicate` body or refinement `where` clause that is `true`, `1 == 1`, or ignores one of its parameters fails with `WOLIO-ANALYZER-001`
- [ ] `Decimal::of(99) + Decimal::of(1)` when `100` is in `forbidden_int_literals`, or `format("secret_{}", "key")` when `"secret_key"` is in `forbidden_string_literals`, fails with `WOLIO-ANALYZER-004`
- [ ] Production branch comparing a `Decimal` parameter to an exact non-boundary test literal emits a `WOLIO-ANALYZER-005` warning

Completion:
- [ ] All M10 `DELIVERY_PLAN` and `ACCEPTANCE_MATRIX` (`V2-PRED`, `V2-ARCH`, `V2-AGENT`, `ANALYZER`) gates pass
- [ ] Common gates in EXECUTION_CONTRACTS pass; no unrelated changes
- [ ] Report written in `.execution/reports/T212.md`

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Evidence: `.execution/reports/T212.md` with V2 analyzer fixtures and M10 milestone completion check.

## Dependencies and open items
- Depends on: T211; blocks: T213 (and therefore M11).
- Open: none.

## Session 4 verification contract

Preserve Session 4 root_cause fields when extending ANALYZER-005 to UInt/Decimal
and streams. Heuristics remain warnings; independent reproduced property failures
use VERIFY-002. Inherit safe-prune ordering, root-cause redaction and global closure
checks from T044, without introducing a second analyzer or approval category.

Authority: [DIAGNOSTIC_SPEC](../02-specifications/verification/DIAGNOSTIC_SPEC.md) and
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T212` (`crates/wolio-semantic::analyzer`, `crates/wolio-verify`).
- **Excluded owner:** V1 analyzer core (`T044`), V2 native lowering (`T213`), and V3 `with_mock` rejection (`T309`, `WOLIO-ANALYZER-006`).
- **Semantic scope:** Extending anti-workaround analyzer rules to V2 constructs: rejecting vacuous `predicate`/refinement `where` bodies (`true`, `1 == 1`, ignored params) with `WOLIO-ANALYZER-001` and extending `WOLIO-ANALYZER-004` constant folding and `WOLIO-ANALYZER-005` test-literal mirroring to `Decimal`, `UInt`, `Stream`, and `format(...)`.
- **Diagnostic/response:** Extends `WOLIO-ANALYZER-001` (`error`), `WOLIO-ANALYZER-004` (`error`), and `WOLIO-ANALYZER-005` (`warning`, `certainty: suspected`) with `root_cause`; introduces no new code.
- **Evidence:** `V2-AGENT` and `ANALYZER` positive/negative V2 analyzer fixture results recorded in `.execution/reports/T212.md`.
- **Positive acceptance:** Legitimate `Decimal`, `UInt`, `Stream`, `predicate`, and `format` implementations pass without false blocking; `ANALYZER-005` warnings do not block valid code.
- **Negative acceptance:** Vacuous `predicate`s (`WOLIO-ANALYZER-001`), constant-folded forbidden `Decimal`/`UInt`/`format` literals (`WOLIO-ANALYZER-004`), and test-literal mirroring (`WOLIO-ANALYZER-005` warning + independent fuzz check) are detected.
- **Limitations:** Static pattern/constant-folding hygiene only; never replaces independent behavioral oracles or proves arbitrary business equivalence.
- **External prerequisites:** Accepted Revision 3.0 baseline and completed `T211`.
- **Dependency:** Depends on: `T211`; blocks: `T213` (M11 entry).
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
