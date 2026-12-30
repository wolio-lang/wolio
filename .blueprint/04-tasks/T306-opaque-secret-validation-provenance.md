`.blueprint/04-tasks/T306-opaque-secret-validation-provenance.md`
# T306: Enforce opaque `Secret<T>` and validation provenance (`WOLIO-SECURITY-001`)

| Field | Value |
|---|---|
| Milestone | `M13` |
| Priority | `P0` |
| Depends on | T305 |
| Blocks | T307 |
| Acceptance families | V3-SECRET |
| Bounded areas | `crates/wolio-diagnostics`, `crates/wolio-semantic` (submodules `types`, `effects`, `analyzer`), `crates/wolio-runtime` |
| Execution status | `.execution/task-status.md` (sole source) |
| Report | `.execution/reports/T306.md` |

## Objective
Implement the opaque `Secret<T>` (`Secret<String>`, `Secret<Bytes>`) type,
compile-time sink and construction restrictions, runtime/journal redaction, and
external-input smart-constructor validation provenance checking (`WOLIO-SECURITY-001`,
Taxonomy `W11`).

## Authority
- Normative: [CORE_V3.md](../02-specifications/language/CORE_V3.md) (Section 3: Opaque `Secret<T>` and validation provenance), [EVIDENCE_MODEL.md](../02-specifications/verification/EVIDENCE_MODEL.md), [AI_BUG_TAXONOMY.md](../06-project-management/AI_BUG_TAXONOMY.md) (`W11`)
- Implementation layout: [IMPLEMENTATION_SPECIFICATION_V3.md](../03-implementation/IMPLEMENTATION_SPECIFICATION_V3.md) (Section 3.3: Opaque `Secret<T>` and input validation provenance)
- Acceptance: [ACCEPTANCE_MATRIX.md](../05-quality/ACCEPTANCE_MATRIX.md) `V3-SECRET`, M13 row of [DELIVERY_PLAN.md](../06-project-management/DELIVERY_PLAN.md), [DEFINITION_OF_DONE.md](../05-quality/DEFINITION_OF_DONE.md)

## Self-contained implementation context
- **Opaque `Secret<T>` typing rules (`crates/wolio-semantic::types`):**
  - `Secret<T>` accepts only `T = String` or `T = Bytes` (any other type argument fails with `WOLIO-TYPE-001`).
  - `Secret<T>` has **no** `.value` field, **no** `==` or `!=` equality operator, and **no** ordering operator (`WOLIO-SECURITY-001`).
- **Forbidden sinks and construction (`crates/wolio-semantic::effects`, `crates/wolio-semantic::analyzer`):**
  1. **No production literal construction (`WOLIO-SECURITY-001`):** Calling `Secret(...)` or `Secret::for_test(...)` inside a production `operation` or `predicate` fails with `WOLIO-SECURITY-001`. Production code may only obtain `Secret<T>` from `std::env::read_secret(key: String) -> Result<Secret<String>, EnvError>` (or `Secret<Bytes>` via `std::secret::to_bytes(Secret<String>) -> Secret<Bytes>`, requiring `effects [Secret::Use]`). `Secret::for_test(val)` is permitted only inside `test` and `property` declarations.
  2. **No leakage to logging, formatting, or serialization sinks (`WOLIO-SECURITY-001`):** Passing `Secret<T>`—or any `record`, `enum`, `Option`, `Result`, `List`, or `Map` transitively containing a `Secret<T>` field—to `console::print`, `format(...)`, `std::json::stringify`, `std::fs::write_text`, or returning `Secret<T>` from `[entrypoint]` fails with `WOLIO-SECURITY-001`.
  3. **Authorized `Secret::Use` sinks:** Only operations declaring `effects [Secret::Use]` (such as `std::crypto::hmac_sha256`) may consume a `Secret<T>` parameter.
- **External input validation provenance (`WOLIO-SECURITY-001`):**
  - Values extracted from external untrusted sources (`std::json::parse`, `std::fs::read_text`, `std::net::http_send`) are tagged with `Provenance::Untrusted` in `wolio-semantic::effects`.
  - Wrapping Untrusted data directly in a domain nominal constructor fails WOLIO-SECURITY-001. It must pass R::try_from or an operation returning a checked refined value; optional ensures cannot discharge provenance.
- **Runtime and diagnostic redaction (`crates/wolio-runtime`, `crates/wolio-diagnostics`):**
  - `Value::SecretString` and `Value::SecretBytes` render as `"<REDACTED:Secret>"` in `Debug`, `Display`, diagnostic violation snapshots, and `.wolio-log/` records, and overwrite their buffer bytes with `0u8` on `Drop`.

