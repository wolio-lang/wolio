# Host execution and authority trust boundary

Revision 3.0 candidate. This file owns host/CI enforcement design; language
capabilities and mutation tiers remain owned by CORE/APPROVAL_MATRIX. No host
service, sandbox, key, ACL or controller has been installed by documentation.

## Principals and protected state

The generator runs under a separate OS identity from the authority controller,
trusted launcher/verifier/harness and release producer. Controller state, oracle,
role/key mapping, monotonic epoch, review ledger and installed executable closure
are outside generator write/ptrace/signal/sudo rights, including parent directories,
ACLs, mounts, aliases and management sockets. Merely naming a directory protected
or separating one child while agent shell retains production access is insufficient.
The generator has no direct production credentials/network/database write path.

The narrow generator endpoint accepts typed proposals only; a distinct authenticated
human/delegated endpoint adopts policy, signs approvals or resolves review. No
arbitrary command runner/signing oracle exists. Ed25519 role/key mappings are
operator-provisioned; an existing protected signing facility with equivalent
binding/revocation may supply this function. Hash/signature proves binding/origin
under that mapping, not business correctness. Clock freshness, key rotation and
monotonic revocation state are trusted prerequisites; uncertain freshness denies.

In CI, pinned administrative workflows/harnesses receive candidate source as data
in a no-secret job. Candidate code cannot change its own trusted producer or oracle.
Publishing/signing uses separate required checks and protected environment authority;
no generator admin/bypass/release/deployment token. Host kernel/admin, controller,
toolchain, selected adapters and policy/oracle remain explicit trusted components.

## Pre-effect execution admission

T025 provides the minimal host launcher before T024, with console-only profile.
It creates no new crate: host admission is a `wolio-runtime` service and shared
receipt types are in `wolio-diagnostics`. It depends on neither `wolio-verify` nor
`wolio-agent`, avoiding cycles. T035 later supplies validated assurance bindings;
T046 supplies interactive protected adoption. Console scope uses an operator-
provisioned execution envelope, without a fabricated business policy.

Before each generated invocation (run/test/fuzz/native binary/MCTS branch/WASI/
integration), bind command, immutable artifact/tool/runtime closure, environment,
capabilities, positive quotas, epoch and lease. Admission for a test requires its
execution prerequisites, not the result of the same future test. A pass after
execution is separately collected by the trusted harness and aggregated by T032.
Production admission additionally needs application/operator authority.

| Boundary | Required controls and failure behavior |
|---|---|
| Process | Selected supported Linux host uses separate child identity, user/mount/PID/network/IPC isolation, no-new-privileges, dropped capabilities, syscall policy and cgroup limits installed before guest start. Unavailable required controls deny invocation, not_run; no ambient fallback. |
| Files | Immutable readonly source/dependency/tool closure, run-owned writable scratch/output only; no home/SSH/cloud files, host devices/process handles or management socket. Validate path/symlink/hardlink/mount escapes using opened roots. Promote output only after validation/CAS. |
| Network | Default deny including host loopback/metadata/DNS/proxy/redirect. Stage 1 offline; Stage 2 run-specific services. Approved adapter broker constrains actual endpoint/protocol/identity after resolution/redirect, or denies unsupported enforcement. |
| Credentials | Allowlisted environment, fresh temporary home, closed inherited FDs; no SSH agent/helper/token/container socket. Synthetic per-run integration credentials only; real application secrets reach only authorized adapter sinks under deployment authority. |
| Quotas | Positive CPU/wall/memory/process/disk/output/fuel/actor/mailbox/request/cost limits as relevant; MCTS parent budget includes all branches. Exhaustion stops and records cause; no unlimited retry or automatic quota expansion. |
| Artifacts | Installed readonly compiler/runtime/backend/helper/config closure selected outside mutable PATH/loader/plugin inputs. Execute immutable copy/mount to close replace-after-hash races. No package build scripts. |
| Evidence | Trusted collector channel records actual invocation/exit/assertions/requests, resource termination, seeds and redacted traces. Guest stdout printing pass cannot author evidence. Generator-owned tests/harness are not independent oracle evidence. |
| Cleanup | Finally stop/reap run process tree, revoke leases/credentials and destroy only run-owned services/network/volumes/scratch; bounded teardown on fault/cancel/crash with durable inventory/recovery janitor. Cleanup failure fail, ambiguous cleanup unknown; neither is success. |

