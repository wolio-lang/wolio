`.blueprint/DOCUMENT_AUTHORITY.md`
# Document authority — revision 3.0 candidate

This register is the entry point for the entire Wolio blueprint. Revision 3.0 is
a pre-implementation freeze candidate across the three-generation roadmap
(`V1 -> V2 -> V3`), not owner acceptance or shipped software.

## 1. Zero-clutter authority rule

In Revision 1.5, all 46 superseded historical draft files (`LANGUAGE_SPEC.md`,
`SCOPE.md`, `WTP_SPEC.md`, historical crate sketches, and `M00-*` drafts) have
been removed from `.blueprint/`. Every file remaining in `.blueprint/` is active for its version, except
explicitly non-normative overviews and superseded historical decision sections.
Those historical sections do not define executable task requirements.

## 2. Binding reading order

1. **Authority & Version Baselines:**
   - This register (`DOCUMENT_AUTHORITY.md`)
   - [ADR-014](01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md): current revision-3.0 candidate changes and compatibility, before retained earlier decisions.
   - [ADR-015](01-architecture/decisions/ADR-015-business-authority-and-machine-trust.md) and [ADR-016](01-architecture/decisions/ADR-016-assurance-ladder-and-formal-claims.md): subsequent candidate trust, assurance-ladder and formal-claim amendments.
   - [ADR-020](01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md): rule for amending existing task contracts versus allocating a genuinely new behavior owner.
   - [ADR-021](01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md): Session 7 four-plane runtime/adapter/business partition, twenty-one operational domain boundaries, and six-pillar financial anti-overclaim rules.
   - [ADR-022](01-architecture/decisions/ADR-022-agent-protocol-and-business-only-interaction.md): Session 8 machine-enforced zero-code-review agent workflow, five-way epistemic partition, human interaction firewall, Context Spine boundary, and counterexample MCTS repair loop.
   - [ADR-011](01-architecture/decisions/ADR-011-product-scope-and-assurance-boundaries.md): Product Scope and Assurance Boundaries
   - [ADR-012](01-architecture/decisions/ADR-012-financial-semantics-and-failure-boundaries.md): Financial Semantics and Failure Boundaries
   - [ADR-013](01-architecture/decisions/ADR-013-systems-ai-extension-boundaries.md): Systems and AI Extension Boundaries
   - [ADR-010](01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md): Vibe-Native Zero-Code Inspection Architecture (7 pillars, Context Spine, and anti-pathology mechanics).
   - [BASELINE-V1.md](BASELINE-V1.md): V1 scope (`M01`–`M07`, core `T001`–`T074` plus optional formal-assurance lane `T075`–`T079`)
   - [BASELINE-V2.md](BASELINE-V2.md): V2 scope (`M08`–`M11`, `T201`–`T216`)
   - [BASELINE-V3.md](BASELINE-V3.md): V3 scope (`M12`–`M15`, `T301`–`T320`)
   - [00-product/PROJECT_COVERAGE.md](00-product/PROJECT_COVERAGE.md): complete V1/V2/V3 capability matrix.
2. **Normative Language, Protocol & Verification Specifications:**
   - V1 Language: [02-specifications/language/CORE_V1.md](02-specifications/language/CORE_V1.md)
   - V2 Language: [02-specifications/language/CORE_V2.md](02-specifications/language/CORE_V2.md)
   - V3 Language: [02-specifications/language/CORE_V3.md](02-specifications/language/CORE_V3.md)
   - Behavioral Contracts: [02-specifications/CONTRACT_DESIGN.md](02-specifications/CONTRACT_DESIGN.md)
   - Semantic Identity & Graph: [02-specifications/SEMANTIC_MODEL.md](02-specifications/SEMANTIC_MODEL.md)
   - Shared CLI, Manifest & Hash Contracts: [02-specifications/INTERFACE_CONTRACTS.md](02-specifications/INTERFACE_CONTRACTS.md)
   - Agent Protocol & Mutation Schema: [02-specifications/protocol/LOCAL_PROTOCOL_V1.md](02-specifications/protocol/LOCAL_PROTOCOL_V1.md), [02-specifications/protocol/MUTATION_SCHEMA_V1.md](02-specifications/protocol/MUTATION_SCHEMA_V1.md), [02-specifications/protocol/APPROVAL_MATRIX_V1.md](02-specifications/protocol/APPROVAL_MATRIX_V1.md), [02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md](02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md), [02-specifications/protocol/AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md](02-specifications/protocol/AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md)
   - Package Manager: [02-specifications/package-manager/PACKAGE_MANAGER_SPEC.md](02-specifications/package-manager/PACKAGE_MANAGER_SPEC.md)
   - Diagnostics & Evidence: [02-specifications/verification/DIAGNOSTIC_SPEC.md](02-specifications/verification/DIAGNOSTIC_SPEC.md), [02-specifications/verification/EVIDENCE_MODEL.md](02-specifications/verification/EVIDENCE_MODEL.md)
   - Assurance levels, formal assessment and proof admission design: [02-specifications/verification/ASSURANCE_MODEL.md](02-specifications/verification/ASSURANCE_MODEL.md)
   - Version Boundaries: [02-specifications/EXTENSION_BOUNDARIES.md](02-specifications/EXTENSION_BOUNDARIES.md)
