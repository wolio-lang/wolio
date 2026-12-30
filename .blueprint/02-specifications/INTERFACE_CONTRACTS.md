`.blueprint/02-specifications/INTERFACE_CONTRACTS.md`
# Shared interface contracts V1–V3

Normative clarification for revision 1.4. These rules connect the language,
package, CLI, and tooling specifications; internal Rust function signatures remain
implementation choices.

## Project inputs

Project root contains `wolio.toml`, `src/**/*.wol`, optional `tests/**/*.wol`,
and (with external dependencies) `wolio.lock`. Source discovery uses sorted
normalized root-relative paths, does not follow directory symlinks, and excludes
`.wolio/`, `.wolio-log/`, `.git/`, build output, and dependency caches. Duplicate
module names in the compiled package fail (`WOLIO-RESOLVE-001`). Test modules
enter `test`/`verify` only.

```toml
[package]
name = "example"
version = "0.1.0"
[language]
version = "1"
[modules]
main = "src/main.wol"
[entrypoint]
module = "main"
operation = "main"
```

`[language] version` selects the language profile (`"1"` for `CORE_V1.md`, `"2"`
for `CORE_V2.md`, `"3"` for `CORE_V3.md`). Libraries may omit `[entrypoint]`;
`run` and `build` require it. Entry operations must be public for package
invocation. `init <directory>` creates this manifest, a valid `src/main.wol`
returning `Unit`, and refuses to overwrite existing files. No implicit directory
traversal outside the chosen target. Every `.wol` file must belong to a Nominal
Domain Module registered in `wolio.toml` (`WOLIO-MODULE-001`). In V1–V3,
`[capabilities]` defines Macro-Capability Envelopes (`network`, `filesystem`,
`resources`, `allowed_effects`). In V2, `[architecture]` configures module
allow/deny policies (`WOLIO-ARCH-001`). In V3, `[capabilities.wasi]` registers
pinned WASI components (`WOLIO-WASI-001`), `[schemas]` binds authoritative
OpenAPI/JSON Schema/Protobuf/WIT definitions for Stage 1 fuzzing, and `[sandbox]`
configures Ephemeral Container Live Sandboxes for Stage 2 integration tests;
external capability escalations in `[capabilities]` or `[capabilities.wasi]`
require `HUMAN_REQUIRED` approval (`APPROVAL_MATRIX_V1.md`).

## CLI and output

All commands accept `--json`; project commands accept `--project <directory>`
(default current directory). `check [file]` additionally accepts one standalone
source for frontend diagnostics; a project is required for imports and execution.
Command availability in V1:
- `M01`: `init`, `check`
- `M02`: `run`
- `M03`: `test`, `verify`, `inspect`, `impact`
- `M04`: `agent`
- `M05`: `build`
- `M07`: `add`, `remove`, `install`, `update`, `list`, `info`, `graph`, `fmt`, `lsp`

Unsupported commands or features for the current milestone/language version
produce a usage error (exit 2) or `WOLIO-FEATURE-001` diagnostic (exit 1), never
a successful no-op. `M01` `check` reports unimplemented semantic obligations as
`not_run`. At `M02`, First-Class Nominal Refinement Types (`PositiveInt`,
`NonNegativeInt`, `NonEmptyString`, `SanitizedString`, `type Name = Base where ...;`)
and declarative `effects`, `dependencies`, `errors`, and `intent` clauses are
parsed, type-checked, and permitted in source (with static set verification
reported `not_run` until `T031`); optional requires/ensures remain not_run in ordinary execution. T030 supplies
fuzz-only clause evaluation; refinement boundaries are always enforced.

JSON command envelopes follow [EVIDENCE_MODEL.md](verification/EVIDENCE_MODEL.md):
`schema_version: 1`, `command`, `status` (`"success"` or `"failure"`),
`diagnostics` (array), `evidence` (array), and command-specific data in `result`.
`run` additionally has `output` (captured console string) and `result.value`
(integer or `null` for `Unit`). Human `run` prints console output followed by the
`Int` result and newline, if any. Exit status follows `EVIDENCE_MODEL.md` (`0`
success, `1` source/test/runtime rejection, `2` usage/configuration error, `3`
internal failure), never the returned `Int`. JSON stdout is exactly one object
plus newline; logging is stderr. `agent` and `lsp` use their respective streaming
protocols instead of this single-object envelope.

