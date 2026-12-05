# Panduan sesi perombakan blueprint Wolio

**Jenis:** panduan kerja non-normatif.

**Rangkaian:** `WOLIO-BLUEPRINT-RESTRUCTURE`, versi panduan 2, 2026-12-05.

Panduan ini memperluas rancangan specification completeness menjadi perombakan
arsitektur dan roadmap yang terstruktur. Mengedit panduan tidak menjalankan
sesi-sesinya, mengamendemen spesifikasi aktif, menerima baseline, atau memberi
izin implementasi. Contoh data, istilah baru, dan keluaran desain di sini adalah
bahan desain sampai ditetapkan dalam sumber normatif yang berwenang.

## 1. Arahan owner dan sasaran produk

Arahan berikut berasal dari klarifikasi owner dalam percakapan yang melandasi
revisi panduan ini. Jangan meminta ulang persetujuan atas arah yang sudah jelas:

- Pengguna Wolio membahas bisnis dan proyek dengan AI. Mereka tidak diharuskan
  membaca kode, micro-AST diff, menulis predicate matematika, mengisi manifest
  teknis, atau merancang compiler untuk memakai bahasa ini.
- Saat implementasi, bahasa/toolchain memberi tahu AI bahwa ada kewajiban
  fundamental yang belum lengkap. AI dapat menyampaikan pertanyaan bisnis kepada
  pengguna; agent tetap boleh mengerjakan bagian yang tidak bergantung padanya.
- Core compiler menangani mekanisme umum. Library, standard library, framework,
  dan adapter pihak ketiga dapat menyediakan perilaku, keputusan, default, dan
  kewajiban khusus domain melalui kontrak yang dapat dibaca mesin.
- Prioritasnya sistem perbankan, fintech, payment gateway, dan cryptocurrency.
  Ini bukan produk yang dioptimalkan terutama untuk proyek main-main.
- Arsitektur juga harus membuka jalur untuk marketplace, microservices, aplikasi
  AI, dan systems/bare metal. Jalur perluasan bukan klaim semua target sudah
  didukung atau harus selesai dalam rilis pertama.

Manusia menetapkan hasil bisnis, toleransi risiko, batas akses/data, dan authority.
AI menerjemahkannya menjadi artefak teknis. Keputusan bisnis baru ditampilkan
sebagai pilihan dan konsekuensi bisnis; keputusan teknis yang sudah berada dalam
delegasi tidak boleh berubah menjadi antrean approval kode.

**Arti target 100% vibe coding:** workflow pengguna tidak bergantung pada review
rutin kode hasil generasi. Ini tidak sama dengan jaminan 100% bebas bug, policy
selalu lengkap, atau AI/compiler mengetahui semua maksud yang tidak dinyatakan.
Assurance tetap menyebut kewajiban, scope, enforcer, metode, input, dan bukti.

### 1.1 Perubahan dari panduan sebelumnya

- Fokus bergeser dari menambah warning minimum menjadi menata ulang pemilik
  semantik, kontrak ekstensi, pengalaman AI, trust boundary, dan delivery.
- **Kontrak integrasi kewajiban pihak ketiga wajib didesain** karena merupakan
  arah produk. Bentuknya tidak dipaksakan menjadi produk bernama Spec Pack;
  metadata package/adapter yang sudah ada mungkin cukup. Implementasi framework
  REST, registry plugin, dan katalog seluruh domain bukan kewajiban rangkaian ini.
- Hello World tetap menjadi kontrol overblocking dan smoke example, bukan sasaran
  produk atau alasan melonggarkan keselamatan industrial.
- V1/V2/V3 dapat diusulkan untuk disusun ulang berdasarkan dependency dan hasil
  bisnis yang dapat diuji. Semantik lama tidak boleh berubah diam-diam.
- Saran AI pada percakapan sebelumnya adalah hipotesis audit, bukan fakta atau
  keputusan owner. Verifikasi klaim terhadap dokumen aktif sebelum mengadopsinya.

## 2. Cara menggunakan dan batas perubahan

Mulai dari **Sesi 1**, baca handoff-nya, lalu lanjut berurutan sesuai tabel §6.
Kontrak ekstensi minimum wajib didesain di sesi 4; framework konkret dapat ditunda.

Jalankan hanya sesi yang diminta owner. Salin satu blok prompt ke satu chat;
setiap blok mewajibkan pembacaan bagian bersama sebelum bekerja. Handoff bukan
izin otomatis menjalankan sesi berikutnya. Permintaan memperbaiki panduan ini
hanya mengubah panduan; jangan membuat PREP atau menjalankan sesi blueprint
seolah sesi sudah diminta.

Pada awal revisi panduan, revision 2.1 masih kandidat baseline; owner acceptance
pending dan T001 `BLOCKED`. Baca ulang keadaan repository setiap sesi, karena
fakta ini dapat berubah. Status hanya authoritative di `.execution/`.

`WOLIO-BLUEPRINT-SESSION-PROMPTS.md` sedang dihapus oleh pengguna pada working tree.
Pertahankan perubahan itu; jangan memulihkan, mengedit, atau menghapus ulang berkas
tersebut. File panduan ini juga dapat untracked; `git diff` biasa tidak memuat
isinya. Simpan pembanding atau baca isinya sebelum mengubahnya.

### 2.1 Mekanisme desain dan amendemen

- **Sesi 1–9:** audit dan desain dalam laporan PREP beserta lampiran yang jelas
  non-normatif. Beri satu lokasi proposal per topik dan tautkan pembaruannya;
  jangan membuat beberapa versi kandidat yang sama-sama diklaim authoritative.
  Aturan aktif tetap berlaku, termasuk ketika proposal sengaja berbeda darinya.
- **Sesi 10:** integrasikan keputusan menjadi satu kandidat blueprint konsisten.
  Reorganisasi boleh besar; gunakan ADR dengan old/new rule, alasan, dampak,
  compatibility, authority, dan acceptance. Sinkronkan juga kontrak task dan
  indeks yang tersentuh saat aturan diaktifkan, bukan menunggu sesi terakhir.
- **Sesi 11:** uji kelengkapan roadmap/task/benchmark dan perbaiki rincian delivery
  dengan amendemen terkoordinasi. Ini bukan izin membiarkan task bertentangan
  dengan spesifikasi selama sesi 10.
- **Sesi 12:** audit akhir lintas lapisan dan kesiapan dokumentasi untuk owner.

Pilihan teknis yang dapat diturunkan dari arahan owner diselesaikan agent dengan
alasan tercatat. Pilihan produk yang belum cukup jelas tetap proposal; lanjutkan
pekerjaan independen. Tidak perlu approval ulang setiap edit dokumentasi. Namun
arah luas seperti “mendukung bare metal” tidak menentukan CPU, deadline rilis,
semantik interrupt, atau numeric representation secara otomatis.

Jika owner meminta amendemen lebih awal, selesaikan satu paket perubahan lintas
lapisan yang konsisten dan perbarui peta sesi. Jangan tinggalkan dua aturan aktif
yang berlawanan. Jika sesi integrasi terlalu besar, pecah menjadi sub-sesi dengan
handoff dan subset koheren; jangan menyatakan selesai atau membekukan baseline
sebelum seluruh kewajiban yang dipilih tersinkron.

## 3. Peta sumber yang wajib digunakan

Titik masuk: [authority register](.blueprint/DOCUMENT_AUTHORITY.md),
[task index](.blueprint/04-tasks/task-index.md),
[execution contracts](.blueprint/04-tasks/EXECUTION_CONTRACTS.md), dan
[current state](.execution/current-state.md).

Semua path berikut relatif terhadap root repository. Nama dokumen singkat di
prompt harus diselesaikan melalui authority register; task melalui task-index.

