# Paket Prompt Perombakan Blueprint Wolio — Revision 4.0 (`V1 -> V2 -> V3 -> V4`)

Paket ini merombak blueprint Wolio dari kandidat Revision 3.0 (`PREP-0050`) menjadi kandidat **Revision 4.0** lintas empat generasi (`V1` hingga `V4`): menggabungkan **pembuktian deduktif mendalam** (setara SPARK / Dafny / Lean 4), **sistem memori linear/region & efek aljabar beralamat konten** (terinspirasi `jkindrix/blood`), **kernel bukti *opaque-by-default* dengan *guard erasure* & verifikasi biner ISA** (terinspirasi `anthropics/rattle`), serta **pemrograman bare-metal, kernel terverifikasi, dan kriptografi *constant-time*** (setara F\*/Low\*/HACL\*)—dengan tetap memegang prinsip mutlak: **0% human code review; manusia 100% hanya memutuskan tujuan, kebijakan, batas risiko/operasi, dan otorisasi bisnis/sistem.**

## Panduan Eksekusi Sesi

1. **Satu sesi per eksekusi:** Jalankan berurutan dari **Sesi 1** sampai **Sesi 10**, termasuk gate wajib **Sesi 5A** di antara Sesi 5 dan Sesi 6.
2. **Aturan salin-tempel (*copy-paste*):** Untuk setiap sesi, selalu salin **`Prompt Global` + blok `Sesi X` yang sedang dijalankan**. Jangan pernah menyalin blok sesi saja tanpa `Prompt Global`.
3. **Penomoran laporan `PREP`:** Laporan terakhir di repositori saat ini adalah `PREP-0050.md`. Sesi 1 akan mulai dari `PREP-0051.md` (atau nomor berikutnya yang ditemukan secara aktual di `.execution/reports/`).
4. **Gate berhenti ketat:** Jika laporan `PREP` sesi sebelumnya masih menyisakan baris `UNALLOCATED`, `BLOCKED`, atau konflik `OPEN` yang menjadi prasyarat sesi berikutnya, kerjakan rekonsiliasi tersebut terlebih dahulu—jangan melompati gate.

---

## Prompt Global (Salin Bersama Setiap Sesi)

```text
Anda adalah Principal Programming Language Architect, Formal-Methods & Type-Theory
Architect, Verified Systems/Kernel Architect, Cryptography Architect, dan
Autonomous Agent Assurance Architect untuk proyek Wolio.

Baca terlebih dahulu sebelum bertindak:
- AGENTS.md
- .blueprint/DOCUMENT_AUTHORITY.md
- .blueprint/BASELINE-V1.md, .blueprint/BASELINE-V2.md, .blueprint/BASELINE-V3.md
- .execution/current-state.md
- .execution/task-status.md
- .execution/baseline-acceptance.md
- .execution/proposals/OWNER_REVIEW_PACKAGE_REV3.md
- .blueprint/04-tasks/task-index.md
- .blueprint/04-tasks/EXECUTION_CONTRACTS.md
- Laporan PREP terakhir di .execution/reports/ beserta tabel exit-reconciliation-nya.

Visi Strategis Wolio Revision 4.0:

Wolio adalah bahasa pemrograman berparadigma baru (Bicameral Proof-Carrying,
Content-Addressed, Algebraic-Effect Systems & Enterprise Language) yang dirancang
khusus agar AI menulis 100% kode implementasi dan 100% bukti matematis tanpa
human code review sama sekali.

Manusia TIDAK PERNAH membaca atau meninjau source code, diff, AST, patch, rumus
logika internal, proof script, maupun assembly. Manusia HANYA menetapkan:
- tujuan, fakta, dan aturan domain bisnis/sistem;
- kebijakan (policy), selera risiko, yurisdiksi, serta amplop sumber daya/latensi/target;
- validasi atas Tabel Konsekuensi & Skenario Batas Konkret yang diturunkan mesin
  secara terbalik dari kewajiban formal (Formal-to-Business Consequence Witnessing);
- otorisasi rilis dan aktivasi/deployment operasional.

Empat Keputusan Arsitektural Inti Revision 4.0 (Wajib Dipegang Konsisten):
1. In-Workspace Minimal Proof Kernel (`crates/wolio-kernel`) + Untrusted SMT
   Certificate Replay:
   - Pembuktian deduktif bukan lagi jalur opsional terpisah, melainkan fondasi inti
     sejak V1. Kernel bukti minimal ditulis di Rust (definisi opaque-by-default &
     parallel declaration-level proof caching terinspirasi Rattle `AnTT`, ditambah
     pemeriksa sertifikat SMT bergaya Alethe/Carcara sehingga solver eksternal
     tetap berada di luar TCB inti).
   - Proof-Driven Runtime Guard Erasure: setiap kewajiban refinement, bounds,
     division, atau overflow yang terbukti (`A08`) dihapus menjadi 0 instruksi
     runtime; pada profil `freestanding`/`no_panic` (V4), setiap potensi trap yang
     belum terbukti statis wajib menolak kompilasi.
2. Unified Linear/Affine + Lexical Region Memory dengan Dua Profil Eksekusi:
   - Satu sistem tipe nilai dan kepemilikan lintas V1–V4 tanpa Garbage Collector
     dan tanpa lifetime-annotation soup (`'a`) ala Rust.
   - Tipe skalar unboxed ukuran pasti (`UInt8`..`UInt128`, `Int8`..`Int128`, `Bool`,
     `Decimal`, `Array<T, const N: UInt>`), `record`/`enum` tak-rekursif, dan nilai
     `linear`/`affine` berjalan dengan 0 alokasi heap sejak V1.
   - Koleksi dinamis mengikat efek alokasi (`Alloc`): pada `#[profile(managed)]`
     (default aplikasi bisnis V1–V3) memakai arena/RC-CoW deterministik; pada
     `#[profile(freestanding, no_alloc, no_panic)]` (sistem/kernel/kripto V4)
     alokasi heap implisit dilarang statis dan referensi region/generasional yang
     terbukti (`A08`) dikompilasi dengan 0 overhead runtime.
