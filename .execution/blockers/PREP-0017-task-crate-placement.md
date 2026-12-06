# PREP-0017 — Konflik scope crate pada task self-contained

Tanggal: 2026-12-05. Ditemukan dalam Sesi 2 `WOLIO-BLUEPRINT-RESTRUCTURE`,
panduan versi 2. Catatan konflik preparation; bukan hasil implementasi dan
tidak mengubah live task status.

## Sumber yang bertentangan

[IMPLEMENTATION_SPECIFICATION_V1 §2](../../.blueprint/03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)
menetapkan unified middle-end `crates/wolio-semantic` dengan submodules
`resolver`, `types`, `graph`, `contracts`, `effects`, `analyzer`. V3 memperluas
14-crate DAG yang sama di
[IMPLEMENTATION_SPECIFICATION_V3 §2](../../.blueprint/03-implementation/IMPLEMENTATION_SPECIFICATION_V3.md).

Scope task aktif yang tidak konsisten:

| Task/sumber persis | Teks aktif | Konflik dengan implementation owner |
|---|---|---|
| [T070, metadata Bounded areas](../../.blueprint/04-tasks/T070-git-resolution-lock.md) | `resolver (crates/wolio-resolver)` | Resolver adalah submodule `crates/wolio-semantic`, bukan crate terpisah. |
| [T306, Scope / In scope](../../.blueprint/04-tasks/T306-opaque-secret-validation-provenance.md) | `checks in wolio-types, wolio-effects, and wolio-analyzer` | Ketiga pass adalah submodule `wolio-semantic`; konteks task sendiri juga menyebut unified paths. |
| [T310, Scope / In scope](../../.blueprint/04-tasks/T310-linear-resource-modifies-old-snapshots.md) | `Entry snapshot evaluation of old(expr) in wolio-contracts and wolio-runtime` | Contract analysis ada di submodule `wolio-semantic::contracts`; runtime evaluation tetap `wolio-runtime`. Tidak ada crate `wolio-contracts` pada DAG aktif. |

## Dampak dan penyelesaian yang diperlukan

Mengikuti path task secara literal dapat menciptakan crate di luar DAG atau
implementasi semantic kedua. Sesuai DOCUMENT_AUTHORITY §3 dan EXECUTION_CONTRACTS
§2, keputusan implementasi yang bergantung pada scope yang bertentangan dihentikan
sampai amendemen; sesi ini hanya melanjutkan audit/desain independen. Task belum
dimulai; status aktual tidak diubah di catatan ini.

Usulan amendemen Sesi 10/11: reconcile seluruh self-contained crate paths dengan
implementation owner, cari pola yang sama pada affected tasks, dan validasi DAG
serta language behavior tetap. Ini kandidat perbaikan dokumentasi, bukan izin
memilih salah satu aturan aktif atau mengedit sebagian scope pada sesi desain.

Pointer non-konflik semantik yang juga perlu dibersihkan: T205 Out of scope masih
menyebut `Bounded for loop checking and execution (T206)`, sedangkan T206 secara
eksplisit memiliki active stream contract dan legacy filename. Pointer itu perlu
ditulis ulang sebagai stream ownership; ia tidak mengaktifkan loop syntax.

Lihat [laporan Sesi 2](../reports/PREP-0017.md) untuk boundary/authority dan
migration proposal. Penggantian aturan aktif perlu tercatat dalam satu amendemen
konsisten; laporan ini tidak menyatakan konflik sudah diselesaikan.

## Resolution addendum — Session 10, 2026-12-05

The original occurrences above are preserved as the discovery record. ADR-014
C10-07 and PREP-0025 reconcile the exact affected task scopes in the revision-3.0
documentation candidate: unified wolio-semantic submodules, runtime kept separate,
M02 declarative clauses permitted and static set checks not_run until T031.
T205 points to finite streams. This closes the documented textual conflict only;
it does not accept a baseline, change Tnnn status or validate an implementation.