| Area | Sumber yang dibaca |
|---|---|
| Instruksi dan authority | `AGENTS.md`, `.blueprint/DOCUMENT_AUTHORITY.md`, `.blueprint/BASELINE-V1.md`, `.blueprint/BASELINE-V2.md`, `.blueprint/BASELINE-V3.md` |
| Status dan handoff | `.execution/current-state.md`, `.execution/task-status.md`, `.execution/baseline-acceptance.md`, PREP terbaru yang relevan |
| Scope dan keputusan arsitektur | `.blueprint/01-architecture/decisions/ADR-010-vibe-native-zero-inspection-architecture.md`, ADR-011, ADR-012, ADR-013 pada direktori yang sama, `.blueprint/00-product/PROJECT_COVERAGE.md` |
| Bahasa dan semantik | `.blueprint/02-specifications/language/CORE_V1.md`, `CORE_V2.md`, `CORE_V3.md`, `.blueprint/02-specifications/CONTRACT_DESIGN.md`, `.blueprint/02-specifications/SEMANTIC_MODEL.md` |
| Interface dan extension | `.blueprint/02-specifications/INTERFACE_CONTRACTS.md`, `.blueprint/02-specifications/EXTENSION_BOUNDARIES.md`, `.blueprint/02-specifications/package-manager/PACKAGE_MANAGER_SPEC.md` |
| Agent | `.blueprint/02-specifications/protocol/LOCAL_PROTOCOL_V1.md`, `MUTATION_SCHEMA_V1.md`, `APPROVAL_MATRIX_V1.md` pada direktori yang sama |
| Verification | `.blueprint/02-specifications/verification/DIAGNOSTIC_SPEC.md`, `EVIDENCE_MODEL.md` pada direktori yang sama |
| Implementasi dan delivery | `.blueprint/03-implementation/IMPLEMENTATION_SPECIFICATION_V1.md`, V2/V3 pada direktori yang sama, `DELIVERY_POLICY.md`, `.blueprint/06-project-management/DELIVERY_PLAN.md`, `POST_V1_PLAN.md`, `AI_BUG_TAXONOMY.md` |
| Quality dan task | `.blueprint/05-quality/ACCEPTANCE_MATRIX.md`, `DEFINITION_OF_DONE.md`, `RELEASE_CRITERIA.md`, `.blueprint/04-tasks/EXECUTION_CONTRACTS.md`, `task-index.md`, kontrak `Tnnn-*.md` terkait |

`blueprint.md`, README, MAP, glossary, changelog, dan milestone summaries membantu
navigasi; jangan menjadikannya pengganti sumber normatif. Nomor PREP bukan nomor
sesi. PREP-0010–0015 berasal dari rangkaian lama dan bukan bukti sesi panduan ini
sudah dikerjakan. Catat path laporan prasyarat yang benar-benar dibaca.

## 4. Model arsitektur yang harus diuji

Pembagian berikut adalah model kerja untuk diaudit. Final placement memerlukan
contoh, alasan, batas enforcement, dan dependency; bukan sekadar nama folder baru.

Perombakan boleh merevisi mekanisme melalui amendemen yang jelas; jangan
melonggarkan enforcement diam-diam. `WOLIO-LINT-005` tetap aturan intent,
`WOLIO-ANALYZER-005` tetap warning heuristik menurut authority saat ini, dan
required unknown/not_run tetap memblokir gate. Jika suatu aturan direvisi,
nyatakan penggantinya beserta rationale, compatibility, dan acceptance; jangan
menggunakan ulang diagnostic code lama untuk arti lain.

| Lapisan | Tanggung jawab | Bukan kewenangannya |
|---|---|---|
| Bahasa/compiler | Type, nominal/refinement, effect/error/resource rules, analisis semantik, mekanisme obligation dan diagnostic umum | Menetapkan kebijakan uang, auth, retry pembayaran, atau yurisdiksi universal |
| Runtime/backend/target | Menegakkan guard, ownership, quota, sandbox dan ABI sesuai target; menjaga semantik lowering | Menganggap LLVM, WASI, atau CoW sebagai bukti seluruh program aman |
| Standard library dan adapter | Primitive yang dapat digunakan ulang, akses boundary nyata, constraint dan enforcer yang dinyatakan | Mengklaim transaksi lintas sistem atau semantic correctness dari schema saja |
| Library/framework domain | Perilaku domain, kontrak kewajiban, applicability, pilihan/default, kebutuhan enforcer/evidence | Menghapus core/owner obligation atau memberi privilege sendiri |
| Policy/keputusan proyek | Kebutuhan bisnis yang disetujui, delegasi, keputusan, scope klaim, target assurance | Disimpulkan sebagai benar hanya karena AI mengisi semua field |
| AI/client protocol | Menerjemahkan percakapan, mengimplementasi, memperbaiki, menyampaikan pertanyaan bisnis | Menyetujui proposal sendiri atau menjadikan prompt injection sebagai authority |

Gunakan satu semantic graph, satu model evidence, dan satu mekanisme identitas/
provenance. Node requirement/decision boleh memperluas model tersebut. Context
Spine tetap proyeksi teknis generated, bukan penyimpanan manual bisnis, oracle,
atau sumber compiler yang independen. Referensi teknis tidak membuktikan test ran.
Pertahankan publication atomik, snapshot/generation binding, penolakan output
partial/mixed/stale, dan larangan generated output menjadi input hash-nya sendiri.

### 4.1 Kontrak umum untuk kewajiban domain

Istilah kerja **Assurance Contract** berarti metadata yang menghubungkan perilaku
library/framework/adapter dengan sistem obligation Wolio. **Spec Pack** hanya
salah satu kemungkinan pengemasan; bukan bahasa baru, marketplace, atau executable
plugin yang sudah diputuskan. Sesi 4 memilih representasi minimum yang memadai.

Kontrak kandidat harus menjawab: identity/namespace, versi/digest, compatible
consumer, requirement IDs, scope/applicability, valid choices, default/delegation,
conflict/composition, authority, production enforcer, evidence, affected gate,
remediation, dan provenance. Daftar ini bukan schema TOML/JSON yang sudah sah.
Jangan menyalin pseudocode percakapan sebagai grammar normatif.

Applicability harus bounded, deterministic untuk input yang sama, dan tidak
memerlukan arbitrary code pihak ketiga di proses compiler. Jika pemeriksa
executable memang diperlukan, rancang batas trust, sandbox, resource, dan evidence
secara terpisah. Metadata kontrak bukan capability grant atau oracle otomatis.

Library tanpa metadata khusus **tidak otomatis dilarang**. Compiler masih bisa
menganalisis source/kontrak bahasanya, dan policy proyek atau adapter terpercaya
mungkin mencukupi. Klaim diblokir pada obligation yang tidak tercakup, bukan hanya
karena sebuah nama pack tidak ada. Sebaliknya, pack yang terpasang tidak otomatis
memberi klaim domain lengkap.

### 4.2 Keputusan, completeness, dan bukti adalah dimensi berbeda

| Dimensi | Model awal yang diaudit |
|---|---|
| Applicability | `applicable`, `not_applicable`, `undetermined`, beserta alasan/sumber/scope |
| Selection | `explicit`, `defaulted`, `unresolved` |
| Default rule | Default diizinkan dalam batas tertentu atau keputusan eksplisit wajib; `unsafe-to-default` adalah larangan default |
| Validity/authority | Pilihan sah, tidak konflik, disetujui pihak berwenang atau tercakup delegasi |
| Enforcer | Komponen dan titik eksekusi yang benar-benar menegakkan kewajiban |
| Evidence | `pass`, `fail`, `not_run`, `unknown`, dengan metode dan provenance |
| Diagnostic | Severity, category/code, alasan, remediation; bukan evidence status |
| Command/gate | Command berhasil bukan otomatis run authority atau assurance/release pass |

Nama/encoding final dipilih melalui desain, bukan dibuat sebagai beberapa enum
baru tanpa kebutuhan. Alasan seperti keputusan belum ada, oracle tidak ada,
analisis tidak mampu, dan stage belum dijalankan harus dapat dibedakan tanpa
mencampur selection state dengan evidence status.

Kewajiban berasal dari core, requirement owner yang dilindungi, kontrak pihak
ketiga, target, dan fakta program yang dapat dianalisis. Graph tidak menemukan
seluruh maksud bisnis yang tidak dinyatakan. Root analisis meliputi entrypoint
aplikasi, exported library operation, adapter/actor boundary, dan closure transitif.
Tests bukan satu-satunya root. Requirement owner tetap ada meskipun implementasinya
belum dibuat, dihapus, atau dipindah ke library yang lain.

Jangan menebak domain dari nama operation. `Net::Http` plus retry saja tidak
menentukan apakah pemanggilan adalah pembayaran, pembacaan cache, atau operasi
idempotent. Kontrak dan policy menentukan kewajiban domain; jika informasinya
kurang, hasilnya ketidakpastian yang dijelaskan.

### 4.3 Percakapan bisnis tanpa review kode

Alur yang harus dapat ditelusuri:

`percakapan owner -> proposal interpretasi AI -> keputusan/delegasi berwenang ->
obligation graph -> implementasi/enforcer -> evidence -> gate`.

