`.blueprint/MAP.md`
# Blueprint map (Revision 3.0 documentation candidate — V1, V2, and V3)

Revision 3.0 documentation candidate; owner acceptance pending. Zero conflicting historical documents remain.

## 1. Master baselines and authority

1. [Document authority](DOCUMENT_AUTHORITY.md)
2. [Vibe-Native Architecture (ADR-010)](01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md)
3. [Systems and AI extension boundary (ADR-013)](01-architecture/decisions/ADR-013-systems-ai-extension-boundaries.md)
4. [V1 baseline (`M01`–`M07`)](BASELINE-V1.md)
5. [V2 baseline (`M08`–`M11`: streams, collections, Decimal, architecture)](BASELINE-V2.md)
6. [V3 baseline (`M12`–`M15`: `std::*`, WASI FFI, actors, ephemeral sandboxes)](BASELINE-V3.md)
7. [Whole-project coverage](00-product/PROJECT_COVERAGE.md)
8. [Delivery plan](06-project-management/DELIVERY_PLAN.md)
9. [Task index (V1 core `T001`–`T074`, optional assurance `T075`–`T079`, `T201`–`T216`, `T301`–`T320`)](04-tasks/task-index.md)
10. [Acceptance matrix](05-quality/ACCEPTANCE_MATRIX.md)
11. [Ubuntu and agent quickstart](07-ai-context/GETTING_STARTED.md)

## 2. Self-contained task lookup

Every task contract file (`04-tasks/Tnnn-*.md`) and milestone task specification
([V1-TASKS.md](04-tasks/V1-TASKS.md), [V2-TASKS.md](04-tasks/V2-TASKS.md), [V3-TASKS.md](04-tasks/V3-TASKS.md))
embeds its required crate boundaries, rules, and diagnostic codes. Only consult
the normative reference below if an implementation detail needs deeper context:

| Area | Normative specification |
|---|---|
| V1 Lexer, parser, types, runtime | [02-specifications/language/CORE_V1.md](02-specifications/language/CORE_V1.md) + [02-specifications/INTERFACE_CONTRACTS.md](02-specifications/INTERFACE_CONTRACTS.md) |
| V2 Finite streams, collections, `Decimal`, `predicate`, `[architecture]` | [02-specifications/language/CORE_V2.md](02-specifications/language/CORE_V2.md) + [BASELINE-V2.md](BASELINE-V2.md) |
| V3 Standard library `std::*`, `Secret<T>`, schema/sandbox tests, `transaction`, WASI/WIT, actors, `property` fuzzing | [02-specifications/language/CORE_V3.md](02-specifications/language/CORE_V3.md) + [BASELINE-V3.md](BASELINE-V3.md) |
| Contracts, errors, effects, dependencies | [02-specifications/CONTRACT_DESIGN.md](02-specifications/CONTRACT_DESIGN.md) |
| Graph, `sym_`/`req_`/`root_`/`dec_`/`obl_` identity, impact, provenance | [02-specifications/SEMANTIC_MODEL.md](02-specifications/SEMANTIC_MODEL.md) + [02-specifications/SEMANTIC_OBLIGATION_MODEL.md](02-specifications/SEMANTIC_OBLIGATION_MODEL.md) |
| Assurance ladder, SPO projection, checked-IR & proof architecture | [02-specifications/verification/ASSURANCE_MODEL.md](02-specifications/verification/ASSURANCE_MODEL.md) + [02-specifications/LANGUAGE_ASSURANCE_MODEL.md](02-specifications/LANGUAGE_ASSURANCE_MODEL.md) + [02-specifications/verification/CHECKED_IR_PROOF_ARCHITECTURE.md](02-specifications/verification/CHECKED_IR_PROOF_ARCHITECTURE.md) |
| Diagnostics, analyzer `001`–`006`, evidence envelope v3, five release gates, execution trust & runtime boundaries | [02-specifications/verification/DIAGNOSTIC_SPEC.md](02-specifications/verification/DIAGNOSTIC_SPEC.md) + [02-specifications/verification/EVIDENCE_MODEL.md](02-specifications/verification/EVIDENCE_MODEL.md) + [02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md](02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md) + [03-implementation/EXECUTION_TRUST_V1.md](03-implementation/EXECUTION_TRUST_V1.md) + [03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md](03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md) |
| Local agent protocol, AST mutations, risk tiers, business-only workflow | [02-specifications/protocol/LOCAL_PROTOCOL_V1.md](02-specifications/protocol/LOCAL_PROTOCOL_V1.md) + [MUTATION_SCHEMA_V1.md](02-specifications/protocol/MUTATION_SCHEMA_V1.md) + [APPROVAL_MATRIX_V1.md](02-specifications/protocol/APPROVAL_MATRIX_V1.md) + [ASSURANCE_PROTOCOL_V4.md](02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md) + [AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md](02-specifications/protocol/AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md) |
| Git packages, lockfile, SHA-256 cache | [02-specifications/package-manager/PACKAGE_MANAGER_SPEC.md](02-specifications/package-manager/PACKAGE_MANAGER_SPEC.md) |
| Crates, IR/LLVM, formatter, LSP, bug-fix gates, benchmarks & migration | [03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md](03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md) + [03-implementation/DELIVERY_POLICY.md](03-implementation/DELIVERY_POLICY.md) + [06-project-management/BENCHMARK_PLAN.md](06-project-management/BENCHMARK_PLAN.md) + [06-project-management/REVISION-3-MIGRATION.md](06-project-management/REVISION-3-MIGRATION.md) |

Actual progress lives only in `.execution/current-state.md` and `.execution/task-status.md`.
