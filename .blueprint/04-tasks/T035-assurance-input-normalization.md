# T035: Normalize local policy and declarative contract input

| Field | Value |
|---|---|
| Milestone | `M03` |
| Priority | `P0` |
| Depends on | T031 |
| Blocks | T036 |
| Acceptance families | ASSURANCE-INPUT |
| Bounded areas | crates/wolio-diagnostics (shared DTO/canonical codec), crates/wolio-semantic (validated input service), crates/wolio-cli |
| Execution status | `.execution/task-status.md` (sole source; no status asserted here) |
| Report | `.execution/reports/T035.md` |

## Objective and lineage

Normalize local policy and declarative contract input. New revision-3.0 candidate work, split from unallocated PREP-0017–0022
proposals; no former ID is replaced, recycled or renumbered. Owner baseline
acceptance remains required before implementation.

## Authority

[ASSURANCE_INPUTS_V1](../02-specifications/ASSURANCE_INPUTS_V1.md); [INTERFACE_CONTRACTS](../02-specifications/INTERFACE_CONTRACTS.md); [CONTRACT_DESIGN](../02-specifications/CONTRACT_DESIGN.md); [PACKAGE_MANAGER_SPEC](../02-specifications/package-manager/PACKAGE_MANAGER_SPEC.md).
Crate boundaries: [IMPLEMENTATION_SPECIFICATION_V1](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md).

## Self-contained scope and boundaries

Validate ASSURANCE_INPUTS_V1 closed objects, duplicate/unknown keys, types, path/size/depth/count limits and domain hashes. Verify protected anchor/policy/adoption references provisioned by an external authorized host; this task cannot approve or create authority. Load complete explicit local descriptor/source/schema closure with no Git resolver, fake lock, network or executable hook. CLI supplies bytes to semantic; semantic must not import package or agent. Preserve original source bytes and separate canonical metadata digest. Provide typed validated inputs for T036 and profile-2 CLI composition.

## Diagnostics and compatibility

WOLIO-ASSURANCE-003 owns invalid/missing/unsupported assurance input, configuration exit 2; existing PACKAGE-INTEGRITY-001/scope/stale retain exact meanings. No candidate assessment result is accepted as trusted input.
Language 1/2/3 semantics, source snapshots, API contract_hash, Context Spine 2,
runtime ABI and persisted-data schema retain independent compatibility. New
assurance input 1, command/diagnostic 2, evidence 2 and protocol/mutation 4 must be
negotiated by the relevant consumer; no silent legacy downgrade. Later language
or external runtime features are not provided by this task.

## Acceptance and evidence

Canonical hash vectors and reordered keys; duplicate/unknown/float/unsupported/oversized rejection; stale or missing anchor cannot be replaced by empty policy; local-to-Git identity is explicit lineage; no-pack language-only project remains valid; missing required bytes produce dependent not_run. Verify no hash cycle and no schema acceptance from publisher prose.
Record actual commands, positive/negative fixture inputs, protected producer and
input digests, result and limitation. Missing tool/host/runtime remains blocked or
not_run, never simulated pass. Static/host fixture tests are not production
payment, backend parity or deployment evidence.

## Verification and readiness

Run common fmt/clippy/workspace-test gates from
[EXECUTION_CONTRACTS](EXECUTION_CONTRACTS.md), plus the acceptance fixtures above
under the real supported host/service. Documentation checks do not execute them.
Dependencies: T031. External prerequisite: accepted candidate baseline and the
operator-provisioned trust/host controls relevant to scope. Report unrun checks
honestly; no automatic commit or push.

## Session 11 implementation handoff

Shared closed input DTO/codec uses diagnostics only; semantic keeps its existing
parser/AST/diagnostics dependencies and receives bytes through CLI. Input is exact
schema-1 policy/descriptor/closure bytes plus protected provisioned anchor/events;
output is validated canonical data/digests for T036, never adoption or assessment
as trusted input. Apply ASSURANCE_INPUTS limits (16 MiB closure, rule depth 32,
4,096 templates, 128 attachments) and its separate policy/string limits exactly.
Hash/duplicate/path/size/unsupported-feature fixtures are A10-03/A11-05. Keep
legacy language-only absence distinct from missing required anchored policy;
no future Git resolver or T046 endpoint is needed to validate provisioned inputs.

## Revision 3.0 Session 5A disposition

