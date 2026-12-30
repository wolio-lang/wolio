`.blueprint/04-tasks/T032-test-runner-evidence-verify.md`
# T032: Implement test discovery, runner, evidence model and `verify` CLI

| Field | Value |
|---|---|
| Milestone | `M03` |
| Priority | `P0` |
| Depends on | T036 |
| Blocks | T033 |
| Acceptance families | EVID |
| Bounded areas | verification (`crates/wolio-verify`), CLI (`crates/wolio-cli`) |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T032.md` |

## Objective
Discover and execute Wolio `test` declarations deterministically with contract
refinement checks enabled, aggregate obligation evidence bound to the snapshot, and expose
`wolio test` and `wolio verify`.

## Authority
- Normative: [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md), [CORE_V1.md](../02-specifications/language/CORE_V1.md), [CONTRACT_DESIGN.md](../02-specifications/CONTRACT_DESIGN.md), [INTERFACE_CONTRACTS.md](../02-specifications/INTERFACE_CONTRACTS.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `EVID`, [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V1.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)

## Scope
In scope:
- Inclusion of `tests/**/*.wol` and in-module `test <name> for <op> { ... }`
  declarations in `test` and `verify` modes.
- Deterministic test execution order, per-test captured console output, and
  guard/fault reporting.
- Obligation evidence records (`static`, `runtime_guard`, `test`, `property_fuzz`, `review`;
  `pass`, `fail`, `not_run`, `unknown`) bound to snapshot/declaration hashes.
- `wolio test` and `wolio verify` CLI commands in human and `--json` modes.
- Automated scalar boundary and property fuzzing mode (`wolio verify --fuzz`) to
  proactively defeat AI test-overfitting and hardcoded shortcuts on scalar operations.

Out of scope (owner):
- `inspect` and `impact` CLI commands and compatibility comparison (T033).
- M04 analyzer policy checks, review disposition ledger and `finalize` (T044).

## Normative requirements
- Test blocks must type-check as `Bool` and resolve their target operation;
  `true` passes, `false` or any runtime/contract fault fails. Source tests
  cannot catch or suppress contract violations (CORE_V1, INTERFACE_CONTRACTS).
- `test` executes in deterministic module/name order with isolated captured
  `console::print` output (CORE_V1, INTERFACE_CONTRACTS).
- Each obligation records `id`, `symbol`, `clause`, `source_hash`,
  `tool_version`, `method` (`static`, `runtime_guard`, `test`, `property_fuzz`, `review`),
  `status` (`pass`, `fail`, `not_run`, `unknown`) and related diagnostic/test
  IDs (EVIDENCE_MODEL).
- An installed runtime guard is reported with method `runtime_guard`, never as
  universal static proof; test success applies only to recorded test inputs;
  unsupported checks remain `not_run` (EVIDENCE_MODEL).
- Required records identify obligation scope, enforcer, normalized snapshot,
  dependency closure, policy/oracle, toolchain, adapter, and inputs. Optional
  clauses remain `property_fuzz`; a required production invariant without an
  enforcer is `unknown` and blocks its gate.
- `verify` runs `check`, `test` and M03 evidence gates (including required tests
  for operations and reachable declared error/boundary paths), binding evidence
  to exact source, manifest, lockfile, compiler and policy hashes. Any changed
  input or delete/recreate incarnation invalidates prior evidence
  (CONTRACT_DESIGN, SEMANTIC_MODEL, EVIDENCE_MODEL).
- `wolio verify --fuzz` exercises operations against scalar and nominal-refinement
  boundary values (`Int::MIN`, `Int::MAX`, `-1`, `0`, `1`, refinement thresholds,
  inequality bounds) and seeded deterministic PRNG fuzz samples satisfying
  parameter refinement types and optional `requires`, verifying optional `ensures`
  and Critic-synthesized adversarial properties; falsifications fail with
  `WOLIO-VERIFY-002` (or `WOLIO-CONTRACT-003`) (ADR-010, CONTRACT_DESIGN, DIAGNOSTIC_SPEC).

## Acceptance criteria
Positive and boundary:
- [ ] `wolio test` and `wolio verify` execute tests in deterministic module/name order
- [ ] Evidence distinguishes `static`, `runtime_guard`, `test` and `review` methods and `pass`/`fail`/`not_run`/`unknown` statuses
- [ ] Evidence is bound to `(symbol, declaration_hash, snapshot_hash)` and tool version
- [ ] Required records include enforcer, policy/oracle provenance, dependency closure, toolchain/adapter and input identities
- [ ] `wolio verify --fuzz` passes for correct contract-bounded scalar operations

Rejection and failure:
- [ ] Any source, manifest, lockfile or policy edit — or delete/recreate at the same semantic key — invalidates old evidence
- [ ] Missing required boundary or reachable declared-error test coverage fails `verify`
- [ ] False test results and runtime or contract faults inside tests fail with exit code 1 and structured diagnostics
- [ ] Under `wolio verify --fuzz`, an operation violating `ensures` on boundary/fuzz inputs fails with `WOLIO-VERIFY-002`
- [ ] Oracle/policy weakening cannot produce a pass; changed source/schema/toolchain/adapter/input invalidates affected evidence
- [ ] A fuzz pass cannot satisfy an obligation whose production invariant lacks a production enforcer

Completion:
- [ ] Common gates in EXECUTION_CONTRACTS pass
- [ ] No semantics beyond the cited authority; no unrelated changes
- [ ] Report written under the EXECUTION_CONTRACTS report contract

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo run -p wolio-cli -- test --project <evid-fixture-project> --json
cargo run -p wolio-cli -- verify --project <evid-fixture-project> --json
```
Evidence: `.execution/reports/T032.md` with the EVID fixture list.

