# T036: Evaluate requirement roots decisions composition and required coverage

| Field | Value |
|---|---|
| Milestone | `M03` |
| Priority | `P0` |
| Depends on | T035 |
| Blocks | T032, T046, T075 |
| Acceptance families | ASSURANCE |
| Bounded areas | crates/wolio-semantic (graph/contracts services), crates/wolio-diagnostics, crates/wolio-cli |
| Execution status | `.execution/task-status.md` (sole source; no status asserted here) |
| Report | `.execution/reports/T036.md` |

## Objective and lineage

Evaluate requirement roots decisions composition and required coverage. New revision-3.0 candidate work, split from unallocated PREP-0017–0022
proposals; no former ID is replaced, recycled or renumbered. Owner baseline
acceptance remains required before implementation.

## Authority

[CONTRACT_DESIGN](../02-specifications/CONTRACT_DESIGN.md); [SEMANTIC_MODEL](../02-specifications/SEMANTIC_MODEL.md); [ASSURANCE_INPUTS_V1](../02-specifications/ASSURANCE_INPUTS_V1.md); [DIAGNOSTIC_SPEC](../02-specifications/verification/DIAGNOSTIC_SPEC.md); [EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md).
Crate boundaries: [IMPLEMENTATION_SPECIFICATION_V1](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md).

## Self-contained scope and boundaries

Extend the one T023 graph with requirement/decision/logical-root identity and edges owned by SEMANTIC_MODEL. Compute all policy/export/adapter/actor roots including missing expected implementations; deterministic bounded three-valued applicability and conjunction composition. Resolve authorized choices/defaults and derive required enforcer/method/stage/gates without executing arbitrary descriptors or writing evidence results. Preserve protected requirements after code/pack deletion and require explicit retirement. Produce typed assessment/required-set refs for T032 and schema-2 CLI consumers. T032 alone owns evidence aggregation; this task does not emit final business pass.

## Diagnostics and compatibility

Own WOLIO-ASSURANCE-001 incomplete assessment and WOLIO-ASSURANCE-002 proven invalid/conflict; consume T035 ASSURANCE-003. LINT-005 and warning ANALYZER-005 retain semantics. Identity hashes do not establish authority.
Language 1/2/3 semantics, source snapshots, API contract_hash, Context Spine 2,
runtime ABI and persisted-data schema retain independent compatibility. New
assurance input 1, command/diagnostic 2, evidence 2 and protocol/mutation 4 must be
negotiated by the relevant consumer; no silent legacy downgrade. Later language
or external runtime features are not provided by this task.

## Acceptance and evidence

Hello World no domain question; exported/pure library without main; owner limit survives deleted symbol/effect/attachment; unresolved/default/invalid/expired/revoked/conflicting decisions; exact diamond dedupe, load-order invariance, unknown facts and deterministic budget exhaustion. Provider role without path coverage is unknown; proven bypass fails its check. Optional clauses remain fuzz-only and no unsafe-to-default choice is fabricated.
Record actual commands, positive/negative fixture inputs, protected producer and
input digests, result and limitation. Missing tool/host/runtime remains blocked or
not_run, never simulated pass. Static/host fixture tests are not production
payment, backend parity or deployment evidence.

## Verification and readiness

Run common fmt/clippy/workspace-test gates from
[EXECUTION_CONTRACTS](EXECUTION_CONTRACTS.md), plus the acceptance fixtures above
under the real supported host/service. Documentation checks do not execute them.
Dependencies: T035. External prerequisite: accepted candidate baseline and the
operator-provisioned trust/host controls relevant to scope. Report unrun checks
honestly; no automatic commit or push.

## Session 11 implementation handoff

Use semantic's existing parser/AST/diagnostics dependencies and T023 graph storage.
Input is T035 validated closure, protected authority facts and source/target roots;
output is assessment/required-set identity with applicability/reasons, decision
validity, enforcer/method/stage/gate requirements. T032 writes actual evidence
results. Actors/adapter roots are typed extension points, not V3 execution here.
T046 is not needed: test with authentic provisioned event fixtures, then let it
consume this evaluator. A10-01/02/04/05 and A11-02–06 cover disappearance,
unknown/default/conflict, no-main roots and overblocking without future runtime.

## Revision 3.0 Session 5A disposition and Session 4–6 obligation handoff (`ADR-020`)