## Scope
In scope:
- `Type::Secret` and `WOLIO-SECURITY-001` checks in `wolio-semantic` (types, effects and analyzer submodules).
- `std::env::read_secret` (`effects [Secret::Use]`), `std::secret::to_bytes`, and test-only `Secret::for_test`.
- External input validation provenance tracking (`Provenance::Untrusted` -> validated smart constructor) emitting `WOLIO-SECURITY-001`.
- Redaction of `Secret<T>` in `wolio-runtime` and `wolio-diagnostics`.

Out of scope (owner):
- `std::crypto::hmac_sha256` and `constant_time_eq` (T307); `std::fs` and `std::net` runtime implementations (T308).

## Normative requirements
- Constructing `Secret<T>` from a literal in production code, extracting `.value`, comparing with `==`/`!=`, or passing `Secret<T>` (directly or nested inside a composite type) to `console::print`, `format(...)`, or `std::json` fails at compile time with `WOLIO-SECURITY-001` (CORE_V3, EVIDENCE_MODEL, V3-TASKS).
- External inputs from JSON, filesystem, network and WIT require checked refinement construction before trusted domain use (WOLIO-SECURITY-001).
- No `Secret<T>` plaintext may ever appear in compiler diagnostics, contract failure messages, or `.wolio-log/` files (EVIDENCE_MODEL, V3-TASKS).

## Acceptance criteria
Positive and boundary:
- [ ] `Secret<String>` and `Secret<Bytes>` pass through authorized `effects [Secret::Use]` operations and `Secret::for_test(...)` in `test` blocks without exposing plaintext
- [ ] External strings parsed via `std::json::parse` pass provenance validation when converted through a smart constructor operation returning a checked refinement
- [ ] Runtime contract failure on an operation taking `Secret<String>` prints `"<REDACTED:Secret>"` in the diagnostic payload and never leaks the secret characters

Rejection and failure:
- [ ] Literal `Secret("api_key")` or `Secret::for_test("...")` in a production `operation` fails with `WOLIO-SECURITY-001`
- [ ] `secret.value`, `secret == other`, `console::print(secret)`, `format("{}", secret)`, or `std::json::stringify` on a value containing `Secret<T>` fails with `WOLIO-SECURITY-001`
- [ ] Constructing a nominal `AccountId(raw_json_str)` directly from `std::json::parse` output without checked refinement construction fails with `WOLIO-SECURITY-001`
- [ ] `Secret<Int>` or `Secret<Record>` fails with `WOLIO-TYPE-001`

Completion:
- [ ] Common gates in EXECUTION_CONTRACTS pass; no unrelated changes
- [ ] Report written in `.execution/reports/T306.md`

## Verification
```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```
Evidence: `.execution/reports/T306.md` with `V3-SECRET` secret-leak, redaction, and validation provenance conformance fixtures.

## Dependencies and open items
- Depends on: T305; blocks: T307.
- Open: [PREP-0045 C45-03](../../.execution/blockers/PREP-0045-runtime-boundary-conflicts.md)
  records that `std::secret::to_bytes(Secret<String>) -> Secret<Bytes>` above is
  not listed in `CORE_V3.md` §3 or `IMPLEMENTATION_SPECIFICATION_V3.md` §3.2's
  9-module `std::*` inventory. Stop module-path choices depending on `std::secret`
  versus `std::env` / `Secret::to_bytes` until a coordinated V3 amendment settles
  the canonical registration.

## Revision 3.0 Session 7 secret custody and provenance boundary (`ADR-020` / `ADR-021`)

