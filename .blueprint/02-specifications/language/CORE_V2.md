`.blueprint/02-specifications/language/CORE_V2.md`
# Core language V2 — Functional stream combinators, collections, pure predicates, and architecture rules

Normative for the V2 profile in `BASELINE-V2.md` and aligned with
[ADR-010](../../01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md)
(Pillar 4: Structural Termination & Vectorized Streams). Grammar version `2`
(`[language] version = "2"`).
`CORE_V2` is a strict, upward-compatible superset of `CORE_V1.md`: every valid V1
program compiles and executes identically under V2 when `[language] version = "1"`
or `"2"`. Using V2 constructs in a project declaring `[language] version = "1"`
produces `WOLIO-FEATURE-001`.

## 1. Anti-workaround design rationale for V2

Conventional languages give AI unrestricted `while (cond)` loops, mutable variables,
floating-point numbers, and implicit string concatenation—which AI routinely uses
to write infinite loops, off-by-one bugs, IEEE-754 rounding defects, and injection
vulnerabilities. Earlier Wolio drafts required manual loop `bound` and inductive
`invariant` proofs (`for..in..with..bound..invariant`), which caused frequent agent
reasoning failures and tautological `invariant true` workarounds. V2 replaces
manual loop proving with structural termination while keeping workarounds impossible:

- **No `while (true)`, no manual `bound`/`invariant` loops, and no unbounded recursion:**
  Iteration is expressed **exclusively** through composable **Functional Stream
  Combinators** (`map`, `filter`, `fold`, `chunk`, `paginate`, `zip`, `take`,
  `flat_map`) over finite sequences (`Stream<T>`). Every stream pipeline guarantees
  **termination-by-construction** on finite collections and ranges without manual
  `bound` or `invariant` clauses.
- **Stream lowering:** The compiler may fuse stages and use SIMD when doing so
  preserves ordered results, checked arithmetic faults, and short-circuit behavior.
  Scalar lowering is required where vectorization cannot preserve these semantics. The stream recipe remains the semantic source until the selected lowering accounts for these obligations.
- **No mutable local variables:** Stream reductions (`fold`) advance state functionally
  via pure immutable accumulator lambdas (`fn(acc, item) => next_acc`).
- **No binary floating-point:** Financial and fractional domain math uses exact
  fixed-scale `Decimal` (`128-bit` scaled integer arithmetic) with checked overflow.
  Standard `*` and `/` operators trap if remainder exceeds scale `10^-6`, while
  explicit `mul_round` and `div_round` builtins require explicit, audited rounding modes.
- **Checked bitwise operations:** Systems calculations use checked functional primitives
  `bit_and`, `bit_or`, `bit_xor`, `bit_shl`, `bit_shr`, `bit_not` with strict bounds
  checks on shift amounts (`0 <= n < 64`) to eliminate undefined behavior and silent wraparounds.
- **Unambiguous generic constructor syntax:** Pratt/recursive-descent parsing uses
  turbofish syntax (`List::empty::<T>()`, `Map::empty::<K, V>()`, `Set::empty::<T>()`,
  `Stream::empty::<T>()`) or target type inference, completely eliminating syntactic
  collisions with the `<` comparison operator.
- **Canonical Content-Addressed Sets & Maps (ADR-009):** `Set<T>` and `Map<K, V>` are pure,
  immutable value collections with deterministic total ordering and canonical iteration/hash/serialization rules. Physical layout and allocator are not language promises.
- **First-Class `NonEmptyList<T>` & Reusable Pure `predicate`s:** Pure, total,
  effect-free `predicate` declarations can be used directly in V1 nominal refinement
  types (`type ValidOrder = Int where IsValidOrder;`), stream filters, and optional
  `requires`/`ensures` clauses.

## 2. Grammar extensions over CORE_V1

