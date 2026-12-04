# Prompt revisi fondasi blueprint Wolio

Dokumen ini adalah panduan kerja non-normatif untuk pemilik proyek. Isinya bukan
amendemen spesifikasi, penerimaan baseline, atau otorisasi memulai implementasi.
Keadaan repository harus dibaca ulang pada setiap sesi; nomor revisi, nomor laporan,
dan daftar task tidak boleh diasumsikan tetap sama dengan saat panduan ini dibuat.

## Cara menggunakan

Jalankan enam sesi secara berurutan pada repository yang sama. Salin isi satu blok
prompt ke satu chat. Setiap prompt memuat instruksi pembukaan dan penyelesaian
sendiri sehingga tidak memerlukan riwayat percakapan ini. Baca hasil sesi sebelum
melanjutkan, terutama jika ada keputusan produk yang belum terjawab.

Setiap sesi menyelesaikan satu amendemen dokumentasi yang konsisten, termasuk
referensi dan kontrak task yang terdampak. Sesi terakhir memeriksa keseluruhan;
bukan alasan untuk membiarkan kontradiksi terbuka selama sesi sebelumnya.

Panduan ini tidak perlu dimasukkan ke DOCUMENT_AUTHORITY sebagai spesifikasi
bahasa. Gunakan dokumen otoritatif yang sudah ada untuk menyimpan aturan hasil
revisi. Laporan PREP menyimpan alasan, bukti pemeriksaan, dan handoff antar-sesi.

## Sesi 1 — Audit fondasi dan batas produk

~~~text
Anda bertindak sebagai senior language/compiler architect untuk Wolio.

Tujuan pemilik: bahasa khusus industrial vibe coding, dengan generasi dan perubahan
kode tanpa review kode manual rutin. Prioritas utama perbankan dan fintech.
Kenyamanan penulisan manual dan proyek kecil bukan prioritas. Fondasi harus memberi
ruang untuk systems software dan komputasi AI, dengan kompleksitas awal minimal.

Baca AGENTS.md, .blueprint/DOCUMENT_AUTHORITY.md, BASELINE-V1/V2/V3.md,
.execution/current-state.md, .execution/task-status.md, baseline-acceptance.md bila
ada, .blueprint/04-tasks/EXECUTION_CONTRACTS.md, dan task-index.md. Periksa git
status/diff sebelum mengedit dan pertahankan perubahan pengguna. Ikuti sumber
otoritatif untuk fakta yang berlaku. Baca laporan PREP terbaru yang relevan; usulan
non-normatif tidak otomatis menggantikan spesifikasi aktif. Khusus Context Spine,
baca PREP-0009 dan setiap arahan pengganti yang lebih baru; PREP-0008 sudah digantikan.

Lakukan audit berbasis dokumen terhadap keputusan yang mahal diubah setelah
implementasi: semantik numerik, kontrak, transaksi, efek, memory/resource model,
interop, compiler IR, representasi data, versi dan kompatibilitas.

Kelompokkan setiap temuan menjadi:
- sudah cukup; tidak perlu perubahan;
- perlu klarifikasi atau batas arsitektur sekarang;
- perlu perilaku dalam roadmap finansial yang ada;
- perluasan masa depan yang belum perlu diimplementasikan;
- keputusan produk yang belum dapat disimpulkan dari arahan pemilik.

Untuk setiap perubahan yang direkomendasikan, berikan sumber aturan lama, masalah
konkret, contoh workload pemicu, usulan terkecil, biaya kompleksitas, kompatibilitas,
dan dokumen/task yang terdampak. Jangan mengarang kekurangan yang sudah ditangani.
Audit eksplisit bahwa penolakan float, WASI-only interop, fixed-scale Decimal,
layout koleksi, kontrak fuzz-only, dan batas resource mungkin memiliki konsekuensi
berbeda bagi fintech, layanan systems di atas OS, serta tensor/GPU.

