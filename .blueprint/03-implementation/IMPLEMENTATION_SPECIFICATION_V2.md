`.blueprint/03-implementation/IMPLEMENTATION_SPECIFICATION_V2.md`
# Wolio implementation specification V2 (`M08`–`M11`)

Status: revision 3.0 documentation candidate (aligned with ADR-010). This document is the
authoritative crate-level implementation specification for Wolio V2
(`[language] version = "2"`, milestones `M08`–`M11`, tasks `T201`–`T216`). It extends
[IMPLEMENTATION_SPECIFICATION_V1.md](IMPLEMENTATION_SPECIFICATION_V1.md) without
introducing new Cargo crates or breaking V1 (`[language] version = "1"`) isolation,
and is further extended in V3 (`M12`–`M15`, `T301`–`T320`) by
[IMPLEMENTATION_SPECIFICATION_V3.md](IMPLEMENTATION_SPECIFICATION_V3.md).

## 1. V2 compiler and tooling pipeline extensions

```text
source (.wol) + wolio.toml ([language] version = "1" | "2", [architecture])
  -> wolio-lexer (promotes V2 tokens stream/Stream/NonEmptyList/Page/Pair/predicate/List/Map/Set/Decimal/UInt/Bytes/format/fn; keeps V3 keywords reserved)
  -> wolio-parser / wolio-ast (parses PredicateDecl, LambdaExpr fn(...), Stream combinator postfix calls, turbofish path::<TArgs>(...); rejects legacy bound/invariant loops; gates V2 AST behind language version "2")
  -> wolio-semantic (unified middle-end extending 6 submodules):
       ├── resolver: resolves predicate symbols, checks predicate call DAG for cycles, rejects lambda/parameter shadowing
       ├── types: type-checks UInt, Bytes, 128-bit fixed-scale Decimal, RoundingMode, checked bitwise ops, List<T>, NonEmptyList<T>, Map<K,V>, Set<T>, Page<T>, Pair<A,B>, Stream<T> combinators (map/filter/fold/chunk/paginate/zip/take/flat_map), pure fn lambdas, and format(...)
       ├── graph: computes sym_ IDs with kind "predicate", hashes [architecture] policy into snapshot hash, adds calls_predicate edges
       ├── contracts: validates predicate purity, allows predicate calls inside nominal refinement `where` clauses, Stream filters, and optional requires/ensures; rejects operation calls in predicates/refinements with WOLIO-CONTRACT-001
       ├── effects: enforces [architecture] allow_imports / deny_imports across direct and transitive module imports with WOLIO-ARCH-001; rejects effectful stream lambdas and tracks pure-call dependencies
       └── analyzer: rejects vacuous predicates/refinements (`true`) with WOLIO-LINT-003; folds Decimal/UInt/format constants for WOLIO-ANALYZER-004; detects UInt/Decimal test-literal mirroring (WOLIO-ANALYZER-005)
  -> wolio-verify (executes BUG-* regression suite, runs V2 stream/collection/predicate/architecture obligations and adversarial property fuzzing)
  -> wolio-runtime (evaluates UInt/Bytes/Decimal, explicit RoundingMode, bitwise ops, value-semantic List/NonEmptyList/Map/Set, Stream<T> combinators with fusion, format, and predicate calls)
  -> wolio-ir (lowers finite Stream pipelines to checked StructuredStreamRegion loops, 128-bit Decimal ops, bitwise ops, and collection ABI calls in VerifiedWolioIr)
  -> wolio-codegen (emits verified textual LLVM IR .ll for V2 VerifiedWolioIr instructions—including checked structured stream regions—and compiles via pinned clang toolchain)
```

