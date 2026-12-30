`.blueprint/04-tasks/T041-typed-plans-ast-diffs.md`
# T041: Implement typed mutation plans, canonical AST diffs and identity links

| Field | Value |
|---|---|
| Milestone | `M04` |
| Priority | `P0` |
| Depends on | T040 |
| Blocks | T046 |
| Acceptance families | AGENT (plan, raw-text rejection, old/new ID mapping) |
| Bounded areas | agent (`crates/wolio-agent`), semantic |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T041.md` |

## Objective
Validate typed AST mutation plans under `MUTATION_SCHEMA_V1`, render canonical
comment-preserving Wolio source, compute canonical AST diff hashes and produce
explicit old/new `sym_` provenance mappings for renames and moves.

## Authority
- Normative: [LOCAL_PROTOCOL_V1.md](../02-specifications/protocol/LOCAL_PROTOCOL_V1.md), [MUTATION_SCHEMA_V1.md](../02-specifications/protocol/MUTATION_SCHEMA_V1.md), [SEMANTIC_MODEL.md](../02-specifications/SEMANTIC_MODEL.md), [INTERFACE_CONTRACTS.md](../02-specifications/INTERFACE_CONTRACTS.md)
- Decision: [ADR-007](../01-architecture/decisions/ADR-007-deterministic-identity-and-gated-automation.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `AGENT`, [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V1.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)

## Scope
In scope:
- Full `MUTATION_SCHEMA_V1` validation for `create_declaration`,
  `replace_implementation`, `replace_contract`, `rename_symbol`, `move_symbol`,
  `add_test` and `delete_symbol`.
- Plan hash (`wolio.mutation.v1`) and canonical AST diff (`wolio.ast-diff.v1`)
  computation.
- Deterministic AST-to-source renderer preserving unrelated declarations and
  comments, followed by frontend/semantic re-checking.
- Atomic reference updates and explicit old/new `sym_` provenance pairs for
  `rename_symbol` and `move_symbol`.

Out of scope (owner):
- Scope, capability and approval-tier enforcement (T042); staged workspace lock
  and transactional `apply`/journal recovery (T043); analyzer rules, review
  disposition and `finalize` (T044).

## Normative requirements
- `plan` requires non-empty `intent`, `operations` (1..256), `scope` (`paths`,
  `symbols`) and `capabilities`, with maximum AST depth 128. Every operation has
  `kind`, `target` (omitted only for `create_declaration`), `expected_old_hash`
  (null only for create) and typed `payload` (MUTATION_SCHEMA_V1).
- Payloads encode CORE_V1 AST nodes either as structured JSON objects or as
  canonical Wolio source code strings (`code: string`) parsed server-side by
  `wolio-parser` into validated AST fragments; arbitrary file writes, unprincipled
  line/regex diff patches, byte offsets, and modifying code outside declared target
  symbols remain strictly forbidden (LOCAL_PROTOCOL_V1, MUTATION_SCHEMA_V1).
- `create_declaration` requires a vacant semantic key in an existing module;
  `add_test` targets the tested operation and requires a vacant test identity;
  other operations verify `expected_old_hash` against the target's normalized
  declaration hash (MUTATION_SCHEMA_V1).
- The renderer outputs canonical CORE_V1 syntax (rendering Int `MIN` as unary
  minus over `9223372036854775808` and `unit` as `unit()`), preserves unrelated
  source and comments, never invents `requires`/`ensures` or widens
  `effects`/`dependencies`/`errors`, and re-runs parse/semantic checks on the
  resulting graph (LOCAL_PROTOCOL_V1, MUTATION_SCHEMA_V1).
- Plan hash uses length-prefixed `wolio.mutation.v1`, `base_snapshot` and
  canonical JSON `params`. Canonical AST diff is a byte-sorted array of
  `{id, before, after}` normalized AST entries hashed with `wolio.ast-diff.v1`
  (MUTATION_SCHEMA_V1, INTERFACE_CONTRACTS).
- `rename_symbol` and `move_symbol` move an operation and its implementation
  together, update resolved references across the plan, and return explicit
  old/new `sym_` identity pairs bound to base/result snapshots
  (LOCAL_PROTOCOL_V1, MUTATION_SCHEMA_V1, SEMANTIC_MODEL).
- Plan and diff hashes exclude generated Context Spine files. If the semantic graph changes, the plan stages a rebuilt schema-versioned root/detail generation; generated output is never accepted as mutation input or evidence by itself.

## Acceptance criteria
Positive and boundary:
- [ ] Typed payload round-trips succeed for every CORE_V1 declaration, contract, pattern, type and expression production
- [ ] Canonical plan hashes and `wolio.ast-diff.v1` diff vectors are deterministic and independent of request ID or formatting
- [ ] `rename_symbol` and `move_symbol` update references atomically and emit explicit old/new `sym_` links
- [ ] Renderer preserves unrelated declarations and comments in modified modules

Rejection and failure:
- [ ] Raw source strings, text patches, byte offsets, spans, unknown tags/fields or > 256 operations / > 128 AST depth are rejected
- [ ] Occupied semantic keys on create, mismatched `expected_old_hash`, conflicting operations in one plan or unavailable imports are rejected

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
Evidence: `.execution/reports/T041.md` with typed payload round-trip, rejection and canonical diff fixtures.

## Dependencies and open items
- Depends on: T040; blocks: T046.
- Open: none.


Session 3 AST parity: nominal declarations store an optional refinement constraint
(parameter/body in V1, named predicate in V2). Preserve the immediate base type,
constraint hash and nominal identity across AST/code payloads. Empty optional
requires/ensures arrays mean absent fuzz-only clauses. Test same-representation
distinct domain wrappers as valid and colliding resolved identities as invalid.

## Revision 3.0 candidate integration

Support mutation schema 4 with language-1 typed body and normalized assurance-binding refs. T211/T313 enable later body versions; negotiation does not enable future syntax. Normalize/prune before binding plan/diff/input/epoch. Source repair cannot adopt policy/oracle or erase protected obligations. Business interpretation is not a micro-AST review request.

Authority: [ADR-014](../01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md),
[CONTRACT_DESIGN](../02-specifications/CONTRACT_DESIGN.md),
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md),
[ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md).
These are required fixture designs, not executed evidence; status remains solely
in `.execution/task-status.md`.

## Revision 3.0 Session 8 structured plan boundary, post-prune binding, and patch-prompt exclusion (`ADR-020` / `ADR-022`)

- **Prior boundary:** `MUTATION_SCHEMA_V1` and `wolio.mutation.v4` (language-1) typed AST / server-parsed `{code: string}` plan validation, comment-preserving source rendering, canonical `wolio.ast-diff.v1` hashing, and `sym_` rename/move provenance links.
- **New boundary:** Enforces Stage 5 and §5.1 of `AGENT_WORKFLOW_AND_BUSINESS_INTERACTION` (`S8-02`, `S8-03`): restricts typed AST nodes and server-parsed canonical `{code: string}` payloads strictly to machine `plan` requests (rejecting raw whole-file strings, unified line/regex diffs, byte offsets, unallocated formal-proof keys, and any attempt to embed `{code: string}` or AST hunks as human-selectable patch options); computes `plan_hash`, `ast_diff_hash`, and `wolio.mutation.v4` `assurance_binding` (`{policy_ref, contract_set_digest, required_set_digest, input_digest, authority_epoch}`) strictly over the post-normalization candidate while excluding generated Context Spine files; and preserves protected `req_`/`root_`/`obl_` requirements when `delete_symbol` removes a source declaration or test.
- **Owner:** `T041` (`crates/wolio-agent` plan/diff/renderer service, consuming `wolio-parser` and `wolio-semantic`).
- **Excluded owner:** Does not classify approval tiers or validate tokens (`T042`), host protected policy/adoption (`T046`), present business questions (`T047`), publish CAS transactions (`T043`), run MCTS repair (`T044`), or enable V2/V3 AST mutation bodies (`T211`/`T313`).
- **Dependency:** Depends on `T040`; blocks `T046` (unchanged).
- **Diagnostic/response:** `WOLIO-SYNTAX-001` on malformed JSON, non-canonical keys, raw patch strings, >256 operations, >128 AST depth, or unparsed code; `WOLIO-RESOLVE-001`/`WOLIO-TYPE-001` on invalid rendered graph; `WOLIO-FEATURE-001` on higher-version syntax in language-1 mode.
- **Evidence:** Deterministic `plan_hash`, `wolio.ast-diff.v1` vectors, old/new `sym_` provenance pairs, and normalized `assurance_binding` digests.
- **Acceptance impact:** Adds `S8-05` (code/AST patch payload exclusion outside `plan`) and `S8-09` (structured AST/`{code: string}` parity, raw-patch rejection, and normalized binding determinism) to `AGENT`.
- **Prerequisites:** Accepted revision-3.0 baseline and `T040`.
- **Compatibility rule:** Closed `wolio.mutation.v1` and `wolio.mutation.v4` language-1 schemas, `CORE_V1`, and `sym_` hashing remain unchanged. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-022](../01-architecture/decisions/ADR-022-agent-protocol-and-business-only-interaction.md), [AGENT_WORKFLOW_AND_BUSINESS_INTERACTION](../02-specifications/protocol/AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T041` (`crates/wolio-agent` typed plan/AST-diff validator, `crates/wolio-semantic` identity/type resolution).
- **Excluded owner:** JSONL transport (`T040`), protected authority signing (`T046`), scope/tier approval checks (`T042`), CAS staging/publication (`T043`), MCTS/Auto-Prune (`T044`), and V2/V3 protocol extensions (`T211`, `T313`).
- **Semantic scope:** Validation of closed `wolio.mutation.v1` and `wolio.mutation.v4` plans (`1..256` typed AST or server-parsed `{code: string}` operations, depth `<= 128`), canonical `plan_hash` / `wolio.ast-diff.v1` computation, atomic reference updates, and old/new `sym_` provenance pairs.
- **Diagnostic/response:** Emits `WOLIO-SYNTAX-001` (invalid `{code: string}`/raw patch), `WOLIO-RESOLVE-001`/`WOLIO-TYPE-001` (invalid target/AST), and `WOLIO-FEATURE-001` (higher-version nodes); rejects raw patches and code-bearing `assurance.propose` payloads (`S8-05`).
- **Evidence:** Canonical `plan_hash`, `wolio.ast-diff.v1`, and `sym_` provenance fixture transcripts in `.execution/reports/T041.md`.
- **Positive acceptance:** Equivalent AST and `{code: string}` payloads produce bit-identical `plan_hash` and `wolio.ast-diff.v1` with atomic rename/move reference updates and `sym_` lineage.
- **Negative acceptance:** Raw line/regex/byte-offset patches, unallocated proof keys inside closed `v1`/`v4`, depth/operation limit breaches, and `{code: string}` sent into human dialogue proposals (`S8-05`, `S8-09`) are rejected before staging.
- **Limitations:** Pure plan/diff validation only; computing a valid `plan_hash` never authorizes scope access, modifies files, or waives tests.
- **External prerequisites:** Accepted Revision 3.0 baseline and completed `T040`.
- **Dependency:** Depends on: `T040`; blocks: `T046`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
