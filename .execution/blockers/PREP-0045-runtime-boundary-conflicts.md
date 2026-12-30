# PREP-0045 — Session 7 runtime and standard-library documentation conflicts

Discovered 2026-12-28 during Session 7 (`Industrial runtime, financial semantics,
and external world`). Per global rule 4, `.blueprint/DOCUMENT_AUTHORITY.md` §3,
and `.blueprint/04-tasks/EXECUTION_CONTRACTS.md` §2, these conflicts are recorded
with exact sources and explicit resolution proposals without silently picking a
replacement semantic rule or erasing historical task prose.

---

## C45-01 — Stale legacy `for` loop prose in `T302` versus `CORE_V2` finite streams

### Exact conflicting sources

| Source | Active text |
|---|---|
| [T302-cow-refcount-collections.md](../../.blueprint/04-tasks/T302-cow-refcount-collections.md) (`Self-contained implementation context`, `Scope`, `Acceptance criteria`, `Verification`) | Refers to `In for (item in src with acc: List<T> = init)`, `pushing N = 10_000 elements in a bounded for loop`, and `inside a bounded for loop executes in-place (rc == 1) with O(N) allocations`. |
| [CORE_V2.md §1–§2, §4](../../.blueprint/02-specifications/language/CORE_V2.md) and [T204-v2-loop-predicate-parser.md](../../.blueprint/04-tasks/T204-v2-loop-predicate-parser.md) | Removes legacy `for (...) { bound ...; invariant ...; ... }` loop syntax completely (`WOLIO-SYNTAX-001`) and requires iteration/accumulation exclusively via finite functional stream combinators (`Stream::range(0, 10000).fold(List::empty::<Int>(), fn(acc, x) => List::push(acc, x))`). |
| [ADR-014 C12-01](../../.blueprint/01-architecture/decisions/ADR-014-assurance-workflow-and-roadmap-migration.md) | Reconciled the identical stale `bounded for loop` prose in `T216`, confirming finite pure streams are the sole V2/V3 iteration surface. |

### Impact and proposed explicit resolution

- **Impact:** An implementer executing `T302` literally cannot write a Wolio
  conformance/benchmark fixture using `for (item in src with acc...)` because the
  V2/V3 parser rejects `for`/`in`/`bound`/`invariant` with `WOLIO-SYNTAX-001`.
  Session 7 runtime ownership/CoW/drop rules remain independent of surface loop
  syntax, so Session 7 design is not blocked, but `T302` implementation decisions
  on accumulator fixture syntax must not guess silently.
- **Explicit resolution proposal (for Session 11 migration or owner-approved
  contract cleanup):** Amend `T302-cow-refcount-collections.md` in place under
  `ADR-020` to replace `for (item in src with acc: List<T> = init)` / `bounded for loop`
  with `Stream::fold` accumulator last-use transfer (`Stream::range(0, 10000).fold(...)`)
  while preserving `Arc::make_mut`, `WolioListHeader`/`WolioMapHeader` atomic
  refcounts, `is_unique_hint`, `O(N)` in-place CoW complexity, and
  `wolio_rt_live_allocations() == 0` zero-leak verification.

### Session 11 candidate resolution addendum (`ADR-025`, `PREP-0049`, 2026-12-29)

Resolved at candidate-design level by
[ADR-025](../../.blueprint/01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md)
(`S11-02`) and an explicit 10-element `ADR-020` Session 11 `Revision` section in
[T302-cow-refcount-collections.md](../../.blueprint/04-tasks/T302-cow-refcount-collections.md):
the stale `for (item in src with acc...)` / `bounded for loop` wording is
superseded in place by finite `Stream::fold` accumulator transfer
(`Stream::range(0, 10000).fold(...)`), enforcing `CORE_V2` §2 and `T204`
(`WOLIO-SYNTAX-001` on `for`) without inventing any new syntax. Original
discovery text above is preserved as audit history.

---

## C45-02 — `T308` 9-effect `[capabilities].allowed_effects` list versus `CORE_V3` 11 external effects (`Actor::Spawn`, `Actor::Send`)

### Exact conflicting sources

| Source | Active text |
|---|---|
| [CORE_V3.md §5](../../.blueprint/02-specifications/language/CORE_V3.md) and [EXTENSION_BOUNDARIES.md §2](../../.blueprint/02-specifications/EXTENSION_BOUNDARIES.md) | Lists 11 external effects checked against both `effects [...]` and `[capabilities]` in `wolio.toml`: `Console::Write`, `Clock::Read`, `Fs::Read`, `Fs::Write`, `Net::Http`, `Db::Query`, `Db::Tx`, `Secret::Use`, `Wasi::Call`, `Actor::Spawn`, `Actor::Send`. |
| [T308-capability-gated-time-fs-net.md](../../.blueprint/04-tasks/T308-capability-gated-time-fs-net.md) (`Self-contained implementation context`) | States: `Recognized effect identifiers in V3: "Console::Write", "Clock::Read", "Fs::Read", "Fs::Write", "Net::Http", "Db::Query", "Db::Tx", "Secret::Use", "Wasi::Call"` (9 identifiers, omitting `"Actor::Spawn"` and `"Actor::Send"`). |
| [T320-actor-runtime-supervision.md](../../.blueprint/04-tasks/T320-actor-runtime-supervision.md) | Requires `Actor::Spawn` and `Actor::Send` in operation/actor `effects [...]` and `max_actors`/`max_mailbox_depth` in `[capabilities.resources]`, without explicitly stating whether `T308` pre-registers `"Actor::Spawn"`/`"Actor::Send"` in `[capabilities].allowed_effects` or `T320` extends `allowed_effects` at `M14` end. |

### Impact and proposed explicit resolution