This contract is adopted as the live M03 assurance-input owner and is recorded
as `PLANNED`; it is not READY until the baseline and host prerequisites are
accepted. T035 owns closed-schema decoding, canonicalization, closure and
anchor validation. T036 consumes only T035's typed validated output. T035 does
not decide applicability, adopt policy, aggregate evidence, or publish a
business pass. Missing anchors, unsupported schema, or incomplete closure must
remain explicit configuration/`not_run` outcomes for downstream gates.

## Revision 3.0 Session 8 epistemic input decoding and unsupported boundary (`ADR-020` / `ADR-022`)

- **Prior boundary:** Closed schema-1 decoding, canonicalization, local descriptor/source/schema closure loading, and provisioned anchor reference validation for `T036`.
- **New boundary:** Retains `M03` input normalization ownership while enforcing the schema-1 input side of `AGENT_WORKFLOW_AND_BUSINESS_INTERACTION` §3 (`S8-01`): decodes descriptive `facts` (`{key, value: Scalar, origin, closed}` without trusting unverified self-declared `closed: true` bytes from untrusted inputs), `requirements` (`choices`, `default_rule`), `decisions` (`explicit | defaulted | unresolved`), `adoptions`, `delegations`, `providers`, `oracles`, and `claims` as distinct typed structures, and rejects unknown schema versions, unnegotiated features, or candidate assessment/code payloads injected into policy/descriptor files before `T036` evaluation.
- **Owner:** `T035` (`crates/wolio-diagnostics` shared schema-1 DTO/codec, `crates/wolio-semantic` validated input service, `crates/wolio-cli`).
- **Excluded owner:** Does not evaluate three-valued applicability or required sets (`T036`), adopt or sign business authority (`T046`), present business questions (`T047`), aggregate evidence (`T032`), or resolve Git packages (`T070`).
- **Dependency:** Depends on `T031`; blocks `T036` (unchanged).
- **Diagnostic/response:** Owns `WOLIO-ASSURANCE-003` (`input_missing`, `input_malformed`, `schema_unsupported`, `feature_unsupported`, `reference_unresolved`, `configuration_limit`, configuration exit `2`), mapping downstream profile-4 dialogue to `Response.class = "configuration_failure"` or `"unsupported"` (never `ask_owner`).
- **Evidence:** Canonical schema-1 input digests, anchor verification records, and explicit `missing`/`not_run` closure bindings consumed by `T036` and `T032`.
- **Acceptance impact:** Adds `S8-04` (distinct `fact`/`policy`/`default`/`unresolved` schema-1 decoding and untrusted `closed` provenance check) and `S8-14` (closed-schema / unsupported-feature fail-closed rejection) alongside `ASSURANCE-INPUT` (`A10-03`, `A11-05`, `S3-13`).
- **Prerequisites:** Accepted revision-3.0 baseline, `T031`, and operator-provisioned local anchor/input fixtures.
- **Compatibility rule:** Closed `ASSURANCE_INPUTS_V1` schema 1, `CORE_V1`–`V3`, Context Spine schema 2, and crate DAG remain unchanged. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-022](../01-architecture/decisions/ADR-022-agent-protocol-and-business-only-interaction.md), [AGENT_WORKFLOW_AND_BUSINESS_INTERACTION](../02-specifications/protocol/AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md).

## Revision 3.0 Session 9 leaf formal/envelope wire DTOs and coordinated input schema 2 (`ADR-020` / `ADR-023`)

