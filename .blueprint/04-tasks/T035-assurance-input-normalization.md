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
