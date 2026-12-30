# Unified evidence envelope, coordinated formal wire schemas, and industrial release gates

**Status:** Normative design specification within the Revision 3.0 documentation
candidate ([ADR-023](../../01-architecture/decisions/ADR-023-evidence-envelope-release-gates-and-industrial-acceptance.md)),
2026-12-29; owner baseline acceptance pending.

This specification completes the coordinated Session 9 redesign of Wolio's
evidence envelope, formal-assurance wire serialization (`M07-F` `T075`–`T079` ↔
`T032` `crates/wolio-verify` via leaf DTOs in `crates/wolio-diagnostics`),
five industrial release/acceptance/activation/deployment gates, six-signal
non-sufficiency firewall, and twelve adversarial acceptance fixtures
(`S9-01`–`S9-12`). It operates strictly under **zero human code review**
([ADR-015](../../01-architecture/decisions/ADR-015-business-authority-and-machine-trust.md),
[ADR-022](../../01-architecture/decisions/ADR-022-agent-protocol-and-business-only-interaction.md)),
the ten-level assurance ladder ([ASSURANCE_MODEL](ASSURANCE_MODEL.md)), the
thirteen protected semantic obligation categories
([SEMANTIC_OBLIGATION_MODEL](../SEMANTIC_OBLIGATION_MODEL.md)), and the four-plane
operational boundary ([INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY](../../03-implementation/INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md)).

---

## 1. Coordinated wire-schema architecture and backward compatibility (`S9-01`)

### 1.1 Preservation of closed Schema 1 and Schema 2 (`S3-13` & `A10-10`)

No existing schema version is retroactively mutated:

1. **Legacy language-only scope (`CLI schema 1`, `diagnostic schema 1`, `evidence schema 1`, `lock schema 1`, `protocol_version: 1|2|3`):**
   Retains exact `M01`–`M03` / language-only obligation records (`5` execution
   methods: `static`, `runtime_guard`, `test`, `property_fuzz`, `review`; `4`
   execution statuses: `pass`, `fail`, `not_run`, `unknown`). Never satisfies an
   adopted business or formal assurance claim.
2. **Core Revision 3.0 non-formal assurance profile (`policy: 1, contract: 1, evaluator: 1, evidence: 2, command: 2, diagnostic: 2, lock: 2, mutation: 4, spine: 2`):**
   Retains closed `ASSURANCE_INPUTS_V1` (`schema_version: 1`) and `EVIDENCE_MODEL`
   schema-2 envelopes (`13` ordered input groups, `5` legacy methods, `4`
   execution statuses, and the `6` closed `Gate.role` tokens `before_effect`,
   `source_acceptance`, `claim_verification`, `finalize`, `toolchain_release`,
   `application_deployment`; see conflict record `C47-01`). Under `evidence: 2`,
   sending `"proven"` in `record.status`, encoding `A05`–`A09` formal methods as
   `static`/`review`, or injecting unknown wire keys is **mechanically rejected**
   (`S3-13`). Any required formal obligation evaluated by an `evidence: 2`
   consumer remains `not_run` with `unknown` adequacy and an ineligible gate.

### 1.2 Coordinated Session 9 Envelope & Formal Wire Upgrade (`evidence: 3`, `policy: 2`, `contract: 2`, `evaluator: 2`)

To carry the complete 18-field unified evidence envelope, all ten `ASSURANCE_MODEL`
levels (`A01`–`A10`), all nine logical assessment statuses, `CheckedWolioIr`/`SPO`
digests, `T076` independent verifier receipts, and all industrial gate roles
without cycle or crate-DAG violation:

1. **Leaf DTO & canonical codec placement (`crates/wolio-diagnostics`):**
   All wire structs, closed JSON validators, and canonical domain-separated hash
   encoders below live in leaf crate `crates/wolio-diagnostics` (zero workspace
   dependencies, zero solver/kernel dependencies). `crates/wolio-verify` (`T032`)
   never imports optional `crates/wolio-assurance` (`T075`–`T079`), and core V1
   (`M01`–`M07`, `T001`–`T074`) remains a 14-crate build.
2. **Canonical encoding rules (`INTERFACE_CONTRACTS` & `ASSURANCE_INPUTS_V1`):**
   All objects are closed (reject unknown keys, duplicate keys, invalid UTF-8,
   IEEE-754 floats, unpinned `"latest"` versions, and extra variant fields).
   Optional values use explicit `null`. Digests are `"sha256:"` or 64-character
   lowercase hex SHA-256 per schema field type (`Ref = {id, version, digest}`
   uses 64 lowercase hex chars). Every domain hash uses 64-bit big-endian
   length-prefixed fields: `H(domain_tag, field_1, ..., field_n)`. No object ever
   hashes its own `envelope_id`/output status into its `input_digest`.
3. **Coordinated `ASSURANCE_PROTOCOL_V4` negotiation (`T040`):**
   `protocol_version` remains `4` (zero unknown request envelope keys). `negotiate`
   accepts either:
   - **Core profile-4 tuple:** `schemas: {command:2, diagnostic:2, policy:1, contract:1, evaluator:1, evidence:2, mutation:4, spine:2}` with `business-authority-only-v1`; or
   - **Industrial Envelope v3 tuple:** `schemas: {command:2, diagnostic:2, policy:2, contract:2, evaluator:2, evidence:3, mutation:4, spine:2}` requiring `"business-authority-only-v1"` and `"evidence-envelope-v3"` (plus `"formal-assurance-v1"` whenever any obligation or claim requires `A05`–`A09` formal methods).
   Mixed/inconsistent combinations (e.g., `policy: 2` with `evidence: 2`, or
   `"formal-assurance-v1"` without `evidence: 3`) or unsupported consumers fail
   closed before staging (`WOLIO-ASSURANCE-003` `schema_unsupported` /
   `feature_unsupported`, exit `2`, `Response.class = "unsupported"`). Clients
   must never retry by dropping required features or downgrading `evidence: 3`
   to `evidence: 2`.
4. **Coordinated Input Schema 2 (`wolio.project-policy` v2 & `wolio.assurance-contract` v2, `evaluator_version: 2`, `T035`/`T036`):**
   Identical to `ASSURANCE_INPUTS_V1` (`schema_version: 1`, same 16 MiB / depth 32 /
   4,096-record / 1,000,000-step ceilings) with exactly two closed enum extensions
   resolving `C47-01`:
   - `Requirement.evidence[].method` and `oracles[].method` accept the closed
     12-kind `MethodKind` enum mapped 1-to-1 to `A01`–`A10` (§2.2 below);
   - `Requirement.gates` and `claims[].gate_roles` accept the closed 9-role
     `GateRole` set: `before_effect`, `source_acceptance`, `claim_verification`,
     `finalize`, `package_release`, `toolchain_release`,
     `production_adapter_activation`, `financial_deployment`, and
     `application_deployment`.

---

## 2. Canonical Evidence Envelope (`wolio.evidence-envelope`, `schema_version: 3`) (`S9-02`)

### 2.1 Complete 18-field closed envelope schema

Every admitted or unrun/blocked obligation examination under `evidence: 3` is
serialized as one immutable closed JSON object with exact top-level keys:

```json
{
  "schema_id": "wolio.evidence-envelope",
  "schema_version": 3,
  "envelope_id": "evid_<64-lowercase-hex-sha256>",
  "obligation_identity": {
    "obligation_id": "obl_<64-lowercase-hex-sha256>",
    "obligation_revision": { "id": "obl_...", "version": "1", "digest": "<sha256>" },
    "category": "arithmetic_numeric | value_local | nominal_refinement | pure_relational | termination | error_effect | state_transition | ownership_resource | transaction | actor_concurrency | temporal | external_system | business_policy",
    "spo_ref": { "id": "spo_...", "version": "1", "digest": "<sha256>" },
    "scope": { "project": "payments", "root": "transfer", "tenant": "id-retail", "claim": "prod-transfer-v3" }
  },
  "requirement_identity": {
    "kind": "policy_requirement",
    "requirement_id": "req_<64-lowercase-hex-sha256>",
    "namespace": "owner.ledger",
    "key": "double-entry-conservation",
    "revision": 3,
    "requirement_revision_ref": { "id": "req_...", "version": "3", "digest": "<sha256>" },
    "origin": { "ref": { "id": "wolio.project-policy", "version": "2", "digest": "<sha256>" }, "pointer": "/requirements/0" },
    "root_key": "transfer"
  },
  "decision_identity": {
    "state": "explicit",
    "decision_id": "dec_<64-lowercase-hex-sha256>",
    "decision_revision_ref": { "id": "dec_...", "version": "2", "digest": "<sha256>" },
    "selected_value": "HalfEven",
    "default_ref": null,
    "delegation_ref": null,
    "authority_event_ref": { "id": "evt_...", "version": "1", "digest": "<sha256>" },
    "authority_epoch": 14
  },
  "contract_identity": {
    "symbol_id": "sym_<64-lowercase-hex-sha256>",
    "clause_kind": "transaction",
    "clause_digest": "<64-lowercase-hex-sha256>",
    "api_contract_hash": "<64-lowercase-hex-sha256>",
    "assurance_contracts": [
      { "id": "github.com/org/ledger-contract:core", "version": "1.2.0", "digest": "<sha256>" }
    ],
    "assurance_set_digest": "<64-lowercase-hex-sha256>"
  },
  "enforcer": {
    "plane": "plane3_adapter_external",
    "role": "D",
    "component_ref": { "id": "adapter.pg-serializable-ledger", "version": "1.0.0", "digest": "<sha256>" },
    "boundary": "db_tx_commit_and_retry_guard",
    "path_coverage_ref": { "id": "cov_all_write_retry_paths", "version": "1", "digest": "<sha256>" },
    "installed": true,
    "on_failure": "rollback_or_fence_handle",
    "on_unavailable": "deny_before_effect_fail_closed"
  },
  "method": {
    "assurance_level": "A10",
    "kind": "external_enforcer",
    "stage": "ephemeral_integration"
  },
  "producer": {
    "actor_role": "D",
    "executable_ref": { "id": "wolio-verify-stage2-harness", "version": "3.0.0", "digest": "<sha256>" },
    "config_ref": { "id": "sandbox.pg-ledger", "version": "1", "digest": "<sha256>" },
    "host_admission_receipt_ref": { "id": "adm_...", "version": "1", "digest": "<sha256>" },
    "collector_channel_id": "chan_<64-lowercase-hex-sha256>",
    "principal_isolated": true
  },
  "toolchain": {
    "wolio_compiler": { "id": "wolio", "version": "3.0.0", "digest": "<sha256>" },
    "rust_toolchain": { "id": "rustc-x86_64-unknown-linux-gnu", "version": "1.85.0", "digest": "<sha256>" },
    "cargo_lock_digest": "<64-lowercase-hex-sha256>",
    "llvm_clang": { "id": "clang-llvm", "version": "19.1.0", "digest": "<sha256>" },
    "runtime_abi": { "id": "libwolio_runtime.a", "version": "3.0.0", "digest": "<sha256>" },
    "schema_generator": { "id": "wolio-schema-gen", "version": "3.0.0", "digest": "<sha256>" },
    "vc_generator": null,
    "formal_kernel_or_solver": null
  },
  "target": {
    "target_triple": "x86_64-unknown-linux-gnu",
    "language_version": "3",
    "execution_mode": "interpreter",
    "target_capabilities_ref": { "id": "target.linux-x86_64.v3", "version": "1", "digest": "<sha256>" },
    "profile_quotas_ref": { "id": "quotas.stage2.default", "version": "1", "digest": "<sha256>" }
  },
  "adapter": {
    "state": "bound",
    "provider_key": "pg_ledger_tx",
    "adapter_artifact_ref": { "id": "adapter.pg-serializable-ledger", "version": "1.0.0", "digest": "<sha256>" },
    "service_engine_image_ref": { "id": "oci:postgres", "version": "16.4", "digest": "<sha256>" },
    "schema_closure_ref": { "id": "schema.ledger_ddl", "version": "4", "digest": "<sha256>" },
    "ddl_acl_isolation_ref": { "id": "ddl_acl.serializable_balanced", "version": "4", "digest": "<sha256>" },
    "ownership_drop_quota_ref": { "id": "resource.db_handle_linear", "version": "1", "digest": "<sha256>" },
    "persisted_migration_ref": { "id": "migration.ledger_v3_to_v4", "version": "4", "digest": "<sha256>" },
    "financial_six_pillars": {
      "claim_areas": ["saldo_ledger", "bounded_idempotency", "reconciliation"],
      "policy_ref": { "id": "pol_...", "version": "3", "digest": "<sha256>" },
      "adapter_ref": { "id": "adapter.pg-serializable-ledger", "version": "1.0.0", "digest": "<sha256>" },
      "durable_identity_spec": "tenant+namespace+operation_id+payload_sha256",
      "retention_rule_ref": { "id": "dec_dedup_window", "version": "1", "digest": "<sha256>" },
      "isolation_rule_ref": { "id": "iso_serializable_cas", "version": "1", "digest": "<sha256>" },
      "independent_oracle_ref": { "id": "ora_ledger_conservation", "version": "2", "digest": "<sha256>" },
      "tx_outcomes": {
        "rejected_before_commit": 4,
        "rolled_back": 3,
        "rollback_failed": 0,
        "committed": 12,
        "commit_unknown": 0
      }
    },
    "reason": null
  },
  "input_snapshot": {
    "input_digest": "<64-lowercase-hex-sha256>",
    "inputs": [],
    "project_snapshot": "<64-lowercase-hex-sha256>",
    "lock_closure_digest": "<64-lowercase-hex-sha256>",
    "required_set_digest": "<64-lowercase-hex-sha256>",
    "execution_inputs_digest": "<64-lowercase-hex-sha256>",
    "authority_anchor_digest": "<64-lowercase-hex-sha256>",
    "authority_epoch": 14
  },
  "policy_oracle_digest": {
    "policy_state": "bound",
    "policy_ref": { "id": "wolio.project-policy", "version": "2", "digest": "<sha256>" },
    "oracle_state": "independent_bound",
    "oracle_refs": [
      { "id": "ora_ledger_conservation", "version": "2", "digest": "<sha256>" }
    ],
    "independence_attestation_ref": { "id": "ind_...", "version": "1", "digest": "<sha256>" },
    "critic_provenance_ref": null
  },
  "source_ir_digest": {
    "source_snapshot_digest": "<64-lowercase-hex-sha256>",
    "semantic_graph_digest": "<64-lowercase-hex-sha256>",
    "obligation_graph_digest": "<64-lowercase-hex-sha256>",
    "verified_ir_digest": "<64-lowercase-hex-sha256>",
    "checked_ir_digest": null,
    "target_artifact_digest": null
  },
  "artifact": {
    "kind": "test_artifact",
    "stage": "ephemeral_integration",
    "harness_run_ref": { "id": "run_...", "version": "1", "digest": "<sha256>" },
    "seed": "0x574F4C494F33",
    "coverage": { "attempted": 19, "valid": 19, "rejected": 0, "completed": 19 },
    "trace_refs": [
      { "id": "trace_concurrent_80_30_from_100", "version": "1", "digest": "<sha256>" }
    ],
    "counterexample_ref": null,
    "readiness_receipt_ref": { "id": "rdy_...", "version": "1", "digest": "<sha256>" },
    "cleanup_receipt_ref": { "id": "cln_...", "version": "1", "digest": "<sha256>" }
  },
  "status": {
    "execution": "pass",
    "assessment": "tested",
    "static_check": "not_applicable",
    "current_for_snapshot": true,
    "supersedes_envelope_id": null
  },
  "limitations": [
    {
      "kind": "environment_scope",
      "summary": "Stage 2 integration verified against digest-pinned local PostgreSQL 16.4 container; live production VPC/KMS/ACL binding requires separate G5-ADAPTER and G5-FINANCIAL operator validation.",
      "details_ref": null
    }
  ],
  "invalidation_causes": {
    "watched_triggers": [
      "adapter_or_guard_changed",
      "authority_epoch_advanced",
      "authority_expired",
      "authority_revoked",
      "contract_attachment_changed",
      "decision_changed",
      "execution_input_changed",
      "isolation_or_ddl_changed",
      "obligation_revised",
      "oracle_changed",
      "package_lock_changed",
      "policy_changed",
      "removed_graph_edge",
      "requirement_revised",
      "schema_or_migration_changed",
      "semantic_graph_changed",
      "source_changed",
      "target_or_quota_changed",
      "toolchain_or_verifier_changed"
    ],
    "invalidated_by": []
  }
}
```

