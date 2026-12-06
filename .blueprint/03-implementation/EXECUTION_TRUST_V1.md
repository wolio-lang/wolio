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
