`.blueprint/04-tasks/T314-v3-ir-llvm-formatter-lsp-parity.md`
# T314: Complete V3 Native LLVM, `wolio fmt`, and `wolio lsp` parity

| Field | Value |
|---|---|
| Milestone | `M15` |
| Priority | `P0` |
| Depends on | T313 |
| Blocks | T315 |
| Acceptance families | V3-RELEASE, NATIVE, TOOL |
| Bounded areas | `crates/wolio-ir`, `crates/wolio-codegen`, `crates/wolio-runtime`, `crates/wolio-format`, `crates/wolio-lsp` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T314.md` |

## Objective
Lower all `CORE_V3` constructs (`std::*`, `Secret<T>`, `resource`, `modifies`,
`old(expr)` snapshots, `transaction` rollback regions, WIT components and actors,
and fixed-width integers `UInt8`..`UInt32`, `Int8`..`Int32`) to `VerifiedWolioIr`
and native textual LLVM IR codegen (`.ll`) with differential parity evidence against
the interpreter, and complete canonical `wolio fmt` and `wolio lsp` support for
all V3 syntax.

## Authority
- Normative: [DELIVERY_POLICY.md](../03-implementation/DELIVERY_POLICY.md) (Section 2 & Section 4), [CORE_V3.md](../02-specifications/language/CORE_V3.md), [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V3.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V3.md) (Section 2 & Section 3)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `V3-RELEASE`, `NATIVE`, and `TOOL`, M15 row of [DELIVERY_PLAN.md](../06-project-management/DELIVERY_PLAN.md), [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)

## Self-contained implementation context
- **Typed IR & `VerifiedWolioIr` verifier extensions (`crates/wolio-ir`):**
  - Add `IrType::SecretPtr`, `IrType::ResourcePtr(TypeId)`, `IrType::WitResourcePtr`, `IrType::ActorRefPtr`, `IrType::ReplyPtr`, and fixed-width integer types (`IrType::UInt8`, `UInt16`, `UInt32`, `Int8`, `Int16`, `Int32`).
  - Add `IrInst::CaptureOld { slot: u32, expr_fn: IrFuncId, args: Vec<IrValue> }` emitted in the operation entry block in fuzz mode after optional requires filters and before any body instructions, and `IrInst::ReadOld { slot: u32 }` permitted only inside `ensures` guard blocks.
  - Add structured `TransactionRegion { handle: IrValue, begin_block, body_block, commit_block, rollback_block, merge_block }`:
    - `wolio_ir::verify_ir` verifies that every `Result::Err` edge and every fault unwind edge inside a `TransactionRegion` routes through `rollback_block` (`wolio_rt_tx_rollback`) before reaching `ensures` evaluation or exiting the operation, and every `Result::Ok` edge routes through `commit_block` (`wolio_rt_tx_commit`).
- **Native LLVM Codegen & Runtime ABI (`crates/wolio-codegen`, `crates/wolio-runtime`):**
  - Lower fixed-width integer types natively to LLVM `i8`, `i16`, `i32` with checked arithmetic intrinsics.
  - Consume T319 WASI and T320 actor IR/ABI; emit textual LLVM IR linked to the pinned Wolio/WASI runtime, never arbitrary native component libraries.
  - Link all `wolio_rt_std_*`, `wolio_rt_secret_*`, and `wolio_rt_tx_*` C ABI symbols into native builds (`wolio build`).
  - Retain arithmetic/refinement checks and transaction rollback in production. Optional requires/ensures/old instrumentation runs only in fuzz mode; no loop guard syntax exists.
- **Canonical Formatter (`crates/wolio-format`):**
  - Format all CORE_V3 syntax: std imports, WIT projections, actor/receive/supervise/spawn/send/ask, resources, fixed widths, modifies/old/transaction, schema/sandbox tests and properties; preserve comments, 4-space LF style and sym_ IDs.
- **Language Server (`crates/wolio-lsp`):**
  - Hover, go-to-definition, find-references, real-time diagnostics (`WOLIO-SECURITY-001`, `WOLIO-EFFECT-002`, `WOLIO-RESOURCE-001`, `WOLIO-WASI-001`, `WOLIO-WASI-002`, `WOLIO-ACTOR-001`), and version-checked rename for `std::*` imports/calls, WIT components and actors, fixed-width integers, `property` declarations, `resource` parameters, `modifies` references, `old(...)`, and schema/sandbox environments.

## Scope
In scope:
- Lowering and verifying all V3 constructs in `wolio-ir` (`VerifiedWolioIr`) and `wolio-codegen` (LLVM).
- Differential parity tests comparing `wolio run` and `wolio build` across all `V3-STD`, `V3-SECRET`, `V3-IO`, and `V3-TX` conformance fixtures.
- Updating `wolio-format` and `wolio-lsp` for all `CORE_V3` syntax.

Out of scope (owner):
- Full W01–W16 comparative industrial benchmark and V3 release packaging (T315).

## Normative requirements
- `VerifiedWolioIr` rejects any `ReadOld` instruction outside an `ensures` guard block or any `TransactionRegion` that can exit on `Err`/fault without executing `rollback_block` (DELIVERY_POLICY, IMPLEMENTATION_SPECIFICATION_V3).
- Native binaries built via `wolio build` must match the interpreter on the recorded snapshot for stdout, return values, `Secret<T>` redaction, transaction rollback state, fault codes, and violated contract clause IDs across all V1, V2, and V3 conformance suites (DELIVERY_POLICY, ACCEPTANCE_MATRIX).
- `wolio fmt` must be idempotent, preserve comments, and preserve all `sym_` IDs (including `kind = "property"`) on V3 source files (DELIVERY_POLICY).

## Acceptance criteria
Positive and boundary:
- [ ] All valid `V3-STD`, `V3-SECRET`, `V3-IO`, and `V3-TX` programs compile via `wolio build` and produce identical outputs, rollbacks, and diagnostics to `wolio run`
- [ ] `wolio fmt` formats all `CORE_V3` constructs idempotently while preserving `//` comments and `sym_` IDs
- [ ] `wolio lsp` resolves hover, definition, references, and workspace rename across `property`, `resource`, `modifies`, `old(...)`, schema/sandbox, and `std::*` symbols

Rejection and failure:
- [ ] Hand-crafted or mutated IR with an unguarded `TransactionRegion` exit or `ReadOld` in body blocks is rejected by `wolio_ir::verify_ir`
- [ ] `wolio fmt --check` exits `1` on unformatted V3 files without modifying disk files

Completion:
- [ ] Common gates in EXECUTION_CONTRACTS pass; no unrelated changes
- [ ] Report written in `.execution/reports/T314.md`

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Evidence: `.execution/reports/T314.md` with V3 interpreter-vs-native differential parity transcript, formatter idempotence checks, and LSP session logs.

## Dependencies and open items
- Depends on: T313; blocks: T315.
- Execution prerequisites: pinned LLVM toolchain.
- Open: none.