Tegaskan target workflow tanpa review kode manual dan batas jaminan teknisnya.
Jangan menjanjikan 100% bebas bug, oracle AI selalu benar, atau penghilangan seluruh
otoritas bisnis. Rumuskan peran sumber kebijakan bisnis, agen implementasi, verifier,
dan mekanisme rilis. Pertahankan pemisahan static/runtime/test/property_fuzz evidence.

Perjelas cakupan systems: layanan infrastruktur di atas OS dapat menjadi arah
perluasan; kernel/driver/bare metal belum boleh diklaim didukung tanpa keputusan
tambahan. Pisahkan aplikasi yang memakai AI dari kompilasi tensor/GPU. Ini adalah
batas klaim dan arah perluasan, bukan penambahan implementasi fitur tersebut.

Amendemen sesi ini terbatas pada tujuan produk, klasifikasi jaminan, cakupan, dan
prinsip perluasan yang dapat diturunkan dari arahan pemilik. Gunakan dokumen yang
sudah ada; buat ADR hanya bila diperlukan untuk merekam perubahan keputusan,
menggunakan nomor yang belum terpakai. Rekomendasi detail sesi berikutnya disimpan
sebagai proposal dalam laporan, bukan aturan aktif yang setengah disinkronkan.
Jika pilihan mengubah tujuan produk atau prinsip keselamatan, jelaskan alternatif
dan minta keputusan spesifik; lanjutkan bagian lain yang tidak bergantung padanya.

Jangan menambah MLIR, GPU backend, tensor/autodiff, framework plugin, versi baru,
atau task implementasi sekadar untuk berjaga-jaga. Hindari merancang semua fitur
masa depan. Tetapkan batas yang bisa dikembangkan dan alasan kapan perluasan layak.

Selesaikan dengan pemeriksaan dokumentasi yang relevan: diff, tautan, referensi,
konsistensi istilah dan batas versi. Catat hasil sebenarnya. Buat laporan PREP
dengan nomor berikutnya setelah memeriksa registry, termasuk keputusan, proposal,
berkas berubah, pemeriksaan, pertanyaan tersisa dan handoff sesi 2. Tautkan dari
current-state dan catat pekerjaan persiapan hanya di task-status. Jangan menandai
task implementasi READY/DONE, menerima/freeze baseline, menjalankan tes compiler
yang belum ada, atau commit/push. Jawaban akhir harus membedakan perubahan aktual
dari rekomendasi yang belum menjadi spesifikasi.
~~~

## Sesi 2 — Verifikasi dan rilis tanpa review kode manual

~~~text
Revisi blueprint Wolio untuk memperkuat workflow industrial vibe coding tanpa
review kode implementasi manual, dengan prioritas perbankan dan fintech.

Baca AGENTS.md, DOCUMENT_AUTHORITY, BASELINE-V1/V2/V3, current-state, task-status,
EXECUTION_CONTRACTS, task-index, dan laporan PREP hasil sesi audit fondasi terbaru.
Semua path blueprint berada di .blueprint/ dan catatan eksekusi di .execution/.
Periksa git status/diff; pertahankan perubahan pengguna. Usulan laporan tidak boleh
dianggap keputusan owner atau menggantikan spesifikasi aktif tanpa amendemen.
Jika sesi 1 belum tersedia, lakukan audit terfokus kebutuhan sesi ini terlebih dulu.

Audit lalu amendemen CONTRACT_DESIGN, EVIDENCE_MODEL, aturan approval/mutation,
release criteria, serta baseline dan kontrak task terkait sesuai kebutuhan.

Pastikan:
1. Setiap jaminan memiliki cakupan, pihak yang menegakkan, metode pemeriksaan,
   serta hasil ketika kewajiban gagal, tidak dijalankan, atau belum diketahui.
2. Sumber aturan bisnis/oracle dapat ditelusuri dan tidak boleh ditulis ulang
   agen implementasi hanya agar kandidat lolos. Critic independen tidak dianggap
   bukti kebenaran universal; schema valid tidak dianggap perilaku bisnis benar.