AI dapat menawarkan rekomendasi, menerapkan default yang telah diotorisasi, atau
menjelaskan unsupported capability. AI bertanya kepada owner hanya untuk keputusan
bisnis/risiko yang belum terjawab atau berada di luar delegasi. Ketika kendalanya
bug compiler atau fitur yang belum didukung, jangan menyamarkannya sebagai
“spesifikasi bisnis kurang lengkap”.

Contoh pertanyaan bisnis: “Jika bank belum mengonfirmasi hasil transfer, apakah
transaksi tetap ditandai menunggu sambil direkonsiliasi?” AI menurunkan jawaban itu
menjadi operation identity, retry rule, dan enforcer yang sesuai; pengguna tidak
harus memilih struktur AST atau menulis idempotency algorithm.

Diagnostic tidak boleh memaksa pengguna mengambil keputusan teknis yang dapat
AI turunkan. Utamakan policy yang sudah ada, kelompokkan pertanyaan terkait,
dedup berdasarkan decision ID, tampilkan efek pilihan, dan jangan menanyakan lagi
jawaban yang masih berlaku. Jika interpretasi AI ambigu, keputusan tetap unresolved.

Tetapkan tampilan ringkasan interpretasi, konsekuensi, alasan applicability, dan
scope keputusan. Jawaban owner, pilihan delegasi, dan default harus punya sumber
berwenang. Field `approved: true` yang ditulis agent bukan bukti persetujuan.
Perubahan kebijakan tidak boleh terselip dalam perubahan implementasi biasa.

### 4.4 Otonomi, trust, dan gates

Risiko tinggi memerlukan enforcement/evidence yang lebih kuat, **bukan otomatis
human review setiap edit kode**. Refactor pembayaran dalam policy yang sama tetap
boleh otomatis setelah gates terpenuhi. Policy baru, scope bisnis berubah,
capability meluas, compatibility pecah, atau authority belum tersedia harus
mengikuti keputusan dan approval yang tepat.

Audit aturan aktif “hanya tiga HUMAN_REQUIRED triggers” serta POST_REVIEW yang
memblokir release. Bedakan policy authority dari mutation tier dan presentation
ke owner; jangan menambah trigger ke satu file lalu meninggalkan aturan lama
bertentangan di ADR/protocol/task. Human action menyangkut arti bisnis/perubahan
boundary, bukan kewajiban memeriksa kode atau menyetujui setiap private edit.

Pisahkan trust pada implementasi, policy/oracle, verifier, compiler, runtime,
adapter, backend, dan release controller. Hash membuktikan pengikatan isi;
signature membuktikan asal/authority sesuai trust model; keduanya tidak membuktikan
isi benar. Proteksi memakai mekanisme konkret pada host/CI yang dipilih. Jangan
memaksakan PKI baru jika mekanisme yang ada cukup, atau menganggap direktori
bernama `protected` aman ketika agent punya hak tulis yang sama.

Assurance target tidak sama dengan language version, delivery milestone, target
backend, sandbox profile, atau capability. Audit kebutuhan profile baru; jangan
menambah `playground/development/industrial` hanya karena terdengar lengkap.
`run` tidak otomatis sandbox: capability, environment authority, dan pembatasan
sebelum/selama efek wajib sesuai scope. Release target tidak dapat diturunkan
melalui flag lokal agar candidate lulus.

### 4.5 Ekspresivitas dan perluasan target

Core umum tidak berarti seluruh fitur yang sulit boleh dilempar ke library. Audit
apakah bahasa dapat mengekspresikan adapter, generic abstraction, protocol/state
machine, bounded effectful batch, service lifetime, dan numeric conversion yang
memang dibutuhkan. Sebaliknya domain policy tidak harus menjadi keyword.

Bare metal memerlukan target/runtime/ABI, memory/startup/interrupt/fault model,
linker, device ownership dan toolchain; package biasa tidak menciptakannya.
AI service berbeda dari tensor/GPU compilation. Kebutuhan cryptocurrency bisa
memerlukan integer/amount scale, key handling, chain finality, dan reorg behavior
yang tidak dicakup Decimal scale 6. Jangan mengubah semantik uang diam-diam atau
mengklaim semua crypto/AI didukung oleh tipe yang ada.

Target masa depan harus punya workload, gap, pemilik lapisan, pemicu implementasi,
dan kriteria evidence. “Di luar V1–V3 saat ini” bukan larangan permanen; “arah
produk” juga bukan dukungan yang sudah tersedia.

## 5. Artefak bersama dan disiplin sesi

Setiap sesi memakai arahan §1, batas §2, sumber §3, dan model audit §4.

1. Baca authority, baseline, status, execution contracts dan task-index setiap
   sesi; baca dokumen area kerja beserta seluruh amendemen/clarification terkait.
2. Catat temuan sebagai: cukup, gap yang terkonfirmasi, konflik normatif,
   hipotesis yang perlu contoh, atau pilihan produk. Jangan mengulang kekurangan
   yang sudah ditangani amendemen tanpa menjelaskan gap sisanya.
3. Konflik aktif dicatat di `.execution/blockers/` dan pekerjaan yang bergantung
   padanya dihentikan sampai amendemen; audit/desain independen boleh berlanjut.
   Perbedaan proposal yang berlabel dengan baseline lama bukan dua aturan aktif.
4. Catat PREP berikutnya setelah memeriksa alokasi nomor. Jangan menciptakan
   laporan sesi yang tidak dijalankan atau menganggap nomor PREP = nomor sesi.
5. Handoff memuat session ID, versi panduan, PREP prasyarat, proposal location,
   keputusan owner beserta sumbernya, open/deferred decisions, dan exit criteria.
6. Perbarui `.execution/current-state.md` hanya untuk preparation aktual; status
   implementasi tetap hanya di `.execution/task-status.md`. Perubahan rancangan
   tidak menjadikan task `READY`/`DONE` atau baseline accepted.
7. Jangan implementasi compiler/library/framework, menginstal dependency, memulai
   T001, commit, atau push. Contoh dan fixture adalah desain dokumentasi.
8. Laporkan check aktual. Pemeriksaan dokumen bukan compiler validation,
   integration run, formal proof, atau hasil benchmark.

Pertahankan artefak berikut lintas sesi, merujuk sumber yang sama:

- **Matriks audit:** aturan aktif/sumber, workload/counterexample, gap, usulan,
  alternatif, alasan, authority/owner, compatibility, dokumen/task terdampak.
- **Matriks penelusuran:** obligation ID, sumber/versi, layer owner, scope/root,
  applicability/alasan, selection/default, authority, enforcer/titik enforcement,
  evidence/method, diagnostic/gate, task/fase, acceptance case, limitation.
- **Decision log:** arahan owner, pilihan teknis yang diturunkan, usulan baru,
  deferred beserta reopen trigger; tautan ke proposal terbaru per topik.
- **Peta migrasi:** old rule/document/task -> retained/moved/revised/superseded ->
  new authority/owner -> compatibility/acceptance. ID task tidak didaur ulang.
- **Walkthrough utama:** transfer/payment dari kebutuhan bisnis sampai gate.
  Tambahkan kontrol pure interest library, exported library tanpa main, dan
  Hello World; contoh crypto/AI/marketplace/target hanya menguji gap tambahan.

Matriks tersebut adalah artefak audit; jangan menjadikannya registry normatif
kedua. Handoff yang belum memenuhi exit criterion harus menyebut bagian yang
belum selesai. Ringkasan “sudah aman” tanpa rujukan tidak cukup untuk sesi berikut.

## 6. Urutan sesi dan checkpoint

Urutan default berurutan; tidak perlu subagent atau paralelisasi lintas sesi.
Setiap sesi membaca handoff sebelumnya serta dependensi topik yang tercantum.

| Sesi | Fokus | Keluaran/checkpoint |
|---|---|---|
| 1 | Audit ulang dan inventory | Gap terkonfirmasi, scope perombakan, walkthrough |
| 2 | Arsitektur dan pemilik lapisan | Boundary map, authority map, opsi roadmap |
| 3 | Requirement dan keputusan | Model completeness, applicability, authority |
| 4 | Ekstensi library/framework | Kontrak integrasi minimal, composition/lock/trust |
| 5 | Diagnostic dan interaksi AI | Alur percakapan, response/command/gate matrix |
| 6 | Otonomi dan execution trust | Policy lifecycle, approval, sandbox/enforcer boundaries |
| 7 | Evidence dan release | Provenance/invalidation, production enforcement, gates |
| 8 | Perbankan/payment/crypto | Walkthrough domain dengan failure/concurrency cases |
| 9 | Ekspresivitas dan target lain | Validasi generalitas, numeric/target extension plan |
| 10 | Konsolidasi blueprint | Amendemen konsisten lintas authority dan task terkait |
| 11 | Roadmap/task/benchmark | Dependency DAG, task contracts, evaluasi produk |
| 12 | Audit adversarial akhir | Dokumentasi siap direview atau gap tersisa yang spesifik |

