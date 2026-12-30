`.blueprint/04-tasks/T302-cow-refcount-collections.md`
# T302: Implement copy-on-write (CoW) reference-counting optimization for `List<T>` and `Map<K, V>`

| Field | Value |
|---|---|
| Milestone | `M12` |
| Priority | `P0` |
| Depends on | T301 |
| Blocks | T303 |
| Acceptance families | V3-REGRESSION |
| Bounded areas | `crates/wolio-runtime`, `crates/wolio-ir`, `crates/wolio-codegen` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T302.md` |

## Objective
Optimize `List::push` and `Map::insert`/`Map::remove` in `crates/wolio-runtime`,
`crates/wolio-ir`, and `crates/wolio-codegen` to mutate collection storage in
place when the runtime reference count is uniquely owned (`rc == 1`) while
preserving pure immutable value semantics whenever a collection is shared
(`rc > 1`), verified by zero-leak counters and differential parity tests.

## Authority
- Normative: [BASELINE-V3.md](../BASELINE-V3.md) (Section 1 & Section 3: M12), [DELIVERY_POLICY.md](../03-implementation/DELIVERY_POLICY.md) (Section 2: Reference counting & CoW optimization), [CORE_V2.md](../02-specifications/language/CORE_V2.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V3.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V3.md) (Section 3.1: Copy-on-Write reference-counting optimization)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `V3-REGRESSION`, M12 row of [DELIVERY_PLAN.md](../06-project-management/DELIVERY_PLAN.md), [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)

## Self-contained implementation context
- **Interpreter Copy-on-Write (`crates/wolio-runtime`):**
  - `Value::List(Arc<Vec<Value>>)` and `Value::Map(Arc<BTreeMap<MapKey, Value>>)` use `Arc::make_mut` during `List::push`, `Map::insert`, and `Map::remove`.
  - In `for (item in src with acc: List<T> = init)` and last-use local variable consumption (`let xs2 = List::push(xs1, v);` where `xs1` is not referenced later in scope), the evaluator moves `acc` / `xs1` out of the frame binding before calling `Arc::make_mut`, ensuring `Arc::strong_count == 1` and mutating the `Vec` or `BTreeMap` in place without reallocating or cloning existing elements.
  - When `xs1` is still live later in scope (`Arc::strong_count > 1`), `Arc::make_mut` clones the container before applying the update so `xs1` remains completely unchanged.
- **Native IR & C Runtime ABI (`crates/wolio-ir`, `crates/wolio-codegen`, `crates/wolio-runtime`):**
  - Heap structures `WolioListHeader { rc: AtomicU64, len: u64, cap: u64, data: *mut RawValue }` and `WolioMapHeader { rc: AtomicU64, tree: BTreeMap<MapKey, Value> }`.
  - C ABI functions:
    - `wolio_rt_list_push_cow(list: *mut WolioListHeader, elem: RawValue) -> *mut WolioListHeader`
    - `wolio_rt_map_insert_cow(map: *mut WolioMapHeader, key: RawMapKey, val: RawValue) -> *mut WolioMapHeader`
    - `wolio_rt_map_remove_cow(map: *mut WolioMapHeader, key: RawMapKey) -> *mut WolioMapHeader`
    - `wolio_rt_collection_retain(ptr: *mut c_void)` / `wolio_rt_collection_release(ptr: *mut c_void)`
    - `wolio_rt_live_allocations() -> u64` (returns active heap collection/string/bytes count for zero-leak verification).
  - In `wolio-ir`, last-use analysis marks unique collection arguments so `wolio-codegen` passes ownership directly to `*_cow` without emitting a redundant retain/release pair around loop accumulator updates.

## Scope
In scope:
- Last-use move optimization and `Arc::make_mut` in-place mutation in `wolio-runtime`.
- Last-use ownership hints in `wolio-ir` and `*_cow` C ABI lowering in `wolio-codegen`.
- Deterministic allocation/deallocation tracking (`wolio_rt_live_allocations() == 0` at exit) and CoW latency/allocation benchmarks proving linear `O(N)` total element copies (instead of quadratic `O(N^2)`) when pushing `N = 10_000` elements in a bounded `for` loop.

Out of scope (owner):
- `[language] version = "3"` manifest gating and LSP profiling (T303).
- `std::collections` helper operations (`sort_int`, `reverse`, etc. in T305).

## Normative requirements
- `List<T>` and `Map<K, V>` must preserve 100% pure value semantics: no observable mutation of any aliased variable (`rc > 1`) may ever occur in interpreter or native execution (CORE_V2, DELIVERY_POLICY, IMPLEMENTATION_SPECIFICATION_V3).
- No pointer identity or reference count value may be exposed to Wolio source programs (DELIVERY_POLICY).
- Both interpreter and native execution must complete with zero leaked heap allocations across normal returns, `Result::Err` paths, and loop iterations (BASELINE-V3, IMPLEMENTATION_SPECIFICATION_V3).

## Acceptance criteria
Positive and boundary:
- [ ] Building a `List<Int>` or `Map<Int, Int>` of `10,000` elements inside a bounded `for` loop executes in-place (`rc == 1`) with `O(N)` allocations instead of `O(N^2)` clones in both interpreter and native builds
- [ ] Branching aliases (`let b = List::push(a, 1); let c = List::push(a, 2);`) preserve `a`, `b`, and `c` as distinct immutable values with identical results in interpreter and native execution
- [ ] Nested collections (`List<List<Int>>`, `Map<String, List<Decimal>>`) maintain exact value semantics and zero memory leaks (`wolio_rt_live_allocations() == 0` on exit)

Rejection and failure:
- [ ] Any memory leak (`live_allocations != 0` after scope cleanup) or alias corruption fails the `V3-REGRESSION` test suite
- [ ] Any IR mutation instruction violating `VerifiedWolioIr` type/ownership invariants is rejected by `wolio_ir::verify_ir`

Completion:
- [ ] Common gates in EXECUTION_CONTRACTS pass; no unrelated changes
- [ ] Report written in `.execution/reports/T302.md`

## Verification
```bash
cargo test -p wolio-runtime -p wolio-ir -p wolio-codegen
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Evidence: `.execution/reports/T302.md` with CoW copy-count measurements (`10,000`-element loop), alias-preservation tests, and zero-leak check results.