3. Refinement dan pemeriksaan runtime dibedakan dari kontrak optional fuzz-only.
   Invarian yang wajib berlaku saat produksi tidak boleh hanya bergantung pada
   pemeriksaan fuzz. Tetapkan aturan memilih mekanisme penegakannya; jangan
   otomatis mengaktifkan semua requires/ensures sebagai guard produksi atau
   mengklaim semua properti dapat dibuktikan statis.
4. Gerbang penerimaan perubahan terikat pada snapshot, kebijakan, dependensi,
   toolchain, adapter dan input bukti yang relevan. Perubahan input membatalkan
   bukti terkait. Bukti tidak lengkap tidak boleh menjadi pass.
5. Bedakan penerimaan perubahan kode, rilis toolchain bahasa, dan deployment
   aplikasi finansial. Jangan menyamakan compiler check dengan izin deployment.
6. Sebutkan komponen yang dipercaya: compiler/verifier, runtime, adapter, backend,
   dan sumber oracle. Pemeriksaan bentuk IR tidak membuktikan bahwa seluruh
   transformasi compiler mempertahankan perilaku.

Gunakan contoh spesifikasi negatif: agen melemahkan oracle, mengganti kebijakan,
memakai bukti snapshot lama, dan lolos uji tetapi melanggar invarian produksi.
Nyatakan hasil yang diharapkan dan pemilik pemeriksaannya; ini rancangan acceptance,
bukan tes yang telah dijalankan. Gunakan status/schema yang ada bila cukup.

Jangan menambahkan theorem prover/SMT wajib, layanan audit baru, atau kewajiban
human code review untuk setiap perubahan. Pertahankan otorisasi perubahan internal
yang sudah diberikan kebijakan. Minta keputusan hanya jika benar-benar mengubah
prinsip produk atau perluasan kewenangan yang belum diarahkan pemilik.

Context Spine tetap keluaran teknis otomatis sesuai arahan terbaru PREP-0009
atau penggantinya; jangan menambahkan metadata bisnis manual ke dalamnya sebagai
syarat pekerjaan sesi ini.

Sinkronkan seluruh aturan dan task yang terdampak dalam sesi ini; gunakan satu
sumber per fakta. Catat konflik nyata di blockers sesuai aturan repository, lalu
selesaikan melalui amendemen bila dapat diselesaikan dari arahan yang tersedia.
Periksa diff, tautan, referensi dan konsistensi dokumentasi; laporkan hasil aktual.
Buat PREP berikutnya dengan keputusan, perubahan, batas yang masih terbuka dan
handoff sesi 3; perbarui current-state serta task-status untuk pekerjaan persiapan.
Tidak ada implementasi, baseline acceptance/freeze, commit, atau push.
~~~

## Sesi 3 — Fondasi uang, transaksi, dan kegagalan finansial

~~~text
Revisi blueprint Wolio agar fondasi perbankan/fintech mempunyai semantik keuangan
dan kegagalan yang jelas, dengan kompleksitas tambahan sekecil mungkin.

Baca AGENTS.md, DOCUMENT_AUTHORITY, BASELINE-V1/V2/V3, current-state, task-status,
EXECUTION_CONTRACTS, task-index, dan laporan PREP sesi 1–2 terbaru. Periksa git
status/diff dan pertahankan perubahan pengguna. Gunakan sumber otoritatif yang
aktif; jangan menganggap rekomendasi yang tertunda sebagai keputusan owner.
Bila laporan sesi sebelumnya tidak ada, audit terfokus dulu dan catat kekosongannya.

Audit CORE_V2/CORE_V3, CONTRACT_DESIGN, spesifikasi runtime/ABI, evidence, task
Decimal/transaksi/resource/actor, dan acceptance terkait. Periksa yang sudah ada
sebelum mengusulkan fitur baru.

