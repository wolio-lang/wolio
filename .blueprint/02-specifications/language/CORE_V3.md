`.blueprint/02-specifications/language/CORE_V3.md`
# Core language V3 — WASI Component Model, Actor concurrency, capability I/O, transactions, and schema-driven sandboxes

Normative for the V3 profile in `BASELINE-V3.md` and anchored in
[ADR-010](../../01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md)
(Pillars 5, 6, and 7). Grammar version `3` (`[language] version = "3"`).
`CORE_V3` is a strict, upward-compatible superset of `CORE_V1.md` and `CORE_V2.md`.
Using V3 constructs in a project declaring `[language] version = "1"` or `"2"`
produces `WOLIO-FEATURE-001`.

## 1. Anti-workaround design rationale for V3

In large-scale industrial systems, AI agents introduce high-severity defects across
six structural boundaries:
1. **Test-hardcoding & hallucinated mocks:** AI writes `if (input == 42)` or
   hand-authors synthetic `with_mock` tables returning fake `Ok(...)` values to make
   broken code pass unit tests.
2. **Uncontrolled side effects in business logic:** AI calls live clocks, random
   generators, filesystems, or HTTP endpoints inside pure domain operations or unit tests.
3. **Secret leakage and unvalidated external data:** AI logs credentials in diagnostics
   or feeds unvalidated external payloads directly into trusted domain constructors.
4. **Partial state corruption on failure:** AI mutates external state across multiple
   calls without atomic rollback boundaries.
5. **Unsafe native FFI hazards:** Rigid host C-glue FFI invites pointer bugs, ABI
   mismatches, and host memory corruption across third-party libraries.
6. **Static-only concurrency bottleneck:** Pure static DAG execution alone cannot model
   long-lived stateful services, protocol state machines, or fault-tolerant concurrent I/O
   without reintroducing shared-memory races or `async`/`await` coloring.

V3 closes all six failure vectors through **Sandboxed WASI Component Model FFI (WIT)**,
**Process-Isolated Actors & Supervision Trees**, **Opaque `Secret<T>` & Nominal Refinement
Provenance**, **Transactional Resource Frames**, and **Two-Stage Schema-Driven Fuzzing &
Ephemeral Container Live Sandboxes**.

## 2. Grammar extensions over CORE_V2

```ebnf
declaration = [ "pub" ], ( nominal | record | enum | predicate | operation
                         | resource_decl | wit_import | actor_decl )
            | implementation | test | property_decl ;

import = "import", name, ";" ;
predicate = "predicate", ident, "(", [ params ], ")", "->", "Bool",
            "{", expr, "}" ;
resource_decl = "resource", ident, ";" ;

wit_import = "wit", ident, "=", string, "{", { wit_member }, "}" ;
wit_member = resource_decl | wit_op_sig ;
wit_op_sig = "operation", ident, "(", [ params ], ")", "->", type,
             "{", { clause }, "}" ;

actor_decl = "actor", ident, "(", [ fields ], ")", "->", type,
             "{", { clause }, block,
             "receive", "(", ident, ",", ident, ":", type, ")", block, "}" ;

operation = "operation", ident, "(", [ params ], ")", "->", type,
            "{", { clause }, "}" ;
params = param, { ",", param } ;
param = ident, ":", [ "resource" ], type ;

clause = ( "requires" | "ensures" ), expr, ";"
       | ( "effects" | "dependencies" | "errors" | "modifies" ), "[", [ names ], "]", ";"
       | "intent", string, ";" ;

test = "test", ident, "for", name, [ "with", test_env ], block ;
test_env = ( "schema" | "sandbox" ), "(", string, ")" ;

property_decl = "property", ident, "for", name, "(", [ fields ], ")",
                [ "with", test_env ],
                "{", [ "where", expr, ";" ], { statement }, expr, "}" ;

transaction_expr = "transaction", "(", ident, ")", block ;
old_expr = "old", "(", expr, ")" ;
supervise_expr = "supervise", "(", expr, ",", expr, ",", expr, ")", block ;
spawn_expr = "spawn", "(", expr, ")" ;
send_expr = "send", "(", expr, ",", expr, ")" ;
ask_expr = "ask", "(", expr, ",", expr, ",", expr, ")" ;
```