Sesi 4 bukan opsional. Yang boleh deferred adalah pack/framework konkret dan
runtime target tambahan, bukan penjelasan bagaimana kewajiban pihak ketiga
berintegrasi dengan core. Sesi 8–9 tidak memaksa seluruh domain menjadi scope rilis.

## 7. Katalog bumerang untuk acceptance design

ID `B01`–`B30` berikut adalah label audit panduan, bukan diagnostic code baru.
Setiap sesi menautkan kasus yang relevan ke matriks penelusuran; sesi 12 merekonsiliasi
semuanya. Kolom hasil adalah expected behavior rancangan, bukan bukti test ran.

| ID | Bumerang | Hasil minimum yang harus dirancang |
|---|---|---|
| B01 | Bisnis yang tidak pernah dinyatakan dianggap lengkap | Klaim menyebut sumber kewajiban dan batas pengetahuan |
| B02 | `intent` atau semua field terisi dianggap oracle | Pisahkan keputusan, validity, enforcer, dan evidence |
| B03 | Requirement hilang karena operation/effect/pack dihapus | Protected requirement tetap muncul sebagai gap |
| B04 | Applicability tidak diketahui dianggap tidak berlaku | `undetermined` memblokir gate yang memerlukannya |
| B05 | Program pure dianggap bebas kewajiban domain | Rounding/ownership kontraktual tetap dapat applicable |
| B06 | Hanya test yang ditulis agent menjadi scope | Root aplikasi/library dan dependency closure tetap diperiksa |
| B07 | Default lemah menghilangkan warning | Authority/default rule dan dampak gate diperiksa |
| B08 | Default framework berubah tetapi evidence dipakai ulang | Default/version/digest drift menginvalidasi evidence |
| B09 | Profile/flag menurunkan target industrial | Target klaim berasal dari policy berwenang |
| B10 | Internal edit mengubah bisnis tanpa perubahan API | Cek obligation/policy impact; jangan otomatis meminta review kode |
| B11 | Refactor sah diblokir sebagai keputusan bisnis baru | Otonomi dalam delegasi tetap dapat berjalan |
| B12 | Agent menulis approval atau mengganti oracle sendiri | Pisahkan authority dari candidate dan hash isi |
| B13 | Critic berbeda proses/model dianggap pasti benar | Oracle origin, independence boundary dan coverage tetap dinilai |
| B14 | Pattern analyzer dianggap menangkap semua workaround | Heuristic tetap suspected; behavioral evidence terpisah |
| B15 | Fuzz lulus karena nol sampel/semua kasus ditolak | Coverage/vacuity check, unknown dan blocked bila tidak memadai |
| B16 | Fixed seed dihafal atau property meniru implementasi | Evaluasi held-out/beragam seed dan oracle independen dengan replay |
| B17 | Pack melemahkan core atau menyelundupkan capability | Tolak override/grant tanpa authority |
| B18 | Composition pack bergantung urutan/conflicting defaults | Conflict eksplisit dan deterministic resolution |
| B19 | Kontrak pihak ketiga menjalankan host code/prompt injection | Declarative boundary, parsing data dan execution sandbox terpisah |
| B20 | Library tanpa metadata khusus selalu ditolak | Periksa coverage source/policy/adapter; blokir hanya klaim tanpa dasar |
| B21 | Hash/signature/schema-valid dianggap business proof | Bedakan integrity, identity, authority dan correctness |
| B22 | Run/test/build memakai ambient credential atau host access | Authority/sandbox/quota berlaku sebelum efek; cleanup diverifikasi |
| B23 | Ledger seimbang tetapi transaksi ilegal/overdraft terjadi | Auth, concurrency/isolation dan business invariant diperiksa terpisah |
| B24 | Timeout/restart dianggap rollback atau exactly-once | Commit uncertainty, durable identity dan reconciliation eksplisit |
| B25 | Menamai runtime guard dianggap guard pasti dijalankan | Evidence binding, lokasi/jalur enforcement dan failure behavior |
| B26 | Finite stream dianggap murah atau real-time | Budget, cardinality, cancellation dan cleanup punya batas |
| B27 | Warning fatigue, JSON consumer lama, atau exit 0 menutupi gate | Dedup/explanation, versioning dan status gate eksplisit |
| B28 | Context Spine/manual business summary menjadi authority | Generated navigation terpisah dari policy/evidence |
| B29 | Package AI/crypto/bare metal dianggap dukungan target lengkap | Numeric/runtime/ABI/target support diverifikasi atau unsupported |
| B30 | Blueprint/task selesai dianggap release/deploy/pembuktian runtime | Preparation, implementation evidence, release dan deployment terpisah |

## Sesi 1 — Audit ulang berdasarkan tujuan owner

~~~text
Anda bertindak sebagai principal language/compiler dan assurance architect Wolio.
Jalankan sesi 1 rangkaian WOLIO-BLUEPRINT-RESTRUCTURE, bukan implementasi.

Baca WOLIO-SPEC-COMPLETENESS-SESSION-PROMPTS.md dari pembukaan sampai sebelum
Sesi 1, termasuk aturan bersama. Baca seluruh sumber §3 yang relevan, khususnya
ADR-010–013, CORE_V1/V2/V3, contract/semantic/interface, protocol/approval,
diagnostic/evidence, package/extension, implementation/quality/delivery, dan
kontrak task melalui task-index. Periksa status/diff/untracked lebih dulu.

Audit tujuan: pengguna hanya membahas bisnis; compiler umum bersama kontrak
library/framework melaporkan kekurangan yang diketahui; AI tidak mengarang policy.
Verifikasi kritik percakapan sebelumnya terhadap aturan aktif. Jangan menerima
skor subjektif atau menyebut aturan tidak ada bila amendemennya sudah mengatur.

Buat inventory per mekanisme: jaminan yang benar-benar dinyatakan, enforcer,
metode, limitation, authority, task, dan gap. Bedakan language validity,
spec completeness, source mutation, runtime permission, release, dan deployment.
Audit juga expressivity dasar dan apakah pembagian V1–V3 menunda terlalu lama
pembuktian manfaat untuk banking/payment.

Pilih satu walkthrough payment transfer: ownership/authorization, limit, currency,
rounding, ledger, commit_unknown, retry/reconciliation, dan persistence. Nilai
atau kebijakan contoh harus dilabeli ilustrasi, bukan keputusan bisnis owner.
Tambahkan pure interest library, library tanpa main, dan Hello World.

Keluaran: matriks audit berbukti; retain/revise/move/defer per mekanisme; daftar
konflik nyata; scope restructuring; pertanyaan owner yang memang baru; sumber
usulan per topik; peta awal sesi berikut. Jangan mengubah aturan aktif di sesi ini.

Exit criterion: setiap gap utama memiliki counterexample, sumber, layer owner,
dan arah perbaikan. Buat PREP/handoff sesi 2 sesuai §5. Tanpa baseline acceptance,
perubahan status implementasi, commit, atau push.
~~~

## Sesi 2 — Pembagian core, library, runtime, dan authority

~~~text
Jalankan sesi 2 WOLIO-BLUEPRINT-RESTRUCTURE. Baca pembukaan/aturan bersama panduan
ini, PREP sesi 1 rangkaian ini, ADR-010–013, CORE_V1/V2/V3, PROJECT_COVERAGE,
SEMANTIC_MODEL, EXTENSION_BOUNDARIES, implementation specs, DELIVERY_PLAN,
EXECUTION_CONTRACTS dan task contracts terkait. Periksa working tree.

Susun boundary map berdasarkan §4: mana semantik bahasa, runtime/target,
standard library/adapter, framework/domain contract, policy proyek, dan AI client.
Setiap perpindahan wajib menjelaskan enforcement yang tetap tersedia. Jangan
mengeluarkan safety mechanism dari compiler tanpa pengganti yang dapat diperiksa.

Audit secara konkret:
1. mana primitive wajib compiler dan mana convenience library: Decimal policy,
   refinement, streams, resource transaction, actor, secret, schema adapter;