Tentukan amendemen minimum untuk hal berikut:
- Uang memiliki identitas mata uang dan aturan skala/rounding yang eksplisit.
  Decimal sekarang berskala 6; jangan mengubah makna tipe atau literal yang ada
  diam-diam. Nilai apakah kebutuhan tambahan bisa melalui tipe nominal/pustaka
  atau tipe baru kelak. Berikan contoh hitungan yang menunjukkan alasan keputusan.
- Aturan lintas saldo/ledger memiliki mekanisme penegakan produksi dan batas
  atomisitas yang jelas. Refinement nilai individual belum membuktikan keseimbangan
  debit-kredit. Optional ensures fuzz-only tetap dibedakan dari guard produksi.
- Transaksi hanya mengklaim rollback dalam batas resource/adapter yang mendukung.
  Definisikan nasib efek network/filesystem di dalam transaksi: penolakan, penundaan
  atau mekanisme eksplisit lain, tanpa menjanjikan rollback universal.
- Bedakan penolakan sebelum commit, kegagalan rollback, dan hasil commit yang belum
  diketahui karena koneksi putus. Jangan menyamakan timeout dengan pembayaran gagal.
- Retry dan deduplikasi perlu identitas operasi serta cakupan/durasi jaminan yang
  jelas. Tentukan penanganan crash dan pemulihan. Restart actor tidak berarti efek
  eksternal dibatalkan atau pesan otomatis dikirim tepat sekali.
- Evolusi schema/data persisted, compatibility dan replay harus memiliki batas
  versi yang jelas. Jangan menyamakan nama field stabil dengan migrasi data aman.

Gunakan minimal skenario: transfer sukses; dana tidak cukup; permintaan duplikat;
timeout setelah commit; crash sebelum respons; pembulatan biaya; saldo berubah
secara konkuren; perubahan schema. Untuk masing-masing tulis invarian, hasil yang
diizinkan, pemilik enforcement, dan bukti yang diperlukan.

Pisahkan tanggung jawab compiler, runtime, database/adapter, pustaka finansial dan
kebijakan aplikasi. Utamakan tipe/pustaka/adapter yang memanfaatkan inti yang ada.
Idempotency, outbox dan rekonsiliasi tidak otomatis menjadi keyword bahasa atau
layanan baru yang wajib dibangun semuanya sekarang. Temuan kebutuhan lanjutan boleh
dicatat sebagai usulan di luar lingkup implementasi versi saat ini.

Jika semantik bisnis seperti mata uang, yurisdiksi, skala atau policy retry belum
diberikan, jangan mengarang aturan universal. Definisikan titik konfigurasi yang
dibutuhkan, rekomendasikan pilihan beserta tradeoff, dan tandai keputusan yang
memerlukan input owner. Jangan memperluas scope V1 tanpa alasan dan perubahan gate.

Amendemen dokumentasi harus sinkron dengan baseline, acceptance dan kontrak task
terdampak. Periksa diff/tautan/referensi/konsistensi; catat pemeriksaan aktual dan
bedakan skenario yang dirancang dari bukti eksekusi. Buat PREP berikutnya dan handoff
sesi 4; perbarui current-state dan task-status hanya untuk pekerjaan persiapan.
Tidak ada implementasi, baseline acceptance/freeze, commit atau push.
~~~

## Sesi 4 — Batas perluasan systems dan AI tanpa MLIR wajib

~~~text
Perkuat batas arsitektur Wolio agar pengembangan systems software dan komputasi AI
kelak dapat dilakukan tanpa menyebarkan perubahan ke seluruh bahasa. Prioritas
sekarang tetap perbankan/fintech dan industrial vibe coding.

Baca AGENTS.md, DOCUMENT_AUTHORITY, BASELINE-V1/V2/V3, current-state, task-status,
EXECUTION_CONTRACTS, task-index, dan laporan PREP sesi fondasi/verifikasi/finansial
terbaru. Periksa git status/diff; pertahankan perubahan pengguna. Keputusan yang
masih berupa usulan tidak boleh diam-diam menjadi keputusan owner. Jika sesi
sebelumnya belum ada, lakukan audit terfokus dan nyatakan batas konteksnya.

