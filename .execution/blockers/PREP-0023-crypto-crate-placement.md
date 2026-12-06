# PREP-0023 — Konflik scope crate pada T307 crypto (Sesi 8)

Tanggal: 2026-12-05. Ditemukan saat Sesi 8 `WOLIO-BLUEPRINT-RESTRUCTURE`,
panduan versi 2. Catatan konflik preparation; tidak mengubah live task status
dan bukan hasil implementasi.

## Sumber yang bertentangan

| Sumber aktif | Teks | Konflik |
|---|---|---|
| [T307 Scope / In scope](../../.blueprint/04-tasks/T307-std-crypto-module.md) | `std::crypto` resolution, typing, `Secret::Use` effect checking in `wolio-resolver`, `wolio-types`, and `wolio-effects`; runtime/codegen hooks | [IMPLEMENTATION_SPECIFICATION_V3 §2](../../.blueprint/03-implementation/IMPLEMENTATION_SPECIFICATION_V3.md) menetapkan unified `crates/wolio-semantic` dengan submodules `resolver`, `types`, `effects`, `graph`, `analyzer`; tidak ada tiga crate semantic terpisah pada DAG aktif. |
| [T307 Bounded areas](../../.blueprint/04-tasks/T307-std-crypto-module.md) | ``crates/wolio-semantic (submodules resolver, types, effects), crates/wolio-runtime, crates/wolio-codegen`` | Scope prose dan self-contained context menggunakan nama legacy crate di bagian implementasi; path yang berbeda dapat menghasilkan semantic model kedua atau crate di luar DAG. |

## Dampak dan disposisi

Mengikuti scope legacy secara literal dapat membuat `std::crypto`, `Secret::Use`,
atau `WOLIO-EFFECT-001` terpisah dari owner unified semantic. Mengikuti unified
owner dengan mengedit T307 saja juga akan meninggalkan aturan aktif yang
bertentangan. Sesuai `DOCUMENT_AUTHORITY §3` dan `EXECUTION_CONTRACTS §2`,
keputusan implementasi yang bergantung pada path ini dihentikan sampai amendemen.
Vertical-slice audit dan crypto boundary design tetap dapat berlanjut secara
independen; tidak ada task dimulai.

Sesi 10/11 harus menyelaraskan seluruh occurrence T307 (scope, self-contained
context, implementation specification, task index bila diperlukan) dengan satu
owner `crates/wolio-semantic`, memeriksa occurrence serupa pada T304–T308, dan
menjaga dependency T306 → T307 → T308 serta diagnostic/evidence ownership.
Amendemen harus memuat old/new rule, alasan, compatibility, fixture/task impact,
dan tidak mengubah arti `WOLIO-SECURITY-001` atau `WOLIO-EFFECT-001`. Laporan ini
tidak menyelesaikan konflik secara parsial dan tidak memilih path implementasi.

## Resolution addendum — Session 10, 2026-12-05

The original occurrences above are preserved as the discovery record. ADR-014
C10-07 and PREP-0025 reconcile the exact affected task scopes in the revision-3.0
documentation candidate: unified wolio-semantic submodules, runtime kept separate,
M02 declarative clauses permitted and static set checks not_run until T031.
T205 points to finite streams. This closes the documented textual conflict only;
it does not accept a baseline, change Tnnn status or validate an implementation.
