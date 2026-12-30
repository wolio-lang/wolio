`.blueprint/04-tasks/T042-scope-approval-tiers.md`
# T042: Enforce path/symbol scope, capability policy and risk-tier approvals

| Field | Value |
|---|---|
| Milestone | `M04` |
| Priority | `P0` |
| Depends on | T046 |
| Blocks | T043 |
| Acceptance families | AGENT (deny, traversal, tier, expiry, revocation) |
| Bounded areas | agent (`crates/wolio-agent`) |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T042.md` |

## Objective
Enforce deny-by-default path/symbol scope and capability boundaries, derive the
mandatory `AUTO` / `POST_REVIEW` / `HUMAN_REQUIRED` risk tier from semantic
diffs and impact, and validate owner approval records.

## Authority
- Normative: [LOCAL_PROTOCOL_V1.md](../02-specifications/protocol/LOCAL_PROTOCOL_V1.md), [APPROVAL_MATRIX_V1.md](../02-specifications/protocol/APPROVAL_MATRIX_V1.md), [MUTATION_SCHEMA_V1.md](../02-specifications/protocol/MUTATION_SCHEMA_V1.md), [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md)
- Decision: [ADR-007](../01-architecture/decisions/ADR-007-deterministic-identity-and-gated-automation.md), [ADR-010](../01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `AGENT`, [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V1.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)

## Scope
In scope:
- Path and symbol scope validation (including reference updates from
  rename/move), `..` traversal rejection and symlink-escape rejection.
- Macro-capability policy enforcement against project policy (`[capabilities]` in `wolio.toml`).
- Deterministic risk-tier calculation (`AUTO`, `POST_REVIEW`, `HUMAN_REQUIRED`)
  from the complete plan diff and transitive impact (`APPROVAL_MATRIX_V1`).
- Validation of owner-authored `HUMAN_REQUIRED` approval records (binding,
  single-use, <= 24h UTC expiry, revocation, non-agent-writable location).

Out of scope (owner):
- Staged workspace verification, lock/CAS publication and crash recovery (T043);
  `POST_REVIEW` disposition ledger, analyzer rules and `finalize` (T044).

## Normative requirements
- Default scope and capabilities are deny; deny overrides allow; empty scope
  matches nothing. Scope checks normalized project-relative paths and `sym_`
  IDs before and after planning; `..` traversal, symlink escapes and out-of-scope
  targets or reference updates fail with `WOLIO-SCOPE-001` (LOCAL_PROTOCOL_V1,
  MUTATION_SCHEMA_V1, EVIDENCE_MODEL).
- Tier precedence is `HUMAN_REQUIRED > POST_REVIEW > AUTO` across all operations
  and transitive impact; the agent cannot supply, lower or override the tier
  (LOCAL_PROTOCOL_V1, APPROVAL_MATRIX_V1).
- `AUTO` covers all internal evolutions that remain strictly within the declared
  macro-capability envelope (`[capabilities]` in `wolio.toml`): internal implementation
  edits, private declaration creation/deletion/renaming/moving, internal error variants,
  internal effects/I/O within macro-capabilities, deterministic mechanical auto-pruning,
  and test additions/updates conforming to hermetic schemas (APPROVAL_MATRIX_V1, ADR-010).
- `POST_REVIEW` covers non-breaking additive public declarations (new `pub` operations/types)
  or public module reorganization satisfying `[architecture]` rules that do not break
  existing public callers or escalate macro-capabilities (LOCAL_PROTOCOL_V1, APPROVAL_MATRIX_V1).
- `HUMAN_REQUIRED` is strictly and exclusively triggered by:
  (a) External capability escalation (adding network domains/hosts, expanding filesystem
      roots beyond sandbox, or adding undeclared system/WASI privileges);
  (b) Breaking public API schema changes (deleting public symbols, modifying public
      signatures/types, removing public enum variants, or weakening public contracts);
  (c) Runtime or computational resource budget violations (`timeout_ms`, `max_memory_mb`).
  Deleting tests that are required evidence or attempting unsafe injection/verification bypass
  is rejected regardless of tier (LOCAL_PROTOCOL_V1, APPROVAL_MATRIX_V1, ADR-010).
- `HUMAN_REQUIRED` approval records live outside agent-writable scope, bind to
  exact plan hash, diff hash, base snapshot, capabilities, actor scope and
  approver, are valid for one application only, expire within at most 24 hours,
  and honor revocation. Stale or mismatched snapshot/hash bindings fail with
  `WOLIO-STALE-001`; missing, unauthorized, expired, revoked or reused approvals
  fail with `WOLIO-SCOPE-001` (LOCAL_PROTOCOL_V1, APPROVAL_MATRIX_V1,
  EVIDENCE_MODEL).
- Owner policy, schema expectations, and verification oracles are protected
  inputs. Candidate implementation mutations cannot edit, weaken, replace, or
  hide them to obtain a pass. A separately authorized change changes its hash and
  invalidates dependent evidence and approvals.

## Acceptance criteria
Positive and boundary:
- [ ] `AUTO`, `POST_REVIEW` and `HUMAN_REQUIRED` tiers are derived deterministically according to `APPROVAL_MATRIX_V1`
- [ ] Highest tier across a multi-operation plan and its transitive impact wins
- [ ] Private declarations, internal error variants, and internal effects within capability envelope classify as `AUTO`
- [ ] Valid owner approval bound to exact plan hash, diff hash and base snapshot authorizes one `HUMAN_REQUIRED` plan

Rejection and failure:
- [ ] Out-of-scope symbol/path edits, `..` path traversal and symlink escapes fail with `WOLIO-SCOPE-001`
- [ ] Agent attempts to supply or downgrade approval tier, or write approval records, are rejected
- [ ] External capability escalation, breaking public API changes, or public contract weakening without owner approval fail with `WOLIO-SCOPE-001`
- [ ] Deleting required test evidence is rejected at every tier
- [ ] Weakening or substituting a business oracle/policy is rejected or treated as a separately authorized input mutation with invalidation
- [ ] Expired (> 24h), revoked, reused or hash/snapshot-mismatched approvals are rejected (`WOLIO-SCOPE-001` / `WOLIO-STALE-001`)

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
Evidence: `.execution/reports/T042.md` with scope, tier and approval fixtures.

## Dependencies and open items
- Depends on: T046; blocks: T043.
- Open: none.

## Revision 3.0 candidate integration

Consume T046 protected event/approval service. Own existing three-trigger tier classification, exact signed plan/diff/base/input/epoch and single-use ≤24h validation. Private high-risk repair in unchanged policy may stay AUTO with stronger required evidence. Authority adoption/execution/deployment are separate checks; no trigger fourth or self-approval. Test wrong role/tenant/revoked/expired/reused records and policy tamper.

Authority: [ADR-014](../01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md),
[CONTRACT_DESIGN](../02-specifications/CONTRACT_DESIGN.md),
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md),
[ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md).
These are required fixture designs, not executed evidence; status remains solely
in `.execution/task-status.md`.

## Revision 3.0 Session 8 protected-store scope firewall and non-waiver tier enforcement (`ADR-020` / `ADR-022`)

- **Prior boundary:** Deny-by-default path/symbol/capability scope checks, deterministic `AUTO` / `POST_REVIEW` / `HUMAN_REQUIRED` tier derivation over the three triggers, and single-use `<=24h` `T046` approval token validation.
- **New boundary:** Enforces §§4–5.2 of `AGENT_WORKFLOW_AND_BUSINESS_INTERACTION` (`S8-02`, `S8-03`): guarantees protected `T046` policy anchors, assurance descriptors, independent oracles, review ledgers, and verification harnesses remain completely unaddressable by any `scope.paths` / `scope.symbols` mutation (`WOLIO-SCOPE-001` / `WOLIO-ANALYZER-001`); computes `HUMAN_REQUIRED > POST_REVIEW > AUTO` strictly over the post-Auto-Prune AST diff and transitive `T033` impact closure without adding a fourth trigger; validates cryptographic `wolio.mutation-approval.v4` tokens binding `plan_hash`, `diff_hash`, `base_snapshot`, capability/schema/quota delta, `Scope`, `input_digest`, `policy_ref`, and `authority_epoch` (where `H` approved business consequences only, never diffs/code); and unconditionally rejects required-test deletion or failing-test waivers across every tier.
- **Owner:** `T042` (`crates/wolio-agent` scope, macro-capability, tier-derivation, and approval-validation service).
- **Excluded owner:** Does not mint or sign approvals/policies (`T046`), render business prompts (`T047`), publish CAS workspace commits (`T043`), aggregate evidence (`T032`), or manage `POST_REVIEW` disposition consumption and MCTS repair (`T044`).
- **Dependency:** Depends on `T046`; blocks `T043` (unchanged).
- **Diagnostic/response:** `WOLIO-SCOPE-001` on out-of-scope/protected-store targets, `..`/symlink escapes, required-test deletion, or missing/expired/revoked/reused/wrong-scope approvals; `WOLIO-STALE-001` on snapshot/hash/epoch drift.
- **Evidence:** Deterministic tier-classification receipts, capability/schema/quota delta bindings, and single-use token validation logs.
- **Acceptance impact:** Adds `S8-06` (unconditional rejection of required-test deletion and failing-test waiver tokens) and `S8-08` (business-consequence-bound `HUMAN_REQUIRED` token verification over exact hashes/epochs) to `AGENT` (`A10-07`, `S2-09`).
- **Prerequisites:** Accepted revision-3.0 baseline and `T046`.
- **Compatibility rule:** Preserves `APPROVAL_MATRIX_V1` three-trigger hierarchy, `<=24h` single-use mutation-approval TTL (separate from business decision lifetimes), and closed profile-4 approval bindings. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-022](../01-architecture/decisions/ADR-022-agent-protocol-and-business-only-interaction.md), [AGENT_WORKFLOW_AND_BUSINESS_INTERACTION](../02-specifications/protocol/AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T042` (`crates/wolio-agent` scope, Macro-Capability envelope, and risk-tier gate).
- **Excluded owner:** Plan parsing (`T041`), protected controller signing/storage (`T046`), staged publication (`T043`), dialogue formatting (`T047`), and MCTS/`finalize` (`T044`).
- **Semantic scope:** Deny-by-default path/symbol scope enforcement (blocking `..`/symlinks and protected policy/oracle/review/harness stores), Macro-Capability envelope checks, 3-trigger risk-tier classification (`AUTO`, `POST_REVIEW`, `HUMAN_REQUIRED`), and `T046` approval-token verification.
- **Diagnostic/response:** Emits `WOLIO-SCOPE-001` (unauthorized path/symbol, traversal/symlink, protected-store write, tier bypass, invalid/expired/revoked approval), `WOLIO-STALE-001`, and `WOLIO-ANALYZER-001` (test/obligation deletion).
- **Evidence:** Scope-denial, tier-classification, and token-validation fixture transcripts recorded in `.execution/reports/T042.md`.
- **Positive acceptance:** Internal evolutions within Macro-Capability envelopes classify `AUTO`; non-breaking public additions classify `POST_REVIEW`; external capability/breaking-public-API/quota triggers pass with exact single-use `<=24h` `T046` approval tokens.
- **Negative acceptance:** Path traversal/symlinks, writes targeting protected policy/oracle/review/harness paths (`S9-03`, `S9-12`), missing/expired/revoked/reused approvals, and deleting required tests at any tier (`S8-06`) fail.
- **Limitations:** Policy/scope authorization gate only; even a valid `HUMAN_REQUIRED` token never waives a failing static check, test, fuzz counterexample, or evidence obligation.
- **External prerequisites:** Accepted Revision 3.0 baseline, `T046`, and provisioned `T046` authority keys.
- **Dependency:** Depends on: `T046`; blocks: `T043`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
