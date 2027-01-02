`.blueprint/DOCUMENT_AUTHORITY.md`
# Document authority — revision 4.0 candidate

This register is the entry point for the entire Wolio blueprint. Revision 4.0
(in active multi-session preparation starting at Session 1 / `PREP-0051`,
superseding the unfrozen Revision 3.0 candidate) is a pre-implementation freeze
candidate across the four-generation roadmap (`V1 -> V2 -> V3 -> V4`), not owner
acceptance or shipped software. During Sessions 1–9 of the Revision 4.0 overhaul,
[00-product/PRODUCT_CONSTITUTION.md](00-product/PRODUCT_CONSTITUTION.md) and
[ADR-026](01-architecture/decisions/ADR-026-four-generation-deductive-and-baremetal-architecture.md)
govern the target four-generation architecture while downstream language, proof,
runtime, implementation, and standalone `Tnnn` task contracts are amended in
staged order (gated by mandatory Session 5A reconciliation before Session 6).

## 1. Zero-clutter authority rule

In Revision 1.5, all 46 superseded historical draft files (`LANGUAGE_SPEC.md`,
`SCOPE.md`, `WTP_SPEC.md`, historical crate sketches, and `M00-*` drafts) have
been removed from `.blueprint/`. Every file remaining in `.blueprint/` is active for its version, except
explicitly non-normative overviews and superseded historical decision sections.
Those historical sections do not define executable task requirements.

## 2. Binding reading order