```ebnf
declaration = [ "pub" ], ( nominal | record | enum | predicate | operation )
            | implementation | test ;

refinement_constraint = "(", ident, ")", "=>", expr | name ;
statement = "let", ident, [ ":", type ], "=", expr, ";" | expr, ";" ;

predicate = "predicate", ident, "(", [ fields ], ")", "->", "Bool",
            "{", expr, "}" ;

unary = [ "!" | "-" ], primary, { postfix } ;
postfix = ".", ident, [ [ "::", "<", type_args, ">" ], "(", [ args ], ")" ] ;

lambda_expr = "fn", "(", [ lambda_params ], ")", [ "->", type ], ( block | "=>", expr ) ;
lambda_params = lambda_param, { ",", lambda_param } ;
lambda_param = ident, [ ":", type ] ;

call_expr = name, [ "::", "<", type_args, ">" ], "(", [ args ], ")" ;
type_args = type, { ",", type } ;
```

Grammar rules:
- `lambda_expr` and `call_expr` extend `primary` expressions in `CORE_V2`.
- Postfix `.ident(args)` method invocation in V2 is restricted exclusively to builtin
  `Stream<T>` combinators (`s.map(...)`, `s.filter(...)`, `s.fold(...)`, `s.chunk(...)`,
  `s.paginate(...)`, `s.zip(...)`, `s.take(...)`, `s.flat_map(...)`, `s.collect()`, etc.)
  so user types remain flat nominal records/enums without OOP method dispatch.
- Legacy pre-ADR-010 loop syntax (`for (...) { bound ...; invariant ...; ... }`) is
  **removed** from `CORE_V2`; writing `bound` or `invariant` loops fails parsing with
  `WOLIO-SYNTAX-001` (with repair guidance toward `Stream` combinators).
- In expression contexts, explicit type arguments to generic functions/constructors
  MUST use turbofish syntax `path::<T1, T2>(...)` to eliminate Pratt-parsing ambiguity
  with the `<` comparison operator. When the target type is uniquely determined by
  declaration type annotation (e.g., `let xs: List<Int> = List::empty();`), turbofish
  may be omitted.

## 3. Builtin types and deterministic operations

V2 adds the following builtin types to V1's `Bool`, `Int`, `String`, `Unit`,
`Option<T>`, `Result<T, E>`, and V1 refinement builtins (`PositiveInt`, `NonNegativeInt`,
`NonEmptyString`, `SanitizedString`, `RefinementError`):

- `UInt`: unsigned 64-bit integer (`0 ..= 18446744073709551615`); checked arithmetic
  (`+ - * / %`); underflow below 0 or overflow above `u64::MAX` faults (`WOLIO-RUNTIME-001`).
- `RoundingMode`: builtin enum for explicit decimal rounding:
  ```wol
  enum RoundingMode {
      HalfEven,
      HalfUp,
      Floor,
      Ceil,
      Truncate
  }
  ```
- `Decimal`: exact signed 128-bit fixed-point decimal (scale 6, exact to `10^-6`);
  literals written `Decimal::from_scaled(int_mantissa, scale)` or `Decimal::of(Int)`;
  checked `+ - * / %` and ordering.
  - **Strict trapping operators:** Standard `*` and `/` operators fault (`WOLIO-RUNTIME-001`)
    if division by zero occurs or if the calculation leaves a fractional remainder
    beyond scale `10^-6` without explicit rounding (`(a * 1_000_000) % b != 0`).
  - **Explicit rounding operations:**
    - `Decimal::mul_round(a: Decimal, b: Decimal, mode: RoundingMode) -> Decimal`
    - `Decimal::div_round(a: Decimal, b: Decimal, mode: RoundingMode) -> Decimal`
    (division by zero faults with `WOLIO-RUNTIME-001`; inexact remainders are resolved
    strictly according to `mode`).

### Financial value boundary

`Decimal` is a unitless signed value with fixed scale 6; it does not carry a
currency, jurisdiction, minor-unit policy, exchange rate, or ledger meaning.
Applications and libraries may define nominal wrappers/records containing a
currency identifier and an explicit policy scale in `0..=6`, then call
`mul_round`/`div_round` with the selected `RoundingMode`. There is no implicit
conversion between currencies or between policy scales. A conversion must be an
explicit operation with application/adapter supplied rate and provenance; no
universal currency table is part of V2.

### Checked bitwise operations (`Int` and `UInt`)

