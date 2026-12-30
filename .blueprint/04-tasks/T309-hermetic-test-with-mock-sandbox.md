# T309: Implement schema-bound unit verification and ephemeral integration sandboxes

> **Active contract:** Schema-driven hermetic testing and ephemeral live sandboxes.
> The filename is retained as a navigation key; handwritten mocks are rejected.

| Field | Value |
|---|---|
| Milestone | `M14` |
| Priority | `P0` |
| Depends on | T308 |
| Blocks | T310 |
| Acceptance families | V3-IO |
| Bounded areas | `crates/wolio-ast`, `crates/wolio-parser`, `crates/wolio-semantic`, `crates/wolio-verify`, `crates/wolio-runtime` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T309.md` |

## Objective

Implement schema-bound unit verification and ephemeral integration sandboxes, following the Session 3 ADR-010 language amendment.
Existing task IDs and filenames remain stable for navigation; their former
C-glue/mock implementation instructions are replaced by this contract.

## Authority

- [CORE_V3.md](../02-specifications/language/CORE_V3.md)
- [CONTRACT_DESIGN.md](../02-specifications/CONTRACT_DESIGN.md)
- [INTERFACE_CONTRACTS.md](../02-specifications/INTERFACE_CONTRACTS.md)
- [IMPLEMENTATION_SPECIFICATION_V3.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V3.md)
- [DIAGNOSTIC_SPEC.md](../02-specifications/verification/DIAGNOSTIC_SPEC.md)
- [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md)
- [EXECUTION_CONTRACTS.md](EXECUTION_CONTRACTS.md)

## Self-contained implementation context and normative scope

- Parse `test name for Op [with schema("id") | with sandbox("profile")] block`
  into `TestEnv::{Schema, Sandbox}`; T312 reuses this on `property` declarations.
- `[schemas]` pins authoritative OpenAPI/JSON Schema/Protobuf/SQL DDL/WIT inputs.
  Unit adapters generate seeded schema-valid payloads and explicitly tagged invalid
  boundary cases. No agent-written handler body or arbitrary return table is allowed.
- `[sandbox]` profiles identify pinned container images, schema IDs, and local
  network/filesystem limits. `verify --integration` runs real ephemeral services
  with bounded startup/readiness/teardown and captures service/schema hashes.
- `test` and ordinary `verify` run the hermetic unit stage. Integration declarations
  remain `not_run` until `--integration`; required integration evidence blocks
  finalization. The integration flag adds integration tests, not a bypass of unit tests.
- Runtime dispatch uses schema adapters in unit mode and authorized real adapters
  in integration mode. Unconfigured or ambient host I/O fails `WOLIO-EFFECT-002`.
  Reject legacy `with_mock` with `WOLIO-ANALYZER-006`.
- Refinement checks run in both stages. Optional requires/ensures run only in
  adversarial fuzz mode; schema mocks never certify behavior of a live service.
- Persisted fixtures and replay inputs must bind schema ID/version, canonical
  encoding hash, and an explicit migration/replay rule. Stable field names alone
  do not authorize replay; unsupported or missing versions are `unknown`/blocked.
- T310 adds resource adapter acquisition and T318 adds real WASI component execution;
  this task owns test-environment isolation and lifecycle only.

Use the existing 14-crate dependency graph: diagnostics is a leaf; AST depends
on diagnostics; lexer/parser depend on AST/diagnostics; semantic owns resolver,
types, graph, contracts, effects, analyzer; runtime depends on AST/semantic/
diagnostics; verify consumes semantic/runtime; IR consumes semantic; codegen
consumes IR/runtime; agent consumes parser/semantic/verify. No LLVM dependency
outside codegen and no new crate cycle. Scope is limited to the listed areas;
other tasks consume these results instead of implementing a second model.

## Acceptance criteria

Positive and boundary:
- [ ] Same seed/schema produces the same unit cases offline.
- [ ] Integration runs a pinned local service, captures evidence, and cleans up on failure.
- [ ] Missing integration execution is recorded as not_run.

Rejection and failure:
- [ ] Hand-authored with_mock is rejected (WOLIO-ANALYZER-006).
- [ ] Unconfigured effects or sandbox escape fail WOLIO-EFFECT-002.
- [ ] Missing service/runtime/schema cannot yield pass evidence.

Completion:
- [ ] Common gates pass and conformance evidence is recorded in the report.
- [ ] Version 1/2 execution remains unchanged; V3 syntax uses the version gate.

## Verification

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

These are future implementation checks, not checks executed during blueprint
preparation. Record actual fixture inputs, exits, and failures under the report
contract; missing runtimes/services are blocked evidence, never a simulated pass.

## Dependencies and open items

Depends on: T308; blocks: T310. No owner baseline acceptance is implied.

## Session 4 verification contract

Implement EVIDENCE_MODEL schema closure/provenance and both lifecycle stages.
Unit response substitution is generated exclusively from pinned schemas, including
referenced OpenAPI/JSON Schema files and imported Protobuf descriptors. Unsupported
constraints/missing behavioral oracle are unknown/not_run, not permissive defaults.
Normal test inputs/assertions remain legal; fabricated external response handlers
or tables fail ANALYZER-006. Missing/conflicting manifest configuration exits 2.
Use a local Testcontainers/Docker harness for real HTTP and database fixtures;
require unique network/volumes, generated credentials/data, bounded readiness and
run deadlines, and finally cleanup on success/failure/timeout/cancellation. No
production endpoints or guest Docker control. Capture actual requests/assertions,
image/runtime/profile hashes, readiness and cleanup outcomes. Cleanup failure fails
the obligation; unavailable runtime/image yields not_run and blocks finalization.
Derive required stages from reachable external operations and policy, not selected
tests. Stage 1 failure blocks that obligation's Stage 2; pure code needs no sandbox.
Required fixtures: schema hash/reference drift; same-seed offline cases; invalid
case tagging; missing oracle/zero valid cases; handwritten override rejection;
real pinned HTTP/database round-trip; missing Docker; readiness timeout; assertion
failure with teardown; cleanup failure; omitted integration blocks finalization.
T312 adds property syntax/shrinking and consumes these adapters, not duplicate mocks.

Authority: [DIAGNOSTIC_SPEC](../02-specifications/verification/DIAGNOSTIC_SPEC.md) and
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md).

Session 2 assurance boundary: policy/oracle provenance is owner-controlled and
immutable for a candidate. Changing it, the schema closure, adapter, toolchain or
input invalidates affected evidence; the agent cannot rewrite expectations to make
a candidate pass. Schema validity is not business correctness.

## Revision 3.0 candidate integration

Extend T025 minimum host admission with pinned schema/OCI/generator, run-owned service lifecycle, readiness/teardown receipts and protected harness/oracle in schema-2 evidence. Missing runtime/image/service is not_run, no synthetic Stage-1 result becomes Stage-2 pass. Cleanup failure fail/ambiguity unknown; no production credentials. Valid schema does not prove business semantics.

Authority: [ADR-014](../01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md),
[CONTRACT_DESIGN](../02-specifications/CONTRACT_DESIGN.md),
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md),
[ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md).
These are required fixture designs, not executed evidence; status remains solely
in `.execution/task-status.md`.

## Revision 3.0 Session 7 sandbox, schema-migration, and cleanup boundary (`ADR-020` / `ADR-021`)

- **Prior boundary:** Stage 1 offline schema-driven unit fuzzing (`with schema(...)`), Stage 2 digest-pinned ephemeral container sandboxes (`with sandbox(...)`), `WOLIO-ANALYZER-006` / `WOLIO-EFFECT-002` enforcement, and persisted schema/version replay bindings.
- **New boundary:** Formalizes Plane 2/Plane 3 integration boundaries under `INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY` §2 (`Domains 9, 13, 14, 15, 20, 21`):
  1. **Quotas & cleanup (`Domains 20–21`):** Enforces positive `startup_timeout_ms`, `execution_timeout_ms`, and `teardown_timeout_ms` within the `T025` parent envelope using synthetic per-run credentials only; `finally` container/network/volume teardown backed by the `T025` recovery janitor marks cleanup failure strictly `fail` and ambiguous cleanup `unknown` (never `pass`).
  2. **Schema migration & persisted replay (`Domain 14`):** Validates `(schema_id, schema_version, canonical_encoding_hash, explicit_migration_rule)` independently of language/protocol/Spine/ABI versions; rejects field-name-only migration assumptions and executes historical replay strictly read-only without re-emitting live external effects.
  3. **Oracle & database isolation boundary (`Domain 13`, `S7-03`):** Structural OpenAPI/JSON Schema/Protobuf/SQL DDL validity never substitutes for an independent behavioral oracle (`O`) or declared concurrent database isolation (`Serializable`/row-lock or same-snapshot `CAS` tested in `T311`).
- **Owner:** `T309` (`crates/wolio-ast`, `crates/wolio-parser`, `crates/wolio-semantic`, `crates/wolio-verify`, `crates/wolio-runtime`) for two-stage test environments, ephemeral OCI lifecycle, and schema-closure/replay verification.
- **Excluded owner:** Does not own `T025` base OS process launcher, `T310`/`T311` resource/transaction semantics, `T312` `property` shrinking, `T032` global evidence engine, or production `G5` deployment credentials.
- **Dependency:** Depends on `T308`; blocks `T310` (unchanged).
- **Diagnostic/response:** Retains `WOLIO-ANALYZER-006`, `WOLIO-EFFECT-002`, configuration exit `2` on unpinned/invalid schema/sandbox entries, `not_run` on unavailable Docker/image, `fail` on cleanup error, and `unknown` on missing oracle/migration or ambiguous teardown.
- **Evidence:** Stage 1 (`hermetic_schema`) and Stage 2 (`ephemeral_integration`) provenance, image/schema-closure digests, readiness, and teardown receipts consumed by `T032`.
- **Acceptance impact:** Adds `S7-08`, `S7-10`, and `S7-13` read-only migration replay, synthetic-credential isolation, and ambiguous/failed teardown non-pass checks to `V3-IO`.
- **Prerequisites:** Accepted revision-3.0 baseline, `T308`, `T025` host admission, and local Docker/OCI runtime with digest-pinned images for Stage 2 execution.
- **Compatibility rule:** All five compatibility axes (language, protocol, Spine, ABI, persisted data) and closed schema-2 evidence envelopes remain independent and unchanged. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-021](../01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md), [INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY](../03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md).

## Revision 3.0 Session 9 Stage 1/2 `test_artifact` envelope v3 bindings, `G5-ADAPTER` readiness, and Signal-4 firewall (`ADR-020` / `ADR-023`)

- **Prior boundary:** Two-stage V3 test environments (`with schema(...)` offline Stage 1 and `with sandbox(...)` digest-pinned OCI Stage 2), `WOLIO-ANALYZER-006` / `WOLIO-EFFECT-002` enforcement, read-only persisted migration replay, and `T025`-backed teardown receipts bound into schema-2 evidence.
- **New boundary:** Produces the Stage 1 (`stage: "hermetic_schema"`) and Stage 2 (`stage: "ephemeral_integration"`) `test_artifact` and `adapter` bindings (`service_engine_image_ref`, `schema_closure_ref`, `persisted_migration_ref`, `readiness_receipt_ref`, `cleanup_receipt_ref`, `coverage.valid > 0`) for `wolio.evidence-envelope` (`schema_version: 3`, `EVIDENCE_AND_RELEASE_ACCEPTANCE` §§2, 5–7, `S9-02`–`S9-04`): gates `G3` (`generated_application_acceptance` for reachable V3 I/O), **`G5-ADAPTER` (`production_adapter_activation`)**, and **`G5-FINANCIAL` (`financial_deployment`)**; enforces Signal 4 of the six-signal non-sufficiency firewall (structural OpenAPI/JSON Schema/Protobuf/SQL DDL validation never substitutes for an independent behavioral oracle `O != A` or live Stage 2 constraint/isolation verification); and triggers `schema_or_migration_changed` / `adapter_or_guard_changed` invalidation on any schema/image/migration drift (`S9-06`).
- **Owner:** `T309` (`crates/wolio-ast`, `crates/wolio-parser`, `crates/wolio-semantic`, `crates/wolio-verify`, `crates/wolio-runtime`) for V3 Stage 1/Stage 2 harness execution, OCI lifecycle, and persisted replay validation.
- **Excluded owner:** Does not own `T032` global envelope normalization/aggregation, `T310`/`T311` linear resource/transaction semantics, `T312` `property` shrinking, concrete vendor production adapters, or external operator `G5` live cutover.
- **Dependency:** Depends on `T308`; blocks `T310` (unchanged).
- **Diagnostic/response:** `WOLIO-ANALYZER-006` on `with_mock`/handwritten response tables (`S9-06`); `WOLIO-EFFECT-002` on unsandboxed I/O; `WOLIO-ASSURANCE-001` (`stage_not_run`, `oracle_missing`, `evidence_stale`) when Stage 2 or Docker is skipped/absent (`S9-07`) or replay/cleanup is ambiguous (`S9-10`).
- **Evidence:** Stage 1 and Stage 2 `test_artifact` payloads (`readiness_receipt_ref`, `cleanup_receipt_ref`, `trace_refs`), pinned OCI/schema/migration `Ref`s, and `toolchain.schema_generator` digests consumed by `T032`.
- **Acceptance impact:** Adds `S9-06` (changed OCI image/schema/migration or `with_mock` invalidates/fails gate), `S9-07` (skipped Stage 2, `valid == 0`, or missing Docker stays `not_run`/`unknown` and blocks `G3`/`G5`), `S9-10` (failed/ambiguous container teardown -> `fail`/`unknown`; unversioned replay denied), and `S9-11` (concurrent Stage 2 database harness) to `V3-IO`.
- **Prerequisites:** Accepted revision-3.0 baseline, `T308`, `T025` host admission, and local Docker/OCI runtime with digest-pinned service images for Stage 2.
- **Compatibility rule:** Supports both `evidence: 2` and coordinated `evidence: 3` envelopes while keeping all five compatibility axes independent. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md), [EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T309` (`crates/wolio-ast`, `crates/wolio-parser`, `crates/wolio-semantic`, `crates/wolio-verify`, `crates/wolio-runtime`; legacy filename retained per `ADR-010`).
- **Excluded owner:** Capability I/O primitives (`T308`), linear `resource`/`transaction` (`T310`–`T311`), Critic `property` shrinker (`T312`), core evidence aggregation (`T032`), and concrete vendor production databases (`G5`).
- **Semantic scope:** Two-stage hermetic verification (`Stage 1` offline schema-driven fuzzing `with schema(...)` over pinned OpenAPI/JSON Schema/Protobuf/SQL DDL/WIT closures; `Stage 2` ephemeral digest-pinned Docker/OCI container sandboxes `with sandbox(...)` with `finally` teardown and persisted schema-migration read-only replay), abolishing `with_mock`.
- **Diagnostic/response:** Owns `WOLIO-EFFECT-002` (unsandboxed test I/O) and `WOLIO-ANALYZER-006` (`with_mock`/handwritten mock rejection); config exit `2` on unpinned schemas/images; `WOLIO-ASSURANCE-001` (`stage_not_run`) when Stage 2 or Docker is absent.
- **Evidence:** Stage 1 schema-closure/seed/count envelopes and Stage 2 image-digest/readiness/teardown/`cleanup_receipt_ref` envelopes (`V3-IO`, `S7-06`/`08`/`10`/`13`, `S9-06`/`07`/`10`/`11`) in `.execution/reports/T309.md`.
- **Positive acceptance:** Stage 1 synthesizes deterministic valid/boundary/invalid payloads offline; Stage 2 boots digest-pinned DB/HTTP containers, executes assertions + read-only migration replay, and tears down cleanly (`cleanup == "pass"`).
- **Negative acceptance:** Handwritten `with_mock` (`WOLIO-ANALYZER-006`), unsandboxed I/O (`WOLIO-EFFECT-002`), floating image tags, changed DDL/OCI images (`S9-06`), missing Docker (`not_run`, never pass, `S9-07`), or failed/ambiguous teardown (`S9-10`) fails or blocks.
- **Limitations:** Verification harness only—schema validity is never a behavioral business oracle (`S3-11`), live container timing is non-bitwise-deterministic, and Stage 2 sandboxes never grant `G5` production cutover.
- **External prerequisites:** Accepted Revision 3.0 baseline, `T308`, `T025` isolation, and local Docker/OCI daemon with digest-pinned test container images (record blocker if absent).
- **Dependency:** Depends on: `T308`; blocks: `T310`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