Runtime adapters enforce installed guards/limits during execution. T309 adds
pinned real local OCI service lifecycle; T318/T319 add pinned WASI runtime/WIT
and imports/fuel/memory; T320 adds actor supervision quotas/cleanup. They consume
the host boundary rather than substitute for it. OCI privileged/host-network mode
and guest container sockets are forbidden. Missing image/runtime/service remains
not_run; schema validity never simulates live integration.

T071 fetch uses a distinct authorized Git helper process, HTTPS/SSH only, with no
credentials exposed to package/guest code. Offline install remains zero-network.
Images are prepared explicitly by operator/harness; verify never pulls mutable tags
or borrows host credentials silently. Descriptor capability requests grant nothing.

An execution grant binds artifact/input digest, command/stage, environment, operation
identity when relevant, capability/endpoint/path constraints, quotas, lease and
authority epoch. New effects revalidate freshness; controlled commit admission is
serialized with epoch change. Remote in-flight cutover limitations must be declared;
neither rollback nor actor restart undoes already external effects. Record
commit_unknown/rollback_failed and reconcile under allowed authority.

## Session 2 actor trust register (ADR-015)

This file also owns actor trust boundaries delegated by DOCUMENT_AUTHORITY.
APPROVAL_MATRIX owns business/mutation authority; protocol owns transport and
protected event lifecycle; EVIDENCE_MODEL owns evidence admission and gate results.
All roles below are **design responsibilities**, not installed components or a
claim of soundness. Proof-verifier support is unavailable until a later semantic,
artifact/checker and compatibility design. A trusted component is a stated
assumption with pinned identity and scope, not a component proven infallible.

The two tables join on role ID and define all six dimensions for every actor.
Read access never confers write/adoption authority. Inputs are authenticated and
schema/size/scope checked before use; displayed agent/package text is untrusted.
“Write” means the only state this role may mutate through the named boundary.

| ID / actor | Permitted inputs | Permitted decisions | Permitted writes |
|---|---|---|---|
| H human business authority | Business goals/facts, options, consequences, scope, costs/risks and gate summaries | Choose policy, operating limits, risk and business authorization within authenticated role/delegation; accept/reject distribution consequences | Submit authenticated business answers, revocation or supersession requests through controller; no direct evidence writes |
| A AI generator agent | Bounded source/contracts, adopted policy, diagnostics, authorized business answers, tool results | Implementation strategy, repair, candidate tests/proof artifacts and questions | Candidate source/tests/plans/proposals in granted workspace; never protected state |
| C AI critic/planner | Same scoped facts plus candidate artifact and independent expectations | Suggest obligations, counterexamples, plans and business questions; report bounded findings | Candidate analysis/proposals; collector may retain attributed findings |
| P policy authority/controller | Authenticated H answers or exact valid delegation, anchor, proposal, scope, predecessor/epoch and revocation state | Validate role/scope/choice, activate policy, record disposition, issue/consume narrowly bound grants | Protected policy/root/claim/oracle references, decision/delegation/review ledger, epoch and approval state via recoverable CAS |
| K compiler | Immutable candidate source, pinned dependencies/metadata, supported language/target | Syntax/type/refinement/effect/capability checks within defined rules; build checked representations | Compiler-owned derived AST/graph/IR/diagnostics and scoped check records through collector |
| I checked-IR verifier | Exact IR plus pinned type/effect/capability rules and target configuration | Accept/reject structural IR invariants required by T050 | Validation result bound to exact IR/config; no mutation of source or policy |
| V proof verifier (future role) | Exact obligation, semantics/model/assumptions, certificate and pinned checker/kernel closure | Accept/reject certificate only in supported fragment; unknown/unavailable otherwise | Attributed check outcome/artifact references only after a future versioned method is defined |
| R runtime | Admitted immutable executable, grant, bounded environment and installed guards | Enforce mandatory guards/resource limits; report actual faults/termination | Run-owned memory/scratch and authorized operations through adapter; actual observations through collector |
| D adapter | Admitted typed operation/resource, scoped lease, independent schema and production guard requirements | Validate endpoint/ownership/transaction scope, enforce guards and classify actual outcomes | Only granted external resource operations and redacted receipts; no unrestricted credentials |
| X database/external service | Authorized adapter requests, provisioned schema/ACL/isolation/versioned config | Commit/reject under its real constraints; return durable state or uncertain outcome | Authorized external records and native transaction/audit logs |
| O independent oracle | Protected business expectations/standards/reference data and recorded inputs/observations; candidate behavior only as subject under test | Determine expected result/violation within explicitly adopted scope | Independently versioned expectation artifacts through protected adoption; per-case oracle observations |
| E evidence aggregator | Complete T036 required set, admitted producer records, exact tuple/epoch, exclusions and provenance | Validate bindings, preserve child results, compute freshness/reuse and G2/G3 aggregates | Append-only admitted evidence/coverage/attestations and aggregate receipts; no policy or oracle editing |
| L release controller | Exact artifact/environment, trusted required-set/records, protected business dispositions, current authority and distribution rules | Allow/deny G4 packaging/publication; evaluate G5 only under separate operator/environment authority | Release inventory, narrowly authorized publication/signing and gate receipts; no replacement technical results |