`inspect [symbol-id]` returns sorted nodes/edges and snapshot; no ID means the
whole graph. `impact --before <project-dir> --after <project-dir>` compares two
explicit snapshots, returns semantic changes, compatibility, and reverse-reachable
callers/tests with edge paths. Neither command writes inputs. `test` runs tests in
stable module/name order with isolated captured output; `verify` also applies the
profile's evidence and analyzer gates. `build` checks before lowering.
`fmt --check` is read-only.

## Names and dependency packages

V1–V3 retain flat module imports (`import <module>;`). At `M07` the locked package
closure exports public modules into the import lookup; colliding module names
across that closure are rejected (`WOLIO-RESOLVE-001`) naming both package
identities. There is no implicit package alias syntax. Imports cannot access
private declarations. Dependency packages are read-only inputs; structured
mutations may change root sources/manifest/lock only within authorized scope.
Dependencies do not supply entrypoints to the root project.

## Canonical hashes and identities

Canonical JSON uses UTF-8, sorted object keys, no insignificant whitespace, no
floats, and preserves array order unless the schema specifies sorting. Hash inputs
are domain-tagged and encoded as a sequence of length-prefixed byte fields
(unsigned 64-bit big-endian lengths), eliminating concatenation ambiguity.
Snapshot fields are sorted relative paths plus bytes for source and explicit
metadata/policy files; absent optional files have an explicit absent marker.
SHA-256 is lowercase hex. Contract normalization ignores comments/spans and
formatting, preserves expression/statement order, resolves names to IDs, and
sorts set-valued clauses only. It never simplifies algebra or reorders predicates.

[SEMANTIC_MODEL.md](SEMANTIC_MODEL.md) defines deterministic declaration keys and
hash domain (`wolio.symbol.v1`). No identity registry (`wolio.ids.json`) is an
input or output, and `inspect --register-ids` is not a supported option. IDs are
available from `M02` without mutation. Rename/move provenance is an explicit pair
of old/new IDs bound to base/result snapshots; read-only comparison reports
removal/addition without inventing that link.

## Lexical, reserved-keyword, and binding clarifications

1. **V1 active keywords (23, reserved in every position, `WOLIO-SYNTAX-001` if used as identifier):**
   `module`, `import`, `pub`, `type`, `record`, `enum`, `operation`, `where`,
   `requires`, `ensures`, `effects`, `dependencies`, `errors`, `intent`,
   `implementation`, `test`, `for`, `let`, `if`, `else`, `match`, `true`, `false`.
2. **V2 & V3 forward-reserved keywords (38, reserved in V1 lexer to prevent cross-version collision; `WOLIO-SYNTAX-001` if used as identifier):**
   `stream`, `Stream`, `NonEmptyList`, `Page`, `Pair`, `predicate`, `List`, `Map`,
   `Set`, `Decimal`, `UInt`, `Bytes`, `format`, `fn`, `secret`, `Secret`, `resource`,
   `transaction`, `modifies`, `old`, `property`, `std`, `actor`, `receive`, `spawn`,
   `send`, `ask`, `supervise`, `wit`, `wasi`, `schema`, `sandbox`, `with`,
   `foreign`, `with_mock`, `in`, `bound`, `invariant`.
3. **Reserved builtin names and bindings (18, `WOLIO-RESOLVE-001` if redeclared or shadowed):**
   `Bool`, `Int`, `String`, `Unit`, `Option`, `Result`, `None`, `Some`, `Ok`,
   `Err`, `unit`, `console`, `result`, `PositiveInt`, `NonNegativeInt`,
   `NonEmptyString`, `SanitizedString`, `RefinementError`.
4. Parameters, `let` bindings, and pattern payloads may not shadow visible
   bindings (`WOLIO-RESOLVE-001`); duplicate fields, variants, modules, and
   declarations fail (`WOLIO-RESOLVE-001`).
5. Imports and user call graphs in V1 may not form cycles (`WOLIO-RESOLVE-001`).
   Operations have exactly one implementation in the same module (`WOLIO-RESOLVE-001`).
