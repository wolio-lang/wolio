`.blueprint/04-tasks/T031-errors-effects-dependencies.md`
# T031: Enforce declared errors, transitive effects and operation dependencies

| Field | Value |
|---|---|
| Milestone | `M03` |
| Priority | `P0` |
| Depends on | T030 |
| Blocks | T035 |
| Acceptance families | EFFECT |
| Bounded areas | `crates/wolio-semantic` (effects submodule) |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T031.md` |

## Objective
Statically enforce conservative `errors`, transitive `effects` and explicit
`dependencies` clauses across all operations and implementations, completing the
M03 contract clause profile.

## Authority
- Normative: [CONTRACT_DESIGN.md](../02-specifications/CONTRACT_DESIGN.md), [CORE_V1.md](../02-specifications/language/CORE_V1.md), [INTERFACE_CONTRACTS.md](../02-specifications/INTERFACE_CONTRACTS.md), [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `EFFECT`, [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V1.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)

## Scope
In scope:
- Static set verification of `errors`, `effects`, `dependencies` and `intent`
  clauses already parsed, type-checked and permitted in M02; set verification
  is not_run until this task (CORE_V1/INTERFACE/T024).
- Static conservative analysis of possible `Result::Err` variants against
  declared `errors`, reusing T022's `Result`-handling analysis.
- Transitive `effects` upper-bound checking and explicit `dependencies` call
  checking, including `console::print`.

Out of scope (owner):
- Predicate typing and runtime guards (T030); `test` and `verify` commands and
  reachable-error test coverage gates (T032); compatibility diffs (T033).

## Normative requirements
- Missing `effects`, `dependencies` or `errors` clauses denote the empty set;
  duplicate list clauses or duplicate entries within a set clause are rejected
  (CORE_V1, MUTATION_SCHEMA_V1).
- Every called operation must be listed in `dependencies`, including local
  calls and `console::print`; type/enum/nominal constructors and `unit()` are
  exempt. Undeclared operation calls fail with `WOLIO-DEPENDENCY-001` (CORE_V1,
  EVIDENCE_MODEL).
- Effects are upper bounds and propagate transitively from every called
  operation. `console::print(String) -> Unit` has effect `Console::Write`. Any
  direct or transitive effect absent from the caller's declared `effects` fails
  with `WOLIO-EFFECT-001` (CORE_V1, CONTRACT_DESIGN, EVIDENCE_MODEL).
- If an operation returns `Result<T,E>`, `E` must be a declared enum and
  `errors` lists its fully qualified variants (`Enum::Variant`). The
  implementation's possible `Err` variants must be a subset of `errors`. A call
  returning `Result<_,E>` conservatively contributes all of the callee's
  declared `errors` unless exhaustive matching handles them. Unused declared
  variants are allowed; for a non-`Result` return type, `errors` must be empty.
  Violations fail with `WOLIO-ERROR-001` (CONTRACT_DESIGN, EVIDENCE_MODEL).

## Acceptance criteria
Positive and boundary:
- [ ] Propagated error and effect sets pass when declared on caller operations
- [ ] `Result` errors handled by exhaustive `match` do not require declaration in caller `errors`
- [ ] Unused declared error variants and `intent` clauses are accepted

Rejection and failure:
- [ ] Undeclared constructed or propagated `Err` variants fail with `WOLIO-ERROR-001`
- [ ] Non-empty `errors` on a non-`Result` operation or non-enum `E` is rejected
- [ ] Direct or hidden transitive effects not declared in `effects` fail with `WOLIO-EFFECT-001`
- [ ] Calling a local, imported or `console::print` operation omitted from `dependencies` fails with `WOLIO-DEPENDENCY-001`
- [ ] Discarded or unhandled `Result` bindings fail with `WOLIO-ERROR-001`

Completion:
- [ ] Common gates in EXECUTION_CONTRACTS pass
- [ ] No semantics beyond the cited authority; no unrelated changes
- [ ] Report written under the EXECUTION_CONTRACTS report contract

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo run -p wolio-cli -- check --project <effect-fixture-project> --json
```
Evidence: `.execution/reports/T031.md` with the EFFECT fixture list.

## Dependencies and open items
- Depends on: T030; blocks: T035.
- Open: none.

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T031` (`crates/wolio-semantic`, `effects` submodule).
- **Excluded owner:** Predicate/refinement typing (`T030`), assurance input normalization (`T035`), `test`/`verify` execution (`T032`), M04 analyzer auto-pruning (`T044`), and V3 `[capabilities]` manifest checking (`T308`).
- **Semantic scope:** Conservative static verification of declared `errors [...]` variants, transitive `effects [...]` upper bounds, and explicit `dependencies [...]` operation call lists across `CORE_V1` (reconciling `A10-12` M02 staging).
- **Diagnostic/response:** Emits `WOLIO-ERROR-001` (undeclared `Result::Err` variant), `WOLIO-EFFECT-001` (undeclared direct/transitive effect), and `WOLIO-DEPENDENCY-001` (undeclared callee).
- **Evidence:** `EFFECT` conformance fixture results (including `A10-12` M02-vs-M03 staging fixtures) recorded in `.execution/reports/T031.md`.
- **Positive acceptance:** Accurately propagated `errors`, transitive `effects`, and explicit `dependencies` pass statically, including unused declared error variants kept as conservative upper bounds.
- **Negative acceptance:** Undeclared `Err` variants (`WOLIO-ERROR-001`), hidden direct/transitive effects (`WOLIO-EFFECT-001`), undeclared operation calls (`WOLIO-DEPENDENCY-001`), and discarded `Result`s are rejected.
- **Limitations:** Conservative static upper-bound analysis (`A02`) only; does not prove error recovery is business-correct or enforce host/OS network/filesystem containment (`T025`/`T308`).
- **External prerequisites:** Accepted Revision 3.0 baseline and completed `T030`.
- **Dependency:** Depends on: `T030`; blocks: `T035`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