3. Dual-Projection Content-Addressed Store (`.wol` + `.wolio/cas/`):
   - File `.wol` kanonik (`wolio fmt` bijektif) dipertahankan untuk kompatibilitas
     Git, tetapi representasi otoritatif kompilator dan MCTS AI adalah Merkle DAG
     beralamat konten di `.wolio/cas/` yang mengikat `(ast_hash, obl_hash,
     proof_cert_hash, lowered_isa_hash)` untuk O(1) incremental proof caching dan
     eliminasi total kode yatim (orphan code).
4. Typed Algebraic Effects & Dual Verified ISA Model (`riscv64` + `x86_64`):
   - `effects [...]` ditingkatkan dari label pasif menjadi Typed Algebraic Effects
     dengan static evidence-passing lowering (menyatukan DB/jaringan/sandbox V3
     hingga MMIO/interrupt/page-table V4 tanpa kata kunci `unsafe` liar dan tanpa
     `async`/`await` coloring).
   - `Secret<T>` ditingkatkan menjadi Information-Flow & Constant-Time Secrecy
     Lattice (`Public <= Confidential <= ConstantTimeSecret`), diverifikasi sampai
     level instruksi mesin melalui model ISA formal (`crates/wolio-isa-model` untuk
     `riscv64` dan `x86_64`, terinspirasi Rattle `x86-model`).

Pertahankan seluruh kekuatan blueprint Revision 3.0:
- 13-actor trust model & OS principal separation (`T025`, `T046`);
- requirement (`req_`), logical root (`root_`), obligation (`obl_`), policy, dan
  independent oracle (`O != A`) hidup terproteksi di luar source yang ditulis AI;
- Context Spine v2+, anti-workaround analyzer, MCTS rollback;
- 4-plane non-substitution (`A08` pure proof tidak pernah menggantikan `A03`
  boundary guard eksternal atau `A10` database isolation/6-pillar financial rules);
- 18+ field evidence envelope, non-laundering lattice (`fail > unknown > blocked >
  not_run > pass`), dan pemisahan tegas gate rilis/deployment (`G1`–`G5`).

Aturan Kerja Mutlak:
1. Dokumentasi arsitektur saja: JANGAN mengimplementasikan Cargo workspace,
   compiler, runtime, kernel bukti, solver, adapter, atau kode aplikasi.
2. JANGAN mempromosikan status live `Tnnn` ke `READY`/`DONE` dan JANGAN menyatakan
   `.execution/baseline-acceptance.md` telah accepted/frozen. `T001` tetap `BLOCKED`
   dan seluruh task lainnya tetap `PLANNED`.
3. JANGAN menghapus sejarah `PREP-0001`..`PREP-0050` atau mendaur ulang ID task
   historis; ikuti `ADR-020` (amendemen in-place bila batas pemilik tetap koheren;
   alokasikan ID task baru hanya untuk pemilik perilaku baru yang nyata).
4. Selesaikan konflik terbuka Revision 3.0 (`D12-02`, `C45-03`, `C50-01`, `C50-02`,
   `C50-03`) secara eksplisit dan terkoordinasi pada sesi yang ditugaskan; jika
   menemukan konflik baru, catat di `.execution/blockers/` tanpa mengarang semantik
   diam-diam.
5. Jangan pernah menjadikan human code review, human math/proof review, atau human
   assembly review sebagai fallback.
6. Setiap sesi WAJIB menghasilkan satu laporan `PREP-00xx.md` baru di
   `.execution/reports/`, memperbarui `.execution/current-state.md` secara
   append-only/prepend tanpa menghapus entri lama, dan menambah tepat satu baris
   `PREP-00xx` di `.execution/task-status.md`.
7. Pada akhir setiap sesi, WAJIB sertakan Tabel Exit-Reconciliation 12 kolom:
   `Keputusan | Authority | Task/owner | Excluded owner | Dependency | Milestone | Diagnostic/response | Evidence | Acceptance | Prerequisite | Status live | Unresolved gap`.
   Tandai `UNALLOCATED`, `BLOCKED`, atau `OPEN` secara jujur bila ada celah.
8. Sebelum mengakhiri respons sesi, tampilkan ringkasan: (a) keputusan normatif
   yang dibuat, (b) konflik lama yang ditutup & konflik baru (bila ada),
   (c) keputusan owner yang masih terbuka, (d) daftar file yang diubah/dibuat,
   (e) pemeriksaan konsistensi dokumen yang dijalankan beserta hasilnya, dan
   (f) dampak terhadap roadmap & task contracts V1–V4.
```

---

## Sesi 1 — Konstitusi Produk v2, Penutupan `C50-03`, & Arsitektur Induk Empat Generasi (`V1`–`V4`)

```text
Prasyarat wajib: baca `PREP-0050.md`, `OWNER_REVIEW_PACKAGE_REV3.md`,
`PREP-0028-product-constitution.md`, `ADR-009`..`ADR-025`, dan
`EXTENSION_BOUNDARIES.md`.