6. Strings reject unescaped control characters (`U+0000`..`U+001F`) and unpaired
   surrogate escapes; JSON surrogate pairs decode to one Unicode scalar. CRLF and
   LF are whitespace; spans count original zero-based UTF-8 bytes (`start`
   inclusive, `end` exclusive). No trailing commas or block comments.
7. The grammar's unary prefix applies after field selection (`-x.value`). `Int`
   `MIN % -1` is `0`; division `MIN / -1` faults (`WOLIO-RUNTIME-001`).
8. A `Result`-valued binding is handled only by exhaustive `match` or forwarding
   it as a returned expression; assigning, comparing, or merely mentioning it does
   not discharge handling obligations (`WOLIO-ERROR-001`).

## Conformance test fixture header format

To ensure consistent, machine-verifiable execution of test fixtures across all
milestones (`tests/conformance/<family>/*.wol`), every standalone conformance
source file must declare its expectations in a standardized comment header at
the top of the file:

```wol
// @mode: lex | parse | check | run | verify | build
// @expect-status: success | failure
// @expect-code: WOLIO-SYNTAX-001
// @expect-stdout: "expected output"
```

- `@mode` (required): Phase under test (`lex`, `parse`, `check`, `run`, `verify`, or `build`).
- `@expect-status` (required): Expected CLI/harness outcome (`"success"` or `"failure"`).
- `@expect-code` (mandatory when `@expect-status` is `"failure"`): Exact diagnostic code emitted.
- `@expect-stdout` (optional): Literal console output expected when execution succeeds.

The conformance runner in `T004` parses these header directives deterministically.

## Native compilation contract

At `M05`, `wolio-codegen` emits canonical, verified textual LLVM IR (`.ll`)
derived strictly from `VerifiedWolioIr`. Executable binaries are produced by
invoking the pinned `clang` toolchain (linking with `libwolio_runtime.a` produced
by `wolio-runtime`). `wolio-codegen` does not depend on C++ FFI bindings such as
`llvm-sys` or `inkwell`, ensuring hermetic, reproducible builds across developer
environments and automated AI sessions.

## Session 3 manifest and language inputs

`[modules]` maps exact module names to normalized project-relative `.wol` paths.
Every discovered source/test module must have exactly one entry and match its
module declaration; unmapped/duplicate paths or escapes fail WOLIO-MODULE-001.
Standalone frontend checks remain diagnostic-only and do not create executable
orphan modules. Non-Wolio documentation/build tooling is not a language module.

A V3 `[capabilities.wasi].allowed_components` entry requires `id`, `path`,
`wit_path`, `sha256`, `wit_sha256`, positive `max_memory_mb` and `fuel_limit`.
Digests are `sha256:` plus 64 lowercase hex digits; paths stay within the project
or locked dependency cache. Component identity and both artifact digests enter
wolio.lock and the source snapshot; absent/offline/mismatched artifacts fail
before instantiation (WOLIO-WASI-001). Component quotas may not exceed the parent
resource envelope. No fetch or grant is inferred from a source import.

`[schemas]` maps each schema ID to `{format, path, sha256, operations}` where
format is openapi/json-schema/protobuf/sql-ddl/wit and operations is a list of
qualified adapter operations. `with schema("id")` resolves this ID, not arbitrary
code or a mutable URL. `[sandbox]` maps profiles to `{schemas, services}`; each
service specifies a digest-pinned image, schema IDs, readiness deadline and
sandbox-local endpoints. Missing, conflicting or unpinned configuration is a
configuration error (exit 2). Generated adapters/containers may use no ambient
credentials and no network/filesystem authority beyond the manifest envelope.
Schema, component, profile and tool/runtime hashes bind verification evidence.

`verify --integration` enables configured ephemeral integration profiles; `test`
and default verify use hermetic unit environments, reporting integration as
not_run until executed. Default V3 verify enables adversarial fuzzing. Required
missing stage evidence blocks finalization. Stage algorithms, provenance and root-cause
metadata are normative in verification/EVIDENCE_MODEL.md and DIAGNOSTIC_SPEC.md.