1. **Authority & Version Baselines:**
   - This register (`DOCUMENT_AUTHORITY.md`)
   - [00-product/PRODUCT_CONSTITUTION.md](00-product/PRODUCT_CONSTITUTION.md): **Wolio Product Constitution (Version 2)** — supreme normative constitutional principles across `V1`–`V4` (Zero-Code-Review Firewall, Bicameral Epistemic Isolation, Formal-to-Business Consequence Witnessing, Machine-Authored Deductive & Binary Assurance, 4-Plane Non-Substitution, and Fail-Closed Execution Profiles; closes `C50-03` constitution adoption).
   - [ADR-026](01-architecture/decisions/ADR-026-four-generation-deductive-and-baremetal-architecture.md): **Master Revision 4.0 Architecture (`V1 -> V2 -> V3 -> V4`)** — in-workspace minimal proof kernel (`crates/wolio-kernel`) + untrusted SMT certificate replay + Proof-Driven Guard Erasure, unified `linear`/`affine` + `Region` memory across `managed` and `freestanding` profiles, Dual-Projection `.wol` + `.wolio/cas/` Merkle DAG, Typed Algebraic Effects, Secrecy Lattice, and dual verified ISA model (`riscv64` + `x86_64`), amending `ADR-011`, `ADR-013`, `ADR-018`, `ADR-019`, `EXTENSION_BOUNDARIES.md`, and `PROJECT_COVERAGE.md`.
   - [ADR-014](01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md): inherited revision-3.0 candidate workflow changes and compatibility, before retained earlier decisions (where unamended by `ADR-026` and subsequent Revision 4.0 ADRs).
   - [ADR-015](01-architecture/decisions/ADR-015-business-authority-and-machine-trust.md) and [ADR-016](01-architecture/decisions/ADR-016-assurance-ladder-and-formal-claims.md): subsequent candidate trust, assurance-ladder and formal-claim amendments.
   - [ADR-020](01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md): rule for amending existing task contracts versus allocating a genuinely new behavior owner.
   - [ADR-021](01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md): Session 7 four-plane runtime/adapter/business partition, twenty-one operational domain boundaries, and six-pillar financial anti-overclaim rules.
   - [ADR-022](01-architecture/decisions/ADR-022-agent-protocol-and-business-only-interaction.md): Session 8 machine-enforced zero-code-review agent workflow, five-way epistemic partition, human interaction firewall, Context Spine boundary, and counterexample MCTS repair loop.
   - [ADR-023](01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md): Session 9 unified 18-field evidence envelope (`wolio.evidence-envelope` v3), coordinated `M07-F` formal wire schemas, five industrial release/activation gates, six-signal non-sufficiency firewall, and `S9-01`–`S9-12` adversarial acceptance fixtures.
   - [ADR-024](01-architecture/decisions/ADR-024-professional-vibe-coding-benchmark-and-success-metrics.md): Session 10 professional vibe-coding benchmark redesign (`BENCHMARK_PLAN` `r4`), nineteen metrics (`M01`–`M19`), seven-arm fair comparison (`WC`, `WD`, `GO`, `RUST`, `TS`, `SPARK`, `OAC`) plus optional `WF` (`M07-F`) and `OAC-TS` strata, `C46-02` budget harmonization (`max_candidate_evaluations = 16`), anti-diagnostic-proxy (`B-RULE-01`), Five-Artifact Pre-Claim Freeze Gate (`B-RULE-02`), and `S10-01`–`S10-12` acceptance designs.
   - [ADR-025](01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md): Session 11 consolidated 10-category roadmap migration (`REVISION-3-MIGRATION.md`), 12-element contract completeness across all 78 tasks (`T001`–`T079`, `T201`–`T216`, `T301`–`T320`), candidate resolutions of `C45-01`, `C45-02`, `C46-01`, and `C49-01`, and explicit quarantine of open V3 semantic conflicts `D12-02` and `C45-03`.
   - [ADR-011](01-architecture/decisions/ADR-011-product-scope-and-assurance-boundaries.md): Product Scope and Assurance Boundaries
   - [ADR-012](01-architecture/decisions/ADR-012-financial-semantics-and-failure-boundaries.md): Financial Semantics and Failure Boundaries
   - [ADR-013](01-architecture/decisions/ADR-013-systems-ai-extension-boundaries.md): Systems and AI Extension Boundaries
   - [ADR-010](01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md): Vibe-Native Zero-Code Inspection Architecture (7 pillars, Context Spine, and anti-pathology mechanics).
   - [BASELINE-V1.md](BASELINE-V1.md): V1 scope (`M01`–`M07`; Revision 4.0 promotions scheduled across Sessions 2–4 & 5A/9)
   - [BASELINE-V2.md](BASELINE-V2.md): V2 scope (`M08`–`M11`; Revision 4.0 recursion/generics/region amendments scheduled Session 4 & 5A/9)
   - [BASELINE-V3.md](BASELINE-V3.md): V3 scope (`M12`–`M15`; Revision 4.0 algebraic-effect/linearity/secrecy amendments scheduled Session 5 & 5A/9)
   - Planned V4 baseline (`BASELINE-V4.md`, `M16`–`M19`, freestanding bare-metal, verified kernels/drivers, constant-time cryptography, and `riscv64`/`x86_64` ISA verification: scheduled Session 6 after mandatory Session 5A gate)
   - [00-product/PROJECT_COVERAGE.md](00-product/PROJECT_COVERAGE.md): complete V1/V2/V3/V4 capability matrix.
2. **Normative Language, Protocol & Verification Specifications:**
   - V1 Language: [02-specifications/language/CORE_V1.md](02-specifications/language/CORE_V1.md)
   - V2 Language: [02-specifications/language/CORE_V2.md](02-specifications/language/CORE_V2.md)
   - V3 Language: [02-specifications/language/CORE_V3.md](02-specifications/language/CORE_V3.md)
   - Behavioral Contracts: [02-specifications/CONTRACT_DESIGN.md](02-specifications/CONTRACT_DESIGN.md)
   - Semantic Identity & Graph: [02-specifications/SEMANTIC_MODEL.md](02-specifications/SEMANTIC_MODEL.md)
   - Shared CLI, Manifest & Hash Contracts: [02-specifications/INTERFACE_CONTRACTS.md](02-specifications/INTERFACE_CONTRACTS.md)
   - Agent Protocol & Mutation Schema: [02-specifications/protocol/LOCAL_PROTOCOL_V1.md](02-specifications/protocol/LOCAL_PROTOCOL_V1.md), [02-specifications/protocol/MUTATION_SCHEMA_V1.md](02-specifications/protocol/MUTATION_SCHEMA_V1.md), [02-specifications/protocol/APPROVAL_MATRIX_V1.md](02-specifications/protocol/APPROVAL_MATRIX_V1.md), [02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md](02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md), [02-specifications/protocol/AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md](02-specifications/protocol/AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md)
   - Package Manager: [02-specifications/package-manager/PACKAGE_MANAGER_SPEC.md](02-specifications/package-manager/PACKAGE_MANAGER_SPEC.md)
   - Diagnostics & Evidence: [02-specifications/verification/DIAGNOSTIC_SPEC.md](02-specifications/verification/DIAGNOSTIC_SPEC.md), [02-specifications/verification/EVIDENCE_MODEL.md](02-specifications/verification/EVIDENCE_MODEL.md), [02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md](02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md)
   - Assurance levels, formal assessment and proof admission design: [02-specifications/verification/ASSURANCE_MODEL.md](02-specifications/verification/ASSURANCE_MODEL.md)
   - Version Boundaries: [02-specifications/EXTENSION_BOUNDARIES.md](02-specifications/EXTENSION_BOUNDARIES.md)
