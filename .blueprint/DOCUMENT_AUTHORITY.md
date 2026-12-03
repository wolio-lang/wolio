`.blueprint/DOCUMENT_AUTHORITY.md`
# Document authority — revision 1.6

This register is the entry point for the entire Wolio blueprint. Revision 1.6 is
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
   - [ADR-010](01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md): Vibe-Native Zero-Code Inspection Architecture (7 pillars, Context Spine, and anti-pathology mechanics).
   - [BASELINE-V1.md](BASELINE-V1.md): V1 scope (`M01`–`M07`, `T001`–`T074`)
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
   - Agent Protocol & Mutation Schema: [02-specifications/protocol/LOCAL_PROTOCOL_V1.md](02-specifications/protocol/LOCAL_PROTOCOL_V1.md), [02-specifications/protocol/MUTATION_SCHEMA_V1.md](02-specifications/protocol/MUTATION_SCHEMA_V1.md), [02-specifications/protocol/APPROVAL_MATRIX_V1.md](02-specifications/protocol/APPROVAL_MATRIX_V1.md)
   - Package Manager: [02-specifications/package-manager/PACKAGE_MANAGER_SPEC.md](02-specifications/package-manager/PACKAGE_MANAGER_SPEC.md)
   - Diagnostics & Evidence: [02-specifications/verification/DIAGNOSTIC_SPEC.md](02-specifications/verification/DIAGNOSTIC_SPEC.md), [02-specifications/verification/EVIDENCE_MODEL.md](02-specifications/verification/EVIDENCE_MODEL.md)
   - Version Boundaries: [02-specifications/EXTENSION_BOUNDARIES.md](02-specifications/EXTENSION_BOUNDARIES.md)
3. **Implementation, Quality & Delivery:**
   - [03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md](03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)
   - [03-implementation/IMPLEMENTATION_SPECIFICATION_V2.md](03-implementation/IMPLEMENTATION_SPECIFICATION_V2.md)
   - [03-implementation/IMPLEMENTATION_SPECIFICATION_V3.md](03-implementation/IMPLEMENTATION_SPECIFICATION_V3.md)
   - [03-implementation/DELIVERY_POLICY.md](03-implementation/DELIVERY_POLICY.md)
   - [05-quality/ACCEPTANCE_MATRIX.md](05-quality/ACCEPTANCE_MATRIX.md), [05-quality/DEFINITION_OF_DONE.md](05-quality/DEFINITION_OF_DONE.md), [05-quality/RELEASE_CRITERIA.md](05-quality/RELEASE_CRITERIA.md)
   - [06-project-management/DELIVERY_PLAN.md](06-project-management/DELIVERY_PLAN.md), [06-project-management/POST_V1_PLAN.md](06-project-management/POST_V1_PLAN.md), [06-project-management/AI_BUG_TAXONOMY.md](06-project-management/AI_BUG_TAXONOMY.md)
   - [04-tasks/EXECUTION_CONTRACTS.md](04-tasks/EXECUTION_CONTRACTS.md), [04-tasks/task-index.md](04-tasks/task-index.md)
4. **Self-Contained Task Contracts (`04-tasks/`):**
   - Every V1 task (`T001`–`T074`), every V2 task (`T201`–`T216`), and every V3 task (`T301`–`T320`) has its own standalone, self-contained task file (`Tnnn-*.md`) embedding its required crate boundaries, rules, and diagnostic codes.
5. **Informational & Navigation Registers (Non-normative Overviews):**
   - [README.md](README.md): Repository landing page and fast context.
   - [MAP.md](MAP.md): High-level directory and task navigation map.
   - [blueprint.md](blueprint.md): Master philosophy and multi-generation overview.
   - [GLOSSARY.md](GLOSSARY.md): Common terms and definitions.
   - [CHANGELOG.md](CHANGELOG.md): Non-normative history of blueprint revisions.
   - [04-tasks/V1-TASKS.md](04-tasks/V1-TASKS.md), [04-tasks/V2-TASKS.md](04-tasks/V2-TASKS.md), and [04-tasks/V3-TASKS.md](04-tasks/V3-TASKS.md): Milestone task summary indexes (the respective `Tnnn-*.md` files are sole normative sources).

## 3. Revision 1.6 governance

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