3. **Implementation, Quality & Delivery:**
   - [03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md](03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)
   - [03-implementation/IMPLEMENTATION_SPECIFICATION_V2.md](03-implementation/IMPLEMENTATION_SPECIFICATION_V2.md)
   - [03-implementation/IMPLEMENTATION_SPECIFICATION_V3.md](03-implementation/IMPLEMENTATION_SPECIFICATION_V3.md)
   - [03-implementation/EXECUTION_TRUST_V1.md](03-implementation/EXECUTION_TRUST_V1.md) and [03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md](03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md)
   - [03-implementation/DELIVERY_POLICY.md](03-implementation/DELIVERY_POLICY.md)
   - [05-quality/ACCEPTANCE_MATRIX.md](05-quality/ACCEPTANCE_MATRIX.md), [05-quality/DEFINITION_OF_DONE.md](05-quality/DEFINITION_OF_DONE.md), [05-quality/RELEASE_CRITERIA.md](05-quality/RELEASE_CRITERIA.md)
   - [06-project-management/DELIVERY_PLAN.md](06-project-management/DELIVERY_PLAN.md), [06-project-management/POST_V1_PLAN.md](06-project-management/POST_V1_PLAN.md), [06-project-management/AI_BUG_TAXONOMY.md](06-project-management/AI_BUG_TAXONOMY.md)
   - [04-tasks/EXECUTION_CONTRACTS.md](04-tasks/EXECUTION_CONTRACTS.md), [04-tasks/task-index.md](04-tasks/task-index.md)
4. **Self-Contained Task Contracts (`04-tasks/`):**
   - Every V1 core task (`T001`–`T074`), optional V1 formal-assurance task (`T075`–`T079`), every V2 task (`T201`–`T216`), and every V3 task (`T301`–`T320`) has its own standalone, self-contained task file (`Tnnn-*.md`) embedding its required crate boundaries, rules, and diagnostic codes.
5. **Informational & Navigation Registers (Non-normative Overviews):**
   - [README.md](README.md): Repository landing page and fast context.
   - [MAP.md](MAP.md): High-level directory and task navigation map.
   - [blueprint.md](blueprint.md): Master philosophy and multi-generation overview.
   - [GLOSSARY.md](GLOSSARY.md): Common terms and definitions.
   - [CHANGELOG.md](CHANGELOG.md): Non-normative history of blueprint revisions.
   - [04-tasks/V1-TASKS.md](04-tasks/V1-TASKS.md), [04-tasks/V2-TASKS.md](04-tasks/V2-TASKS.md), and [04-tasks/V3-TASKS.md](04-tasks/V3-TASKS.md): Milestone task summary indexes (the respective `Tnnn-*.md` files are sole normative sources).

## 3. Revision 1.6 inherited governance

Revision 1.6 incorporates [ADR-010](01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md),
[ADR-009](01-architecture/decisions/ADR-009-unconventional-paradigm-unification.md),
[ADR-008](01-architecture/decisions/ADR-008-multi-version-anti-workaround-roadmap.md),
and [ADR-007](01-architecture/decisions/ADR-007-deterministic-identity-and-gated-automation.md).
Where two normative documents appear to disagree, stop the affected task, record
the exact conflict under `.execution/blockers/`, and resolve it by amendment; do
not choose whichever is convenient. Execution facts are authoritative only in
`.execution/`; document statuses never claim code exists. Owner baseline
acceptance is recorded in `.execution/baseline-acceptance.md` before `T001`.