3. **Implementation, Quality & Delivery:**
   - [03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md](03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)
   - [03-implementation/IMPLEMENTATION_SPECIFICATION_V2.md](03-implementation/IMPLEMENTATION_SPECIFICATION_V2.md)
   - [03-implementation/IMPLEMENTATION_SPECIFICATION_V3.md](03-implementation/IMPLEMENTATION_SPECIFICATION_V3.md)
   - [03-implementation/EXECUTION_TRUST_V1.md](03-implementation/EXECUTION_TRUST_V1.md) and [03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md](03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md)
   - [03-implementation/DELIVERY_POLICY.md](03-implementation/DELIVERY_POLICY.md)
   - [05-quality/ACCEPTANCE_MATRIX.md](05-quality/ACCEPTANCE_MATRIX.md), [05-quality/DEFINITION_OF_DONE.md](05-quality/DEFINITION_OF_DONE.md), [05-quality/RELEASE_CRITERIA.md](05-quality/RELEASE_CRITERIA.md)
   - [06-project-management/DELIVERY_PLAN.md](06-project-management/DELIVERY_PLAN.md), [06-project-management/BENCHMARK_PLAN.md](06-project-management/BENCHMARK_PLAN.md), [06-project-management/POST_V1_PLAN.md](06-project-management/POST_V1_PLAN.md), [06-project-management/AI_BUG_TAXONOMY.md](06-project-management/AI_BUG_TAXONOMY.md)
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

## 24. Session 9 evidence envelope, release gates, and industrial acceptance amendment (PREP-0047, 2026-12-29)

[ADR-023](01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md)
and [EVIDENCE_AND_RELEASE_ACCEPTANCE](02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md)
deliver the coordinated evidence, formal wire-schema, and industrial release
amendment without adding source syntax, crates, task IDs, CLI subcommands, or
DAG edges:

- **Coordinated formal & industrial wire schemas (`S9-01`):** Preserves closed
  `policy: 1, contract: 1, evaluator: 1, evidence: 2` untouched (`S3-13` intact)
  and defines coordinated `wolio.evidence-envelope` (`schema_version: 3`),
  16-group `wolio.assurance-input.v3`, `policy: 2` / `contract: 2` / `evaluator: 2`,
  `wolio.checked-ir.v1`, `wolio.spo.v1`, `wolio.assurance-artifact.v1`,
  `wolio.verifier-receipt.v1`, and `wolio.release-gate-receipt.v1` as pure leaf
  DTOs in `crates/wolio-diagnostics` (`T035`), negotiated explicitly in
  `ASSURANCE_PROTOCOL_V4` (`T040`, features `"evidence-envelope-v3"` and
  `"formal-assurance-v1"`). `wolio-verify` (`T032`) remains sole normalizer/
  aggregator and never imports `wolio-assurance`.