Functional checked bitwise primitives for systems and bitfield calculations:
  Functional checked primitives for systems and bitfield calculations:
  - `bit_and(a: T, b: T) -> T`
  - `bit_or(a: T, b: T) -> T`
  - `bit_xor(a: T, b: T) -> T`
  - `bit_not(a: T) -> T`
  - `bit_shl(a: T, n: Int) -> T`
  - `bit_shr(a: T, n: Int) -> T` (arithmetic shift for `Int`, logical shift for `UInt`)
  Rules: Both operands of binary bitwise operations must be of the same type (`Int` with `Int`,
  `UInt` with `UInt`). The shift amount `n` must satisfy `0 <= n < 64`. Shift amounts `< 0`
  or `>= 64` fault immediately with `WOLIO-RUNTIME-001` (or `WOLIO-CONTRACT-004` inside contracts);
  there is zero silent wraparound or undefined behavior.
- `Bytes`: immutable byte sequence. Builtins: `Bytes::empty()`, `Bytes::from_utf8(String)`,
  `Bytes::len(Bytes) -> Int`, `==`, `!=`.
- `List<T>`: immutable, value-semantic ordered sequence. Builtin constructors and
  pure total operations:
  - `List::empty::<T>() -> List<T>` (or `List::empty()` with type inference)
  - `List::push::<T>(List<T>, T) -> List<T>`
  - `List::len::<T>(List<T>) -> Int`
  - `List::get::<T>(List<T>, Int) -> Option<T>`
- `NonEmptyList<T>`: **First-Class Nominal Refinement Type** over `List<T>` guaranteeing
  `List::len(xs) >= 1` by type construction:
  - `NonEmptyList::try_from::<T>(List<T>) -> Result<NonEmptyList<T>, RefinementError>`
  - `NonEmptyList::singleton::<T>(T) -> NonEmptyList<T>`
  - `NonEmptyList::push::<T>(NonEmptyList<T>, T) -> NonEmptyList<T>`
  - `NonEmptyList::head::<T>(NonEmptyList<T>) -> T` (total; never returns `Option`)
  - `NonEmptyList::tail::<T>(NonEmptyList<T>) -> List<T>`
  - `NonEmptyList::to_list::<T>(NonEmptyList<T>) -> List<T>` (or `.value` extraction)
- `Map<K, V>`: immutable, deterministic canonical-order key-value map (`K` must be
  `Int`, `UInt`, `String`, `Bool`, or a nominal wrapper over them). Builtin pure
  operations:
  - `Map::empty::<K, V>() -> Map<K, V>` (or `Map::empty()` with type inference)
  - `Map::insert::<K, V>(Map<K, V>, K, V) -> Map<K, V>`
  - `Map::get::<K, V>(Map<K, V>, K) -> Option<V>`
  - `Map::remove::<K, V>(Map<K, V>, K) -> Map<K, V>`
  - `Map::len::<K, V>(Map<K, V>) -> Int`
  - `Map::keys::<K, V>(Map<K, V>) -> List<K>`
- `Set<T>`: immutable, deterministic canonical-order value set (`T` must be
  `Int`, `UInt`, `String`, `Bool`, or a nominal wrapper over them, matching `Map` key rules per ADR-009).
  Builtin pure operations:
  - `Set::empty::<T>() -> Set<T>` (or `Set::empty()` with type inference)
  - `Set::insert::<T>(Set<T>, T) -> Set<T>`
  - `Set::contains::<T>(Set<T>, T) -> Bool`
  - `Set::remove::<T>(Set<T>, T) -> Set<T>`
  - `Set::len::<T>(Set<T>) -> Int`
  - `Set::items::<T>(Set<T>) -> List<T>`
- `Pair<A, B>` & `Page<T>`: builtin immutable records:
  - `Pair<A, B> { first: A, second: B }`
  - `Page<T> { items: List<T>, page: NonNegativeInt, page_size: PositiveInt, total_items: NonNegativeInt, has_next: Bool }`
