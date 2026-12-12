`.blueprint/02-specifications/SEMANTIC_MODEL.md`
# Semantic model V1

The shared model contains packages, modules, nominal/record/enum types, operations,
implementations, clauses, effects, tests, and source locations. Edges are imports,
calls, depends_on, returns, uses_type, has_contract, has_effect, and tests.
Impact is reverse reachability over typed edges; explain the edge path rather
than claiming that reachability proves behavioral breakage.

## Stable identity

Declaration IDs are `sym_` plus lowercase SHA-256 hex, computed using the
length-prefixed encoding in INTERFACE_CONTRACTS. Fields, in order, are domain
`wolio.symbol.v1`, package identity, module identifier, declaration kind, and
symbol path. Module and symbol names are exact case-sensitive CORE_V1 identifiers;
no filesystem path, signature, source bytes or package version enters this hash.
V1 kinds are `nominal`, `record`, `enum`, `operation`, `implementation`, and `test`
(V2 adds `predicate`; V3 adds `resource`, `wit_import`, `wit_op`, `actor`, and
`property`). Symbol path is the declared name; an implementation uses its operation
name and its distinct kind. Nominal refinement constraints (`where ...`) form part of
the nominal type's normalized semantic definition and Context Spine digest.
Fields/variants use their parent node plus field/variant name when addressed; local
bindings and stream lambda parameters are snapshot-local, not persistent declarations.

Package identity is `git:` plus the canonical repository identity when
`module.path` exists, otherwise `local:` plus the manifest package name. Local
identities are project-scoped, not globally unique; publishing or changing the
package identity changes all declaration IDs and requires an explicit impact
diff. M07 dependencies require repository identities. A standalone frontend
check has no package identity and reports null diagnostic targets.

No `wolio.ids.json`, UUID allocation, ephemeral registration or register-ids
command is required. Formatting, checkout relocation, implementation edits and
file moves preserving module declarations preserve IDs. Rename or move between
modules changes IDs; structured operations record explicit old/new links in
change provenance and update resolved references atomically. Raw edits never
infer lineage from similarity. Duplicate semantic keys fail resolution; distinct
keys yielding the same hash fail checking rather than being merged.

Deletion removes the node. Recreation at the same semantic key deliberately
reuses its ID: this is definition identity, not historical entity identity.
Snapshots and deletion/creation events distinguish incarnations; evidence and
approvals must never be reused based on an ID alone. No identity tombstones or
mutable alias registry are required. Provenance links do not make IDs equivalent
for nominal type checking or authorization.
Contract clauses use operation ID plus normalized clause hash and occurrence
index. Changes produce new clause identities, retaining old/new links in diffs.

Types are interned semantic nodes, not text aliases. Builtin type applications
include their arguments in identity; nominal identity uses declaration ID.
In accordance with [ADR-009](../01-architecture/decisions/ADR-009-unconventional-paradigm-unification.md)
and [ADR-010](../01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md),
Wolio eliminates shared-memory concurrency, raw threads, mutexes, and `async`/`await`
across all versions. Pure operations declaring dependencies remain immutable and
sequential in V1–V2 (with ordered finite `Stream<T>` pipelines in V2), while
V3 introduces **Process-Isolated Actors & Supervision Trees** communicating strictly
through sequential bounded mailboxes and immutable typed messages.

## Determinism and provenance

Queries sort IDs and edges, and carry a source snapshot hash. Snapshots hash
sorted relative source paths and bytes, manifest, lockfile, and
policy; generated cache files are excluded. Hash algorithm is SHA-256.
Change provenance stores intent, actor, base/result hashes, approved diff,
affected IDs, and evidence references. Value provenance is an extension,
distinct from change provenance. Human intent is not treated as a proven fact.

## V3 graph extensions

WIT member symbol paths are Alias::Member within their containing module; nested
resources use kind resource. Actor init/handler bodies belong to their actor ID.
Track typed `sends_to`, `supervises`, `imports_component` and `uses_schema` edges
alongside ordinary calls/imports. Message cycles are legal; call/import cycles
remain rejected. Public compatibility includes message/state/refinement/WIT
schemas. Supervision scheduling is runtime evidence, not static DAG execution.