| ID | Forbidden decisions | Evidence it may publish | Who checks its output / residual trust |
|---|---|---|---|
| H | Certify implementation correctness, inspect code as acceptance/fallback, waive failed technical checks or assert proof | Business answer/authorization only, never technical pass | P authenticates role/scope/lifecycle; K/I/E/L enforce independent technical gates. Completeness/truth of business facts remains an explicit assumption |
| A | Adopt/weaken policy, substitute oracle/harness/verifier, delete obligations by source/manifest deletion, rewrite fail/unknown, infer proof from tests | Candidate artifacts and attributed proposed results; no self-certified admitted evidence | P checks authority; launcher/collector and K/I/R/D/O/E independently check actual results; future V checks certificates |
| C | Self-approve A, adopt business policy or make universal correctness claims | Scoped attributed Critic findings only; model identity/policy/oracle provenance retained | Independent collector/E checks origin/scope; K/I/O and future V check claims under their own rules. A second AI is not independence by itself |
| P | Infer business choice from ambiguous text, accept wrong tenant/role, sign arbitrary data/commands, turn authorization into proof or erase history | Authenticated adoption/approval/disposition/revocation receipts | T035/T036 and all gate consumers validate protected epoch/signatures/bindings. Host ACL, identity, clock, keys and controller are TCB |
| K | Treat valid syntax/typing as all-input business proof, change policy, lower unsupported capability silently | Scoped static check results, never translation/correctness proof by name alone | Collector/E validates provenance/completeness; I checks IR shape, differential fixtures check observed behavior; compiler semantics/implementation remain TCB absent future proof |
| I | Claim semantic preservation or database correctness from IR shape; accept generator-declared verified flag | Structural static validation for exact checked IR | Backend accepts only validated representation; collector/E checks artifact identity, pinned verifier and fixtures. Verifier rules/implementation remain TCB |
| V | Accept absent/malformed/unbound proof, equate solver stdout/test pass with certificate verification, discharge external assumptions | No admitted proof evidence yet; later certificate result limited to named semantics/assumptions | Future trusted collector/E checks kernel/obligation/artifact binding; checker/kernel, semantics adequacy and external assumptions remain explicit TCB, not recursively proved by aggregation |
| R | Grant new capability, skip guard on fallback, infer successful commit from timeout | Actual runtime_guard installation/coverage and execution/fault observations | Launcher/collector/E validate invocation/traces; integration/guard-bypass fixtures check behavior. Runtime/OS/backend remain TCB |
| D | Expand tenant/lease, hide rollback_failed/commit_unknown, claim distributed rollback or exactly-once without enforcer | Scoped guard/transaction/request/response/cleanup observations | X constraints/logs plus O and trusted integration collector/E check actual behavior; adapter/coverage/isolation remain TCB |
| X | Supply policy adoption or deployment authority, prove whole application from one successful transaction | Native scoped durable-state/constraint/transaction observations | D reconciles under authorized identity; independent O/integration collector/E compare observations. Service semantics/isolation/config and inaccessible state remain assumptions |
| O | Derive expected answers from A's implementation/output, weaken expectations to fit, accept self-declared independence | Scoped independent expected results/counterexamples, never universal application proof | P adopts identity/purpose separately; collector/E validates independence lineage and coverage. Independent does not mean infallible or complete |
| E | Invent missing run, drop failed children, average failure away, relabel test/fuzz/static/review as proof, make unknown pass | Bound aggregate/reuse receipts retaining original child method/status and provenance | L/finalize verify complete required set, exact bindings/current authority and recompute gate rule; pinned E/collector and derivation remain TCB |
| L | Accept stale/pending/rejected authority, waive technical failure, self-replace oracle/verifier, infer G5 from G4 | Artifact/environment-bound gate/publication receipts only | Protected publisher/operator validates grant, artifact and required checks before action; audit checks receipts. Host/admin/release service remain TCB |