`transaction_expr`, `old_expr`, `supervise_expr`, `spawn_expr`, `send_expr`, and
`ask_expr` extend `primary` expressions in `CORE_V3`.
- Writing legacy `with_mock` blocks is forbidden (`WOLIO-ANALYZER-006`).
- Writing legacy C-FFI `foreign type` / `foreign operation` syntax fails with `WOLIO-SYNTAX-001`
  (superseded by `wit` Component Model declarations).

## 3. Standard library (`std::*`)

V3 ships deterministic builtin standard library modules (requiring explicit
`import std::<module>;` and `dependencies [...]` declarations):

| Module | Provided types and operations | Effects |
|---|---|---|
| `std::string` | `len`, `slice`, `contains`, `starts_with`, `ends_with`, `trim`, `split`, `parse_int`, `parse_decimal` | pure (`[]`) |
| `std::collections` | `sort_int`, `dedup_int`, `reverse`, `zip`, `take`, `drop` over `List<T>` / `Map<K,V>` / `Set<T>` | pure (`[]`) |
| `std::math` | `abs`, `min`, `max`, `clamp`, `pow_checked` | pure (`[]`) |
| `std::json` | `Value` enum, `parse(String) -> Result<Value, JsonError>`, `stringify(Value) -> String` | pure (`[]`) |
| `std::time` | `Timestamp`, `Duration`, `now() -> Timestamp` | `Clock::Read` for `now` |
| `std::crypto` | `sha256(Bytes) -> Bytes`, `hmac_sha256(Secret<Bytes>, Bytes) -> Bytes`, `constant_time_eq` | `Secret::Use` for HMAC |
| `std::fs` | `read_text(Path) -> Result<String, FsError>`, `write_text(Path, String) -> Result<Unit, FsError>` | `Fs::Read`, `Fs::Write` |
| `std::net` | `http_send(HttpRequest) -> Result<HttpResponse, NetError>` | `Net::Http` |
| `std::env` | `read_secret(String) -> Result<Secret<String>, EnvError>` | `Secret::Use` |

## 4. Opaque `Secret<T>` and validation provenance

- `Secret<T>` (`T` in `String`, `Bytes`) is an opaque builtin generic wrapper.
- **No literal construction in production source:** `Secret` values can only be
  obtained from capability-gated host adapters (`std::env::read_secret`) or sandboxed
  test environment fixtures; constructing a `Secret` from a literal in production code
  fails with `WOLIO-SECURITY-001`.
- **No `.value`, equality `==`, `console::print`, `format(...)`, or `std::json`
  serialization:** `Secret<T>` has no `.value` field and is rejected by `format`,
  `console::print`, and `std::json::stringify` (`WOLIO-SECURITY-001`). Only
  explicitly authorized sinks declaring effect `Secret::Use` may consume `Secret<T>`.
- **Validation provenance via Nominal Refinement Types:** Values originating from
  external untrusted sources (`std::json`, `std::fs`, `std::net`, `wit` calls) carry
  an `UntrustedOrigin` taint tag in `wolio-semantic::effects`. They cannot construct
  a trusted domain nominal type directly; they must pass through a First-Class Nominal
  Refinement smart constructor (`R::try_from(raw) -> Result<R, RefinementError>`) or an
  operation returning a refined nominal type (`WOLIO-SECURITY-001`).

## 5. Capability-gated I/O, Schema-Driven Fuzzing & Ephemeral Sandboxes

- Every external effect (`Console::Write`, `Clock::Read`, `Fs::Read`, `Fs::Write`,
  `Net::Http`, `Db::Query`, `Db::Tx`, `Secret::Use`, `Wasi::Call`, `Actor::Spawn`,
  `Actor::Send`) is both:
  1. Statically tracked in `effects [...]` (propagating transitively as in V1), and
  2. Checked against `[capabilities]` in `wolio.toml` (external escalations require
     `HUMAN_REQUIRED` approval per `APPROVAL_MATRIX_V1.md`).
