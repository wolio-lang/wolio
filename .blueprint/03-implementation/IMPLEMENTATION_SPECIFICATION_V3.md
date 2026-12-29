`.blueprint/03-implementation/IMPLEMENTATION_SPECIFICATION_V3.md`
# Wolio implementation specification V3 (`M12`–`M15`)

Status: revision 3.0 documentation candidate (aligned with ADR-010). This document is the
authoritative crate-level implementation specification for Wolio V3
(`[language] version = "3"`, milestones `M12`–`M15`, tasks `T301`–`T320`). It extends
[IMPLEMENTATION_SPECIFICATION_V1.md](IMPLEMENTATION_SPECIFICATION_V1.md) and
[IMPLEMENTATION_SPECIFICATION_V2.md](IMPLEMENTATION_SPECIFICATION_V2.md) without
breaking V1 (`[language] version = "1"`) or V2 (`[language] version = "2"`) isolation.

## 1. V3 compiler and tooling pipeline extensions

```text
source (.wol) + wolio.toml ([language] version = "1" | "2" | "3", [architecture], [capabilities], [capabilities.wasi], [schemas], [sandbox])
  -> wolio-lexer (recognizes V3 tokens while keeping legacy foreign/with_mock reserved and rejected)
  -> wolio-parser / wolio-ast (parses WitImportDecl, ActorDecl, SuperviseExpr, SpawnExpr, SendExpr, AskExpr, PropertyDecl, ResourceDecl, ResourceParam, ModifiesClause, OldExpr, TransactionExpr, TestEnv::{Schema, Sandbox}, FixedWidthInts, std::*; rejects legacy C-FFI `foreign` with WOLIO-SYNTAX-001 and `with_mock` with WOLIO-ANALYZER-006; gates V3 AST behind language version "3")
  -> wolio-semantic (unified compiler middle-end across submodules):
       ├── resolver: resolves std::* namespaces, wit component imports, actor/supervise scopes, resource/property symbols; validates [capabilities.wasi] allowed_components & [schemas]/[sandbox] profiles
       ├── types: type-checks Secret<T>, linear resource handles & WIT linear resources (WOLIO-WASI-002), ActorRef<Msg>, Reply<R>, ActorError, RestartStrategy, fixed-width integers (UInt8..UInt32, Int8..Int32 with checked conversions), std::* signatures, and TransactionExpr Result<T,E> types
       ├── graph: computes sym_ IDs with kinds "resource", "wit_import", "wit_op", "actor", "property"; hashes [capabilities], [capabilities.wasi], [schemas], [sandbox] into snapshot hash; tracks actor/WASI edges & exports actor state machines to .wolio/context-spine.json
       ├── contracts: validates modifies [handle], old(expr) purity, property where/body predicates, and WIT resource frames
       ├── effects: enforces [capabilities] and [capabilities.wasi] (WOLIO-WASI-001), Secret<T> sink & Nominal Refinement provenance (WOLIO-SECURITY-001), Stage 1 schema fuzzing / Stage 2 ephemeral sandbox isolation (WOLIO-EFFECT-002), linear resource non-aliasing (WOLIO-RESOURCE-001), and actor message immutability / spawn-in-supervise rules (WOLIO-ACTOR-001)
       └── analyzer: rejects hardcoded secret constructions, vacuous properties, manual with_mock blocks (WOLIO-ANALYZER-006), and unvalidated external-to-domain flows
  -> wolio-verify (executes V2 BUG-* regressions; Stage 1 Hermetic Schema-Driven Fuzzing from OpenAPI/JSON Schema/Protobuf/WIT; Stage 2 Ephemeral Container Live Sandboxes via Testcontainers/Docker; Adversarial Dual-Agent Property Fuzzer & shrinker seeded with 0x574F4C494F33 emitting WOLIO-FUZZ-001)
  -> wolio-runtime (executes CoW refcounted List<T>/Map<K,V>, std::* ops, redacted Secret<T>, Resource::acquire handles, embedded WASI Component Model runtime sandbox, Process-Isolated Actor scheduler & Erlang-style supervision trees, old(expr) snapshots, and atomic transaction rollback adapters)
  -> wolio-ir (lowers CoW last-use collection ops, fixed-width scalars to i8/i16/i32, std::* intrinsics, WASI Canonical ABI component call regions, Actor spawn/send/ask/supervise regions, old(expr) snapshots, and TransactionRegion rollback blocks to VerifiedWolioIr)
  -> wolio-codegen (lowers V3 VerifiedWolioIr to verified textual LLVM IR .ll with native i8/i16/i32 mappings, links embedded WASI runtime, Actor runtime, and the internal runtime ABI via pinned clang; component imports never become arbitrary native library imports)
```

