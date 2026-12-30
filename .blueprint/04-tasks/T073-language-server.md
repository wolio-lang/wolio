`.blueprint/04-tasks/T073-language-server.md`
# T073: Implement incremental Language Server Protocol (`wolio lsp`) and safe rename

| Field | Value |
|---|---|
| Milestone | `M07` |
| Priority | `P0` |
| Depends on | T072 |
| Blocks | T074 |
| Acceptance families | TOOL (editor) |
| Bounded areas | LSP (`crates/wolio-lsp`), semantic/query, CLI (`crates/wolio-cli`) |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T073.md` |

## Objective
Provide `wolio lsp` over stdio supporting incremental document sync,
diagnostics, hover, go-to-definition, find-references and version-checked
workspace rename with explicit old/new `sym_` identity mappings.

## Authority
- Normative: [DELIVERY_POLICY.md](../03-implementation/DELIVERY_POLICY.md) (M07 services), [SEMANTIC_MODEL.md](../02-specifications/SEMANTIC_MODEL.md), [INTERFACE_CONTRACTS.md](../02-specifications/INTERFACE_CONTRACTS.md), [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `TOOL`, [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V1.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)

## Scope
In scope:
- `wolio lsp` JSON-RPC server lifecycle (`initialize`, `initialized`,
  `shutdown`, `exit`).
- In-memory overlay for open/unsaved document buffers and incremental document
  updates without mutating disk files.
- Diagnostics, hover (signatures, contracts, nominal types, `sym_` IDs),
  go-to-definition and find-references backed by the shared semantic snapshot
  model.
- Workspace rename emitting mechanically validated versioned edits plus explicit
  old/new `sym_` identity provenance mappings, rejecting stale document versions.

Out of scope (owner):
- Release binary archive packaging and installation verification (T074).

## Normative requirements
- LSP supports `initialize`/`shutdown`, incremental document updates,
  diagnostics, hover, definition, references and rename using the same semantic
  snapshot model as the CLI and agent protocol (DELIVERY_POLICY,
  IMPLEMENTATION_SPECIFICATION_V1).
- Unsaved editor buffers never overwrite disk files or pollute on-disk project
  caches (DELIVERY_POLICY, ACCEPTANCE_MATRIX).
- Rename emits a mechanically validated workspace edit including explicit old/new
  `sym_` identity mappings (moving an operation and its implementation together and
  updating resolved references); stale document versions reject edit generation
  or application (DELIVERY_POLICY, SEMANTIC_MODEL).

## Acceptance criteria
Positive and boundary:
- [ ] `initialize`/`shutdown`, incremental edits, diagnostics, hover, definition and references match compiler semantic queries
- [ ] Workspace rename updates all resolved references across modules and attaches the old/new `sym_` identity mapping
- [ ] Unsaved buffer edits remain isolated in memory with zero disk writes

Rejection and failure:
- [ ] Rename requests against stale document versions or producing duplicate/reserved names are rejected
- [ ] Attempting to rename builtin types/constructors or read-only external package symbols is rejected

Completion:
- [ ] Common gates in EXECUTION_CONTRACTS pass
- [ ] No semantics beyond the cited authority; no unrelated changes
- [ ] Report written under the EXECUTION_CONTRACTS report contract

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Evidence: `.execution/reports/T073.md` with LSP session, unsaved-buffer isolation and stale-version rename fixtures.

## Dependencies and open items
- Depends on: T072; blocks: T074.
- Open: none.

## Session 2 review clarification

[ADR-015](../01-architecture/decisions/ADR-015-business-authority-and-machine-trust.md)
resolves “reviewed” as machine validation of versioned edits and identity/reference
preservation. No human source/diff/implementation review is an acceptance step.
[ACCEPTANCE_MATRIX](../05-quality/ACCEPTANCE_MATRIX.md) S2-11 checks that boundary;
public compatibility/capability changes retain APPROVAL_MATRIX business authority
and technical gates. Rename behavior, dependencies and live status are unchanged.

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T073` (`crates/wolio-lsp`, `crates/wolio-semantic` query layer, `crates/wolio-cli` `wolio lsp`).
- **Excluded owner:** Formatter (`T072`), V1 release packaging (`T074`), agent JSONL mutation protocol (`T040`–`T044`), and V2/V3 LSP parity (`T214`, `T314`).
- **Semantic scope:** Stdio Language Server Protocol (`wolio lsp`) supporting incremental document sync, live diagnostics, hover, go-to-definition, references, and mechanically validated versioned workspace rename with explicit old/new `sym_` identity mappings (`C28-03` / `ADR-015`: zero human source/diff review).
- **Diagnostic/response:** Surfaces compiler diagnostics from `T002`–`T044` without introducing new `WOLIO-*` codes; rejects stale document versions and invalid rename targets cleanly via LSP error responses.
- **Evidence:** LSP integration test logs covering incremental sync, hover/def/refs, mechanically validated versioned rename (`S2-11`), and stale-version rejection in `.execution/reports/T073.md`.
- **Positive acceptance:** Incremental edits isolate unsaved buffers from disk, report exact diagnostics/hover/definitions/references, and compute mechanically validated versioned rename edits preserving `sym_` provenance.
- **Negative acceptance:** Stale document versions, invalid/colliding rename targets, and attempts to leak unsaved buffer state to disk or require human code-review approval for rename (`S2-11`) are rejected.
- **Limitations:** Editor/IDE query and mechanical-rename boundary only; LSP diagnostics never replace `T032` evidence aggregation, `T044` `finalize`, or `G4`/`G5` release gates.
- **External prerequisites:** Accepted Revision 3.0 baseline and completed `T072`.
- **Dependency:** Depends on: `T072`; blocks: `T074`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