- **Abolition of Hand-Authored `with_mock` Tables (`WOLIO-ANALYZER-006`):**
  Agents are strictly forbidden from hand-authoring fake `with_mock` tables inside tests.
- **Two-Stage Hermetic Verification Pipeline:**
  1. **Stage 1 — Hermetic Schema-Driven Fuzzing (Unit Verification):**
     Test and `property` declarations binding an authoritative external schema
     (`test name for Op with schema("openapi/orders.yaml") { ... }`, supporting OpenAPI,
     JSON Schema, Protobuf, SQL DDL, and WIT definitions registered in `wolio.toml`
     `[schemas]`) execute against deterministically synthesized schema-compliant payloads
     (and edge/boundary perturbations) with zero live network/filesystem access.
     Calling unconfigured external I/O in a unit test fails with `WOLIO-EFFECT-002`.
  2. **Stage 2 — Ephemeral Container Live Sandboxes (Integration Verification):**
     Integration tests marked `with sandbox("<profile>")` execute against real,
     ephemeral containerized services (e.g., PostgreSQL, Redis, Kafka, HTTP mock/service
     containers) declared in `wolio.toml` `[sandbox]` and orchestrated deterministically
     by the local Testcontainers/Docker harness (`wolio verify --integration`). All host
     calls stay strictly inside the ephemeral sandbox network/filesystem namespace.

## 6. Stateful `resource` handles, `modifies`, `old(expr)`, and `transaction` blocks

```wol
operation Transfer(db: resource DbHandle, from: AccountId, to: AccountId, amount: PositiveDecimal) -> Result<Unit, TxError> {
    modifies [db];
    ensures match (result) {
        Result::Ok(_) => AccountBalance(db, from) == old(AccountBalance(db, from)) - amount.value,
        Result::Err(_) => AccountBalance(db, from) == old(AccountBalance(db, from))
    };
    effects [Db::Tx];
    dependencies [Debit, Credit];
    errors [TxError::InsufficientFunds, TxError::AccountMissing];
}
```

- **Scope-bound lexical acquisition:**
  - Resource handles cannot be constructed from raw values or literals.
  - `Resource::acquire::<T>(config)` is permitted in package `main`, authorized
    capability adapter operations, and schema/sandbox test environments (registered schema adapters in unit mode,
    real ephemeral services in integration mode).
- **Strict linearity and non-aliasing rules (`WOLIO-RESOURCE-001`):**
  - **No aliased rebinding:** `let b2 = b;` is forbidden statically.
  - **No duplicate argument passing:** Passing the same resource binding twice (`f(db, db)`) fails statically.
  - **No escaping or embedding:** A `resource` handle cannot be stored in fields of ordinary `record`s, `enum` payloads, `Option`, `Result`, `List`, `Map`, `Set`, or actor messages (`send`/`ask`).
  - **No escaping returns:** Returning a resource handle without explicit linear transfer fails statically.
- **Frame conditions, snapshots, and atomic rollback:**
  - Operations mutating a resource must declare `modifies [handle];` and a resource effect (`Db::Tx`, etc.).
  - `old(expr)` inside `ensures` captures the entry snapshot of a pure inspector before the body runs.
  - `transaction (handle) { ... }` captures a checkpoint (`tx_begin`); `Result::Ok` commits (`tx_commit`), whereas `Result::Err` or any fault rolls back (`tx_rollback`) before returning or surfacing the fault. Optional `ensures` and `old` snapshots run only in adversarial fuzz verification, after commit/rollback; they do not control production transaction atomicity.

### Financial transaction and failure boundary

`transaction(handle)` is valid only for a resource adapter that declares its
checkpoint, commit, and rollback scope. Rollback covers that adapter state; it
does not undo a network, filesystem, clock, WASI, or actor-send effect. Such
effects are rejected in a transaction unless a future adapter explicitly declares
deferred or compensating behavior. A rollback failure is surfaced as a distinct
adapter failure and cannot be reported as a successful commit.