Tooling extensions in V3:
- `wolio-agent`: adds `protocol_version: 3` (`wolio.mutation.v3`) supporting typed AST payloads and canonical `code: string` for `wit`, `actor`, `supervise`, `spawn`/`send`/`ask`, `property`, `resource`, `modifies`, `old`, `transaction`, `schema`/`sandbox` tests, and fixed-width integers; enforces `HUMAN_REQUIRED` on external capability escalations (`[capabilities]`, `[capabilities.wasi]`), breaking public schema changes, or resource budget breaches; executes Stage 1 schema fuzzing (`wolio verify --fuzz`) before `apply`/`finalize`; redacts `Secret<T>` in `.wolio-log/` and exports actor state machines into `.wolio/context-spine.json`.
- `wolio-format`: formats `wit` blocks, `actor`/`receive`/`supervise` declarations, `property`, `resource`, `modifies`, `old`, `transaction`, `with schema(...)` / `with sandbox(...)` tests, and fixed-width integers canonically while verifying `sym_` ID preservation.
- `wolio-lsp`: adds semantic tokens, hover, go-to-definition, find-references, and workspace rename for `std::*`, `wit` components/operations, `actor`/`ActorRef<Msg>`/`supervise`, fixed-width integers, `property`, `resource`, and `old(...)`, profiled for `< 50 ms` incremental responsiveness on 100-module workspaces.

## 2. Crate-by-crate V3 implementation responsibilities (`T301`–`T320`)