## Dependencies and open items
- Depends on: T036; blocks: T033.
- Open: none.

## Session 4 verification contract

Implement EVIDENCE_MODEL aggregation with pass/fail/not_run/unknown preserved.
Record source/provenance hashes and required-obligation coverage; never count
missing oracle or zero valid samples as passing fuzz evidence. Provide old/new
reverse-closure invalidation and original-code root_cause regression records for
T044 to consume; unsupported V3 schema/container stages are not_run, not simulated.
Verify a changed producer invalidates downstream evidence, and unrelated exact
cached obligations are reusable only with recorded unchanged dependencies.

Authority: [DIAGNOSTIC_SPEC](../02-specifications/verification/DIAGNOSTIC_SPEC.md) and
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md).

## Revision 3.0 candidate integration

Consume T036 required sets and T025 trusted invocation receipts. Own evidence schema-2 normalization, child coverage, aggregation, invalidation and exact-closure reuse in EVIDENCE_MODEL. Bound decision/default/contract/schema/enforcer/producer/epoch drift invalidates affected evidence. Reject self-published guest pass, missing enforcer and stale tuple; preserve unknown plus not_run children. Test admission never requires the future test result. This is the single evidence engine consumed by agent/release.

Authority: [ADR-014](../01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md),
[CONTRACT_DESIGN](../02-specifications/CONTRACT_DESIGN.md),
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md),
[ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md).
These are required fixture designs, not executed evidence; status remains solely
in `.execution/task-status.md`.

## Session 3 assurance boundary (no formal implementation allocation)

Consume [ASSURANCE_MODEL](../02-specifications/verification/ASSURANCE_MODEL.md)
and ADR-016 claim limits. Keep the five existing methods and four execution
statuses in evidence schema 2. Reject proof/model-check/certificate/translation
claims disguised as static/review pass; required unsupported formal examination
remains not_run with unknown adequacy and ineligible affected gate. No new wire
status or prover/kernel service belongs to T032. Existing closure/invalidation
and immutable child history rules apply; do not remove a requirement to fit a
consumer. S3-01/02/05/09/10/12/13/15 acceptance designs exercise these boundaries
through current input rejection, scoped reporting and aggregation. Future formal
positive runs require separately allocated methods/schemas/tools, not mock proof.

## Revision 3.0 Session 6 handoff (`ADR-020`)