- **Prior boundary:** Candidate M03 evaluator without a live ledger row, mapping `req_`/`root_`/`dec_` nodes and deriving required coverage for `T032`/`T046`.
- **New boundary:** Adopted as live `PLANNED` (not `READY`) M03 evaluator owning deterministic required-set derivation, applicability/decision reasons, and protected `obl_` obligation identity/revision mapping (`SEMANTIC_OBLIGATION_MODEL`) over `T023`'s graph storage. Every retained root carries identity, revision, category, enforcer, method, stage, and gate requirements even when its source declaration, test, package, or manifest pointer is deleted or replaced.
- **Owner:** `T036` (`crates/wolio-semantic::{graph,contracts}`, `crates/wolio-diagnostics`, `crates/wolio-cli`).
- **Excluded owner:** `T032` owns evidence aggregation; `T046` owns authenticated adoption/revocation; `T075` owns canonical `CheckedWolioIr`/`SPO` (`wolio.spo.v1`)/artifact admission; `T076`–`T079` own formal verification. `T036` cannot self-approve policy or certify proofs.
- **Dependency:** Depends on `T035`; blocks `T032`, `T046`, and optional `T075` (`M07-F`).
- **Diagnostic/response:** Owns `WOLIO-ASSURANCE-001` and `WOLIO-ASSURANCE-002`; consumes `WOLIO-ASSURANCE-003` (`T035`); no new closed wire code invented.
- **Evidence:** Deterministic required-set, applicability-reason, and protected `obl_` revision references consumed by `T032` and `T075`.
- **Acceptance impact:** Existing `ASSURANCE` (`A10-01`/`02`/`04`/`05`, `A11-02`–`06`, `S2-01`/`03`, `S3-12`) plus protected `obl_` survival across declaration/test/package deletion.
- **Prerequisites:** Accepted revision-3.0 baseline, `T035`, and provisioned protected input/anchor fixtures.
- **Compatibility rule:** Retains schema-1 assurance inputs, schema-2 diagnostic/evidence views, and zero dependency on `crates/wolio-assurance`. Authority: [ADR-017](../01-architecture/decisions/ADR-017-semantic-obligation-model.md), [ADR-019](../01-architecture/decisions/ADR-019-checked-ir-proof-architecture.md), [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [SEMANTIC_OBLIGATION_MODEL](../02-specifications/SEMANTIC_OBLIGATION_MODEL.md).

## Revision 3.0 Session 8 five-way epistemic evaluation and missing-requirement discovery (`ADR-020` / `ADR-022`)

- **Prior boundary:** Deterministic `req_`/`root_`/`dec_`/`obl_` graph evaluation, bounded three-valued applicability, conjunctive contract composition, and required-set derivation surviving symbol/package deletion.
- **New boundary:** Enforces the five-way epistemic partition in `AGENT_WORKFLOW_AND_BUSINESS_INTERACTION` §§2–3 (`S8-01`): keeps **(1) `fact`** (verified provenance-bound `closed` inputs driving `not_applicable` exclusion; `closed: false`/missing/stale -> `applicability_undetermined`), **(2) `policy`** (authenticated explicit choices and protected `req_`/`obl_` roots), **(3) `assumption`** (provider/external boundary premises requiring independent `A10` or formal discharge), **(4) `default`** (`delegated_candidate` active solely when surviving conjunctive composition under an exact unexpired/unrevoked delegation; forbidden for `explicit_required`/`unsafe_to_default`; competing non-identical defaults fail `default_conflict`), and **(5) `unresolved decision`** (`decision_unresolved`, zero fabricated fallback) strictly distinct, with zero heuristic domain guessing on generic briefs/programs and full missing-pillar discovery across Session 7's six financial claim areas.
- **Owner:** `T036` (`crates/wolio-semantic::{graph,contracts}`, `crates/wolio-diagnostics`, `crates/wolio-cli`).
- **Excluded owner:** Does not decode raw bytes (`T035`), aggregate execution evidence (`T032`), host authenticated adoption/revocation endpoints (`T046`), format interactive dialogue (`T047`), or admit/replay formal proofs (`T075`–`T079`).
- **Dependency:** Depends on `T035`; blocks `T032`, `T046`, and optional `T075` (unchanged).
- **Diagnostic/response:** Owns `WOLIO-ASSURANCE-001` (`decision_unresolved`, `applicability_undetermined`, `authority_missing`, `enforcer_missing`, `oracle_missing`, `analysis_budget_exhausted`) and `WOLIO-ASSURANCE-002` (`choice_invalid`, `authority_denied`, `authority_revoked`, `choice_conflict`, `default_conflict`); consumes `T035` `WOLIO-ASSURANCE-003`.
- **Evidence:** Deterministic schema-2 `assessment` views, epistemic selection/applicability derivations, and required-set / `obl_` revision digests consumed by `T032`, `T046`, `T047`, and `T075`.
- **Acceptance impact:** Adds `S8-01` (zero domain guessing), `S8-02` (deleted symbol/test/manifest pointer survival), `S8-04` (five-way epistemic separation), and `S8-14` (missing enforcer/provider fail-closed assessment) to `ASSURANCE`.
- **Prerequisites:** Accepted revision-3.0 baseline, `T035`, and provisioned authority/policy fixtures.
- **Compatibility rule:** Preserves closed schema-1/schema-2 structures, three-valued logic, and acyclic crate boundaries. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-021](../01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md), [ADR-022](../01-architecture/decisions/ADR-022-agent-protocol-and-business-only-interaction.md), [AGENT_WORKFLOW_AND_BUSINESS_INTERACTION](../02-specifications/protocol/AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md).

## Revision 3.0 Session 9 five-gate required-set derivation and obligation anti-deletion (`ADR-020` / `ADR-023`)