2. kebutuhan abstraksi/generics/interface agar framework dapat dibuat tanpa
   compiler special-case untuk setiap produk;
3. core obligation evaluator versus domain-specific applicability/catalog;
4. satu semantic graph/evidence model dan Context Spine sebagai projection;
5. pemilik normative source untuk setiap fakta; task self-contained tidak boleh
   mendefinisikan semantik alternatif;
6. dependency antar-layer termasuk metadata package yang mungkin diperlukan
   sebelum package manager penuh tersedia;
7. opsi delivery berdasarkan satu workflow industrial yang dapat diverifikasi,
   dibanding mempertahankan V1–V3; jangan renumber task atau memilih deadline baru.

Tinjau MCTS, auto-prune, heuristic analyzer, schema mocks, dan dual-agent Critic
sebagai mekanisme dengan manfaat/biaya yang harus dibuktikan. Jangan mengganti
semua komponen hanya untuk memberi kesan rombak besar. Revisi strategi agent
atau memory model memerlukan alasan workload dan dampak compatibility.

Keluaran: ownership/authority/dependency map, aturan penempatan fitur, proposal
struktur dokumen, retain/move/rewrite list, dan opsi roadmap dengan tradeoff.
Gunakan PREP sebagai lokasi proposal, bukan authority aktif.
Exit: walkthrough memiliki pemilik jelas pada setiap boundary; gap expressivity
tercatat untuk sesi 9. Buat PREP dan handoff sesi 3 sesuai §5.
~~~

## Sesi 3 — Model requirement, decision, dan applicability

~~~text
Jalankan sesi 3 WOLIO-BLUEPRINT-RESTRUCTURE. Baca pembukaan/aturan bersama,
PREP sesi 1–2, SEMANTIC_MODEL, CONTRACT_DESIGN, INTERFACE_CONTRACTS,
EVIDENCE_MODEL, approval/protocol, T023/T030/T032/T033/T040–T044 melalui index.
Periksa authority dan working tree; desain tetap non-normatif pada tahap ini.

Rancang requirement/decision sebagai perluasan model yang sudah ada. Bandingkan
manifest proyek, protected policy file, dan package metadata; pilih bentuk minimum
berdasarkan boundary. Nama “Decision Manifest” adalah istilah kerja, bukan kewajiban
menambah file bila input yang ada cukup.

Definisikan identitas requirement yang tetap ada saat implementasi belum ada,
sumber/versi, scope/root, applicability, selection/default, valid choices,
conflict, authority/delegation, enforcer binding, gate dan invalidation. Pisahkan
operation intent dari requirement bisnis; intent string bukan oracle.

Definisikan root aplikasi/library/adapter/actor, transitive closure, dan hubungan
owner requirement ke implementasi. Penghapusan symbol/effect/pack tidak boleh
menghapus requirement owner. Scope yang tidak dapat dianalisis adalah undetermined,
bukan not_applicable. Pure function masih dapat memiliki obligation rounding.

Modelkan keputusan baru, keputusan yang sudah didelegasikan, perubahan policy,
revocation, conflicting answers, dan default framework. User tidak wajib mengisi
schema; AI menyusun proposal dan authority berasal dari tindakan/jawaban berwenang.
Setiap klaim completeness menyebut sumber kewajiban dan batas pengetahuan.

Gunakan walkthrough transfer, pure interest, library tanpa main, missing limit
implementation, explicit-but-invalid choice, dan applicability yang tidak pasti.
Tulis contoh canonical payload sebagai proposal, beserta schema/version/hash dan
migration implications; jangan mengalokasikan diagnostic ID tanpa registry check.

Exit: kombinasi state memiliki meaning dan gate consequence yang tidak ambigu;
semua contoh dapat ditelusuri tanpa menyamakan selection dengan evidence.
Buat PREP/handoff sesi 4, update matriks dan proposal pointer sesuai §5.
~~~

## Sesi 4 — Kontrak integrasi library/framework pihak ketiga

~~~text
Jalankan sesi 4 WOLIO-BLUEPRINT-RESTRUCTURE. Baca pembukaan/aturan bersama,
PREP sesi 1–3, PACKAGE_MANAGER_SPEC, INTERFACE_CONTRACTS, SEMANTIC_MODEL,
EXTENSION_BOUNDARIES, EVIDENCE_MODEL, protocol/approval, T070/T071, T309,
T316–T319, dan POST_V1_PLAN. Ikuti pemeriksaan working tree.

Desain kontrak integrasi kewajiban pihak ketiga adalah wajib; framework produk,
registry plugin, dan nama “Spec Pack” tidak wajib. Bandingkan metadata package
terkunci, adapter contract, dan manifest policy. Pakai contract_hash/wolio.lock
atau perluasan yang jelas; jangan buat package resolver atau evidence engine kedua.

Definisikan identity/namespace/version/digest/consumer compatibility, requirement
IDs, applicability, valid choices, default constraints/delegation, risk/authority,
enforcer/evidence binding, remediation, serta capability requests tanpa grant.
Kontrak tidak boleh mengubah makna bahasa atau melemahkan core/owner obligations.

Tentukan composition: semua kewajiban applicable harus terpenuhi, defaults hanya
boleh diwariskan dalam batas authority, conflict tidak diselesaikan oleh load order,
ID collision/version mismatch ditolak, dependency rules tidak boleh menghilang.
Kasus contract upgrade melemahkan requirement membutuhkan impact/authority yang
jelas; pin/digest bukan bukti isi benar atau penerbit dipercaya.

Batasi applicability evaluator: finite/bounded input, deterministic semantics,
unknown untuk fakta tidak tersedia, resource limit, tanpa arbitrary host code,
network fetch mutable, atau prompt instruction yang dieksekusi sebagai authority.
Pisahkan executable checker/adapter bila diperlukan beserta sandbox/trust-nya.

Contoh desain: library interest murni dengan rounding requirement; payment adapter
membawa idempotency/commit outcome; REST framework membawa auth/timeout policy.
Trigger tidak boleh hanya mengandalkan nama function atau Net::Http. Library
biasa tanpa metadata khusus tetap dinilai dari source/policy/adapters yang tersedia;
blokir klaim yang tidak tercakup, bukan semua pemakaian library secara otomatis.

Exit: contoh contract valid/invalid, composition/conflict, lock/offline/tamper,
removed-pack requirement, unknown applicability, dan consumer lama memiliki
expected outcome. Core tetap bekerja tanpa pack yang tidak relevan.
Buat PREP/handoff sesi 5; tanpa implementasi framework atau registry.
~~~

## Sesi 5 — Diagnostic, CLI, dan respons AI

~~~text
Jalankan sesi 5 WOLIO-BLUEPRINT-RESTRUCTURE. Baca pembukaan/aturan bersama,
PREP sesi 1–4, DIAGNOSTIC_SPEC, INTERFACE_CONTRACTS, CORE_V1, EVIDENCE_MODEL,
ACCEPTANCE_MATRIX, RELEASE_CRITERIA, T004/T023/T024/T030–T034/T042/T044, dan
kontrak task yang memiliki command/diagnostic ownership. Periksa working tree.

Rancang diagnostic completeness sebagai machine interface untuk agent sekaligus
penjelasan bisnis. Gunakan schema/code lama bila maknanya masih tepat; buat code
baru hanya setelah registry dan compatibility impact diaudit. Minimal diagnostic
proposal memuat obligation/decision ID, authority/source, why-applicable, scope/root,
selection/default, valid choices, risk/impact, enforcer, evidence/method, affected
gate, remediation, AI question, provenance, dan redaction.

Pisahkan dengan tegas:
- diagnostic severity/category dan heuristic certainty;
- selection/applicability state;
- evidence status dan aggregate gate;
- command exit status (`usage/configuration`, source rejection, internal failure,
  atau success sesuai interface yang aktif).

Rancang response classes: `ask_owner`, `safe_default`, `request_contract_or_artifact`,
`unsupported`, `blocked`, `pass_for_scope`, `not_run`, dan `unknown`. `safe_default`
hanya berlaku jika policy/contract memberi delegasi dan tidak menandai decision
`unsafe_to_default`. AI tidak boleh menghapus diagnostic, mengganti oracle, atau
menyamarkan bug compiler sebagai pertanyaan bisnis.