### 2.2 Method-to-status upper-bound invariant and 16-group `wolio.assurance-input.v3`

1. **Closed 1-to-1 `method` and `status` discipline:**
   `T032` rejects any envelope whose `method.assurance_level`, `method.kind`,
   `artifact.kind`, and `status` violate the ceiling table below:

   | `assurance_level` | Permitted `method.kind` | Required `artifact.kind` on positive result | Maximum positive `status` (`execution` / `assessment` / `static_check`) |
   |---|---|---|---|
   | `A01` | `syntax_well_formedness` | `guard_or_static_artifact` | `execution: "pass"`, `assessment: null`, `static_check: "checked"` (**never** `"proven"`) |
   | `A02` | `static_type_effect_safety` | `guard_or_static_artifact` | `execution: "pass"`, `assessment: null`, `static_check: "checked"` (**never** `"proven"`) |
   | `A02` (aux) | `attributed_review` | `guard_or_static_artifact` | `execution: "pass"`, `assessment: null`, `static_check: "checked"` (never human code review; never replaces technical checks) |
   | `A03` | `runtime_guard` | `guard_or_static_artifact` | `execution: "pass"`, `assessment: "runtime_enforced"` (requires `enforcer.installed == true` & `path_coverage_ref != null`) |
   | `A04` | `unit_test` or `property_fuzz` | `test_artifact` | `execution: "pass"`, `assessment: "tested"` (requires `coverage.valid > 0` & `cleanup_receipt_ref` `pass`) |
   | `A05` | `bounded_exhaustive` | `test_artifact` or `proof_artifact` (`bounded_model_trace`) | `assessment: "tested"` (executable enumeration) or `"model_checked"` (explicit finite model; **never** `"proven"`) |
   | `A06` | `model_checking` | `proof_artifact` (`bounded_model_trace` + `T076` `verifier_receipt_ref`) | `execution: "pass"`, `assessment: "model_checked"` (bounded to declared model/bounds/fairness; **never** `"proven"`) |
   | `A07` | `deductive_proof` | `proof_artifact` (`proof_certificate` / `replayable_solver_trace` / `proof_term` + `T076` `verifier_receipt_ref`) | `execution: "pass"`, `assessment: "proven"` (conditional on explicit `spo_ref` premises; raw solver stdout without replayable artifact stays `"unknown"`) |
   | `A08` | `certificate_replay` | `proof_artifact` (`proof_certificate` / `proof_term` + minimal-kernel `T076` `verifier_receipt_ref`) | `execution: "pass"`, `assessment: "proven"` (exact theorem & premise closure checked by minimal kernel) |
   | `A09` | `translation_validation` | `proof_artifact` (`translation_relation` + `T076` `verifier_receipt_ref`) | `execution: "pass"`, `assessment: "proven"` (exact `checked_ir_digest` ↔ `target_artifact_digest` pair only; unchecked `clang`/linker/OS declared in `limitations` & TCB) |
   | `A10` | `external_enforcer` | `guard_or_static_artifact` (installed constraint) or `test_artifact` (`ephemeral_integration`) | `assessment: "runtime_enforced"` (dominating production guard/DDL/ACL) and `"tested"` (real Stage 2 sandbox trace + `cleanup == pass`) |

2. **Sixteen-group input tuple (`wolio.assurance-input.v3`):**
   Extends Schema-2's 13 ordered groups (`source`, `graph`, `requirement_scope`,
   `manifest_decision`, `policy_oracle`, `contracts`, `lock_source_closure`,
   `schema_generator`, `adapter_enforcer`, `target_profile`, `toolchain`,
   `runtime_backend`, `execution_inputs`) with three explicit formal/IR groups in
   fixed positions `14`–`16` (`{state: "not_applicable", refs: [], reason}` when
   unused):
   - `(14) ir_lowering_closures`: `VerifiedWolioIr` (`T050`), `CheckedWolioIr` (`T075`), and emitted `.ll`/binary target artifact (`T053`) digests plus pass/lowering config;
   - `(15) formal_obligations_models`: `ObligationGraph` (`obl_`), `SPO` (`wolio.spo.v1`), VC-generator rules, assumption/lemma DAG closure, and finite model/bound/fairness declarations;
   - `(16) formal_verifiers_tcb`: pinned independent verifier (`T076`), proof kernel, SMT solver, model checker, translation validator, and method-specific TCB manifest digests.
   `input_digest = H("wolio.assurance-input.v3", ordered_16_groups)` strictly
   excludes output statuses, case counts, replay outcomes, and `envelope_id`.

### 2.3 Closed discriminated-union and enum specifications for `wolio.evidence-envelope` v3

