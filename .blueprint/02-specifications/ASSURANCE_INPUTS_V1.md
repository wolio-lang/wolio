# Assurance input encoding — schema 1

Normative within the revision 3.0 candidate, delegated by INTERFACE_CONTRACTS.
CONTRACT_DESIGN owns meaning; this file owns input encoding and hash payloads.
No source keyword, executable plugin or domain-specific compiler behavior is added.

## Common encoding

JSON objects are closed: reject unknown/duplicate keys, invalid UTF-8, floats,
unknown enum/operator/schema/features and extra fields in tagged variants.
Integers are signed 64-bit JSON integers; domain amounts outside that range are
canonical decimal integer strings with explicit representation/scale, never floats
or implicit numeric conversions. Keys are sorted for canonical hashing; arrays
identified as sets are sorted unique, other arrays retain order. Digests are
64-character lowercase SHA-256. Identifiers are nonempty UTF-8 strings; stable
contract/requirement keys match `[a-z][a-z0-9.-]*`. Display text is untrusted data.
Optional fields below use explicit null; every other listed field is required.

`Ref = {id, version, digest}` (all strings). `Origin = {ref: Ref, pointer: string}`
uses an RFC 6901 JSON pointer. `Scope = {project, root, tenant, claim}` with
tenant string or null. `Rule` is one of these exact tagged objects:

- `{op:"bound_root", binding:string}`;
- `{op:"eq", fact:string, literal:Scalar}`;
- `{op:"in", fact:string, values:[Scalar]}` (sorted set, uniform type);
- `{op:"reachable", from:string, to:string, edge_kinds:[string]}` (sorted set);
- `{op:"all"|"any", args:[Rule]}` (nonempty ordered sequence);
- `{op:"not", arg:Rule}`.

`Scalar` is boolean, string or integer, without coercion. Fact references resolve
only to typed, provenance-bound source/contract/protected-policy facts in the
analyzed closure. A reference cannot fetch a URL or invoke a callback. Edge kinds
must be registered SEMANTIC_MODEL kinds. Missing facts preserve uncertainty.

## Project input and protected anchor

The optional manifest `[assurance]` table has exactly `consumer_schema = 1`,
`contracts = [{path, sha256}]` and `policy = {path, sha256}` or no policy key for
a project without an adopted business claim. Contracts are sorted by path;
`sha256` is the domain-separated canonical content digest, not raw-file SHA-256.
No auto-discovery occurs. Paths are root/package-relative regular files; reject
absolute paths, traversal, duplicate normalized paths and symlink escapes.
These manifest additions do not change `[language]` or grant capabilities.

A policy object has exactly `schema_id:"wolio.project-policy"`,
`schema_version:1`, `project`, `revision` (positive integer), `predecessor`
(digest or null), `requirements`, `roots`, `decisions`, `delegations`,
`adoptions`, `providers`, `oracles`, `claims`, `facts`. All record lists are sets
sorted by their unique key/ID. The controller's external anchor binds project,
generation, policy digest, root/claim inventory and monotonic authority epoch.
The anchor is required by an adopted claim even if its manifest pointer is removed.
Checkout bytes do not establish that anchor or any event's authority.

- `roots`: `{key, symbols:[sym_ IDs], kind}`; kind is `application`, `export`,
  `adapter`, `actor` or `expected`; symbols may be empty for missing implementation.
- `requirements`: `{namespace, key, revision, scope:Scope, definition:Requirement,
  origin:Origin}`. Namespace is an authority-established stable key; no guessed
  equivalence on rename. Definition and key remain available after source deletion.
- `decisions`: `{key, requirement_id, requirement_revision, scope:Scope,
  selection, value, default_ref, authority_event}`. Selection is `explicit`,
  `defaulted` or `unresolved`; value is Scalar or null. Unresolved has null value,
  default_ref and event; defaulted requires Ref to exact default plus event;
  explicit has null default_ref. Constraint validation is separate from selection.
- `delegations`: `{key, issuer, recipient, scope:Scope, decision_keys:[string],
  choices:[Scalar], requirement_revisions:[string], default_refs:[Ref],
  valid_from, valid_until, predecessor, epoch, revocation_handle, authority_event}`.
  UTC RFC3339 validity bounds; valid_until may be null if authority permits.
  Positive epoch; predecessor digest or null. Recipient/role mapping is external.