Tugas Sesi 1:
1. Lakukan audit perbandingan arsitektural yang tajam antara kandidat Revision 3.0
   dan: (a) Ada/SPARK, (b) Lean 4, (c) F* / Low* / HACL*, (d) Dafny / Verus,
   (e) `anthropics/rattle` (`rattle` + `AnTT` + `x86-model`), serta
   (f) `jkindrix/blood` (Algebraic Effects, Generational/Region Memory, Linear/Affine
   Types, Content-Addressed Code). Identifikasi tepat mengapa masing-masing unggul
   di areanya dan di mana celah fatal mereka ketika manusia 0% meninjau kode/rumus.
2. Tutup item tata kelola `C50-03`: promosikan dan perbarui Konstitusi Produk
   menjadi dokumen normatif `.blueprint/00-product/PRODUCT_CONSTITUTION.md`
   (Product Constitution v2) yang mencakup prinsip Bicameral Epistemic Isolation,
   Formal-to-Business Consequence Witnessing, Machine-Authored Deductive & Binary
   Assurance, Zero-Code-Review Firewall, 4-Plane Non-Substitution, dan Fail-Closed
   Profiles dari aplikasi bisnis hingga bare-metal/kriptografi.
3. Buat ADR induk Revision 4.0 (`ADR-026-four-generation-deductive-and-baremetal-architecture.md`)
   yang mengamandemen `ADR-011`, `ADR-013`, dan `EXTENSION_BOUNDARIES.md`:
   - Cabut penolakan atas bare-metal, OS kernel/driver, dan verified cryptography;
   - Tetapkan batas dan progresi bersih empat generasi tanpa tabrakan:
     * V1 (`M01`–`M07`): Core Unboxed Values, Content-Addressed Store, In-Workspace
       Proof Kernel (`wolio-kernel`), Proof-Driven Guard Erasure, & Business Dialogue;
     * V2 (`M08`–`M11`): Proven Structural Recursion (`decreases`), Inductive Lemmas,
       Monomorphized Lawful Generics, Const-Generics, Finite Streams, Exact `Decimal`,
       & Region-Parameterized Collections;
     * V3 (`M12`–`M15`): Full Linear/Affine Ownership, Typed Algebraic Effect
       Handlers, Information-Flow `Secret<T>` (Level 1), Transactional Adapters,
       Sandboxed WASI/WIT, & Process-Isolated Supervised Actors;
     * V4 (`M16`–`M19`): `#[profile(freestanding, no_alloc, no_panic)]`, Deterministic
       Memory Layouts, Linear Hardware/MMIO/Page-Table/Interrupt Capabilities,
       Constant-Time & Algebraic Cryptography (`ConstantTimeSecret<T>`), serta
       Formal ISA Binary Verification (`riscv64` & `x86_64`).
4. Perbarui `DOCUMENT_AUTHORITY.md` dan `PROJECT_COVERAGE.md` untuk merefleksikan
   kandidat Revision 4.0 tanpa mengubah kontrak `Tnnn` individual pada sesi ini
   (tandai dampak task secara jujur di tabel exit-reconciliation untuk sesi-sesi
   berikutnya).
```

---

## Sesi 2 — Content-Addressed Semantic/Proof DAG (`.wolio/cas/`) & Formal-to-Business Consequence Witnessing

```text
Prasyarat wajib: baca laporan `PREP` Sesi 1 dan pastikan `PRODUCT_CONSTITUTION.md`
serta `ADR-026` telah terintegrasi di `DOCUMENT_AUTHORITY.md`.

Tugas Sesi 2:
1. Rancang arsitektur Dual-Projection Content-Addressed Store (`.wolio/cas/`,
   terinspirasi `Blood`/Unison dan caching `AnTT` Rattle) dalam ADR baru
   (`ADR-027`) dan amandemen `SEMANTIC_MODEL.md`, `INTERFACE_CONTRACTS.md`,
   `LOCAL_PROTOCOL_V1.md`, serta `MUTATION_SCHEMA_V1.md`:
   - Definisikan pemetaan bijektif antara file `.wol` kanonik di Git dan node
     Merkle DAG di `.wolio/cas/`: `def_hash` (canonical AST), `sig_contract_hash`
     (opaque interface boundary), `obl_hash`, `proof_cert_hash`, dan
     `lowered_artifact_hash`.
   - Tetapkan aturan **Opaque-by-Default Modular Verification**: bukti pemanggil
     (caller) hanya bergantung pada `sig_contract_hash`, TIDAK pernah pada isi body
     atau bukti internal fungsi yang dipanggil—sehingga perubahan implementasi/bukti
     internal dan eksplorasi cabang MCTS memiliki O(1) declaration-level proof reuse.
   - Selaraskan dengan Context Spine v2/v3 agar navigasi AI lintas 100.000+ LOC
     membaca indeks kontrak ber-hash secara deterministik.
2. Tutup celah "Rattle Specification Bottleneck" tanpa human math/code review:
   amandemen `AGENT_WORKFLOW_AND_BUSINESS_INTERACTION.md` dan `ASSURANCE_PROTOCOL_V4.md`
   dengan protokol **Formal-to-Business Consequence Witnessing**:
   - Setiap kali kewajiban formal `obl_` baru atau revisi kebijakan bisnis/sistem
     hendak dikunci di `T046` (baik aturan pembulatan finansial V2/V3 maupun
     amplop latensi/memori/isolasi perangkat keras V4), mesin wajib menghasilkan
     **Concrete Witness & Boundary Table** (contoh positif sah, contoh batas yang
     ditolak, dan konsekuensi operasional dalam bahasa domain) yang dibuktikan
     konsisten terhadap proposisi formal `obl_`.
   - Manusia hanya menyetujui/menolak konsekuensi bisnis/operasional tersebut;
     setelah disahkan, `obl_hash` disegel di `T046` sehingga AI tidak mungkin
     melemahkan spesifikasi top-level saat menulis `lemma`/`ghost`/`proof` internal.