Audit IMPLEMENTATION_SPECIFICATION_V1/V2/V3, DELIVERY_POLICY, EXTENSION_BOUNDARIES,
SEMANTIC_MODEL, CORE_V1/V2/V3, kontrak IR/codegen/runtime, dan ADR terkait.

Tetapkan batas minimum berikut, menggunakan modul yang ada bila cukup:
1. Model semantik Wolio independen dari LLVM/MLIR. Backend menerima representasi
   yang telah diperiksa, dengan aturan eksplisit untuk kemampuan target yang tidak
   didukung. Tidak ada fallback diam-diam yang mengubah makna program.
2. Operasi terstruktur seperti stream tidak kehilangan informasi semantiknya
   sebelum diperlukan. Perluasan tensor nanti dapat menambahkan representasi
   yang sesuai, tanpa klaim bahwa IR skalar saat ini sudah mendukung tensor.
3. Setiap transformasi mempunyai kewajiban menjaga efek, fault, refinement,
   urutan evaluasi dan perilaku yang dapat diamati. Bedakan validasi struktural,
   pengujian kesetaraan, dan pembuktian preservasi semantik.
4. Kesetaraan nilai, urutan iterasi, hash dan serialisasi kanonis dibedakan dari
   layout fisik di memori. Hindari menjadikan satu layout/allocator sebagai syarat
   bahasa jika belum dibutuhkan. Pertahankan determinisme yang benar-benar dijamin.
5. Batas runtime/ABI/adapter menyatakan ownership, lifetime, error, kemampuan target,
   quota dan aturan pelepasan resource. Reference counting/CoW adalah strategi
   implementasi dengan konsekuensi performa, bukan jaminan hard real-time.
6. Pembatasan numerik finansial tidak otomatis menjadi larangan komputasi numerik
   lain untuk selamanya. Dokumentasikan jalur perluasan eksplisit beserta aturan
   konversi dan determinisme; belum perlu menambah Float/Tensor/autodiff sekarang.
7. Jelaskan kemampuan dan batas WASI-only interop saat ini. Integrasi native/GPU
   kelak memerlukan keputusan adapter/target tersendiri; tidak otomatis tersedia
   melalui WIT. Jangan memperkenalkan raw pointer atau unsafe di source sebagai
   jalan pintas, dan jangan mengklaim adapter dipercaya menjamin semua risiko hilang.

Gunakan tiga walkthrough desain: layanan finansial CPU; komponen userspace yang
memproses buffer besar; pemanggilan komputasi tensor eksternal di masa depan.
Untuk tiap walkthrough, jelaskan bagian yang tetap, bagian yang perlu ditambah,
serta keputusan yang belum tersedia. Kernel/driver/bare metal tidak dianggap
tercakup hanya karena tersedia native codegen.

MLIR tetap opsi evaluasi masa depan. Tentukan pemicu konkret untuk evaluasi:
workload dan target yang jelas, kebutuhan transformasi tingkat tensor, dan ukuran
manfaat/biaya. Jangan menambah dependency MLIR, dialect kosong, plugin registry,
framework pass generik, GPU backend atau abstraksi publik untuk satu implementasi
saja. Batas modul dan kontrak internal yang jelas dapat cukup untuk tahap awal.

Pisahkan perubahan aturan aktif dari catatan perluasan yang belum dialokasikan.
Sinkronkan baseline, acceptance dan kontrak task terkait bila perilaku berubah;
perubahan janji layout/ABI harus memiliki alasan dan dampak kompatibilitas eksplisit.
Periksa dokumentasi dan catat hasil aktual. Buat PREP berikutnya dengan handoff
sesi 5, perbarui current-state/task-status untuk persiapan saja. Tidak ada
implementasi, baseline acceptance/freeze, commit atau push.
~~~

## Sesi 5 — Context Spine teknis dan kompatibilitas lintas versi