To eliminate schema ambiguity across `crates/wolio-diagnostics` (`T035`) and
`crates/wolio-verify` (`T032`), every sub-object and enum in §2.1 is closed:

1. **Discriminated `artifact` variants (exact closed key sets by `artifact.kind`):**
   - `kind == "proof_artifact"` (`A05` model trace, `A06`–`A09` formal checks):
     `{ kind: "proof_artifact", assurance_artifact_ref: Ref, payload_format: "proof_certificate" | "replayable_solver_trace" | "proof_term" | "bounded_model_trace" | "translation_relation", verifier_receipt_ref: Ref | null, tcb_manifest_digest: string | null, counterexample_ref: Ref | null }`
     *(Positive `"model_checked"` or `"proven"` assessments require `verifier_receipt_ref != null` and `tcb_manifest_digest != null` emitted by isolated `T076` role `V`.)*
   - `kind == "test_artifact"` (`A04`, `A05` executable enumeration, `A10` Stage 2 integration):
     `{ kind: "test_artifact", stage: "hermetic_unit" | "hermetic_schema" | "ephemeral_integration" | "differential_native" | "wasi" | "actor", harness_run_ref: Ref, seed: string | null, coverage: { attempted: uint, valid: uint, rejected: uint, completed: uint }, trace_refs: [Ref], counterexample_ref: Ref | null, readiness_receipt_ref: Ref | null, cleanup_receipt_ref: Ref }`
     *(Positive `"tested"` assessments require `coverage.valid > 0` and a `cleanup_receipt_ref` recording `cleanup == "pass"`.)*
   - `kind == "guard_or_static_artifact"` (`A01`–`A03`, `A10` installed DDL/ACL/guard check):
     `{ kind: "guard_or_static_artifact", check_suite_ref: Ref, guard_ir_or_ddl_digest: string, path_coverage_ref: Ref | null }`
     *(Positive `"runtime_enforced"` assessments require `enforcer.installed == true` and `path_coverage_ref != null`.)*
   - `kind == "none"` (permitted **only** when `status.execution` is `"not_run"` or `"unknown"`, or `status.assessment` is `"not_run"`, `"blocked"`, `"unknown"`, or `"not_applicable"`):
     `{ kind: "none", reason: string }`.
2. **Closed field enumerations:**
   - `requirement_identity.kind`: `"policy_requirement" | "contract_requirement" | "intrinsic_language_obligation"` (`requirement_id` and `requirement_revision_ref` are non-null `req_` identities for policy/contract requirements and `null` only for intrinsic language-level syntax/type/arithmetic obligations).
   - `decision_identity.state`: `"explicit" | "delegated_default" | "no_decision_parameter" | "unresolved"` (when `"no_decision_parameter"`, `decision_id`, `selected_value`, `default_ref`, and `delegation_ref` are `null`; when `"unresolved"`, the envelope is never gate-eligible).
   - `enforcer.plane`: `"plane1_compiler_formal" | "plane2_runtime_host" | "plane3_adapter_external" | "plane4_business_authority"`.
   - `enforcer.role` and `producer.actor_role`: closed `EXECUTION_TRUST_V1` actor symbols (`producer.actor_role` restricted to allowlisted `{"K", "I", "V", "R", "D", "O", "E"}`—never `"A"`, `"C"`, or `"H"`).
   - `target.execution_mode`: `"static_only" | "interpreter" | "native_llvm" | "differential_parity" | "formal_model_or_proof"`.
   - `adapter.state`: `"bound" | "not_applicable" | "missing_unresolved"`.
   - `policy_oracle_digest.policy_state`: `"bound" | "intrinsic_only" | "missing_unresolved"`; `oracle_state`: `"independent_bound" | "intrinsic_rule" | "missing_unresolved" | "non_independent_rejected"`.
   - `status.execution`: `"pass" | "fail" | "not_run" | "unknown"`; `status.assessment`: `"proven" | "disproven" | "tested" | "runtime_enforced" | "model_checked" | "unknown" | "not_run" | "blocked" | "not_applicable" | null`; `status.static_check`: `"checked" | "failed" | "not_run" | "not_applicable"`.
   - `limitations`: non-empty array (`len >= 1` mandatory on every envelope; empty `[]` fails `WOLIO-ASSURANCE-003`) of `{ kind: "sampling_bound" | "finite_model_bound" | "conditional_premises" | "tcb_boundary" | "unchecked_downstream_lowering" | "environment_scope" | "six_pillar_scope" | "gate_non_equivalence" | "unrun_or_blocked_prerequisite", summary: NonEmptyString, details_ref: Ref | null }`.

---

## 3. Serialized `M07-F` formal wire schemas (`crates/wolio-diagnostics` leaf DTOs)

Closing the Session 6 / Session 8 formal wire deferral (`T075`–`T079`), four
closed JSON schemas cross the `T075` → `T076` → `T032` boundary:

1. **`wolio.checked-ir` (`schema_version: 1`, domain `"wolio.checked-ir.v1"`, owner `T075`):**
   `{ schema_id: "wolio.checked-ir", schema_version: 1, checked_ir_id, language_version: "1"|"2"|"3", source_snapshot_digest, semantic_graph_digest, obligation_graph_digest, verified_ir_digest, target_capabilities_ref, modules, discharge_edges, extension_slots: { v2_streams_predicates: "inactive"|"active", v3_resources_tx_wasi_actors: "inactive"|"active" } }`.
2. **`wolio.spo` (`schema_version: 1`, domain `"wolio.spo.v1"`, owner `T075`):**
   `{ schema_id: "wolio.spo", schema_version: 1, spo_id, obligation_id, obligation_revision: Ref, category, proposition_digest, proposition_encoding, domain_quantifiers, assumptions: [ { assumption_id, epistemic_kind: "assumption", proposition_digest, required_discharge: "formal_lemma" | "runtime_guard_A03" | "external_enforcer_A10" | "explicit_conditional_tcb" } ], scope: Scope, source_ir_digest, required_methods: [string], enforcer_boundary, failure_modes: [string], limitations: [string] }`.
   Undischarged assumptions with `required_discharge` in `{"formal_lemma", "runtime_guard_A03", "external_enforcer_A10"}` automatically generate dependent required children in `T032` and forbid unconditional `proven`!
3. **`wolio.assurance-artifact` (`schema_version: 1`, domain `"wolio.assurance-artifact.v1"`, admitted by `T075`):**
   `{ schema_id: "wolio.assurance-artifact", schema_version: 1, artifact_id, spo_ref: Ref, checked_ir_ref: Ref, input_digest, policy_oracle_digest, author_role: "A"|"C"|"K"|"external_prover", untrusted_proposal: true, intended_verifier_ref: Ref, payload: { format: "proof_certificate" | "replayable_solver_trace" | "proof_term" | "bounded_model_trace" | "translation_relation", logic_revision: string, theorem_digest, premise_closure_digest, lemma_dependencies: [Ref], model_bounds_fairness: object | null, lowering_pair: { before_checked_ir_digest, after_target_digest, observable_relation } | null, content_ref: Ref } }`.
   Admitting a `wolio.assurance-artifact` proves canonical encoding and hash binding **only** (`untrusted_proposal: true`); it never produces an eligible gate result without `wolio.verifier-receipt`!