- **Prior boundary:** Closed `ASSURANCE_INPUTS_V1` (`schema_version: 1`) DTO/canonical codec in `crates/wolio-diagnostics` and local closure/anchor validation in `crates/wolio-semantic`.
- **New boundary:** Hosts the pure-data leaf wire DTOs and canonical 64-bit length-prefixed hash codecs in `crates/wolio-diagnostics` for `EVIDENCE_AND_RELEASE_ACCEPTANCE` §§1–3 (`S9-01`, `S9-02`, `S9-05`): `wolio.evidence-envelope` (`schema_version: 3`), 16-group `wolio.assurance-input.v3`, `wolio.checked-ir.v1`, `wolio.spo.v1`, `wolio.assurance-artifact.v1`, `wolio.verifier-receipt.v1`, `wolio.release-gate-receipt.v1`, and coordinated `wolio.project-policy` / `wolio.assurance-contract` `schema_version: 2` (`evaluator_version: 2`, `[assurance] consumer_schema = 2`, resolving `C47-01` via the closed 12-kind `MethodKind` and 9-role `GateRole` enums) alongside byte-identical `schema_version: 1` (`consumer_schema = 1`), rejecting floating `"latest"` tool versions, mixed schema combinations, unknown/duplicate keys, floats, and deleted-pointer anchor bypasses (`S9-04`, `S9-08`).
- **Owner:** `T035` (`crates/wolio-diagnostics` leaf wire DTOs & canonical codecs, `crates/wolio-semantic` validated local input service, `crates/wolio-cli`).
- **Excluded owner:** Does not link solvers/kernels (`T076`–`T079`), evaluate applicability/`obl_` required sets (`T036`), aggregate runtime evidence (`T032`), adopt policy (`T046`), or resolve Git locks (`T070`).
- **Dependency:** Depends on `T031`; blocks `T036` (unchanged; `wolio-diagnostics` remains a zero-dependency leaf crate).
- **Diagnostic/response:** Owns `WOLIO-ASSURANCE-003` (`input_missing`, `input_malformed`, `schema_unsupported`, `feature_unsupported`, `reference_unresolved`, `configuration_limit`, exit `2`).
- **Evidence:** Canonical schema-1 and schema-2 input/descriptor digests, anchor checks, and validated leaf DTO payloads for `T036`, `T032`, and optional `T075`.
- **Acceptance impact:** Adds `S9-01` (closed method/status DTO validation), `S9-04` (external anchor required even when `[assurance]` pointer is deleted), and `S9-08` (fail-closed `consumer_schema` / mixed-version rejection) to `ASSURANCE-INPUT` (`A10-03`, `S3-13`).
- **Prerequisites:** Accepted revision-3.0 baseline, `T031`, and provisioned local anchor/descriptor fixtures.
- **Compatibility rule:** Preserves closed `schema_version: 1` (`policy: 1, contract: 1`, 3-value `Requirement.gates`, 6-value `claims.gate_roles` per `C47-01`) unchanged while gating `schema_version: 2` strictly behind `consumer_schema = 2` / `evidence: 3`. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md), [EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md), [PREP-0047-evidence-release-conflicts](../../.execution/blockers/PREP-0047-evidence-release-conflicts.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T035` (`crates/wolio-diagnostics` leaf DTOs & canonical codecs for schema 1/2/3 + `M07-F` wire structs, `crates/wolio-semantic` validated local input service, `crates/wolio-cli`).
- **Excluded owner:** Applicability/required-set/`obl_` evaluation (`T036`), evidence aggregation (`T032`), authenticated adoption (`T046`), Git package resolution (`T070`), and `M07-F` solver/kernel execution (`T075`–`T079`).
- **Semantic scope:** Closed decoding, limits (`16 MiB`, depth `32`, `4,096` records), canonical 64-bit length-prefixed hashing, local descriptor/source/schema closure, and provisioned anchor validation across schema 1 (`ASSURANCE_INPUTS_V1`) and coordinated schema 2 / leaf `evidence: 3` & `M07-F` DTOs (`ADR-023`, `C47-01`).
- **Diagnostic/response:** Owns `WOLIO-ASSURANCE-003` (`input_missing`, `input_malformed`, `schema_unsupported`, `feature_unsupported`, `reference_unresolved`, `configuration_limit`, exit `2`); zero new codes beyond registry.
- **Evidence:** Canonical schema-1/2 input digests, anchor checks, and `ASSURANCE-INPUT` fixture transcripts in `.execution/reports/T035.md`.
- **Positive acceptance:** Canonical hash vectors and reordered keys produce identical digests; language-only projects without packs stay valid; both `consumer_schema = 1` and coordinated `consumer_schema = 2` / leaf DTOs validate deterministically.
- **Negative acceptance:** Duplicate/unknown keys, floats, floating `"latest"` tool versions, mixed schema versions, oversized payloads, hash cycles, missing anchors, deleted `[assurance]` pointer bypasses (`S9-04`), and formal spoofing into closed schema-1/2 fields (`S3-13`, `S9-01`) fail `WOLIO-ASSURANCE-003`.
- **Limitations:** Pure input validation and zero-dependency leaf DTO layer; never evaluates applicability, adopts policy, executes arbitrary hooks, or links solvers/kernels.
- **External prerequisites:** Accepted Revision 3.0 baseline, `T031`, and operator-provisioned local policy/anchor test fixtures.
- **Dependency:** Depends on: `T031`; blocks: `T036`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
