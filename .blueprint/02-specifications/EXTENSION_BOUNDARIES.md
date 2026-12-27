`.blueprint/02-specifications/EXTENSION_BOUNDARIES.md`
# Version progression and extension boundaries (V1 -> V2 -> V3)

This document defines the strict boundary rules between V1 ([CORE_V1.md](language/CORE_V1.md)),
V2 ([CORE_V2.md](language/CORE_V2.md)), and V3 ([CORE_V3.md](language/CORE_V3.md)),
aligned with [ADR-010](../01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md)
and [ADR-013](../01-architecture/decisions/ADR-013-systems-ai-extension-boundaries.md).

## 0. Product scope boundary

Banking and fintech applications are the immediate product priority. Under
[ADR-015](../01-architecture/decisions/ADR-015-business-authority-and-machine-trust.md),
the industrial vibe-coding product acceptance workflow excludes human review of
generated source, diffs, or implementations (humans supply business policy, risk,
and authorization only), while guarantees remain limited to named obligations and
evidence methods. Services running above a supported operating system are a future systems
direction. Kernel, driver, and bare-metal targets are outside the V1–V3 claim.
Using an AI service from an application is distinct from compiling tensor/GPU
workloads; the latter requires a separate target, representation, determinism,
and interop decision.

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
| Control flow & concurrency | `if`/`else`, exhaustive `match`, acyclic calls | + Functional Stream Combinators (`Stream::map`, `filter`, `fold`, `chunk`, `paginate`, `zip`, `take`, `flat_map`) with pure `fn` lambdas (termination-by-construction; lowering must preserve ordered semantics) | + Process-isolated `actor`s, sequential bounded mailboxes, `spawn`/`send`/`ask`, and Erlang-style `supervise` trees (`OneForOne`, `AllForOne`, `RestForOne`) |
| Builtin & refinement types | `Bool`, `Int`, `String`, `Unit`, `Option<T>`, `Result<T,E>`, First-Class Nominal Refinements (`PositiveInt`, `NonNegativeInt`, `NonEmptyString`, `SanitizedString`, `RefinementError`, `type Name = Base where ...;`) | + `NonEmptyList<T>`, `Stream<T>`, `Page<T>`, `Pair<A,B>`, `UInt`, `Decimal` (128-bit fixed scale, explicit `RoundingMode`), checked bitwise ops, `Bytes`, `List<T>`, `Map<K,V>`, `Set<T>` (turbofish `::<...>`) | + `Secret<T>`, linear `resource <Handle>`, fixed-width integers (`UInt8`..`UInt32`, `Int8`..`Int32`), `ActorRef<Msg>`, `Reply<R>`, `ActorError`, `RestartStrategy`, `WitError`, `std::*` types |
| String formatting | Literal strings only | + Type-checked deterministic `format(template, ...)` | + `std::string` pure manipulation & parsing (`Secret<T>` rejected) |
| Contract clauses & verification | First-Class Nominal Refinement Types + optional `requires`/`ensures` evaluated via Adversarial Dual-Agent Property Fuzzing (`wolio verify --fuzz`); `errors`, `effects`, `dependencies`, `intent` | + Reusable pure acyclic `predicate` declarations callable in nominal refinements (`type T = Base where Pred;`), `Stream` filters, and optional `requires`/`ensures` | + `modifies [res]`, `old(expr)` snapshots, `transaction` rollback, and Critic-authored `property` fuzzing |
| Architecture & FFI boundaries | Nominal Domain Module registration (`WOLIO-MODULE-001`), Context Spine (`.wolio/context-spine.json`), Macro-Capabilities (`wolio.toml`) | + `[architecture]` allow/deny module import rules (`WOLIO-ARCH-001`) | + `std::*` & Sandboxed WASI Component Model FFI (`wit` / WIT Canonical ABI, `[capabilities.wasi]`, `Wasi::Call`) |
| Agent mutations | Single/existing-module AST mutations & canonical `code: string` (`protocol_version: 1`), `AUTO` internal evolution, MCTS rollback, Mechanical Auto-Prune | + `create_module`, `delete_module`, `add_import`, `remove_import`, `Stream`/lambda/`predicate`/`NonEmptyList` AST payloads (`protocol_version: 2`) | + `wit`, `actor`, `supervise`, `property`, `resource`, `transaction`, `schema`/`sandbox` AST payloads (`protocol_version: 3`) |
| External I/O & tests | `console::print` (`Console::Write`) only; captured in tests | Same as V1 | + `Clock`, `Fs`, `Net`, `Db`, `Secret::Use`, `Wasi::Call`, `Actor::Spawn`, `Actor::Send`; Stage 1 Schema-Driven Fuzzing (`with schema(...)`) & Stage 2 Ephemeral Container Sandboxes (`with sandbox(...)`); manual `with_mock` forbidden (`WOLIO-ANALYZER-006`) |
| Verification depth | Static nominal/refinement/set checks + Adversarial Property Fuzzing + `WOLIO-ANALYZER-001`..`005` | + Stream termination-by-construction + checked IR structural validation + `[architecture]` check | + Schema-Driven Fuzzing (`WOLIO-FUZZ-001`), Ephemeral Container integration verification (`WOLIO-EFFECT-002`), WASI isolation (`WOLIO-WASI-001`/`002`), Actor supervision (`WOLIO-ACTOR-001`) |