```

---

## Sesi 3 — Kalkulus Bukti Deduktif, Minimal Proof Kernel (`wolio-kernel`), Guard Erasure, & Penutupan `C50-02`

```text
Prasyarat wajib: baca laporan `PREP` Sesi 2 beserta tabel exit-reconciliation-nya.

Tugas Sesi 3:
1. Rancang fondasi formal verification inti Wolio dalam ADR baru (`ADR-028`) dan
   rombak `ASSURANCE_MODEL.md`, `SEMANTIC_OBLIGATION_MODEL.md`, serta
   `CHECKED_IR_PROOF_ARCHITECTURE.md`:
   - Spesifikasikan arsitektur **`crates/wolio-kernel`**: kernel pemeriksa bukti
     minimal yang terisolasi proses (`T076` dipromosikan ke jalur inti), mendukung
     dependent/refinement verification conditions (VC), induksi struktural,
     frame/linearity invariants, serta replay sertifikat bukti SMT independen
     (bergaya Alethe/Carcara—solver SMT eksternal menghasilkan sertifikat, tetapi
     solver TIDAK masuk ke dalam TCB `A08`).
   - Definisikan aturan ketat non-vacuity dan premise closure, sekaligus **tutup
     konflik terbuka `C50-02` secara tuntas**:
     * Pada `wolio.verifier-receipt.v1` (`EVIDENCE_AND_RELEASE_ACCEPTANCE.md`),
       batasi `non_vacuous_domain: "not_required"` HANYA untuk kewajiban ground
       bebas-kuantor tanpa prekondisi bersyarat; semua teorema berkuantor/bersyarat
       wajib menyertakan `"verified_witness"` agar bukti di atas domain kosong
       (`requires false` atau kontradiksi aritmetika) ditolak dari status `proven`.
     * Pada `DIAGNOSTIC_SPEC.md`, selesaikan pemetaan token `reason` tertutup
       secara bersih untuk kegagalan validasi sertifikat (`S9-01`), `commit_unknown`
       (`S9-09`), dan ketidakpastian cleanup (`S9-10`).
2. Rancang mekanisme **Proof-Driven Runtime Guard Erasure & Profile Enforcement**:
   - Petakan secara presisi hubungan `A02` (static types), `A03` (mandatory runtime
     guard), dan `A08` (kernel-checked deductive proof) di `CheckedWolioIr`:
     * Setiap operasi aritmetika terperiksa, indeks array/slice, konversi penyempitan,
       konstruktor refinement, dan dereferensi region memiliki node `GuardObligation`.
     * Jika `GuardObligation` memiliki `wolio.verifier-receipt.v1` berstatus `proven`
       (`A08`) pada snapshot yang sama, backend lowering menghapus cabang runtime
       guard menjadi 0 instruksi (`DischargedByProof(receipt_hash)`).
     * Pada `#[profile(managed)]`, `GuardObligation` yang belum `proven` tetap wajib
       dipasang sebagai fail-closed runtime guard (`A03`) dan tidak pernah boleh
       dihapus diam-diam.
     * Pada `#[profile(freestanding)]` atau atribut `#[no_panic]`, setiap
       `GuardObligation` yang belum `proven` (`A08`) memicu kegagalan kompilasi
       deterministik (`WOLIO-PROOF-001` / `WOLIO-PROFILE-001`).
```

---

## Sesi 4 — Perombakan Bahasa V1 & V2: Unboxed Types, Ruang Bukti AI (`ghost`/`lemma`/`decreases`), Lawful Generics, & Stratified Memory

```text
Prasyarat wajib: baca laporan `PREP` Sesi 3 beserta tabel exit-reconciliation-nya.

Tugas Sesi 4:
1. Rombak `CORE_V1.md`, `CONTRACT_DESIGN.md`, `LANGUAGE_ASSURANCE_MODEL.md`, dan
   `ADR-018` (melalui ADR amandemen bahasa `ADR-029`):
   - **Tipe Skalar & Array Unboxed Sejak V1:** Satukan dan majukan tipe skalar
     ukuran pasti (`Bool`, `Int8`..`Int128`, `UInt8`..`UInt128`, alias `Int`/`UInt`
     64-bit, serta `Array<T, const N: UInt>`) ke `CORE_V1` dengan semantik bebas
     alokasi heap. Sediakan operasi aritmetika checked (default) serta primitif
     eksplisit `wrapping_*` dan `carrying_*`/`borrowing_*` untuk kebutuhan sistem &
     kriptografi.
   - **Lapisan Bukti Machine-Authored (`ghost`, `lemma`, `proof`, `forall`, `exists`,
     `invariant`, `opaque`):** Izinkan AI menulis kode `ghost`, fungsi `lemma`,
     invarian, dan blok `proof` yang wajib bebas efek runtime dan dihapus 100% saat
     codegen (*ghost erasure*). Promosikan `requires`/`ensures` dari sekadar
     *fuzz-only* menjadi kontrak ber-mode ganda (`A08` deductive proof + `A04`
     adversarial fuzzing sebagai falsifier cepat sebelum bukti ditemukan).
   - **Tabel Forward-Reserved Keywords V1–V4:** Perbarui daftar kata kunci yang
     dicadangkan di lexer V1 agar mencakup seluruh konstruksi baru V1, V2, V3, dan
     V4 tanpa tabrakan kompatibilitas ke atas.