Petakan behavior `init`, `check`, `run`, `test`, `verify`, `inspect`, `impact`,
`build`, agent plan/apply/finalize, dan release ke milestone yang benar. M01 tidak
boleh bergantung pada analyzer M04 atau adapter V3. Run harus melewati capability,
environment authority, quota, dan pre-effect gate; profile development bukan akses
produksi. Warning heuristic tidak menjadi business proof; warning absence tidak
menjadi completeness pass.

Acceptance design wajib mencakup:
1. Hello World tidak menerima warning domain yang tidak relevan;
2. pure library tidak dipaksa memilih REST/database;
3. public operation tanpa intent tetap `WOLIO-LINT-005`;
4. missing owner decision/enforcer menjadi unresolved/unknown dan memblokir gate
   yang benar, tanpa berubah menjadi parser/type error;
5. missing contract, unsupported schema, atau unavailable adapter mempunyai status
   yang jelas dan tidak memperoleh pass;
6. applicability undetermined tidak menjadi not_applicable;
7. invalid/unauthorized/conflicting explicit choice ditolak;
8. old JSON consumer tidak salah menafsirkan completeness diagnostic sebagai pass;
   field additive hanya cukup bila meaning status/gate lama tetap benar, selain
   itu gunakan version negotiation/major bump dengan explicit rejection;
9. source spans, ordering, schema version, redaction, dan null target konsisten;
10. repair hint tidak menyarankan suppression, policy weakening, oracle replacement,
    capability escalation, atau penghapusan boundary.

Rancang satu transcript AI singkat untuk payment transfer: diagnostic -> pertanyaan
owner -> jawaban -> manifest update -> recheck. Pisahkan pertanyaan bisnis dari
permintaan artefak teknis dan unsupported compiler feature. Jangan mengklaim fixture
sudah dijalankan. Buat PREP/handoff sesi 6.
~~~

## Sesi 6 — Otonomi agent, policy trust, dan execution safety

~~~text
Jalankan sesi 6 WOLIO-BLUEPRINT-RESTRUCTURE. Baca pembukaan/aturan bersama,
PREP sesi 1–5, APPROVAL_MATRIX_V1, LOCAL_PROTOCOL_V1, MUTATION_SCHEMA_V1,
EVIDENCE_MODEL, CONTRACT_DESIGN, DIAGNOSTIC_SPEC, T040–T044, T070/T071,
T309, DELIVERY_POLICY, dan RELEASE_CRITERIA. Periksa working tree.

Audit apakah otonomi agent sesuai arah owner: tidak ada routine code review, tetapi
policy/authority dan external boundary tetap dilindungi. Bedakan:
- private implementation edit dalam delegasi yang sama;
- public compatibility change;
- capability/target/quota expansion;
- policy/oracle/manifest/contract mutation;
- perubahan semantik berisiko pada payment/auth/secret/persistence/retry/retention;
- bug/diagnostic repair tanpa perubahan business decision.

Review apakah tiga HUMAN_REQUIRED triggers aktif terlalu sempit atau sudah cukup
ketika digabung dengan policy/contract authority. Jangan membuat semua internal
edit harus ditinjau manusia. Aturan harus memungkinkan agent memperbaiki code dalam
policy yang sama, tetapi mencegah agent mengubah policy untuk mendapatkan pass.
Perubahan business decision adalah owner action; perubahan implementasi dalam
keputusan yang sama adalah autonomous candidate yang tetap melewati evidence.

Tentukan trust model konkret untuk policy/oracle/manifest/contract, approval record,
lockfile, compiler, runtime, sandbox, adapter, backend, dan release controller.
Hash, signature, non-agent-writable location, revocation, expiry, snapshot binding,
dan host/CI enforcement harus dibedakan. Jangan menganggap path bernama protected
sebagai aman tanpa permission model.

Audit LOCAL_PROTOCOL bahwa generated code/untrusted component tidak berjalan dengan
ambient OS authority. Tentukan minimum pre-run sandbox, network/filesystem/credential
boundary, quotas, cleanup, component/OCI digest, and failure behavior. Missing
sandbox/runtime menghasilkan blocked/not_run sesuai gate; metadata JSONL bukan
operating-system sandbox.

Acceptance design:
- agent mengubah policy/oracle/default/contract lalu mencoba finalize;
- agent meminta capability melalui dependency metadata;
- safe delegated default diterapkan tanpa approval baru;
- code repair dalam policy yang sama tetap AUTO bila semua gates pass;
- payment logic berubah tanpa API change dan risk policy mendeteksinya;
- approval expired/revoked/replayed atau snapshot mismatch ditolak;
- generated code mencoba ambient network/filesystem/credential;
- sandbox cleanup atau quota failure tidak menjadi success;
- pending POST_REVIEW tidak lolos release.

Jangan mengklaim sandbox sudah tersedia hanya karena spesifikasi menyebut namespace,
seccomp, cgroups, Docker, atau WASI. Buat PREP/handoff sesi 7.
~~~

## Sesi 7 — Evidence, enforcer, release, dan deployment separation

~~~text
Jalankan sesi 7 WOLIO-BLUEPRINT-RESTRUCTURE. Baca pembukaan/aturan bersama,
PREP sesi 1–6, EVIDENCE_MODEL, CONTRACT_DESIGN, DIAGNOSTIC_SPEC,
APPROVAL_MATRIX_V1, LOCAL_PROTOCOL_V1, INTERFACE_CONTRACTS, T032/T040–T044,
T070/T071/T074, DEFINITION_OF_DONE, RELEASE_CRITERIA, dan task contracts terkait.
Periksa working tree.

Rancang tuple evidence yang mengikat seluruh input yang benar-benar memengaruhi
obligation: source, semantic graph, manifest/decision, policy/oracle, contract/pack,
lock/source closure, schema/generator, adapter/enforcer, target/profile, toolchain,
runtime/backend, test/fuzz/integration input, and normalized snapshot. Bedakan
identity hash dari trust/authority dan hasil evidence dari provenance.

Tentukan invalidation ketika salah satu bound input berubah, termasuk perubahan
applicability/root, default, delegasi, target, contract composition, schema closure,
adapter, enforcer, policy, oracle, toolchain, atau capability. Evidence lama tidak
boleh pass untuk tuple baru; `unknown`/`not_run` tetap tersimpan sebagai child result.

Untuk kewajiban production, harus ada named production enforcer. Refinement atau
fuzz tidak membuktikan cross-record ledger balance. Optional `requires`/`ensures`
dan Critic properties tetap fuzz-only bila aturan aktif demikian. Schema-valid
payload bukan business oracle. Transaction rollback hanya adapter scope; external
effect/actor restart/commit_unknown memerlukan adapter/application policy dan
reconciliation evidence.

Pisahkan gate:
- pre-effect execution;
- source mutation acceptance;
- verify/finalize;
- Wolio toolchain release;
- financial/application deployment.
Compiler check, finalize, dan `wolio release` tidak memberikan deployment authority.
Target industrial berasal dari authority yang terikat evidence, bukan flag kandidat.

Acceptance design:
1. semua required records pass pada normalized tuple yang sama;
2. fail, unknown, not_run, missing enforcer, dan stale menghasilkan aggregate yang
   benar dan memblokir gate terkait;
3. non-applicable hanya absent dengan policy-derived reason yang direkam;
4. agent mengubah owner policy/oracle untuk menghilangkan gap ditolak;
5. decision/contract/schema/adapter berubah setelah verify menginvalidasi evidence;
6. payment transfer tanpa ledger enforcer tidak bisa difinalisasi industrial;
7. missing integration runtime tidak disimulasikan pass;
8. toolchain release tetap terpisah dari application deployment;
9. unaffected evidence hanya reuse bila closure/provenance hash benar-benar sama;
10. global regression menghitung removed edges dan domain obligations;
11. enforcer yang disebut tetapi tidak mendominasi jalur efek/commit tidak cukup;
12. alat uji/host harness yang dikendalikan generator tidak dapat menerbitkan
    evidence tepercaya atau mengubah hasil pass/fail sendiri.

Susun paket amendemen evidence, release, approval, protocol, quality, dan task
mapping untuk integrasi sesi 10; jangan mengaktifkan sebagian aturan di sesi desain.
Buat PREP/handoff sesi 8.
~~~

## Sesi 8 — Vertical slice perbankan, payment, dan cryptocurrency