Applications classify outcomes as `rejected_before_commit`, `rolled_back`,
`rollback_failed`, `committed`, or `commit_unknown`. A timeout or lost response
after a commit attempt is `commit_unknown` until an adapter or ledger
reconciliation resolves it; timeout is not payment failure. Retry/deduplication
requires an application-defined operation identity, namespace, and retention
interval recorded by the durable adapter. Actor restart does not cancel an
external effect, resend a message, or provide exactly-once delivery.

Persisted records and replay require a schema identifier/version, canonical
encoding hash, and explicit migration/replay rule. Field-name stability alone is
not a migration guarantee; language, protocol, runtime ABI, and persisted-data
compatibility are separate scopes.

## 7. Adversarial property fuzzing (`property` and `wolio verify --fuzz`)

```wol
property clamp_bounds for Clamp(x: NonNegativeInt) {
    where x.value <= 1000000;
    match (Clamp(x)) {
        Result::Ok(v) => v.value <= 10 && v.value >= 0,
        Result::Err(_) => true
    }
}
```

- `property <name> for <op>(<params>) { [where <precondition>;] <bool_expr> }`
  declares a deterministic, seed-reproducible property specification.
- Under **Adversarial Dual-Agent Property Synthesis** (`ADR-010` Pillar 1), the Critic
  Agent authors adversarial `property` specs and schema-fuzz constraints independently of
  the Generator Agent's implementation.
- `wolio verify --fuzz` synthesizes deterministic boundary values, schema-driven payloads,
  and SplitMix64 PRNG inputs (default 256 cases per operation/property using fixed seed
  `0x574F4C494F33`) satisfying parameter refinement constraints and optional `where`/`requires`.
  Any falsification shrinks deterministically to a minimal counterexample (`WOLIO-FUZZ-001`),
  defeating AI test-hardcoding (`W05`).

## 8. Sandboxed WASI Component Model FFI (WIT)

Wolio uses the **WebAssembly System Interface (WASI) Component
Model** as its current foreign interop boundary, governed by **Wasm Interface Types (WIT)**.
This boundary is an adapter contract, not a claim that component behavior or all resource risks are safe:

```wol
pub wit CsvParser = "vendor:csv/parser@1.1.0" {
    resource Reader;
    operation Parse(raw: NonEmptyString) -> Result<List<String>, WitError> {
        effects [Wasi::Call];
        errors [WitError::Trap, WitError::DecodeError, WitError::FuelExhausted, WitError::MemoryLimit];
        intent "Parse a finite CSV input using the pinned component interface.";
    }
}
```

- **Manifest Capability Gating (`[capabilities.wasi]` in `wolio.toml`, `WOLIO-WASI-001`):**
  ```toml
  [capabilities.wasi]
  allowed_components = [
    { id = "vendor:csv/parser@1.1.0", path = "components/csv.wasm", wit_path = "components/csv.wit", sha256 = "sha256:...", wit_sha256 = "sha256:...", max_memory_mb = 64, fuel_limit = 1000000 }
  ]
  ```
  - Digest ellipses above are illustrative placeholders; actual manifests require 64 lowercase hex digits.
  - Importing any WASI component not explicitly registered with its pinned SHA-256
    digest in `wolio.toml [capabilities.wasi]` fails statically with `WOLIO-WASI-001`.
  - Expanding allowed components, host imports, or quotas triggers `HUMAN_REQUIRED`.
    In-envelope internal binding edits are `AUTO`; breaking exported WIT schemas use
    the public-schema trigger in `APPROVAL_MATRIX_V1.md`.
- **Hermetic Linear-Memory Sandbox:**
  - Third-party packages (compiled from Rust, C/C++, Go, etc. to WASI components) run
    inside isolated WebAssembly component instances via the embedded WASI runtime.
  - WIT components cannot receive Wolio host pointers through the defined ABI. Out-of-bounds linear-memory accesses or
    infinite loops inside foreign components trap at the Wasm sandbox boundary or
    exhaust `fuel_limit`/`max_memory_mb` and marshal deterministically into
    `Result::Err(WitError::Trap | WitError::FuelExhausted | WitError::MemoryLimit)` without
    crashing the host runtime; business correctness and denial-of-service resistance remain
    separate adapter/policy obligations.
