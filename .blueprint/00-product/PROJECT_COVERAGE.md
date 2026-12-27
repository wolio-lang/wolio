`.blueprint/00-product/PROJECT_COVERAGE.md`
# Whole-project coverage across V1, V2, and V3

Every capability of the Wolio language and AI construction system is assigned to
exactly one non-colliding release baseline (`V1`, `V2`, or `V3`).

The product priority is banking and fintech. Under
[ADR-015](../01-architecture/decisions/ADR-015-business-authority-and-machine-trust.md),
the product acceptance workflow excludes human review of generated source, diffs,
or implementation code (humans decide business policy, risk, and authorization only),
while release assurance remains limited to named obligations and recorded evidence.
Services above an OS are a future systems direction; kernel, driver, and bare-metal
targets are not claimed. Applications using AI services are separate from future
tensor/GPU compilation, which is outside V1–V3.

| Capability Area | Version & Milestone | Normative Authority | Acceptance Family / Gate |
|---|---|---|---|
| UTF-8 source, V1 grammar (incl. nominal `where` refinements), reserved V1/V2/V3 keywords, AST, JSON diagnostics, `init`/`check` | **V1** `M01` (`T001`–`T004`) | [CORE_V1.md](../02-specifications/language/CORE_V1.md), [INTERFACE_CONTRACTS.md](../02-specifications/INTERFACE_CONTRACTS.md) | `FRONT` |
| Modules, resolution, anti-orphan module boundary (`WOLIO-MODULE-001`), public visibility, cycle rejection, nominal/refinement/record/enum types | **V1** `M02` (`T020`–`T021`) | [CORE_V1.md](../02-specifications/language/CORE_V1.md) | `SEM` |
| `Result`/`Option`, exhaustive `match`, `Result`-handling obligation, checked 64-bit `Int`, interpreter `run` | **V1** `M02` (`T022`, `T024`) | [CORE_V1.md](../02-specifications/language/CORE_V1.md) | `SEM`, `RUN` |
| Deterministic `sym_` IDs, reproducible semantic graph, snapshot & provenance model | **V1** `M02` (`T023`) | [SEMANTIC_MODEL.md](../02-specifications/SEMANTIC_MODEL.md) | `ID` |
| First-Class Nominal Refinement boundaries (`PositiveInt`, `NonNegativeInt`, `NonEmptyString`, `SanitizedString`, `try_from`), optional `requires`/`ensures` via Adversarial Property Fuzzing, static `errors`/`effects`/`dependencies` sets | **V1** `M03` (`T030`–`T031`) | [CONTRACT_DESIGN.md](../02-specifications/CONTRACT_DESIGN.md) | `CONTRACT`, `EFFECT` |
| `test`/`verify` runner, Dual-Agent Property Fuzzing, snapshot-bound evidence, `inspect`/`impact`, compatibility classifier, 3 trial examples & pilot | **V1** `M03` (`T032`–`T034`) | [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md), [DELIVERY_PLAN.md](../06-project-management/DELIVERY_PLAN.md) | `EVID`, `QUERY`, `TRIAL` |
| Local JSONL agent protocol, typed AST plans/diffs, Macro-Capability envelopes & risk-tier approvals (`AUTO`/`POST_REVIEW`/`HUMAN_REQUIRED`), CAS/journal recovery | **V1** `M04` (`T040`–`T043`) | [LOCAL_PROTOCOL_V1.md](../02-specifications/protocol/LOCAL_PROTOCOL_V1.md), [MUTATION_SCHEMA_V1.md](../02-specifications/protocol/MUTATION_SCHEMA_V1.md), [APPROVAL_MATRIX_V1.md](../02-specifications/protocol/APPROVAL_MATRIX_V1.md) | `AGENT` |
| Anti-workaround analyzer (`WOLIO-ANALYZER-001`..`005`), Mechanical Auto-Pruning, schema-versioned Context Spine root/detail generator, MCTS state rollback repair, `finalize`, owner review disposition | **V1** `M04` (`T044`) | [DIAGNOSTIC_SPEC.md](../02-specifications/verification/DIAGNOSTIC_SPEC.md) | `AGENT`, `ANALYZER` |
| Typed SSA-like IR, `VerifiedWolioIr` verifier, pinned LLVM lowering, C/runtime ABI, `build` parity | **V1** `M05` (`T050`–`T053`) | [DELIVERY_POLICY.md](../03-implementation/DELIVERY_POLICY.md) | `NATIVE` |
| Contract-and-protocol benchmark (10 tasks across Wolio core, Wolio domain-contract, Go, Rust, and TS evaluating requirements, decisions, repair safety, and agent workflow) | **V1** `M06` (`T060`–`T063`) | [DELIVERY_PLAN.md](../06-project-management/DELIVERY_PLAN.md) | `BENCH` |
| Git package resolution, `wolio.lock`, SHA-256 content-addressed cache, `--locked --offline`, `fmt`, `lsp`, Linux x86_64 archive | **V1** `M07` (`T070`–`T074`) | [PACKAGE_MANAGER_SPEC.md](../02-specifications/package-manager/PACKAGE_MANAGER_SPEC.md), [DELIVERY_POLICY.md](../03-implementation/DELIVERY_POLICY.md) | `PKG`, `TOOL` |
| Optional formal-assurance lane: canonical `CheckedWolioIr`/`ObligationGraph` (`obl_`)/`SPO` (`wolio.spo.v1`) admission, independent verifier & TCB manifest, bounded model checking, deductive proof replay, per-artifact translation validation (`crates/wolio-assurance`) | **V1** `M07-F` (`T075`–`T079`, optional) | [ADR-019](../01-architecture/decisions/ADR-019-checked-ir-proof-architecture.md), [ASSURANCE_MODEL.md](../02-specifications/verification/ASSURANCE_MODEL.md), [SEMANTIC_OBLIGATION_MODEL.md](../02-specifications/SEMANTIC_OBLIGATION_MODEL.md), [LANGUAGE_ASSURANCE_MODEL.md](../02-specifications/LANGUAGE_ASSURANCE_MODEL.md), [CHECKED_IR_PROOF_ARCHITECTURE.md](../02-specifications/verification/CHECKED_IR_PROOF_ARCHITECTURE.md) | `ASSURANCE`, `NATIVE` (optional; gates only obligations naming that method) |
| **V1 Bug-Fix & Regression Gate** (fix all V1 compiler/protocol/benchmark defects with `BUG-*` conformance fixtures) | **V2** `M08` (`T201`–`T203`) | [BASELINE-V2.md](../BASELINE-V2.md), [DELIVERY_POLICY.md](../03-implementation/DELIVERY_POLICY.md) | `V2-REGRESSION` |
| Functional Stream Combinators (`map`, `filter`, `fold`, `chunk`, `paginate`, `zip`, `take`, `flat_map`) with pure `fn` lambdas & termination-by-construction; lowering preserves declared semantics, `NonEmptyList<T>`, turbofish `List<T>`, `Map<K,V>` & `Set<T>`, exact `Decimal` with `RoundingMode`, checked bitwise ops, `UInt`, `Bytes`, `format(...)` | **V2** `M09` (`T204`–`T208`) | [CORE_V2.md](../02-specifications/language/CORE_V2.md), [ADR-010](../01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md), [ADR-013](../01-architecture/decisions/ADR-013-systems-ai-extension-boundaries.md) | `V2-STREAM`, `V2-DATA` |
| Reusable pure `predicate` declarations (callable in nominal refinements & stream filters), `[architecture]` module allow/deny rules (`WOLIO-ARCH-001`), multi-module Agent Protocol v2 (`create_module`, `add_import`) | **V2** `M10` (`T209`–`T212`) | [CORE_V2.md](../02-specifications/language/CORE_V2.md), [BASELINE-V2.md](../BASELINE-V2.md) | `V2-PRED`, `V2-ARCH`, `V2-AGENT` |
| V2 native backend lowering (textual `.ll`, checked stream regions; optional fusion/SIMD only with preservation evidence), formatter/LSP support for streams/collections/predicates, 24-task algorithmic/policy benchmark (1,200 runs) | **V2** `M11` (`T213`–`T216`) | [BASELINE-V2.md](../BASELINE-V2.md) | `V2-NATIVE`, `V2-BENCH` |
| **V2 Bug-Fix, Memory & Performance Gate** (CoW `List`/`Map` optimization, large-workspace LSP/formatter hardening) | **V3** `M12` (`T301`–`T303`) | [BASELINE-V3.md](../BASELINE-V3.md) | `V3-REGRESSION` |
| Industrial standard library (`std::string`, `std::collections`, `std::math`, `std::json`, `std::crypto`) & opaque `Secret<T>` (`WOLIO-SECURITY-001`) | **V3** `M13` (`T304`–`T307`) | [CORE_V3.md](../02-specifications/language/CORE_V3.md) | `V3-STD`, `V3-SECRET` |
| Capability-gated external I/O (`std::time`, `std::fs`, `std::net`), Stage 1 Schema-Driven Fuzzing & Stage 2 Ephemeral Container Live Sandboxes (`WOLIO-EFFECT-002`, `WOLIO-ANALYZER-006`), linear `resource` & `transaction` rollback (`WOLIO-RESOURCE-001`), Sandboxed WASI Component Model FFI (`wit`, `[capabilities.wasi]`, `WOLIO-WASI-001`/`002`, `Wasi::Call`), fixed-width integers (`UInt8`..`Int32`), Process-Isolated Actor Model & Supervision Trees (`actor`, `spawn`, `send`, `ask`, `supervise`, `WOLIO-ACTOR-001`) | **V3** `M14` (`T308`–`T311`, `T316`–`T320`) | [CORE_V3.md](../02-specifications/language/CORE_V3.md), [ADR-010](../01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md) | `V3-IO`, `V3-TX`, `V3-FFI`, `V3-ACTOR` |
| Adversarial property fuzzing (`property`, `wolio verify --fuzz`, `WOLIO-FUZZ-001`), Agent Protocol v3, full W01–W16 industrial evaluation & release | **V3** `M15` (`T312`–`T315`) | [CORE_V3.md](../02-specifications/language/CORE_V3.md), [BASELINE-V3.md](../BASELINE-V3.md) | `V3-FUZZ`, `V3-RELEASE` |
| Unsafe code blocks (`unsafe`), raw pointers, manual memory management, in-source compiler suppression directives, unbounded `while (true)` loops, manual `bound`/`invariant` loop syntax, manual `with_mock` tables, IEEE-754 binary floats in V1–V3 monetary paths, implicit null/truthiness, inheritance, open trait hierarchies, shared-memory concurrency, async/await, locks/mutexes, macros, raw text/regex agent patches | **Excluded from V1–V3** | [BASELINE-V1.md](../BASELINE-V1.md), [CORE_V1.md](../02-specifications/language/CORE_V1.md), [CORE_V2.md](../02-specifications/language/CORE_V2.md), [CORE_V3.md](../02-specifications/language/CORE_V3.md), [ADR-010](../01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md), [ADR-011](../01-architecture/decisions/ADR-011-product-scope-and-assurance-boundaries.md) | Current language boundary; future numerical or systems extensions require an explicit target and semantic decision |