V3 actor resource quotas `max_actors` and `max_mailbox_depth` are positive integers
in `[capabilities.resources]`. Spawn rejects missing quotas. Message/state schemas,
WIT members and refinement constraints are included in semantic identity/impact
and Context Spine export. Retired in/bound/invariant tokens and additional future
builtin names are reserved as specified by CORE_V1's lexical clarifications.

Additional future builtin names reserved against redeclaration from V1 (14):
`RoundingMode`, `Resource`, `Actor`, `ActorRef`, `Reply`, `ActorError`, `RestartStrategy`, `WitError`, `UInt8`, `UInt16`, `UInt32`, `Int8`, `Int16`, `Int32`. Higher-version use is WOLIO-FEATURE-001; redeclaration
is WOLIO-RESOLVE-001. Retired in/bound/invariant remain reserved without loop
grammar. The canonical inventory is CORE_V1; active uses in grammar reference
positions do not permit binding these names.

## Session 4 verification configuration binding

Schema `sha256` hashes the root file; lock metadata additionally pins the full
resolved reference closure as sorted `{path, sha256}` entries and the format
dialect/version. Paths resolve within the project or locked cache; conflicting
IDs/digests and missing referenced artifacts are configuration errors (exit 2).
Schema generator/adapter versions and closure digest enter evidence provenance.

Each sandbox service requires `image` (digest-pinned OCI reference), `schemas`
(registered IDs), `endpoints` (sandbox-local named ports), `readiness` (local
HTTP/TCP probe), and positive `startup_timeout_ms`, `execution_timeout_ms`,
`teardown_timeout_ms`. Profiles remain `{schemas, services}`; service IDs are
unique within the profile. Limits must fit the macro resource envelope. Generated
credentials and ephemeral port assignments are runtime bindings recorded only in
redacted form, never literal production credentials in the manifest. Missing image
or Docker runtime produces not_run evidence; invalid configuration exits 2.
Explicit integration invocation does not authorize new external capabilities.

## Financial and persisted-data compatibility (Session 3 amendment)

`Decimal` has no currency identity. A currency-bearing nominal wrapper or record
must carry the application policy identifier, permitted scale, and explicit
rounding mode; conversions must name their rate/provenance. These values are
manifest/policy inputs where they affect verification and are included in the
evidence snapshot. No implicit conversion or stable-ABI/data-migration claim is
derived from a field name.

Persisted records and replay inputs bind a schema ID, schema version, canonical
encoding/profile hash, and an explicit migration or replay rule. A change to any
of those inputs invalidates dependent evidence and compatibility claims. Language
version, protocol schema version, runtime ABI version, and persisted-data schema
version are independent axes; an adapter must reject unsupported combinations or
return an explicit unknown/compatibility error. Automatic migration is outside
the current roadmap.


## Generated Context Spine and compatibility scopes (Session 5)

The Context Spine is a generated technical artifact, not a project input. Schema version
2 publishes `.wolio/context-spine.json` as a root index and one or more detail files under
`.wolio/context/modules/`. The root and every detail carry the same `schema_version`,
`project_snapshot`, and `generation_id`; the root records sorted module identity, normalized
source path, safe detail path, detail hash, and compact navigation facts. Details contain
all generated semantic facts for their module. The compiler, CLI, LSP, and agent use the
same semantic graph; they do not maintain a parallel graph or LLM-written summary.

Paths are normalized project-relative `/` paths and generated from canonical package/module
identity with collision and traversal checks. `generation_id` is derived from
`schema_version`, `project_snapshot`, and sorted detail hashes. `generated_at` is RFC3339
UTC metadata excluded from snapshot/content hashes. Generated files are excluded from the
source snapshot and cannot become inputs to their own hash. A complete generation is
staged, hash-validated, and published atomically. Readers reject mixed generations, missing
or malformed details, hash mismatch, and unsupported schema versions; a valid older
snapshot is stale. Invalid source/manifest analysis publishes no new generation. The
prior one-file/2,000-token shape is not reinterpreted or auto-migrated.

The generated context records declarations, edges, contracts, and tests as technical
existence/identity facts only. It does not assert that checks ran or passed, does not
carry manually maintained business metadata, and does not require every AI client to
read every detail or guarantee complete architectural understanding.