## Dependencies and open items
- Depends on: T301; blocks: T303.
- Open: [PREP-0045 C45-01](../../.execution/blockers/PREP-0045-runtime-boundary-conflicts.md)
  records the stale `for (item in src with acc...)` / `bounded for loop` prose
  above versus `CORE_V2` §2 and `T204`, which removed `for` loops (`WOLIO-SYNTAX-001`)
  in favor of finite `Stream::fold` combinators. Do not invent loop parser support;
  stop accumulator-syntax fixture choices depending on that wording until the
  coordinated `Stream::fold` contract cleanup is adopted.

## Revision 3.0 Session 7 runtime memory, ownership, and cleanup boundary (`ADR-020` / `ADR-021`)

- **Prior boundary:** Reference-counted Copy-on-Write (`rc == 1` in-place mutation, `rc > 1` value clone) for `List<T>` and `Map<K, V>` across interpreter, `VerifiedWolioIr`, and native C ABI with `wolio_rt_live_allocations() == 0` leak verification.
- **New boundary:** Embeds Plane 2 (`Runtime & Host Execution Boundary`) ownership, quota, and cleanup rules from `ADR-013` and `ADR-021`: `wolio_rt_*_cow` and `retain`/`release` guarantee pure immutable value observables and deterministic zero-leak deallocation across normal return, `Result::Err`, and runtime/contract fault unwinds within `T025` memory quotas, while explicitly excluding physical-layout guarantees, pointer-identity exposure, or hard-real-time / bounded worst-case pause claims. Exposes conflict `C45-01` transparently without silently rewriting historical prose.
- **Owner:** `T302` (`crates/wolio-runtime`, `crates/wolio-ir`, `crates/wolio-codegen`) for CoW collection reference-count optimization and zero-leak tracking.
- **Excluded owner:** Does not own V2 finite `Stream` semantics (`T204`/`T206`), `std::collections` helpers (`T305`), linear external `resource` handles (`T310`), or WASI linear memory (`T318`).
- **Dependency:** Depends on `T301`; blocks `T303` (unchanged).
- **Diagnostic/response:** Retains `VerifiedWolioIr` structural ownership rejection and `V3-REGRESSION` leak failure; no new diagnostic code.
- **Evidence:** Alias-preservation, `O(N)` copy-count, and normal/error/fault `wolio_rt_live_allocations() == 0` cleanup fixtures (`S7-01`, `S7-13`).
- **Acceptance impact:** Adds fault-unwind zero-leak cleanup verification; flags `C45-01` for `Stream::fold` fixture alignment before coding.
- **Prerequisites:** Accepted revision-3.0 baseline, V3 `M12` entry gate, `T301`, and coordinated resolution of `C45-01`.
- **Compatibility rule:** Language value equality, canonical `Map`/`Set` iteration, and internal C ABI separation remain unchanged. Authority: [ADR-013](../01-architecture/decisions/ADR-013-systems-ai-extension-boundaries.md), [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-021](../01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md), [INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY](../03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md).