- **Prior boundary:** Single M03 evidence aggregation and invalidation engine over schema-2's five legacy methods (`static`, `runtime_guard`, `test`, `property_fuzz`, `review`) and four execution statuses (`pass`, `fail`, `not_run`, `unknown`), rejecting unallocated formal claims disguised as legacy passes.
- **New boundary:** Remains the sole evidence aggregation and invalidation engine; clarifies that optional formal-assurance producers are now allocated to `T075`–`T079` (`M07-F`) and hand off verified receipts across the shared `crates/wolio-diagnostics` DTO and trusted collector boundary once the coordinated formal wire-schema amendment (Session 9) is adopted. Until that wire amendment exists, required unsupported formal children remain `not_run` with `unknown` adequacy and ineligible gates.
- **Owner:** `T032` (`crates/wolio-verify`, `crates/wolio-cli`) for test/fuzz execution, evidence normalization, invalidation, reuse, and gate aggregation.
- **Excluded owner:** `T075`–`T079` (`crates/wolio-assurance`) own canonical `CheckedWolioIr`/`SPO` admission, certificate/proof-term parsing, independent kernel replay, bounded model checking, and translation validation. `T032` creates no second evidence engine and never imports `crates/wolio-assurance` or solver/kernel dependencies.
- **Dependency:** Depends on `T036`; blocks `T033` (unchanged; `M03` never depends on `M07-F`).
- **Diagnostic/response:** Retains existing `EVIDENCE_MODEL` codes (`WOLIO-VERIFY-002`, consuming `WOLIO-ASSURANCE-001`..`003`); no new schema-2 status or method enum added here.
- **Evidence:** Schema-2 bound evidence records and aggregate receipts; admits formal producer receipts only after independent `T076` replay and coordinated wire-schema support.
- **Acceptance impact:** Retains `EVID` plus `S3-01`/`02`/`05`/`09`/`10`/`12`/`13`/`15` non-promotion and unsupported-formal rejection fixtures.
- **Prerequisites:** Accepted revision-3.0 baseline, `T036`, `T025` trusted invocation receipts; positive formal receipt ingestion additionally requires the coordinated Session 9 wire-schema amendment and `T075`–`T079` producer availability.
- **Compatibility rule:** Schema-2 execution enums and closed profile-4 payloads remain strictly unchanged in `T032`; no silent mapping of `pass` to `proven` or of formal methods into `static`/`review`. Authority: [ADR-016](../01-architecture/decisions/ADR-016-assurance-ladder-and-formal-claims.md), [ADR-019](../01-architecture/decisions/ADR-019-checked-ir-proof-architecture.md), [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md).

## Revision 3.0 Session 9 unified evidence envelope v3, 24-cause invalidation, and release-gate engine (`ADR-020` / `ADR-023`)