| Crate | V3 Tasks | V3 Data Structures & Responsibilities | Allowed Workspace Dependencies |
|---|---|---|---|
| `crates/wolio-diagnostics` | `T303`, `T306`, `T309`, `T310`, `T312`, `T316`, `T317`, `T320` | Registers V3 diagnostic codes: `WOLIO-SECURITY-001`, `WOLIO-EFFECT-002` (unsandboxed external I/O in tests), `WOLIO-RESOURCE-001`, `WOLIO-WASI-001` (unauthorized/unpinned WASI component), `WOLIO-WASI-002` (WIT resource linearity/storage violation), `WOLIO-ACTOR-001` (actor message mutability, spawn outside supervise, or ownership/supervisor-scope violation), `WOLIO-ANALYZER-006` (manual `with_mock` override forbidden), `WOLIO-FUZZ-001`; enforces `Secret<T>` redaction (`"<REDACTED:Secret>"`) | none (leaf crate) |
| `crates/wolio-ast` | `T303`, `T309`–`T312`, `T316`, `T317`, `T320` | Adds `LanguageVersion::V3`, `Declaration::{Property, Resource, WitImport, Actor}`, `ParamMode::{Value, Resource}`, `ContractClause::Modifies`, `TestEnv::{Schema, Sandbox}`, `Expr::{Old, Transaction, Supervise, Spawn, Send, Ask}`, and fixed-width integer AST types | `wolio-diagnostics` |
| `crates/wolio-lexer` | `T303`, `T309`, `T316`, `T320` | Tokenizes all active and forward-reserved V3 keywords (`secret`, `Secret`, `resource`, `transaction`, `modifies`, `old`, `property`, `std`, `actor`, `receive`, `spawn`, `send`, `ask`, `supervise`, `wit`, `wasi`, `schema`, `sandbox`, `with`, `foreign`, `with_mock`) | `wolio-diagnostics` |
| `crates/wolio-parser` | `T303`, `T309`–`T312`, `T316`, `T317`, `T320` | Accepts `LanguageVersion::{V1, V2, V3}`; emits `WOLIO-FEATURE-001` on V3 constructs in V1/V2; under `V3`, parses `std::*`, `wit`, `actor`/`receive`, `supervise`/`spawn`/`send`/`ask`, `resource`, `modifies`, `old`, `transaction`, `test ... with schema/sandbox`, `property`, and fixed-width integers; rejects legacy `foreign` (`WOLIO-SYNTAX-001`) | `wolio-lexer`, `wolio-ast`, `wolio-diagnostics` |
| `crates/wolio-semantic` | `T303`–`T313`, `T316`–`T320` | Unified middle-end: resolves `std::*`, `wit`, `actor`, `[capabilities.wasi]`, `[schemas]`, `[sandbox]` (`resolver`); type-checks `Secret<T>`, linear `resource`, WIT linear resources (`WOLIO-WASI-002`), `ActorRef<Msg>`/`Reply<R>`/`RestartStrategy`, fixed-width integers, and `transaction` (`types`); computes `sym_` IDs & updates the schema-versioned Context Spine root/detail generation with actor state machines (`graph`); validates `modifies`, `old(...)`, `property`, and WIT contracts (`contracts`); enforces `[capabilities]`, `[capabilities.wasi]` (`WOLIO-WASI-001`), `Wasi::Call`, `Actor::Spawn`/`Send`, `Secret` nominal provenance (`WOLIO-SECURITY-001`), Stage 1/Stage 2 test sandboxing (`WOLIO-EFFECT-002`), and linear non-aliasing (`WOLIO-RESOURCE-001`) (`effects`); rejects manual `with_mock` (`WOLIO-ANALYZER-006`) and vacuous properties (`analyzer`) | `wolio-parser`, `wolio-ast`, `wolio-diagnostics` |
| `crates/wolio-verify` | `T301`, `T309`, `T311`, `T312`, `T318`–`T320` | Executes V2 `BUG-*` regressions; drives Stage 1 Hermetic Schema Fuzzing (OpenAPI/JSON Schema/Protobuf/WIT payload synthesis) & Stage 2 Ephemeral Container Live Sandboxes (Testcontainers/Docker orchestration); executes Adversarial Property Fuzzer (`seed = 0x574F4C494F33`, 256 cases) & shrinker (`WOLIO-FUZZ-001`) | `wolio-semantic`, `wolio-runtime`, `wolio-diagnostics` |
| `crates/wolio-runtime` | `T302`, `T304`–`T311`, `T314`, `T317`–`T320` | Implements CoW `List<T>`/`Map<K, V>`; executes `std::*`, redacted `Secret<T>`, fixed-width integer checked arithmetic, `Resource::acquire`, embedded WASI Component Model sandbox (Canonical ABI + fuel/memory limits + trap-to-`WitError`), Process-Isolated Actor scheduler + sequential mailboxes + `OneForOne`/`AllForOne`/`RestForOne` supervision trees, `old(expr)` snapshots, and atomic `transaction` rollback; exports V3 C runtime ABI | `wolio-ast`, `wolio-semantic`, `wolio-diagnostics` (NEVER LLVM) |
| `crates/wolio-ir` | `T302`, `T314`, `T317`, `T319`, `T320` | Adds `IrType::{SecretPtr, ResourcePtr, WitResourcePtr, ActorRefPtr, ReplyPtr, UInt8..Int32}`, `is_unique_hint`, `OldSnapshotCapture`, `WitComponentCall`/`WitResourceDrop`, `ActorSpawn`/`ActorSend`/`ActorAsk`/`SuperviseRegion`, and `TransactionRegion` to `VerifiedWolioIr` | `wolio-semantic`, `wolio-diagnostics` (NEVER LLVM) |
| `crates/wolio-codegen` | `T302`, `T304`–`T308`, `T314`, `T317`, `T319`, `T320` | Lowers V3 `VerifiedWolioIr` instructions (`wolio_rt_list_push_cow`, `wolio_rt_map_insert_cow`, `wolio_rt_std_*`, `wolio_rt_tx_*`, `wolio_rt_wasi_*`, `wolio_rt_actor_*`) to verified textual LLVM IR (`.ll`), maps fixed-width integers to `i8`/`i16`/`i32`, and links via pinned `clang`; T314 owns native lowering of transaction regions | `wolio-ir`, `wolio-runtime`, `wolio-diagnostics` |
| `crates/wolio-package` | `T303`, `T316` | Manages Wolio and pinned WASI component dependencies (`wolio.lock` SHA-256 verification) without semantic divergence | `wolio-semantic`, `wolio-diagnostics` |
| `crates/wolio-agent` | `T313` | Supports `protocol_version: 3` (`wolio.mutation.v3`); adds V3 AST & `code: string` schemas (`wit`, `actor`, `supervise`, `property`, `resource`, `modifies`, `old`, `transaction`, `schema`/`sandbox`, fixed-width integers); enforces `HUMAN_REQUIRED` strictly on external capability escalation, breaking external `pub` schemas, and resource budget increases; runs `wolio verify --fuzz` before `apply`/`finalize`; redacts `Secret<T>` | `wolio-parser`, `wolio-semantic`, `wolio-verify`, `wolio-diagnostics` |
| `crates/wolio-format` | `T314` | Formats `wit`, `actor`, `supervise`, `property`, `resource`, fixed-width integers, `modifies`, `old`, `transaction`, and `with schema/sandbox` canonically with 4-space LF indentation and `sym_` preservation check | `wolio-lexer`, `wolio-parser`, `wolio-ast`, `wolio-semantic`, `wolio-diagnostics` |
| `crates/wolio-lsp` | `T303`, `T314` | Incremental module-level semantic caching for `< 50 ms` diagnostics/hover on 100-module workspaces; hover, definition, references, and rename for `std::*`, `wit`, `actor`, fixed-width integers, `property`, `resource`, and `old(...)` | `wolio-parser`, `wolio-semantic`, `wolio-verify`, `wolio-format`, `wolio-diagnostics` |
| `crates/wolio-cli` | `T303`, `T312`, `T315` | Dispatches `[language] version = "1" | "2" | "3"` across all commands and supports `wolio verify --fuzz [--fuzz-cases <N>] [--fuzz-seed <HEX>] [--integration]` | All workspace service crates |