- **Eighteen-field Evidence Envelope & 24-trigger invalidation (`S9-02`):**
  Binds obligation (`obl_` + `spo_ref`), requirement (`req_`/intrinsic),
  decision (`dec_` + `authority_epoch`), contract (`sym_` + attachment set),
  enforcer (Plane 1–4 + installed all-path dominance `Ref`), method (`A01`–`A10`
  1-to-1 ceiling), isolated producer (`!= A`, `T025` receipt), pinned toolchain,
  target, adapter (incl. 6-pillar financial binding), input snapshot, independent
  policy/oracle (`O != A`), source/IR digests (`source`, `semantic_graph`,
  `obligation_graph`, `verified_ir`, `checked_ir`, `target_artifact`),
  discriminated `proof_artifact` (`T076` receipt mandatory) / `test_artifact`
  (`valid > 0` & `cleanup_receipt_ref` mandatory), structured `status`
  (`{execution, assessment, static_check}`), mandatory non-empty `limitations`,
  and 24 closed `invalidation_causes`.
- **Five industrial release gates, six-signal firewall & `S9-01`–`S9-12` (`S9-03`, `S9-04`):**
  Separates `toolchain_release` (`G4-TOOLCHAIN`), `package_release` (`G4-PACKAGE`),
  `generated_application_acceptance` (`G2`/`G3`), `production_adapter_activation`
  (`G5-ADAPTER`), and `financial_deployment` (`G5-FINANCIAL`); prevents any gate
  from opening merely on `cargo test`, compiler pass, fuzz pass, schema pass,
  Critic agreement, or plausible-looking code; and specifies twelve adversarial
  acceptance fixtures (`S9-01`–`S9-12`).
- **In-place task synchronization & conflict transparency (`S9-05`):** Twenty-four
  existing owners (`T025`, `T032`, `T035`, `T036`, `T040`, `T043`, `T044`, `T046`,
  `T053`, `T070`, `T071`, `T074`, `T075`–`T079`, `T216`, `T309`, `T311`, `T312`,
  `T315`, `T318`, `T320`) and the index/milestone/implementation/delivery
  registers (`task-index`, `V1-TASKS`–`V3-TASKS`, `IMPLEMENTATION_SPECIFICATION_V1`,
  `DELIVERY_POLICY`, `DELIVERY_PLAN`, `PROJECT_COVERAGE`) are synchronized per
  `ADR-020`. Newly audited conflicts `C47-01` (schema-1 `Requirement.gates` /
  `EVIDENCE_MODEL` schema-2 `Gate.role` boundary) and `C47-02` (`T315` `POST_REVIEW`
  wording and `T053` `M05` release-artifact prose vs protected `T046` disposition
  and `M05` independence) are recorded in
  [PREP-0047-evidence-release-conflicts](../.execution/blockers/PREP-0047-evidence-release-conflicts.md)
  alongside open `D12-02`, `C45-01`–`C45-03`, and `C46-01`–`C46-02`. All `Tnnn`
  live statuses and pending owner baseline acceptance remain unchanged.

## 25. Session 10 professional vibe-coding benchmark and success-metrics amendment (PREP-0048, 2026-12-29)

[ADR-024](01-architecture/decisions/ADR-024-professional-vibe-coding-benchmark-and-success-metrics.md)
and redesigned [BENCHMARK_PLAN](06-project-management/BENCHMARK_PLAN.md) (`r4`)
re-anchor Wolio's evaluation around zero-code-review professional vibe coding
without adding language syntax, diagnostic codes, wire keys, crates, task IDs,
or DAG edges:

- **Nineteen mandatory metrics (`S10-01`):** Defines closed, non-gameable
  formulas over independent pre-frozen denominators for `M01`–`M19` (`business
  requirement coverage`, `necessary`/`unnecessary`/`repeated questions`,
  `policy preservation`, `obligation preservation`, `proof success`,
  `safe fallback to runtime enforcement`, 3-table `false positive` and
  `false negative`, `escaped defect`, `repair safety`, `evidence completeness`,
  `unknown handling`, right-censored `time to accepted result`, pinned-price
  `token/tool cost`, 5-counter `human decision count`, `zero code-review
  requirement`, and `unsupported capability honesty`).