- **Prior boundary:** Sole `M03` test/scalar-fuzz runner and schema-2 evidence aggregation/invalidation/reuse engine, awaiting the Session 9 coordinated formal wire-schema amendment before admitting `M07-F` (`T075`–`T079`) receipts.
- **New boundary:** Remains the sole evidence normalizer, invalidation/reuse engine, and gate evaluator (`E`), implementing `EVIDENCE_AND_RELEASE_ACCEPTANCE` §§1–7 (`S9-01`–`S9-05`): emits and validates the 18-field closed `wolio.evidence-envelope` (`schema_version: 3`, under 16-group `wolio.assurance-input.v3`) alongside backward-compatible schema 1 and schema 2 (`evidence: 2`, `S3-13` intact); ingests `T076` `wolio.verifier-receipt.v1` DTOs solely across `crates/wolio-diagnostics` and the `T025` trusted collector channel without importing `crates/wolio-assurance`; enforces the `A01`–`A10` method-to-status ceiling (`A01`/`A02` `static_check: "checked"`, `assessment: null`; `"proven"` restricted strictly to `T076`-replayed `A07`/`A08`/`A09`; corrupt certificates fail validation while leaving theorem adequacy `"unknown"`); enforces non-empty `limitations`, non-independent oracle rejection (`O != A`), `valid > 0` fuzz coverage, `cleanup == pass` receipts, 24-trigger `invalidation_causes` closure, append-only immutable child history, and the six-signal non-sufficiency firewall across `wolio.release-gate-receipt.v1` evaluations (`G2`/`G3`, `G4-PACKAGE`, `G4-TOOLCHAIN`, `G5-ADAPTER`, `G5-FINANCIAL`).
- **Owner:** `T032` (`crates/wolio-verify`, `crates/wolio-cli`) for unit test/scalar fuzz execution, schema-1/2/3 evidence normalization, 24-cause invalidation, exact-closure reuse, and gate receipt derivation.
- **Excluded owner:** Does not decode raw policy/descriptor files (`T035`), derive `req_`/`obl_` required sets (`T036`), adopt authority (`T046`), run MCTS repair (`T044`), execute `M07-F` formal admission/replay (`T075`–`T079`), package release archives (`T074`/`T216`/`T315`), or grant external operator `G5` activation/deployment.
- **Dependency:** Depends on `T036`; blocks `T033` (unchanged; zero dependency on `M07-F`).
- **Diagnostic/response:** Retains `WOLIO-VERIFY-002` and consumes `WOLIO-ASSURANCE-001`..`003` (`evidence_stale`, `evidence_missing`, `stage_not_run`, `oracle_missing`, `enforcer_missing`, `schema_unsupported`).
- **Evidence:** Canonical `wolio.evidence-envelope` (`schema_version: 3`) records, schema-2 records (when `evidence: 2` is selected), exact-closure reuse attestations, and `wolio.release-gate-receipt.v1` evaluations.
- **Acceptance impact:** Adds `S9-01`–`S9-07`, `S9-09`–`S9-12` envelope/invalidation/non-sufficiency fixtures to `EVID` (`A10-08`, `A11-10`, `S2-02`/`04`, `S3-01`/`02`/`05`/`08`–`15`).
- **Prerequisites:** Accepted revision-3.0 baseline, `T036`, and `T025` trusted collector/admission receipts (positive `A05`–`A09` envelopes additionally require optional `T075`–`T079` and pinned formal verifiers).
- **Compatibility rule:** Preserves closed schema-1 and schema-2 (`evidence: 2`, `C47-01` 6-role `Gate.role`) behavior byte-for-byte while activating schema-3 (`evidence: 3`, 9-role `GateRole`) only when explicitly selected/negotiated. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md), [EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T032` (`crates/wolio-verify` sole evidence normalization/invalidation/aggregation engine, `crates/wolio-cli` `wolio test` & `wolio verify`).
- **Excluded owner:** `inspect`/`impact` (`T033`), M04 analyzer/MCTS/`finalize` (`T044`), protected authority signing (`T046`), V3 `property` shrinker (`T312`), and optional `M07-F` formal producers/verifiers (`T075`–`T079`; `wolio-verify` never imports `wolio-assurance`).
- **Semantic scope:** Deterministic `test` discovery/runner, M03 scalar boundary/property fuzzing (`--fuzz`), 13-group `evidence: 2` and 18-field `wolio.evidence-envelope` (`schema_version: 3`) normalization, 24-cause invalidation, exact-closure reuse, Global Regression Gate closure, six-pillar financial check, and strict precedence lattice.
- **Diagnostic/response:** Emits `WOLIO-VERIFY-002` (scalar fuzz violation preserving underlying cause), `WOLIO-CONTRACT-002`..`004` (fuzz mode), and surfaces `WOLIO-ASSURANCE-001`/`003` for missing/stale/non-independent/spoofed evidence.
- **Evidence:** Immutable `evidence: 2` and `wolio.evidence-envelope` (`schema_version: 3`, mandatory non-empty `limitations`) records plus `EVID` (`A10-08`, `S2-02`/`04`/`05`, `S3-01`/`02`/`05`/`10`/`15`, `S9-01`–`12`) fixtures in `.execution/reports/T032.md`.
- **Positive acceptance:** Deterministic tests, valid non-empty scalar fuzzing (`valid > 0`), exact unchanged-closure reuse with original provenance, and `T076` formal receipts via leaf DTOs (under `evidence: 3`) aggregate cleanly.
- **Negative acceptance:** Zero valid fuzz cases (`unknown`), any bound input/policy/epoch/adapter/IR/toolchain drift (`stale`), guest stdout fake-pass, non-independent oracles (`O == A`), fuzz/test/IR promotion to `proven` (`S9-01`), or missing cleanup receipt blocks gates.
- **Limitations:** Sole aggregator, never a proof kernel, host sandbox, or deployment controller; finite test/fuzz runs cover only recorded inputs and never substitute for `A07`–`A10` obligations.
- **External prerequisites:** Accepted Revision 3.0 baseline, `T036`, and `T025` isolated collector receipts.
- **Dependency:** Depends on: `T036`; blocks: `T033`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