## 3. Semantic, representation, and target boundaries

The Wolio semantic model is independent of LLVM and MLIR. `VerifiedWolioIr` is a
checked interchange boundary; a backend declares target capabilities and rejects
unsupported features explicitly. It cannot silently reinterpret a program or use
a meaning-changing fallback. Stream recipes retain element types, order, pure
callbacks, effects, faults, refinement checks, and short-circuit/first-fault
behavior until lowering accounts for them. Scalar IR does not claim tensor,
autodiff, or GPU semantics.

Language-level equality, canonical iteration/hash/serialization, and specified
determinism are separate from physical layout, allocator, reference counting,
CoW, locality, and alignment. Runtime/ABI and adapter contracts own ownership,
lifetime, release/drop, error mapping, target capability, and quota behavior.
CoW/refcounting is not a hard-real-time guarantee. Current interop is the pinned
WASI/WIT path; native OS and GPU integrations require separate adapter/target
decisions. Financial numeric restrictions remain versioned scope; a future numeric
extension needs explicit workload, conversion, determinism, enforcement, and
compatibility decisions. MLIR is an evaluation option only when a concrete
tensor-level workload and measured benefit justify it.

## Context Spine publication boundary (Session 5)

Across V1–V3, Context Spine schema version 2 is a generated root index plus
per-module detail files with no fixed token budget. The complete generation shares
one source snapshot, schema version, generation ID, and sorted detail hashes. It is
rebuildable technical output, excluded from its own snapshot hash, and published
atomically. An unsupported schema, mixed/partial/tampered generation, or stale
snapshot is rejected explicitly; generated context never replaces the manifest,
semantic model, policy/oracle, or evidence record. Language, JSONL protocol, spine
schema, runtime ABI, and persisted-data schema remain separate compatibility axes.

## Revision 3.0 expressivity and target register

These are explicitly unsupported/deferred additions, not hidden release blockers
for unrelated supported code. Metadata/owner approval never supplies absent syntax,
backend or runtime. Current language/task semantics remain. No new implementing
ID is allocated for these deferred additions.