- **Seven-arm fair comparison (`S10-02`, `C48-01`):** Supersedes 5-arm `r3`
  (`250`/`1,200`/`1,500`) with 7-arm `r4` (`WC`, `WD`, `GO`, `RUST`, `TS`,
  `SPARK` [pinned `GNAT`/`GNATprove`], and `OAC` [best-practice standard
  coding-agent loop on strict Rust]: `M06` `350`, `M11` `1,680`, `M15` `2,100`
  primary runs) plus optional non-blocking `formal-r4` (`WF` consuming `M07-F`
  `T075`–`T079` via `T032` once pinned kernels exist) and `OAC-TS` sensitivity
  strata, retaining `T034` `M03` descriptive pilot (`36` mandatory runs) and
  preserving historical `r3` and 4-arm counts as dated history.
- **Resolution of `C46-02` & anti-gaming gates (`S10-03`–`S10-05`, `C48-02`):**
  Resolves `C46-02` by keeping `T034` at `3` linear CLI repairs while
  harmonizing all `M06`/`M11`/`M15` `r4` arms on equal
  `max_candidate_evaluations = 16` (matching `T044` `max_exploration_nodes = 16`),
  `600s` active wall-clock budget, frozen numeric `max_tokens`/`max_tool_calls`,
  and `T025` parent-inclusive quotas; codifies `B-RULE-01` (raw diagnostic
  counts forbidden as correctness metrics), `B-RULE-02` (Five-Artifact Pre-Claim
  Freeze Gate over `corpus`, `oracle`, `held-out`, `budget`, and `evidence
  provenance`), conjunctive non-regression improvement criteria (`C48-02`), and
  twelve benchmark acceptance fixtures (`S10-01`–`S10-12`).
- **In-place task synchronization & conflict transparency:** Eight existing
  task contracts (`T034`, `T044`, `T060`–`T063`, `T215`, `T315`) are amended in
  place per `ADR-020`. [PREP-0048-benchmark-conflicts](../.execution/blockers/PREP-0048-benchmark-conflicts.md)
  records the candidate resolutions of `C46-02`, `C48-01`, and `C48-02` while
  preserving open `D12-02`, `C45-01`–`C45-03`, and `C46-01`. No corpus, run,
  measured victory, `Tnnn` status change, or owner baseline acceptance follows.

## 26. Session 11 roadmap, task-contract completeness, and Revision 3.0 migration amendment (PREP-0049, 2026-12-29)

[ADR-025](01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md)
and the consolidated Session 11 section of
[REVISION-3-MIGRATION](06-project-management/REVISION-3-MIGRATION.md) finalize
the pre-audit migration register from the predecessor Revision 2.1 baseline
(68 tasks / 69 edges) to the Revision 3.0 architecture (78 tasks / 88 edges)
without deleting history, altering live `Tnnn` statuses, or claiming owner
baseline acceptance:

- **Ten-category migration ledger (`S11-01`):** Consolidates retained features,
  rewritten/superseded features, zero milestone moves for existing V1–V3
  language features, zero invalidated task IDs (preserving 7 legacy filenames
  as stable navigation keys), 10 Revision 3.0 task additions (`T025`, `T035`,
  `T036`, `T046`, `T047`, plus optional `M07-F` `T075`–`T079`; zero tasks
  added beyond 78; vendor banking/DB/chain adapters kept external), exact
  `69 → 77 → 88` DAG edge delta, 5 new acceptance families (`32` total) + `108`
  expected adversarial/conformance fixture designs, complete `47`-code
  diagnostic registry (`43` active + `4` retired), multi-axis evidence/formal
  wire schemas, and the four-category external prerequisite ledger.