Tooling extensions in V2:
- `wolio-agent`: adds `protocol_version: 2` (`wolio.mutation.v2`) supporting `create_module`, `delete_module`, `add_import`, `remove_import`, canonical Wolio source snippet strings (`code: string`) parsed server-side into verified AST diffs, and V2 AST payloads (`stream`, `lambda`, `predicate`, `NonEmptyList`, `List`, `Map`, `Set`, `Decimal`, `UInt`, `Bytes`, `format`) under `AUTO`/`POST_REVIEW`/`HUMAN_REQUIRED` tiers (`APPROVAL_MATRIX_V1.md`).
- `wolio-format`: formats `predicate` declarations, `Stream` combinator pipelines, `fn(...)` lambdas, `NonEmptyList`, and turbofish constructor calls canonically while verifying `sym_` ID preservation.
- `wolio-lsp`: adds semantic tokens, hover, go-to-definition, find-references, and workspace rename for `predicate` declarations, stream lambda bindings, turbofish calls, and V2 builtin types.

## 2. Crate-by-crate V2 implementation responsibilities (`T201`–`T216`)

No new Cargo crates are created in V2; all V2 functionality extends the existing
14 core crates established in V1 (`IMPLEMENTATION_SPECIFICATION_V1.md`, with
optional `crates/wolio-assurance` remaining isolated in V1 `M07-F` for future
V2 predicate/stream SPO extensions):