- `Stream<T>`: finite, lazy, fused iteration stream (see Section 4).
- `format(template: String, args...) -> String`: deterministic, type-checked
  string formatting (`format("order={} total={}", id.value, total)`). Placeholders
  `{}` must match argument count and only accept `Int`, `UInt`, `Decimal`, `Bool`,
  or `String` (never raw nominal types without `.value` or `Secret<T>`).

## 4. Functional Stream Combinators (`Stream<T>`) & Termination-by-Construction

All iteration in V2 uses `Stream<T>` combinator pipelines over finite sources:

```wol
let total = Stream::from_list(items)
    .filter(fn(x) => x > 0)
    .map(fn(x) => x * 2)
    .fold(0, fn(acc, x) => acc + x);

let batches = Stream::from_list(items).chunk(PositiveInt(50)).collect();
let page_one = Stream::from_list(items).paginate(PositiveInt(20), NonNegativeInt(0));
```

1. **Finite Stream Constructors (Only Finite Sources Allowed):**
   - `Stream::empty::<T>() -> Stream<T>`
   - `Stream::from_list::<T>(items: List<T>) -> Stream<T>`
   - `Stream::from_non_empty::<T>(items: NonEmptyList<T>) -> Stream<T>`
   - `Stream::from_set::<T>(items: Set<T>) -> Stream<T>` (yields items in ascending canonical order)
   - `Stream::from_map::<K, V>(map: Map<K, V>) -> Stream<Pair<K, V>>` (yields entries in ascending canonical key order)
   - `Stream::range(start: Int, end: Int) -> Stream<Int>` (half-open `[start, end)`; `start >= end` yields empty stream)
   *(Infinite stream generators such as `repeat` or `unfold` do not exist.)*
2. **Composable Stream Combinators (Usable as `.op(...)` or `Stream::op(s, ...)`):**
   - `map::<T, U>(s: Stream<T>, f: fn(T) -> U) -> Stream<U>`
   - `filter::<T>(s: Stream<T>, pred: fn(T) -> Bool) -> Stream<T>`
   - `fold::<T, Acc>(s: Stream<T>, init: Acc, f: fn(Acc, T) -> Acc) -> Acc`
   - `chunk::<T>(s: Stream<T>, size: PositiveInt) -> Stream<NonEmptyList<T>>` (`PositiveInt` statically prevents zero/negative chunk sizes!)
   - `paginate::<T>(s: Stream<T>, page_size: PositiveInt, page_index: NonNegativeInt) -> Page<T>` (returns deterministic page slice and metadata; `PositiveInt`/`NonNegativeInt` eliminate pagination boundary errors at the type level!)
   - `zip::<A, B>(a: Stream<A>, b: Stream<B>) -> Stream<Pair<A, B>>` (stops at shorter finite length)
   - `take::<T>(s: Stream<T>, count: NonNegativeInt) -> Stream<T>`
   - `flat_map::<T, U>(s: Stream<T>, f: fn(T) -> Stream<U>) -> Stream<U>`
3. **Terminal Collectors & Predicates:**
   - `collect::<T>(s: Stream<T>) -> List<T>`
   - `collect_non_empty::<T>(s: Stream<T>) -> Option<NonEmptyList<T>>`
   - `count::<T>(s: Stream<T>) -> NonNegativeInt`
   - `any::<T>(s: Stream<T>, pred: fn(T) -> Bool) -> Bool` (short-circuits deterministically)
   - `all::<T>(s: Stream<T>, pred: fn(T) -> Bool) -> Bool` (short-circuits deterministically)
4. **Termination-by-Construction & Lambda Rules:**
   - Lambda expressions (`fn(x) => expr` or `fn(x: T) -> U { ... }`) capture outer
     immutable bindings strictly by value and cannot mutate external state or invoke
     recursive operations.
   - Because every source is finite and every combinator preserves finiteness, every
     `Stream<T>` pipeline is mathematically guaranteed to terminate in finite steps.
   - Stream lambdas must be pure. Effectful calls are rejected with
     `WOLIO-CONTRACT-001`, even if the enclosing operation declares those effects.
     Pure acyclic operation calls are allowed in ordinary pipelines and must be listed
     in the enclosing operation dependencies. Inside a `predicate` or refinement, only
     pure predicates and builtins are callable (`WOLIO-CONTRACT-001`).

