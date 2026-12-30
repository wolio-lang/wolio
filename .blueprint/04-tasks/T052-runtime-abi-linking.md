`.blueprint/04-tasks/T052-runtime-abi-linking.md`
# T052: Document C/runtime ABI and link records, enums, strings, console and guards

| Field | Value |
|---|---|
| Milestone | `M05` |
| Priority | `P0` |
| Depends on | T051 |
| Blocks | T053 |
| Acceptance families | NATIVE (records, enums, strings, console, guards) |
| Bounded areas | runtime (`crates/wolio-runtime`), codegen (`crates/wolio-codegen`) |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T052.md` |

## Objective
Define the native runtime ABI and implement lowering and static linking for
nominal types, records, tagged enums, reference-counted UTF-8 strings,
recursive equality, `console::print` and contract/arithmetic fault handlers.

## Authority
- Normative: [DELIVERY_POLICY.md](../03-implementation/DELIVERY_POLICY.md), [CORE_V1.md](../02-specifications/language/CORE_V1.md), [CONTRACT_DESIGN.md](../02-specifications/CONTRACT_DESIGN.md), [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `NATIVE`, [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V1.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)

## Scope
In scope:
- Written specification of the V1 native C/runtime ABI (value representations,
  calling conventions, reference-count lifecycle, fault/guard entrypoints).
- Lowering and runtime support for nominal wrappers, records, enums (`Option`,
  `Result`, user enums), UTF-8 strings and recursive structural equality.
- Runtime adapter for `console::print(String) -> Unit` and structured abort
  reporting for `WOLIO-RUNTIME-001` and `WOLIO-CONTRACT-002`/`003`/`004`.
- Linking emitted object files with the native runtime library into runnable
  Linux x86_64 binaries.

Out of scope (owner):
- `wolio build` CLI command and full release differential parity gate (T053).

## Normative requirements
- `wolio-runtime` never depends on `wolio-codegen` or LLVM (DELIVERY_POLICY).
- Immutable heap values use reference counting initially, with value semantics
  and no exposed pointer identity (CORE_V1, DELIVERY_POLICY). The ABI records
  ownership, lifetime, release/drop, error mapping and quota behavior; the strategy
  is not a physical-layout or hard-real-time guarantee.
- Recursive structural equality works across scalars, nominals, records and
  enums; `console::print(String) -> Unit` is the sole host adapter (CORE_V1,
  DELIVERY_POLICY).
- Native smart constructors preserve Result<R, RefinementError>; arithmetic faults
  use WOLIO-RUNTIME-001. Fuzz-only optional-clause instrumentation uses
  WOLIO-CONTRACT-002/003/004 with clause/caller spans. Production builds do not
  execute optional clauses (CONTRACT_DESIGN, EVIDENCE_MODEL, DELIVERY_POLICY).

## Acceptance criteria
Positive and boundary:
- [ ] Native ABI is documented and tested for scalars, records, tagged enums and reference-counted UTF-8 strings
- [ ] Recursive structural equality and `match` over enums/`Option`/`Result`/`Bool` execute natively
- [ ] `console::print` output and `Unit`/`Int` entrypoint return values match interpreter semantics

Rejection and failure:
- [ ] Native fuzz-mode requires, ensures and predicate-overflow failures abort with `WOLIO-CONTRACT-002`/`003`/`004` and identify the exact clause and caller
- [ ] Reference-count lifecycle tests show no use-after-free or leak on normal return or early contract/arithmetic abort

Completion:
- [ ] Common gates in EXECUTION_CONTRACTS pass
- [ ] No semantics beyond the cited authority; no unrelated changes
- [ ] Report written under the EXECUTION_CONTRACTS report contract

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Evidence: `.execution/reports/T052.md` with ABI documentation path and NATIVE composite/guard fixtures.

## Dependencies and open items
- Depends on: T051; blocks: T053.
- Execution prerequisites: pinned LLVM and Linux x86_64 linker toolchain.
- Open: none.


Execution-mode rule: production run/test/build retain arithmetic and nominal
refinement boundary checks. Optional requires/ensures are executed only by the
adversarial verification harness; any contract-guard IR or parity case above is
scoped to that harness, never production native instrumentation.

## Revision 3.0 Session 7 runtime ABI ownership and cleanup boundary (`ADR-020` / `ADR-021`)

- **Prior boundary:** V1 native C/runtime ABI specification, reference-counted heap value representations, `console::print`, and mandatory arithmetic/refinement plus fuzz-only contract fault entrypoints.
- **New boundary:** Clarifies Plane 2 (`Runtime & Host Execution Boundary`) ABI obligations under `ADR-013` and `ADR-021`: every `wolio_rt_*` entrypoint explicitly documents value ownership, lexical lifetime, deterministic refcount release across normal return, `Result::Err`, and `WOLIO-RUNTIME-001` / `WOLIO-CONTRACT-002`..`004` aborts, quota honoring under `T025` admission, and zero exposed pointer identity, while explicitly excluding physical-layout stability, hard-real-time latency guarantees, or external adapter/database persistence.
- **Owner:** `T052` (`crates/wolio-runtime`, `crates/wolio-codegen`) for V1 internal native C/runtime ABI and static linking.
- **Excluded owner:** Does not own `wolio build` parity gate (`T053`), V3 CoW collection optimization (`T302`), WASI/actor/transaction V3 ABIs (`T314`/`T319`/`T320`), or per-lowering translation validation (`T079`).
- **Dependency:** Depends on `T051`; blocks `T053` (unchanged).
- **Diagnostic/response:** Retains `WOLIO-RUNTIME-001` and fuzz-only `WOLIO-CONTRACT-002`..`004`; no new diagnostic code.
- **Evidence:** Documented internal ABI contract and zero-leak/zero-UAF lifecycle fixtures across normal and fault exits.
- **Acceptance impact:** Reinforces `NATIVE` (`S3-04`, `S7-01`) mandatory runtime guard preservation and leak-free abort cleanup.
- **Prerequisites:** Accepted revision-3.0 baseline, `T051`, and pinned LLVM/`clang` Linux x86_64 linker toolchain.
- **Compatibility rule:** Runtime ABI remains an internal target-scoped compatibility axis separate from language, protocol, Spine, and persisted-data schemas. Authority: [ADR-013](../01-architecture/decisions/ADR-013-systems-ai-extension-boundaries.md), [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-021](../01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md), [INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY](../03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T052` (`crates/wolio-runtime` native C ABI, `crates/wolio-codegen` heap/runtime ABI lowering).
- **Excluded owner:** Scalar `.ll` emission (`T051`), `wolio build` CLI & full differential corpus (`T053`), V2 collections/`Decimal` native ABI (`T213`), V3 CoW/WASI/actors (`T302`, `T318`–`T320`), and external database/financial adapters (`ADR-021`).
- **Semantic scope:** Internal V1 C/runtime ABI for nominal wrappers, records, tagged enums, reference-counted UTF-8 strings, `console::print`, deterministic lexical refcount drop (`live_allocations == 0`), and structured abort handlers (`WOLIO-RUNTIME-001`, fuzz-only `WOLIO-CONTRACT-002`..`004`).
- **Diagnostic/response:** Preserves `WOLIO-RUNTIME-001` and fuzz-mode `WOLIO-CONTRACT-002`..`004` abort reporting across native binaries; no new diagnostic code.
- **Evidence:** ABI layout/drop/leak tests and `NATIVE` records/enums/strings/console/guards fixtures (`S3-04`, `S7-01`, `S7-13`) recorded in `.execution/reports/T052.md`.
- **Positive acceptance:** Linked Linux x86_64 binaries execute records, enums, UTF-8 strings, `console::print`, dynamic `R::try_from` guards, and deterministic lexical drops with zero leaks.
- **Negative acceptance:** Missing dynamic refinement guards in native builds (`S3-04`), arithmetic faults (`WOLIO-RUNTIME-001`), memory leaks across normal/error/fault exits, and unlinked/ABI-mismatched symbols fail.
- **Limitations:** Internal non-stable V1 C runtime ABI (`Plane 2`); makes zero hard-real-time latency, stable cross-version ABI, or external financial/database claims (`ADR-013`, `ADR-021`).
- **External prerequisites:** Accepted Revision 3.0 baseline, `T051`, and pinned LLVM/`clang` + Linux x86_64 linker toolchain.
- **Dependency:** Depends on: `T051`; blocks: `T053`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
