`.blueprint/04-tasks/T040-agent-envelopes-replay.md`
# T040: Implement local agent JSONL transport, query methods and replay log

| Field | Value |
|---|---|
| Milestone | `M04` |
| Priority | `P0` |
| Depends on | T034 |
| Blocks | T041 |
| Acceptance families | AGENT (versions, query, replay) |
| Bounded areas | agent (`crates/wolio-agent`), CLI (`crates/wolio-cli`) |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T040.md` |

## Objective
Serve the local stdin/stdout JSON-lines protocol (`wolio agent`) with request
validation, snapshot-checked `inspect`/`impact`/`verify` queries, and
append-only idempotent request replay under `.wolio-log/`.

## Authority
- Normative: [LOCAL_PROTOCOL_V1.md](../02-specifications/protocol/LOCAL_PROTOCOL_V1.md), [MUTATION_SCHEMA_V1.md](../02-specifications/protocol/MUTATION_SCHEMA_V1.md) (canonical encoding and limits), [INTERFACE_CONTRACTS.md](../02-specifications/INTERFACE_CONTRACTS.md), [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `AGENT`, [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V1.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)

## Scope
In scope:
- `wolio agent` local JSON-lines loop over stdin/stdout (no network listener).
- Request envelope validation (`protocol_version: 1`, `request_id`, `method`,
  `base_snapshot`, `params`) and 1 MiB line limit.
- Snapshot-checked `inspect`, `impact` and `verify` protocol methods reusing
  M03 services, plus Context Spine query (`inspect` with `kind: "context_spine"`) returning the schema-versioned root/detail generation.
- Append-only `.wolio-log/` request/response ledger and `request_id` replay/
  conflict detection.

Out of scope (owner):
- `plan` payload validation, AST rendering and canonical diffs (T041); scope and
  approval tier enforcement (T042); staged `apply` and crash recovery (T043);
  `finalize`, MCTS state rollback repair and review ledger (T044).

## Normative requirements
- Transport is local UTF-8 JSON-lines over stdin/stdout under the invoking OS
  user; no HTTP server or remote auth exists in V1 (LOCAL_PROTOCOL_V1).
- Every request requires `protocol_version: 1`, non-empty `request_id`,
  `method` (`inspect`, `impact`, `plan`, `apply`, `verify`, `finalize`),
  `base_snapshot` and object `params`; lines over 1 MiB UTF-8, duplicate JSON
  keys, floats, unknown fields, unknown versions or unknown methods fail before
  any mutation (LOCAL_PROTOCOL_V1, MUTATION_SCHEMA_V1).
- Every response repeats `protocol_version` and `request_id` and contains
  exactly one of `result` or `error` (`code`, `message`, `diagnostics`)
  (LOCAL_PROTOCOL_V1).
- Query and verification requests require `base_snapshot` to match the current
  project snapshot and fail with `WOLIO-STALE-001` on mismatch
  (LOCAL_PROTOCOL_V1, EVIDENCE_MODEL).
- Append-only JSONL records are persisted under `.wolio-log/`, excluded from
  the source snapshot hash, and omit secret values. Repeating a `request_id`
  with an identical canonical payload replays the recorded response; repeating a
  `request_id` with a changed payload fails explicitly (LOCAL_PROTOCOL_V1,
  SEMANTIC_MODEL).

## Acceptance criteria
Positive and boundary:
- [ ] Valid `inspect`, `impact`, `verify`, and Context Spine (`inspect` with `kind: "context_spine"`) requests over JSONL return deterministic results matching CLI services; spine responses identify one schema version, snapshot, generation, and complete detail-hash set
- [ ] Repeated `request_id` with identical payload replays the recorded response from `.wolio-log/`
- [ ] `.wolio-log/` entries do not alter the project source snapshot hash

Rejection and failure:
- [ ] Unknown `protocol_version`, unknown `method`, unknown fields, duplicate keys or lines > 1 MiB are rejected before mutation
- [ ] Mismatched `base_snapshot` on queries fails with `WOLIO-STALE-001`
- [ ] Repeated `request_id` with a modified payload is rejected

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
Evidence: `.execution/reports/T040.md` with AGENT envelope and replay fixtures.

## Dependencies and open items
- Depends on: T034; blocks: T041.
- Open: none.

## Revision 3.0 candidate integration

Own profile-4 negotiate/consumer/schema/feature validation and historical receipt transport per ASSURANCE_PROTOCOL_V4 alongside unchanged legacy profile 1. Full assurance dialogue dispatch is T047, authority endpoint T046. Reject old consumer, partial/mismatched response and request-ID payload mismatch; replay must not re-execute tests/effects or claim current eligibility.

Authority: [ADR-014](../01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md),
[CONTRACT_DESIGN](../02-specifications/CONTRACT_DESIGN.md),
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md),
[ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md).
These are required fixture designs, not executed evidence; status remains solely
in `.execution/task-status.md`.

## Session 2 trust handoff and acceptance

For ADR-015's strict trust workflow require negotiated business-authority-only-v1
per ASSURANCE_PROTOCOL_V4. Reject unsupported feature without weakening claim or
adding legacy wire keys. S2-10 validates negotiation only; T047 owns presentation.

Authority: [ADR-015](../01-architecture/decisions/ADR-015-business-authority-and-machine-trust.md),
[ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md),
[APPROVAL_MATRIX](../02-specifications/protocol/APPROVAL_MATRIX_V1.md),
[ACCEPTANCE_MATRIX](../05-quality/ACCEPTANCE_MATRIX.md) S2 designs, not executed checks.
No task ID, dependency, milestone or live status change.

## Revision 3.0 Session 8 strict negotiation, Context Spine query boundary, and `C46-01` pointer (`ADR-020` / `ADR-022`)

- **Prior boundary:** Local stdin/stdout JSONL transport (`protocol_version: 1` and profile-4 `negotiate` with `business-authority-only-v1`), snapshot-checked `inspect`/`impact`/`verify` queries (including `inspect(context_spine)`), and idempotent `.wolio-log/` replay.
- **New boundary:** Anchors Stage 1–2 of `AGENT_WORKFLOW_AND_BUSINESS_INTERACTION` §§2 & 5.3 (`S8-03`, `S8-04`): enforces fail-closed rejection (`Response.class = "unsupported"`) on unnegotiated profile-4 features, weaker-profile downgrade retries, or unknown protocol/schema versions before any staging; serves `inspect` (`kind: "context_spine"`) strictly as a technical schema-2 compiler projection (`.wolio/context-spine.json` + `.wolio/context/modules/m-<sha256>.json`, never business policy, epistemic authority, or test/proof pass evidence); and keeps `.wolio-log/` replay strictly historical without re-executing effects or asserting current gate eligibility. Preserves open documentation example conflict `C46-01` (`MUTATION_SCHEMA_V1` §7 illustrative `detail_path` string vs normative `m-<sha256>.json` rule) in `.execution/blockers/PREP-0046-agent-protocol-conflicts.md` without silent historical erasure.
- **Owner:** `T040` (`crates/wolio-agent` transport/negotiation/replay loop, `crates/wolio-cli`).
- **Excluded owner:** Does not parse/diff mutation plans (`T041`), host protected authority/adoption (`T046`), classify risk tiers (`T042`), stage/publish CAS transactions (`T043`), present business dialogue (`T047`), or generate Context Spine files / run MCTS repair (`T044`).
- **Dependency:** Depends on `T034`; blocks `T041` (unchanged).
- **Diagnostic/response:** `WOLIO-STALE-001` on `base_snapshot` mismatch; `WOLIO-SPINE-001` on malformed/tampered consumed Context Spine; schema/envelope rejection and `Response.class = "unsupported"` on unnegotiated features or version mismatch.
- **Evidence:** Deterministic JSONL request/response and replay audit entries in `.wolio-log/` (secret-redacted and excluded from `project_snapshot`).
- **Acceptance impact:** Adds `S8-10` (Context Spine technical-only query & `SPINE-001`/`STALE-001` separation) and `S8-14` (fail-closed `unsupported` negotiation/downgrade rejection) to `AGENT` (`S2-10`, `S3-13`).
- **Prerequisites:** Accepted revision-3.0 baseline and completed `M03` (`T034`).
- **Compatibility rule:** Legacy `protocol_version: 1`, profile 4, and Context Spine schema 2 remain closed and unchanged. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-022](../01-architecture/decisions/ADR-022-agent-protocol-and-business-only-interaction.md), [AGENT_WORKFLOW_AND_BUSINESS_INTERACTION](../02-specifications/protocol/AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md), [PREP-0046-agent-protocol-conflicts](../../.execution/blockers/PREP-0046-agent-protocol-conflicts.md).

## Revision 3.0 Session 9 coordinated `evidence: 3` and `formal-assurance-v1` profile-4 negotiation (`ADR-020` / `ADR-023`)

- **Prior boundary:** JSONL transport for `protocol_version: 1` and `ASSURANCE_PROTOCOL_V4` (`protocol_version: 4`, `schemas: {command:2, diagnostic:2, policy:1, contract:1, evaluator:1, evidence:2, mutation:4, spine:2}`, `business-authority-only-v1`), `inspect(context_spine)`, and historical `.wolio-log/` replay.
- **New boundary:** Extends `ASSURANCE_PROTOCOL_V4` `negotiate` validation under `EVIDENCE_AND_RELEASE_ACCEPTANCE` §1.2 (`S9-01`, `S9-05`) to admit exactly two coordinated profile-4 `schemas` tuples: (1) the retained core non-formal tuple (`policy:1, contract:1, evaluator:1, evidence:2`, 6-role `Gate.role` per `C47-01`) and (2) the Session 9 industrial/formal tuple (`policy:2, contract:2, evaluator:2, evidence:3` requiring `"business-authority-only-v1"` and `"evidence-envelope-v3"`, plus `"formal-assurance-v1"` whenever `A05`–`A09` formal obligations are claimed). Rejects mixed/inconsistent schema tuples, unallowlisted producer support, or weaker-schema downgrade retries fail-closed before staging (`WOLIO-ASSURANCE-003` / `Response.class = "unsupported"`), and preserves `.wolio-log/` replay as historical (`current_eligibility: false`).
- **Owner:** `T040` (`crates/wolio-agent` JSONL transport, `negotiate` validator, and `.wolio-log/` replay service, `crates/wolio-cli`).
- **Excluded owner:** Does not decode policy closures (`T035`), normalize evidence envelopes (`T032`), host authority adoption (`T046`), render business dialogue (`T047`), or verify formal proofs (`T075`–`T079`).
- **Dependency:** Depends on `T034`; blocks `T041` (unchanged).
- **Diagnostic/response:** `WOLIO-ASSURANCE-003` (`schema_unsupported`, `feature_unsupported`) and `Response.class = "unsupported"` on invalid/unsupported negotiation or downgrade attempts; `WOLIO-STALE-001` on snapshot drift.
- **Evidence:** Deterministic `negotiate` capability/schema receipts and historical `.wolio-log/` replay records.
- **Acceptance impact:** Adds `S9-08` (fail-closed rejection of mixed `policy`/`evidence` tuples and `evidence: 3` -> `evidence: 2` downgrade retries) alongside `A10-10`, `S2-10`, `S3-13`, `S8-10`, and `S8-14`.
- **Prerequisites:** Accepted revision-3.0 baseline and completed `M03` (`T034`).
- **Compatibility rule:** Keeps `protocol_version: 4` closed request/response keys unchanged, retains `evidence: 2` backward compatibility, and preserves open `C46-01` and `C47-01` pointers. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md), [EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md), [ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T040` (`crates/wolio-agent` local JSONL server, negotiation, query dispatch & `.wolio-log/` replay ledger, `crates/wolio-cli` `wolio agent`).
- **Excluded owner:** Mutation plan/AST diffing (`T041`), scope/tier enforcement (`T042`), CAS source publication (`T043`), protected authority adoption (`T046`), business dialogue presentation (`T047`), and MCTS/`finalize` (`T044`).
- **Semantic scope:** Local stdio JSONL protocol (`1 MiB` line limit) supporting legacy `protocol_version: 1` and negotiated `ASSURANCE_PROTOCOL_V4` (`business-authority-only-v1`, `evidence: 2` or coordinated `evidence: 3` + `"evidence-envelope-v3"` + optional `"formal-assurance-v1"`), snapshot-checked `inspect` (incl. Context Spine v2 `m-<sha256>.json`, `C46-01` resolved), `impact`, `verify`, and idempotent `.wolio-log/` replay.
- **Diagnostic/response:** Emits `WOLIO-STALE-001` (snapshot mismatch), `WOLIO-SPINE-001` (tampered/malformed Spine), and `WOLIO-ASSURANCE-003` (`schema_unsupported`/`feature_unsupported`, exit `2`, `Response.class = "unsupported"`).
- **Evidence:** Negotiation receipts, Context Spine v2 query logs, and idempotent `.wolio-log/` replay transcripts recorded in `.execution/reports/T040.md`.
- **Positive acceptance:** Valid `protocol_version: 1` and negotiated profile-4 (`evidence: 2` and coordinated `evidence: 3`) sessions execute `inspect`/`impact`/`verify` and replay identical request IDs without re-executing effects.
- **Negative acceptance:** Oversized lines (`> 1 MiB`), unknown/mixed schema tuples, unnegotiated downgrades (`S2-10`, `S8-14`, `S9-08`), tampered Spine (`WOLIO-SPINE-001`), and stale snapshots (`WOLIO-STALE-001`) fail closed.
- **Limitations:** Local single-workspace transport only; `.wolio-log/` is a non-authoritative replay mirror, never replacing `T046` protected authority or `T032` evidence.
- **External prerequisites:** Accepted Revision 3.0 baseline and completed `T034`.
- **Dependency:** Depends on: `T034`; blocks: `T041`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
