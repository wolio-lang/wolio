# V3 task summary — T301–T320

Non-normative navigation overview. Each linked task is its sole task contract;
live status is only in `.execution/task-status.md`. See
[BASELINE-V3.md](../BASELINE-V3.md) and [task-index.md](task-index.md).
Existing filenames remain stable under the ADR-010 Session 3 amendment.

### M12 — V2 Bug-Fix, Memory & Performance Gate (entry: V2 completion and owner V3 gate acceptance)

| ID | Task file | Depends on | Acceptance |
|---|---|---|---|
| T301 | [T301-v2-defect-triage-regressions.md](T301-v2-defect-triage-regressions.md) | T216 | V3-REGRESSION (V2 `BUG-*` suite & fixes) |
| T302 | [T302-cow-refcount-collections.md](T302-cow-refcount-collections.md) | T301 | V3-REGRESSION (CoW `List`/`Map` & zero leaks) |
| T303 | [T303-v3-version-isolation-lsp-profiling.md](T303-v3-version-isolation-lsp-profiling.md) | T302 | V3-REGRESSION; all M12 |

### M13 — Industrial Standard Library (`std::*`) & Opaque `Secret<T>` (entry: M12)

| ID | Task file | Depends on | Acceptance |
|---|---|---|---|
| T304 | [T304-std-string-math-modules.md](T304-std-string-math-modules.md) | T303 | V3-STD (`std::string`, `std::math`) |
| T305 | [T305-std-collections-json-modules.md](T305-std-collections-json-modules.md) | T304 | V3-STD (`std::collections`, `std::json`) |
| T306 | [T306-opaque-secret-validation-provenance.md](T306-opaque-secret-validation-provenance.md) | T305 | V3-SECRET (`WOLIO-SECURITY-001`) |
| T307 | [T307-std-crypto-module.md](T307-std-crypto-module.md) | T306 | V3-STD, V3-SECRET (`std::crypto`); all M13 |

### M14 — Capability I/O, Schema Sandboxes, Transactions, WASI & Actors (entry: M13)

| ID | Task file | Depends on | Acceptance |
|---|---|---|---|
| T308 | [T308-capability-gated-time-fs-net.md](T308-capability-gated-time-fs-net.md) | T307 | V3-IO (`std::time`, `std::fs`, `std::net`, `[capabilities]`) |
| T309 | [T309-hermetic-test-with-mock-sandbox.md](T309-hermetic-test-with-mock-sandbox.md) | T308 | V3-IO (schema-driven tests and ephemeral sandbox; legacy filename) |
| T310 | [T310-linear-resource-modifies-old-snapshots.md](T310-linear-resource-modifies-old-snapshots.md) | T309 | V3-TX (`resource` acquisition, `modifies`, `old(...)`, `WOLIO-RESOURCE-001`) |
| T311 | [T311-atomic-transaction-rollback.md](T311-atomic-transaction-rollback.md) | T310 | V3-TX (`transaction` rollback) |
| T316 | [T316-foreign-declarations-manifest-validation.md](T316-foreign-declarations-manifest-validation.md) | T311 | V3-FFI (WIT imports, WOLIO-WASI-001) |
| T317 | [T317-foreign-type-check-fixed-width-integers.md](T317-foreign-type-check-fixed-width-integers.md) | T316 | V3-FFI, V3-DATA (WIT ownership, WOLIO-WASI-002, UInt8..Int32) |
| T318 | [T318-foreign-contract-boundary-marshalling.md](T318-foreign-contract-boundary-marshalling.md) | T317 | V3-FFI (WASI sandbox and Canonical ABI) |
| T319 | [T319-foreign-llvm-lowering-with-mock.md](T319-foreign-llvm-lowering-with-mock.md) | T318 | V3-FFI, NATIVE (WASI LLVM/runtime parity; legacy filename) |
| T320 | [T320-actor-runtime-supervision.md](T320-actor-runtime-supervision.md) | T319 | V3-ACTOR, NATIVE; all M14 |

### M15 — Contract Property Fuzzing, Agent Protocol v3 & Industrial Release (entry: M14)

| ID | Task file | Depends on | Acceptance |
|---|---|---|---|
| T312 | [T312-property-fuzz-shrinking-verifier.md](T312-property-fuzz-shrinking-verifier.md) | T320 | V3-FUZZ (`property`, `wolio verify --fuzz`, `WOLIO-FUZZ-001`) |
| T313 | [T313-agent-protocol-v3-mutations.md](T313-agent-protocol-v3-mutations.md) | T312 | V3-FUZZ, AGENT (`protocol_version: 3`) |
| T314 | [T314-v3-ir-llvm-formatter-lsp-parity.md](T314-v3-ir-llvm-formatter-lsp-parity.md) | T313 | V3-RELEASE, NATIVE, TOOL |
| T315 | [T315-v3-industrial-benchmark-release.md](T315-v3-industrial-benchmark-release.md) | T314 | V3-RELEASE, BENCH (W01–W16); all M15 |