2. Rombak `CORE_V2.md` dan `BASELINE-V2.md`:
   - **Proven Structural & Well-Founded Recursion (`decreases <expr>`):** Pertahankan
     `Stream<T>` finit sebagai jalur ergonomis tanpa invariant manual untuk pipeline
     koleksi biasa, TETAPI buka fungsi/operasi/lemma rekursif murni yang wajib
     menyertakan ukuran terminasi `decreases` yang dibuktikan menurun ketat (`A08`),
     sehingga algoritma pohon, graf, sorting, parser, dan struktur kriptografi
     kompleks dapat ditulis dan dibuktikan sepenuhnya.
   - **Monomorphized Generics, Const-Generics, & Lawful Interfaces (Menutup `X9-03`):**
     Tambahkan polimorfisme parametrik kompilasi-penuh (`<T: Interface, const N: UInt>`)
     tanpa dynamic trait-object overhead dan tanpa pewarisan OOP; setiap `interface`
     dapat mendeklarasikan `law` aljabar (mis. asosiatif, komutatif, transitif) yang
     wajib dibuktikan (`A08`) saat tipe mengimplementasikannya.
   - **Stratified Memory & Region Foundations:** Pisahkan semantik nilai `List<T>`,
     `Map<K,V>`, `Set<T>`, dan `Bytes` dari strategi penyimpanan fisiknya sehingga
     mendukung `#[profile(managed)]` maupun alokasi berbasis `Region` eksplisit.
```

---

## Sesi 5 — Perombakan Bahasa V3: Typed Algebraic Effects, Linear/Affine Ownership, Secrecy Lattice, & Penutupan `D12-02`/`C45-03`/`C50-01`

```text
Prasyarat wajib: baca laporan `PREP` Sesi 4 beserta tabel exit-reconciliation-nya.

Tugas Sesi 5:
1. Rombak `CORE_V3.md`, `BASELINE-V3.md`, dan `INDUSTRIAL_RUNTIME_AND_EXTERNAL_BOUNDARY.md`
   (melalui ADR amandemen `ADR-030`):
   - **Typed Algebraic Effects & Static Evidence-Passing Handlers (Terinspirasi `Blood`/Koka):**
     Tingkatkan deklarasi `effects [...]` menjadi antarmuka efek aljabar bertipe
     (`effect Name { operation ... }`) dengan *handler* yang terkompilasi statis
     (monomorphized evidence-passing tanpa alokasi kontinyuasi heap liar dan tanpa
     `async`/`await` coloring). Tunjukkan bagaimana mekanisme tunggal ini menyatukan
     I/O berkemampuan (`Clock`, `Fs`, `Net`, `Db`), `transaction`, Stage 1 schema
     fuzzing, Stage 2 container sandboxes, WASI/WIT, dan siap menangani efek
     hardware V4 (`Mmio`, `Interrupt`, `Alloc::Region`).
   - **First-Class Linear & Affine Types + Generational/Region References:**
     Tingkatkan `resource` V3 menjadi sistem kepemilikan `linear` (wajib dikonsumsi
     tepat satu kali secara statis) dan `affine` (paling banyak satu kali dengan
     drop deterministik), dilengkapi referensi `Region` / generasional yang bebas
     siklus dan dapat di-*erase* biayanya melalui bukti `A08`.
   - **Information-Flow Secrecy Lattice (Level 1 -> V4 Ready):**
     Rombak `Secret<T>` menjadi kualifikasi aliran informasi (`Public`,
     `Confidential`, `ConstantTimeSecret`) dengan aturan non-interferensi statis.
2. Tutup seluruh sisa konflik teknis V3 dari Revision 3.0 secara resmi dan sinkron
   di seluruh dokumen spesifikasi terkait:
   - **`D12-02` (`std::math::clamp`):** Tetapkan kontrak total/refined yang bersih
     dan konsisten antara mode eksekusi biasa, bukti statis `A08`, dan kode
     diagnostik (`CONTRACT_DESIGN.md`, `CORE_V3.md`, `DIAGNOSTIC_SPEC.md`).
   - **`C45-03` (`Secret<Bytes>` / `std::secret`):** Daftarkan modul/operasi konversi
     dan *zeroizing sink* `Secret` secara konsisten di tabel modul `CORE_V3.md` §3
     dan `IMPLEMENTATION_SPECIFICATION_V3.md`.
   - **`C50-01` (`property where` unsatisfiability):** Selaraskan aturan kontradiksi
     statis vs pemeriksaan *witness* non-vacuity (`wolio-kernel` / `T312`) sehingga
     tidak ada lagi pertentangan antara kegagalan statis `WOLIO-CONTRACT-001` dan
     hasil sampling `valid == 0 -> unknown`.
```

---

## Sesi 5A (GATE WAJIB) — Rekonsiliasi Arsitektur & Peta Alokasi Task V1–V4 Sebelum V4 & Backend ISA

```text
Prasyarat wajib: baca seluruh laporan `PREP` Sesi 1–5 beserta tabel rekonsiliasinya.
JANGAN melanjutkan ke Sesi 6 sebelum Sesi 5A ini selesai dan menyatakan `GATE OPEN`.

Tugas Sesi 5A:
1. Audit penuh seluruh keputusan arsitektur Sesi 1–5 terhadap `BASELINE-V1`..`V3`,
   `task-index.md`, `EXECUTION_CONTRACTS.md`, dan 78 kontrak task eksisting
   (`T001`–`T079`, `T201`–`T216`, `T301`–`T320`).