- **Candidate resolution of non-semantic drift (`S11-02`) & open V3 quarantine (`S11-03`):**
  Resolves `C45-01` (`T302` `Stream::fold`), `C45-02` (`T308` 11 `CORE_V3` §5
  effects + `T320` actor runtime), `C46-01` (`MUTATION_SCHEMA_V1` §7
  `m-<sha256>.json`), and `C49-01` (mirror/index cleanup) strictly against
  existing normative specs with zero invented semantics, while preserving
  genuine V3 semantic conflicts `D12-02` (`T304` `clamp`) and `C45-03` (`T306`
  `std::secret::to_bytes`) explicitly `OPEN` in
  [PREP-0049-session11-migration-audit](../.execution/blockers/PREP-0049-session11-migration-audit.md).
- **12-element task-contract completeness (`S11-04`–`S11-06`):** All `78/78`
  standalone task contracts explicitly state `objective`, `implementing owner`,
  `excluded owner`, `authority`, `semantic scope`, `diagnostic/response`,
  `evidence`, `positive acceptance`, `negative acceptance`, `limitations`,
  `external prerequisites`, and exact `dependency` while preserving `T001`
  `BLOCKED`, `T002`–`T320` `PLANNED`, and pending owner baseline acceptance
  untouched. Session 12 may execute its adversarial audit and assemble the
  draft owner review package, keeping the package explicitly pending resolution
  of `D12-02`, `C45-03`, owner choices, and owner baseline acceptance.

## 27. Session 12 final adversarial audit and Draft Owner Review Package (PREP-0050, 2026-12-30)

[PREP-0050](../.execution/reports/PREP-0050.md) completes the Session 12
adversarial audit of the rewritten Revision 3.0 blueprint across fourteen
mandatory threat scenarios (`A12R-01`–`A12R-14`: deleted requirement, weakened
oracle, tautological proof, unauthorized policy change, stale evidence, solver
false confidence, proof-vs-source IR mismatch, `exactly-once` without durable
identity, weak database isolation, actor restart after external effect,
meaning-changing target fallback, human forcing `pass` without valid business
decision, fuzz pass with failed production invariant, and locally valid but
business-wrong code) and assembles the 13-section
[Draft Owner Review Package](../.execution/proposals/OWNER_REVIEW_PACKAGE_REV3.md):

- **Verified structural integrity:** Re-verifies `78/78` registered tasks,
  `88/88` immediate DAG edges, `0` cycles, `0` `Depends on`/`Blocks` mismatches,
  `0` `UNALLOCATED` toolchain tasks, `78/78` 12-element contract completeness,
  and `0` broken relative links across all active `.blueprint/` files without
  adding syntax, wire keys, diagnostic codes, crates, task IDs, or DAG edges.
- **Newly discovered `OPEN` conflicts quarantined in
  [PREP-0050-session12-adversarial-audit-conflicts](../.execution/blockers/PREP-0050-session12-adversarial-audit-conflicts.md):**
  - **`C50-01` (`OPEN` — `T312`):** `property` `where` unsatisfiability
    (`x > 10 && x < 5` line 80 `WOLIO-CONTRACT-001` vs line 55 `unknown` /
    `valid == 0`).
  - **`C50-02` (`OPEN` — `T035`/`T032`/`T076`/`T078`/`T311`):** Closed 20-token
    `DIAGNOSTIC_SPEC` `WOLIO-ASSURANCE-001..003` `reason` mapping for `S9-01`
    invalid certificates and `S9-09`/`S9-10` `commit_unknown`/teardown
    uncertainty, plus explicit quantifier-free restriction on
    `wolio.verifier-receipt.v1` `non_vacuous_domain: "not_required"`.
  - **`C50-03` (`OPEN` — Governance):** Normative adoption decision for the
    12-principle Product Constitution draft (`PREP-0028`) and updating
    `.execution/baseline-acceptance.md` from Revision 2.1 pending to Revision 3.0.
- **Honest freeze status:** With **4 technical conflicts (`D12-02`, `C45-03`,
  `C50-01`, `C50-02`)**, **1 governance item (`C50-03`)**, and open owner
  product/budget/license/formal-tool/adapter choices unresolved, the Draft Owner
  Review Package is explicitly **NOT complete, NOT frozen, and NOT
  implementation-ready**. All 78 live `Tnnn` states (`T001` `BLOCKED`, 77
  `PLANNED`) and `.execution/baseline-acceptance.md` remain untouched.