| Crate | V2 Tasks | V2 Data Structures & Responsibilities | Allowed Workspace Dependencies |
|---|---|---|---|
| `crates/wolio-diagnostics` | `T203`, `T210` | Registers V2 diagnostic codes: `WOLIO-ARCH-001` (module architecture policy violation); ensures legacy `bound`/`invariant` loop syntax is rejected cleanly with `WOLIO-SYNTAX-001` | none (leaf crate) |
| `crates/wolio-ast` | `T204` | Adds `Declaration::Predicate(PredicateDecl)`, `Expr::Lambda(LambdaExpr)`, `Expr::MethodCall` (restricted to `Stream` combinators), `Expr::Format { template: Spanned<String>, args: Vec<Expr> }`, and turbofish type args in `Expr::Call` | `wolio-diagnostics` |
| `crates/wolio-lexer` | `T204` | Promotes V2 keywords (`stream`, `Stream`, `NonEmptyList`, `Page`, `Pair`, `predicate`, `List`, `Map`, `Set`, `Decimal`, `UInt`, `Bytes`, `format`, `fn`) while keeping V3 forward-reserved keywords tokenized across versions | `wolio-diagnostics` |
| `crates/wolio-parser` | `T203`, `T204` | Accepts `LanguageVersion::{V1, V2}`; under `V1`, emits `WOLIO-FEATURE-001` when V2 declarations/expressions/types are parsed; under `V2`, parses `predicate`, `fn` lambdas, `Stream` postfix combinators, and turbofish generic calls (`path::<TArgs>(...)`), rejecting legacy `bound`/`invariant` loop syntax (`WOLIO-SYNTAX-001`) | `wolio-lexer`, `wolio-ast`, `wolio-diagnostics` |
| `crates/wolio-semantic` | `T203`, `T205`–`T210`, `T212` | Extends unified middle-end: resolves `predicate` symbols & checks acyclic graph (`resolver`); type-checks `UInt`, `Bytes`, `Decimal`, `RoundingMode`, checked bitwise ops, `List`, `NonEmptyList`, `Map`, `Set`, `Page`, `Pair`, `Stream` combinators, `fn` lambdas, `format` (`types`); computes `sym_` IDs & hashes `[architecture]` policy (`graph`); checks `predicate` purity & nominal refinement calls (`contracts`); enforces `[architecture]` rules (`effects`); rejects vacuous predicates & folds constants (`analyzer`) | `wolio-parser`, `wolio-ast`, `wolio-diagnostics` |
| `crates/wolio-verify` | `T201`–`T203`, `T206`, `T210`, `T212` | Runs `tests/conformance/regressions/BUG-*` suite; verifies structural termination of finite `Stream` pipelines, `[architecture]` policy, and adversarial property fuzzing | `wolio-semantic`, `wolio-runtime`, `wolio-diagnostics` |
| `crates/wolio-runtime` | `T205`–`T209`, `T213` | Adds `Value::{UInt(u64), Bytes(Arc<[u8]>), Decimal(i128), List(Arc<Vec<Value>>), Map(Arc<BTreeMap<MapKey, Value>>), Set(Arc<BTreeSet<MapKey>>), Stream(...)}`; implements checked bitwise ops, `Decimal::mul_round`/`div_round`, `NonEmptyList::try_from`, and all `Stream` combinators (`map`, `filter`, `fold`, `chunk`, `paginate`, `zip`, `take`, `flat_map`, `collect`, `count`, `any`, `all`); exports C ABI functions for native V2 codegen | `wolio-ast`, `wolio-semantic`, `wolio-diagnostics` (NEVER LLVM) |
| `crates/wolio-ir` | `T213` | Adds `IrType::{UInt64, Decimal128, BytesPtr, ListPtr, MapPtr, SetPtr, StreamHandle}`, `IrInst::{DecimalArith, DecimalRound, Bitwise, CollectionCall}`, and `StructuredStreamRegion` (finite ordered recipe with source bounds, callback/effect metadata, and first-fault order) to `VerifiedWolioIr` | `wolio-semantic`, `wolio-diagnostics` (NEVER LLVM) |
| `crates/wolio-codegen` | `T213` | Lowers `VerifiedWolioIr` V2 instructions (`i128` checked decimal arithmetic, decimal rounding, bitwise operations, optional fused stream loop blocks when the preservation obligations are met, and `wolio_rt_*` C ABI calls) to verified textual LLVM IR (`.ll`) and compiles via pinned `clang` | `wolio-ir`, `wolio-runtime`, `wolio-diagnostics` |
| `crates/wolio-agent` | `T211` | Supports `protocol_version: 2` (`wolio.mutation.v2`); adds `create_module`, `delete_module`, `add_import`, `remove_import` operations, server-side parsed canonical code strings (`code: string`), and V2 AST schemas; enforces `[architecture]` and `AUTO`/`POST_REVIEW`/`HUMAN_REQUIRED` tiers | `wolio-parser`, `wolio-semantic`, `wolio-verify`, `wolio-diagnostics` |
| `crates/wolio-format` | `T214` | Formats `predicate` declarations, `Stream` combinator chains, `fn(...)` lambdas, turbofish calls, and `format(...)` calls canonically with 4-space LF indentation and `sym_` preservation check | `wolio-lexer`, `wolio-parser`, `wolio-ast`, `wolio-semantic`, `wolio-diagnostics` |
| `crates/wolio-lsp` | `T214` | Provides hover, go-to-definition, find-references, and workspace rename for `predicate` symbols, stream lambda bindings, turbofish calls, and V2 builtin types | `wolio-parser`, `wolio-semantic`, `wolio-verify`, `wolio-format`, `wolio-diagnostics` |
| `crates/wolio-cli` | `T203`, `T216` | Dispatches `[language] version = "1" | "2"` profile across `check`, `run`, `test`, `verify`, `inspect`, `impact`, `agent`, `build`, `fmt`, and `lsp` | All workspace service crates |

## 3. Core V2 representation and runtime ABI invariants

1. **Exact 128-bit fixed-scale `Decimal` (zero IEEE-754 floats):**
   - Represented in `wolio-runtime` and `wolio-ir` as a signed 128-bit integer (`i128`) storing the value scaled by `10^6` (`SCALE = 1_000_000`).
   - `Decimal::of(n: Int)` constructs `i128::from(n) * 1_000_000`.
   - `Decimal::from_scaled(mantissa: Int, scale: Int)` requires `0 <= scale <= 6`; out-of-range `scale` faults (`WOLIO-RUNTIME-001`).
   - Standard `*` and `/` trap on overflow, divide-by-zero, or non-zero remainder beyond `10^-6`; `Decimal::mul_round` and `Decimal::div_round` apply explicit `RoundingMode`.
   - No source-level Float/f32/f64 type is defined in V1–V3. A future numeric extension must satisfy ADR-013's workload, conversion, determinism, enforcement, and compatibility decisions.
