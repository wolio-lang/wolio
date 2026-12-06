`.blueprint/06-project-management/POST_V1_PLAN.md`
# Post-V1 product roadmap (V2 and V3 baselines)

The earlier exploratory work packages (`E01`–`E10`) are now structured into two
concrete, non-colliding release blueprints: [BASELINE-V2.md](../BASELINE-V2.md)
(`[language] version = "2"`) and [BASELINE-V3.md](../BASELINE-V3.md)
(`[language] version = "3"`).

## Mapping of historical E01–E10 packages to V2 and V3

| Former ID | Capability | Assigned Version & Milestone | Normative Specification & Tasks |
|---|---|---|---|
| — | V1 Bug-Fix & Regression Hardening Gate | **V2** `M08` (`T201`–`T203`) | [BASELINE-V2.md](../BASELINE-V2.md), [V2-TASKS.md](../04-tasks/V2-TASKS.md) |
| `E10` (core subset) | Functional Stream Combinators (`map`, `filter`, `fold`, `chunk`, `paginate`, `zip`, `take`, `flat_map`), `NonEmptyList<T>`, `List<T>`, `Map<K,V>`, `Set<T>`, `Decimal`, `UInt`, `Bytes`, `format(...)` | **V2** `M09` (`T204`–`T208`) | [CORE_V2.md](../02-specifications/language/CORE_V2.md), [V2-TASKS.md](../04-tasks/V2-TASKS.md) |
| `E06` | Reusable pure `predicate`s (in nominal refinements & stream filters), `[architecture]` allow/deny rules (`WOLIO-ARCH-001`), multi-module Agent Protocol v2 | **V2** `M10` (`T209`–`T212`) | [CORE_V2.md](../02-specifications/language/CORE_V2.md), [V2-TASKS.md](../04-tasks/V2-TASKS.md) |
| — | V2 Native LLVM parity (SIMD-vectorized streams), V2 Formatter/LSP & 24-task Algorithmic Benchmark | **V2** `M11` (`T213`–`T216`) | [BASELINE-V2.md](../BASELINE-V2.md), [V2-TASKS.md](../04-tasks/V2-TASKS.md) |
| — | V2 Bug-Fix, Copy-on-Write Memory & Performance Gate | **V3** `M12` (`T301`–`T303`) | [BASELINE-V3.md](../BASELINE-V3.md), [V3-TASKS.md](../04-tasks/V3-TASKS.md) |
| `E05` | Industrial Standard Library (`std::*`), opaque `Secret<T>` (`WOLIO-SECURITY-001`), Nominal Refinement provenance | **V3** `M13` (`T304`–`T307`) | [CORE_V3.md](../02-specifications/language/CORE_V3.md), [V3-TASKS.md](../04-tasks/V3-TASKS.md) |
| `E01`, `E02`, `E03`, `E08` | Capability-gated external I/O, Stage 1 Schema Fuzzing & Stage 2 Ephemeral Container Sandboxes (`WOLIO-EFFECT-002`, `WOLIO-ANALYZER-006`), linear `resource` & `transaction` rollback (`WOLIO-RESOURCE-001`), Sandboxed WASI Component Model FFI (`wit`, `WOLIO-WASI-001`/`002`), fixed-width integers, Process-Isolated Actors & Supervision Trees (`actor`, `supervise`, `WOLIO-ACTOR-001`) | **V3** `M14` (`T308`–`T311`, `T316`–`T320`) | [CORE_V3.md](../02-specifications/language/CORE_V3.md), [V3-TASKS.md](../04-tasks/V3-TASKS.md) |
| `E07` | Adversarial Dual-Agent property fuzzing (`property`, `wolio verify --fuzz`, `WOLIO-FUZZ-001`), Agent Protocol v3 & Full Industrial Benchmark | **V3** `M15` (`T312`–`T315`) | [CORE_V3.md](../02-specifications/language/CORE_V3.md), [V3-TASKS.md](../04-tasks/V3-TASKS.md) |

| `E04`, `E09` | Distributed cross-node actor clustering & remote multi-tenant agent server | Deferred Post-V3 research | Requires separate Post-V3 ADR after `M15` |
| `E03` (shared-memory), `E10` (excluded) | Shared-memory concurrency, `async`/`await`, threads, locks/mutexes, unbounded `while (true)` loops, manual `bound`/`invariant` loop syntax, manual `with_mock` tables, IEEE-754 binary floats in business logic, inheritance, open trait hierarchies, macros | Permanently rejected | Violates deterministic AI anti-workaround guarantees ([ADR-009](../01-architecture/decisions/ADR-009-unconventional-paradigm-unification.md), [ADR-010](../01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md), Zero-Unsafe Policy) |

## Revision 3.0 candidate migration

[REVISION-3-MIGRATION](REVISION-3-MIGRATION.md) preserves all V2/V3 task IDs and
version gates. The historical rejected-package row above is scoped to the named
V1–V3 constructs, not a permanent ban on separately designed future non-monetary
numerics or target work under ADR-013. Generic abstraction, effectful batches,
service lifetime, crypto codec/custody and native OS/tensor/GPU/bare-metal/driver/
kernel need explicit workload, representation/ABI/ownership/verification decision
and new work units before claiming support. No ordinary library or unsafe source
shortcut supplies a missing primitive. EXTENSION_BOUNDARIES owns reopen criteria.