## 28. Revision 4.0 Session 1 — Product Constitution v2, C50-03 governance closure, and four-generation architecture (PREP-0051, 2027-01-02)

[PREP-0051](../.execution/reports/PREP-0051.md),
[PRODUCT_CONSTITUTION.md](00-product/PRODUCT_CONSTITUTION.md) (Product
Constitution v2), and
[ADR-026](01-architecture/decisions/ADR-026-four-generation-deductive-and-baremetal-architecture.md)
initiate the Revision 4.0 architectural overhaul (`V1 -> V2 -> V3 -> V4`) while
preserving 100% of Revision 3.0's 13-actor epistemic isolation, protected
`req_`/`root_`/`obl_`/oracle survival, Context Spine v2+, 4-plane
non-substitution, 6-pillar financial rules, non-laundering evidence lattice, and
`G1`–`G5` gate separation:

- **Normative adoption of Product Constitution v2 (`C50-03` constitution item
  closed):** Promotes and expands the historical `PREP-0028` draft into
  [00-product/PRODUCT_CONSTITUTION.md](00-product/PRODUCT_CONSTITUTION.md)
  (14 articles covering the Zero-Code-Review Firewall across code/math/proof/IR/
  assembly, Plane-4 human domain authority, Bicameral Epistemic Isolation,
  Formal-to-Business Consequence Witnessing, `wolio-kernel` + untrusted SMT
  certificate replay, `.wol` + `.wolio/cas/` Dual-Projection Merkle DAG, unified
  `linear`/`affine` + `Region` memory, Proof-Driven Runtime Guard Erasure across
  `managed` and `freestanding` profiles, Secrecy Lattice + `riscv64`/`x86_64`
  ISA binary verification, 4-Plane Non-Substitution, and non-substitutable
  industrial gates including `G5-FREESTANDING-KERNEL` and `G5-CRYPTO-MODULE`).
  Formal owner baseline acceptance in `.execution/baseline-acceptance.md` remains
  strictly separate and `pending` (untouched) until owner review of the completed
  Revision 4.0 package (`OWNER_REVIEW_PACKAGE_REV4.md` in Session 10).
- **Master four-generation architecture (`ADR-026`):** Amends
  [ADR-011](01-architecture/decisions/ADR-011-product-scope-and-assurance-boundaries.md),
  [ADR-013](01-architecture/decisions/ADR-013-systems-ai-extension-boundaries.md),
  [EXTENSION_BOUNDARIES.md](02-specifications/EXTENSION_BOUNDARIES.md), and
  [PROJECT_COVERAGE.md](00-product/PROJECT_COVERAGE.md) to revoke the exclusion
  of bare-metal, OS kernels/drivers, and verified constant-time cryptography,
  defining clean non-colliding boundaries across **V1 (`M01`–`M07`)**, **V2
  (`M08`–`M11`, promoting `X9-03` lawful generics & adding `decreases` recursion)**,
  **V3 (`M12`–`M15`, full `linear`/`affine` + `Region` & Typed Algebraic Effects)**,
  and **V4 (`M16`–`M19`, `#[profile(freestanding, no_alloc, no_panic)]`,
  deterministic physical layouts, linear hardware/MMIO/DMA/interrupt capabilities,
  `ConstantTimeSecret<T>` closing `X9-05`, and `crates/wolio-isa-model` for
  `riscv64` + `x86_64`)**.
- **Strict Session 1 staging & honest open gaps:** Per Session 1 rules and
  `ADR-020`, **zero individual `Tnnn-*.md` task contracts are modified in Session 1**
  (task allocation is gated at mandatory Session 5A and executed in Session 9).
  Inherited technical conflicts remain explicitly **`OPEN`** for their assigned
  technical sessions without silent semantic invention: `C50-02` (Session 3) and
  `D12-02`, `C45-03`, `C50-01` (Session 5). All 78 live `Tnnn` statuses (`T001`
  `BLOCKED`, 77 `PLANNED`) and `.execution/baseline-acceptance.md` remain untouched.