~~~text
Revisi blueprint Wolio untuk menyelaraskan Context Spine teknis otomatis dan
kompatibilitas lintas versi dengan hasil sesi fondasi sebelumnya.

Baca AGENTS.md, DOCUMENT_AUTHORITY, BASELINE-V1/V2/V3, current-state, task-status,
EXECUTION_CONTRACTS, task-index, laporan PREP sesi revisi sebelumnya, dan PREP-0009
atau arahan penggantinya yang lebih baru. Periksa git status/diff; pertahankan
perubahan pengguna. PREP-0009 menggantikan usulan luas PREP-0008 tetapi belum otomatis
mengubah aturan normatif; pekerjaan ini menerjemahkan arahan itu menjadi amendemen
yang konsisten. Jika sudah diamendemen sesi lain, periksa dan lengkapi gap saja.

Arahan Context Spine: seluruh file dihasilkan toolchain dari fakta teknis proyek,
indeks root dengan detail per modul, tanpa batas tetap 2.000 token. Tidak ada file
konteks bisnis manual atau ringkasan LLM yang wajib dipelihara pengguna/AI.

Audit SEMANTIC_MODEL, INTERFACE_CONTRACTS, LOCAL_PROTOCOL_V1, MUTATION_SCHEMA_V1,
EVIDENCE_MODEL, ADR-010, dan kontrak task graph/query/agent/publikasi/spine.

Tetapkan kontrak minimum untuk:
- identitas snapshot dan versi schema; pemetaan package/modul ke path yang aman
  dan deterministik; hash detail; fakta yang dimuat indeks versus detail;
- waktu generasi, publikasi satu generasi konsisten, kegagalan parsial, rollback,
  file hilang/rusak, stale snapshot, serta perilaku ketika source invalid;
- generated context sebagai keluaran yang dapat dibangun ulang, bukan input
  otoritatif atau siklus hash baru;
- hubungan deklarasi kontrak/test dengan bukti hasil pemeriksaan: keberadaan
  deklarasi tidak menyatakan pemeriksaan pernah dijalankan atau lulus;
- konsumsi konteks sesuai kebutuhan melalui indeks, tanpa mengklaim file tersebut
  menjamin AI memahami 100% arsitektur atau memaksa semua klien AI membacanya.

Pertahankan satu model semantik yang dipakai compiler, CLI, LSP dan agent.
Jangan membangun graph paralel, vector database atau platform retrieval tambahan
tanpa kebutuhan konkret. Detail per modul cukup sampai ada bukti perlu pemecahan
lebih jauh. Fakta tidak boleh dibuang demi anggaran token yang tetap.

Audit versi bahasa, schema protocol/spine, runtime ABI dan format data persisted:
masing-masing harus punya ruang lingkup kompatibilitas yang jelas. Jangan mengubah
arti schema lama diam-diam. Jangan menjanjikan stable ABI atau migrasi data otomatis
yang belum didesain. Untuk format/profil masa depan, tetapkan batas keputusan saja.

Sinkronkan aturan baru pada dokumen otoritatif, contoh, baseline, acceptance,
kontrak task dan indeks yang terdampak. Hindari menduplikasi definisi normatif.
Periksa tautan, versi, contoh schema dan konsistensi dokumentasi; catat hasil
aktual. Buat PREP berikutnya dengan handoff audit akhir; perbarui current-state
dan task-status hanya untuk persiapan. Tidak ada implementasi, baseline
acceptance/freeze, commit atau push.
~~~

## Sesi 6 — Audit akhir, pengurangan kompleksitas, dan kesiapan review baseline

~~~text
Lakukan audit akhir terhadap blueprint Wolio setelah sesi revisi fondasi,
verifikasi, finansial, perluasan systems/AI, dan Context Spine.

