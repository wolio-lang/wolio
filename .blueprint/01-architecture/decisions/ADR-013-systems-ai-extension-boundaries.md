# ADR-013 — Systems and AI extension boundaries

**Status:** Proposed for owner acceptance with the next baseline review  
**Date:** 2026-12-03

## Context

Wolio's current roadmap has a checked semantic model, a `VerifiedWolioIr`
boundary, textual LLVM lowering, finite streams, value collections, capability
adapters, and WASI/WIT interop. Those mechanisms provide a useful path for the
fintech priority, but some descriptions could be read as if LLVM were the
language semantics, a stream were already a tensor IR, a collection layout were
an ABI promise, or a WASI adapter removed every native or business risk. The
systems direction also needs a clear distinction between userspace services,
native/GPU adapters, and unsupported kernel/driver/bare-metal targets.

## Decision

1. **Semantic authority and backend boundary.** Wolio source semantics and the
   shared semantic model are independent of LLVM and MLIR. A backend accepts only
   a representation that has passed the semantic and IR checks, and it must
   declare the target capabilities it supports. An unsupported target or
   operation fails explicitly; a backend must not silently reinterpret a program
   or select a fallback that changes its meaning. A scalar lowering may be used
   when it is shown to preserve the declared semantics and is recorded as the
   selected lowering strategy.
2. **Structured operations retain meaning.** A `Stream<T>` remains a finite,
   ordered semantic recipe carrying its source/element types, pure callback
   boundaries, effects, possible faults, short-circuit rules, and first-fault
   order until a lowering has accounted for them. The current scalar IR does not
   claim to represent tensor, autodiff, or GPU semantics. A future tensor
   extension may add a representation and lowering contract without changing the
   meaning of existing scalar programs.
3. **Transformation obligations.** Every compiler or backend transformation must
   preserve declared effects, faults, refinement checks, evaluation order, and
   observable results. Structural validation proves shape and typing only.
   Differential/equivalence testing compares selected executions. A semantic
   preservation proof, when available, is a separate evidence method. None of
   these methods is implied by the others, and a valid IR shape is not a proof
   that every transformation preserved behavior.
4. **Value semantics versus representation.** Equality, canonical iteration,
   hashing, and canonical serialization are language-level observable contracts.
   Physical layout, address identity, allocator choice, reference counting,
   copy-on-write, locality, and alignment are implementation choices unless a
   specific adapter contract says otherwise. Wolio does not require one layout
   or allocator across targets, and determinism is claimed only for the
   operations explicitly specified as deterministic.
5. **Runtime and ABI contracts.** Each runtime/ABI operation and adapter declares
   ownership, lifetime, release/drop behavior, error mapping, target capability,
   and resource quotas. Handles are opaque where required and may not escape the
   declared lifetime. Reference counting and CoW are strategies with memory and
   latency tradeoffs; they are not hard real-time or bounded-latency guarantees.
   Quota exhaustion and cleanup failure are observable failures and are not
   silently converted to success.
6. **Numeric extension path.** V1–V3 financial numerics keep their explicit
   fixed-scale and checked semantics. That scope does not make the current
   numeric restrictions a permanent prohibition on scientific or tensor
   computation. A future numeric type or representation requires a concrete
   workload and target, explicit conversion and overflow behavior, determinism
   policy, enforcement owner, and compatibility decision. Float, tensor, and
   autodiff features are not added by this amendment.
7. **WASI-only interop boundary.** Current foreign interop is the pinned,
   capability-gated WASI Component Model/WIT path. Host imports default to deny;
   component bytes, WIT bytes, ownership/lifetime, quotas, errors, and drops are
   checked by their adapter contracts. WIT isolation reduces host-memory risk but
   does not prove component business correctness, policy correctness, or absence
   of every denial-of-service/resource risk. Native OS and GPU integration need a
   separate adapter and target decision. Raw pointers and `unsafe` source syntax
   are not introduced as a shortcut.
8. **MLIR evaluation trigger.** MLIR remains an evaluation option, not a current
   dependency. Evaluate it only when a concrete second workload and target need
   tensor-level transformations, and when measured benefit exceeds the cost of a
   new dependency, dialect/ABI surface, and evidence burden. The evaluation must
   first define the semantic boundary, unsupported behavior, conversion rules,
   and acceptance evidence.

## Design walkthroughs

| Workload | Remains fixed | Additional decision needed | Not claimed now |
|---|---|---|---|
| Financial service on a CPU | Wolio scalar semantics, `Decimal` policy inputs, ledger/transaction enforcers, checked IR, interpreter/native parity, and capability/evidence gates | Application/database adapters select currency, concurrency, quotas, and deployment policy | Tensor/GPU compilation and kernel support |
| Userspace service processing large buffers | Typed finite streams, ordering/first-fault rules, value semantics, and checked backend boundary | A target-specific buffer adapter must define ownership, lifetime, borrowing/copying, quotas, cleanup, and measured lowering strategy | One physical buffer layout, zero-copy guarantee, hard real-time latency, or bare-metal support |
| Future external tensor/GPU computation | Existing scalar program semantics, explicit effects, snapshot/evidence model, and adapter boundary | New tensor representation, numeric conversions, device ownership/lifetime, synchronization, target capabilities, determinism, and workload-specific acceptance | Tensor meaning in the current scalar IR, implicit WIT GPU access, or an automatic MLIR dependency |

## Consequences and compatibility

This amendment clarifies architecture and claims. It does not add syntax, a
language/protocol/runtime version, Float, Tensor, autodiff, GPU backend, MLIR
dependency, plugin registry, raw pointer, or unsafe escape hatch. Existing V1–V3
financial semantics and WASI/WIT task IDs remain; affected IR, codegen, runtime,
WASI, collection, and stream contracts must use these boundaries. Owner policy
still chooses concrete targets, adapters, quotas, and financial rules for a
workload.

## Authority

This ADR bounds the active interpretation of [ADR-010](ADR-010-vibe-native-zero-inspection-architecture.md)
and is reflected in `EXTENSION_BOUNDARIES`, `SEMANTIC_MODEL`, the three
implementation specifications, delivery/acceptance rules, and the affected task
contracts. It does not replace their detailed syntax or execution contracts.