| ID / workload gap | Minimum alternative / owning layer and compatibility | Reopen trigger and required acceptance |
|---|---|---|
| X9-01 data-sized batch I/O | Pure stream may build requests, not run effects. Prefer separately specified bounded trusted batch adapter on supported userspace; core effect traversal alternative needs language/effect/IR amendment. T206 retained. | Selected variable batch; new adapter/task/ABI with order, first fault, partial effects/commit uncertainty, per-item/total quotas, cancellation and cleanup; empty/one/limit/over-limit/partial timeout. No undisclosed host loop. |
| X9-02 retry count from data | Fixed nested match is finite fixed count; arbitrary n needs explicit bounded adapter or new core primitive. T308/T320 do not own a general retry engine. | Selected retry workload; max attempts/deadline/identity/backoff, n=0/1/max, exhaustion/late reply/unknown commit→reconcile and revocation; no purity change or automatic resend. |
| X9-03 user generics/interfaces | Builtin generics do not declare Repository<T>. Concrete per-schema operations/closed enum dispatch are expressible; checked pinned codegen alternative is not a package build script. T022 retained. | Second incompatible schema requiring abstraction; new core/type task plus resolution/dispatch/effects/cycles/identity/API compatibility fixtures. |
| X9-04 actor resource/service lifetime | Lexical per-handler authorized acquire/drop is limited; state/message resource escape forbidden. Host ingress/pool/lifecycle needs a new runtime API/ABI/task. T310/T317/T320 retained. | Service must outlive supervise scope; readiness/lease/drain/drop/crash/reference validity/bounded shutdown evidence; no hidden self-send keepalive or claim of indefinite service support. |
| X9-05 exact crypto >scale6 / U256 codec | Decimal scale6 unchanged. Eight UInt32 limbs with finite pure zip/fold and UInt carry can express exact addition, but this is not a verified library; Bytes indexing/packing needs explicit primitive/codec or pinned bounded WIT adapter. | Select chain/amount/encoding workload; new library/codec task, vectors zero/one/max/overflow, exact atomic unit scale18, endian/roundtrip and independent oracle. Numeric core alternative requires language/IR/ABI migration. |
| X9-06 AI local numeric representation | Remote AI uses an adapter, not local tensor/float semantics. Money remains explicit Decimal policy; scientific dtype/precision/NaN/conversion/determinism needs separate core/backend decision. | Select local workload; independent vectors, tolerance/cross-target parity and explicit unsupported conversion; new tasks before consumers. |
| CPU tensor | New shape/dtype/layout/reduction-order/checked IR and buffer lifetime/allocation quota/errors; core/IR/runtime owner. | Chosen workload/CPU/oracle plus numeric/fault equivalence; MLIR only after measured workload benefit, not dependency by label. |
| GPU device | New target/driver/memory-space/transfer/synchronization/fault/cancellation/lifetime/quota and versioned ABI; target/runtime/backend owner. | Chosen device/workload, leak/quota/device-fault/numeric parity; no CPU meaning-changing fallback. |
| Native OS userspace | New OS/CPU/syscall surface, descriptor/buffer/privilege/signal/shutdown ownership/error/budget; runtime/target owner. | Required OS operation outside existing T052/T308/WIT support; real-target denied privilege, cleanup and ABI evidence. |
| Bare metal | Board/CPU/startup/linker/memory map, allocation model, stack/static/heap budgets, interrupt/atomicity/volatile-MMIO/fault/clock/reset ownership; core/runtime/backend owner. | Hardware/workload selected; boot/link/image, memory worst-case, interrupt/device faults on declared target/emulator. CoW/refcount/Linux/WASI is insufficient; no unsafe source. |
| Driver/kernel | Kernel/version/ABI/privilege/interrupt/preemption/DMA/pinning/device/concurrency/recovery trust boundary; target/core/runtime owner. | Specific kernel/device, ABI/isolation/fault/lifetime evidence and new tasks. Ordinary package cannot create missing semantics. |

Marketplace order/inventory/pricing/refund/tenant, microservice schema/auth/retry/
compatibility/persistence/observability, and external AI provider/model/data/cost/
fallback/secret/output-policy obligations are library/adapter/project contracts
when the concrete behavior is expressible. Missing transition/guard/oracle remains
unknown; closed enum/schema/sandbox is not transition legality. Deferred generic
frameworks/long-lived servers/provider signing do not become supported by examples.
Crypto chain/network/nonce/fee/custody/confirmation/finality/reorg/replay policy
requires a selected adapter; no compiler consensus or universal crypto amount is
introduced. See ACCEPTANCE_MATRIX A10-13–15 and ADR-014 C10-08.