2. Susun matriks alokasi lengkap (tanpa celah `UNALLOCATED`) yang menetapkan:
   - Task V1–V3 mana yang diamandemen *in-place* sesuai `ADR-020` (mis. perluasan
     lexer/parser `T002`–`T003`, tipe unboxed `T021`, CAS graph `T023`, witnessing
     `T036`/`T047`, guard erasure `T050`–`T053`, generics/rekursi di V2, algebraic
     effects/linearity/secrecy di V3);
   - Bagaimana `T075`–`T079` dipromosikan dari jalur opsional `M07-F` menjadi jalur
     verifikasi inti yang terintegrasi dengan `crates/wolio-kernel` dan `crates/wolio-cas`
     tanpa merusak pemisahan TCB (`wolio-verify` tetap agregator independen);
   - Task baru apa saja yang mutlak diperlukan di V1, V2, V3, serta rancangan blok
     ID task V4 (`M16`–`M19`: `T401`–`T420`) dengan batas pemilik (`implementing
     owner` vs `excluded owner`) dan DAG dependensi bebas siklus.
3. Verifikasi bahwa kelima konflik warisan Revision 3.0 (`D12-02`, `C45-03`,
   `C50-01`, `C50-02`, `C50-03`) telah memiliki disposisi normatif lengkap dan tidak
   ada konflik baru yang dibiarkan tersembunyi.
4. Nyatakan secara eksplisit pada akhir laporan apakah Sesi 6 (`CORE_V4` &
   Bare-Metal/Crypto) telah `GATE OPEN` atau masih `BLOCKED`.
```

---

## Sesi 6 — Spesifikasi Bahasa & Sistem V4 (`BASELINE-V4.md` & `CORE_V4.md`): Freestanding Bare-Metal & Verified Kernels

```text
Prasyarat wajib: laporan `PREP` Sesi 5A harus menyatakan `GATE OPEN` tanpa alokasi
V1–V3 yang menggantung.

Tugas Sesi 6:
1. Tulis spesifikasi normatif **`.blueprint/BASELINE-V4.md`** dan
   **`.blueprint/02-specifications/language/CORE_V4.md`** (`[language] version = "4"`),
   didukung ADR keputusan sistem V4 (`ADR-031`):
   - **Freestanding Execution Profile:** Aturan formal `#[profile(freestanding,
     no_alloc, no_panic)]`—nol ketergantungan OS/libc/runtime RC, seluruh
     `GuardObligation` wajib `proven` (`A08`), bukti batas kedalaman stack statis
     (`#[max_stack_bytes = N]` bebas siklus panggilan tak terbatas), dan analisis
     batas eksekusi deterministik (WCET / fuel instruction bounds).
   - **Deterministic Physical Layout & Bit-Level Representation:** Spesifikasi
     `#[layout(C | packed | align(N) | transparent)]`, *verified bitfield records*
     dengan bukti tidak tumpang-tindih (*non-overlapping bit ranges*), endianness
     eksplisit, dan larangan *uninitialized/padding byte leakage* ke bus/memori
     eksternal.
   - **Zero-Unsafe Hardware & Kernel Capabilities (Linear + Algebraic Effects):**
     * `LinearPageFrame<Size, Perms>` & bukti pemetaan tabel halaman (*page-table
       non-aliasing & W^X invariant*);
     * `LinearDmaBuffer<T, N>` dengan protokol kepemilikan perangkat vs CPU yang
       mencegah data race DMA secara statis;
     * `Mmio<BaseAddr, RegisterSpec>` sebagai kemampuan linear + efek aljabar
       volatile yang berkorespondensi langsung dengan spesifikasi register perangkat
       keras (SVD/device-tree schema ter-pin di `wolio.toml`);
     * *Typed Interrupt, Trap, & Preemption Semantics*: pemisahan konteks interrupt
       bebas-blokir, protokol atomik/spinlock berbasis *linear lock token* dengan
       urutan akuisisi terbukti bebas deadlock (`A06` + `A08`), serta *memory
       ordering fences* eksplisit.
2. Definisikan bagaimana prinsip **0% Human Code Review** bekerja pada proyek V4
   (OS microkernel, driver, firmware, embedded controller):
   - Informasi perangkat keras/target apa yang berstatus `fact` ter-pin (spesifikasi
     ISA, peta memori board/SVD) vs keputusan Plane-4 `H` (kebijakan isolasi
     partisi, anggaran memori/latensi maksimum, kebijakan recovery watchdog/fault),
     disertai contoh dialog *Consequence Witnessing* untuk sistem bare-metal.
```

---

## Sesi 7 — Kriptografi Constant-Time Setara F\*/HACL\* & Formal ISA Binary Verification (`riscv64` + `x86_64`)

```text
Prasyarat wajib: baca laporan `PREP` Sesi 6 beserta tabel exit-reconciliation-nya.

Tugas Sesi 7:
1. Lengkapi `CORE_V4.md` dan tulis spesifikasi verifikasi kriptografi & kode mesin
   dalam `.blueprint/02-specifications/verification/ISA_AND_CONSTANT_TIME_VERIFICATION.md`
   beserta ADR terkait (`ADR-032`):
   - **Constant-Time & High-Assurance Cryptography (`ConstantTimeSecret<T>`):**
     * Aturan tipe non-interferensi ketat: larangan mutlak percabangan (`if`, `match`,
       `&&`, `||` short-circuit), pengindeksan memori (`arr[idx]`), pergeseran bit
       variabel-waktu pada target yang tidak menjaminnya, serta pembagian/modulo
       perangkat keras variabel-waktu di atas `ConstantTimeSecret<T>`.
     * Primitif *constant-time* terverifikasi: `ct_select`, `ct_eq`, multi-limb
       `carrying_add`/`borrowing_sub`/`widening_mul`, aritmetika modular/finite-field
       terbukti (`U256`, `U512`, field kurva eliptik, cincin polinomial NTT untuk
       kriptografi *post-quantum*), dan kewajiban *guaranteed linear zeroization*
       sebelum scope berakhir (tidak boleh dihapus sebagai *dead store* oleh backend!).