- **Prior boundary:** Five-way epistemic evaluation, bounded three-valued applicability, conjunctive contract composition, protected `req_`/`root_`/`dec_`/`obl_` mapping, and required-set derivation over `T023` graph storage.
- **New boundary:** Extends deterministic required-set derivation under `EVIDENCE_AND_RELEASE_ACCEPTANCE` §§1, 2, 5, 7 (`S9-01`–`S9-05`): evaluates both schema-1 (`evaluator_version: 1`, 6 `Gate.role` tokens per `C47-01`) and coordinated schema-2 (`evaluator_version: 2`, 12 `MethodKind` values `A01`–`A10` and 9 `GateRole` targets covering `generated_application_acceptance` `G2`/`G3`, `package_release` `G4-PACKAGE` over `export` roots, `toolchain_release` `G4-TOOLCHAIN`, `production_adapter_activation` `G5-ADAPTER` all-path dominance, and `financial_deployment` `G5-FINANCIAL` six-pillar conjunction); populates exact `obligation_identity`, `requirement_identity`, `decision_identity`, and `contract_identity` bindings for `T032`; and guarantees that deleting declarations, tests, package attachments, or `[assurance]` pointers—or changing policy/delegation/epoch—never erases an anchored `req_`/`obl_` root (`S9-04`, `S9-05`, `S9-12`).
- **Owner:** `T036` (`crates/wolio-semantic::{graph,contracts}`, `crates/wolio-diagnostics`, `crates/wolio-cli`).
- **Excluded owner:** Does not decode raw input bytes (`T035`), execute tests/aggregates (`T032`), host authenticated adoption (`T046`), run `M07-F` formal admission/replay (`T075`–`T079`), or package releases (`T074`/`T216`/`T315`).
- **Dependency:** Depends on `T035`; blocks `T032`, `T046`, and optional `T075` (unchanged).
- **Diagnostic/response:** Owns `WOLIO-ASSURANCE-001` and `WOLIO-ASSURANCE-002`; consumes `T035` `WOLIO-ASSURANCE-003`.
- **Evidence:** Deterministic `required_set_digest` (`wolio.required-set.v1`/`v2`), per-gate required-child vectors, and surviving `obl_` revision identities for `T032` and `T075`.
- **Acceptance impact:** Adds `S9-04` (deleted requirement/pointer survival), `S9-05` (policy/epoch change revision drift), and `S9-12` (agent obligation-deletion immunity) to `ASSURANCE` (`A10-01`/`02`/`04`/`05`).
- **Prerequisites:** Accepted revision-3.0 baseline, `T035`, and provisioned anchor/policy fixtures.
- **Compatibility rule:** Retains deterministic `1,000,000`-step evaluator bound, schema-1 (`evaluator: 1`) backward compatibility, and zero dependency on `crates/wolio-assurance`. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md), [EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md), [PREP-0047-evidence-release-conflicts](../../.execution/blockers/PREP-0047-evidence-release-conflicts.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T036` (`crates/wolio-semantic::{graph,contracts}`, `crates/wolio-diagnostics`, `crates/wolio-cli`).
- **Excluded owner:** Raw byte decoding (`T035`), execution/evidence aggregation (`T032`), authenticated adoption/signing (`T046`), dialogue formatting (`T047`), and `CheckedWolioIr`/`SPO`/proof admission (`T075`–`T079`).
- **Semantic scope:** Deterministic `req_`/`root_`/`dec_`/`obl_` graph normalization over `T023` storage, five-way epistemic evaluation (`fact`, `policy`, `assumption`, `default`, `unresolved`), bounded 3-valued applicability (`<= 1,000,000` steps), conjunctive contract composition, and required-set derivation across schema 1 (`evaluator: 1`) and schema 2 (`evaluator: 2`).
- **Diagnostic/response:** Owns `WOLIO-ASSURANCE-001` (incomplete assessment/gaps) and `WOLIO-ASSURANCE-002` (invalid choice, denied/revoked authority, choice/default conflict); consumes `WOLIO-ASSURANCE-003` (`T035`).
- **Evidence:** Deterministic `required_set_digest` (`wolio.required-set.v1`/`v2`), epistemic applicability/selection derivations, and surviving `obl_` revision identities recorded in `.execution/reports/T036.md`.
- **Positive acceptance:** Generic/Hello-World modules emit zero domain questions (`S8-01`); exported pure libraries without `main` evaluate only applicable policies; exact diamond dedupe, load-order invariance, and valid `T046` delegations resolve deterministically.
- **Negative acceptance:** Deleting declarations, tests, attachments, or `[assurance]` pointers leaves anchored `req_`/`obl_` unresolved (`S9-04`, `S9-12`); `closed: false` facts stay undetermined; conflicting defaults, `unsafe_to_default`, expired/revoked/wrong-tenant decisions, and budget exhaustion fail or block (`S8-04`, `S9-05`).
- **Limitations:** Derivation only—never certifies execution results, adopts business policy, or imports `crates/wolio-assurance`; absent runtime/adapter/formal enforcers stay explicit gaps.
- **External prerequisites:** Accepted Revision 3.0 baseline, `T035`, and provisioned protected anchor/policy fixtures.
- **Dependency:** Depends on: `T035`; blocks: `T032`, `T046`, `T075`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
