`.blueprint/04-tasks/T207-immutable-list-canonical-map.md`
# T207: Implement immutable `List<T>`, canonical-order `Map<K, V>`, and canonical `Set<T>`

| Field | Value |
|---|---|
| Milestone | `M09` |
| Priority | `P0` |
| Depends on | T206 |
| Blocks | T208 |
| Acceptance families | V2-DATA (collections) and V2-STREAM (collection streams) |
| Bounded areas | `crates/wolio-semantic` (submodules `resolver`, `types`), `crates/wolio-runtime` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T207.md` |

## Objective
Implement type checking and deterministic value-semantic runtime operations for
immutable `List<T>`, First-Class Nominal Refinement `NonEmptyList<T>`, canonical-order
`Map<K, V>`, and canonical `Set<T>`, including turbofish constructor syntax
(`List::empty::<T>()`, `Map::empty::<K, V>()`, `Set::empty::<T>()`) and finite
stream adapters (`Stream::from_list`, `Stream::from_non_empty`, `Stream::from_set`,
`Stream::from_map`).

## Authority
- Normative: [CORE_V2.md](../02-specifications/language/CORE_V2.md) (Section 3: Builtin types and deterministic operations; Section 4: Functional Stream Combinators)
- Decision: [ADR-009](../01-architecture/decisions/ADR-009-unconventional-paradigm-unification.md) (Pillar 2), [ADR-010](../01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md) (Pillars 1 & 4)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V2.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V2.md) (Section 3.3)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `V2-DATA` and `V2-STREAM`, [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)

## Self-contained implementation context
- **Builtin generic types (`crates/wolio-semantic::types`):**
  - `List<T>`: accepts any valid V2 value type `T`.
    - `List::empty::<T>() -> List<T>` (or `List::empty()` with type inference)
    - `List::push::<T>(list: List<T>, item: T) -> List<T>`
    - `List::len::<T>(list: List<T>) -> Int`
    - `List::get::<T>(list: List<T>, index: Int) -> Option<T>` (returns `Option::None` if `index < 0` or `index >= len`; never panics or faults)
  - `NonEmptyList<T>`: First-Class Nominal Refinement Type guaranteeing `List::len(xs) >= 1`.
    - `NonEmptyList::try_from::<T>(list: List<T>) -> Result<NonEmptyList<T>, RefinementError>`
    - `NonEmptyList::singleton::<T>(item: T) -> NonEmptyList<T>`
    - `NonEmptyList::push::<T>(list: NonEmptyList<T>, item: T) -> NonEmptyList<T>`
    - `NonEmptyList::head::<T>(list: NonEmptyList<T>) -> T` (total; never returns `Option`)
    - `NonEmptyList::tail::<T>(list: NonEmptyList<T>) -> List<T>`
    - `NonEmptyList::to_list::<T>(list: NonEmptyList<T>) -> List<T>` (or `.value`)
  - `Map<K, V>`: `V` may be any valid V2 value type; **`K` must be `Int`, `UInt`, `String`, `Bool`, or a `nominal` type wrapping one of those four primitives**. Any other key type (`Decimal`, `Bytes`, `Record`, `Enum`, `List`, `Map`, `Set`, `Option`, `Result`, `Unit`) fails type checking with `WOLIO-TYPE-001`.
    - `Map::empty::<K, V>() -> Map<K, V>` (or `Map::empty()` with type inference)
    - `Map::insert::<K, V>(map: Map<K, V>, key: K, value: V) -> Map<K, V>`
    - `Map::get::<K, V>(map: Map<K, V>, key: K) -> Option<V>`
    - `Map::remove::<K, V>(map: Map<K, V>, key: K) -> Map<K, V>`
    - `Map::len::<K, V>(map: Map<K, V>) -> Int`
    - `Map::keys::<K, V>(map: Map<K, V>) -> List<K>`
  - `Set<T>`: **`T` must be `Int`, `UInt`, `String`, `Bool`, or a `nominal` type wrapping one of those four primitives** (matching `Map` key rules). Any other element type fails type checking with `WOLIO-TYPE-001`.
    - `Set::empty::<T>() -> Set<T>` (or `Set::empty()` with type inference)
    - `Set::insert::<T>(set: Set<T>, item: T) -> Set<T>`
    - `Set::contains::<T>(set: Set<T>, item: T) -> Bool`
    - `Set::remove::<T>(set: Set<T>, item: T) -> Set<T>`
    - `Set::len::<T>(set: Set<T>) -> Int`
    - `Set::items::<T>(set: Set<T>) -> List<T>` (returns items in ascending canonical order)
  - Stream adapters: `Stream::from_list::<T>`, `Stream::from_non_empty::<T>`, `Stream::from_set::<T>`, and `Stream::from_map::<K, V>` yielding deterministic canonical order for `Set`/`Map`.
  - Explicit generic calls in expressions require turbofish `::<...>` syntax, preventing syntactic collision with the `<` comparison operator.
- **Canonical ordering & value equality (`crates/wolio-runtime`):**
  - `Map<K, V>` stores entries in a deterministic `BTreeMap<MapKey, Value>` ordered by `MapKey`:
    - `Bool`: `false < true`
    - `Int`: signed 64-bit ascending (`i64::MIN ..= i64::MAX`)
    - `UInt`: unsigned 64-bit ascending (`0 ..= u64::MAX`)
    - `String`: UTF-8 byte lexicographical order
    - Nominal wrapper over primitive: ordered by underlying primitive value.
  - `Set<T>` stores entries in a deterministic `BTreeSet<MapKey>` ordered identically by `MapKey`.
  - Structural equality `==` and `!=` on `List<T>`, `NonEmptyList<T>`, `Map<K, V>`, and `Set<T>` are permitted when element/value types support equality.
  - Calling `List::push`, `NonEmptyList::push`, `Map::insert`, `Map::remove`, `Set::insert`, or `Set::remove` returns a new collection while leaving all existing bindings to the previous collection unchanged.

## Scope
In scope:
- Type application and builtin method checking for `List<T>`, `NonEmptyList<T>`, `Map<K, V>`, and `Set<T>` in `wolio-semantic::types`.
- Immutable runtime evaluation of `List`, `NonEmptyList`, `Map`, `Set`, and `Stream::from_*` adapters in `wolio-runtime`.
- Usage of `List::len`, `List::get`, `NonEmptyList::head`/`tail`, `Map::len`, `Map::get`, `Map::keys`, `Set::len`, `Set::contains`, and `Set::items` inside pure `predicate`s, nominal refinements, and optional `requires`/`ensures`.

Out of scope (owner):
- `format(...)` (T208); `predicate` declarations (T209); native LLVM runtime ABI for collections (T213); copy-on-write refcount optimization (V3 `T302`).

## Normative requirements
- `List<T>`, `NonEmptyList<T>`, `Map<K, V>`, and `Set<T>` are pure, immutable, value-semantic collections: mutation helpers return new values without mutating existing aliases (CORE_V2, ADR-009).
- `NonEmptyList::try_from` returns `Result::Err(RefinementError::ConstraintViolated(...))` on empty lists and guarantees `head` is total without `Option` (CORE_V2, ADR-010).
- `Map<K, V>` keys `K` and `Set<T>` elements `T` are restricted to `Int`, `UInt`, `String`, `Bool`, or nominal types over them (`WOLIO-TYPE-001` otherwise), and `Map::keys` / `Set::items` / `Stream::from_set` / `Stream::from_map` always yield items in deterministic canonical order (CORE_V2, ADR-009).
- `List::get(list, idx)` returns `Option::None` for negative or out-of-bounds indices and `Option::Some(elem)` for `0 <= idx < List::len(list)` (CORE_V2).

## Acceptance criteria
Positive and boundary:
- [ ] `List::empty`, `List::push`, `List::len`, and `List::get` preserve immutability of prior bindings and handle negative/out-of-bounds indices via `Option::None`
- [ ] `NonEmptyList::try_from`, `singleton`, `push`, `head`, `tail`, and `to_list` enforce `len >= 1`
- [ ] `Map::empty`, `Map::insert`, `Map::get`, `Map::remove`, `Map::len`, and `Map::keys` work with primitive and nominal key types (`type OrderId = String;`)
- [ ] `Set::empty`, `Set::insert`, `Set::contains`, `Set::remove`, `Set::len`, and `Set::items` work with primitive and nominal element types
- [ ] Two maps/sets populated with the same entries in different insertion orders are `==` and yield identical `Stream::from_map` / `Stream::from_set` order
- [ ] `Stream::from_list`, `Stream::from_non_empty`, `Stream::from_set`, and `Stream::from_map` compose seamlessly with `map`/`filter`/`fold`/`chunk`/`paginate`

Rejection and failure:
- [ ] `NonEmptyList::try_from(List::empty::<Int>())` returns `Result::Err(RefinementError::ConstraintViolated(...))`
- [ ] `Map<K, V>` or `Set<T>` with an invalid key/element type (`Map<Decimal, Int>`, `Set<Decimal>`, `Set<List<Int>>`, record, or enum) fails with `WOLIO-TYPE-001`
- [ ] Arity or type argument mismatches on `List::*`, `NonEmptyList::*`, `Map::*`, or `Set::*` calls fail with `WOLIO-TYPE-001`
- [ ] Using `List<T>`, `NonEmptyList<T>`, `Map<K, V>`, or `Set<T>` under `[language] version = "1"` fails with `WOLIO-FEATURE-001`

Completion:
- [ ] Common gates in EXECUTION_CONTRACTS pass; no unrelated changes
- [ ] Report written in `.execution/reports/T207.md`

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Evidence: `.execution/reports/T207.md` with `V2-DATA` collection and `V2-STREAM` collection-stream conformance fixtures.

## Dependencies and open items
- Depends on: T206; blocks: T208.
- Open: none.

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T207` (`crates/wolio-semantic::{resolver,types}`, `crates/wolio-runtime`).
- **Excluded owner:** Deterministic `format(...)` (`T208`), `predicate` (`T209`), native collection ABI (`T213`), V3 CoW reference-counting optimization (`T302`), and `std::collections` helpers (`T305`).
- **Semantic scope:** Immutable value-semantic `List<T>`, `NonEmptyList<T>` (`try_from`/`head`/`tail`/`singleton`), canonical-order `Map<K, V>`, canonical `Set<T>` (`K`/`T` restricted to `Int`, `UInt`, `String`, `Bool`, or nominals over them), turbofish/target-inferred constructors, and `Stream::from_list`/`from_non_empty`/`from_set`/`from_map`.
- **Diagnostic/response:** Emits `WOLIO-TYPE-001` (unorderable `Map`/`Set` key/element type or missing type arguments) and `WOLIO-FEATURE-001` under `version = "1"`.
- **Evidence:** `V2-DATA` collection and `V2-STREAM` collection-adapter conformance fixture transcripts in `.execution/reports/T207.md`.
- **Positive acceptance:** Immutable value equality, canonical deterministic `Map::keys`/`Set::items` ordering, `NonEmptyList::try_from` empty-list rejection (`RefinementError`), and `Stream::from_*` adapters pass deterministically.
- **Negative acceptance:** Using records/enums/collections as `Map` keys or `Set` elements (`WOLIO-TYPE-001`), constructing `NonEmptyList` from an empty `List`, or violating immutable value semantics fails.
- **Limitations:** Pure semantic value collections only; physical memory layout and allocator/CoW performance strategy (`T302`) are intentionally separated from language equality/order (`ADR-013`).
- **External prerequisites:** Accepted Revision 3.0 baseline and completed `T206`.
- **Dependency:** Depends on: `T206`; blocks: `T208`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
