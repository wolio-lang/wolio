`.blueprint/04-tasks/T308-capability-gated-time-fs-net.md`
# T308: Implement capability-gated `std::time`, `std::fs`, and `std::net`

| Field | Value |
|---|---|
| Milestone | `M14` |
| Priority | `P0` |
| Depends on | T307 |
| Blocks | T309 |
| Acceptance families | V3-IO (`std::time`, `std::fs`, `std::net`, and `[capabilities]`) |
| Bounded areas | `crates/wolio-semantic` (submodules `resolver`, `types`, `effects`, `graph`), `crates/wolio-runtime`, `crates/wolio-codegen` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T308.md` |

## Objective
Implement the capability-gated standard library modules `std::time`, `std::fs`,
and `std::net` and enforce package-level `[capabilities]` effect authorization
in `wolio.toml` (`WOLIO-EFFECT-001` and `HUMAN_REQUIRED` approval tier).

## Authority
- Normative: [CORE_V3.md](../02-specifications/language/CORE_V3.md) (Section 2 & Section 4: Capability-gated external effects), [APPROVAL_MATRIX_V1.md](../02-specifications/protocol/APPROVAL_MATRIX_V1.md), [BASELINE-V3.md](../BASELINE-V3.md)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V3.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V3.md) (Section 3.2 & Section 3.4)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `V3-IO`, M14 row of [DELIVERY_PLAN.md](../06-project-management/DELIVERY_PLAN.md), [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)

## Self-contained implementation context
- **`wolio.toml` `[capabilities]` policy (`crates/wolio-semantic::graph`, `crates/wolio-semantic::effects`):**
  ```toml
  [capabilities]
  allowed_effects = ["Console::Write", "Clock::Read", "Fs::Read", "Fs::Write", "Net::Http", "Wasi::Call"]
  ```
  - Recognized effect identifiers in V3: `"Console::Write"`, `"Clock::Read"`, `"Fs::Read"`, `"Fs::Write"`, `"Net::Http"`, `"Db::Query"`, `"Db::Tx"`, `"Secret::Use"`, `"Wasi::Call"`.
  - If `[capabilities]` is omitted in `wolio.toml`, `allowed_effects` defaults to `["Console::Write"]` (preserving 100% compatibility with V1/V2 console programs).
  - If any operation in the workspace declares an effect in `effects [...]` that is not present in `[capabilities].allowed_effects`, `wolio check` fails with `WOLIO-EFFECT-001` (`violation: { "observed": "<Effect>", "allowed_capabilities": [...] }`).
  - Normalized `[capabilities].allowed_effects` is hashed into the project policy snapshot hash (`wolio-semantic`), and external grant or quota increases to `[capabilities]` require `HUMAN_REQUIRED` approval.
- **`std::time` types and operations:**
  - `type Timestamp = Int;` (UTC Unix epoch milliseconds), `type Duration = Int;` (milliseconds).
  - `std::time::now() -> Timestamp` (`effects [Clock::Read]`).
  - `std::time::add(ts: Timestamp, delta: Duration) -> Timestamp` and `std::time::diff(a: Timestamp, b: Timestamp) -> Duration` (pure checked arithmetic, `effects []`).
- **`std::fs` types and operations:**
  - `type Path = String;`
  - `enum FsError { NotFound, PermissionDenied, InvalidPath, IoFault(String) }`
  - `std::fs::read_text(path: Path) -> Result<String, FsError>` (`effects [Fs::Read]`, tags returned `String` with `Provenance::Untrusted` for `T306` validation checks).
  - `std::fs::write_text(path: Path, content: String) -> Result<Unit, FsError>` (`effects [Fs::Write]`).
- **`std::net` types and operations:**
  - `record HttpRequest { method: String, url: String, body: String }`
  - `record HttpResponse { status: Int, body: String }`
  - `enum NetError { InvalidUrl, Timeout, ConnectionFailed, ProtocolError(String) }`
  - `std::net::http_send(req: HttpRequest) -> Result<HttpResponse, NetError>` (`effects [Net::Http]`, tags `HttpResponse.body` with `Provenance::Untrusted`).

## Scope
In scope:
- Parsing and hashing `[capabilities]` in `wolio.toml` and checking operation `effects [...]` against `allowed_effects` in `wolio-semantic` (effects submodule).
- Resolving, type-checking, and executing `std::time`, `std::fs`, and `std::net` in `wolio-semantic` (resolver/types submodules) and `wolio-runtime` (with C ABI runtime hooks for native codegen).
- Propagating `Provenance::Untrusted` on `std::fs::read_text` and `std::net::http_send` outputs.

Out of scope (owner):
- Schema-bound unit and ephemeral integration sandbox (`WOLIO-EFFECT-002`, T309); linear `resource` and `transaction` blocks (T310, T311).

## Normative requirements
- Every external effect (`Clock::Read`, `Fs::Read`, `Fs::Write`, `Net::Http`, `Db::Query`, `Db::Tx`, `Secret::Use`) must be both declared in the calling operation's `effects [...]` (propagating transitively) and authorized in `wolio.toml` `[capabilities]` (`WOLIO-EFFECT-001` if missing from either) (CORE_V3, V3-TASKS).
- Modifying `[capabilities]` in `wolio.toml` alters the project policy snapshot hash ; only external grant/quota increases or public schema breakage require `HUMAN_REQUIRED` (CORE_V3, APPROVAL_MATRIX_V1).
- Strings returned from `std::fs::read_text` and `std::net::http_send` are untrusted external inputs and subject to `T306` validation provenance (`WOLIO-SECURITY-001`) before constructing validated domain nominal types (CORE_V3).

## Acceptance criteria
Positive and boundary:
- [ ] Operations calling `std::time::now`, `std::fs::read_text`, `std::fs::write_text`, and `std::net::http_send` pass `wolio check` when declared in `dependencies [...]`, `effects [...]`, and `wolio.toml` `[capabilities]`
- [ ] Pure `std::time::add` and `std::time::diff` require no effects and fault with `WOLIO-RUNTIME-001` on 64-bit overflow
- [ ] `std::fs::read_text` and `std::fs::write_text` execute deterministically on controlled local temporary paths during `wolio run`

Rejection and failure:
- [ ] Calling `std::time::now`, `std::fs::*`, or `std::net::*` without declaring the effect in `effects [...]` fails with `WOLIO-EFFECT-001`
- [ ] Declaring `effects [Fs::Write]` or `effects [Net::Http]` when omitted from `wolio.toml` `[capabilities]` fails with `WOLIO-EFFECT-001`
- [ ] Passing unvalidated `std::fs::read_text` or `std::net::http_send` output directly into a domain nominal constructor without checked refinement construction fails with `WOLIO-SECURITY-001`

Completion:
- [ ] Common gates in EXECUTION_CONTRACTS pass; no unrelated changes
- [ ] Report written in `.execution/reports/T308.md`

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Evidence: `.execution/reports/T308.md` with `V3-IO` capability-gating and `std::time`/`fs`/`net` conformance results.

## Dependencies and open items
- Depends on: T307; blocks: T309.
- Open: [PREP-0045 C45-02](../../.execution/blockers/PREP-0045-runtime-boundary-conflicts.md)
  records the 9-effect `[capabilities].allowed_effects` list above versus
  `CORE_V3.md` §5's 11 external effects (which also include `Actor::Spawn` and
  `Actor::Send`). Settle whether `T308` recognizes all 11 identifiers up front
  or `T320` stages the two actor identifiers in one coordinated amendment before
  implementing `[capabilities]` validation.

## Revision 3.0 Session 7 network, filesystem, and four-clock runtime boundary (`ADR-020` / `ADR-021`)

- **Prior boundary:** `wolio.toml` `[capabilities]` static gating (`WOLIO-EFFECT-001`, `HUMAN_REQUIRED` on escalation) and `std::time`, `std::fs`, `std::net` resolution, typing, `UntrustedOrigin` tagging, and runtime execution.
- **New boundary:** Aligns `std::time`, `std::fs`, and `std::net` with Planes 1–4 of `INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY` §2 (`Domains 16–18`):
  1. **HTTP/network (`Domain 16`):** Executes strictly within `T025` default-deny network namespaces (Stage 1 offline, Stage 2 `T309` sandbox or broker-validated endpoint/TLS/post-redirect bounds); surfaces `NetError::Timeout`/`ConnectionFailed` without silent retry and never treats an HTTP timeout on a non-idempotent request as proof of remote non-execution (`commit_unknown` when financial).
  2. **Filesystem (`Domain 17`):** Confines `read_text`/`write_text` to `T025` opened-root directory FDs (blocking `..`/symlink/hardlink/mount escapes), rejects `Secret<T>` writes (`WOLIO-SECURITY-001`), and tags read strings `Provenance::Untrusted`.
  3. **Time (`Domain 18`):** Separates `std::time::now()` (`Clock::Read` wall-clock UTC ms, rejected in pure contexts and inside `transaction(handle)` by default) from the runtime's monotonic clock (supervision windows, `ask` timeouts, leases), verification's deterministic virtual clock, and `T046`'s trusted authority-freshness clock.
- **Owner:** `T308` (`crates/wolio-semantic`, `crates/wolio-runtime`, `crates/wolio-codegen`) for `[capabilities]` effect checking and `std::time`/`std::fs`/`std::net` primitives.
- **Excluded owner:** Does not own `T025` OS namespace setup, `T309` schema/OCI sandbox orchestration (`WOLIO-EFFECT-002`), `T311` transaction rollback/fencing, `T320` actor supervision clock, or `X9-01`/`X9-02` data-sized batch/retry engines (deferred).
- **Dependency:** Depends on `T307`; blocks `T309` (unchanged).
- **Diagnostic/response:** Retains `WOLIO-EFFECT-001`, `WOLIO-SECURITY-001`, `WOLIO-RUNTIME-001`, and typed `FsError`/`NetError`; no new diagnostic code.
- **Evidence:** `V3-IO` (`S7-10`, `S7-11`) capability-denial, opened-root path-escape rejection, timeout classification, clock-role separation, and `UntrustedOrigin` fixtures.
- **Acceptance impact:** Adds post-redirect/opened-root confinement, non-idempotent timeout non-assumption, and transaction-inner effect rejection checks (`S7-02`, `S7-10`, `S7-11`).
- **Prerequisites:** Accepted revision-3.0 baseline, `T307`, `T025` host confinement, and coordinated resolution of `C45-02`.
- **Compatibility rule:** Default `["Console::Write"]` when `[capabilities]` is omitted and `APPROVAL_MATRIX_V1` `HUMAN_REQUIRED` escalation triggers remain unchanged. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-021](../01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md), [INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY](../03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md).

## Revision 3.0 Session 11 `C45-02` complete 11-effect `[capabilities].allowed_effects` alignment (`ADR-020` / `ADR-025`)

- **Prior boundary:** Historical `T308` self-contained context listed 9 recognized V3 `[capabilities].allowed_effects` identifiers, omitting `"Actor::Spawn"` and `"Actor::Send"` already normatively required by `CORE_V3.md` §5 (`C45-02`).
- **New boundary:** Adopts `PREP-0045` `C45-02` Option 1 strictly per existing `CORE_V3.md` §5 (preserving historical lines per Rule 5): `T308`'s `[capabilities].allowed_effects` validator recognizes all **11** normative `CORE_V3` §5 external effect identifiers (`"Console::Write"`, `"Clock::Read"`, `"Fs::Read"`, `"Fs::Write"`, `"Net::Http"`, `"Db::Query"`, `"Db::Tx"`, `"Secret::Use"`, `"Wasi::Call"`, `"Actor::Spawn"`, `"Actor::Send"`), consistent with how `T308` already pre-registers `"Db::Query"`, `"Db::Tx"`, and `"Wasi::Call"` ahead of `T310`/`T316`. Actor AST, typing, supervision, and runtime execution remain exclusively owned by `T320`.
- **Owner:** `T308` (`crates/wolio-semantic::{resolver,types,effects,graph}`, `crates/wolio-runtime`, `crates/wolio-codegen`).
- **Excluded owner:** Does not own actor syntax/typing/runtime (`T320`), Stage 1/2 sandboxes (`T309`), transactions (`T310`–`T311`), or WASI runtime (`T316`–`T319`).
- **Dependency:** Depends on `T307`; blocks `T309` (unchanged).
- **Diagnostic/response:** Retains `WOLIO-EFFECT-001` for any unknown or unauthorized effect across all 11 identifiers (`HUMAN_REQUIRED` on external grant escalation).
- **Evidence:** `V3-IO` manifest validation fixtures covering all 11 recognized `CORE_V3` §5 effects and rejecting unknown effect identifiers in `.execution/reports/T308.md`.
- **Acceptance impact:** Closes `C45-02` cleanly across `T308` and `T320`.
- **Prerequisites:** Accepted Revision 3.0 baseline, `T307`, and `T025` host confinement.
- **Compatibility rule:** Default `["Console::Write"]` when `[capabilities]` is omitted and `APPROVAL_MATRIX_V1` 3-trigger escalation rules remain unchanged. Authority: [CORE_V3](../02-specifications/language/CORE_V3.md), [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md), [PREP-0045-runtime-boundary-conflicts](../../.execution/blockers/PREP-0045-runtime-boundary-conflicts.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T308` (`crates/wolio-semantic::{resolver,types,effects,graph}`, `crates/wolio-runtime`, `crates/wolio-codegen`).
- **Excluded owner:** Host OS namespace setup (`T025`), Stage 1/2 sandboxes (`T309`), linear `resource`/`transaction` (`T310`–`T311`), WASI (`T316`–`T319`), actor runtime (`T320`), and deferred batch/retry engines (`X9-01`/`X9-02`).
- **Semantic scope:** Manifest `[capabilities].allowed_effects` enforcement across all 11 `CORE_V3` §5 effects (`C45-02` resolved), plus capability-gated `std::time` (wall-clock separated from monotonic/virtual/authority clocks), `std::fs` (opened-root FD confined), and `std::net` (default-deny / post-redirect confined) with `Provenance::Untrusted` tagging.
- **Diagnostic/response:** Emits `WOLIO-EFFECT-001`, `WOLIO-SECURITY-001`, `WOLIO-RUNTIME-001`, and typed `FsError`/`NetError`; external capability escalation triggers `HUMAN_REQUIRED`.
- **Evidence:** `V3-IO` (`S7-02`, `S7-10`, `S7-11`) capability-gating, all-11-effect manifest check, opened-root path-escape rejection, clock-role separation, and `UntrustedOrigin` fixtures in `.execution/reports/T308.md`.
- **Positive acceptance:** Authorized `std::time`/`fs`/`net` calls pass `wolio check` and run inside `T025` confinement; pure `std::time::add`/`diff` need zero effects; all 11 `CORE_V3` §5 effects validate cleanly in `[capabilities]`.
- **Negative acceptance:** Undeclared or unauthorized effects (`WOLIO-EFFECT-001`), unknown effect strings, path traversal escapes, direct external effects inside `transaction`, and unvalidated FS/Net reads into nominals (`WOLIO-SECURITY-001`) fail.
- **Limitations:** Language/runtime I/O primitive boundary only; HTTP timeout on non-idempotent requests never proves remote non-execution (`commit_unknown` when financial), and live production brokers remain operator-provisioned (`G5`).
- **External prerequisites:** Accepted Revision 3.0 baseline, `T307`, and `T025` opened-root/default-deny host controls.
- **Dependency:** Depends on: `T307`; blocks: `T309`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
