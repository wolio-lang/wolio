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