## 4. ADR-010 Session 3 language amendment (2026-12-02)

CORE_V1/CONTRACT_DESIGN define first-class refinements and fuzz-only optional
clauses; CORE_V2 defines finite pure streams; CORE_V3 defines WASI/WIT and actors.
Affected baselines, task contracts, diagnostic registrations and delivery indexes
are synchronized as part of this language amendment. T320 is allocated to actor
runtime/supervision in M14 and gates T312. Legacy task filenames are retained.

Historical decision sections explicitly marked superseded describe earlier
choices only; they do not restore loops, runtime optional guards, C-glue imports
or handwritten mocks. Session 4's diagnostic/evidence amendment is defined below;
Session 5's reconciliation is recorded in the synchronized baselines, task
contracts, and execution rules. No owner freeze or implementation execution
follows from this amendment.

## 5. ADR-010 Session 4 verification amendment (2026-12-02)

DIAGNOSTIC_SPEC owns root_cause fields, tiers, safe auto-fix ordering and new
MODULE-002/SPINE-001 codes; EVIDENCE_MODEL owns their registry, provenance,
required schema/integration stages and global regression aggregation. ADR-008,
protocol transport, implementation boundaries, affected task contracts and quality
gates are amended together. Historical reports/changelog entries remain historical.
## 6. ADR-010 Session 5 reconciliation (2026-12-03)

BASELINE-V1/V2/V3, EXECUTION_CONTRACTS, task-index, milestone summaries, and the
affected standalone contracts are the synchronized execution surface for the
seven ADR-010 pillars. V1 M04 owns macro-capability envelopes, Context Spine,
MCTS rollback, auto-prune, orphan rejection, and global regression. V2 M09 owns
stream combinators with termination-by-construction; no loop-bound or invariant
verifier is a roadmap dependency. V3 M14 owns schema-driven testing, ephemeral
sandboxes, WASI/WIT components, and actor supervision. Legacy filenames remain
navigation keys where renaming would break links. This is documentation
preparation only and does not imply owner baseline acceptance or implementation.
The registry contains no T045; approval and mutation references resolve to T042
and T044 as recorded in BASELINE-V1 and task-index.

## 7. Revision 1.7 product-scope amendment (2026-12-03)

[ADR-011](01-architecture/decisions/ADR-011-product-scope-and-assurance-boundaries.md)
records the product boundary derived from the owner's foundation brief:
banking/fintech is the immediate priority; routine generated-code review is not
part of the intended workflow; every assurance claim is scoped to an obligation,
enforcer, method, and evidence result; userspace services above an operating
system are a future direction; kernel, driver, and bare-metal support are not
claimed; and AI applications are distinct from future tensor/GPU compilation.
This amendment does not change language, protocol, runtime, ABI, or task
semantics. At revision 1.7, Context Spine schema and publication details remained
deferred; they are now defined by the revision 2.1 amendment below.

## 8. Revision 1.8 verification and release amendment (2026-12-03)

The active verification and delivery rules require every assurance claim to name
its obligation, enforcer, examination method, bound inputs and snapshot, and
result. `CONTRACT_DESIGN` owns production enforcement versus optional fuzz-only
clauses; `EVIDENCE_MODEL` owns provenance, invalidation, trusted components, and
aggregate status; `APPROVAL_MATRIX_V1` and the local protocol own mutation
authorization; and `RELEASE_CRITERIA` owns toolchain release gates. A structurally
valid schema is not a business oracle, and a Critic is not universal proof. Agents
cannot rewrite owner policy or an oracle to make a candidate pass. Missing, stale,
failed, `not_run`, or `unknown` required evidence blocks its gate. Source-change
acceptance, toolchain release, and financial application deployment are separate
decisions; compiler checks do not grant deployment authority. Context Spine
schema/publication details remain deferred to its dedicated amendment.

## 9. Revision 1.9 financial semantics amendment (2026-12-03)

[ADR-012](01-architecture/decisions/ADR-012-financial-semantics-and-failure-boundaries.md)
defines the minimum financial boundary for the fintech priority. `Decimal` remains
unitless fixed-scale 6; currency identity, domain scale, conversion rates and
rounding policy are explicit application/library or adapter inputs. Ledger balance
requires a named production enforcer. Resource transactions roll back only within
the supporting adapter scope; direct network/filesystem/clock/WASI/actor-send
effects are rejected inside a transaction by default. Commit, rollback and
connection-loss outcomes are distinct, retry requires an operation identity and
retention scope, actor restart makes no exactly-once claim, and persisted replay
requires versioned schema/encoding rules. No new keyword, universal money type,
outbox service, or automatic data migration is introduced. Affected baselines,
contracts, acceptance, and evidence rules are synchronized below; owner acceptance
and implementation remain separate.

