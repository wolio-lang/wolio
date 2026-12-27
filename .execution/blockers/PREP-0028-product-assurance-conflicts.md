# PREP-0028 — Konflik dan batas interpretasi produk

2026-12-08. Temuan dokumentasi Sesi 1; bukan ledger status Tnnn.
Tidak ada resolusi semantik yang diadopsi. Audit independen dapat berlanjut;
keputusan implementasi yang bergantung pada konflik harus menunggu amendemen.

## C28-01 — Closed variants tidak menentukan legalitas transisi

Sumber persis:

- [ADR-010, Nominal Refinement Types Preventing Data Workarounds](../../.blueprint/01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md)
  menyatakan: “It is impossible to manufacture fake variants or bypass
  state-machine transitions without triggering an immediate compile-time type
  rejection (`WOLIO-TYPE-001`).”
- [CORE_V1, Types, Nominal Refinements, and Values](../../.blueprint/02-specifications/language/CORE_V1.md)
  mengizinkan constructor variant enum yang dideklarasikan dan exhaustive match;
  tidak menetapkan relasi legalitas transisi domain antar dua nilai valid.
- [EXTENSION_BOUNDARIES, penutup register revision 3.0](../../.blueprint/02-specifications/EXTENSION_BOUNDARIES.md)
  menyatakan: “closed enum/schema/sandbox is not transition legality.”

Counterexample konseptual: enum `Pending`, `Paid`, `Refunded` membatasi bentuk
nilai. Fungsi yang langsung menghasilkan `Refunded` untuk input `Pending` tetap
menggunakan variant sah; type membership sendiri tidak mengikat pembayaran
sebelumnya. Ini bukan fixture Wolio yang dieksekusi. Batas umum ADR-011 sudah
menolak universal correctness, tetapi tidak menyediakan enforcer transisi yang
hilang pada klaim spesifik ini.

Usulan resolusi: batasi kalimat ADR-010 pada variant/type membership; nyatakan
legalitas transisi membutuhkan obligation relasional dan enforcer yang disebut
eksplisit. Alternatif lebih kuat membutuhkan desain transition contract,
semantics, verifier/guard dan fixtures tersendiri, bukan inferensi dari enum.
Rekonsiliasi ADR-010, model/contract, acceptance dan task terdampak dalam sesi
amendemen; jangan menambah penolakan TYPE-001 tanpa aturan bahasa.

## C28-02 — Jumlah forward reservation tidak sinkron

- [CORE_V1, Reserved words](../../.blueprint/02-specifications/language/CORE_V1.md)
  menetapkan 38 kata forward-reserved: V2 14, V3 21, retired 3.
- [IMPLEMENTATION_SPECIFICATION_V1, tabel crate wolio-lexer](../../.blueprint/03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)
  menyebut “V2/V3 forward-reserved keywords (35)”.

35 bisa berarti hanya V2+V3 aktif; baris itu tidak menyebut tiga retired words
atau total 38 sehingga handoff lexer berisiko berbeda. Ini drift spesifikasi
implementasi, bukan bukti bug lexer karena lexer belum ada.
Usulan: amendemen terkoordinasi menjelaskan 35 aktif + 3 retired = 38 reserved,
merujuk daftar tunggal CORE_V1 serta acceptance retired-word rejection T002.
Audit tidak memilih daftar implementasi atau mengedit contract T002.

## C28-03 — Strict no-review versus POST_REVIEW: keputusan produk terbuka

Ini ketegangan requirement baru dan ambiguity, bukan temuan bahwa blueprint
secara eksplisit mewajibkan human code review.

- Instruksi pemilik Sesi 1 melarang manusia memeriksa source/diff/implementasi;
  authority manusia terbatas pada bisnis, policy, risiko dan operasi.
- [APPROVAL_MATRIX_V1 §5](../../.blueprint/02-specifications/protocol/APPROVAL_MATRIX_V1.md)
  meminta owner accepted/rejected disposition untuk POST_REVIEW sebelum release.
- [ASSURANCE_PROTOCOL_V4, Publication](../../.blueprint/02-specifications/protocol/ASSURANCE_PROTOCOL_V4.md)
  mengikat disposition pada protected state dan menyebut “Routine internal
  implementation repair needs no human code review.”
