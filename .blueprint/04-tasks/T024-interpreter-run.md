`.blueprint/04-tasks/T024-interpreter-run.md`
# T024: Implement the interpreter, runtime and `run` command

| Field | Value |
|---|---|
| Milestone | `M02` |
| Priority | `P0` |
| Depends on | T025 |
| Blocks | T030 |
| Acceptance families | RUN; completes M02 |
| Bounded areas | runtime/interpreter (`crates/wolio-runtime`), CLI (`crates/wolio-cli`) |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T024.md` |

## Objective
Execute checked `CORE_V1` programs from the manifest entrypoint with checked
64-bit integer arithmetic and captured console output through `wolio run`.

## Authority
- Normative: [CORE_V1.md](../02-specifications/language/CORE_V1.md) (milestone staging rule), [DELIVERY_POLICY.md](../03-implementation/DELIVERY_POLICY.md) (interpreter first), [INTERFACE_CONTRACTS.md](../02-specifications/INTERFACE_CONTRACTS.md) (CLI and output), [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md)
- Decision: [ADR-008](../01-architecture/decisions/ADR-008-multi-version-anti-workaround-roadmap.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `RUN`, M02 row of [DELIVERY_PLAN.md](../06-project-management/DELIVERY_PLAN.md), [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)

## Self-contained implementation context
- **Crate:** `crates/wolio-runtime` (depends on `wolio-ast`, `wolio-semantic`, `wolio-diagnostics`; never depends on LLVM or `wolio-codegen`).
- **M02 vs M03 clause staging rule (`ADR-008`, `ADR-010`, `CORE_V1.md`):**
  - First-Class Nominal Refinement Types (`PositiveInt`, `NonNegativeInt`, `NonEmptyString`, `SanitizedString`, `type Name = Base where ...;`, and `R::try_from`) plus declarative `effects [...]`, `dependencies [...]`, `errors [...]`, and `intent "..."` clauses are parsed, type-checked, and **permitted** in M02 programs (`R::try_from` executes its refinement predicate deterministically at runtime; static set verification of `effects`/`dependencies`/`errors` is reported `not_run` until `T031`).
  - Optional requires/ensures remain not_run in ordinary execution; T030 adds well-formedness and fuzz-only evaluation.
- **`wolio run --json` envelope:** Includes `"output": "<captured_console_stdout>"` and `"result": { "value": 42 }` (or `"value": null` for `Unit`).

## Scope
In scope: sequential evaluation of typed semantic expressions, checked `Int` arithmetic, immutable values, `console::print`, entrypoint selection, `run` human/JSON output and exit status, and not_run evidence for optional clauses.

Out of scope (owner):
- Contract predicate evaluation and guards (T030); static `errors`/`effects`/`dependencies` set checks (T031); `test` (T032); native execution and `build` (T050–T053).

## Normative requirements
- Left-to-right evaluation; `&&`, `||`, `if`, and `match` evaluate only the selected continuation (CORE_V1).
- Statement expressions (`expr;`) in a block are evaluated for their side effect
  (e.g. `console::print(...)`) and the resulting value discarded; this is safe
  because T021 guarantees only `Unit`-typed expressions reach this position (CORE_V1).
- Overflow, division by zero, and `MIN / -1` are runtime faults (`WOLIO-RUNTIME-001`, exit `1`); division truncates toward zero; remainder takes the dividend's sign; `MIN % -1` is `0`; arithmetic never wraps (CORE_V1, INTERFACE_CONTRACTS).
- Values are immutable with no observable identity; immutable storage may be shared via reference counting (CORE_V1, DELIVERY_POLICY).
- `console::print(String) -> Unit` is the sole host adapter; no clock, randomness, environment, or network (CORE_V1, DELIVERY_POLICY).
- Entry `main() -> Unit` or `main() -> Int` is selected by `[entrypoint]`, must be public; libraries may omit it, but `run` requires it (CORE_V1, INTERFACE_CONTRACTS).
- Human `run` prints console output then the `Int` result and newline; JSON adds `output` and `result.value` (integer, or `null` for `Unit`); exit status follows `EVIDENCE_MODEL` (`0` on normal return, `1` on fault/rejection, `2` on missing entrypoint/config), never the returned `Int` (INTERFACE_CONTRACTS).
- Optional clauses do not execute in run; nominal refinement checks remain active (CORE_V1, ADR-010).

## Acceptance criteria
Positive and boundary:
- [ ] `Unit` and `Int` entrypoints execute; `Int` prints as result, not process exit code
- [ ] Selected branches only; short-circuiting (`&&`, `||`, `if`, `match`) is observable through avoided faults/output
- [ ] Checked limits: `i64::MAX`, `i64::MIN`, truncating division, remainder sign, `MIN % -1 == 0`
- [ ] Console output is captured in JSON `output` without corrupting JSON stdout; declarative `effects`/`dependencies`/`errors`/`intent` clauses are accepted in M02 programs

Rejection and failure:
- [ ] Overflow, divide by zero, and `MIN / -1` fault with `WOLIO-RUNTIME-001`
- [ ] Missing or non-public entrypoint fails explicitly
- [ ] Programs containing optional clauses run with refinement checks; optional-clause evidence remains not_run

Completion:
- [ ] All M02 DELIVERY_PLAN checks pass: pure examples execute, bad types/cycles rejected, cache deletion reproduces the graph, boundary arithmetic faults
- [ ] Common gates in EXECUTION_CONTRACTS pass; no unrelated changes
- [ ] Report written under the EXECUTION_CONTRACTS report contract

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo run -p wolio-cli -- run --project <run-fixture-project> --json
```
Evidence: `.execution/reports/T024.md` with RUN fixtures and exit codes.