## 10. Revision 2.0 systems and AI extension amendment (2026-12-03)

[ADR-013](01-architecture/decisions/ADR-013-systems-ai-extension-boundaries.md)
defines the active boundary for future systems and AI work. Wolio semantics and
the checked IR are independent of LLVM and MLIR; backends accept only checked
representations, declare target capabilities, and reject unsupported operations
explicitly without a meaning-changing fallback. Finite streams retain order,
effects, faults, refinement, and observable behavior until a lowering accounts
for them. Value-level equality, canonical iteration/hash/serialization, and
determinism are separated from physical layout and allocator strategy.

Runtime and ABI adapters must state ownership, lifetime, release/drop, error,
capability, and quota rules; CoW/reference counting are not hard-real-time
guarantees. Financial numeric restrictions are versioned scope with an explicit
future extension path, not a permanent ban on other numerics. Current interop is
WASI/WIT only; native OS and GPU adapters require separate target decisions, and
raw pointers/`unsafe` source are not introduced. MLIR remains a workload-triggered
evaluation option, not a dependency. Affected baselines, implementation docs,
acceptance rules, and task contracts are synchronized; no implementation or
owner acceptance follows.

## 11. Revision 2.1 Context Spine and compatibility amendment (2026-12-04)

ADR-010's Session 5 amendment and the synchronized protocol/schema rules adopt
PREP-0009's technical direction. Context Spine schema version 2 is a generated root
index plus deterministic per-module detail files with no fixed token budget. Generations
are identified by the source snapshot, schema version, and sorted detail hashes;
`generated_at` is non-semantic UTC metadata. Publication is staged and atomic, and
partial, mixed, missing, malformed, tampered, or stale generations never count as a
current pass. Generated context is rebuildable output, excluded from its own snapshot
hash, and is neither business metadata nor an authoritative compiler/evidence input.
The prior one-file/2,000-token shape is superseded and unsupported consumers must
reject schema version 2 explicitly. Language, protocol, spine schema, runtime ABI, and
persisted-data schema are separate compatibility scopes; no stable ABI or automatic
persisted-data migration is introduced.

Affected normative surfaces are `LOCAL_PROTOCOL_V1`, `MUTATION_SCHEMA_V1`,
`INTERFACE_CONTRACTS`, `SEMANTIC_MODEL`, `EXTENSION_BOUNDARIES`, `EVIDENCE_MODEL`, V1–V3 baselines,
implementation/quality rules, and task contracts T023, T040, T043, and T044.
This is documentation preparation only; owner baseline acceptance and implementation
remain separate.

## 12. Revision 2.1 Session 6 final audit (2026-12-04)

The final audit found one gate-ordering conflict: M14 transaction runtime/adapter
behavior cannot require native LLVM transaction parity because T314 owns that
lowering after the M15 protocol dependencies. T311 now gates interpreter and
supporting adapter rollback evidence; T314 owns full CORE_V3 native differential
parity. BASELINE-V3 and IMPLEMENTATION_SPECIFICATION_V3 state the same ownership.
This clarification does not add a feature, change language meaning, or record
owner baseline acceptance.

## 13. Revision 3.0 Session 10 candidate integration (2026-12-05)

[ADR-014](01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md)
is the old/new compatibility decision register. Revision 3.0 supersedes the 2.1
documentation candidate for review, with owner acceptance still pending. Sections
4–12 above are dated amendment history, retained where behavior is unchanged;
PREP-0016–0024 are discovery/design history, never a competing normative schema.
The [migration register](06-project-management/REVISION-3-MIGRATION.md) owns
candidate dispositions and lists the authoritative tree, changed authorities,
all old/new task IDs and unresolved product choices. It is not a status ledger.

Session 6 checked-IR and proof architecture is owned by [ADR-019](01-architecture/decisions/ADR-019-checked-ir-proof-architecture.md) and [CHECKED_IR_PROOF_ARCHITECTURE](02-specifications/verification/CHECKED_IR_PROOF_ARCHITECTURE.md), with implementation scope allocated to the optional formal-assurance lane T075–T079. Existing T032/T050/T053/T074 contracts are amended in place with explicit handoffs and exclusions; they are not silently replaced. These records do not claim a verified compiler, proof soundness, or deployment authority.

