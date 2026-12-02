`.blueprint/02-specifications/EXTENSION_BOUNDARIES.md`
# Version progression and extension boundaries (V1 -> V2 -> V3)

This document defines the strict boundary rules between V1 ([CORE_V1.md](language/CORE_V1.md)),
V2 ([CORE_V2.md](language/CORE_V2.md)), and V3 ([CORE_V3.md](language/CORE_V3.md)),
aligned with [ADR-010](../01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md).

## 1. Upward compatibility rules

1. **Reserved lexical space:** Every V2 and V3 keyword is reserved in the V1
   lexer (`CORE_V1.md`). A valid V1 program can never use an identifier that
   later becomes a keyword in V2 or V3.
2. **Manifest version gating:** `[language] version = "1" | "2" | "3"` in
   `wolio.toml` selects the active grammar and semantic profile. Using a V2
   construct under `version = "1"` or a V3 construct under `version = "1"`/`"2"`
   fails deterministically with `WOLIO-FEATURE-001`.
3. **Bug-fix before feature expansion:** Neither V2 (`M09`) nor V3 (`M13`) may
   begin feature implementation until the preceding version's dedicated Bug-Fix
   & Regression Gate (`M08` for V1->V2, `M12` for V2->V3) has closed all open
   P0/P1 defects with permanent conformance regression fixtures.

## 2. Capability progression matrix

| Capability | V1 (`version = "1"`) | V2 (`version = "2"`) | V3 (`version = "3"`) |
|---|---|---|---|
| Control flow & concurrency | `if`/`else`, exhaustive `match`, acyclic calls | + Functional Stream Combinators (`Stream::map`, `filter`, `fold`, `chunk`, `paginate`, `zip`, `take`, `flat_map`) with pure `fn` lambdas (termination-by-construction; semantics-preserving scalar/SIMD lowering) | + Process-isolated `actor`s, sequential bounded mailboxes, `spawn`/`send`/`ask`, and Erlang-style `supervise` trees (`OneForOne`, `AllForOne`, `RestForOne`) |
| Builtin & refinement types | `Bool`, `Int`, `String`, `Unit`, `Option<T>`, `Result<T,E>`, First-Class Nominal Refinements (`PositiveInt`, `NonNegativeInt`, `NonEmptyString`, `SanitizedString`, `RefinementError`, `type Name = Base where ...;`) | + `NonEmptyList<T>`, `Stream<T>`, `Page<T>`, `Pair<A,B>`, `UInt`, `Decimal` (128-bit fixed scale, explicit `RoundingMode`), checked bitwise ops, `Bytes`, `List<T>`, `Map<K,V>`, `Set<T>` (turbofish `::<...>`) | + `Secret<T>`, linear `resource <Handle>`, fixed-width integers (`UInt8`..`UInt32`, `Int8`..`Int32`), `ActorRef<Msg>`, `Reply<R>`, `ActorError`, `RestartStrategy`, `WitError`, `std::*` types |
| String formatting | Literal strings only | + Type-checked deterministic `format(template, ...)` | + `std::string` pure manipulation & parsing (`Secret<T>` rejected) |
| Contract clauses & verification | First-Class Nominal Refinement Types + optional `requires`/`ensures` evaluated via Adversarial Dual-Agent Property Fuzzing (`wolio verify --fuzz`); `errors`, `effects`, `dependencies`, `intent` | + Reusable pure acyclic `predicate` declarations callable in nominal refinements (`type T = Base where Pred;`), `Stream` filters, and optional `requires`/`ensures` | + `modifies [res]`, `old(expr)` snapshots, `transaction` rollback, and Critic-authored `property` fuzzing |
| Architecture & FFI boundaries | Nominal Domain Module registration (`WOLIO-MODULE-001`), Context Spine (`.wolio/context-spine.json`), Macro-Capabilities (`wolio.toml`) | + `[architecture]` allow/deny module import rules (`WOLIO-ARCH-001`) | + `std::*` & Sandboxed WASI Component Model FFI (`wit` / WIT Canonical ABI, `[capabilities.wasi]`, `Wasi::Call`) |
| Agent mutations | Single/existing-module AST mutations & canonical `code: string` (`protocol_version: 1`), `AUTO` internal evolution, MCTS rollback, Mechanical Auto-Prune | + `create_module`, `delete_module`, `add_import`, `remove_import`, `Stream`/lambda/`predicate`/`NonEmptyList` AST payloads (`protocol_version: 2`) | + `wit`, `actor`, `supervise`, `property`, `resource`, `transaction`, `schema`/`sandbox` AST payloads (`protocol_version: 3`) |
| External I/O & tests | `console::print` (`Console::Write`) only; captured in tests | Same as V1 | + `Clock`, `Fs`, `Net`, `Db`, `Secret::Use`, `Wasi::Call`, `Actor::Spawn`, `Actor::Send`; Stage 1 Schema-Driven Fuzzing (`with schema(...)`) & Stage 2 Ephemeral Container Sandboxes (`with sandbox(...)`); manual `with_mock` forbidden (`WOLIO-ANALYZER-006`) |
| Verification depth | Static nominal/refinement/set checks + Adversarial Property Fuzzing + `WOLIO-ANALYZER-001`..`005` | + Stream termination-by-construction + vectorized IR verification + `[architecture]` check | + Schema-Driven Fuzzing (`WOLIO-FUZZ-001`), Ephemeral Container integration verification (`WOLIO-EFFECT-002`), WASI isolation (`WOLIO-WASI-001`/`002`), Actor supervision (`WOLIO-ACTOR-001`) |