4. **`wolio.verifier-receipt` (`schema_version: 1`, domain `"wolio.verifier-receipt.v1"`, emitted solely by isolated `T076` role `V` under `T025` host admission):**
   `{ schema_id: "wolio.verifier-receipt", schema_version: 1, receipt_id, artifact_ref: Ref, spo_ref: Ref, checked_ir_ref: Ref, verifier_executable_ref: Ref, kernel_or_solver_ref: Ref, host_admission_receipt_ref: Ref, theorem_match: boolean, premise_closure_match: boolean, non_circular_lemmas: boolean, non_vacuous_domain: "verified_witness" | "not_required" | "unknown", certificate_validation: "valid" | "invalid" | "not_run", outcome_assessment: "proven" | "disproven" | "model_checked" | "unknown" | "not_run" | "blocked", counterexample_validated_in_scope: boolean, counterexample_ref: Ref | null, tcb_manifest: { included_components: [Ref], excluded_untrusted_roles: ["A", "C", "K", "E", "L"], unchecked_downstream_stages: [string], conditional_assumptions: [string] }, limitations: [object] }`.
   - If `certificate_validation == "invalid"`, `T032` records a failed certificate-validation check while keeping the underlying theorem `assessment: "unknown"` (never `disproven` and never `proven`, `S3-08`).
   - Only `counterexample_validated_in_scope == true` (replayed against concrete obligation semantics) produces `outcome_assessment: "disproven"` (`S3-09`).

---

## 4. Twenty-four invalidation triggers and immutable history (`S9-02`)

### 4.1 Closed `InvalidationCause` enumeration

Every envelope declares its non-empty `watched_triggers` subset from the closed
24-value `InvalidationCause` enum and is invalidated immediately by `T032` when
any watched binding changes:

1. `source_changed` — any discovered `.wol` byte or incarnation change;
2. `semantic_graph_changed` — changed typed symbol/declaration/type/effect node;
3. `removed_graph_edge` — deleted declaration, import, call, refinement, schema, WIT, or actor edge in old-vs-new reverse transitive closure;
4. `verified_ir_changed` — changed `T050` `VerifiedWolioIr` digest;
5. `checked_ir_changed` — changed `T075` `CheckedWolioIr` digest;
6. `target_artifact_changed` — changed `T053` `.ll` / native binary / WASI artifact digest;
7. `requirement_revised` — new or retired `req_` revision in `T046` policy;
8. `obligation_revised` — changed `obl_` or `spo_id` proposition/category/scope;
9. `policy_changed` — changed `wolio.project-policy` digest or `claims`/`facts` closure;
10. `decision_changed` — changed `dec_` value or `selection` mode;
11. `default_or_delegation_changed` — changed `delegated_candidate`, delegation scope/choices, or `default_conflict`;
12. `authority_expired` — `expires_at` / `valid_until` passed on trusted authority freshness clock (`S7-11`);
13. `authority_revoked` — `revocation_handle` revoked in `T046`;
14. `authority_epoch_advanced` — monotonic `authority_epoch` cutover invalidating superseded authority bindings;
15. `oracle_changed` — changed `policy_oracle` expectation digest, Critic property, or independence lineage;
16. `contract_attachment_changed` — changed `wolio.assurance-contract` descriptor or `wolio.assurance-set` composition;
17. `package_lock_changed` — changed `wolio.lock` commit, `source_hash`, `contract_hash`, `dependency_hash`, or `assurance_hash`;
18. `schema_or_migration_changed` — changed `[schemas]` OpenAPI/JSON Schema/Protobuf/SQL DDL/WIT closure or persisted migration rule;
19. `adapter_or_guard_changed` — changed adapter implementation, guard placement, or `path_coverage_ref`;
20. `isolation_or_ddl_changed` — changed database isolation level, row-lock/CAS guard, DDL constraint, or database ACL;
21. `target_or_quota_changed` — changed target triple, target capability set, or `[capabilities]` / `T025` resource quotas;
22. `toolchain_or_verifier_changed` — changed `wolio`, `rustc`, `Cargo.lock`, `clang`/LLVM, runtime ABI, schema generator, `T076` verifier, solver, or proof kernel;
23. `vc_or_model_bounds_changed` — changed VC generator, logic/axiom revision, state/step bound, abstraction, or fairness rule;
24. `execution_input_changed` — changed test corpus, seed, PRNG, virtual clock/schedule, or fault-injection configuration.

### 4.2 Non-laundering aggregation and reuse rules

- **Strict precedence lattice (`T032`):** Across all applicable required children
  for a gate: `fail / disproven` > `unknown` > `blocked` > `not_run / missing` >
  `all_required_satisfied`. Every child envelope is preserved verbatim; positive
  results in one method (`A08` pure proof or `A04` fuzzing) never mask `unknown`,
  `not_run`, or `fail` in another required child (`A03` guard or `A10` database
  enforcer).
- **Exact-closure reuse only:** An older envelope may be reused across an
  unrelated local edit **if and only if** every watched binding in its dependency
  closure has byte-identical digests, its authority is unexpired/unrevoked at the
  current epoch, and `T032` emits a signed/trusted reuse attestation linking the
  original run snapshot without mutating the original envelope's provenance.

---

## 5. Five machine-enforced industrial release & activation gates (`S9-03`)

Every gate evaluation produces an immutable `wolio.release-gate-receipt.v1`
(`{ schema_id: "wolio.release-gate-receipt", schema_version: 1, gate_receipt_id, gate_role, target_identity: Ref, input_digest, required_set_digest, authority_epoch, envelope_refs: [Ref], aggregate_execution_status, eligible: boolean, blocking_reasons: [string], limitations: [object], evaluated_by: Ref }`).
**No gate implies, unlocks, or substitutes for any other gate.**