Additional normative owners delegated within the existing tree:

- [ASSURANCE_INPUTS_V1](02-specifications/ASSURANCE_INPUTS_V1.md) owns closed
  policy/descriptor schema 1 and canonical payload encoding under INTERFACE;
  CONTRACT_DESIGN alone owns their semantics/composition, SEMANTIC_MODEL identity.
- [ASSURANCE_PROTOCOL_V4](02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md)
  owns additional negotiated profile/mutation 4 payload and lifecycle, delegated
  by LOCAL_PROTOCOL_V1/MUTATION_SCHEMA_V1. Legacy profiles 1/2/3 are unchanged
  scopes, not alternative paths to an anchored assurance claim.
- [EXECUTION_TRUST_V1](03-implementation/EXECUTION_TRUST_V1.md) owns host/CI
  principals, installed producer trust, admission, quotas and cleanup. Approval
  policy stays in APPROVAL_MATRIX; evidence results stay in EVIDENCE_MODEL.

This amendment supersedes only the exact stale task prose identified in ADR-014
C10-07 (split semantic crates, M02 clause rejection, T205 loop pointer), and the
predecessor source-only workflow/encoding scope for claims adopting the new
assurance schemas. Source language safety rules, Context Spine schema 2 and
runtime/persisted-data/target boundaries remain. No prior PREP/changelog is erased.
There is no freeze/implementation authorization; sessions 11–12 still audit task
completeness, benchmark design and adversarial readiness before owner review.

## 14. Revision 3.0 Session 11 delivery and evaluation amendment

ADR-014 C11-01/02 reconciles benchmark counts, five fair comparison arms, task
handoffs and stage-specific runtime prerequisites. DELIVERY_PLAN delegates dataset,
run and measurement design to
[BENCHMARK_PLAN](06-project-management/BENCHMARK_PLAN.md); individual tasks retain
scope/dependency ownership, ACCEPTANCE_MATRIX retains fixture-family ownership.
The task-index DAG is a derived navigation view, not another dependency authority.
Historical four-arm designs remain history; no language, protocol, evidence,
Context Spine, ABI, persisted-data or target schema changes. Session 11 is
documentation preparation; Session 12 adversarial readiness audit and owner
acceptance remain pending, with live task states unchanged.

## 15. Revision 3.0 Session 12 adversarial audit

ADR-014 C12-01 reconciles T216 release/clean-install prose with existing finite
streams, negotiated assurance compatibility, current evidence and protected
review authority; A12-01 is an expected regression design. Undefined release-CLI
examples and stale navigation mirrors are corrected without new semantics,
schema, task IDs or dependency edges. REVISION-3-MIGRATION covers every touched
authority/task and retains previous migration history.

[PREP-0027](../.execution/reports/PREP-0027.md) completes the twenty-scenario and
B01–B30 documentation audit. It identifies an unresolved clamp execution-mode/
diagnostic conflict in T304, recorded as ADR-014 C12-02 and
[D12-02](../.execution/blockers/PREP-0027-final-audit-conflicts.md). Dependent
implementation decisions stop until coordinated semantic amendment; no replacement
behavior is inferred. This candidate is available for owner review with explicit
gaps, not declared complete or ready to freeze. Workload/policy/oracle/enforcer,
delegation/data/target choices and owner acceptance remain open as applicable.
No compiler/runtime/evaluation result, Tnnn state change or deployment authority
is asserted by this audit.

## 16. Session 2 trust and responsibility amendment (2026-12-09)

[ADR-015](01-architecture/decisions/ADR-015-business-authority-and-machine-trust.md)
records the explicit old/new trust rules following PREP-0028. Read it alongside
ADR-014 before affected review/authority work. EXECUTION_TRUST_V1 additionally owns
the thirteen actor input/decision/write/evidence/verifier boundaries; approval,
protocol, semantic-input and evidence owners retain their existing authority.
No human code review is part of the product workflow. POST_REVIEW retains protected
business disposition and gate timing, with separate machine technical acceptance.
T073 rename is mechanically validated. C28-03 receives that explicit resolution;
C28-01/02 and D12-02 remain open, so no readiness/freeze claim follows.