2. **Checked bitwise operations on `Int` and `UInt`:**
   - `bit_and`, `bit_or`, `bit_xor`, `bit_not`, `bit_shl`, `bit_shr` require matching types and shift amount `0 <= n < 64` (`WOLIO-RUNTIME-001` otherwise).
3. **Value-semantic immutable `List<T>`, `NonEmptyList<T>`, `Map<K, V>`, and `Set<T>`:**
   - Explicit turbofish constructors (`List::empty::<T>()`, `Map::empty::<K, V>()`, `Set::empty::<T>()`) or declaration-target inference.
   - `Map::keys` and `Set::items` yield elements in deterministic canonical order.
   - `NonEmptyList<T>` enforces `len >= 1` via `NonEmptyList::try_from` / `singleton`, making `head` total.
4. **Functional Stream Combinators & Checked IR Verification:**
   - Every `Stream<T>` pipeline (`from_list`, `from_set`, `from_map`, `range`, `map`, `filter`, `fold`, `chunk`, `paginate`, `zip`, `take`, `flat_map`, `collect`, `count`, `any`, `all`) is statically bounded over finite sources with zero manual `bound`/`invariant` boilerplate.
   - `VerifiedWolioIr` validates a structured finite stream region with monotonic source bounds, callback purity/effect metadata, and first-fault/short-circuit obligations. Optional fusion or SIMD is an implementation strategy; arbitrary backward branches remain rejected by `wolio_ir::verify_ir(...)`.
5. **Pure Rust LLVM codegen & strict V1 isolation:**
   - Native compilation emits textual LLVM IR (`.ll`) and invokes pinned `clang` toolchain.
   - Projects declaring `[language] version = "1"` reject all V2 syntax (`WOLIO-FEATURE-001`) and keep `sym_` IDs and snapshot hashes bit-identical to V1.

## Session 3 execution-mode and lowering constraints

Optional requires/ensures/old evaluation belongs only to adversarial fuzz mode;
production/interpreter/native execution always retains nominal refinement and
arithmetic checks. Stream callbacks are pure and acyclic; reject effectful calls
with WOLIO-CONTRACT-001. SIMD/fusion is optional and must preserve source order,
short-circuiting and first-fault behavior; scalar lowering is the fallback.

## Session 4 verification integration

Use the canonical DIAGNOSTIC_SPEC root_cause payload and EVIDENCE_MODEL gate;
do not implement a parallel diagnostic/evidence model. `wolio-semantic` owns orphan resolution, analyzer hints and safe
normalization; `wolio-verify` owns evidence aggregation and affected-closure checks;
`wolio-agent` binds normalized snapshots and rollback. T044 owns spine integrity.
V2 extends these existing passes. V3 T309 adds pinned schema adapters and local
Testcontainers/Docker lifecycle; T312 adds independent property generation and
shrinking. Missing runtime/oracle/stage evidence never becomes pass. Detailed
ownership and required fixtures are embedded in the amended individual tasks.

## Revision 3.0 inherited assurance services

Inherit the V1 core 14-crate DAG (plus optional `M07-F` `crates/wolio-assurance`
isolation) and T025 admission, T035/T036 input/evaluator,
T032 evidence, T046 controller and T047 dialogue services from V1. T211 enables language-2 typed bodies
under negotiated protocol/mutation 4 alongside the legacy profile. V2 pure
predicates (`T209`) and finite streams (`T206`) expose semantic metadata for
optional `SPO` (`wolio.spo.v1`) projection without turning V2 language tasks into
proof kernels. This does not
change source grammar, callback purity, ownership, runtime ABI or target support.
Exact Decimal policy remains explicit and schema-2 evidence does not supply absent financial/oracle decisions.
Consume EVIDENCE_MODEL schema 2 and EXECUTION_TRUST_V1; producer or adapter names
without installed path coverage/readiness do not constitute evidence.