## 3. Core V3 representation and runtime ABI invariants

### 3.1 Copy-on-Write (CoW) reference-counting optimization for `List<T>` and `Map<K, V>` (`T302`)
- Pure immutable value semantics with CoW/refcounting as an implementation strategy. The strategy must satisfy ownership, lifetime, release/drop and leak evidence; it does not promise a physical layout, hard-real-time latency, or bounded allocation cost.

### 3.2 Industrial standard library (`std::*`) (`T304`, `T305`, `T307`, `T308`)
- Pure (`std::string`, `std::collections`, `std::math`, `std::json`), cryptographic (`std::crypto`), and capability-gated I/O (`std::time`, `std::fs`, `std::net`, `std::env`) modules requiring explicit `import std::<module>;` and `dependencies [...]` declarations.

### 3.3 Opaque `Secret<T>` and Nominal Refinement Provenance (`WOLIO-SECURITY-001`, `T306`)
- `Secret<String>` / `Secret<Bytes>` cannot be constructed from production literals, inspected via `.value`, compared, or serialized (`WOLIO-SECURITY-001`); redacted as `"<REDACTED:Secret>"` in logs/diagnostics.
- `UntrustedOrigin` outputs from `std::json`, `std::fs`, `std::net`, or `wit` calls must pass through First-Class Nominal Refinement constructors (`R::try_from(...)`) or validated smart constructors before entering trusted domain types.