ASSURANCE_PROTOCOL_V4 requires business-authority-only-v1 for this strict workflow
without new closed keys or schema versions; unsupported consumers reject the claim.
Proof-verifier is a future trust role, not an implemented checker/new evidence
method. Formal semantics, ladder, artifact/method/status migration and proof task
allocation remain later design. The draft constitution is not adopted wholesale.
The migration register and PREP-0029 list changed paths, compatibility, acceptance
fixture designs and actual documentation checks. Owner acceptance and all Tnnn
states remain unchanged; no implementation, release or deployment is authorized.

## 17. Session 3 assurance-ladder amendment (2026-12-10)

[ADR-016](01-architecture/decisions/ADR-016-assurance-ladder-and-formal-claims.md)
explicitly separates ten assurance methods and nine logical assessment statuses
from existing evidence execution enums. ASSURANCE_MODEL owns obligation-specific
claim/TCB/soundness and formal artifact/verifier admission design. EVIDENCE_MODEL
retains schema 2, trusted collection and aggregation; no formal result is admitted
through legacy static/review or a renamed pass. New formal transport/encoding and
implementation tasks require a later coordinated amendment. T032/T050 handoffs
limit claims without allocating proof support; G1–G5 and human business-only
authority remain. C28-01/02 and D12-02 remain open; PREP-0030 records compatibility
resolution, expected acceptance designs and actual documentation checks. Detailed
semantic categories remain Session 4. No baseline acceptance or Tnnn state changes.


## 18. Session 4 semantic obligation amendment (2026-12-11)

[ADR-017](01-architecture/decisions/ADR-017-semantic-obligation-model.md) and
[SEMANTIC_OBLIGATION_MODEL](02-specifications/SEMANTIC_OBLIGATION_MODEL.md) define
thirteen obligation categories, protected `obl_` revisions, checked-IR discharge
edges, enforcer boundaries, intent-to-gate traceability, and deletion/replacement
invalidation. This is a candidate semantic design only: no syntax, wire schema,
formal encoding, proof kernel, compiler/runtime/adapter/database implementation,
or task/status change follows. The pre-allocation deferral in ADR-016 is superseded
for formal ownership by ADR-019/PREP-0039, which allocate T075–T079; no implementation
or baseline acceptance follows. C28-01/02 and D12-02 remain open.

## 19. Session 5 language assurance amendment (2026-12-12)

[ADR-018](01-architecture/decisions/ADR-018-language-assurance-surface.md) and
[LANGUAGE_ASSURANCE_MODEL](02-specifications/LANGUAGE_ASSURANCE_MODEL.md)
define the candidate language allocation for agent-generated assurance. Existing
V1 refinement/contracts, V2 pure predicates and finite streams, and V3 resource,
transaction, capability, WASI/WIT, actor, property, and provenance constructs
remain the semantic surface. A compiler-derived structured proof obligation is
introduced as semantic design output; no general proof or loop-invariant syntax is
introduced. Static, runtime, adapter/database, and business-policy enforcers
remain distinct. Exact SPO encoding and implementation compatibility remain open within the
allocated T075–T079 lane. No task status, baseline acceptance, implementation, or
release claim changes.

## 20. Session 6 task-amendment clarification (2026-12-15)

[ADR-020](01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md)
is the governing rule for session-driven roadmap changes. Existing contracts are
amended in place when their owned behavior is clarified or handed off. A new task
requires a distinct owner/boundary/lifecycle and must be reconciled across the
authority register, baseline or milestone plan, task index, contract, and PREP
report. Applying this rule, T075–T079 remain a separate optional formal-assurance
lane, while T032/T050/T053/T074 receive explicit in-place handoffs. No status,
baseline acceptance, language meaning, release dependency, or deployment authority
changes follow from this clarification.

## 21. Pre-Session-7 full reconciliation of Sessions 1–6 (PREP-0044, 2026-12-27)

[PREP-0044](../.execution/reports/PREP-0044.md) resolves the remaining Session 5A
and Session 6 alignment gaps across the blueprint and task contracts without
changing any live `Tnnn` status, accepting the baseline, or authorizing
implementation:

