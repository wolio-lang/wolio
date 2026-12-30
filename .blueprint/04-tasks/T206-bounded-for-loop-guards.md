`.blueprint/04-tasks/T206-bounded-for-loop-guards.md`
# T206: Type-check and execute Functional Stream Combinators with termination-by-construction

> **Active contract:** Functional Stream Combinators. The filename is retained as
> a navigation key from the pre-ADR-010 bounded-loop draft; no bounded-loop or
> loop-invariant verifier is implemented by this task.

| Field | Value |
|---|---|
| Milestone | `M09` |
| Priority | `P0` |
| Depends on | T205 |
| Blocks | T207 |
| Acceptance families | V2-STREAM |
| Bounded areas | `crates/wolio-semantic` (submodules `resolver`, `types`, `effects`), `crates/wolio-verify`, `crates/wolio-runtime` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T206.md` |

## Objective
Enforce static typing, purity/dependency checking, pure lambda capture rules,
and structural termination-by-construction on V2 Functional Stream Combinators
(`Stream::empty`, `Stream::range`, `map`, `filter`, `fold`, `chunk`, `paginate`,
`zip`, `take`, `flat_map`, `collect`, `collect_non_empty`, `count`, `any`, `all`)
and execute fused stream pipelines in the interpreter (`wolio-runtime`).

## Authority
- Normative: [CORE_V2.md](../02-specifications/language/CORE_V2.md) (Section 4: Functional Stream Combinators & Termination-by-Construction), [CONTRACT_DESIGN.md](../02-specifications/CONTRACT_DESIGN.md), [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md)
- Decision: [ADR-010](../01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md) (Pillar 4: Structural Termination & Vectorized Streams)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V2.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V2.md) (Section 3.4)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `V2-STREAM`, [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)

## Self-contained implementation context
- **Static resolution & lambda capture rules (`crates/wolio-semantic::resolver`):**
  - Lambda parameters in `fn(x) => ...` cannot be `"result"` or shadow visible parameters or outer `let`/lambda bindings (`WOLIO-RESOLVE-001`).
  - Lambdas capture outer immutable bindings strictly by value; mutation and recursive calls inside lambdas remain impossible (`WOLIO-RESOLVE-001`).
- **Static typing & stream combinator signatures (`crates/wolio-semantic::types`):**
  - Postfix `.method(...)` syntax is permitted **only** when the receiver statically has type `Stream<T>` (`WOLIO-TYPE-001` on any other receiver type).
  - Finite constructors (`Stream::empty::<T>()`, `Stream::range(start: Int, end: Int) -> Stream<Int>`; `Stream::from_list`/`from_non_empty`/`from_set`/`from_map` connected in `T207`).
  - Combinators:
    - `map::<T, U>(Stream<T>, fn(T) -> U) -> Stream<U>`
    - `filter::<T>(Stream<T>, fn(T) -> Bool) -> Stream<T>`
    - `fold::<T, Acc>(Stream<T>, Acc, fn(Acc, T) -> Acc) -> Acc`
    - `chunk::<T>(Stream<T>, PositiveInt) -> Stream<NonEmptyList<T>>` (type-safe chunk size `>= 1` via V1 First-Class Nominal Refinement `PositiveInt`!)
    - `paginate::<T>(Stream<T>, PositiveInt, NonNegativeInt) -> Page<T>` (returns `Page<T> { items, page, page_size, total_items, has_next }`)
    - `zip::<A, B>(Stream<A>, Stream<B>) -> Stream<Pair<A, B>>`
    - `take::<T>(Stream<T>, NonNegativeInt) -> Stream<T>`
    - `flat_map::<T, U>(Stream<T>, fn(T) -> Stream<U>) -> Stream<U>`
  - Terminal collectors:
    - `collect::<T>(Stream<T>) -> List<T>`
    - `collect_non_empty::<T>(Stream<T>) -> Option<NonEmptyList<T>>`
    - `count::<T>(Stream<T>) -> NonNegativeInt`
    - `any::<T>(Stream<T>, fn(T) -> Bool) -> Bool`
    - `all::<T>(Stream<T>, fn(T) -> Bool) -> Bool`
  - Infer lambda parameter and return types bi-directionally from the enclosing `Stream<T>` element type when type annotations are omitted on `fn(x) => ...`.
- **Purity & dependency checking (`crates/wolio-semantic::effects`):**
  - Only pure acyclic operations may be called by ordinary stream lambdas; dependencies must be declared (WOLIO-DEPENDENCY-001). Any effectful callback is WOLIO-CONTRACT-001, even when the enclosing effect list includes it.
- **Runtime execution & stream fusion (`crates/wolio-runtime`):**
  - `Stream<T>` evaluates lazily and terminates deterministically for all finite sources (`Stream::range(start, end)` yields `[]` when `start >= end`).
  - `any` and `all` short-circuit left-to-right; `take(n)` stops after `n` elements without evaluating downstream items; `paginate` yields exact slice metadata and `has_next`.
  - Arithmetic faults inside stream lambdas propagate cleanly as `WOLIO-RUNTIME-001`.

## Scope
In scope:
- Resolution, non-shadowing, and bi-directional lambda type inference for `fn(...)` expressions.
- Type checking and runtime execution of `Stream::empty`, `Stream::range`, `map`, `filter`, `fold`, `chunk`, `paginate`, `zip`, `take`, `flat_map`, `collect`, `collect_non_empty`, `count`, `any`, and `all` (`Page<T>` / `Pair<A, B>`).
- Purity and dependency checking across stream combinator lambdas.

Out of scope (owner):
- `List<T>`, `NonEmptyList<T>`, `Map<K, V>`, and `Set<T>` collection constructors and `Stream::from_*` adapters (T207); calling `predicate` declarations inside `where` refinements & stream filters (T209); vectorized SIMD LLVM lowering (T213).

## Normative requirements
- Functional Stream Combinators are the sole iteration construct in V2; every pipeline operates exclusively on finite sources and guarantees termination-by-construction without manual `bound` or `invariant` clauses (CORE_V2, ADR-010).
- `chunk` requires `PositiveInt` size and `paginate` requires `PositiveInt` page size and `NonNegativeInt` page index, eliminating zero-page/negative-size runtime hazards statically by type (CORE_V2).
- `Stream::range(start, end)` with `start >= end` yields an empty stream; `zip` terminates at the shorter input stream (CORE_V2).
- Calling `.method(...)` on any non-`Stream<T>` type fails with `WOLIO-TYPE-001` (CORE_V2).

## Acceptance criteria
Positive and boundary:
- [ ] `Stream::range(0, n).filter(fn(x) => x % 2 == 0).map(fn(x) => x * x).fold(0, fn(acc, x) => acc + x)` evaluates accurately with inferred lambda types
- [ ] Empty ranges (`5..5` via `Stream::range(5, 5)`, `Stream::range(10, 2)`) yield `0` items, `count == NonNegativeInt(0)`, and `fold` returns `init`
- [ ] `chunk(PositiveInt(2))` yields `Stream<NonEmptyList<Int>>` and `paginate(PositiveInt(3), NonNegativeInt(1))` computes exact `Page<Int>` slices and `has_next`
- [ ] `zip`, `take`, `flat_map`, `any`, and `all` preserve short-circuiting and finite termination

Rejection and failure:
- [ ] Shadowing outer bindings in `fn(x) => ...` fails with `WOLIO-RESOLVE-001`
- [ ] Passing `Int` instead of `PositiveInt` to `chunk`/`paginate`, or calling `.map(...)` on a non-`Stream` value, fails with `WOLIO-TYPE-001`
- [ ] Calling any effectful operation inside a stream lambda fails with WOLIO-CONTRACT-001; missing pure-call dependencies fails WOLIO-DEPENDENCY-001
- [ ] Arithmetic overflow inside a stream lambda faults with `WOLIO-RUNTIME-001`

Completion:
- [ ] Common gates in EXECUTION_CONTRACTS pass; no unrelated changes
- [ ] Report written in `.execution/reports/T206.md`

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Evidence: `.execution/reports/T206.md` with `V2-STREAM` positive and negative conformance fixtures.

## Dependencies and open items
- Depends on: T205; blocks: T207.
- Open: none.

T206 owns Stream/Pair/Page typing and finite iteration; it introduces the minimal
internal list/chunk result representation needed to execute collectors. T207 owns
public collection constructors/adapters and consumes that representation. This
staging avoids requiring an unimplemented later collection task. Observable
ordering, cardinality overflow and scalar/SIMD parity follow CORE_V2 §7.

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T206` (`crates/wolio-semantic::{resolver,types,effects}`, `crates/wolio-verify`, `crates/wolio-runtime`; legacy filename retained per `ADR-010`).
- **Excluded owner:** Public collection constructors & `Stream::from_*` adapters (`T207`), reusable `predicate` declarations (`T209`), native fused/SIMD lowering (`T213`), and deferred effectful data-sized streams (`X9-01`).
- **Semantic scope:** Bi-directional lambda typing, non-shadowing, pure callback enforcement, and deterministic finite `Stream` combinators (`empty`, `range`, `map`, `filter`, `fold`, `chunk`, `paginate -> Page<T>`, `zip -> Pair<A, B>`, `take`, `flat_map`, `collect`, `collect_non_empty`, `count`, `any`, `all`) with structural termination-by-construction.
- **Diagnostic/response:** Emits `WOLIO-CONTRACT-001` (impure/effectful callback even when effects declared), `WOLIO-DEPENDENCY-001` (undeclared pure op inside callback), `WOLIO-RESOLVE-001` (shadowing), `WOLIO-TYPE-001`, and `WOLIO-RUNTIME-001` (checked cardinality/step faults).
- **Evidence:** `V2-STREAM` conformance fixtures covering order, short-circuiting, first-fault preservation, empty/beyond-end pages, final short chunks, and termination-by-construction in `.execution/reports/T206.md`.
- **Positive acceptance:** All finite `Stream` combinators execute deterministically preserving left-to-right order, `zip`/`take` short-circuiting, `PositiveInt`/`NonNegativeInt` chunk/page bounds, and finite termination without manual loop invariants.
- **Negative acceptance:** Effectful callbacks (`WOLIO-CONTRACT-001`), shadowed lambda params (`WOLIO-RESOLVE-001`), bad cardinality/range overflow (`WOLIO-RUNTIME-001`), and legacy loop constructs fail.
- **Limitations:** Finite pure iteration semantics (`A02`/`A03`); structural termination does not establish wall-clock latency or heap/CPU bounds (enforced via `T025` quotas) and excludes effectful stream batches (`X9-01`).
- **External prerequisites:** Accepted Revision 3.0 baseline and completed `T205`.
- **Dependency:** Depends on: `T205`; blocks: `T207`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
