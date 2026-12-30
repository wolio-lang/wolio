`.blueprint/04-tasks/T043-transactional-apply-recovery.md`
# T043: Implement staged verification, CAS publication and journal crash recovery

| Field | Value |
|---|---|
| Milestone | `M04` |
| Priority | `P0` |
| Depends on | T042 |
| Blocks | T044, T047 |
| Acceptance families | AGENT (crash recovery, concurrent-edit preservation) |
| Bounded areas | agent (`crates/wolio-agent`), filesystem transaction/journal adapter |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T043.md` |

## Objective
Apply approved mutation plans atomically via an isolated staging workspace,
exclusive project lock, compare-and-swap snapshot check and write-ahead journal
recovery that never discards concurrent user edits.

## Authority
- Normative: [LOCAL_PROTOCOL_V1.md](../02-specifications/protocol/LOCAL_PROTOCOL_V1.md), [APPROVAL_MATRIX_V1.md](../02-specifications/protocol/APPROVAL_MATRIX_V1.md), [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `AGENT`, [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V1.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)

## Scope
In scope:
- Isolated temporary staging workspace for rendering and pre-publication
  verification (`check` and `test` with explicitly granted capabilities).
- Exclusive project mutation lock and compare-and-swap check against
  `base_snapshot` and approval state before publication.
- Write-ahead journal recording old/new content hashes, provenance and atomic
  `POST_REVIEW` pending review record creation, including the complete Context Spine
  root/detail generation when source changes require regeneration.
- Deterministic startup/pre-mutation crash recovery (roll-forward or rollback)
  preserving concurrent user edits.

Out of scope (owner):
- MCTS state rollback repair, owner review disposition (`accepted`/`rejected`),
  `finalize` and M04 analyzer rules (T044).

## Normative requirements
- `apply` stages changes in an isolated temporary workspace, validates scope
  before and after staging, runs full verification in staging (granting tests
  only explicitly authorized execution capabilities), acquires an exclusive
  project mutation lock, and re-verifies the live workspace snapshot and
  approval before compare-and-swap publication (LOCAL_PROTOCOL_V1).
- If the workspace snapshot or approval changed since `base_snapshot`, `apply`
  aborts with `WOLIO-STALE-001` without modifying any working-tree file
  (LOCAL_PROTOCOL_V1, EVIDENCE_MODEL).
- Publication binds the complete evidence tuple: source/dependency closure,
  manifest/lockfile, policy/oracle, schema/adapter, toolchain/runtime/backend,
  test inputs and normalized snapshot. A changed member invalidates affected
  evidence and approval; `apply` reruns the gate or aborts.
- A write-ahead journal records old and new file content hashes, plan/diff
  provenance and publication steps. When source changes refresh the Context Spine,
  the root index and every detail file are one CAS unit carrying one schema, snapshot,
  and generation ID. For `POST_REVIEW` plans, the pending review record under
  `.wolio-log/` is written atomically in the same recoverable transaction; missing
  review record blocks `POST_REVIEW` publication (LOCAL_PROTOCOL_V1, APPROVAL_MATRIX_V1).
- After an interruption or crash at any staging, journal or publication step,
  recovery completes or restores the entire managed transaction before another
  mutation can run, and never overwrites or discards concurrent/unrelated user
  edits (LOCAL_PROTOCOL_V1).

## Acceptance criteria
Positive and boundary:
- [ ] Valid `AUTO`, `POST_REVIEW` and approved `HUMAN_REQUIRED` plans verify in staging and publish atomically
- [ ] `POST_REVIEW` publication atomically records a `pending` review entry in `.wolio-log/`
- [ ] Fault injection at every journal and publication boundary recovers cleanly to a consistent snapshot on restart, with either the prior complete spine generation or the new complete generation (never a mixed set)

Rejection and failure:
- [ ] Concurrent user edits or changed base snapshot abort `apply` with `WOLIO-STALE-001` and preserve user edits intact
- [ ] Failed verification (`check` or `test`) in staging aborts `apply` with diagnostics and leaves the workspace untouched
- [ ] A bound policy/oracle, dependency, adapter, toolchain or test-input change after verification prevents relying on the old pass
- [ ] Missing `POST_REVIEW` review record or consumed single-use approval blocks publication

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
Fault-inject every journal/publication boundary and verify restart recovery and
concurrent-edit preservation.
Evidence: `.execution/reports/T043.md` with fault-injection and concurrent-edit fixtures.

## Dependencies and open items
- Depends on: T042; blocks: T044, T047.
- Open: none.

## Revision 3.0 candidate integration

Use T046 reservation/protected ledger, T025 execution admission and T032 global evidence aggregate. Publish normalized source/Spine/evidence/review/consumption recoverably with current snapshot and epoch. Test crash at each reservation/publication boundary, removed edges, policy changed after verify, concurrent user edits and ambiguous state denial. No dependency on T044 or T047, no cross-filesystem atomic-rename assumption.

Authority: [ADR-014](../01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md),
[CONTRACT_DESIGN](../02-specifications/CONTRACT_DESIGN.md),
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md),
[ASSURANCE_PROTOCOL_V4](../02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md).
These are required fixture designs, not executed evidence; status remains solely
in `.execution/task-status.md`.

## Revision 3.0 Session 8 atomic Spine publication and non-waiver `apply` gate (`ADR-020` / `ADR-022`)

- **Prior boundary:** Isolated staging verification under `T025`, exclusive mutation lock, CAS snapshot/epoch check, atomic source/Context-Spine/`POST_REVIEW`/approval-consumption journal publication, and crash recovery preserving concurrent user edits.
- **New boundary:** Anchors Stage 7 and Stage 9 of `AGENT_WORKFLOW_AND_BUSINESS_INTERACTION` §§2 & 5 (`S8-02`–`S8-04`): requires `apply` to recompute and satisfy the full applicable `T032` required-set conjunction on the normalized post-prune staged candidate independently of any `HUMAN_REQUIRED` approval token or `POST_REVIEW` record (preventing any human consent from waiving a `fail`, `unknown`, or `not_run` required check); publishes normalized source, complete schema-2 Context Spine root + `m-<sha256>.json` module details, `T046` single-use token consumption, and `POST_REVIEW` `pending` reservation in one recoverable CAS journal transaction; and rolls back all staged artifacts cleanly on verification, cleanup (`fail`/`unknown`), or `WOLIO-STALE-001` failure without touching concurrent user edits.
- **Owner:** `T043` (`crates/wolio-agent` staging, lock, CAS publication, and write-ahead crash recovery service).
- **Excluded owner:** Does not classify tiers (`T042`), host protected policy/review dispositions (`T046`), present business dialogue (`T047`), compute Context Spine contents or run MCTS multi-branch search (`T044`), or aggregate evidence (`T032`).
- **Dependency:** Depends on `T042`; blocks `T044`, `T047` (unchanged).
- **Diagnostic/response:** `WOLIO-STALE-001` on `base_snapshot`, `input_digest`, or `authority_epoch` drift; `WOLIO-SCOPE-001` on consumed/invalid approval reservation; original failing `T032`/`T025` diagnostics on staged verification or cleanup failure.
- **Evidence:** Write-ahead CAS recovery journals, atomic source + Context Spine generation receipts, and concurrent-edit preservation traces.
- **Acceptance impact:** Adds `S8-06` (valid `HUMAN_REQUIRED` token still blocked at `apply` when any required check is `fail`/`unknown`/`not_run`) and `S8-10` (atomic complete Spine v2 CAS publication vs clean rollback on staged failure) to `AGENT` (`A10-11`).
- **Prerequisites:** Accepted revision-3.0 baseline, `T042`, and `T025` host admission controls.
- **Compatibility rule:** Preserves Context Spine schema 2, local filesystem CAS journal semantics (no cross-filesystem rename assumption), and separation between `G2` `apply` and `G3` `finalize`. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-021](../01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md), [ADR-022](../01-architecture/decisions/ADR-022-agent-protocol-and-business-only-interaction.md), [AGENT_WORKFLOW_AND_BUSINESS_INTERACTION](../02-specifications/protocol/AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md).

## Revision 3.0 Session 9 `G2` `source_acceptance` gate receipt, six-signal firewall, and recovery-ambiguity denial (`ADR-020` / `ADR-023`)

- **Prior boundary:** Isolated staging verification under `T025`, exclusive mutation lock, CAS `base_snapshot`/`authority_epoch` verification, recoverable write-ahead journal publication of source + complete Context Spine v2 + `POST_REVIEW` reservation + single-use approval consumption, and non-waiver `T032` required-set recomputation.
- **New boundary:** Owns the **`G2` (`source_acceptance` via `apply`)** half of **`generated_application_acceptance`** in `EVIDENCE_AND_RELEASE_ACCEPTANCE` §§5–7 (`S9-02`–`S9-04`): consumes `T032` `wolio.evidence-envelope` (`schema_version: 3` or schema-2) evaluations and records `wolio.release-gate-receipt.v1` (`gate_role: "source_acceptance"`) with non-empty `limitations`; enforces the six-signal non-sufficiency firewall at `apply` (`cargo test`, compiler exit `0`, fuzz pass, schema pass, Critic agreement, or plausible code/signed `HUMAN_REQUIRED` tokens never authorize publication when any `G2`-required child is `fail`, `disproven`, `unknown`, `not_run`, `blocked`, or `stale`); rejects stale proofs/envelopes (`S9-02`), post-verification policy/epoch changes (`S9-05`), missing stage/host evidence (`S9-07`), mixed crash/journal/Spine recovery ambiguity (`S9-10`), and concurrent edit/epoch races (`S9-11`) while preserving concurrent user edits intact.
- **Owner:** `T043` (`crates/wolio-agent` staging, CAS lock, write-ahead recovery, and `G2` `source_acceptance` publication gate).
- **Excluded owner:** Does not normalize or aggregate envelopes (`T032`), compute MCTS repair branches or `G3` `finalize` (`T044`), host `T046` policy/disposition authority, package `G4-TOOLCHAIN` archives (`T074`/`T216`/`T315`), or grant external operator `G5` activation/deployment.
- **Dependency:** Depends on `T042`; blocks `T044`, `T047` (unchanged; zero `T043 -> T044` cycle).
- **Diagnostic/response:** `WOLIO-STALE-001` on snapshot/input/epoch drift (`S9-02`, `S9-05`, `S9-11`); `WOLIO-SPINE-001` / `WOLIO-ASSURANCE-001` on mixed recovery or unmet/unrun required children (`S9-07`, `S9-10`); `WOLIO-SCOPE-001` on invalid/reused approval reservation.
- **Evidence:** `wolio.release-gate-receipt.v1` (`gate_role: "source_acceptance"`), recoverable write-ahead CAS journal transcripts, and atomic Context Spine v2 generation hashes.
- **Acceptance impact:** Adds `S9-02` (stale proof blocks `apply`), `S9-05` (policy/epoch change after staging invalidates `apply`), `S9-07` (missing/unrun required evidence blocks `apply`), `S9-10` (fault-injected journal/Spine ambiguity recovers or denies fail-closed without human code review), and `S9-11` (concurrent edit/epoch race aborts cleanly) to `AGENT` (`A10-11`).
- **Prerequisites:** Accepted revision-3.0 baseline, `T042`, `T032`, and `T025` host admission/cleanup controls.
- **Compatibility rule:** Preserves closed `LOCAL_PROTOCOL_V1` / `ASSURANCE_PROTOCOL_V4` `apply` payloads, `evidence: 2` and `evidence: 3` support, and `G2` != `G3` != `G4` != `G5` gate separation. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md), [EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T043` (`crates/wolio-agent` staged workspace verification, exclusive lock, CAS publication, and WAL journal recovery).
- **Excluded owner:** Scope/tier checks (`T042`), business dialogue (`T047`), MCTS/analyzer/`finalize` (`T044`), evidence aggregation (`T032`), and protected authority state (`T046`).
- **Semantic scope:** Isolated staging workspace verification, exclusive mutation lock, CAS snapshot check (`base_snapshot`), atomic source + Context Spine schema-2 (`root` + `m-<sha256>.json`) publication (`G2` `source_acceptance`), and crash-recovery replay preserving concurrent user edits.
- **Diagnostic/response:** Emits `WOLIO-STALE-001` (concurrent edit/snapshot mismatch), `WOLIO-SPINE-001` (mixed/partial Spine generation), `WOLIO-SCOPE-001`, and `WOLIO-ASSURANCE-001` (unverified required set blocking `G2`).
- **Evidence:** Crash-injection recovery logs, concurrent-edit preservation tests, atomic Spine CAS hashes, and `wolio.release-gate-receipt.v1` (`source_acceptance`) in `.execution/reports/T043.md`.
- **Positive acceptance:** Verified staged mutations publish source and Context Spine v2 atomically and recover cleanly across simulated crashes at every journal step.
- **Negative acceptance:** Concurrent workspace edits (`WOLIO-STALE-001`), partial/mixed Spine generations (`WOLIO-SPINE-001`, `S9-10`), missing/failed `T032` required checks (`S8-06`, `S9-07`), and stale `T046` epochs abort without overwriting user edits.
- **Limitations:** `G2` local workspace publication gate only; never substitutes for `G3` `finalize`, `G4` release, or `G5` deployment, and depends on local filesystem atomic-rename/fsync semantics.
- **External prerequisites:** Accepted Revision 3.0 baseline and completed `T042`.
- **Dependency:** Depends on: `T042`; blocks: `T044`, `T047`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