## Semantic and representation boundary

This model is the language semantic authority; it does not inherit meaning from
LLVM, MLIR, a particular backend, or a runtime allocator. A `Stream<T>` node
retains its finite source, element type, callback purity/dependencies, effect and
fault set, source order, and short-circuit behavior until a checked lowering
accounts for them. Tensor, autodiff, and GPU operations are not represented by
the current scalar nodes.

Value equality, canonical iteration, hashing, canonical serialization, and the
determinism explicitly attached to each operation are observable contracts.
Physical layout, allocator, pointer/address identity, CoW/refcount strategy,
locality, and alignment are not semantic identity. Adapters and ABI boundaries
must separately record ownership, lifetime, release/drop, target capability,
quota, and error mapping. Structural graph/IR validation does not prove
equivalence or semantic preservation; those are separate evidence methods.


## Context Spine derivation (Session 5)

The Context Spine is a deterministic projection of this semantic graph. Schema version 2
uses a root index plus per-module detail files; it carries the same project snapshot and
generation identity across the complete set. `generated_at` is non-semantic metadata.
Generated output is excluded from snapshot inputs and never feeds its own hash. Removing
and rebuilding the output from the same source/manifest/policy reproduces the same detail
hashes and generation identity. The projection may be consumed selectively and does not
replace this model, the manifest, or evidence; declaration and test references do not
mean that checks executed or passed.

## Requirement identities and graph extension (revision 3.0 candidate)

T023 owns declaration identity and graph storage; T036 owns requirement/decision
normalization and these extensions. Use the INTERFACE length-prefixed H fields:
`req_` + H(`wolio.requirement.v1`, authority namespace, stable requirement key),
`root_` + H(`wolio.root.v1`, project authority namespace, stable root key), and
`dec_` + H(`wolio.decision.v1`, requirement ID, root ID, tenant-or-explicit-null,
decision key). Neither source path, symbol ID, text nor package version changes
logical requirement identity. Revision digests bind definition/source/scope using
ASSURANCE_INPUTS_V1; a revision or authority event is not the logical ID.

Add requirement, decision and logical-root nodes, and typed `scoped_to`, `decides`,
`derived_from`, `implemented_by`, `enforced_by`, `requires_evidence` edges to the
same graph. A binding is a resolved source/provider reference, not proof that
behavior is correct. CONTRACT_DESIGN owns roots/applicability; missing expected
symbols leave logical roots with empty mappings. Delete/recreate symbol rules
remain: ID alone never reuses evidence or approvals. Namespace/key changes need
explicit lineage, including local-to-Git contract publication. Definition bytes
for protected adoptions remain available at exact digest or assessment is unknown.

Query/impact include current and removed old edges, policies, decisions, default/
authority/provider/schema closures and all exported/expected roots. No second
business graph is created. Context Spine 2 remains a technical declaration/module
projection: new IDs are queried through assurance assessment, not mandatory new
Spine fields, manual policy records or claims of executed tests.


## Semantic obligation graph (Session 4 candidate)

[SEMANTIC_OBLIGATION_MODEL](SEMANTIC_OBLIGATION_MODEL.md) defines protected `obl_`
identities, the thirteen obligation categories, checked-IR discharge edges,
enforcer bindings, and intent-to-gate traceability. Requirements and obligations
are semantic graph nodes, not source declarations: deleting a declaration, test,
package, adapter, schema, or manifest pointer leaves an unresolved protected root.
An obligation revision changes when its proposition, scope, assumptions, policy,
or required enforcer/method changes. Evidence and approvals are never reused from
an old revision by ID alone.

## Language assurance projection (Session 5 candidate)

[LANGUAGE_ASSURANCE_MODEL](LANGUAGE_ASSURANCE_MODEL.md) defines the derived
structured proof obligation (SPO) emitted from V1–V3 language constructs. SPOs
are semantic records linked to protected `obl_` revisions; they do not add source
syntax or replace the obligation graph. Method, enforcer, evidence, and
invalidation semantics remain owned by `ASSURANCE_MODEL` and `EVIDENCE_MODEL`.
