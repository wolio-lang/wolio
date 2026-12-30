# Structured mutation schema V1

This document is normative for M04. It is independent of any AI client,
editor, shell, or orchestration tool. The JSON-lines transport is defined by
`LOCAL_PROTOCOL_V1.md`; this document specifies the schemas for mutation plans,
operation payloads, the Context Spine Generator, and Mechanical Auto-Pruning,
anchored in [ADR-010](../../01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md).

## 1. Canonical Encoding and Hashing

Requests and responses use UTF-8 JSON. Object keys are sorted lexicographically
for hashing. Unknown object keys are rejected. Arrays preserve order unless a
field says it is a set; set arrays are sorted by their canonical JSON value.
Integers are signed decimal JSON integers in the CORE_V1 Int range. No floats,
null values (except create preconditions), duplicate keys, comments, JSON patches,
byte offsets, arbitrary line diffs, or arbitrary file paths are accepted.

To optimize for natural LLM construction and eliminate the token and nesting overhead
of manual JSON-AST serialization, implementation bodies, contract clauses, and
declarations may be provided either as typed AST objects OR as canonical Wolio
source strings (`code: string`). When `code` is supplied, `wolio-agent` parses it
server-side via `wolio-parser` into a verified AST before diffing; raw file-level
writes and out-of-scope edits remain strictly forbidden.

The canonical mutation plan hash is SHA-256 over:

```text
length_prefix("wolio.mutation.v1") || length_prefix(base_snapshot)
  || length_prefix(canonical_json(params))
```

Length prefixes follow `INTERFACE_CONTRACTS.md`. Scope and capabilities are included.
The plan hash is independent of transport request ID, timestamps, actor names,
and diagnostic wording.

## 2. Plan Request Envelope

```json
{
  "intent": "implement order cancellation with inventory replenishment",
  "operations": [],
  "scope": {
    "paths": ["src/orders.wol"],
    "symbols": ["sym_order_cancel"]
  },
  "capabilities": ["network.http_client"]
}
```

- `intent`: Non-empty human-readable specification of purpose (provenance metadata).
- `operations`: Non-empty array of structured operations (max 256 per plan).
- `scope`: Non-empty object containing `paths` and `symbols` arrays. Empty scope matches nothing.
- `capabilities`: Array of macro-capability identifiers requested for this operation
  (validated against `wolio.toml` `[capabilities]`).

The plan's policy/oracle identities and verification input snapshot are protected
provenance, not editable implementation payloads. An agent cannot change them to
make a candidate pass. A legitimate policy/oracle change is a separately
authorized input mutation that invalidates prior evidence and requires recomputing
impact, approvals, and release eligibility.

## 3. Plan Response Envelope

The response to a successful `plan` invocation provides full semantic diff metadata,
derived approval tier, MCTS branching checkpoints, and Mechanical Auto-Prune actions:

```json
{
  "plan_id": "plan_01j7...",
  "plan_hash": "sha256...",
  "ast_diff_hash": "sha256...",
  "affected_ids": ["sym_order_cancel", "sym_inventory_restore"],
  "approval_tier": "AUTO",
  "required_approvals": [],
  "auto_pruned": [
    {
      "kind": "unused_dependency",
      "target": "sym_order_cancel",
      "symbol": "sym_unused_helper",
      "reason": "Declared in dependencies but never invoked in implementation"
    }
  ],
  "branch_info": {
    "branch_id": "branch_mcts_04",
    "parent_snapshot": "snap_sha256_base...",
    "rollback_checkpoint": "chk_sha256_valid..."
  },
  "diagnostics": []
}
```

- `approval_tier`: Exactly one of `"AUTO"`, `"POST_REVIEW"`, or `"HUMAN_REQUIRED"`. Derived
  deterministically by the service per `APPROVAL_MATRIX_V1.md`.
- `auto_pruned`: Array of non-fatal entity descriptors pruned automatically by the compiler's
  Mechanical Auto-Prune pass.
- `branch_info`: Metadata anchoring the plan in the MCTS exploration tree for rollback on failure.

## 4. Operation Envelope

Every operation has exactly `kind`, `target`, `expected_old_hash`, and `payload`:

