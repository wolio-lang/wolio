`.blueprint/04-tasks/T213-v2-ir-llvm-native-lowering.md`
# T213: Lower V2 Functional Streams, collections, predicates, and `Decimal` to `VerifiedWolioIr` and LLVM

| Field | Value |
|---|---|
| Milestone | `M11` |
| Priority | `P0` |
| Depends on | T212 |
| Blocks | T214 |
| Acceptance families | V2-NATIVE |
| Bounded areas | `crates/wolio-ir`, `crates/wolio-codegen`, `crates/wolio-runtime` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T213.md` |

## Objective
Extend `crates/wolio-ir`, the `VerifiedWolioIr` structural verifier,
`crates/wolio-codegen` (LLVM backend), and the `crates/wolio-runtime` C ABI to
compile and execute all `CORE_V2` constructs—including checked finite `Stream<T>` combinator pipelines—natively with
differential parity evidence against the interpreter.

## Authority
- Normative: [DELIVERY_POLICY.md](../03-implementation/DELIVERY_POLICY.md) (Section 2: Interpreter-first and verified native lowering), [CORE_V2.md](../02-specifications/language/CORE_V2.md), [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md)
- Decision: [ADR-009](../01-architecture/decisions/ADR-009-unconventional-paradigm-unification.md), [ADR-010](../01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md) (Pillar 4) and [ADR-013](../01-architecture/decisions/ADR-013-systems-ai-extension-boundaries.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V2.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V2.md) (Section 2 & Section 3)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `V2-NATIVE` and `NATIVE`, [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)

## Self-contained implementation context
- **Typed IR extensions (`crates/wolio-ir`):**
  - Add IR types: `IrType::UInt64`, `IrType::Decimal128` (`i128`), `IrType::BytesPtr`, `IrType::ListPtr(Box<IrType>)`, `IrType::MapPtr(Box<IrType>, Box<IrType>)`, `IrType::SetPtr(Box<IrType>)`, `IrType::StreamHandle(Box<IrType>)`.
  - Add structured fused stream IR construct:
    - `StructuredStreamRegion { source_len, take_limit, fused_stages, header_block, body_block, exit_block }`.
    - The structural verifier (`wolio_ir::verify_ir`) verifies finite source bounds and monotonic index advancement `idx_next = idx + 1` bounded by `source_len` (and `take_limit` if present). Unstructured backward jumps remain rejected.
  - Lower checked bitwise instructions (`BitAnd`, `BitOr`, `BitXor`, `BitNot`, `BitShl`, `BitShr`) with mandatory runtime check `0 <= n < 64` (faulting with `WOLIO-RUNTIME-001` if invalid).
  - Lower `predicate` declarations and nominal refinement checks (`NonEmptyList::try_from`) as pure IR functions callable from refinement boundaries, stream filters, and optional fuzz-only contract checks.
- **Runtime C ABI additions (`crates/wolio-runtime`):**
  - `wolio_rt_decimal_mul(a_lo: u64, a_hi: i64, b_lo: u64, b_hi: i64, ctx: *const FaultCtx) -> i128`
  - `wolio_rt_decimal_div(a_lo: u64, a_hi: i64, b_lo: u64, b_hi: i64, ctx: *const FaultCtx) -> i128`
  - `wolio_rt_decimal_mul_round(a_lo: u64, a_hi: i64, b_lo: u64, b_hi: i64, mode: u8, ctx: *const FaultCtx) -> i128`
  - `wolio_rt_decimal_div_round(a_lo: u64, a_hi: i64, b_lo: u64, b_hi: i64, mode: u8, ctx: *const FaultCtx) -> i128`
  - `wolio_rt_bytes_empty()`, `wolio_rt_bytes_from_utf8(...)`, `wolio_rt_bytes_len(...)`, `wolio_rt_bytes_eq(...)`
  - `wolio_rt_list_empty()`, `wolio_rt_list_push(...)`, `wolio_rt_list_len(...)`, `wolio_rt_list_get(...)`, `wolio_rt_list_eq(...)`, `wolio_rt_non_empty_list_try_from(...)`
  - `wolio_rt_map_empty()`, `wolio_rt_map_insert(...)`, `wolio_rt_map_get(...)`, `wolio_rt_map_remove(...)`, `wolio_rt_map_len(...)`, `wolio_rt_map_keys(...)`, `wolio_rt_map_eq(...)`
  - `wolio_rt_set_empty()`, `wolio_rt_set_insert(...)`, `wolio_rt_set_contains(...)`, `wolio_rt_set_remove(...)`, `wolio_rt_set_len(...)`, `wolio_rt_set_items(...)`, `wolio_rt_set_eq(...)`
  - `wolio_rt_stream_chunk(...)`, `wolio_rt_stream_paginate(...)`
  - `wolio_rt_format(...)`
- **LLVM Codegen (`crates/wolio-codegen`):**
  - Pure Rust textual LLVM IR (`.ll`) emission and hermetic compilation via pinned `clang` toolchain (zero Cargo `llvm-sys` / `inkwell` C++ build risk).
  - Fuse pure `map`/`filter`/`fold` stream stages into single-pass optional fused/SIMD loops when preservation evidence passes (`StructuredStreamRegion`), emitting phi nodes for `(idx, acc)` without allocating intermediate lists between pipeline stages.
  - Lower checked `UInt64`, bitwise operations, `Decimal128` (`i128` add/sub overflow intrinsics + C ABI mul/div/round calls), `predicate` calls, and reference-counted `List`/`NonEmptyList`/`Map`/`Set`/`Bytes`/`format` calls.
  - Keep all arithmetic and nominal refinement guards active in release builds (`wolio build`).

## Scope
In scope:
- Lowering all `CORE_V2` constructs to `wolio-ir` and verifying them in `verify_ir` to produce `VerifiedWolioIr`.
- Extending the `wolio-runtime` C ABI and `wolio-codegen` LLVM backend for `UInt`, `Decimal`, `Bytes`, `List<T>`, `NonEmptyList<T>`, `Map<K, V>`, `Set<T>`, `format(...)`, `predicate`, and checked finite `Stream<T>` pipelines (`map`, `filter`, `fold`, `chunk`, `paginate`, `zip`, `take`, `flat_map`, `collect`, `count`, `any`, `all`).
- Differential parity test suite comparing `wolio run` (interpreter) and `wolio build` (native binary) across all `V2-STREAM`, `V2-DATA`, `V2-PRED`, and `V2-ARCH` conformance fixtures.

Out of scope (owner):
- V2 `wolio fmt` and `wolio lsp` updates (T214); 24-task V2 benchmark (T215); V2 release archive (T216); copy-on-write collection optimization (V3 `T302`).

## Normative requirements
- `VerifiedWolioIr` remains the sole entry into `wolio-codegen`; any unstructured backward branch outside a verified `StructuredStreamRegion` is rejected by `verify_ir` (DELIVERY_POLICY, IMPLEMENTATION_SPECIFICATION_V2).
- Release-optimized native binaries produced by `wolio build` must retain all runtime arithmetic (`WOLIO-RUNTIME-001`), nominal refinement, guards; optional contract checks (WOLIO-CONTRACT-002..004) run only in fuzz mode (DELIVERY_POLICY, CORE_V2).
- Interpreter and the selected native target must agree on stdout, return values, fault categories, and violated refinement/contract clause identities across the recorded V1/V2 conformance fixtures; the evidence is snapshot-bound and does not claim universal proof (DELIVERY_POLICY, ACCEPTANCE_MATRIX).

## Acceptance criteria
Positive and boundary:
- [ ] All valid `V2-STREAM`, `V2-DATA`, and `V2-PRED` programs lower to `VerifiedWolioIr`, compile via `wolio build`, and produce identical output to `wolio run`
- [ ] Composable `Stream` chains may fuse into native loops only when preservation evidence passes; scalar lowering remains valid
- [ ] 128-bit `Decimal`, `UInt`, `List<T>`, `NonEmptyList<T>`, `Map<K, V>`/`Set<T>` canonical order/serialization, and `format(...)` behave identically in native and interpreter execution

Rejection and failure:
- [ ] Mutated or hand-crafted IR with an unbounded loop or unstructured backward branch is rejected by `wolio_ir::verify_ir`
- [ ] Native binaries abort with exact `WOLIO-CONTRACT-004` on predicate overflow and `WOLIO-RUNTIME-001` on `UInt`/`Decimal` arithmetic faults

Completion:
- [ ] Common gates in EXECUTION_CONTRACTS pass; no unrelated changes
- [ ] Report written in `.execution/reports/T213.md`

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Evidence: `.execution/reports/T213.md` with interpreter-vs-native differential parity transcript across all V2 conformance suites.

## Dependencies and open items
- Depends on: T212; blocks: T214.
- Execution prerequisites: pinned LLVM toolchain from M05.
- Open: none.

Execution-mode rule: production run/test/build retain arithmetic and nominal
refinement boundary checks. Optional requires/ensures are executed only by the
adversarial verification harness; any contract-guard IR or parity case above is
scoped to that harness, never production native instrumentation.

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T213` (`crates/wolio-ir`, `crates/wolio-codegen`, `crates/wolio-runtime`).
- **Excluded owner:** V2 formatter/LSP (`T214`), 24-task V2 benchmark (`T215`), V2 release packaging (`T216`), V3 CoW refcount optimization (`T302`), and formal `A09` translation validation (`T079`).
- **Semantic scope:** Lowering V2 finite `Stream`s (`StructuredStreamRegion`, preserving order/short-circuiting/first-fault; optional fusion/SIMD solely with preservation evidence), collections, 128-bit `Decimal` + `RoundingMode`, checked bitwise ops, `format`, and pure `predicate`s to `VerifiedWolioIr` and textual LLVM `.ll` + pinned `clang`, passing 100% interpreter/native differential parity.
- **Diagnostic/response:** Preserves `WOLIO-RUNTIME-001` and fuzz-mode `WOLIO-CONTRACT-002`/`004` parity across interpreter and release-optimized native builds; rejects unverified IR or unsupported targets (`ADR-013`).
- **Evidence:** `V2-NATIVE` interpreter-vs-release-native differential parity matrix and IR verification transcripts recorded in `.execution/reports/T213.md`.
- **Positive acceptance:** 100% of V2 `V2-STREAM`, `V2-DATA`, and `V2-PRED` conformance fixtures compile via `wolio build` and match interpreter outputs, rounding results, short-circuit order, and fault categories.
- **Negative acceptance:** Any stream fault-reordering, precision drift, missing dynamic refinement check, unverified IR, or interpreter/native divergence fails `V2-NATIVE` parity.
- **Limitations:** Empirical differential parity (`A04`) on Linux x86_64 only; does not prove universal compiler soundness (`T079`), include tensor/GPU IR (`ADR-013`), or optimize CoW mutability (`T302`).
- **External prerequisites:** Accepted Revision 3.0 baseline, `T212`, and pinned LLVM/`clang` + Linux x86_64 linker toolchain from M05.
- **Dependency:** Depends on: `T212`; blocks: `T214`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