## Completion definitions

- **M03 Trial:** Frontend + executable core + nominal refinement boundaries & adversarial fuzzing + runnable examples + 6-task pilot evidence; no dependency on LLVM or agent automation.
- **V1 Complete:** All core `M01`–`M07` (`T001`–`T074`) accepted; optional formal-assurance lane `M07-F` (`T075`–`T079`) gates only releases/obligations whose policy explicitly names a formal method.
- **V2 Complete:** All `M08`–`M11` (`T201`–`T216`) accepted after V1 bug-fix gate.
- **V3 Complete:** All `M12`–`M15` (`T301`–`T320`) accepted after V2 bug-fix gate.

## Revision 3.0 candidate workflow coverage

| Capability | Version / owner | Authority / family |
|---|---|---|
| Minimum isolated generated execution, no ambient authority | V1 M02 T025 before T024; inherited by tests/native/MCTS | EXECUTION_TRUST_V1 / EXECUTION |
| Local protected policy/descriptor input, bounded requirements and decisions | V1 M03 T035/T036 before T032 | ASSURANCE_INPUTS_V1, CONTRACT_DESIGN, SEMANTIC_MODEL / ASSURANCE-INPUT, ASSURANCE |
| Protected adoption/delegation/review and business dialogue | V1 M04 T046/T047 | APPROVAL_MATRIX, ASSURANCE_PROTOCOL_V4 / AUTHORITY, DIALOGUE |

M03's workflow uses provisioned local authority, not interactive M04 dialogue or
Git M07 integrity. V2 adds exact unitless numeric mechanisms; V3 adds declared
adapter/runtime mechanisms. Full payment policy/ledger/concurrency/recovery,
crypto chain and provider-specific service integration are not automatically
covered by those mechanics. Migration/deferral owners are in
[REVISION-3-MIGRATION](../06-project-management/REVISION-3-MIGRATION.md).
No capability claim is inferred solely from metadata, schema validity or a flag.