### 3.4 Capability-gated I/O, Schema Fuzzing & Ephemeral Sandboxes (`WOLIO-EFFECT-002`, `WOLIO-ANALYZER-006`, `T308`, `T309`)
- `[capabilities]` in `wolio.toml` authorizes external effects (`WOLIO-EFFECT-001`).
- Hand-authored `with_mock` tables are prohibited (`WOLIO-ANALYZER-006`).
- Unit tests (`with schema("...")`) synthesize deterministic payloads from OpenAPI, JSON Schema, Protobuf, SQL DDL, or WIT schemas (`[schemas]`).
- Integration tests (`with sandbox("...")`) execute against ephemeral Testcontainers/Docker services configured in `[sandbox]`. Unsandboxed live external calls in tests fail (`WOLIO-EFFECT-002`).

### 3.5 Linear `resource` handles, `modifies [...]`, `old(expr)`, and `transaction` rollback (`WOLIO-RESOURCE-001`, `T310`, `T311`)
- `Resource::acquire::<T>(config)` acquires resource handles in `main`, authorized adapters, and `with sandbox(...)` integration tests.
- Strict linear non-aliasing, `modifies [handle]`, entry `old(expr)` snapshots, and atomic `transaction (handle) { ... }` rollback on `Result::Err` or fault.

Financial adapter boundary (T310/T311): the runtime exposes checkpoint/commit/
rollback only for adapters that declare that scope. It rejects direct network,
filesystem, clock, WASI, and actor-send effects in a transaction unless a future
adapter declares deferred or compensating behavior. It reports commit outcome as
`rejected_before_commit`, `rolled_back`, `rollback_failed`, `committed`, or
`commit_unknown`; a lost response after commit is not rewritten as failure.
Retry/deduplication state is owned by the durable adapter and must bind an
operation identity, namespace, and retention interval. No runtime-wide exactly-
once or external-effect rollback guarantee is provided.

Persisted replay adapters consume schema ID/version, canonical encoding hash, and
an explicit migration/replay rule. They reject unsupported versions and do not
infer safety from stable field names.

### 3.6 Adversarial Property Fuzzer & Shrinker (`WOLIO-FUZZ-001`, `T312`)
- Seeded with `0x574F4C494F33` XOR symbol hash; tests Critic-synthesized `property` specs + schema-derived + boundary + SplitMix64 PRNG inputs (256 valid cases) and shrinks counterexamples deterministically.

### 3.7 Sandboxed WASI Component Model FFI (`WOLIO-WASI-001`, `WOLIO-WASI-002`, `T316`–`T319`)
- `wit Alias = "pkg:iface@ver" { ... }` imports components pinned by SHA-256 and resource quotas (`max_memory_mb`, `fuel_limit`) in `wolio.toml [capabilities.wasi]` (`WOLIO-WASI-001`).
- Executes inside an embedded WebAssembly Component Model runtime with isolated linear memory; traps/fuel exhaustion/memory breaches convert deterministically to `Result::Err(WitError::Trap | FuelExhausted | MemoryLimit)`.
- WIT `resource` handles enforce Wolio linearity and auto-invoke `[resource-drop]` at scope exit (`WOLIO-WASI-002`).

### 3.8 Fixed-Width Integer Scalar Types (`UInt8`..`UInt32`, `Int8`..`Int32`) (`T317`, `T319`)
- WIT (`u8`..`u32`, `s8`..`s32`) and the selected native backend (`i8`, `i16`, `i32`) scalar mapping with checked arithmetic/bitwise ops (`WOLIO-RUNTIME-001`) and explicit non-truncating conversions.