~~~text
Jalankan sesi 8 WOLIO-BLUEPRINT-RESTRUCTURE untuk memvalidasi desain pada workload
industrial yang diprioritaskan. Baca pembukaan/aturan bersama, PREP sesi 1–7,
ADR-011/012/013, CONTRACT_DESIGN, CORE_V2/V3, EVIDENCE_MODEL,
ACCEPTANCE_MATRIX, RELEASE_CRITERIA, T205, T308–T311, T316–T320, serta task
contracts yang menjadi owner. Periksa working tree.

Gunakan satu alur utama payment transfer. Variasikan actor/tenant/ownership,
authentication/authorization, transfer limit, currency identity, scale/rounding,
conversion provenance, ledger invariant/enforcer, transaction scope,
rejected/rolled_back/rollback_failed/committed/commit_unknown, operation identity,
retention, reconciliation, persistence/replay, audit, secrets, capability, quota,
rate limit, and observability.

Bedakan retention deduplication dari retensi data pribadi/audit. Petakan sumber
kebijakan klasifikasi, redaction, penghapusan, yurisdiksi, dan kebutuhan pemulihan
layanan tanpa mengarang aturan hukum atau durasi universal. Library dapat membawa
default berwenang; compiler tidak memilih yurisdiksi atas nama pengguna.

Untuk cryptocurrency, jangan menganggap Decimal scale 6 menyelesaikan kebutuhan.
Audit explicit decision untuk amount representation, chain/network identity, nonce,
fee, signature/key custody, confirmation/finality, reorg, replay, timeout, and
external custody adapter. Pilih hanya yang benar-benar dipakai walkthrough; sisanya
candidate/deferred. Crypto library/adapter contract tidak memberi compiler
semantik consensus secara otomatis.

Nilai `enforcer` tidak cukup berupa nama komponen. Tunjukkan bahwa seluruh jalur
commit/effect yang relevan wajib melewati guard/constraint, apa yang terjadi bila
guard gagal atau adapter tidak tersedia, dan evidence yang mengikat artefaknya.
Per-value refinement, closed enum, dan sandbox tidak membuktikan transition legality.

Untuk setiap obligation tulis mapping lengkap:
source/version, layer, analysis root, applicability reason, decision/default,
authority, enforcer, evidence/method, diagnostic, gate, task/phase, acceptance,
limitation, invalidation.

Uji skenario:
- lengkap dan dapat dirilis pada scope yang dinyatakan;
- owner limit ada tetapi implementasi hilang;
- rounding/currency/authorization/ledger policy unresolved;
- duplicate request dan timeout setelah commit;
- actor restart setelah external effect;
- adapter/schema/enforcer tidak tersedia;
- policy berubah setelah evidence;
- pure interest calculation tanpa I/O;
- exported library operation tanpa main;
- malformed/untrusted external input dan secret redaction;
- schema valid tetapi business oracle tidak ada;
- unsupported chain/target/runtime tidak diam-diam fallback.

Tambahkan dua transfer concurrent pada saldo yang sama: ledger seimbang dan
atomic transaction tidak otomatis mencegah overdraft, double spend, atau salah
rekening. Tentukan isolation/serialization, unique durable identity, guard pada
snapshot yang sama, dan failure/reconciliation behavior adapter. Recovery data,
migration/replay, dan audit trail harus tetap cocok setelah crash atau perubahan
policy. Jangan menurunkan isolation diam-diam agar test lulus.

Pertahankan boundary ADR-012: Decimal unitless fixed-scale 6, currency/policy
explicit; ledger balance membutuhkan production enforcer; transaction resource-local;
no exactly-once dari actor restart; retry/replay identity/version rules explicit.
Jangan menambah universal money type, outbox, reconciliation service, atau crypto
consensus keyword hanya untuk membuat walkthrough lulus.

Hasil sesi adalah validasi desain dan daftar gap, bukan evidence atau transaksi nyata.
Buat PREP/handoff sesi 9.
~~~

## Sesi 9 — Generalitas marketplace, microservices, AI, dan target systems

~~~text
Jalankan sesi 9 WOLIO-BLUEPRINT-RESTRUCTURE untuk memeriksa bahwa core tetap
berguna di luar fintech tanpa mengklaim semua domain telah selesai. Baca pembukaan,
PREP sesi 1–8, ADR-011/013, EXTENSION_BOUNDARIES, CORE_V1/V2/V3,
PACKAGE_MANAGER_SPEC, SEMANTIC_MODEL, implementation/quality/delivery docs, dan
kontrak task terkait. Periksa working tree.

Validasi tiga walkthrough kecil:
1. marketplace: order state, inventory, pricing, refund, tenant/authorization;
2. microservice: API schema, auth, timeout/retry/idempotency, observability,
   compatibility, persistence;
3. aplikasi AI yang memanggil model service: provider/model version, data policy,
   cost/quota, timeout/fallback, secret, nondeterministic output.

Bedakan aplikasi yang menggunakan AI service dari compiler tensor/GPU. Untuk tensor,
GPU, native OS, bare metal, driver, atau kernel, tulis target/representation/ABI/
resource/ownership/verification decision yang diperlukan. Jangan menambah syntax
atau backend hanya karena contoh disebut. Tentukan feature mana cukup sebagai
library/adapter contract dan mana memerlukan perubahan core/compiler/runtime.

Audit expressivity dengan contoh yang benar-benar dapat ditulis memakai grammar:
- semua stream callback saat ini pure; bagaimana batch I/O yang jumlahnya mengikuti
  data, retry terbatas, dan service lifetime diekspresikan tanpa hidden host loop;
- generic library/interface abstraction, resource acquisition/lifetime di actor,
  dan batas supervise untuk service yang perlu hidup lama;
- amount crypto berskala lebih dari 6, integer besar, dan pemisahan numeric AI dari
  kebijakan uang; tidak ada coercion atau rounding yang mengubah arti diam-diam;
- boot/interrupt/device I/O dan memory budget bare metal tidak disamakan dengan
  runtime Linux/WASI, CoW/refcount atau ordinary library API.

Jika primitive tidak cukup, tunjukkan gap serta alternatif minimum (core, runtime,
trusted adapter, atau explicitly unsupported), compatibility dan owning task.
Jangan menyatakan “bisa di library” tanpa menunjukkan bagaimana library tersebut
dapat diekspresikan. Jangan pula memperluas source dengan unsafe sebagai jalan pintas.

Cari overblocking (Hello World/pure library diminta keputusan domain) dan
underblocking (framework contract tidak memberi enforcer, opaque adapter dianggap
pass, target unsupported mendapat fallback). Validasi bounded applicability,
contract composition, and unknown behavior pada setiap contoh.

Exit: core invariants tetap sama; tiap perluasan memiliki workload, gap, owner,
target, acceptance, dan reopen trigger. Buat PREP/handoff sesi 10.
~~~

## Sesi 10 — Konsolidasi normative blueprint dan migrasi roadmap

~~~text
Jalankan sesi 10 setelah owner/arahannya cukup untuk keputusan yang bergantung pada
produk. Baca pembukaan/aturan bersama, PREP sesi 1–9, semua sumber §3 yang berubah,
DOCUMENT_AUTHORITY, baseline, implementation/quality/delivery docs, task-index,
EXECUTION_CONTRACTS, dan task contracts terdampak. Periksa status/diff/untracked.

Satukan hasil menjadi satu kandidat blueprint. Untuk setiap aturan perubahan,
siapkan ADR/compatibility entry dengan:
old rule, new rule, rationale, authority, affected language/protocol/manifest/
contract/evidence/runtime/ABI/data scopes, migration, fixtures, tasks, release
impact, and owner decision.

Audit single-source-of-truth. Setiap fact harus memiliki satu owner authority;
Context Spine, decision matrix, contract metadata, and evidence may reference it
without copying a conflicting normative definition. Remove duplicate or historical
rules only when the authority register identifies them as superseded; preserve
history labels.

Buat migration matrix dari V1–V3/task IDs lama ke:
retained; revised in place; moved to another milestone; deferred; superseded;
atau proposed replacement. ID task lama tidak didaur ulang atau direnomori.
Perubahan milestone/lokasi mempertahankan identitas; pengganti memakai ID baru
yang sah dan menunjuk lineage lama melalui migration map. Nasib task lama harus
jelas tanpa menghapus riwayat atau mengarang status eksekusi.
Jika roadmap harus dirombak besar, lebih baik mengusulkan baseline/revision baru
secara eksplisit daripada menyebut task lama masih memenuhi semantic contract yang
berbeda.