- [T044](../../.blueprint/04-tasks/T044-repair-finalize-review-analyzer.md)
  mempertahankan owner disposition; [T073](../../.blueprint/04-tasks/T073-language-server.md)
  menyebut “reviewed workspace edit” pada rename tanpa menjelaskan jenis reviewer.

Existing no-routine-review lebih lemah daripada larangan absolut sesi ini.
Tidak diasumsikan bahwa semua review berarti code review atau bahwa semua
disposition boleh dibuang. Usulan utama: manusia menerima konsekuensi bisnis
public boundary, distribusi, capability dan biaya; mesin menerima implementasi,
termasuk rename. Tetapkan payload bisnis dan technical gate terpisah serta
uji penolakan permintaan source/diff review. Alternatif: hilangkan owner
disposition untuk tambahan publik yang sudah didelegasikan, melalui amendemen
authority/delegation yang eksplisit. Pilihan belum diadopsi dan ledger lama utuh.

## Konflik terdahulu tetap terbuka

[PREP-0027 D12-02](PREP-0027-final-audit-conflicts.md) mengikat ordinary-mode
`std::math::clamp` pada fuzz-only CONTRACT-002. Usulan paket resolusi dan daftar
owner ada pada sumber tersebut. Sesi ini tidak memilih signature, diagnostic,
guard produksi atau mode baru. Resolusi kandidat konflik PREP-0017/0020/0023/0026
tidak dibuka ulang hanya karena teks discovery historis masih ada.

Gap formal-methods dan implementation belum ada bukan konflik dua aturan.
Baseline-acceptance revision 2.1 pending versus candidate 3.0 merupakan
perbedaan yang sudah dinyatakan, bukan izin untuk menerima baseline otomatis.

## Session 2 resolution addendum — C28-03 (2026-12-09)

[ADR-015](../../.blueprint/01-architecture/decisions/ADR-015-business-authority-and-machine-trust.md)
S2-01/02 explicitly adopts the proposed business-only POST_REVIEW interpretation
within the candidate. Owner disposition remains protected and keeps existing
pending/rejected G4/baseline blocking, but concerns distribution/compatibility/
exposure/cost/operational consequences; no human source/diff/implementation review.
Acceptance remains machine-enforced, and accepted business disposition cannot
waive failed/unknown/not_run checks. Protocol, approval/evidence/trust, T044/T046/
T047 and T073 wording are coordinated; S2-06/08/09/11 are expected regression
fixtures, not executed evidence. No automatic delegated review clearance is added.

This resolves C28-03's product ambiguity at candidate-design level without claiming
owner baseline acceptance or deleting this discovery history. C28-01, C28-02 and
inherited D12-02 remain unresolved and dependent decisions still stop.

## Session 6 reconciliation addendum — C28-01 and C28-02 (PREP-0044, 2026-12-27)

- **C28-01 (RESOLVED at candidate-design level):** Added an explicit scope
  clarification to [ADR-010](../../.blueprint/01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md)
  Safeguard #4 aligning it with `CORE_V1`, `EXTENSION_BOUNDARIES`,
  `ASSURANCE_MODEL` §6, and `SEMANTIC_OBLIGATION_MODEL` §2: closed algebraic
  variants and `WOLIO-TYPE-001` statically enforce variant/type membership only;
  domain state-transition legality requires an explicit `state-transition`
  obligation (`obl_`) and its named enforcer. No new `WOLIO-TYPE-001` language
  rule or silent semantic invention was introduced.
- **C28-02 (RESOLVED at candidate-design level):** Updated
  [IMPLEMENTATION_SPECIFICATION_V1](../../.blueprint/03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md)
  (`crates/wolio-lexer` row) from `(35)` to `(35 active V2/V3 + 3 retired = 38 per CORE_V1.md)`,
  matching the canonical list in `CORE_V1.md` and `T002`.
- **D12-02 (REMAINS OPEN):** The `T304` `std::math::clamp` ordinary-mode fault
  versus fuzz-only `WOLIO-CONTRACT-002` conflict in
  [PREP-0027-final-audit-conflicts.md](PREP-0027-final-audit-conflicts.md) is
  intentionally left `OPEN` because resolving it requires a coordinated V3
  language/standard-library semantic choice rather than summary cleanup.
  Dependent V3 `T304` implementation decisions remain stopped; V1 design and
  Session 7 runtime-boundary design are not silently inventing `clamp` behavior.
