# PREP-0020 — Konflik staging clause dan scope crate pada command owners

Tanggal: 2026-12-05, Sesi 5 `WOLIO-BLUEPRINT-RESTRUCTURE`, panduan versi 2.
Catatan konflik dokumentasi aktif; tidak mengubah status implementasi.

## Sumber persis dan dampak

| Sumber aktif | Teks | Konflik |
|---|---|---|
| [T031 Scope / In scope](../../.blueprint/04-tasks/T031-errors-effects-dependencies.md) | `Well-formedness of errors, effects, dependencies and intent clauses (replacing M02's WOLIO-FEATURE-001 rejection for M03 contract clauses)` | [CORE_V1 Milestone staging](../../.blueprint/02-specifications/language/CORE_V1.md), [INTERFACE CLI and output](../../.blueprint/02-specifications/INTERFACE_CONTRACTS.md) dan [T024 Self-contained context](../../.blueprint/04-tasks/T024-interpreter-run.md) secara eksplisit mengizinkan clauses itu di M02, dengan static set verification not_run sampai T031. Mengimplementasi penolakan M02 melanggar amendment aktif. |
| [T308 Scope / In scope](../../.blueprint/04-tasks/T308-capability-gated-time-fs-net.md) | `checking operation effects [...] against allowed_effects in wolio-effects`; `Resolving, type-checking, and executing ... in wolio-resolver, wolio-types, and wolio-runtime` | [Implementation V3 §2](../../.blueprint/03-implementation/IMPLEMENTATION_SPECIFICATION_V3.md) menetapkan unified `crates/wolio-semantic` dengan submodules resolver/types/effects/graph; runtime tetap crate terpisah. Konteks task T308 sendiri juga menunjuk unified paths. Scope lama dapat menimbulkan crate/semantic model kedua. |

T308 menambah exact occurrence pada keluarga konflik placement yang sudah dicatat
[PREP-0017](PREP-0017-task-crate-placement.md); catatan lama tidak diubah.
T031 adalah sisa staging prose yang perlu dihapus/diselaraskan, bukan usulan
mengembalikan penolakan clauses di M02. Status task tetap hanya di task-status.

## Disposisi yang diperlukan

Sesuai DOCUMENT_AUTHORITY §3 dan EXECUTION_CONTRACTS §2, keputusan implementasi
yang bergantung pada aturan staging/placement bertentangan dihentikan sampai
amendemen. Tidak ada task implementasi yang dimulai. Audit/desain diagnostic
independen di [PREP-0020](../reports/PREP-0020.md) berlanjut dengan batas yang
ditunjukkan, tanpa mengedit authority sebagian.

Sesi 10/11 harus menyelaraskan scope T031 dengan CORE_V1/INTERFACE/T024,
menyamakan seluruh path T308 dengan implementation owner, memeriksa occurrence
serupa pada affected task contracts, dan memvalidasi staging M01/M02/M03 serta
crate DAG. Proposed diagnostic/CLI schema tidak menyelesaikan konflik ini sendiri.

## Resolution addendum — Session 10, 2026-12-05

The original occurrences above are preserved as the discovery record. ADR-014
C10-07 and PREP-0025 reconcile the exact affected task scopes in the revision-3.0
documentation candidate: unified wolio-semantic submodules, runtime kept separate,
M02 declarative clauses permitted and static set checks not_run until T031.
T205 points to finite streams. This closes the documented textual conflict only;
it does not accept a baseline, change Tnnn status or validate an implementation.