```text
create_declaration
replace_implementation
replace_contract
rename_symbol
move_symbol
add_test
delete_symbol
```

- `target`: Omitted only for `create_declaration`. Semantic symbol ID (`sym_...`).
- `expected_old_hash`: `null` only for `create_declaration`. Otherwise, SHA-256 of the target AST.
- `payload`: Typed AST object or `{code: string}` snippet matching the operation kind.

The service rejects conflicting operations, unknown kinds, and any operation whose target
falls outside the declared scope.

## 5. Typed AST Values

Expressions are tagged objects with exactly one `kind`:
```text
int       {kind: "int", value: number}
string    {kind: "string", value: string}
bool      {kind: "bool", value: boolean}
name      {kind: "name", path: [identifier, ...]}
unary     {kind: "unary", op: "!"|"-", value: expr}
binary    {kind: "binary", op: string, left: expr, right: expr}
call      {kind: "call", path: [identifier, ...], args: [expr, ...]}
record    {kind: "record", path: [identifier, ...], fields: [{name, value}, ...]}
if        {kind: "if", condition: expr, then: expr, else: expr}
match     {kind: "match", subject: expr, arms: [{pattern, value}, ...]}
field     {kind: "field", value: expr, name: identifier}
unit      {kind: "unit"}
block     {kind: "block", lets: [{name, value}, ...], value: expr}
```

Patterns:
```text
constructor {kind: "constructor", path: [identifier, ...], binding?: identifier}
bool        {kind: "bool", value: boolean}
```

Types:
```text
name        {kind: "name", path: [identifier, ...]}
application {kind: "application", path: [identifier, ...], args: [type, ...]}
// Refinements are nominal declaration constraints, not anonymous structural types.
```

## 6. Complete Declaration Shapes

```text
create payload = {module: identifier, declaration: declaration_shape | {code: string}}
nominal declaration = {kind: "nominal", name: identifier, public: boolean, type: type,
                       refinement: null | {parameter: identifier, body: expr} | {predicate: path}}
record declaration = {kind: "record", name: identifier, public: boolean, fields: [{name, type}]}
enum declaration = {kind: "enum", name: identifier, public: boolean, variants: [{name, type?}]}
operation declaration = {kind: "operation", name: identifier, public: boolean,
                         parameters: [{name, type}], returns: type, contract: contract}
implementation declaration = {kind: "implementation", name: identifier, body: block}
test declaration = {kind: "test", name: identifier, operation: path, body: block}
contract = {requires: [expr], ensures: [expr], effects: [path],
            dependencies: [path], errors: [path], intent?: string}
replace_implementation payload = {body: block} | {code: string}
replace_contract payload = {contract} | {code: string}
rename_symbol payload = {new_name: identifier}
move_symbol payload = {new_module: identifier}
add_test payload = {module: identifier, name: identifier, body: block} | {module: identifier, name: identifier, code: string}
delete_symbol payload = {}
```

When `{code: string}` is provided, `wolio-agent` parses the string into the exact AST shape
above using `wolio-parser`. If parsing fails, validation immediately returns `WOLIO-SYNTAX-001`
without staging. Valid ASTs are diffed against `expected_old_hash`.

## 7. Context Spine Specification (schema version 2)

The Context Spine is a generated technical index plus per-module detail files. It has no
fixed token or byte budget. It is rebuildable output, never an authoritative input to the
compiler, and never a business/session-context file.

### Published layout and schema
The root is `.wolio/context-spine.json`; details are under `.wolio/context/modules/`.
A root index has this shape (fields shown are normative; generated fact arrays are sorted):

```json
{
  "schema_version": 2,
  "package_id": "local:ecommerce_core",
  "project_snapshot": "snap_sha256...",
  "generation_id": "gen_sha256...",
  "generated_at": "2026-12-04T00:00:00Z",
  "modules": [
    {
      "package_id": "local:ecommerce_core",
      "module_id": "orders",
      "source_path": "src/orders.wol",
      "detail_path": ".wolio/context/modules/m-<64-lowercase-hex-sha256>.json",
      "detail_hash": "sha256...",
      "index_facts": {
        "public_symbols": ["sym_..."],
        "dependencies": ["inventory"],
        "tests": ["sym_..."]
      }
    }
  ]
}
```