Baca AGENTS.md, DOCUMENT_AUTHORITY, BASELINE-V1/V2/V3, current-state, task-status,
EXECUTION_CONTRACTS, task-index, baseline-acceptance bila ada, serta seluruh laporan
PREP relevan hasil lima sesi tersebut. Periksa git status/diff dan pertahankan
perubahan pengguna. Jangan menganggap laporan atau prompt sebagai pengganti
spesifikasi aktif. Jika ada sesi yang belum dikerjakan, nyatakan cakupan yang
belum diaudit; jangan mengklaim keseluruhan selesai.

Tujuan: blueprint cukup presisi untuk implementasi bertahap, fokus fintech,
memungkinkan workflow tanpa review kode manual rutin, dan menyediakan ruang
perluasan systems/AI dengan kompleksitas yang dapat dibenarkan.

Audit dari sisi pengguna task individual: baca kontrak task terdampak seolah
tidak memiliki riwayat percakapan. Pastikan semua aturan yang diperlukan tersedia,
setiap perilaku punya satu pemilik implementasi, dependensi tidak siklik, dan
gate tidak bergantung pada fitur versi masa depan yang belum tersedia.

Telusuri skenario lintas lapisan:
1. Agen memperbaiki kode tetapi berusaha melemahkan oracle/kebijakan.
2. Bukti lama dipakai setelah source, schema atau toolchain berubah.
3. Transfer duplikat dan timeout setelah commit.
4. Crash/restart actor setelah efek eksternal sudah terjadi.
5. Pembulatan dan konversi uang lintas kebijakan skala/mata uang.
6. Transformasi compiler mengubah first-fault atau urutan efek.
7. Generasi Context Spine terputus atau tercampur dua snapshot.
8. Upgrade versi/schema dan target yang tidak mendukung fitur.
9. Penambahan adapter komputasi AI masa depan tanpa mengubah semantik uang.

Skenario di atas adalah pemeriksaan konsistensi desain, bukan bukti eksekusi.
Untuk tiap skenario, temukan aturan dan task pemiliknya, hasil yang diizinkan,
metode enforcement dan rancangan acceptance. Tandai unsupported secara jujur.

Cari overengineering: beberapa framework menyelesaikan masalah yang sama,
abstraksi hanya untuk kemungkinan hipotetis, fitur domain dimasukkan ke compiler
tanpa kebutuhan, multi-backend sebelum ada target kedua, dan ketergantungan MLIR
tanpa workload. Sederhanakan duplikasi nyata; jangan menghapus perlindungan hanya
agar jumlah dokumen atau task terlihat kecil. Usulan di luar scope tidak harus
diubah menjadi task implementasi.

Perbaiki inkonsistensi yang dapat ditentukan dari sumber otoritatif. Konflik
semantik nyata harus dicatat di blockers dan diselesaikan lewat amendemen yang
jelas; pilihan produk yang tidak dapat disimpulkan tetap ditandai memerlukan
keputusan. Jangan memilih aturan secara diam-diam. Sinkronkan authority register,
baseline, spesifikasi, implementation docs, kontrak task, acceptance, delivery
dan navigation setelah perbaikan.

Pemeriksaan minimum: git diff --check, validitas tautan lokal yang terdampak,
referensi ID task, konsistensi batas versi/istilah/schema, pencarian aturan lama
yang kini bertentangan, serta kelengkapan task/acceptance pemilik perubahan.
Periksa juga berkas baru yang belum dilacak; git diff biasa tidak mencakup isinya.
Catat pemeriksaan dan hasil sebenarnya. Jangan mengklaim tes compiler, formal
proof, benchmark performa atau runtime validation yang tidak dijalankan.

Hasil akhir: laporan PREP dengan perubahan yang selesai, peta jaminan dan batasnya,
temuan yang ditunda beserta alasannya, keputusan owner yang masih diperlukan,
serta penilaian kesiapan blueprint untuk review owner. Perbarui current-state dan
task-status untuk persiapan saja. Penerimaan baseline tetap tindakan terpisah milik
owner. Jangan mulai T001, mengubah task implementasi menjadi READY/DONE tanpa
prasyarat, melakukan commit, atau push.
~~~