- **WIT Canonical ABI & Linear Resource Handles (`WOLIO-WASI-002`):**
  - Wolio scalar types, fixed-width integers (`UInt8`..`UInt32`, `Int8`..`Int32`), `String`,
    `Bytes`, `List<T>`, `Option<T>`, `Result<T, E>`, records, and closed enums marshal cleanly
    over the WIT Canonical ABI.
  - WIT `resource` handles obey Wolio's strict linearity and non-storability rules (`WOLIO-WASI-002`:
    cannot be aliased or embedded inside ordinary records, enums, or collections; compiler
    auto-invokes WIT `[resource-drop]` at lexical scope exit).
- **Mandatory Effect (`Wasi::Call`):** Every operation calling a WIT component operation
  must declare `effects [Wasi::Call]`. In Stage 1 unit verification, WIT interfaces use
  automatically synthesized WIT-schema payloads or deterministic embedded WASI sandbox
  execution (with zero host OS access).

## 9. Fixed-width integer scalar types for WASI WIT & systems interop

To support WIT Canonical ABI types (`u8`, `u16`, `u32`, `s8`, `s16`, `s32`), binary
protocols, and systems calculations without raw pointers or undefined behavior, V3 provides
six exact fixed-width integer scalar types:

| Type | Bit width | Signedness | Min value | Max value | WIT / Native LLVM Type |
|---|---|---|---|---|---|
| `UInt8` | 8-bit | Unsigned | `0` | `255` | `u8` / `i8` |
| `UInt16` | 16-bit | Unsigned | `0` | `65535` | `u16` / `i16` |
| `UInt32` | 32-bit | Unsigned | `0` | `4294967295` | `u32` / `i32` |
| `Int8` | 8-bit | Signed | `-128` | `127` | `s8` / `i8` |
| `Int16` | 16-bit | Signed | `-32768` | `32767` | `s16` / `i16` |
| `Int32` | 32-bit | Signed | `-2147483648` | `2147483647` | `s32` / `i32` |

- **Checked arithmetic & bitwise operations:** Operators `+`, `-`, `*`, `/`, `%` and
  bitwise primitives (`bit_and`..`bit_shr` with `0 <= n < width`) perform strictly checked
  operations (`WOLIO-RUNTIME-001` on overflow, underflow, or divide-by-zero).
- **Explicit checked conversions:** Narrowing constructors (`UInt8::from_uint`, `Int8::from_int`,
  etc.) fault with `WOLIO-RUNTIME-001` if out of range; widening functions (`UInt8::to_uint(x)`,
  `Int8::to_int(x)`, and the corresponding wider-type functions) preserve exact values; implicit coercions fail (`WOLIO-TYPE-001`).

## 10. Process-isolated Actor Model & Supervision Trees

Wolio V3 supersedes the earlier pure-static-DAG-only concurrency limitation (`ADR-010`
Pillar 7) by adding **Process-Isolated Actors** and **Erlang-Style Supervision Trees**,
while strictly preserving zero shared memory, zero mutexes, and zero `async`/`await`
function coloring:

```wol
pub record AccountState {
    balance: NonNegativeInt
}
pub enum AccountMsg {
    SetBalance(NonNegativeInt),
    GetBalance(Reply<NonNegativeInt>)
}
pub actor BankAccount(initial: NonNegativeInt) -> AccountState {
    effects [Actor::Send];
    dependencies [Actor::reply];
    intent "Maintain an isolated balance and answer typed queries.";
    { AccountState { balance: initial } }
    receive (curr, msg: AccountMsg) {
        match (msg) {
            AccountMsg::SetBalance(value) => AccountState { balance: value },
            AccountMsg::GetBalance(reply_to) => {
                Actor::reply(reply_to, curr.balance);
                curr
            }
        }
    }
}
```

- **Process-Isolated Private State:**
  - Each `actor` executes in an isolated lightweight execution context with strictly
    private state (`StateType`). No pointer or mutable reference can be shared across actors.
  - The initialization block produces the baseline `StateType` value and acts as the
    deterministic reset checkpoint upon restart.