### 3.9 Process-Isolated Actor Model & Supervision Trees (`WOLIO-ACTOR-001`, `T320`)
- `actor` declarations maintain isolated private state, bounded FIFO mailboxes, and sequential `receive (curr, msg)` handlers.
- Typed `spawn`, `send`, `ask`, and `Actor::reply` enforce immutable message payloads and zero `async`/`await` coloring (`WOLIO-ACTOR-001`).
- `supervise (strategy, max_restarts, window_ms)` provides deterministic fail-stop restart trees (`OneForOne`, `AllForOne`, `RestForOne`) and exports actor protocols to `.wolio/context-spine.json`.

## Semantic/backend and adapter boundary

The V3 semantic model is independent of LLVM and MLIR. Backends accept only
`VerifiedWolioIr`, declare target capabilities, and reject unsupported targets or
WIT shapes explicitly. Structural validation, interpreter/native equivalence, and
semantic-preservation evidence are distinct. WIT/runtime adapters declare ownership,
lifetime, release/drop, error mapping, quotas, and target capabilities; isolation
does not prove component business correctness or eliminate all resource risks.
Tensor/autodiff/GPU semantics are outside the scalar IR and require a future
workload-specific representation and adapter decision.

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
T032 evidence, T046 controller and T047 dialogue services from V1. T313 enables language-3 typed bodies
under negotiated protocol/mutation 4 alongside the legacy profile. V3 provenance
(`T306`), linear resources (`T310`), transactions (`T311`), WASI (`T316`–`T319`),
and actors (`T320`) expose typed semantic metadata for optional `SPO` / bounded
model extensions without expanding those V3 language/runtime tasks into proof
kernels. This does not
change source grammar, callback purity, ownership, runtime ABI or target support.
T309 extends minimum host admission with pinned schema/real sandbox lifecycle; T311 needs same-state guard/isolation/durable-identity coverage, T314 still owns full native parity.
Consume EVIDENCE_MODEL schema 2 and EXECUTION_TRUST_V1; producer or adapter names
without installed path coverage/readiness do not constitute evidence.

## Session 7 industrial runtime and financial enforcement boundary (ADR-021)

[INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md](INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md)
and [ADR-021](../01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md)
define the normative four-plane boundary across `wolio-semantic` (Plane 1),
`wolio-runtime` (Plane 2), V3 adapters/sandboxes/databases (`T309`/`T311` Plane 3),
and `wolio-agent` business-only policy authority (`T046`/`T047` Plane 4):
- `wolio-runtime` fences transactional handles on `rollback_failed`, preserves
  `commit_unknown` on post-commit timeout/disconnect without fabricating retry
  UUIDs, separates wall-clock `Clock::Read` from the monotonic supervision/lease
  clock and deterministic verification virtual clock, isolates WASI component
  instances per actor with `[resource-drop]` on every exit/unwind path, and marks
  teardown errors `fail` and ambiguous teardown `unknown`.
- No V3 crate claims universal ledger balance, `exactly-once`, payment settlement,
  external-effect rollback, currency policy, or reconciliation without all six
  bound pillars (`policy`, `adapter`, `durable identity`, `retention rule`,
  `isolation rule`, and `independent oracle`).
- Open task-vs-spec conflicts `C45-01` (`T302` stale `for` prose), `C45-02`
  (`T308` vs `CORE_V3` `Actor::Spawn`/`Actor::Send` in `allowed_effects`), and
  `C45-03` (`T306` `std::secret::to_bytes` vs `CORE_V3` §3 table), plus `D12-02`
  (`T304` `clamp`), are recorded in `.execution/blockers/` for coordinated
  resolution without adding crates or changing the 14-core + 1-optional crate DAG.
