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
