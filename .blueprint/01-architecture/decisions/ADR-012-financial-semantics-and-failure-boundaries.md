# ADR-012 — Financial values, transaction outcomes, and recovery boundaries

**Status:** Proposed for owner acceptance with the next baseline review  
**Date:** 2026-12-03

## Context

`Decimal` already provides deterministic signed 128-bit fixed-scale arithmetic
(scale 6) and explicit rounding. V3 also provides resource frames and rollback
for adapters that support them. Those primitives do not, by themselves, identify
a currency, enforce a ledger invariant, or tell an application what a lost
connection means after a commit attempt. A banking workflow needs those boundaries
without turning business policy into compiler keywords or promising universal
rollback and exactly-once delivery.

## Decision

1. `Decimal` keeps its existing meaning and literals. It is a unitless numeric
   value with six fractional digits; there is no implicit currency or conversion.
   A monetary boundary uses an application or library nominal wrapper/record that
   carries a currency identifier and an explicit policy (`minor_unit_scale` in
   `0..=6` and `RoundingMode`). A `Money` keyword or universal currency table is
   not added. Different currencies or policies require an explicit conversion
   operation and rate/provenance supplied by the application or adapter.
2. A ledger batch that claims balanced accounting must be enforced in production
   by a named database/adapter constraint or mandatory runtime guard before the
   transaction commits. Refinements, `requires`/`ensures`, and fuzz samples over
   individual values do not prove debit/credit balance. If no production enforcer
   is present, the obligation is `unknown` and its gate is blocked.
3. `transaction(handle)` is resource-local. It is available only when the
   resource adapter declares a checkpoint, commit, and rollback scope. `Err` and
   runtime faults roll back within that scope; an adapter rollback failure is a
   distinct failed/unknown outcome and is never reported as success. Direct
   network, filesystem, clock, WASI, and actor-send effects are rejected inside a
   transaction by default. A future adapter may provide an explicitly declared
   deferred or compensating effect, but no language keyword or universal rollback
   guarantee is introduced here.
4. Financial outcomes are distinguished as `rejected_before_commit`, `rolled_back`,
   `rollback_failed`, `committed`, and `commit_unknown`. A timeout or lost response
   after a commit attempt is `commit_unknown` until reconciliation determines the
   durable result; it is not payment failure. These outcomes are adapter/evidence
   classifications and may be carried by application-defined error enums.
5. A retry or deduplication claim requires an operation identity, namespace, and
   explicit retention/validity interval. The durable adapter/ledger records the
   identity with the commit result. A crash before a response triggers lookup or
   reconciliation by that identity; actor restart does not cancel an external
   effect, resend a message, or create an exactly-once guarantee.
6. Persisted records and replay bind a schema identifier, schema version, canonical
   encoding hash, and an explicit migration/replay rule. Stable field names alone
   do not make old data safe. Language version, protocol schema, runtime ABI, and
   persisted-data format have separate compatibility scopes; automatic migration
   is not claimed.

## Consequences

The smallest implementation uses existing nominal types, `Decimal`, `RoundingMode`,
`Result`, resource adapters, transaction frames, and evidence records. T205 owns
numeric boundaries; T310/T311 own resource and transaction mechanics; T308/T309
own effect and adapter boundaries; T320 owns actor crash/restart semantics. No
new keyword, mandatory outbox service, idempotency service, or currency registry
is allocated. Jurisdiction, currency set, conversion rates, retention periods,
and business retry policy remain owner/application inputs.

## Worked arithmetic

`Decimal::from_scaled(1005, 3)` is `1.005000`. A policy with two minor units
rounds it to `1.00` under `HalfEven` and `1.01` under `HalfUp`; the policy must
select the mode explicitly. A 19.99 amount multiplied by a 7.5% rate gives
`1.499250` before a two-decimal monetary policy rounds it to `1.50`. Neither
calculation supplies a currency identity or proves a ledger balance.

## Authority and compatibility

This ADR is reflected in `CORE_V2`, `CORE_V3`, `CONTRACT_DESIGN`,
`EVIDENCE_MODEL`, `INTERFACE_CONTRACTS`, the V2/V3 baselines, the financial task
contracts, and the acceptance matrix. It does not change the Decimal scale,
existing syntax, language/protocol version numbers, or owner baseline status.