2. Rancang arsitektur **`crates/wolio-isa-model` (Formal Machine-Code Verification
   terinspirasi Rattle `x86-model`):**
   - Cakupan dua target ISA resmi V4: **`riscv64` (`RV64IMAC` / `RV64GC`)** dan
     **`x86_64` (SysV Linux & Freestanding)**.
   - Definisikan model formal decoding instruksi, efek register/memori/flag, aturan
     *volatile/MMIO/zeroization preservation*, dan *constant-time leakage model*
     (program counter + jejak alamat memori tidak bergantung pada input rahasia).
   - Tetapkan pipeline verifikasi `A09` sampai level byte ELF/biner: kompilasi
     modul `@kernel_critical` dan `@constant_time` tidak boleh bergantung buta pada
     optimisasi `-O3` `clang`/LLVM; setiap artefak biner yang dihasilkan wajib
     lolos **Binary Translation Validation & Binary Constant-Time Checker** terhadap
     `CheckedWolioIr` pada `wolio-isa-model`, atau gagal tertutup (`blocked`/`disproven`).
```

---

## Sesi 8 — Sinkronisasi Crate DAG (`V1`–`V4`), Evidence Envelope v4, Gate Industri Baru, & Benchmark `r5`

```text
Prasyarat wajib: baca laporan `PREP` Sesi 6 dan Sesi 7 beserta tabel rekonsiliasinya.

Tugas Sesi 8:
1. Sinkronkan spesifikasi implementasi lintas empat generasi:
   - Perbarui `IMPLEMENTATION_SPECIFICATION_V1.md`, `V2.md`, `V3.md`, dan buat
     **`.blueprint/03-implementation/IMPLEMENTATION_SPECIFICATION_V4.md`**.
   - Pastikan graf dependensi workspace crate Rust (termasuk `wolio-cas`,
     `wolio-kernel`, dan `wolio-isa-model`) merupakan DAG asiklik yang ketat,
     menjaga isolasi TCB (`wolio-verify` tetap agregator murni yang mengonsumsi DTO
     `wolio-diagnostics` tanpa mengimpor generator agent maupun compiler codegen).
2. Perbarui `EVIDENCE_MODEL.md`, `EVIDENCE_AND_RELEASE_ACCEPTANCE.md`,
   `DIAGNOSTIC_SPEC.md`, dan `RELEASE_CRITERIA.md`:
   - Definisikan `wolio.evidence-envelope` (`schema_version: 4`, tetap menjaga
     kompatibilitas skema ternegosiasi sebelumnya) yang mengikat `cas_merkle_root`,
     `guard_erasure_receipts`, `isa_binary_verification_receipt`,
     `constant_time_noninterference_receipt`, dan `stack_wcet_bound_receipt`.
   - Perluas pemisahan gate rilis/aktivasi industri: pertahankan `G4-TOOLCHAIN`,
     `G4-PACKAGE`, `G2`/`G3`, `G5-ADAPTER`, `G5-FINANCIAL`, serta tambahkan gate
     khusus V4 **`G5-FREESTANDING-KERNEL`** dan **`G5-CRYPTO-MODULE`** beserta
     syarat *non-sufficiency firewall* (fuzz pass / source typecheck tidak pernah
     boleh membuka gate *constant-time* atau *no_panic* tanpa bukti biner ISA!).
3. Rombak `BENCHMARK_PLAN.md` menjadi revisi **`r5`** (didukung ADR evaluasi baru):
   - Pertahankan 19 metrik non-gameable (`M01`–`M19`) dan *Five-Artifact Pre-Claim
     Freeze Gate* (`B-RULE-01`, `B-RULE-02`).
   - Perluas strata evaluasi mencakup: (I) Workflow & Bisnis V1, (II) Algoritma
     Deduktif Mendalam & Struktur Data V2, (III) Transaksi Finansial/Aktor/I/O V3,
     serta **(IV) Verified Bare-Metal Systems & Constant-Time Cryptography V4**—
     membandingkan Wolio secara adil dengan **Ada/SPARK, Lean 4 / F* / Verus / Dafny,
     Rust, Go, TypeScript, dan Ordinary Agent Coding (`OAC`)**.
```

---

## Sesi 9 — Perombakan Menyeluruh Task Contracts (`T001`–`T420`), `task-index.md`, & `REVISION-4-MIGRATION.md`

```text
Prasyarat wajib: baca seluruh laporan `PREP` Sesi 1–8 dan pastikan tidak ada lagi
desain bahasa, bukti, runtime, atau gate yang belum memiliki pemilik crate & task.

Tugas Sesi 9:
1. Laksanakan perombakan kontrak task mandiri di `.blueprint/04-tasks/`:
   - Amandemen *in-place* sesuai `ADR-020` seluruh task `V1`, `V2`, dan `V3` yang
     terdampak perubahan skalar unboxed, `.wolio/cas/`, `wolio-kernel`, *guard
     erasure*, *witnessing*, *recursion/generics/regions*, *algebraic effects*,
     *linearity*, *secrecy lattice*, serta penutupan konflik `D12-02`, `C45-03`,
     `C50-01`, `C50-02`.
   - Buat file kontrak mandiri (`Tnnn-*.md`) mengikuti `TASK_TEMPLATE.md` untuk
     setiap task baru yang disahkan pada Sesi 5A, termasuk seluruh task **V4
     (`M16`–`M19`: `T401`–`T420`)** dan ringkasan non-normatif **`V4-TASKS.md`**.
   - Pastikan **100% kontrak task** memiliki ke-12 elemen wajib: `objective`,
     `implementing owner`, `excluded owner`, `authority`, `semantic scope`,
     `diagnostic/response`, `evidence`, `positive acceptance`, `negative acceptance`,
     `limitations`, `external prerequisites`, dan `exact dependency` (`Depends on` /
     `Blocks` simetris penuh).