## Revision 3.0 Session 11 `C45-01` finite `Stream::fold` reconciliation (`ADR-020` / `ADR-025`)

- **Prior boundary:** Historical `T302` body text referenced `for (item in src with acc: List<T> = init)` and `bounded for loop` for `10,000`-element CoW benchmarks (`C45-01`), contradicting `CORE_V2` §2 / `T204` (`WOLIO-SYNTAX-001` on `for` loops).
- **New boundary:** Supersedes the stale `for` accumulator fixture wording in place (preserving historical body lines per Rule 5) strictly per existing `CORE_V2` §2 and `ADR-010` (`C45-01` resolved at candidate-design level, matching `ADR-014 C12-01` on `T216`): last-use unique-owner transfer (`rc == 1` in-place `Arc::make_mut` and `*_cow` native C ABI) applies to `Stream::fold` accumulators (`Stream::range(0, 10000).fold(List::empty::<Int>(), fn(acc, x) => List::push(acc, x))`) and last-use local bindings, verifying `O(N)` copies and `wolio_rt_live_allocations() == 0` across normal, `Err`, and fault exits.
- **Owner:** `T302` (`crates/wolio-runtime`, `crates/wolio-ir`, `crates/wolio-codegen`).
- **Excluded owner:** Does not reintroduce `for` loop syntax (`T204`/`CORE_V2`), own `Stream` semantics (`T206`), or own `std::collections` helpers (`T305`).
- **Dependency:** Depends on `T301`; blocks `T303` (unchanged).
- **Diagnostic/response:** Retains `WOLIO-SYNTAX-001` rejection of legacy `for` loops and `VerifiedWolioIr` structural ownership rejection; no new diagnostic code.
- **Evidence:** `Stream::fold` 10,000-element `O(N)` CoW copy-count benchmark, branching-alias preservation, and `wolio_rt_live_allocations() == 0` fault-unwind fixtures (`S7-01`, `S7-13`) in `.execution/reports/T302.md`.
- **Acceptance impact:** Aligns `V3-REGRESSION` CoW fixtures with legal `CORE_V2` `Stream::fold` syntax and closes `C45-01`.
- **Prerequisites:** Accepted Revision 3.0 baseline, owner V3 M12 gate acceptance, `T301`, and pinned LLVM/`clang` toolchain.
- **Compatibility rule:** Zero language syntax change; preserves pure value semantics, canonical `Map`/`Set` ordering, and internal non-stable C ABI separation. Authority: [CORE_V2](../02-specifications/language/CORE_V2.md), [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md), [PREP-0045-runtime-boundary-conflicts](../../.execution/blockers/PREP-0045-runtime-boundary-conflicts.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T302` (`crates/wolio-runtime`, `crates/wolio-ir`, `crates/wolio-codegen`).
- **Excluded owner:** V2 finite `Stream` semantics (`T204`/`T206`), V3 manifest gating & LSP profiling (`T303`), `std::collections` (`T305`), linear `resource`s (`T310`), and WASI linear memory (`T318`).
- **Semantic scope:** Unique-owner (`rc == 1`) Copy-on-Write in-place mutation (`Arc::make_mut` & `*_cow` native ABI) for `List::push` and `Map::insert`/`remove` on `Stream::fold` accumulators (`C45-01` resolved) and last-use local bindings, preserving immutable value semantics on shared (`rc > 1`) aliases and zero leaks (`wolio_rt_live_allocations() == 0`).
- **Diagnostic/response:** Retains `WOLIO-SYNTAX-001` on legacy `for` loops and `wolio_ir::verify_ir` structural ownership errors; no new diagnostic code.
- **Evidence:** 10,000-element `Stream::fold` `O(N)` copy-count measurements, branching-alias tests, and normal/error/fault zero-leak receipts (`S7-01`, `S7-13`) in `.execution/reports/T302.md`.
- **Positive acceptance:** 10,000-element `Stream::fold` accumulation runs in-place (`rc == 1`, `O(N)` allocations) while branching aliases remain strictly distinct and `live_allocations == 0` at exit.
- **Negative acceptance:** Any alias corruption, memory leak (`live_allocations != 0`), pointer/refcount exposure to source, or invalid IR mutation fails `V3-REGRESSION`.
- **Limitations:** Internal Plane-2 optimization only; makes zero hard-real-time latency, bounded-pause, or physical-layout guarantees (`ADR-013`, `ADR-021`).
- **External prerequisites:** Accepted Revision 3.0 baseline, `T301`, and pinned LLVM/`clang` toolchain.
- **Dependency:** Depends on: `T301`; blocks: `T303`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
