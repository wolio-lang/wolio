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

## Session 9 five industrial release gates and six-signal non-sufficiency firewall (`ADR-023`)

[ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md)
and [EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md) §§5–6
define five distinct, non-substitutable industrial release and activation gates,
each emitting an immutable `wolio.release-gate-receipt.v1`:

1. **`toolchain_release` (`G4-TOOLCHAIN`, owners `T074` V1 / `T216` V2 / `T315` V3):**
   Requires passing common Rust gates, 100% of active conformance and `BUG-*`
   regression suites, upward version isolation, 100% interpreter ↔ release-native
   differential parity (`T053`/`T213`/`T314`) with `T025` admission and `cleanup == pass`,
   `--locked --offline` package reproduction (`T071`), formatter/LSP checks, zero
   `pending`/`rejected`/missing `POST_REVIEW` dispositions in the **protected
   `T046` controller** (rejecting forged `.wolio-log/` entries; see `C47-02`),
   recorded owner license, reproducible Linux x86_64 `.tar.gz` + `SHA256SUMS` +
   `TOOLCHAIN.json` (zero floating versions) + `LICENSE` + `RELEASE_NOTES_Vn.md` +
   `RELEASE_EVIDENCE.json` clean-machine verification, and any policy-mandated
   `M07-F` `T076` receipt.
2. **`package_release` (`G4-PACKAGE`, producer checks `T035`/`T036`/`T033`/`T032`/`T044`/`T046`; consumer lock/integrity `T070`/`T071`; zero `wolio publish` CLI):**
   Requires canonical `[package]`/`[module] path`/`[modules]` manifest (zero
   orphans, build scripts, submodules, symlinks, or tokens), full `export`-root
   evaluation (`WOLIO-LINT-005`, `T033` SemVer `impact`, `T046` `POST_REVIEW`
   `accepted` + any breaking `HUMAN_REQUIRED` approval), closed `[assurance]
   contracts` validation, 100% `T032` pass for exported roots at the tagged
   commit, and consumer `wolio.lock` schema-2 hash/tamper verification
   (`WOLIO-PACKAGE-INTEGRITY-001`) with zero automatic default adoption or
   capability grant.
3. **`generated_application_acceptance` (`G2` `source_acceptance` via `T043` `apply` + `G3` `claim_verification`/`finalize` via `T044`):**
   Requires zero `decision_unresolved` / `applicability_undetermined` /
   `WOLIO-ASSURANCE-002` conflicts, fresh `T046` authority/tokens, complete
   surviving `req_`/`root_`/`obl_` required-set coverage (`S9-04`, `S9-12`), 100%
   method-compatible current envelopes across the old+new reverse-closure Global
   Regression Gate (`fail=0, disproven=0, unknown=0, not_run=0, blocked=0, stale=0`,
   including Stage 1 + Stage 2 + `cleanup == pass` for reachable V3 external I/O
   and `T076` replay when `A05`–`A09` are required), atomic Context Spine v2 CAS
   publication, and non-empty `limitations`—with zero human code review.
4. **`production_adapter_activation` (`G5-ADAPTER`, toolchain `T025`/`T035`/`T036`/`T032`/`T042`/`T046`/`T306`/`T308`–`T311`/`T316`–`T319` + external operator `G5`):**
   Requires digest-pinned adapter/WIT/OCI/DDL `Ref`s, `T046` provider adoption +
   `T042` `HUMAN_REQUIRED` capability/quota token, verified `path_coverage_ref`
   dominating all commit/retry/fallback/recovery/actor paths, zero leaks
   (`live_allocations == 0`), refinement provenance & `Secret<T>` redaction,
   Stage 1 + Stage 2 verification of 5 transaction outcomes (`rollback_failed`
   fencing, `commit_unknown` ID preservation) and persisted schema migration,
   `cleanup == pass`, and separate external operator `G5` live environment grant.
5. **`financial_deployment` (`G5-FINANCIAL`, toolchain `T036`/`T032`/`T046`/`T047`/`T205`/`T306`/`T307`/`T309`–`T311`/`T320` + external operator `G5`):**
   Requires current passing `G3` + `G5-ADAPTER`, all **six financial pillars**
   (`policy`, `adapter`, `durable identity`, `retention rule` with in-flight
   session fencing, `isolation rule` proven against concurrent overdraft races,
   and `independent oracle` `O != A`), zero unresolved `commit_unknown` or
   `rollback_failed`, verified PII/`Secret<T>` redaction and migration replay,
   and explicit external operator `G5` deployment sign-off.

**Six-signal non-sufficiency rule:** No gate above ever opens solely because
`cargo test` passes, the compiler/IR verifier passes, `wolio verify --fuzz`
passes, a schema/DDL/WIT file validates, the AI Critic agrees, or generated code
looks plausible (even with `POST_REVIEW` `accepted`).

## Session 10 evaluation-claim and Five-Artifact Pre-Claim Freeze criteria (`ADR-024`)

Per [ADR-024](../01-architecture/decisions/ADR-024-professional-vibe-coding-benchmark-and-success-metrics.md)
and [BENCHMARK_PLAN](../06-project-management/BENCHMARK_PLAN.md) (`r4`):
1. **Hard ban on diagnostic-count correctness (`B-RULE-01`):** No evaluation
   report or release note may cite compiler diagnostic counts, warning counts,
   lint counts, or Critic rejection counts as evidence of correctness or
   comparative superiority.
2. **Five-Artifact Pre-Claim Freeze Gate (`B-RULE-02`):** No comparative victory
   or superiority claim is valid unless all five pre-execution SHA-256 freeze
   manifests (`corpus`, `oracle`, `held-out`, `budget` with `max_candidate_evaluations = 16`,
   and `evidence provenance`) are committed and verified across 100% of
   scheduled matrix cells (`M06` `350`, `M11` `1,680`, `M15` `2,100` across
   `WC`, `WD`, `GO`, `RUST`, `TS`, `SPARK`, `OAC`).
3. **Conjunctive non-regression & release independence (`C48-02`):** Improvement
   claims against a named comparator require a positive 95% task-clustered
   10,000-resample paired bootstrap lower bound on `M01` / zero-code-review
   valid acceptance, strict non-regression (zero hard-invariant violations) on
   `M05`/`M06`/`M11`/`M14`/`M18`/`M19`, median `M15` time and `M16` cost
   `<= 2×` that comparator, all pairwise contrasts reported, and prominent
   disclosure of baseline wins (including `SPARK` V1 pure-proof wins prior to
   `M07-F`) and negative findings. Negative/inconclusive comparative results do
   not block technical `G4-TOOLCHAIN` release, whereas missing mandatory
   benchmark execution blocks its own task (`T062`/`T063`/`T215`/`T315`), and
   no benchmark result ever grants `G5-ADAPTER` or `G5-FINANCIAL` deployment.