- **Sequential Bounded Mailbox & Typed Message Passing:**
  - `ActorRef<Msg>` is an opaque, immutable capability handle to a running actor's mailbox.
  - Messages (`Msg`) must be strictly immutable nominal/algebraic types (sending linear
    `resource` handles or un-sendable references inside a message fails with `WOLIO-ACTOR-001` /
    `WOLIO-TYPE-001`).
  - Each actor dequeues and executes `receive (curr, msg)` strictly **one message at a time**
    in FIFO order, transitioning from `curr` to the returned next `StateType` atomically.
  - `spawn(ActorCtor(args)) -> Result<ActorRef<Msg>, ActorError>` creates a supervised child
    actor (`effects [Actor::Spawn]`). Calling `spawn` outside an enclosing `supervise` block
    or entrypoint supervisor fails statically (`WOLIO-ACTOR-001`).
  - `send(ref, msg) -> Result<Unit, ActorError>` enqueues a message asynchronously into a
    bounded mailbox (`effects [Actor::Send]`), returning `Result::Err(ActorError::MailboxFull | ActorError::DeadActor)`
    if bounded capacity is reached or the target has terminated.
  - `ask(ref, fn(r) => Msg, timeout_ms) -> Result<R, ActorError>` sends a
    one-shot typed `Reply<R>` channel inside `Msg` and awaits the reply up to `timeout_ms`
    without introducing `async`/`await` coloring (`effects [Actor::Send]`).
    `Actor::reply(reply_to: Reply<R>, value: R) -> Unit` fulfills the linear one-shot reply
    at most once.
- **Hierarchical Supervision Trees (`supervise`):**
  - Builtin `RestartStrategy` enum: `OneForOne`, `AllForOne`, `RestForOne`.
  - `supervise (strategy, max_restarts, window_ms) { ... }` establishes a supervision scope
    managing all child actors spawned within it:
    - **Fail-Stop Isolation:** If an actor handler faults (`WOLIO-RUNTIME-001`, contract fault,
      or unhandled trap), that actor terminates immediately without corrupting peer state.
    - **Restart Semantics:** `OneForOne` restarts only the failed child from its initial state
      checkpoint; `AllForOne` restarts all children in the supervisor; `RestForOne` restarts
      the failed child and all siblings spawned after it.
    - **Resource Budget Escalation:** Exceeding `max_restarts` within `window_ms` terminates the supervisor
      with `ActorError::SupervisorExhausted` and surfaces budget escalation (`HUMAN_REQUIRED`
      when manifest quotas must be adjusted).
- **Context Spine Export:** All `actor` declarations, `Msg` sum types, `StateType` schemas,
  and supervision topologies are exported automatically into the schema-versioned Context Spine root and per-module detail files under `.wolio/context/`.

## 11. WIT mapping, ownership, and actor lifecycle clarifications

The `wit` block is a checked Wolio projection of the pinned WIT interface, not
arbitrary host declarations. Member names/signatures must match that interface.
`Bool` maps to `bool`, `Int`/`UInt` to `s64`/`u64`, fixed-width integers to their
WIT widths, `String` to UTF-8 `string`, `Bytes` to `list<u8>`, and `Unit` to the
empty tuple. Lists/options/results/records/closed sums map recursively; nominal
wrappers erase only for encoding and are revalidated on decoding. `Decimal`,
`Stream`, `Secret`, `ActorRef`, and `Reply` have no implicit WIT mapping.
Unsupported or mismatched shapes fail `WOLIO-TYPE-001`.

Every imported operation returns an outer `Result<T, WitError>`; a WIT business
error remains a typed inner `Result` in `T`. `WitError` is the closed enum
`{ Trap, DecodeError, FuelExhausted, MemoryLimit }`, and all four variants must
appear in its `errors` list. Bad decoded refinements become `DecodeError`;
optional clauses are evaluated only in fuzz mode. Host imports default to deny
and may use only manifest-authorized network/filesystem/service adapters.
Component bytes and WIT bytes must match pinned digests before instantiation;
there is no dynamic native library fallback or ambient host access.