Compatibility is evaluated independently for: language profile/version (source grammar
and semantics), JSONL protocol version (transport/request schema), Context Spine schema
version (generated artifact), runtime ABI version (calling/ownership contract), and
persisted-data schema/encoding version (stored bytes and replay). No axis silently changes
the meaning of an older schema, and no stable ABI or automatic persisted-data migration
is promised. Unsupported combinations fail explicitly or return an evidence `unknown`/
compatibility error according to the owning adapter; a migration/replay rule must be
explicitly declared and evidenced.

## Revision 3.0 candidate input and command compatibility

[ASSURANCE_INPUTS_V1](ASSURANCE_INPUTS_V1.md) owns closed policy/descriptor input
schema 1 and its canonical hash payloads. Existing source snapshot, declaration
identity, API contract_hash and generated Context Spine 2 meanings are retained.
Decision/contract, CLI/diagnostic, evidence, lock and protocol schemas are separate
axes in addition to language/runtime ABI/data/target compatibility.

CLI schema 1 remains legacy language scope. Schema 2 keeps command/status/
diagnostics/evidence/result and exit codes 0/1/2/3, but requires result.assurance
with scope_ref, input_digest, required_set_digest, coverage_ref, gates and
limitations (explicit null refs before assessment, no eligibility from null).
The protected claim controller selects required output/consumer schema; a local
flag or old binary's exit 0 cannot lower the adopted claim. Unsupported/malformed
required input is configuration exit 2; dependent stages are not_run.

Command relevance is explicit through diagnostic affects_command. init and
available static check may succeed without future business evidence; they grant
no business eligibility. test succeeds if requested tests/admission pass while
unrequested integration stays not_run. inspect/impact return a successful query
with affects_command:false findings for other gates. verify requires every
applicable required child pass, otherwise exit 1; run requires pre-effect admission
then normal return, build requires checked target/artifact obligations. Missing
entry/tool configuration is exit 2; faults/rejections exit 1; internal failure 3.
Agent plan can report a valid pending proposal; apply/finalize require their current
gates. No new release CLI is introduced; packaging remains T074/T216/T315.

Every generated execution uses EXECUTION_TRUST_V1, including tests/native parity/
MCTS. Test admission binds test execution scope without demanding the future test
result; production effects have separate authority. No metadata is required merely
because a library lacks a pack. Standalone check has no invented project assessment.
Profiles 1/2/3 do not receive new unknown fields; negotiated profile 4 is owned by
[ASSURANCE_PROTOCOL_V4](protocol/ASSURANCE_PROTOCOL_V4.md).

## Session 9 CLI evidence envelope nesting and release-CLI boundary (`ADR-023`)

Per [ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md)
and [EVIDENCE_AND_RELEASE_ACCEPTANCE](verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md):

- **CLI `--json` envelope vs inner `evidence[]` schema axis:**
  - Under CLI `schema_version: 1` (legacy language-only scope, e.g., `M01` `T004`
    `wolio check --json`), `evidence[]` carries legacy un-enveloped schema-1
    obligation objects.
  - Under CLI `schema_version: 2` (`result.assurance` present), `evidence[]`
    carries `EVIDENCE_MODEL` schema-2 envelopes when `[assurance] consumer_schema = 1`
    (`evidence: 2`) and `wolio.evidence-envelope` (`schema_version: 3`) 18-field
    envelopes when `[assurance] consumer_schema = 2` (`evidence: 3`), while
    `result.assurance.gates` emits the closed 6-role (`evidence: 2`) or 9-role
    (`evidence: 3`) gate evaluations.
- **No `wolio release` or `wolio publish` CLI:** Session 9 introduces zero new CLI
  subcommands. Toolchain archive packaging (`G4-TOOLCHAIN`) remains `T074`/`T216`/`T315`,
  Git-native package release/lock verification (`G4-PACKAGE`) remains `T032`/`T044`/`T046` +
  `T070`/`T071`, and production adapter activation (`G5-ADAPTER`) and financial
  deployment (`G5-FINANCIAL`) remain external operator/environment gates.