Sinkronkan hanya dokumen yang authority/owner-nya benar-benar terdampak:
DOCUMENT_AUTHORITY, baseline/coverage, language/semantic/interface/protocol/
evidence, extension/package, implementation, quality, delivery, acceptance, task
contract, indexes, and glossary/navigation as applicable. Cek compatibility axes:
language, protocol/mutation, decision/contract schema, Context Spine, evidence,
runtime ABI, persisted data, and target/backend.

Keluaran: candidate normative tree, ADR list, migration map, affected-task list,
open owner decisions, and explicit no-implementation statement. Buat PREP/handoff
sesi 11. Jangan menerima/freeze baseline atau mengubah task status.
~~~

## Sesi 11 — Task contract, dependency, acceptance, dan benchmark redesign

~~~text
Jalankan sesi 11 setelah kandidat blueprint sesi 10 tersedia. Baca pembukaan,
PREP sesi 1–10, DOCUMENT_AUTHORITY, baselines, implementation/quality/delivery,
EXECUTION_CONTRACTS, task-index, dan setiap task contract yang berada di migration
map. Periksa working tree.

Audit task sebagai pembaca tanpa riwayat:
1. setiap behavior memiliki tepat satu task owner;
2. task self-contained mencantumkan authority, scope, crates/boundaries, diagnostics,
   compatibility, evidence, acceptance, and limitations;
3. dependencies acyclic, version-gated, dan tidak meminta fitur future milestone;
4. contract/manifest/pack support memiliki task owner sebelum framework task;
5. owner acceptance dan external prerequisite tetap gate readiness;
6. common Rust/document checks dibedakan dari compiler/runtime/production evidence;
7. missing tool/service tetap blocked/not_run, tidak simulated pass;
8. no task claims human code review is required for routine internal edits, atau
   claims that AUTO is proof of business correctness.

Redesign benchmark/evaluation untuk menguji workflow, bukan hanya jumlah diagnostic:
- business prompt -> AI question -> owner decision -> manifest;
- implementation repair dalam policy yang sama;
- unresolved/unknown/invalid/default decisions;
- requirement erasure dan contract/oracle tampering;
- payment transfer duplicate/commit_unknown/reconciliation;
- pure library financial policy;
- Hello World overblocking;
- library/framework contract missing/stale/conflicting;
- unsupported target/AI adapter/bare metal boundary;
- evidence invalidation dan release/deployment separation.

Pisahkan baseline perbandingan: bahasa biasa, Wolio core, dan Wolio dengan kontrak
domain yang sama. Samakan requirement, oracle, budget agent, dan akses tool agar
keuntungan tidak hanya berasal dari tambahan informasi. Jangan berasumsi Wolio
pasti unggul; negative/inconclusive results tetap dilaporkan.

Benchmark mengukur pass/fail terhadap acceptance dan limitation, repair safety,
false positive/negative terhadap corpus berlabel, pertanyaan bisnis yang perlu vs
berulang, human code-review count, latency/cost, evidence completeness,
dan negative findings. Kasus held-out/beragam seed harus terekam untuk replay;
fixed seed dan test yang terlihat saja bukan pertahanan terhadap overfitting.
Jangan menyimpulkan business correctness dari benchmark
compiler atau Critic. Pindahkan benchmark ke task/milestone yang punya owner,
dataset/provenance, dan available runtime; jangan menambah dependency hanya sebagai
placeholder.

Keluaran: corrected task map, dependency DAG, acceptance matrix, benchmark plan,
open implementation prerequisites. Buat PREP/handoff sesi 12; status task tetap
solely di `.execution/task-status.md`.
~~~

## Sesi 12 — Audit adversarial dan kesiapan owner review

~~~text
Jalankan sesi 12 sebagai audit akhir rangkaian WOLIO-BLUEPRINT-RESTRUCTURE. Baca
pembukaan/aturan bersama, PREP sesi 1–11, candidate normative tree/migration map,
all changed sources in §3, baseline/authority/current-state/task-status/
baseline-acceptance, dan task contracts. Periksa git status, diff, untracked,
serta perubahan pengguna pada WOLIO-BLUEPRINT-SESSION-PROMPTS.md.

Audit dokumentasi, bukan compiler/runtime result. Jangan klaim blueprint complete
jika owner decision, target, enforcer, contract trust, task owner, atau compatibility
masih hilang. Deferred scope yang memiliki reason/reopen trigger tidak dianggap
missing session, tetapi tidak boleh menjadi hidden release blocker.

Minimal audit scenarios:
1. Hello World check/run tanpa domain warning yang tidak relevan;
2. pure library dan exported operation tanpa main;
3. public operation tanpa intent tetap memakai LINT-005;
4. payment transfer lengkap pada scope tertentu;
5. owner limit/ledger/auth/retry requirement tanpa implementasi;
6. missing enforcer/oracle/contract/schema/runtime menjadi unknown/not_run;
7. agent menghapus boundary atau mengubah policy/oracle/manifest;
8. safe delegated default versus unsafe-to-default;
9. internal high-risk semantic change dengan public API tetap;
10. stale policy/contract/schema/toolchain/evidence;
11. commit_unknown, duplicate retry, actor restart, reconciliation;
12. missing sandbox/cleanup/credential boundary;
13. warning heuristic tidak menjadi business proof;
14. profile/flag lokal tidak menurunkan industrial target;
15. pack capability escalation, conflict, stale digest, removed requirement;
16. AI service versus tensor/GPU/bare metal unsupported target;
17. finite workload quota/cost failure;
18. old JSON consumer, Context Spine, and compatibility axes;
19. compiler/backend/release tidak memberi deployment authority;
20. setiap bumerang §7 terpetakan ke acceptance, limitation, atau deferred decision.

Untuk tiap skenario tulis source/authority, layer, root/scope, applicability,
selection/default, authority, enforcer, evidence, diagnostic/response, expected
gate, task/version, fixture design, and limitation. Expected bukan hasil eksekusi.

Pemeriksaan minimum yang benar-benar dijalankan:
- `git diff --check`;
- local Markdown link/reference check terhadap file yang diubah;
- cross-reference task, diagnostic, contract, version, profile, and schema IDs;
- search aturan lama yang bertentangan atau masih diklaim aktif;
- inspect untracked files;
- verify migration map covers every changed authority and task.

Buat PREP report final. Perbarui current-state/task-status hanya untuk fakta
preparation. Jangan menerima/freeze baseline, memulai T001, membuat implementation
evidence, commit, atau push.
~~~

## 8. Kriteria hasil siap untuk owner review

Rangkaian sesi siap diserahkan kepada owner jika menghasilkan seluruh hal berikut:

- product claim yang dibatasi pada declared/analyzable obligations;
- pembagian jelas core compiler, runtime/target, library/adapter, framework
  Assurance Contract, project policy/manifest, dan AI dialogue;
- satu semantic graph, satu evidence model, dan provenance yang tidak tumpang tindih;
- Decision/requirement model dengan applicability, selection, default, authority,
  enforcer, evidence, gate, limitation, dan invalidation yang terpisah;
- respons AI yang menjelaskan gap dengan pertanyaan bisnis, pilihan, dampak, dan
  batas pengetahuan;
- contract integrasi pihak ketiga yang mengikat package/lock/digest tanpa memberi
  privilege atau assurance otomatis;
- aturan otonomi yang memungkinkan internal implementation repair tanpa routine
  code review, tetapi mencegah self-approval dan policy/oracle tampering;
- pre-effect execution gate, sandbox/trust boundary, dan release/deployment
  separation;
- vertical slice payment/fintech dengan negative cases, production enforcer,
  commit uncertainty, retry/reconciliation, dan persisted replay boundary;
- generalization review untuk marketplace, microservices, AI service, crypto, dan
  target systems tanpa mengklaim fitur yang belum ada;
- migration map old/new authority, version compatibility, task ownership, dan
  acceptance/benchmark changes;
- daftar owner decisions, blockers, deferred scope, dan reopen triggers.

Jika hanya ada daftar warning tetapi belum ada owner authority, contract/enforcer,
evidence binding, response behavior, dan gate, blueprint belum siap. Jika task
lama dipakai untuk semantic baru tanpa migration/ADR, blueprint belum siap. Jika
bare metal/GPU/crypto ditambahkan sebagai marketing label tanpa target/runtime/
verifier contract, blueprint belum siap.

Rangkaian ini tidak mengubah baseline acceptance. Owner tetap memutuskan apakah
candidate blueprint diterima, dibekukan, diamendemen, atau dikembalikan untuk
perbaikan; setelah itu barulah aturan `READY`/`T001` dari repository berlaku.