## Dependencies and open items
- Depends on: T025; blocks: T030.
- Open: none.

## Revision 3.0 candidate integration

T025 admission precedes every invocation. At M02 only the operator-authorized console execution envelope is available; absent isolation means not_run/denied, never host ambient fallback. Declarative error/effect clauses remain permitted while set checks are not_run until T031. Run success is not assurance/deployment authority.

Authority: [ADR-014](../01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md),
[CONTRACT_DESIGN](../02-specifications/CONTRACT_DESIGN.md),
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md),
[ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md).
These are required fixture designs, not executed evidence; status remains solely
in `.execution/task-status.md`.

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T024` (`crates/wolio-runtime` interpreter, `crates/wolio-cli` `wolio run`).
- **Excluded owner:** Host admission/isolation (`T025`), optional contract fuzzing (`T030`), static error/effect/dependency enforcement (`T031`), `test`/`verify` (`T032`), and native LLVM compilation (`T050`–`T053`).
- **Semantic scope:** Deterministic left-to-right interpretation of checked `CORE_V1` programs under `T025` admission, checked 64-bit `Int` arithmetic, dynamic `R::try_from` nominal refinement guards, and sole `console::print` host adapter.
- **Diagnostic/response:** Emits `WOLIO-RUNTIME-001` on integer overflow, divide-by-zero, or `Int::MIN / -1`; surfaces `T025` admission denials before execution.
- **Evidence:** `RUN` conformance fixture results and `wolio run --json` transcripts (keeping program stdout isolated from JSON envelope) in `.execution/reports/T024.md`.
- **Positive acceptance:** Valid `Unit`/`Int` entrypoints, `R::try_from` success/`RefinementError`, short-circuiting, `Int::MIN % -1 == 0`, and captured `console::print` execute deterministically under `T025` admission.
- **Negative acceptance:** Arithmetic overflow, `/ 0`, `MIN / -1` (`WOLIO-RUNTIME-001`), missing/invalid entrypoints, and unadmitted invocations fail; optional `requires`/`ensures` remain `not_run` in ordinary `run`.
- **Limitations:** M02 interpreter checkpoint (`A03` checked arithmetic & dynamic refinements only); does not evaluate optional `requires`/`ensures`, run V2/V3 constructs, or prove native codegen parity.
- **External prerequisites:** Accepted Revision 3.0 baseline, `T025`, and provisioned `T025` host admission controls.
- **Dependency:** Depends on: `T025`; blocks: `T030` (M03 entry).
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
