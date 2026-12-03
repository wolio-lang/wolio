# Wolio V3 — WASI Components, Actors, Standard Library and Industrial Verification

**Status:** planned baseline, revision `1.6`, amended 2026-12-03; owner acceptance pending.
**Entry:** Complete V2 plus the V2 defect/performance gate M12.

V1 establishes nominal refinements and optional adversarial contracts; V2 adds
finite functional streams. V3 adds sandboxed WIT interop and isolated actor
services without host pointers, shared mutable memory or async/await syntax.

## Delivery profiles

| Milestone | Work units | Scope | Required evidence |
|---|---|---|---|
| M12 | T301–T303 | V2 defect regressions, CoW collections, language isolation and LSP performance | Zero open P0/P1, memory/CoW and regression results |
| M13 | T304–T307 | Pure std modules, Secret redaction, refinement validation provenance, crypto | Standard-library conformance and secret/provenance rejection |
| M14 | T308–T311, T316–T320 | Capability I/O; schema unit tests and ephemeral integration; linear resources and atomic transactions; pinned WASI Component Model/WIT; fixed-width integers; actors and supervision | V3-IO/TX/FFI/DATA/ACTOR fixtures, trap/quota/error isolation, ownership, restart and native parity |
| M15 | T312–T315 | Independent Critic properties and deterministic shrinking; protocol v3; formatter/LSP/backend parity; industrial benchmark/release | Fuzz counterexamples, all V3 families and reproducible release evidence |

## Language and boundary rules

- Grammar version 3 activates the constructs in CORE_V3; versions 1 and 2 retain
  their revised behavior. The CORE_V1 reservation tables protect all builtin names.
- `wit` imports exact component/WIT digests under `[capabilities.wasi]`. All host
  imports default to deny. Traps/fuel/memory/decode failures return typed WitError;
  refined decoded values are checked in every mode. No host C-glue FFI exists.
- UInt8/UInt16/UInt32/Int8/Int16/Int32 use checked arithmetic and explicit conversions.
- Actors own isolated state and sequential bounded mailboxes. Typed send/ask/reply,
  supervised spawn, restart strategies, scope cleanup and quotas follow CORE_V3.
  Message cycles are allowed; user call recursion remains forbidden.
- `Secret<T>` stays opaque. Untrusted data requires checked refinement construction;
  an optional ensures clause cannot confer trusted provenance.
- `modifies` and linear ownership are static obligations. Transaction rollback on
  Err/fault is unconditional. Optional ensures/old snapshots run only in fuzz mode.
- Tests use `with schema(...)` or `with sandbox(...)`; handwritten with_mock is
  rejected. Live integration is allowed only inside configured ephemeral sandboxes.
- Only external capability escalation, breaking external public schema changes,
  or quota increases require HUMAN_REQUIRED; internal changes stay AUTO.

## Authority

- [ADR-010](01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md)
- [CORE_V3.md](02-specifications/language/CORE_V3.md)
- [IMPLEMENTATION_SPECIFICATION_V3.md](03-implementation/IMPLEMENTATION_SPECIFICATION_V3.md)
- [task-index.md](04-tasks/task-index.md), [V3-TASKS.md](04-tasks/V3-TASKS.md)

T320 completes M14 and blocks T312. Existing T316–T319 filenames remain stable;
their contracts now implement WASI instead of the superseded C-glue design.

## Session 5 reconciliation

The active diagnostic/evidence rules are
[DIAGNOSTIC_SPEC](02-specifications/verification/DIAGNOSTIC_SPEC.md) and
[EVIDENCE_MODEL](02-specifications/verification/EVIDENCE_MODEL.md). V1 T020 owns
MODULE-002 orphan logic; T044 owns SPINE-001 integrity, root-cause analyzer hints,
safe informational auto-prune and global regression integration. V2 inherits
these rules. V3 T309 owns authoritative schema adapters and real local sandbox
lifecycle; T312 adds full property fuzzing. Missing required evidence blocks the
gate. T309 owns schema-derived hermetic tests and ephemeral live sandboxes;
T316–T319 own the WASI/WIT component path; T320 owns actor runtime and
supervision. No owner acceptance or implementation execution is asserted.