### Separation and non-bypass rules

Policy authority is a constrained mechanism enforcing human business authority,
not another AI with a veto over technical truth. An administrative operator can
provision identities, keys, isolated host controls and trusted tools; that role
cannot make failed code pass. Humans need not inspect generated implementation to
make business or operating decisions. If technical sufficiency is absent, the
agent repairs or reports unsupported/unknown/not_run and the affected gate blocks.

A, C and candidate executables cannot write P/O/E/L stores or replace K/I/V,
launcher, oracle or collector. Separate identities without closing management,
filesystem/parent-directory, IPC, credential and CI bypasses are insufficient.
One process may implement trusted roles only if the same input/write boundaries
remain enforced against candidate code. Generator and critic sharing a model or
prompt does not provide independent expected behavior. A generator-written test
can supply observations from a trusted run but is not an independent business
oracle. A proposed oracle is untrusted until separately assessed against external
expectations and adopted; copying expected outputs from the candidate is forbidden.

Requirements and expected roots are anchored outside generator writes. Removing
symbol, test, descriptor, manifest or claim pointer does not retire them; missing
implementation still appears in the derived required set. Retirement needs an
explicit authorized business revision with reason and old/new lineage. A real
policy/oracle revision starts a new bound assessment; old failure is retained.
Failed/unknown records cannot be edited to pass: a passing rerun is a new admitted
record for the current tuple with the old record retained. Signatures attest origin
and binding only. Installed components, pinned identities and documentation checks
do not themselves establish soundness, proof or production enforcer coverage.

### Human-agent interaction contract

1. Agent evaluates current adopted decisions/delegation before asking. Missing
   technical tool/checker/runtime is a technical limitation, never a code-review
   request. Ask only for unresolved business meaning/authorization.
2. Agent presents the requirement/revision and factual source, interpretation,
   feasible typed choices, business/operational consequences, risk/cost, scope
   and why valid existing authority is insufficient. No source/diff/AST inspection
   or request to author a technical predicate. H may answer, defer or reject;
   silence and ambiguous prose remain unresolved.
3. P authenticates H or exact delegation and binds the selected value and meaning
   to project/root/tenant/claim, issuer/role, validity/expiry policy, revocation,
   predecessor and epoch. P does not infer a wider tenant or lifetime. Protocol
   owns event details; intent text, proposal and receipt replay never adopt.
4. After recoverable policy/manifest activation, agent repairs under that policy;
   K/I/R/D/O and E run supported required checks. Machine-only implementation
   acceptance follows complete current evidence. Reuse valid business answers;
   new business scope/revision or revoked/expired authority requires reassessment.
5. P records any required POST_REVIEW business distribution disposition; L
   independently enforces release technical gates. H accepted does not mean
   evidence pass. Agent continues implementation without requesting code review.
   G5 deployment remains its own authorized operator/environment decision.

Example: a transfer's duplicate-operation retention is unresolved. Agent explains
that shorter retention permits replay after expiry and longer retention consumes
storage and retains identifiers; it asks for an authorized business retention
choice within the adopted options for one tenant. No duration is invented here.
P records the exact choice/revision/scope/lifecycle. Agent implements and tests
reconciliation; absent real adapter/enforcer/integration still blocks that claim,
even with a valid answer. The human never certifies the deduplication code.

## Session 7 industrial runtime and external-world integration (ADR-021)

[INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY](INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md)
and [ADR-021](../01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md)
extend these actor and host-admission controls across twenty-one industrial
runtime domains and six financial claim areas:
- Pre-effect admission (`T025`), opened-root filesystem confinement, default-deny
  networking, credential scrubbing, positive parent-inclusive quotas, and bounded
  `finally` teardown + crash recovery janitor belong to Plane 2 (`R` + launcher);
  cleanup failure is always `fail` and ambiguous cleanup is `unknown`.
