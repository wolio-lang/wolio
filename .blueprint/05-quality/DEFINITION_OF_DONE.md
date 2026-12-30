`.blueprint/05-quality/DEFINITION_OF_DONE.md`
# Definition of done

For a task: its contract and assigned ACCEPTANCE_MATRIX families pass, common
Rust checks pass, regressions are covered, relevant user docs are accurate, and
`.execution/reports/Tnnn.md` records actual commands and evidence. Unrun checks
remain unrun. No undocumented semantics, unrelated changes or placeholder success.

For a milestone: all constituent tasks and prerequisites are accepted, including
failure/boundary cases. Deferred extensions are not hidden release blockers.

For the trial: M01–M03, three examples and change cycles, fresh-user instructions,
and pilot results. For V1: every M01–M07 gate, including expanded evaluation and
toolchain distribution. Refer to RELEASE_CRITERIA and ACCEPTANCE_MATRIX.

Session 4 verification gate: applicable required obligations must all pass for
the normalized source/provenance snapshot under
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md). Missing
or unknown checks block the gate. V3 external I/O requires schema unit evidence
and real local integration evidence with successful teardown. A warning or
auto-prune notice alone does not fail verification.

## Revision 3.0 candidate assurance completion

Complete new EXECUTION/ASSURANCE-INPUT/ASSURANCE/AUTHORITY/DIALOGUE families at
their owning tasks plus all applicable existing families. Use the sole normalized
evidence engine and protected producer/authority; source changes, business adoption,
execution admission, toolchain release and deployment are distinct decisions.
Documentation links/ID/DAG checks are preparation evidence only. Common Rust checks
are not production enforcer/oracle/adapter/runtime evidence. No claim of blueprint
complete while owner selections, supported target, task prerequisite or authority
are missing. Deferred extensions have reason/reopen trigger and do not block
unrelated scope. Sessions 11–12 are recorded as preparation in PREP-0026/0027;
the [final audit](../../.execution/reports/PREP-0027.md) retains D12-02 as an
unresolved semantic conflict and lists owner decisions. It does not declare the
blueprint complete, frozen or implementation-ready. Owner acceptance is pending.

## Session 9 evidence envelope, five-gate separation, and adversarial completion (`ADR-023`)

Per [EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md),
task and milestone completion additionally enforces:
- Every required obligation record under `evidence: 3` binds all 18 closed
  `wolio.evidence-envelope` fields (with non-empty `limitations` and 24-trigger
  `invalidation_causes`), while closed `evidence: 2` / `policy: 1` compatibility
  remains intact (`S3-13`, `C47-01`).
- Passing `cargo test`, compiler/IR checks, `wolio verify --fuzz`, structural
  schema validation, AI Critic checks, or `POST_REVIEW` business consent never
  substitutes for any unrun, `unknown`, `blocked`, `stale`, or failed required
  child across `G2`/`G3` (`generated_application_acceptance`), `G4-PACKAGE`
  (`package_release`), `G4-TOOLCHAIN` (`toolchain_release`), `G5-ADAPTER`
  (`production_adapter_activation`), or `G5-FINANCIAL` (`financial_deployment`),
  nor across adversarial acceptance cases `S9-01`–`S9-12`.
- Open conflicts `D12-02`, `C45-01`–`C45-03`, `C46-01`–`C46-02`, and
  `C47-01`–`C47-02`, pinned formal tools, external vendor adapters, and pending
  owner baseline acceptance remain explicit open items—never declared frozen or
  implementation-ready prematurely.

## Session 11 12-element contract completeness and conflict status (`ADR-025`)

Under [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md),
all 78 standalone task contracts carry explicit 12-element boundaries
(`objective`, `implementing owner`, `excluded owner`, `authority`, `semantic
scope`, `diagnostic/response`, `evidence`, `positive acceptance`, `negative
acceptance`, `limitations`, `external prerequisites`, and exact `dependency`).
Non-semantic conflicts `C45-01`, `C45-02`, `C46-01`, `C46-02`, `C47-01`,
`C47-02`, `C48-01`, `C48-02`, and `C49-01` have candidate resolutions; genuine
V3 semantic conflicts `D12-02` (`T304` `clamp`) and `C45-03` (`T306`
`std::secret::to_bytes`), pinned `M07-F`/`GNATprove` tools, external vendor
adapters, owner budget/license choices, and owner baseline acceptance remain
explicit open prerequisites before freeze or implementation.