- **Crate & IR boundary:** Registers optional crate `crates/wolio-assurance`
  (`M07-F`, `T075`–`T079`) in `IMPLEMENTATION_SPECIFICATION_V1` (strict acyclic
  DAG; core `M01`–`M07` stays 14 crates; `wolio-verify` never imports
  `wolio-assurance`; formal receipts cross `crates/wolio-diagnostics` DTOs after
  Session 9 wire-schema adoption) and aligns `VerifiedWolioIr` (`T050`) versus
  `CheckedWolioIr` (`T075`) across `CHECKED_IR_PROOF_ARCHITECTURE` and contracts.
- **Obligation (`obl_`) & `SPO` ownership:** Assigns `obl_` graph storage to
  `T023`, protected `obl_` normalization/survival to `T036`, and canonical
  `ObligationGraph`/`SPO` (`wolio.spo.v1`)/`CheckedWolioIr` admission to `T075`,
  with explicit V1-core versus version-gated V2/V3 staging in `T075` and `T077`.
- **Self-contained & `ADR-020` compliance:** Upgrades `T075`–`T079` (`M07-F`) to
  full `TASK_TEMPLATE` contracts; completes 10-element `ADR-020` `Revision`
  sections and `Blocks` mirrors on `T023`/`T032`/`T036`/`T050`/`T053`/`T074`;
  synchronizes the five missing Mermaid edges in `task-index.md`, `V1-TASKS.md`
  links, `PROJECT_COVERAGE.md`, `REVISION-3-MIGRATION.md`, and `.execution/task-status.md`
  table structure (`T044` dependency mirror and 3-column rows).
- **Conflict status:** Resolves `C28-01` (explicit scope clarification on `ADR-010`
  closed variants vs state-transition legality) and `C28-02` (`IMPLEMENTATION_SPECIFICATION_V1`
  35 active + 3 retired = 38 reserved keywords per `CORE_V1`) at candidate-design
  level. `D12-02` (`T304` `std::math::clamp` ordinary-mode vs fuzz-only `CONTRACT-002`)
  remains explicitly `OPEN` for coordinated V3 semantic resolution.

With these reconciliations recorded, the documentation gate to Session 7 is open;
Session 9 wire schemas, pinned formal tools, `D12-02`, and owner baseline
acceptance remain explicit open prerequisites.

## 22. Session 7 industrial runtime, financial semantics, and external-world amendment (PREP-0045, 2026-12-28)

[ADR-021](01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md)
and [INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY](03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md)
consolidate the industrial operational boundary without adding source syntax,
wire keys, task IDs, crates, or dependency edges:

- **Four-plane separation (`S7-01`):** Strictly partitions **(1) Language/Compiler**
  (and optional `M07-F` formal checks within declared models), **(2) Runtime &
  Host Admission** (`T025`, `wolio-runtime`), **(3) Adapter / Database / External
  Service & Independent Oracle** (`A10`), and **(4) Human Business Authority**
  (`T046`/`T047`, zero human code review).
- **Twenty-one operational domain contracts (`S7-02`):** Defines non-bypassable
  static, runtime, adapter/database, and business-policy boundaries for resource
  ownership, transaction scope, `rollback`, `rollback_failed` (handle fencing,
  non-pass), `commit`, `commit_unknown` (identity preservation, no failure
  rewrite), retry identity, idempotency (in-flight fencing + retention `H`),
  crash recovery, actor restart, message delivery, supervision, database
  isolation, schema migration, secrets, HTTP/network, filesystem, time (four
  distinct clock roles), WASI/WIT, quotas, and cleanup (`fail` on error, `unknown`
  on ambiguity).
- **Six-pillar financial anti-overclaim contract (`S7-03`):** Prohibits universal
  claims on ledger balance (`saldo ledger`), `exactly-once`, `payment success`,
  `rollback external effect`, `currency policy`, and `reconciliation`. Every
  admissible financial claim requires all six bound pillars—`policy`, `adapter`,
  `durable identity`, `retention rule`, `isolation rule`, and `independent oracle`—
  or remains `unknown`/`not_run`/`blocked`.
- **In-place task synchronization & conflict transparency (`S7-04`):** Existing
  owners `T025`, `T052`, `T205`, `T302`, `T306`, `T308`–`T311`, `T318`, and `T320`
  are amended in place per `ADR-020`. Newly audited documentation conflicts
  `C45-01` (`T302` stale `bounded for loop` prose vs `CORE_V2` finite streams),
  `C45-02` (`T308` vs `CORE_V3` `Actor::Spawn`/`Actor::Send` staging in
  `allowed_effects`), and `C45-03` (`T306` `std::secret::to_bytes` vs `CORE_V3` §3
  module table) are recorded in
  [PREP-0045-runtime-boundary-conflicts](../.execution/blockers/PREP-0045-runtime-boundary-conflicts.md)
  alongside open `D12-02` without silent semantic invention. All `Tnnn` live
  statuses and pending owner baseline acceptance remain unchanged.