- **Impact:** Without an explicit staging rule, `T308` might reject `"Actor::Spawn"`
  and `"Actor::Send"` in `wolio.toml` `[capabilities].allowed_effects`, or `T320`
  might omit `allowed_effects` manifest validation for actor operations, violating
  `CORE_V3.md` §5.
- **Explicit resolution proposal:** Adopt one of two coordinated options in
  Session 11 / owner review:
  1. **Recommended (complete V3 enum in `T308`, actor syntax gated by `T320`):**
     Include `"Actor::Spawn"` and `"Actor::Send"` in `T308`'s recognized V3
     `[capabilities].allowed_effects` set so all 11 `CORE_V3` §5 effects are
     uniformly gated by `[capabilities]` (`WOLIO-EFFECT-001` / `HUMAN_REQUIRED`),
     while `actor`/`spawn`/`send`/`ask`/`supervise` AST/runtime execution remains
     owned by `T320`; OR
  2. **Staged extension:** Keep `T308` at 9 effects and explicitly add
     `[capabilities].allowed_effects` registration of `"Actor::Spawn"` and
     `"Actor::Send"` to `T320`'s normative requirements and `V3-ACTOR` fixtures.

### Session 11 candidate resolution addendum (`ADR-025`, `PREP-0049`, 2026-12-29)

Resolved at candidate-design level by
[ADR-025](../../.blueprint/01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md)
(`S11-02`) via coordinated `ADR-020` Session 11 revisions on
[T308-capability-gated-time-fs-net.md](../../.blueprint/04-tasks/T308-capability-gated-time-fs-net.md)
and [T320-actor-runtime-supervision.md](../../.blueprint/04-tasks/T320-actor-runtime-supervision.md)
adopting **Option 1** strictly per existing `CORE_V3.md` §5: `T308` recognizes
all 11 `CORE_V3` §5 `[capabilities].allowed_effects` identifiers (`"Actor::Spawn"`
and `"Actor::Send"` included alongside already-pre-registered `"Db::Query"`,
`"Db::Tx"`, and `"Wasi::Call"`), while `T320` retains exclusive ownership of
actor AST, typing, supervision, runtime execution, and `V3-ACTOR` fixtures.
Original discovery text above is preserved as audit history; `C45-03` and
`D12-02` remain explicitly `OPEN`.

---

## C45-03 — `std::secret::to_bytes` in `T306` versus `CORE_V3` §3 and `IMPLEMENTATION_SPECIFICATION_V3` §3.2 module inventory

### Exact conflicting sources

| Source | Active text |
|---|---|
| [T306-opaque-secret-validation-provenance.md](../../.blueprint/04-tasks/T306-opaque-secret-validation-provenance.md) (`Self-contained implementation context`, `Scope`) | States: `Production code may only obtain Secret<T> from std::env::read_secret(key: String) -> Result<Secret<String>, EnvError> (or Secret<Bytes> via std::secret::to_bytes(Secret<String>) -> Secret<Bytes>, requiring effects [Secret::Use]).` |
| [T307-std-crypto-module.md](../../.blueprint/04-tasks/T307-std-crypto-module.md) | Requires `Secret<Bytes>` as the first parameter of `std::crypto::hmac_sha256(key: Secret<Bytes>, message: Bytes) -> Bytes`. |
| [CORE_V3.md §3](../../.blueprint/02-specifications/language/CORE_V3.md) and [IMPLEMENTATION_SPECIFICATION_V3.md §3.2](../../.blueprint/03-implementation/IMPLEMENTATION_SPECIFICATION_V3.md) | The normative V3 `std::*` module table lists 9 modules (`std::string`, `std::collections`, `std::math`, `std::json`, `std::time`, `std::crypto`, `std::fs`, `std::net`, `std::env`) and does not register a `std::secret` module or list `to_bytes` under `std::env`. |

### Impact and proposed explicit resolution

- **Impact:** Production code must convert `Secret<String>` (from `std::env::read_secret`)
  into `Secret<Bytes>` (for `std::crypto::hmac_sha256`), and `CORE_V3` requires every
  `std::*` module to be explicitly imported (`import std::<module>;`). Leaving
  `std::secret` unregistered in `CORE_V3` §3 makes it ambiguous whether `import std::secret;`
  is a legal V3 builtin module or whether `secret_to_bytes` belongs in `std::env`
  or `Secret::to_bytes`.
- **Explicit resolution proposal:** In a coordinated V3 language/task amendment
  (Session 11 / owner review), choose one canonical surface and update `CORE_V3` §3,
  `IMPLEMENTATION_SPECIFICATION_V3` §3.2, and `T306`/`T307` together:
  1. **Option A (minimal module surface, aligns with existing 9-module table):**
     Add `read_secret_bytes(String) -> Result<Secret<Bytes>, EnvError>` or
     `secret_to_bytes(Secret<String>) -> Secret<Bytes>` (`effects [Secret::Use]`)
     to `std::env` (or builtin type constructor `Secret::to_bytes(Secret<String>) -> Secret<Bytes>`
     requiring `effects [Secret::Use]`); OR
  2. **Option B (preserve `T306` spelling):** Register `std::secret` (`to_bytes(Secret<String>) -> Secret<Bytes>`,
     `effects [Secret::Use]`) as the 10th builtin module in `CORE_V3` §3 and
     `IMPLEMENTATION_SPECIFICATION_V3` §3.2.

---

## Inherited open conflict preserved

- **[PREP-0027 D12-02](PREP-0027-final-audit-conflicts.md):** `T304` `std::math::clamp`
  ordinary-mode invalid-range fault versus fuzz-only `WOLIO-CONTRACT-002` remains
  explicitly `OPEN`. Session 7 does not alter `std::math::clamp` or choose a
  replacement rule.