- **Prior boundary:** Opaque `Secret<String>` / `Secret<Bytes>` typing, compile-time forbidden literal/sink rules (`WOLIO-SECURITY-001`), `UntrustedOrigin` nominal refinement provenance, runtime `"<REDACTED:Secret>"` formatting, and drop zeroization.
- **New boundary:** Integrates `T306` across Planes 1–4 under `INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY` §2 (`Domain 15` Secrets): Plane 1 enforces transitive composite sink rejection and `R::try_from` provenance (`WOLIO-SECURITY-001`) across `std::json`, `std::fs`, `std::net`, and `wit` outputs; Plane 2 (`T025` + `wolio-runtime`) scrubs ambient host environment/FD/SSH/cloud secrets, redacts all diagnostic/trace/`.wolio-log/` outputs (forbidding plaintext or low-entropy secret hashes), and zeroizes buffers on normal/error/fault drops; Plane 3 restricts Stage 2 to synthetic per-run credentials while real secrets reach authorized sinks only via operator brokers under `G5`; Plane 4 leaves rotation, HSM/custody provider selection, and data-classification policy to human business authority (`T046`). Preserves `C45-03` explicitly without silent module invention.
- **Owner:** `T306` (`crates/wolio-diagnostics`, `crates/wolio-semantic`, `crates/wolio-runtime`) for `Secret<T>` opacity, redaction/zeroization, and external-input refinement provenance.
- **Excluded owner:** Does not own `T025` OS environment scrubbing, `T307` `std::crypto` primitives, external HSM/key-custody adapters (`X9-05`/crypto custody deferred), or PII classification/deletion policy (`T046`).
- **Dependency:** Depends on `T305`; blocks `T307` (unchanged).
- **Diagnostic/response:** Retains `WOLIO-SECURITY-001` and `WOLIO-TYPE-001`; no new diagnostic code.
- **Evidence:** Redacted `V3-SECRET` (`S7-09`, `S7-10`) compile-time rejection, fault-redaction, drop-zeroization, and provenance fixtures (never recording secret values).
- **Acceptance impact:** Adds nested-composite sink, WIT-output provenance handoff, and fault-path redaction/zeroization checks (`S7-09`, `S7-10`).
- **Prerequisites:** Accepted revision-3.0 baseline, `T305`, and coordinated resolution of `C45-03`.
- **Compatibility rule:** `CORE_V3` `Secret<T>` has no WIT mapping (`WOLIO-TYPE-001`) and adds no closed wire keys. Authority: [ADR-020](../01-architecture/decisions/ADR-020-task-amendment-and-session-reconciliation.md), [ADR-021](../01-architecture/decisions/ADR-021-industrial-runtime-financial-external-boundary.md), [INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY](../03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md).

## Session 11 contract completeness and boundary summary (`ADR-020` / `ADR-025`)

- **Implementing owner:** `T306` (`crates/wolio-diagnostics`, `crates/wolio-semantic::{types,effects,analyzer}`, `crates/wolio-runtime`).
- **Excluded owner:** `T025` OS env/FD scrubbing, `std::crypto` (`T307`), `std::fs`/`std::net` runtime I/O (`T308`), external HSM/key custody (`X9-05` deferred), and PII classification policy (`T046`).
- **Semantic scope:** Opaque `Secret<String>`/`Secret<Bytes>` typing, compile-time forbidden literal/accessor/equality/sink rules, `std::env::read_secret`, external `UntrustedOrigin` refinement-constructor provenance (`std::json`/`fs`/`net`/`wit`), runtime `"<REDACTED:Secret>"` formatting, and drop zeroization.
- **Diagnostic/response:** Owns `WOLIO-SECURITY-001` (secret literal/leak/sink/unvalidated provenance) and `WOLIO-TYPE-001` (invalid `Secret<T>` arg or WIT mapping). **OPEN CONFLICT `C45-03`:** canonical module/function path for `Secret<String> -> Secret<Bytes>` (`std::secret::to_bytes` vs `std::env` / `Secret::to_bytes`) remains explicitly `OPEN`.
- **Evidence:** Redacted `V3-SECRET` (`S7-09`, `S7-10`) compile-time rejection, fault-redaction, drop-zeroization, and provenance fixture logs in `.execution/reports/T306.md`.
- **Positive acceptance:** `Secret<String>`/`Secret<Bytes>` flow cleanly through `effects [Secret::Use]` operations and test-only `Secret::for_test`; untrusted JSON/FS/Net/WIT data passes after checked `R::try_from` refinement construction; faults emit `"<REDACTED:Secret>"`.
- **Negative acceptance:** Production secret literals, `.value`, `==`/`!=`, printing/formatting/JSON/FS sinks (including nested composites), unvalidated untrusted data into nominals (`WOLIO-SECURITY-001`), and `Secret<Int>` (`WOLIO-TYPE-001`) fail.
- **Limitations:** Syntactic/taint opacity and buffer zeroization only—does not prove timing-channel noninterference, hardware/OS memory-dump immunity, or external HSM custody; **module path for `Secret<String> -> Secret<Bytes>` remains stopped by open conflict `C45-03` (`PREP-0045-runtime-boundary-conflicts.md`) until coordinated V3 stdlib amendment.**
- **External prerequisites:** Accepted Revision 3.0 baseline, `T305`, and coordinated V3 stdlib resolution of open conflict `C45-03` before finalizing `Secret<Bytes>` conversion path.
- **Dependency:** Depends on: `T305`; blocks: `T307`.
- **Authority & live status:** Retains all normative authorities cited above plus [ADR-025](../01-architecture/decisions/ADR-025-roadmap-task-contracts-and-revision-3-migration.md). Live status remains solely in `.execution/task-status.md` (not promoted to `READY` by this contract summary).
