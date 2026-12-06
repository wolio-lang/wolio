# ADR-014 — Assurance workflow and roadmap migration

Date: 2026-12-05. Status: **revision 3.0 candidate for Sessions 11–12 and
owner review; not accepted, frozen or implemented**. This integrates
WOLIO-BLUEPRINT-RESTRUCTURE guide v2, Sessions 1–9 (PREP-0016–0024).
Owner direction is the guide §1: business conversation, autonomous implementation,
generic core, third-party contracts and fintech priority. The technical choices
below are candidate decisions derived from that direction, not owner selection
of a bank, chain, deployment, release date or production policy.

## Decisions and compatibility entries

Each row is an amendment entry. “Retained” axes keep their existing meaning;
there is no implicit language, ABI or persisted-data migration.

| Entry | Old rule → candidate rule; rationale | Sole authority / affected scopes | Migration, fixtures and task owners | Release impact / owner decision |
|---|---|---|---|---|
| C10-01 | Source declarations and external policy references only → persistent owner requirements, logical roots and separate applicability/selection/authority/enforcer dimensions. Deleting code must not delete the requirement. | CONTRACT_DESIGN semantics; SEMANTIC_MODEL identity/graph; policy input schema 1. Language/ABI/data retained. | Explicit policy adoption and lineage; no conversion of intent into approval. A10-01–05; T035/T036, T033 consumers. | Required unresolved scope blocks its gate; actual business choices remain owner inputs. |
| C10-02 | Public API contract_hash only → declarative JSON assurance attachments with independent digests, bounded evaluator and conjunctive composition. Metadata must not execute in compiler or grant privilege. | ASSURANCE_INPUTS_V1 encoding; PACKAGE_MANAGER attachment/lock; CONTRACT_DESIGN composition. Manifest extended; lock 1→2. | Explicit lock upgrade from verified bytes; old readers rejected for new claim; A10-03–05/10. T035/T036, T070/T071. | Integrity is not adoption or oracle; framework implementation deferred. Technical format chosen for candidate review. |
| C10-03 | CLI/diagnostic schema 1 and language-bound protocol 1/2/3 → additional CLI/diagnostic 2 and protocol/mutation 4 with explicit language selection and negotiation. Query success must be distinguishable from business gate eligibility. | INTERFACE, DIAGNOSTIC_SPEC; ASSURANCE_PROTOCOL_V4 wire/lifecycle delegated by LOCAL_PROTOCOL/MUTATION_SCHEMA. Legacy meanings retained. | No unknown fields added to legacy requests; old exit 0 never supplies new claim. A10-06/10; T040/T041/T047; T211/T313 enable later AST versions. | Unsupported producer/response blocks dependent gate before execution. No new release CLI. |
| C10-04 | Informal protected input provenance → concrete principal-separated authority, review and execution control. AUTO remains source authority only. | APPROVAL_MATRIX authority rules; EXECUTION_TRUST_V1 host boundary; LOCAL_PROTOCOL publication. Approval payload 4; runtime ABI/data retained. | Provision protected host identity/keys/epoch; no trust imported from checkout logs. A10-07–09; T025/T046, T042/T043/T044. | Three HUMAN_REQUIRED triggers retained; production operator and delegation choices remain open. |
| C10-05 | Existing evidence tuple → versioned evidence 2 envelope with requirement/decision/contract/enforcer/producer closure and explicit absence; one engine. | EVIDENCE_MODEL tuple/status/reuse; INTERFACE hash encoding. Source snapshot and spine 2 retained. | Historical evidence remains historical; exact-closure reuse only with trusted attestation. A10-02/08/11; T032, T043/T044 consumers. | All required children pass on current bound tuple; G1–G5 independent. |
| C10-06 | Runtime starts T024; local metadata and authority consumers unowned → add T025 before T024, T035/T036 before T032, T046/T047 before T044. | DELIVERY_PLAN order, individual task scope, task-index allocation; implementation DAG unchanged. | Old IDs retained, no moved or replaced feature tasks. V2 early-advance prose cannot bypass T201 dependencies. Migration map covers every old task. T025 accepts only console-stage execution until later features exist. | Technical workflow-first option B is the candidate, awaiting owner baseline decision. Numeric V2/live V3 unchanged; no accelerated live-payment promise. |
| C10-07 | Stale split semantic crate references and T031 M02 clause rejection → unified semantic submodules and already-permitted M02 declarations. | IMPLEMENTATION_SPECIFICATION_V1/V3 layout; CORE_V1 staging. No semantic/version change. | T070/T208/T210/T304–T308/T310 layout; T031 staging; T205 stream pointer. A10-12. Exact blocker sources retained as history with resolution addenda. | Removes documentation conflicts only; no executed compiler evidence. |
| C10-08 | General industrial label → explicit workload bounds and unsupported extensions with reopen criteria. | EXTENSION_BOUNDARIES target/gap register; ADR-012 financial invariants retained; quality owns acceptance families. Language/ABI/data/target retained. | A10-13–15: concurrent transfer, pure library, marketplace/service/AI and target rejection. T311/T309/T320 consume existing mechanisms. New adapter/core work deferred, no recycled task IDs. | No universal money, crypto consensus, generic framework, effectful streams, indefinite service, GPU or bare-metal support. Production workload/policy/oracle remains owner decision. |