`generated_at` is RFC3339 UTC metadata and is not included in `project_snapshot`,
`detail_hash`, or `generation_id`. Each `detail_hash` covers only the canonical module-facts
payload and excludes the generation envelope, preventing a hash cycle. `generation_id` is
derived from the snapshot,
`schema_version`, and sorted `(module_id, detail_hash)` pairs. The detail file contains
all generated semantic facts for its module: declarations and normalized refinements,
public/private signatures, effects/errors/dependencies, typed graph edges, tests, and
applicable architecture, schema, WASI, and actor facts. The root contains navigation
facts and references; it does not truncate details to satisfy a token allowance.

### Deterministic safe paths and publication
- `source_path` is a normalized project-relative `/` path from the manifest. A detail path is
  `m-` plus lowercase SHA-256 hex of `length_prefix("wolio.context.module.v2") ||
  length_prefix(package_id) || length_prefix(module_id)` plus `.json` (Session 11 `ADR-025`
  `C46-01` aligned the illustrative `detail_path` example above to this sole normative rule).
  No identity byte is interpreted as a path separator; paths remain below the `.wolio/context/modules/` root
  and any collision or traversal is rejected.
- The compiler stages the complete root and detail set, validates schema, hashes, snapshot,
  and generation identity, then publishes them with the existing journal/CAS transaction.
  Every file must carry the same `schema_version`, `generation_id`, and `project_snapshot`.
  Readers reject mixed generations, missing details, malformed JSON, or hash mismatches. A
  failed publication retains the previous complete generation and never installs a partial one.
- Invalid source/manifest analysis produces no new spine. A missing file can be regenerated
  from a valid snapshot; a malformed or tampered consumed spine is `WOLIO-SPINE-001`, and an
  otherwise valid spine for an older snapshot is `WOLIO-STALE-001`. Initial generation needs no
  prior index.

### Semantic and evidence boundary
The compiler, CLI, LSP, and agent use the same semantic graph for generation and queries.
Generated files are excluded from the source snapshot and do not become inputs to their own
hash. A declaration, contract, or test reference in a detail file records existence and
identity only; it does not state that a check ran or passed. Evidence remains a separate
`EVIDENCE_MODEL` record bound to the declaration hash, input set, policy/oracle, toolchain,
adapter, and snapshot. Clients may consume only the root or selected details; the output does
not promise complete AI understanding and does not require every client to read all details.

Schema version 2 supersedes the earlier one-file/2,000-token shape. A consumer that does not
implement schema version 2 must reject it explicitly; no silent reinterpretation or automatic
format migration is defined.

## 8. Mechanical Auto-Prune Schema

When the compiler detects trivial bloat during plan evaluation, it rewrites the AST diff
and populates the `auto_pruned` response field:

```json
{
  "kind": "unused_dependency" | "unused_import" | "dead_binding",
  "target": "sym_...",
  "symbol": "sym_...",
  "reason": "string description of deterministic prune"
}
```

Auto-pruning is deterministic and idempotent. It eliminates compilation failure on
routine cleanups and prevents agent retry thrashing.

## 9. Rejection Contract

Plans are rejected before staging with structured diagnostics on:
1. Malformed JSON, uncanonical key ordering, or missing required fields (`WOLIO-SYNTAX-001`).
2. Targets or paths outside declared scope, `..` path traversals, symlink escapes (`WOLIO-SCOPE-001`).
3. Out-of-bounds AST depth (> 128) or operations count (> 256).
4. Attempted escalation of external capabilities or breaking public API schema without
   valid `HUMAN_REQUIRED` owner approval tokens.
5. In-source suppression directives or zero-unsafe invariant violations (`WOLIO-ANALYZER-001`).
6. Weakening, substitution, or omission of a protected policy/oracle to make a
   candidate appear to pass (`WOLIO-ANALYZER-001` or scope rejection).

## Session 3 refinement payload clarification