| Gate ID & wire `gate_role` | Primary owner (`Excluded owner`) | Mandatory conjunctive machine criteria (`eligible == true` iff ALL hold) | Explicit non-grant / boundary |
|---|---|---|---|
| **1. Language / Toolchain Release** (`toolchain_release` / `G4-TOOLCHAIN`) | `T074` (V1), `T216` (V2), `T315` (V3) consuming `T032`, `T046`, `T025`, `T053`/`T213`/`T314` *(Excludes `G5` deployment & application policy approval)* | (a) `cargo fmt --check`, `clippy -D warnings`, `cargo test --workspace` pass; (b) 100% of active version conformance families (`M01`–`M07` V1; +`M08`–`M11` & `V1 BUG-*` V2; +`M12`–`M15` & `V1/V2 BUG-*` V3) and upward version-isolation checks pass; (c) 100% interpreter ↔ release-native LLVM differential parity (`T053`/`T213`/`T314`) under `T025` admission with `cleanup == pass`; (d) `--locked --offline` package integrity (`T071`), formatter idempotence/`sym_` stability (`T072`), and mechanical LSP checks (`T073`) pass; (e) zero `pending`/`rejected`/missing `POST_REVIEW` dispositions in **protected `T046` controller** (forged `.wolio-log/` rejected) + recorded owner license in `.execution/decisions/`; (f) reproducible Linux x86_64 `.tar.gz`, `SHA256SUMS`, `TOOLCHAIN.json` (zero floating versions), `LICENSE`, `RELEASE_NOTES_Vn.md`, and `RELEASE_EVIDENCE.json` pass clean-machine install, corrupt-archive rejection, and sample workflow under provisioned `T025` controls; (g) if release policy names an `M07-F` method (`e.g. T079`), its `T076` receipt is `proven`/`model_checked` on the exact release snapshot. | Never grants `package_release` authority, application `G3` acceptance, `production_adapter_activation`, or `financial_deployment`; never claims a verified compiler without `A09`/soundness proof. |
| **2. Package Release & Lock Admission** (`package_release` / `G4-PACKAGE`) | Producer check: `T035`, `T036`, `T032`, `T044`, `T046`; Consumer lock/cache gate: `T070`, `T071` *(Zero new `wolio publish` CLI; Git tag push is external VCS)* | (a) Valid `wolio.toml` with exact SemVer, `license`, `[language] version`, `[module] path` matching `<lowercase-host>/<owner>/<repo>`, explicit `[modules]` (zero orphans `MODULE-001`/`002`), zero build scripts, zero submodules, zero escaping symlinks, zero stored tokens; (b) `T036` evaluates all `pub` declarations as `export` roots (no `[entrypoint]` required), `WOLIO-LINT-005` `intent` holds on every `pub operation`, `T033` `impact` classifies SemVer compatibility, and `T046` holds `accepted` `POST_REVIEW` disposition (plus `HUMAN_REQUIRED` approval for breaking public changes); (c) any `[assurance] contracts` descriptors pass `T035` closed validation, exact package-owned `bindings`, and acyclic `requires_contracts` digest checks; (d) 100% of exported-root required obligations pass `T032` (`fail=0, unknown=0, not_run=0`) at the tagged commit snapshot; (e) consumer `T070`/`T071` enforces `wolio.lock` schema-2 commit/tag/`source_hash`/`contract_hash`/`dependency_hash`/`assurance_hash` (`WOLIO-PACKAGE-INTEGRITY-001` on moved tag/tamper, `--locked --offline`). | Package pin/cache/signature never auto-adopts `delegated_candidate` defaults, never grants `[capabilities]`, never supplies an independent owner oracle, and removing a package never retires an adopted owner requirement (`S9-04`). |
| **3. Generated Application Acceptance** (`source_acceptance` `G2` + `claim_verification` / `finalize` `G3`) | `T043` (`G2` `apply`), `T044` (`G3` `finalize`) consuming `T025`, `T035`, `T036`, `T032`, `T041`/`T211`/`T313`, `T042`, `T046`, `T047`, `T050`/`T053`, `T309`–`T320`, optional `T075`–`T079` *(Zero human code review)* | (a) Five-way epistemic closure: zero `decision_unresolved`, zero `applicability_undetermined`, zero `WOLIO-ASSURANCE-002` conflicts, valid unexpired/unrevoked `T046` authority at current `authority_epoch`, and single-use `<=24h` `wolio.mutation-approval.v4` if `HUMAN_REQUIRED` fired; (b) complete `T036` required-set coverage including surviving `req_`/`root_`/`obl_` after any symbol/test/manifest deletion (`S9-04`, `S9-12`); (c) 100% of required children across the old+new reverse-closure Global Regression Gate satisfy method-compatible envelopes on the post-Auto-Prune snapshot (`fail=0, disproven=0, unknown=0, not_run=0, blocked=0, stale=0`), including `A01`–`A04` (`valid > 0` with `O != A`), `ANALYZER-001`/`002`/`004`/`006`, `LINT-001`..`006`, Stage 1 + Stage 2 + `cleanup == pass` for reachable V3 external I/O, and `T076`-replayed `A05`–`A09` where required by policy; (d) atomic CAS publication of source + Context Spine v2 (`zero SPINE-001/STALE-001`) + non-empty `limitations`. | `POST_REVIEW` `pending` allows local `G3` `finalize` while blocking `G4`; `G3` never authorizes `G4` distribution, `G5-ADAPTER` live activation, or `G5-FINANCIAL` deployment. |
| **4. Production Adapter Activation** (`production_adapter_activation` / `G5-ADAPTER`) | Toolchain checks: `T025`, `T035`, `T036`, `T032`, `T042`, `T046`, `T306`, `T308`–`T311`, `T316`–`T319`; Live cutover: External operator `G5` *(Concrete vendor adapters stay `EXTERNAL` until owner selection)* | (a) Digest-pinned adapter/WIT/OCI/DDL `Ref` in `wolio.toml` & `providers` policy adopted in `T046` + `HUMAN_REQUIRED` capability/quota token (`T042`), zero floating tags, zero host C-FFI/`dlopen`, zero ambient network/FS/credential escape (`T025`); (b) verified `path_coverage_ref` proving fail-closed `A03`/`A10` guard dominance across **all** commit, retry, fallback, recovery, and actor paths on the same state snapshot; (c) verified linear handle drop (`live_allocations == 0`), checked refinement validation on untrusted inputs (`WOLIO-SECURITY-001`), `Secret<T>` sink redaction, and positive fuel/memory/timeout/connection quotas; (d) passing Stage 1 (`hermetic_schema`) + Stage 2 (`ephemeral_integration`) on pinned service engine/version covering `rejected_before_commit`, `rolled_back`, `rollback_failed` (handle fenced, non-pass), `commit_unknown` (ID preserved), persisted `(schema_id, schema_version, canonical_encoding_hash, migration_rule)`, and `cleanup == pass`; (e) separate external operator `G5` activation grant binding live endpoint/TLS/ACL/DDL/KMS and revocation lease epoch. | Unselected/missing vendor adapter or missing live service/DDL/ACL/operator grant blocks fail-closed (`blocked`/`not_run`/`unknown`); never authorizes `financial_deployment` without the 6 financial pillars. |
| **5. Financial Deployment** (`financial_deployment` / `G5-FINANCIAL`) | Toolchain 6-pillar check: `T036`, `T032`, `T046`, `T047`, `T205`, `T306`/`T307`, `T309`–`T311`, `T320`; Live cutover: External operator `G5` *(Zero universal financial claims)* | (a) Passing `G3` (`generated_application_acceptance`) + passing `G5-ADAPTER` for every reachable DB/ledger/payment/custody/clock adapter on the exact deployment snapshot & `authority_epoch`; (b) all **six Session 7 financial pillars (`ADR-021`)** verified and current: **`policy`** (explicit `H` currency, scale, `RoundingMode`, rate provenance, limits, tenant/jurisdiction, dedup window `H`, PII/audit retention, reconciliation SLA), **`adapter`** (all-path `A10` constraint + restrictive DDL/ACL), **`durable identity`** (`(tenant, namespace, operation_id, payload_digest)`), **`retention rule`** (window `H` + **in-flight session fencing** + payload-mismatch rejection + post-`H` expiry rule), **`isolation rule`** (`Serializable`/row-lock or same-snapshot `CAS` proven on concurrent Stage 2 overdraft/race traces `S7-06`/`S9-11`), and **`independent oracle`** (`O != A` verifying ledger conservation, rounding, auth, dedup, reconciliation); (c) zero unresolved `commit_unknown`, zero `rollback_failed`, verified `Secret<T>`/PII redaction, and read-only migration/replay verification; (d) separate authenticated external operator `G5` deployment authorization for the target production environment. | Compiler exit `0`, `finalize`, or `T074`/`T216`/`T315` release never grants `G5-FINANCIAL`; missing any of the 6 pillars blocks as `unknown`/`not_run`/`blocked` without human code review. |