## 5. Pure `predicate` declarations

```wol
pub predicate ValidDiscountBasis(amount: Int) -> Bool {
    amount >= 0 && amount <= 100000
}

pub type DiscountBasis = Int where ValidDiscountBasis;
```

- A `predicate` has no separate `implementation` block, no `effects`, and may call
  only other `predicate` declarations, builtin pure constructors/accessors, and pure
  `Stream` combinators (e.g., `Stream::from_list(xs).all(...)`).
- Predicate call graphs must be strictly acyclic (`WOLIO-RESOLVE-001` on cycles).
- In V2, named `predicate` declarations may be referenced directly in First-Class
  Nominal Refinement declarations (`type Name = Base where PredName;`), as well as in
  stream `filter`/`any`/`all` calls and optional `requires`/`ensures` clauses. Calling
  an `operation` inside a `predicate` or refinement constraint remains forbidden (`WOLIO-CONTRACT-001`).
- `sym_` identity kind for a predicate is `"predicate"`.

## 6. Architecture boundary policy and V2 agent mutations

- `wolio.toml` in V2 supports `[architecture]` module dependency rules:
  `allow_imports = [{ from = "app", to = "domain" }]` and
  `deny_imports = [{ from = "domain", to = "infra" }]` (deny overrides allow).
  Violations fail static checking with `WOLIO-ARCH-001`.
- Protocol version `2` adds `create_module`, `delete_module`, `add_import`, and
  `remove_import` to `MUTATION_SCHEMA`. Per `APPROVAL_MATRIX_V1.md` and `ADR-010`:
  - Private module mutations and internal stream/predicate edits within `[capabilities]`
    and `[architecture]` classify as `AUTO`.
  - Non-breaking additive `pub` modules or permitted module reorganizations classify as
    `POST_REVIEW`.
  - Breaking external `pub` API schema changes, capability escalations, or quota
    increases require `HUMAN_REQUIRED`. An architecture violation is rejected;
    policy edits use the same three approval triggers, not a fourth trigger.
  - Canonical Wolio source code snippet strings (`code: string`) are accepted in mutation
    payloads and parsed server-side into verified AST diffs.
- Forward-reserved V3 keywords (`secret`, `Secret`, `resource`, `transaction`, `modifies`,
  `old`, `property`, `std`, `actor`, `receive`, `spawn`, `send`, `ask`, `supervise`,
  `wit`, `wasi`, `schema`, `sandbox`, `with`, `foreign`, `with_mock`) remain reserved
  in V2 and produce `WOLIO-SYNTAX-001` when used as identifiers.

## 7. Observable stream semantics and limits

Stream values are immutable replayable finite recipes. Lambdas are accepted only
as combinator arguments (and the V3 `ask` message factory); callable values cannot
be returned, stored in records/collections, or used for recursive dispatch.
Dependency/cycle analysis includes all callback calls. Named predicates are valid
where the callback signature matches. No mutable or resource capture is allowed.

Evaluation is left-to-right in source order. `filter` evaluates its predicate
once per visited item; `map` once per emitted input; `fold` starts with `init`
and is a left fold. `flat_map` concatenates each finite inner stream in outer
order. `chunk` includes the final short nonempty chunk and emits no empty chunk.
`take(0)` visits no input. `zip` emits pairs up to the shorter source without
executing callbacks for unmatched items. `any` on empty is false, `all` on empty
is true, and both stop at the first decisive element.

`paginate(size, index)` consumes the finite stream to compute `total_items`,
returns the zero-based slice `[index * size, (index + 1) * size)`, and sets
`has_next` exactly when another item exists beyond that slice. Beyond-end pages
are empty. Cardinalities, range distances, counts, and page arithmetic use checked
wide intermediates; an unrepresentable public `Int` count faults with
`WOLIO-RUNTIME-001`. Termination does not imply a small cost or exemption from
manifest memory/time budgets. No optimization may alter the first observed fault. Structural stream validation, interpreter/native differential evidence, and any semantic-preservation argument are separate checks; one does not stand in for another.