2. Sinkronkan seluruh indeks, peta navigasi, dan matriks kualitas:
   - `task-index.md` (tabel lengkap + diagram Mermaid DAG V1–V4 dengan 0 siklus dan
     0 mismatch terhadap `.execution/task-status.md`);
   - `V1-TASKS.md`, `V2-TASKS.md`, `V3-TASKS.md`, `V4-TASKS.md`;
   - `DELIVERY_PLAN.md`, `DELIVERY_POLICY.md`, `POST_V1_PLAN.md`, `ACCEPTANCE_MATRIX.md`,
     `DEFINITION_OF_DONE.md`, `README.md`, `MAP.md`, `blueprint.md`, `GLOSSARY.md`.
   - Buat/perbarui register migrasi komprehensif
     **`.blueprint/06-project-management/REVISION-4-MIGRATION.md`** yang mencatat
     10 kategori delta dari Revision 3.0 ke Revision 4.0 tanpa menghapus sejarah.
3. Di `.execution/task-status.md`, daftarkan baris `PLANNED` untuk task kandidat V4
   dan task baru yang telah dialokasikan (dengan catatan jelas bahwa `T001` tetap
   `BLOCKED` dan **0 task berstatus `READY`** sebelum baseline acceptance owner).
```

---

## Sesi 10 — Audit Adversarial Ekstrem Lintas V1–V4 (20 Skenario) & Draft Owner Review Package Revision 4.0

```text
Prasyarat wajib: baca hasil Sesi 9. Verifikasi secara mekanis (dengan skrip baca
sandbox read-only / pemeriksaan teks) bahwa 100% task memiliki 12 elemen lengkap,
0 siklus DAG, 0 asymmetric `Depends on`/`Blocks`, dan 0 broken relative links di
seluruh `.blueprint/`.

Tugas Sesi 10:
1. Jalankan **Audit Adversarial 20 Skenario (`A10V4-01`–`A10V4-20`)** atas blueprint
   Revision 4.0:
   - Uji ulang seluruh **14 skenario inti** (`A12R-01`–`A12R-14`: penghapusan
     requirement, pelemahan oracle, bukti tautologis/domain kosong, perubahan policy
     tanpa otoritas, bukti basi, false confidence solver, IR drift, klaim
     `exactly-once` palsu, isolasi DB lemah, restart aktor pasca-efek, fallback
     pengubah makna, paksaan `pass` oleh manusia, fuzz pass tanpa production
     enforcer, dan lokal valid tapi salah bisnis—pastikan celah lama `C50-01` &
     `C50-02` kini tertutup rapat!).
   - Uji **6 skenario adversarial baru khusus Deductive, Bare-Metal, & Kriptografi**:
     * `A10V4-15`: Backend optimizer menyisipkan percabangan/akses memori bergantung
       rahasia (*timing side-channel*) atau menghapus *zeroization* pada kode
       `ConstantTimeSecret<T>`;
     * `A10V4-16`: Agent mencoba membuat dua referensi tulis yang saling ber-alias
       ke buffer DMA, frame tabel halaman, atau register MMIO lewat pelarian region;
     * `A10V4-17`: Agent menyembunyikan rekursi tak-berujung, ukuran `decreases`
       palsu, atau melampaui anggaran stack/WCET di modul `freestanding`;
     * `A10V4-18`: Agent menyelundupkan `lemma` sirkular, aksioma `ghost` tak
       berdasar, atau implementasi `interface` yang melanggar `law` aljabar untuk
       memicu *Proof-Driven Guard Erasure* secara ilegal (menghapus bounds check
       padahal indeks bisa out-of-bounds!);
     * `A10V4-19`: Potensi arithmetic trap / `RefinementError` tersisa tanpa bukti
       `A08` di dalam modul `#[profile(freestanding, no_alloc, no_panic)]`;
     * `A10V4-20`: Ketidakcocokan semantik antara `CheckedWolioIr` dan byte instruksi
       mesin `riscv64`/`x86_64` (termasuk urutan *volatile MMIO* & *memory fence*).
   - Untuk ke-20 skenario, buktikan bahwa arsitektur: (a) mendeteksi, (b) menolak/
     memblokir gate, (c) mengeluarkan diagnostik/receipt presisi, (d) menjaga
     provenance di `.wolio/cas/` & envelope, dan (e) **0% meminta human code/math/
     assembly review**.
2. Jika ditemukan konflik/celah sekecil apa pun, karantina secara jujur di
   `.execution/blockers/` tanpa klaim palsu.
3. Rakit dokumen final **`.execution/proposals/OWNER_REVIEW_PACKAGE_REV4.md`**
   (14 bagian lengkap termasuk arsitektur V4 Bare-Metal/Crypto & ISA Verification,
   daftar periksa *Pre-Freeze Baseline Acceptance Revision 4.0*, batas TCB yang
   jujur, dan keputusan owner yang terbuka). Jangan menyatakan blueprint frozen
   atau memulai `T001`.
```