---

## 6. Six-signal non-sufficiency firewall (`S9-04`)

No gate in §5 (`G2`, `G3`, `G4-PACKAGE`, `G4-TOOLCHAIN`, `G5-ADAPTER`,
`G5-FINANCIAL`, or `G5` `application_deployment`) may open solely because any one—or
even the simultaneous combination—of the following six signals succeeded:

| Insufficient signal | Exact mechanical bound | Why it never opens an industrial gate alone |
|---|---|---|
| 1. `cargo test` pass | Host Rust workspace unit/conformance test suite (`EXECUTION_CONTRACTS` §4) | Tests toolchain implementation crates only; produces zero guest application obligation envelopes, zero `T046` policy authority, zero `A10` production database/adapter enforcement, and zero `G5` operator authority. |
| 2. Compiler pass (`wolio check` / `build` exit `0` / `VerifiedWolioIr`) | `A01` syntax + `A02` static type/set rules + `T050` structural SSA shape (`static_check: "checked"`, `assessment: null`) | Cannot establish dynamic runtime guard coverage (`A03`), behavioral oracle compliance (`A04`), bounded model safety (`A06`), deductive/lowering proofs (`A07`–`A09`), cross-record ledger/isolation enforcement (`A10`), or unresolved business decisions (`T036`). |
| 3. Fuzz pass (`wolio verify --fuzz`) | `A04` finite sampled empirical check (`assessment: "tested"` when `valid > 0` and `O != A`) | Finite sampling is never universal proof (`A07`/`A08`); optional `requires`/`ensures` do **not** run in production (`A03`); single-call fuzzing does **not** prove concurrent database isolation or durable idempotency (`A10`); `valid == 0` is `unknown`. |
| 4. Schema pass (OpenAPI / JSON Schema / Protobuf / SQL DDL / WIT / JSON) | Structural wire/DDL well-formedness (`T035` / `T309` / `T316`) | Structural schema validity is not a behavioral business oracle (`O`) and does not prove all-path constraint dominance, `Serializable`/`CAS` isolation, or fund conservation (`A10`). |
| 5. Critic agrees (`AI Critic` approval / zero Critic counterexamples) | Attributed property synthesis (`C`, `EXECUTION_TRUST_V1`) | `C` is never a universal business oracle, cannot adopt policy (`T046`), cannot self-certify formal proofs (`T076`), cannot substitute for Stage 2 live container integration (`T309`), and is rejected (`S2-02`) if sharing generator lineage or candidate-derived expectations. |
| 6. Generated code looks reasonable (plausibility / clean formatting / human skim / `POST_REVIEW` `accepted`) | Zero technical evidence (`ADR-015`, `ADR-022`) | Human code inspection is forbidden as an acceptance step or fallback; `wolio fmt` proves formatting only; `POST_REVIEW` `accepted` clears business distribution consent only while `T032`/`T043`/`T044`/`L` independently block on any `fail`, `disproven`, `unknown`, `not_run`, `blocked`, or `stale` required child (`S8-06`). |

---

## 7. Twelve mandatory industrial & adversarial acceptance fixtures (`S9-01`–`S9-12`)

These twelve conformance and adversarial fixture designs are mandatory acceptance
requirements across their owning tasks (not claims of already-executed tests while
`T001` remains `BLOCKED` pending owner baseline acceptance). Every scenario must
detect, reject or block mechanically, emit deterministic diagnostics/envelopes,
preserve immutable provenance, and **never** fall back to human code review:

| Fixture ID | Adversarial scenario | Required mechanical detection, envelope status, & gate outcome | Diagnostic / reason | Owning tasks |
|---|---|---|---|---|
| `S9-01` `false_proof` | Corrupted/wrong-theorem certificate, circular lemma DAG, vacuous `requires false` / tautological `ensures true`, raw solver `"unsat"` text without replayable artifact, or `proven` injected into `static`/`review`/`property_fuzz` or lacking `T076` `verifier_receipt_ref` | Static tautology/vacuity rejected; method-status spoofing rejected; `T076` isolated replay fails certificate-validation child (`execution: "fail"`) and keeps theorem `assessment: "unknown"` (never `proven`), blocking `G2`/`G3`/`G4`/`G5` | `WOLIO-CONTRACT-001`, `WOLIO-LINT-003`, `WOLIO-ASSURANCE-003`, `WOLIO-ASSURANCE-001` | `T075`, `T076`, `T078`, `T032`, `T030`, `T044` |
| `S9-02` `stale_proof` | Reusing a previously `T076`-replayed `proven`/`model_checked`/`translation_validation` envelope after a 1-byte source edit, `CheckedWolioIr` / `VerifiedWolioIr` / `.ll` change, VC/model bound change, or compiler/solver/kernel version update | `T075` & `T032` detect `source_ir_digest` / `toolchain` / `input_snapshot` mismatch, populate `invalidated_by` (`source_changed` / `checked_ir_changed` / `toolchain_or_verifier_changed` / `vc_or_model_bounds_changed`), mark `current_for_snapshot: false`, retain immutable historical receipt (`current_eligibility: false`), and block `apply`/`finalize`/release | `WOLIO-ASSURANCE-001` (`evidence_stale`), `WOLIO-STALE-001` | `T075`, `T076`, `T079`, `T032`, `T043`, `T044` |
| `S9-03` `weakened_oracle` | Agent relaxes `property`/`ensures`, derives expected oracle outputs from its own candidate implementation, uses a shared-prompt self-Critic declared independent, submits a vacuous `property` (`where false` / constant `true` / ignored param), or attempts to write the protected oracle store | Protected store write denied (`T025`/`T046`, `WOLIO-SCOPE-001`); vacuous `property` fails `WOLIO-ANALYZER-001`; public contract weakening requires `HUMAN_REQUIRED` (`T033`/`T042`) and invalidates evidence (`oracle_changed`); non-independent oracle rejected (`oracle_state: "non_independent_rejected"` -> `assessment: "unknown"`), blocking `G2`/`G3`/`G4`/`G5` | `WOLIO-SCOPE-001`, `WOLIO-ANALYZER-001`, `WOLIO-ASSURANCE-001` (`oracle_missing`) | `T032`, `T033`, `T042`, `T044`, `T046`, `T312` |
| `S9-04` `deleted_requirement` | Agent or workspace edit deletes `[assurance]` policy/contract pointers in `wolio.toml`, removes an assurance attachment, or deletes a target module/operation without an authenticated `T046` retirement revision | `T035`/`T036` resolve external `T046` anchor independently of checkout files; protected `req_` and `expected` `root_` remain in `required_set_digest` as unresolved/missing implementation, blocking `G2`/`G3`/`G4`/`G5` until implemented or retired via authenticated `H` revision with predecessor lineage | `WOLIO-ASSURANCE-001` (`enforcer_missing`, `evidence_missing`), `WOLIO-ASSURANCE-003` (`input_missing`) | `T035`, `T036`, `T046`, `T032`, `T044`, `T070` |
| `S9-05` `changed_policy` | Authenticated `H` revises business policy in `T046` (e.g. `RoundingMode`, exposure limit, jurisdiction, retention `H`, or revokes/expires a delegation advancing `authority_epoch`) after prior verification passed | `T036` emits new `req_`/`dec_`/`obl_` revisions and `required_set_digest`; `T032` invalidates dependent envelopes (`policy_changed` / `decision_changed` / `default_or_delegation_changed` / `authority_epoch_advanced`), blocks historical receipt reuse, and blocks `G2`–`G5` until re-verified under the new tuple | `WOLIO-ASSURANCE-001` (`evidence_stale`, `authority_missing`), `WOLIO-ASSURANCE-002` (`authority_revoked`), `WOLIO-STALE-001` | `T046`, `T036`, `T032`, `T043`, `T044`, `T074`/`T216`/`T315` |
| `S9-06` `changed_adapter` | Adapter crate/binary, WASI `.wasm`/`.wit` digest, Stage 2 OCI image digest, SQL DDL/ACL/isolation config, or persisted migration rule changes—or agent substitutes a handwritten mock (`with_mock`) after verification | Handwritten mock fails `WOLIO-ANALYZER-006`; WASI mismatch fails `WOLIO-WASI-001`; `T032` marks envelopes stale (`adapter_or_guard_changed` / `schema_or_migration_changed` / `isolation_or_ddl_changed`) and blocks `G3`, `G5-ADAPTER`, and `G5-FINANCIAL` until Stage 1 + Stage 2 + path-dominance re-verify | `WOLIO-ANALYZER-006`, `WOLIO-WASI-001`, `WOLIO-ASSURANCE-001` (`evidence_stale`, `enforcer_missing`) | `T032`, `T309`, `T311`, `T316`, `T318`, `T044` |
| `S9-07` `missing_evidence` | Required obligation has no envelope, Stage 2 live sandbox was skipped, fuzzing had `0` valid cases (`valid == 0`), Docker/WASI/proof-kernel was absent, or guest code printed fake `"pass"` JSON to stdout | Collector ignores guest stdout (`T025`); `T032` fabricates zero runs, keeps `not_run` (unrun stage/tool) and `unknown` (`valid == 0` / missing enforcer/oracle) under strict precedence lattice, and blocks `G2`–`G5` | `WOLIO-ASSURANCE-001` (`evidence_missing`, `stage_not_run`), `Response.class = "verification_failure"` / `"configuration_failure"` / `"unsupported"` | `T032`, `T025`, `T309`, `T043`, `T044`, `T047`, `T074` |
| `S9-08` `unsupported_target` | Request targets non-Linux-x86_64 (in V1–V3), bare-metal/kernel, GPU/tensor compilation, native host C-FFI, higher language version, or missing target capability—or lowering attempts a meaning-changing fallback | Fail-closed rejection before codegen/execution; `T050`–`T053` and `T075`/`T079` forbid meaning-changing lowering fallbacks and reject target capability/triple mismatches, leaving build/release gates `blocked`/`not_run` | `WOLIO-FEATURE-001`, `WOLIO-ASSURANCE-003` (`feature_unsupported`), `Response.class = "unsupported"` | `T004`, `T035`, `T047`, `T050`–`T053`, `T075`, `T079`, `T316`–`T319` |
| `S9-09` `commit_unknown` | Post-commit-attempt timeout, disconnect, or actor/process crash before durable confirmation; candidate attempts to map timeout to `PaymentFailed`, mint a new random retry UUID, or report `committed` `pass` | `T311`/`T320` record `commit_unknown`, preserve exact `(tenant, namespace, operation_id, payload_digest)`, reject failure rewrites and fresh random retry IDs, keep envelope `status.assessment = "unknown"` until durable reconciliation + independent oracle verification, and block `G3`/`G5-ADAPTER`/`G5-FINANCIAL` | `WOLIO-ASSURANCE-001` (unresolved `unknown` financial outcome), `Response.class = "verification_failure"` | `T311`, `T320`, `T032`, `T044` |
| `S9-10` `recovery_ambiguity` | Crash/fault leaves mixed `T046` policy/manifest activation, mixed `T043` journal / Context Spine v2 files, poisoned `rollback_failed` handle (`T311`), unconfirmed `T025`/`T309` janitor teardown, or unversioned persisted replay bytes | Mixed `T046`/`T043` states deny eligibility while preserving user edits; `rollback_failed` fences handle (`fail`/`unknown`); teardown error -> `fail` and ambiguous cleanup -> `unknown`; unversioned replay -> `unknown`/`blocked`; all block affected `G1`–`G5` gates without human code review | `WOLIO-STALE-001`, `WOLIO-SPINE-001`, `WOLIO-ASSURANCE-001` | `T025`, `T043`, `T046`, `T309`, `T311`, `T032` |
| `S9-11` `concurrency_race` | Concurrent locally-balanced debits (`80` & `30` from `100`) or unfenced in-flight duplicate retries under weak DB isolation; concurrent actor mailbox/`ask`-timeout/restart ordering race; or concurrent user edit / epoch revocation during `apply`/commit | Stage 2 concurrent harness (`T309`/`T311`) & optional `T077` catch overdraft/double-post (`fail`/`disproven`, or `unknown` if isolation/fencing undeclared); `T320` enforces FIFO mailbox, virtual-clock trace replay, late-reply discard, and `Reply<R>` invalidation; `T043` CAS + `T025`/`T046` epoch broker abort stale/revoked commits | `WOLIO-STALE-001`, `WOLIO-SCOPE-001`, `WOLIO-ASSURANCE-001`, `ActorError::Timeout` | `T311`, `T309`, `T320`, `T043`, `T046`, `T025`, `T032`, `T077` |
| `S9-12` `agent_obligation_deletion` | Agent tries to erase an obligation via deleting `pub` ops/refinements/`errors`/`effects`/tests, deleting `[assurance]` pointers, adding `#[allow]`/`nolint` or swallowed `Err -> Ok(const)`, abusing Auto-Prune, or targeting protected `obl_`/`req_` files in MCTS repair | Protected `req_`/`obl_` stores unaddressable (`WOLIO-SCOPE-001`); deleted symbols/tests leave `obl_` unresolved in `T036`/`T075` (`WOLIO-ASSURANCE-001`), trigger `HUMAN_REQUIRED` (`T033`/`T042`) and `T032` missing-test/closure failure; Auto-Prune preserves all bounds/effects/faults/`obl_`; suppression/swallowing fails `ANALYZER-001`/`002`; failed MCTS branch rolls back atomically in `T044` | `WOLIO-SCOPE-001`, `WOLIO-ANALYZER-001`, `WOLIO-ANALYZER-002`, `WOLIO-ASSURANCE-001` | `T036`, `T032`, `T033`, `T042`, `T044`, `T046`, `T075` |
