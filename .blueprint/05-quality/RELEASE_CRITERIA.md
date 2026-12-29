`.blueprint/05-quality/RELEASE_CRITERIA.md`
# Release criteria

## M03 trial

Fresh users can install from documented pinned Rust sources, init/check/run/test/
inspect/impact/verify the three examples without LLVM. Contract violations fail
with structured diagnostics. Three change cycles and the pilot have raw evidence.
Limitations and unsupported features are documented. No claims of universal proof.

## Full V1

All M01–M07 tasks accepted. Scoped mutations survive recovery/concurrent-edit
fixtures; native execution matches the interpreter; package integrity/offline
reproduction works; formatter/LSP and clean Linux installation pass. Release
artifacts include checksums, exact tools/lock metadata, license and release notes.
The owner selects the distribution license before T074 publication.

## Evaluation claims

Negative or inconclusive benchmark results do not prevent a technical release.
Improvement claims require DELIVERY_PLAN's statistical and economic thresholds.
Do not omit failures or extrapolate to stateful/concurrent applications unsupported
by V1. Future extension gates are in POST_V1_PLAN, not this release checklist.

Session 4 verification gate: applicable required obligations must all pass for
the normalized source/provenance snapshot under
[EVIDENCE_MODEL](../02-specifications/verification/EVIDENCE_MODEL.md). Missing
or unknown checks block the gate. V3 external I/O requires schema unit evidence
and real local integration evidence with successful teardown. A warning or
auto-prune notice alone does not fail verification.

## Separate acceptance and release decisions (Session 2 amendment)

Mutation acceptance proves only that the candidate satisfies its scoped obligations
and evidence gate. Toolchain release additionally requires the recorded compiler,
runtime, backend, manifest/lockfile, adapters, policy/oracle inputs, reproducible
artifacts, and review dispositions to match the release snapshot. Deployment of a
banking or fintech application is a separate owner/operator decision covering its
environment, business policy, credentials, data, and operational controls; a
compiler check, `finalize`, or toolchain packaging result never grants permission.

Required release evidence names its enforcer and scope. Missing, stale, failed,
`not_run`, or `unknown` records block release. A schema-valid adapter, passing
Critic, or structurally verified IR is insufficient where a production invariant,
policy/oracle, integration, or backend-parity obligation is required.

## Revision 3.0 candidate gate binding

For adopted assurance scope, release consumes EVIDENCE_MODEL schema-2 tuple,
required-set/child coverage, trusted producer and current protected authority/review
epoch. No source/manifest/profile flag may lower that scope or substitute old
consumer output. Missing/unknown/not_run required evidence or pending/rejected/
missing review blocks G4. T025 process admission and T309 real integration controls
must actually be available for the relevant invocation. M03 remains provisioned
local workflow; interactive authority/dialogue is M04 and live payment needs
selected V3 adapter/policy/oracle/runtime evidence. G5 deployment has separate
operator/environment authority; G4 distribution/clean-install never grants it.
No new release CLI or default legal/currency/crypto policy is introduced.

## Session 2 machine acceptance and business disposition

ADR-015 and APPROVAL_MATRIX make POST_REVIEW a protected business distribution
choice. Accepted disposition clears only that requirement. The release controller
must independently check complete current technical evidence, artifact bindings,
producer trust, expiry/revocation and authority before publishing; pending/rejected
still blocks G4. Human source/diff/implementation review cannot replace a failing
or missing check. Unsupported formal proof remains unknown/not_run and blocks
any claim requiring it. No release or deployment controller is installed by this
amendment; G5 remains separate operator/environment authorization and evidence.

## Session 3 method-specific release eligibility

[ASSURANCE_MODEL](../02-specifications/verification/ASSURANCE_MODEL.md) A01–A10
defines distinct obligation coverage and claim limits. Release requires the full
method-compatible vector, not the highest level or an average. Pure proof cannot
replace production adapter/database enforcement; differential tests/IR structure
cannot replace required translation validation. Formal proof requires the exact
theorem, semantics/premises, snapshot and actual trusted verifier result. All
claims include obligation, enforcer, method, scope, trusted base, snapshot and
evidence. Unqualified verified/certified claims are rejected.

Current schema-2/profile-4 consumers have no admitted formal-method encoding;
any required formal claim remains not_run/unknown and blocks its affected gate
until coordinated support exists. No status renaming, business disposition,
compiler exit code or human code inspection clears that condition. This design
amendment does not run or install a release controller; G5 remains separate.

## Session 7 runtime cleanup, quota, and financial six-pillar release boundary

Under [ADR-021](../01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md)
and [INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY](../03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md):

1. **Operational quotas and cleanup eligibility:** Every generated test, fuzz,
   native-parity, WASI, actor, or sandbox run contributing to `G3`/`G4`/`G5` must
   execute under positive quotas and complete deterministic cleanup. Any cleanup
   failure (`fail`), ambiguous teardown (`unknown`), poisoned `rollback_failed`
   handle, or unresolved `commit_unknown` record blocks the affected gate.
2. **Six-pillar financial deployment/claim gate:** No application acceptance (`G3`),
   package/toolchain claim (`G4`), or financial deployment (`G5`) may claim
   `saldo ledger`, bounded idempotency (universal `exactly-once` is forbidden),
   `payment success`, `rollback external effect` (or compensation), `currency policy`,
   or `reconciliation` unless all six pillars—`policy`, `adapter`,
   `durable identity`, `retention rule`, `isolation rule`, and `independent oracle`—
   are bound, current, and verified for the target environment. Missing pillars
   block the gate as `unknown`/`not_run`/`blocked`, never via human code review.