- `adoptions`: `{key, contract:Ref, requirement_refs:[Ref], scope:Scope,
  authority_event}`; definitions are retained/retrievable at exact digests.
- `providers`: `{key, artifact:Ref, operation, boundary, coverage_spec:Ref,
  target, ownership, lifetime, drop, errors:[string], quotas:Ref,
  on_failure, on_unavailable}`. These are requirements/bindings, not coverage proof.
- `oracles`: `{key, artifact:Ref, producer:Ref, method, scope:Scope,
  independence:Ref}`. Method is an EVIDENCE_MODEL method; independence is checked.
- `claims`: `{key, roots:[string], required_features:[string], consumer:Ref,
  target:Ref, envelope:Ref, gate_roles:[string]}`; no writable flag lowers an anchor.
- `facts`: `{key, value:Scalar, origin:Origin, closed:boolean}`; the consumer
  validates authority/completeness, not merely the declared closed flag.

Each `authority_event` is a Ref to a protected controller record, not embedded
`approved:true`. Retirement is an adopted new policy revision with predecessor,
reason and old/new lineage in its authority event. Records needing richer domain
values reference a versioned schema/provider or introduce a reviewed schema
revision; arbitrary nested payloads/scripts do not become a validator extension.

## Assurance descriptor

Exact top-level keys: `schema_id:"wolio.assurance-contract"`, `schema_version:1`,
`evaluator_version:1`, `required_features:[string]`, `identity:{package,key,version}`,
`languages:[string]`, `bindings:[{key,module,operation}]`,
`requires_contracts:[{package,key,version,descriptor_hash}]`,
`requirements:[Requirement]`, `capability_requests:[{effect,scope,quota_ref}]`.
Version is exact SemVer; languages is a nonempty sorted subset of `"1","2","3"`.
All lists except Rule operands are sets sorted lexicographically by canonical
identity. Supported required_features are `bounded-applicability-v1` and
`conjunctive-composition-v1`; both are mandatory for this evaluator.
Capability scope is a string and quota_ref a Ref or null, solely a request.

Bindings resolve exact package-owned exported operations or V3 WIT `Alias::Member`
through the shared resolver. No actor-handler binding is encoded in this version;
actor roots still exist in the graph and policy. An actor-only provider cannot
claim coverage through a fictitious operation. Missing/private/ambiguous/wrong-
package binding is rejected, not proof of non-applicability.

`Requirement` has exactly:

| Field | Encoding |
|---|---|
| `key`, `binding` | Stable key; binding key, or logical root key for owner definition |
| `applicability` | Rule |
| `choices` | Sorted unique Scalars of one type; empty means no decision |
| `default_rule` | `{kind:"explicit_required"}` / `{kind:"unsafe_to_default"}` / `{kind:"delegated_candidate",choice:Scalar}`; candidate must be in choices |
| `risk`, `authority` | Plain risk text and required authority-role string |
| `enforcer` | `{role,boundary,on_failure,on_unavailable}` strings |
| `evidence` | Sorted `{method,stage,purpose}`; enums from EVIDENCE_MODEL; stage may be null |
| `gates` | Sorted subset of `before_effect`, `claim_verification`, `finalize` |
| `remediation`, `limitation` | Plain untrusted display strings |

No-choice records use explicit_required with no fabricated decision. Project
requirements may use typed scalar choices or an independently pinned domain schema;
the generic consumer does not decide legal currency/retention/auth defaults.

## Bounds and hashes

Evaluator 1 ceilings: descriptor 1 MiB; total descriptor closure 16 MiB;
128 attachments; 4,096 requirement templates; Rule depth 32; any string 4,096
UTF-8 bytes; 1,000,000 steps per assessment over the complete roots/requirements.
The policy parser uses the same 16 MiB/depth/string ceilings and at most 4,096
records per list. Count all AST evaluations, fact/set membership checks and graph
edge visits as steps; sorted traversal and visited sets are deterministic.
Oversized input is rejected before unbounded allocation. Exhaustion yields
undetermined for unfinished assessment, never drops roots. Smaller positive host
budgets are bound inputs; raising ceilings requires compatibility review.

