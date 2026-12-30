`.blueprint/04-tasks/T205-uint-bytes-decimal-scalars.md`
# T205: Implement `UInt`, `Bytes`, exact 128-bit `Decimal` with explicit rounding, and checked bitwise operations

| Field | Value |
|---|---|
| Milestone | `M09` |
| Priority | `P0` |
| Depends on | T204 |
| Blocks | T206 |
| Acceptance families | V2-DATA (scalar types, exact Decimal math, and bitwise operations) |
| Bounded areas | `crates/wolio-semantic` (submodules `resolver`, `types`), `crates/wolio-runtime` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T205.md` |

## Objective
Implement type checking and deterministic runtime evaluation for V2 scalar
types—64-bit unsigned `UInt`, immutable `Bytes`, exact signed 128-bit
fixed-scale `Decimal` (scale `10^6`) with explicit rounding modes, and checked
bitwise operations for systems programming—with checked arithmetic and zero
IEEE-754 floating-point representations.

## Authority
- Normative: [CORE_V2.md](../02-specifications/language/CORE_V2.md) (Section 1 & Section 3: Builtin types and deterministic operations), [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V2.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V2.md) (Section 3.1 & 3.2: Exact `Decimal` and checked bitwise ops)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `V2-DATA`, [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)

## Self-contained implementation context
- **Type representations (`crates/wolio-semantic::types`):**
  - `Type::UInt`: unsigned 64-bit integer (`0`..`18446744073709551615`). Constructed via `UInt::of(Int)` (checked `>= 0` at runtime, faulting with `WOLIO-RUNTIME-001` if `< 0`). Supports `+`, `-`, `*`, `/`, `%`, `==`, `!=`, `<`, `<=`, `>`, `>=` (no unary `-`).
  - `Type::Bytes`: immutable byte sequence. Builtin constructors/ops: `Bytes::empty() -> Bytes`, `Bytes::from_utf8(String) -> Bytes`, `Bytes::len(Bytes) -> Int`, `==`, `!=`.
  - `Type::RoundingMode`: enum `HalfEven`, `HalfUp`, `Floor`, `Ceil`, `Truncate`.
  - `Type::Decimal`: signed 128-bit fixed-point decimal with fixed scale `6` (`10^-6` precision, stored as `i128` where `1.000000` is `1_000_000_i128`).
    - Builtin constructors:
      - `Decimal::of(value: Int) -> Decimal`: computes `i128::from(value) * 1_000_000`.
      - `Decimal::from_scaled(mantissa: Int, scale: Int) -> Decimal`: requires `0 <= scale <= 6`; computes `i128::from(mantissa) * 10_i128.pow(6 - scale as u32)`. If `scale < 0` or `scale > 6`, faults at runtime with `WOLIO-RUNTIME-001` (or `WOLIO-CONTRACT-004` inside a contract predicate).
    - Operators on `Decimal`: unary `-`, binary `+`, `-`, `*`, `/`, `%`, `==`, `!=`, `<`, `<=`, `>`, `>=`.
    - Strict trapping multiplication: `(a: i128, b: i128)` computes exact product `p = i128_wide_mul(a, b)`; if `p % 1_000_000 != 0` or `p / 1_000_000` overflows `i128`, faults with `WOLIO-RUNTIME-001` (`WOLIO-CONTRACT-004` in contracts).
    - Strict trapping division: `(a: i128, b: i128)` faults if `b == 0`, if `(a * 1_000_000)` overflows, or if `(a * 1_000_000) % b != 0` (inexact division is never silently rounded).
    - Explicit rounding operations:
      - `Decimal::mul_round(a: Decimal, b: Decimal, mode: RoundingMode) -> Decimal`
      - `Decimal::div_round(a: Decimal, b: Decimal, mode: RoundingMode) -> Decimal`
      - Div by zero faults with `WOLIO-RUNTIME-001`. Fractional digits beyond scale `10^-6` are resolved strictly by `mode`.
  - **Checked bitwise operations on `Int` and `UInt`:**
    - `bit_and(a: T, b: T) -> T`
    - `bit_or(a: T, b: T) -> T`
    - `bit_xor(a: T, b: T) -> T`
    - `bit_not(a: T) -> T`
    - `bit_shl(a: T, n: Int) -> T`
    - `bit_shr(a: T, n: Int) -> T` (arithmetic shift for `Int`, logical shift for `UInt`)
    - Shift amounts `n` must satisfy `0 <= n < 64`. Shift amounts `< 0` or `>= 64` fault immediately with `WOLIO-RUNTIME-001` (or `WOLIO-CONTRACT-004`).
- **Nominal wrapping:** `pub type Money = Decimal;`, `pub type Count = UInt;`, `pub type Payload = Bytes;` work identically to V1 nominal types (`Money(d)` and `m.value`).
  The alias `Money = Decimal` remains a nominal scalar alias and does not itself
  identify a currency. A financial wrapper must carry currency/policy data
  outside this scalar task; no implicit currency conversion or ledger invariant is
  implemented by T205. Explicit `mul_round`/`div_round` mode selection is the only
  rounding behavior owned here.

## Scope
In scope:
- Builtin type resolution and type checking for `UInt`, `Bytes`, `Decimal`, `RoundingMode`, and bitwise functions in `wolio-semantic` (submodules `resolver`, `types`).
- Runtime representation and checked evaluation in `wolio-runtime`.
- Contract predicate evaluation support (`WOLIO-CONTRACT-004` on arithmetic/scale/shift fault inside a contract clause).

Out of scope (owner):
- Finite stream combinator checking and execution (T206); `List<T>` and `Map<K, V>` (T207); `format(...)` (T208); native LLVM lowering for `Decimal`/`UInt`/`Bytes`/bitwise (T213).

## Normative requirements
- `UInt`, `Bytes`, `Decimal`, and bitwise functions are available only when `[language] version = "2"` (or higher); referencing them under `version = "1"` fails with `WOLIO-FEATURE-001` (CORE_V2, EXTENSION_BOUNDARIES).
- `UInt` arithmetic is checked 64-bit unsigned arithmetic; underflow below `0`, overflow above `u64::MAX`, or division/modulo by zero faults with `WOLIO-RUNTIME-001` in bodies or `WOLIO-CONTRACT-004` in contracts (CORE_V2, EVIDENCE_MODEL).
- `Decimal` uses exact 128-bit scaled integer arithmetic (scale `6`, exact to `10^-6`); no binary floating-point (`f32`/`f64`) is used anywhere; standard `*` and `/` fault if remainder is non-zero, while `Decimal::mul_round` and `Decimal::div_round` require explicit `RoundingMode` (CORE_V2, IMPLEMENTATION_SPECIFICATION_V2).
- Bitwise operations require matching types for binary operands and strictly bounded shift amounts (`0 <= n < 64`); out-of-range shifts fault with `WOLIO-RUNTIME-001` (CORE_V2).
- No implicit coercion exists between `Int`, `UInt`, and `Decimal` (`WOLIO-TYPE-001`) (CORE_V2).

## Acceptance criteria
Positive and boundary:
- [ ] `UInt::of`, `Decimal::of`, `Decimal::from_scaled(12345, 2)` (`123.450000`), `Bytes::empty()`, and `Bytes::from_utf8("...")` type-check and evaluate deterministically
- [ ] `Decimal::div_round(Decimal::of(1), Decimal::of(3), RoundingMode::HalfEven)` produces exact `"0.333333"`
- [ ] `Decimal::mul_round` accurately calculates tax/discounts with standard rounding modes without precision fault
- [ ] Bitwise operations (`bit_and`, `bit_or`, `bit_xor`, `bit_not`, `bit_shl`, `bit_shr`) evaluate accurately for both `Int` and `UInt`
- [ ] `UInt` boundary values (`0` and `u64::MAX`) evaluate accurately

Rejection and failure:
- [ ] Mixing `Int`, `UInt`, and `Decimal` in binary operators without explicit conversion fails with `WOLIO-TYPE-001`
- [ ] Unary negation `-u` on `UInt` fails with `WOLIO-TYPE-001`
- [ ] `UInt` underflow (`0 - 1`), `UInt` overflow, `UInt::of(-1)`, `Decimal` overflow, division by zero, invalid `from_scaled` scale (`-1` or `7`), and inexact standard `Decimal` division (`Decimal::of(1) / Decimal::of(3)`) fault with `WOLIO-RUNTIME-001` (or `WOLIO-CONTRACT-004` inside contracts)
- [ ] Bitwise shifts with `n < 0` or `n >= 64` fault with `WOLIO-RUNTIME-001`
- [ ] Mismatched types in `bit_and(int_val, uint_val)` fail with `WOLIO-TYPE-001`

Completion:
- [ ] Common gates in EXECUTION_CONTRACTS pass; no `f32`/`f64` in codebase; no unrelated changes
- [ ] Report written in `.execution/reports/T205.md`

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Evidence: `.execution/reports/T205.md` with `V2-DATA` scalar and `Decimal` boundary fixtures.

## Dependencies and open items
- Depends on: T204; blocks: T206.
- Open: none.

## Revision 3.0 Session 7 financial scalar boundary (`ADR-020` / `ADR-021`)

- **Prior boundary:** V2 `UInt`, `Bytes`, checked bitwise primitives, and signed 128-bit fixed-scale-6 `Decimal` with trapping `*`/`/` and explicit `RoundingMode` (`mul_round`, `div_round`), excluding implicit currency or ledger balancing (`ADR-012`).
- **New boundary:** Anchors `T205` strictly inside Plane 1 (type/scale checking) and Plane 2 (checked runtime trapping and deterministic rounding) under `INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY` §3 (`S7-03`): `Decimal` never establishes `currency policy`, `saldo ledger`, `exactly-once`, `payment success`, `rollback external effect`, or `reconciliation`. Scales exceeding `6` (e.g., scale-18 crypto atomic units `X9-05`) fault deterministically (`WOLIO-RUNTIME-001`) rather than rounding silently to zero, and any financial workload claim over `Decimal` values remains `unknown` unless all six financial pillars (`policy`, `adapter`, `durable identity`, `retention rule`, `isolation rule`, `independent oracle`) are bound downstream.
- **Owner:** `T205` (`crates/wolio-semantic`, `crates/wolio-runtime`) for V2 scalar typing and checked fixed-scale-6 evaluation.
- **Excluded owner:** Does not own business currency/FX/rounding policy adoption (`T046`), evidence tuple aggregation (`T032`), V2 native LLVM lowering (`T213`), V3 transactional/ledger adapter enforcement (`T311`), or >scale-6 crypto codecs (`X9-05`, deferred).
- **Dependency:** Depends on `T204`; blocks `T206` (unchanged).
- **Diagnostic/response:** Retains `WOLIO-TYPE-001`, `WOLIO-FEATURE-001`, `WOLIO-RUNTIME-001`, and fuzz-clause `WOLIO-CONTRACT-004`; no new code.
- **Evidence:** Deterministic `V2-DATA` scalar/rounding/fault fixtures; pure `Decimal` pass never satisfies an `A10` financial adapter child.
- **Acceptance impact:** Aligns `V2-DATA` with `S7-14` financial claim non-overclaim rules (`HalfEven` vs `HalfUp` explicit mode selection, scale >6 rejection, no inferred currency).
- **Prerequisites:** Accepted revision-3.0 baseline, V2 gate acceptance (`M08`), and `T204`.
- **Compatibility rule:** `CORE_V2` `Decimal` scale 6, `RoundingMode`, and closed schema-2 evidence formats remain unchanged. Authority: [ADR-012](../01-architecture/decisions/ADR-012-financial-semantics-and-failure-boundaries.md), [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-021](../01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md), [INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY](../03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T205` (`crates/wolio-semantic::{resolver,types}`, `crates/wolio-runtime`).
- **Excluded owner:** Stream combinator semantics (`T206`), collections (`T207`), `format` (`T208`), native LLVM lowering (`T213`), currency/FX/ledger policy adoption (`T046`), and external database/adapter financial enforcement (`T311`, `A10`).
- **Semantic scope:** V2 `UInt` (checked 64-bit unsigned), immutable `Bytes`, unitless 128-bit fixed-scale-6 `Decimal` (`of`, `from_scaled`, exact checked `+ - * /`, explicit `mul_round`/`div_round` with `RoundingMode`), and checked bitwise ops (`bit_and`, `bit_or`, `bit_xor`, `bit_not`, `bit_shl`, `bit_shr`, `0 <= n < 64`).
- **Diagnostic/response:** Emits `WOLIO-RUNTIME-001` on `UInt`/`Decimal` overflow/underflow, `/ 0`, inexact `*`/`/` remainder, or invalid shift; `WOLIO-TYPE-001` on implicit coercions; `WOLIO-FEATURE-001` under `version = "1"`; `WOLIO-CONTRACT-004` in fuzz predicates.
- **Evidence:** `V2-DATA` scalar/exact-math/rounding/bitwise boundary fixtures and unitless-`Decimal` six-pillar non-overclaim checks (`S7-14`) in `.execution/reports/T205.md`.
- **Positive acceptance:** Checked `UInt`, `Bytes`, exact `Decimal` (zero IEEE-754 float use), all five `RoundingMode`s (`HalfEven`, `HalfUp`, `Floor`, `Ceil`, `Truncate`), and checked bitwise shifts `0..64` pass boundary vectors.
- **Negative acceptance:** Inexact `Decimal` `*`/`/` without `*_round`, overflow/underflow, `/ 0`, shift `< 0` or `>= 64` (`WOLIO-RUNTIME-001`), and implicit `Int`/`UInt`/`Decimal` mixing (`WOLIO-TYPE-001`) fail.
- **Limitations:** Planes 1–2 unitless numeric primitive only (`ADR-012`, `ADR-021`); makes zero claim about currency identity, FX rates, ledger balance, `exactly-once`, payment success, or reconciliation without all six bound pillars.
- **External prerequisites:** Accepted Revision 3.0 baseline and completed `T204`.
- **Dependency:** Depends on: `T204`; blocks: `T206`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