WIT resources use opaque instance-scoped handles, never host pointers. Borrowed
`resource` parameters cannot escape a call. The sole storage exception is an owned
WIT resource returned in the outer `Result` of an imported constructor: the caller
must immediately exhaustively match it, moving the successful handle into a lexical
binding. It cannot be copied, captured, stored in a collection/record/message, or
returned from a user operation. The compiler drops it exactly once at scope exit
or unwinding. Each actor has its own component instances; handles never cross actors.

Actor initialization and each handler return exactly the declared state type.
The message type is a closed nominal enum/record; effects/dependencies include
both initialization and handler bodies. Calls remain acyclic; message graphs may
contain cycles. `spawn` requires `Actor::Spawn`; `send`, `ask`, and `Actor::reply`
require `Actor::Send`. `ActorRef` may be copied as a typed mailbox capability.
`Reply<R>` is the only linear message-field exception: an `ask` factory must place
it exactly once in the outgoing message, a handler may fulfill it at most once,
and it cannot be retained in actor state, cloned, or sent onward. Late replies
after timeout are discarded; duplicate use is rejected statically.

`ActorError` is the closed enum `{ MailboxFull, DeadActor, Timeout,
SupervisorExhausted }`. `ask` takes a `PositiveInt` timeout in milliseconds and
returns `Timeout` if no reply arrives; timeout does not cancel/retract a message
already enqueued. There is no exactly-once external side-effect guarantee.
The runtime schedules other actors while a handler waits; its mailbox remains
sequential. Cyclic asks can time out and are not claimed deadlock-free.

`supervise` takes `RestartStrategy`, `NonNegativeInt` max_restarts, and `PositiveInt`
window_ms. Scope exit stops/joins children, drops queued messages and resources,
and invalidates child references. References cannot escape that scope. Restarts
reuse a child's mailbox identity but reset private state to its successful initial
checkpoint, discard queued/in-flight messages, and invalidate pending replies.
External effects already performed are not rolled back. Restart windows use a
monotonic runtime clock; verification uses a recorded deterministic schedule and
virtual clock. FIFO means runtime enqueue order; ordering between concurrent
senders is not globally deterministic. Capture ordering/restart traces for replay.

`max_actors` and `max_mailbox_depth` are positive manifest resource quotas; missing
actor quotas reject actor execution instead of silently supplying unlimited values.
Full mailboxes return `MailboxFull`; dead references return `DeadActor`; inability
to create/restart within quotas returns `SupervisorExhausted`. Exhausting the
restart window stops the affected supervisor subtree. These runtime failures do
not grant approval; only a proposed quota/capability increase invokes the approval
protocol. Static ownership/topology violations use `WOLIO-ACTOR-001`.

Resource inspectors in optional clauses (including `AccountBalance` in the
illustrative transfer signature) are schema-provided, typed, read-only snapshot
accessors, not arbitrary user operation calls. They observe the harness snapshot,
perform no live I/O and cannot mutate or retain a handle. V3 predicates may borrow
resource parameters only for these snapshot inspections in fuzz evaluation;
resource capture by ordinary stream callbacks is still forbidden. T310 owns this
restricted inspector interface. The transfer signature assumes its domain types
and schema accessors are declared by its fixture project.

## 12. Semantic and backend boundary

The CORE_V3 semantic model and WIT contracts do not depend on LLVM or MLIR.
`VerifiedWolioIr` must preserve effects, faults, refinements, evaluation order,
ownership/lifetime obligations, and observable results before code generation.
Structural IR validation, interpreter/native differential testing, and any semantic
preservation proof are separate evidence methods. Unsupported targets or WIT shapes
fail explicitly; no backend may silently change meaning. The scalar IR does not
represent tensor, autodiff, or GPU computation.

## Session 4 verification authority

Test environment syntax above resolves registered IDs. Schema provenance,
transitive reference pinning, two-stage coverage and sandbox cleanup are defined
by [EVIDENCE_MODEL](../verification/EVIDENCE_MODEL.md); root-cause payloads and
ANALYZER-006 rejection are defined by [DIAGNOSTIC_SPEC](../verification/DIAGNOSTIC_SPEC.md).
An unavailable required live service is not_run and blocks the gate. Handwritten
external response substitutions cannot replace either stage.