## 23. Session 8 agent protocol and business-only human interaction amendment (PREP-0046, 2026-12-28)

[ADR-022](01-architecture/decisions/ADR-022-agent-protocol-and-business-only-interaction.md)
and [AGENT_WORKFLOW_AND_BUSINESS_INTERACTION](02-specifications/protocol/AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md)
consolidate the machine-enforced zero-code-review agent workflow across
`LOCAL_PROTOCOL_V1`, `MUTATION_SCHEMA_V1`, `APPROVAL_MATRIX_V1`,
`ASSURANCE_PROTOCOL_V4`, `DIAGNOSTIC_SPEC`, and `EXECUTION_TRUST_V1` without
adding source syntax, closed wire keys, crates, task IDs, or DAG edges:

- **Ten-stage workflow & five-way epistemic partition (`S8-01`):** Formalizes
  brief ingestion without domain guessing, missing-requirement discovery,
  bounded typed-`Scalar` business questioning with operational consequences, and
  strict separation of `fact` (provenance-bound `closed` inputs), `policy`
  (authenticated `H` requirements/explicit decisions surviving deletion),
  `assumption` (explicit conditional `SPO`/provider premises), `default`
  (`delegated_candidate` active solely under exact active `T046` delegation;
  forbidden for `explicit_required`/`unsafe_to_default`), and `unresolved decision`
  (`WOLIO-ASSURANCE-001` `decision_unresolved`, gate-blocking, zero invented
  fallback constants).
- **Human interaction firewall (`S8-02`):** Mechanically rejects all five
  forbidden asks to humans (reading diffs, inspecting source, choosing code
  patches, approving/waiving failing tests, judging whether code looks safe) and
  restricts `ask_owner`, `assurance.adopt`, `HUMAN_REQUIRED`, `POST_REVIEW`, and
  `G5` prompts strictly to seven Plane-4 categories (`policy`, `business intent`,
  `jurisdiction`, `risk appetite`, `supported capability`, `approval/deployment
  authority`, `business ambiguity resolution`), binding `plan_hash`/`diff_hash`/
  `base_snapshot`/`input_digest`/`authority_epoch` internally while projecting
  business consequences only.
- **Context Spine technical boundary, untrusted proof attempts & MCTS repair (`S8-03`, `S8-04`):**
  Keeps Context Spine schema 2 strictly as rebuildable technical navigation
  output (`WOLIO-SPINE-001` on tamper, `WOLIO-STALE-001` on old snapshot); keeps
  protected policy/oracle/harness stores unaddressable by `wolio.mutation.v1`–`v4`;
  routes untrusted `A` proof attempts either across `crates/wolio-diagnostics`
  DTOs into `T075`→`T076` (once Session 9 formal wire schemas and pinned kernels
  exist) or to `not_run`/`unknown` (`Response.class = "unsupported"`); enforces
  atomic rollback of source/Spine/candidate evidence across counterexample- and
  `root_cause`-driven MCTS repair under `T025` parent quotas; and mandates
  residual-uncertainty disclosure and fail-closed `unsupported` rejection.
- **In-place task synchronization & conflict transparency (`S8-05`):** Existing
  owners `T035`, `T036`, `T040`, `T041`, `T042`, `T043`, `T044`, `T046`, `T047`,
  `T075`, `T211`, and `T313` are amended in place per `ADR-020`. Newly discovered
  documentation conflicts `C46-01` (`MUTATION_SCHEMA_V1` §7 illustrative
  `detail_path` string vs `m-<sha256>.json` rule) and `C46-02` (`LOCAL_PROTOCOL_V1`/
  `T044` MCTS `max_exploration_nodes` default 16 vs `BENCHMARK_PLAN`/`T060`/`T061`/
  `T215`/`T315` `"maximum three repair attempts"` ceiling) are recorded in
  [PREP-0046-agent-protocol-conflicts](../.execution/blockers/PREP-0046-agent-protocol-conflicts.md)
  alongside open `D12-02` and `C45-01`–`C45-03`. All `Tnnn` live statuses and
  pending owner baseline acceptance remain unchanged.