## Single source of truth and supersession

The revision-2.1 language refinements, fuzz-only optional clauses, pure finite
streams, resource-local transactions, WASI/actor rules and ADR-011–013 remain.
This ADR supersedes only the changed rules in C10-01–07 and the exact conflicting
task prose listed in C10-07. It does not erase historical PREP reports or rejected
designs. Current candidate definitions live in their owners, not in PREP examples.
Existing “a contract belongs to a type/operation” refers to Wolio source clauses;
Assurance Contract metadata is a separate input surface, not source inheritance.

The [migration register](../../06-project-management/REVISION-3-MIGRATION.md)
indexes the candidate normative tree, all task dispositions, owner decisions and
deferred X9/target work. Each referenced task embeds its own implementation scope
and acceptance; semantic definitions remain owned by the cited specifications.
Baseline acceptance is still solely an owner record in `.execution/`.

## Session 11 delivery amendment (2026-12-05)

| Entry | Old rule → candidate rule; rationale | Authority / compatibility | Migration, owners, acceptance and release impact |
|---|---|---|---|
| C11-01 | Four language arms with unresolved WC/WD comparison and contradictory T060/T062 counts → five arms: Go, Rust, TS, Wolio core, Wolio with equivalent domain contract. Same semantic requirements/oracle/budgets/tools; measure full workflow, no assumed winner. | BENCHMARK_PLAN delegated by DELIVERY_PLAN owns experiment design; tasks own implementation. Dataset versions change; language/protocol/manifest/input/evidence/Spine/ABI/data/target schemas unchanged. | T060/T061/T062/T063 retain corpus/harness/run/analysis ownership; M06 10×5×5=250, T215 24×10×5=1,200, T315 30×10×5=1,500. Supersedes current 200/960/1,200 four-arm counts and stale T060 24-task/T062 960-run clauses; preserves historical PREP and six-task descriptive T034 pilot. A11-01–12; no measured results. Owner reviews candidate scope/budget before execution. |
| C11-02 | Unstaged workflow/runtime cases and incomplete handoff detail → V1 local planning/dialogue/rejection, V2 pure Decimal/Git, V3 real supporting-adapter payment/recovery. Explicit ownership, DAG and prerequisites; no fake future-task edge. | Task contracts, EXECUTION_CONTRACTS, task-index DAG mirror, ACCEPTANCE_MATRIX; existing semantic owners retained. | T034 cannot require M04 dialogue; M06 cannot require T071/T309/T311/T074. T311 owns supporting-adapter semantics, T314 native parity, T315 comparative corpus. Independent dataset/oracle provenance, held-out inputs and negative findings required; missing external prerequisites block relevant work. T001 candidate contract references revision 3.0 acceptance without changing the pending execution record. No owner freeze/implementation or deployment authorization. |

## Session 12 adversarial audit (2026-12-05)

| Entry | Old rule → candidate reconciliation; rationale | Authority / compatibility | Owners, acceptance and limitation |
|---|---|---|---|
| C12-01 | T216 still requested bounded `for` loops and checkout review authority; release prose named an undefined CLI → consume existing finite pure streams, protected controller disposition and G4 packaging. | CORE_V2, APPROVAL_MATRIX/ASSURANCE_PROTOCOL_V4, INTERFACE and RELEASE_CRITERIA already own these rules. No language, diagnostic, input, protocol, evidence, Spine, ABI, data, target, task ID or dependency change; no release command added. | T216 consumes T025/T032/T046 and T211 language-2/profile-4 support; A12-01 tests stream acceptance/legacy rejection, current evidence, forged/missing protected review, old-consumer denial and provisioned clean-install host. No actual release/run result. |
| C12-02 finding, unresolved | T304's unqualified invalid-range clamp abort uses fuzz-only CONTRACT-002 → no replacement rule adopted in this audit. Ordinary execution behavior and diagnostic require a coordinated semantic amendment. | CONTRACT_DESIGN §4 and DIAGNOSTIC_SPEC mode/registry rules conflict with T304 context/requirements/acceptance. [Exact conflict](../../../.execution/blockers/PREP-0027-final-audit-conflicts.md) D12-02. | T304 decisions depending on this rule stop; V3-STD/native mode fixtures must follow the eventual amendment. Do not infer a production requires guard, change signature or reuse a code silently. |

[PREP-0027](../../../.execution/reports/PREP-0027.md) records all twenty scenarios,
B01–B30 coverage, actual document checks, open owner decisions and deferred scope.
The audit is complete as preparation; the candidate still has explicit D12-02 and
unselected production policy/adapter/oracle/delegation. Owner review may request
amendments; this does not record acceptance or readiness.