A nominal `type` field is its immediate base type. `refinement: null` means an
ordinary nominal wrapper, `{parameter, body}` is the V1 inline pure constraint,
and `{predicate: path}` is accepted only in language version 2 or later. Omission
normalizes to null. Anonymous refinement type applications are not source syntax.
Canonical code and typed payloads must yield the same declaration hash, including
the normalized constraint. An empty requires/ensures array represents omission;
those clauses run only in the adversarial fuzz harness. Never turn constructor
checks into optional operation clauses during mutation or auto-pruning.

## Session 4 index integrity and normalized evidence binding

Before consuming a claimed Context Spine, validate the root/detail generation set and regenerate/compare its complete semantic content for the bound project snapshot. Missing/malformed/tampered content uses
WOLIO-SPINE-001; an otherwise valid older snapshot uses WOLIO-STALE-001. Initial
compiler generation is allowed without a previous index. MODULE-002 rejects parsed
logic without a registered module/body owner; MODULE-001 retains source mapping.
Both carry DIAGNOSTIC_SPEC root_cause payloads. TYPE-002 retains exact identity
collision semantics; similarity alone is not proof of duplication.

`auto_pruned` is a transformation audit list, not an evidence status. Safe removal
preserves effects/faults/resources/Result handling and public effect upper bounds.
Recompute diff, snapshot, impact, approvals and all dependent evidence after pruning;
publish normalized source and spine atomically with existing journal/CAS semantics.
The global gate in EVIDENCE_MODEL includes both old/new dependency closures and
required Stage 1/Stage 2 records. No candidate may omit a failing downstream
obligation or relabel missing integration as pass.

## Additional mutation schema 4 (revision 3.0 candidate)

The exact new envelope and nested language-body selection are delegated to
[ASSURANCE_PROTOCOL_V4](ASSURANCE_PROTOCOL_V4.md). Legacy wolio.mutation.v1/v2/v3
payloads receive no unknown assurance fields. T041 supports language 1, T211
adds 2 and T313 adds 3 under profile 4; negotiation never enables future AST
features early. Context Spine schema 2 is unchanged, including required closed
fields and atomic generation integrity. Source policy proposals cannot self-adopt.

## Session 8 mutation protection, proof-attempt separation, and `C46-01` conflict pointer (ADR-022)

Under [ADR-022](../../01-architecture/decisions/ADR-022-agent-protocol-and-business-only-interaction.md)
and [AGENT_WORKFLOW_AND_BUSINESS_INTERACTION](AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md):

1. **Zero patch-selection or protected-input mutation:** Typed AST payloads and
   server-parsed `{code: string}` operations are valid strictly inside `plan`
   (`T041`/`T211`/`T313`), never as human-selectable patch options in
   `assurance.propose` or `assurance.adopt` (`T047`/`T046`). Protected `T046`
   policy anchors, assurance descriptors, independent oracles, review ledgers,
   and verification harnesses are unaddressable by source/manifest mutations
   (`WOLIO-SCOPE-001` / `WOLIO-ANALYZER-001`); deleting a `sym_` declaration,
   `test`, or manifest pointer leaves protected `req_`/`root_`/`obl_` obligations
   active and unresolved (`T036`).
2. **Untrusted proof attempts stay outside closed `v1`–`v4` mutation keys:**
   Closed `wolio.mutation.v1`–`v4` envelopes add zero unallocated formal proof
   keys. Candidate `M07-F` proof attempts (`A05`–`A09`) never self-certify and
   cross only the `T075`→`T076` admission/replay boundary after the coordinated
   Session 9 formal wire-schema amendment (remaining `not_run`/`unknown` with
   `Response.class = "unsupported"` until available).
3. **Open documentation example conflict `C46-01`:** The illustrative JSON example
   value in §7 line 199 (`local%3Aecommerce_core--orders--<hash>.json`) predates
   the collision-resistant `m-` + SHA-256 hex formula in §7 lines 223–225 and
   `LOCAL_PROTOCOL_V1` §3; this discrepancy is recorded without silent historical
   erasure in [PREP-0046-agent-protocol-conflicts.md](../../../.execution/blockers/PREP-0046-agent-protocol-conflicts.md).