- Cross-record ledger conservation, concurrent database isolation (`Serializable`/
  row-lock or same-snapshot `CAS`), durable `(tenant, namespace, operation_id,
  payload_digest)` idempotency with in-flight session fencing, `commit_unknown` /
  `rollback_failed` durable lookup, and schema-versioned persisted migration/replay
  belong to Plane 3 (`D` + `X` + `O`) and are never inferred from Plane 1 static/
  formal checks (`K`/`I`/`V`) or Plane 2 local runtime isolation (`R`).
- All six financial claim areas (`saldo ledger`, `exactly-once`, `payment success`,
  `rollback external effect`, `currency policy`, `reconciliation`) require the
  conjunction of `policy` (`H`/`P`), `adapter` (`D`/`X`), `durable identity`,
  `retention rule`, `isolation rule`, and `independent oracle` (`O`).

## Session 8 protocol firewall and untrusted proof-attempt isolation (ADR-022)

[ADR-022](../01-architecture/decisions/ADR-022-agent-protocol-and-business-only-interaction.md)
and [AGENT_WORKFLOW_AND_BUSINESS_INTERACTION](../02-specifications/protocol/AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md)
operationalize the thirteen actor trust boundaries across the `M04` agent loop:
- **Plane-4 endpoint firewall (`P` / `T046` & `T047`):** The generator-facing
  dialogue service (`T047`) and authenticated human/delegated authority endpoint
  (`T046`) reject any request containing source code, diffs, patch options,
  failing-test waivers, or technical code-safety sign-offs, admitting only the
  seven Plane-4 business categories (`policy`, `business intent`, `jurisdiction`,
  `risk appetite`, `supported capability`, `approval/deployment authority`, and
  `business ambiguity resolution`).
- **MCTS and formal proof-attempt confinement (`A`, `C`, `V`):** Every MCTS
  exploration branch (`T044`) and optional `M07-F` proof verifier replay (`T076`)
  executes inside `T025` host isolation under parent-inclusive positive quotas
  and `finally` janitor cleanup. Untrusted proof attempts authored by `A` or an
  external prover carry zero authority until admitted by `T075` and independently
  replayed by `T076` after Session 9 formal wire-schema adoption; unavailable
  formal tools remain `not_run`/`unknown` (`Response.class = "unsupported"`).

## Session 9 collector admission, verifier receipts, and `G5` activation boundaries (ADR-023)

[ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md)
and [EVIDENCE_AND_RELEASE_ACCEPTANCE](../02-specifications/verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md)
bind the thirteen actor roles (`H`, `A`, `C`, `P`, `K`, `I`, `V`, `R`, `D`, `X`,
`O`, `E`, `L`) directly into `wolio.evidence-envelope` (`schema_version: 3`) and
`wolio.release-gate-receipt.v1`:

- **Producer & verifier admission (`E` / `T032` & `V` / `T076`):** `producer.actor_role`
  in an admitted envelope is restricted to allowlisted installed roles (`K`, `I`,
  `V`, `R`, `D`, `O`, `E`) paired with a valid `T025` `host_admission_receipt_ref`
  and `collector_channel_id`; self-reported `A` or unexecuted `C` outputs and guest
  stdout JSON are rejected (`S9-01`, `S9-07`). Role `V` (`T076`) runs in an isolated
  process under `T025` quotas with zero write access to `P`/`O`/`E`/`L` stores and
  emits `wolio.verifier-receipt.v1` enumerating its exact method-specific TCB and
  excluding `A`, `C`, `K`, `E`, and `L`.
- **Separate `L` / external operator release & activation gates:** Role `L`
  evaluates `G4-TOOLCHAIN` (`T074`/`T216`/`T315`) and `G4-PACKAGE` (`T044`/`T070`/`T071`)
  from `E` (`T032`) aggregates and `P` (`T046`) protected dispositions, while
  `G5-ADAPTER` (`production_adapter_activation`) and `G5-FINANCIAL`
  (`financial_deployment`) require separate authenticated external operator/
  environment grants binding live endpoint/TLS/ACL/DDL/KMS state, all six financial
  pillars, and monotonic revocation leases.