Using INTERFACE length-prefixed fields, H(domain, canonical payload):

| Content | Domain / payload |
|---|---|
| Descriptor | `wolio.assurance-descriptor.v1`, complete descriptor |
| Policy | `wolio.project-policy.v1`, complete policy |
| Attachment set | `wolio.assurance-set.v1`, sorted attachment entries and exact requires_contracts |
| Requirement definition | `wolio.requirement-revision.v1`, canonical definition, source Ref and Scope |
| Decision revision | `wolio.decision-revision.v1`, complete decision |
| Required set | `wolio.required-set.v1`, scope, sorted obligation/method/stage/authority bindings and exclusion reasons |
| Evidence input | `wolio.assurance-input.v2`, EVIDENCE_MODEL's ordered input groups |

Identity domains/fields are owned by SEMANTIC_MODEL. Source hash retains original
bytes, including whitespace, while descriptor digest normalizes JSON. Source,
API contract_hash and declaration identity meanings are unchanged. No descriptor
contains parent source/lock/attachment hash; no input hashes itself or results.

## Migration

Predecessor PREP payloads with `.proposal` domains are examples only, never
accepted wire input. Import owner requirements with explicit lineage and protected
adoption; do not infer authority from intent, transcript or package pin. Legacy
policy may remain evidence input for legacy scope, but cannot satisfy the new
claim without schema/anchor validation. Missing required bytes reject input,
dependent stages remain not_run. A library without metadata remains usable when
source/policy/adapter covers the actual obligations; no universal pack requirement.

## Session 9 coordinated schema-2 input extension and schema-1 gate boundary (`ADR-023`)

Under [ADR-023](../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md)
and [EVIDENCE_AND_RELEASE_ACCEPTANCE](verification/EVIDENCE_AND_RELEASE_ACCEPTANCE.md) §1
(resolving conflict `C47-01` in `.execution/blockers/PREP-0047-evidence-release-conflicts.md`):

1. **Schema 1 (`policy: 1, contract: 1, evaluator: 1`) preserved byte-identical:**
   `Requirement.gates` remains the 3-string set `{"before_effect", "claim_verification", "finalize"}`,
   `Requirement.evidence[].method` / `oracles[].method` remain the 5 legacy
   `EVIDENCE_MODEL` methods, and `claims[].gate_roles` uses the closed 6-string
   schema-2 `Gate.role` set (`before_effect`, `source_acceptance`,
   `claim_verification`, `finalize`, `toolchain_release`, `application_deployment`).
2. **Coordinated Schema 2 (`wolio.project-policy` `schema_version: 2`, `wolio.assurance-contract` `schema_version: 2`, `evaluator_version: 2`):**
   Uses the exact same closed encoding, field names, and 16 MiB / depth-32 /
   4,096-record / 1,000,000-step ceilings under hash domains
   `wolio.project-policy.v2` and `wolio.assurance-descriptor.v2`, paired
   exclusively with `evidence: 3` (`wolio.evidence-envelope` `schema_version: 3`
   and 16-group `wolio.assurance-input.v3`), extending:
   - `Requirement.evidence[].method` and `oracles[].method` to the closed 12-kind
     `MethodKind` enum (`syntax_well_formedness`, `static_type_effect_safety`,
     `runtime_guard`, `unit_test`, `property_fuzz`, `bounded_exhaustive`,
     `model_checking`, `deductive_proof`, `certificate_replay`,
     `translation_validation`, `external_enforcer`, `attributed_review`); and
   - `Requirement.gates` and `claims[].gate_roles` to the closed 9-role `GateRole`
     enum (`before_effect`, `source_acceptance`, `claim_verification`, `finalize`,
     `package_release`, `toolchain_release`, `production_adapter_activation`,
     `financial_deployment`, `application_deployment`).
   Manifest `[assurance]` declares `consumer_schema = 2` when selecting this
   coordinated v2/v3 profile; older `consumer_schema = 1` readers reject it
   fail-closed (`WOLIO-ASSURANCE-003` `schema_unsupported`, exit `2`).
