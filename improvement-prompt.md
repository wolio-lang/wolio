Berikut paket prompt yang bisa dipakai berurutan untuk merombak blueprint Wolio. Jalankan satu sesi sampai selesai sebelum masuk sesi berikutnya.

Urutan sesi memiliki satu gate wajib tambahan: setelah Sesi 5 selesai, jalankan
Sesi 5A — Reconciliation Roadmap sebelum Sesi 6. Sesi 6 tidak boleh dimulai
selama hasil Sesi 1–5 belum dipetakan ke task, owner, dependensi, acceptance,
evidence, dan prerequisite yang konsisten.

Tujuan akhirnya harus eksplisit:

> Wolio adalah bahasa pemrograman industrial-grade untuk professional vibe coder. Manusia tidak melakukan code review. Manusia hanya menetapkan tujuan bisnis, policy, risiko, batas operasi, dan keputusan otorisasi. AI agent menghasilkan dan memperbaiki implementasi. Compiler, verifier, runtime, adapter, oracle, dan evidence system memastikan implementasi tersebut layak.

## Prompt global

Gunakan teks ini di awal setiap sesi:

Untuk setiap sesi lanjutan, salin **Prompt global + blok sesi yang sedang
dijalankan**. Jangan menyalin blok sesi saja. Sebelum menjalankan blok tersebut,
baca laporan PREP sesi sebelumnya dan pastikan gate penerusannya berstatus lulus.
Jika gate belum lulus, kerjakan rekonsiliasi yang diminta atau berhenti dengan
status `BLOCKED`; jangan mengulang Sesi 1 dan jangan melompat ke sesi berikutnya.

```text
Anda adalah principal language architect, formal-methods architect,
compiler architect, runtime architect, dan assurance architect untuk proyek Wolio.

Baca terlebih dahulu:
- AGENTS.md
- .blueprint/DOCUMENT_AUTHORITY.md
- .blueprint/BASELINE-V1.md
- .execution/current-state.md
- .execution/task-status.md
- .blueprint/04-tasks/task-index.md
- .blueprint/04-tasks/EXECUTION_CONTRACTS.md

Tujuan strategis Wolio:

Wolio adalah bahasa pemrograman industrial-grade untuk professional vibe coder.
Workflow produknya tidak memiliki human code review. Manusia tidak memeriksa
source code, diff, atau implementasi yang dihasilkan agent. Manusia hanya:
- menjelaskan tujuan dan fakta bisnis;
- memilih policy, risiko, batas operasi, dan konsekuensi;
- memberi keputusan otorisasi pada pertanyaan bisnis yang memang tidak dapat
  disimpulkan mesin.

AI agent bertanggung jawab menghasilkan, memperbaiki, menguji, membuktikan,
dan menjelaskan implementasi. Sistem Wolio bertanggung jawab memastikan agent
tidak menghapus kewajiban, melemahkan oracle, mengubah policy secara diam-diam,
memalsukan evidence, atau mengubah status unknown menjadi pass.

Pertahankan kekuatan blueprint lama:
- contract-first;
- nominal/refinement types;
- effect dan capability boundaries;
- requirement dan policy yang tetap hidup di luar source code;
- anti-workaround;
- Context Spine;
- protected authority;
- deterministic evidence;
- explicit unknown/not_run/failed states;
- adapter dan database sebagai production enforcer untuk invariant eksternal;
- unsupported capability harus ditolak secara eksplisit.

Tambahkan fondasi yang belum cukup:
- assurance ladder yang membedakan testing, runtime enforcement, model
  checking, deductive proof, dan translation validation;
- proof obligations yang dapat dilacak;
- proof artifact dan trusted verifier;
- semantic model yang cukup untuk pure function, state transition, resource,
  transaction, actor, dan external system;
- batas soundness dan trusted computing base;
- mekanisme agent yang meminta keputusan bisnis, bukan meminta manusia
  memeriksa code;
- machine-enforced release gate.

Aturan kerja:
1. Jangan mengimplementasikan compiler, runtime, atau aplikasi.
2. Jangan mengubah status Tnnn atau menyatakan baseline accepted.
3. Jangan membuat klaim formal yang belum memiliki semantics, enforcer,
   verifier, dan evidence.
4. Jika ada konflik antar dokumen, jangan memilih interpretasi sendiri.
   Catat konflik dan buat usulan resolusi eksplisit.
5. Jangan menghapus sejarah PREP atau keputusan lama.
6. Pertahankan user changes.
7. Semua perubahan dokumentasi harus dicatat dalam laporan PREP berikutnya
   dengan nomor yang ditemukan dari repository.
8. Catat file yang diubah, alasan, pemeriksaan yang dijalankan, hasilnya, dan
   keterbatasannya.
9. Jangan membuat human code review sebagai fallback.
10. Jika sebuah obligation tidak dapat dibuktikan, dienforce, atau diuji,
    hasilnya harus unknown atau blocked, bukan pass.
11. Sebelum Sesi 5A selesai dan hasilnya direkonsiliasi, jangan menjalankan Sesi 6
    atau merancang proof artifact, trusted kernel, atau checked-IR implementation
    sebagai pekerjaan yang siap dieksekusi.
12. Pada akhir setiap sesi, lakukan session-exit reconciliation sebelum sesi
    berikutnya: petakan keputusan baru ke authority, task contract, owner,
    excluded owner, dependency, milestone, diagnostic, evidence, acceptance,
    prerequisite, dan status live. Jika salah satu belum jelas, sesi berikutnya
    tetap tertutup dan hasilnya harus dicatat sebagai gap atau blocker.
13. Setiap sesi lanjutan wajib membaca laporan PREP sesi sebelumnya dan tabel
    rekonsiliasinya. Jangan menganggap desain sebelumnya sudah dialokasikan ke
    task hanya karena ada istilah, file, atau kontrak yang mirip.

Sebelum mengakhiri sesi, tampilkan:
- keputusan normatif yang dibuat;
- keputusan yang masih terbuka;
- konflik yang ditemukan;
- file yang diubah;
- pemeriksaan yang dijalankan;
- dampak terhadap roadmap dan task contract.
```

## Gate penerusan wajib untuk setiap sesi

Pada akhir setiap sesi, selain isi desain utama, hasil wajib memuat tabel
rekonsiliasi singkat dengan kolom: keputusan, authority, task/owner, excluded
owner, dependency, milestone, diagnostic/response, evidence, acceptance,
prerequisite, status live, dan unresolved gap. Bila sebuah keputusan belum punya
owner atau task yang sah, tandai `UNALLOCATED`; bila bergantung pada keputusan
bisnis atau konflik semantik, tandai `BLOCKED` atau `OPEN`. Jangan meneruskan ke
sesi berikutnya hanya karena dokumen desain telah selesai ditulis. Sesi berikutnya
harus membaca tabel ini dan memperbaiki gap sebelum menambah desain baru.

## Sesi 1 — Audit total dan konstitusi produk

```text
Lakukan audit total terhadap blueprint saat ini.

Buat matriks berikut:
- klaim produk;
- obligation yang diklaim;
- enforcer saat ini;
- metode pemeriksaan;
- evidence yang tersedia;
- trusted component;
- batas klaim;
- gap;
- risiko jika klaim tersebut diterima secara keliru.

Bandingkan Wolio dengan:
- Ada/SPARK;
- Rust;
- TypeScript;
- sistem formal verification berbasis SMT;
- workflow agent coding biasa.

Pisahkan dengan tegas:
- kekuatan Wolio saat ini;
- kekurangan formal verification;
- kekurangan compiler/runtime;
- kekurangan workflow agent;
- kekurangan release dan operational assurance.

Rumuskan “Wolio Product Constitution” maksimal dua halaman yang berisi
non-negotiable product principles. Prinsip wajib mencakup:
- no human code review;
- human business authority only;
- machine-enforced implementation acceptance;
- explicit proof boundary;
- no evidence laundering;
- unknown blocks required gates;
- external business correctness membutuhkan production enforcer.

Jangan merombak task contract pada sesi ini. Buat laporan audit dan draft
konstitusi sebagai dasar sesi berikutnya.
```

## Sesi 2 — Model kepercayaan dan pembagian tanggung jawab

```text
Rancang ulang trust model Wolio.

Definisikan aktor dan batas kepercayaannya:
- human business authority;
- AI generator agent;
- AI critic/planner;
- policy authority;
- compiler;
- checked-IR verifier;
- proof verifier;
- runtime;
- adapter;
- database/external service;
- independent oracle;
- evidence aggregator;
- release controller.

Untuk setiap aktor, jelaskan:
- input yang boleh diterima;
- keputusan yang boleh dibuat;
- data yang boleh diubah;
- keputusan yang dilarang;
- bukti yang boleh diterbitkan;
- siapa yang memverifikasi outputnya.

Buat aturan bahwa agent tidak pernah dapat:
- mengubah policy untuk membuat code pass;
- mengganti oracle dengan oracle yang dibuat dari implementasinya sendiri;
- menghapus requirement karena symbol atau manifest dihapus;
- mengubah failed/unknown menjadi pass;
- mengklaim proof hanya karena test atau fuzz pass.

Rancang juga alur interaksi manusia-agent:
- agent mengidentifikasi pertanyaan bisnis;
- agent memberi pilihan, konsekuensi, dan scope;
- manusia menjawab policy;
- jawaban diberi authority, scope, tenant, expiry, dan revocation;
- agent melanjutkan implementasi tanpa meminta code review.

Sinkronkan hasilnya dengan ADR, protocol, approval matrix, dan evidence model.
```

## Sesi 3 — Assurance ladder dan formal verification

```text
Rancang Assurance Model Wolio yang baru.

Definisikan tingkat assurance yang terpisah, minimal mencakup:
1. parsing dan well-formedness;
2. type, refinement, error, effect, dan capability safety;
3. mandatory runtime guard;
4. property testing dan adversarial fuzzing;
5. bounded exhaustive checking;
6. model checking state/actor/transaction;
7. deductive proof dengan proof obligation;
8. proof-certificate verification oleh trusted kernel;
9. translation validation atau verified lowering;
10. external adapter/database/oracle enforcement.

Untuk setiap tingkat, tetapkan:
- jenis obligation yang dapat ditangani;
- apa yang tidak dapat ditangani;
- metode;
- trusted base;
- bentuk evidence;
- status jika alat tidak tersedia;
- apakah dapat membuka release gate.

Definisikan status formal:
- proven;
- disproven;
- tested;
- runtime_enforced;
- model_checked;
- unknown;
- not_run;
- blocked;
- not_applicable.

Tegaskan bahwa:
- fuzzing bukan proof;
- schema validity bukan behavioral correctness;
- compiler exit code bukan deployment authority;
- AI Critic bukan universal oracle;
- proof untuk pure function tidak membuktikan database behavior;
- refinement type tidak membuktikan cross-record ledger invariant.

Buat aturan claim yang melarang istilah “verified” tanpa obligation,
enforcer, method, scope, trusted base, input snapshot, dan evidence.
```

## Sesi 4 — Semantic model dan kategori obligation

```text
Rancang semantic obligation model Wolio.

Klasifikasikan obligation menjadi:
- value-local invariant;
- nominal/refinement invariant;
- pure relational invariant;
- arithmetic and numeric invariant;
- termination invariant;
- error/effect invariant;
- state-transition invariant;
- ownership/resource invariant;
- transaction invariant;
- actor/concurrency invariant;
- temporal invariant;
- external system invariant;
- business policy invariant.

Untuk setiap kategori, tentukan:
- representasi di semantic model;
- representasi di checked IR;
- proof rule atau enforcement rule;
- metode verification;
- apakah dapat dibuktikan statis;
- apakah membutuhkan runtime guard;
- apakah membutuhkan adapter atau database;
- failure mode;
- evidence yang diwajibkan.

Definisikan bagaimana satu obligation dilacak dari:
business intent → requirement → decision → contract → semantic graph →
checked IR → implementation → enforcer → evidence → release gate.

Pastikan obligation tidak hilang ketika:
- source declaration dihapus;
- implementation diganti;
- package diganti;
- policy berubah;
- compiler/toolchain berubah;
- adapter berubah;
- schema berubah.
```

## Sesi 5 — Bahasa Wolio untuk pembuktian yang dapat dipakai agent

```text
Rancang perubahan bahasa Wolio agar cocok untuk agent-generated formal assurance.

Evaluasi kebutuhan berikut:
- refinement types;
- pure predicates;
- precondition/postcondition;
- frame conditions;
- immutable state;
- typestate;
- resource ownership;
- transaction boundaries;
- state machines;
- actor protocols;
- bounded iteration;
- termination evidence;
- effect capabilities;
- explicit error algebra;
- numeric semantics;
- provenance-carrying values.

Tentukan mana yang:
- masuk V1;
- masuk V2;
- masuk V3;
- ditunda;
- harus tetap berada di adapter/runtime.

Jangan menambahkan syntax hanya karena terlihat formal. Setiap syntax baru
harus memiliki:
- semantic meaning;
- static rule;
- runtime behavior bila diperlukan;
- proof obligation;
- diagnostic;
- evidence;
- acceptance fixture;
- agent repair behavior.

Pastikan agent tidak perlu menulis loop invariant manual untuk kasus umum,
tetapi jangan menghapus kemampuan pembuktian untuk algoritma yang memang
memerlukan invariant. Rancang mekanisme structured proof obligation yang dapat
dihasilkan agent dan diverifikasi mesin.
```

## Sesi 5A — Reconciliation roadmap sebelum Sesi 6

```text
Rekonsiliasikan roadmap dan task contract berdasarkan hasil Sesi 1–5 sebelum
merancang checked IR, proof artifact, trusted kernel, atau pekerjaan formal
lainnya pada Sesi 6.

Baca seluruh laporan PREP Sesi 1–5, baseline V1/V2/V3, task-index,
EXECUTION_CONTRACTS, setiap task contract yang terdampak, dan task-status.

Buat matriks rekonsiliasi yang memetakan setiap keputusan Sesi 1–5 ke:
- authority atau spesifikasi pemilik;
- task contract yang sudah ada;
- owner behavior dan excluded owner;
- milestone dan versi V1/V2/V3;
- dependency dan urutan eksekusi;
- diagnostic atau response;
- evidence dan acceptance fixture;
- prerequisite eksternal;
- status live saat ini;
- gap, konflik, atau keputusan yang masih terbuka.

Secara eksplisit audit lima task kandidat yang belum memiliki baris status live:
T025, T035, T036, T046, dan T047. Tentukan apakah masing-masing tetap menjadi
task kandidat, perlu disahkan melalui amendemen roadmap, atau perlu digabungkan
dengan task lain. Jangan menganggap keberadaan file kontrak sebagai READY.

Untuk proof artifact, trusted verifier/kernel, model checking, deductive proof,
dan translation validation, tentukan apakah:
- sudah tercakup secara sah oleh task yang ada;
- hanya menjadi handoff desain untuk task berikutnya; atau
- membutuhkan task baru dengan ID, owner, dependency, acceptance, evidence,
  diagnostic, dan prerequisite yang dialokasikan secara eksplisit.

Tentukan juga dampak ke baseline, milestone, task-index, milestone summaries,
REVISION-3-MIGRATION, acceptance matrix, diagnostic registry, evidence model,
dan execution rules. Pertahankan semua ID historis; jangan mendaur ulang ID,
menghapus sejarah, atau memindahkan status secara diam-diam.

Aturan keluaran:
- dokumentasi saja; jangan membuat compiler, runtime, verifier, solver,
  adapter, database, benchmark, atau aplikasi;
- jangan mengubah status Tnnn dan jangan menyatakan baseline accepted;
- jangan menyatakan task READY hanya karena kontraknya sudah lengkap;
- jika ada konflik, catat sumber dan usulan resolusi tanpa memilih semantik
  pengganti secara diam-diam;
- hasil akhir harus menyebutkan apakah roadmap sudah cukup konsisten untuk
  membuka Sesi 6, atau daftar blocker yang harus diselesaikan lebih dahulu.

Buat laporan PREP baru dengan nomor berikutnya yang ditemukan dari repository,
perbarui current-state secara append-only, dan ubah prompt ini hanya bila
perubahan urutan sesi memang diperlukan. Jangan mengubah task-status selain
menambahkan baris laporan PREP dokumentasi.
```

## Sesi 6 — Checked IR, proof artifact, dan trusted kernel

```text
Prasyarat wajib sebelum mulai: Session 5A harus menyatakan roadmap cukup
konsisten untuk membuka Sesi 6, dan owner-reviewed amendment harus sudah
menetapkan disposition untuk T025/T035/T036/T046/T047 serta alokasi pekerjaan
formal yang relevan. Jika PREP-0034 atau amendemen penggantinya masih menyatakan
`BLOCKED`, `OPEN`, atau `UNALLOCATED`, jangan menjalankan desain Sesi 6; buat
rekonsiliasi lanjutan sebagai dokumentasi saja.

Rancang arsitektur compiler dan assurance kernel Wolio.

Definisikan:
- source AST;
- typed semantic graph;
- obligation graph;
- checked IR;
- proof obligation format;
- proof artifact format;
- evidence envelope;
- trusted verifier;
- lowering boundary;
- target capability boundary.

Tentukan apakah proof artifact:
- berupa proof certificate;
- berupa replayable solver trace;
- berupa proof term;
- atau kombinasi beberapa format.

Tetapkan aturan:
- agent dan compiler tidak dapat self-certify;
- proof verifier harus independen dari generator;
- proof artifact terikat pada semantic snapshot;
- perubahan source, policy, compiler, solver, target, atau adapter
  menginvalidasi proof yang relevan;
- proof yang tidak dapat direplay menjadi unknown;
- unsupported operation tidak boleh dilower dengan meaning-changing fallback.

Definisikan Trusted Computing Base Wolio dan buat daftar komponen yang
belum trusted. Jangan klaim verified compiler sebelum ada argumentasi
soundness atau translation validation.
```

## Sesi 7 — Runtime industri, financial semantics, dan external world

```text
Prasyarat wajib: baca laporan Sesi 6 dan tabel exit-reconciliation-nya. Jika
ada keputusan Sesi 6 yang masih `UNALLOCATED`, `BLOCKED`, atau `OPEN` dan
berdampak pada runtime, adapter, database, atau owner policy, selesaikan gate
tersebut sebelum menambah desain Sesi 7.

Rancang ulang boundary runtime Wolio untuk penggunaan industrial.

Fokus pada:
- resource ownership;
- transaction scope;
- rollback;
- rollback_failed;
- commit;
- commit_unknown;
- retry identity;
- idempotency;
- crash recovery;
- actor restart;
- message delivery;
- supervision;
- database isolation;
- schema migration;
- secrets;
- HTTP/network;
- filesystem;
- time;
- WASI/WIT;
- quotas;
- cleanup.

Pisahkan:
- hal yang dapat dibuktikan oleh language/compiler;
- hal yang hanya dapat dienforce oleh runtime;
- hal yang hanya dapat dijamin oleh adapter/database;
- hal yang tetap menjadi keputusan bisnis.

Untuk financial workloads, jangan membuat klaim universal tentang:
- saldo ledger;
- exactly-once;
- payment success;
- rollback external effect;
- currency policy;
- reconciliation.

Semua klaim tersebut harus mempunyai policy, adapter, durable identity,
retention rule, isolation rule, dan independent oracle.
```

## Sesi 8 — Agent protocol dan business-only human interaction

```text
Prasyarat wajib: baca laporan Sesi 7 dan exit-reconciliation-nya. Jangan
menambah protocol, approval, atau workflow design untuk keputusan yang belum
memiliki owner, authority, dependency, acceptance, evidence, dan prerequisite.

Rancang ulang workflow agent Wolio untuk kondisi tanpa human code review.

Agent harus mampu:
- memahami business brief;
- menemukan requirement yang hilang;
- mengajukan pertanyaan dengan opsi terbatas;
- menjelaskan konsekuensi setiap pilihan;
- membedakan fact, policy, assumption, default, dan unresolved decision;
- menghasilkan implementation plan;
- menghasilkan source dan proof attempt;
- memperbaiki berdasarkan counterexample;
- menjelaskan residual uncertainty;
- menolak permintaan unsupported secara eksplisit.

Human tidak boleh diminta:
- membaca diff;
- memeriksa source;
- memilih patch;
- menyetujui test yang gagal;
- menilai apakah code terlihat aman.

Human hanya boleh diminta:
- policy;
- business intent;
- jurisdiction;
- risk appetite;
- supported capability;
- approval atau deployment authority;
- keputusan atas ambiguity bisnis.

Rancang protocol, mutation schema, approval matrix, Context Spine, dan
repair loop agar model ini benar-benar machine-enforced.
```

## Sesi 9 — Evidence, release, dan industrial acceptance

```text
Prasyarat wajib: baca laporan Sesi 8 dan exit-reconciliation-nya. Jika evidence
producer, oracle, policy authority, invalidation rule, atau release owner belum
dialokasikan, tandai `BLOCKED` dan lakukan rekonsiliasi sebelum menambah gate.

Rancang ulang evidence model dan release criteria.

Buat evidence envelope yang memuat minimal:
- obligation identity;
- requirement identity;
- decision identity;
- contract identity;
- enforcer;
- method;
- producer;
- toolchain;
- target;
- adapter;
- input snapshot;
- policy/oracle digest;
- source/IR digest;
- proof artifact atau test artifact;
- status;
- limitations;
- invalidation causes.

Definisikan release gate untuk:
- language/toolchain release;
- package release;
- generated application acceptance;
- financial deployment;
- production adapter activation.

Pastikan gate tidak terbuka hanya karena:
- cargo test pass;
- compiler pass;
- fuzz pass;
- schema pass;
- Critic setuju;
- generated code terlihat masuk akal.

Tambahkan acceptance fixtures untuk:
- false proof;
- stale proof;
- weakened oracle;
- deleted requirement;
- changed policy;
- changed adapter;
- missing evidence;
- unsupported target;
- commit unknown;
- recovery ambiguity;
- concurrency race;
- agent yang mencoba menghapus obligation.
```

## Sesi 10 — Benchmark dan ukuran keberhasilan

```text
Prasyarat wajib: baca laporan Sesi 9 dan exit-reconciliation-nya. Dataset,
oracle, held-out protocol, runner, budget, provenance, dan analysis owner harus
terpetakan sebelum benchmark design dilanjutkan.

Rancang ulang benchmark Wolio agar mengukur professional vibe coding,
bukan hanya kecepatan menghasilkan source code.

Ukur minimal:
- business requirement coverage;
- necessary questions;
- unnecessary questions;
- repeated questions;
- policy preservation;
- obligation preservation;
- proof success;
- safe fallback ke runtime enforcement;
- false positive;
- false negative;
- escaped defect;
- repair safety;
- evidence completeness;
- unknown handling;
- time to accepted result;
- token/tool cost;
- human decision count;
- zero code-review requirement;
- unsupported capability honesty.

Bandingkan Wolio dengan Go, Rust, TypeScript, Ada/SPARK, dan workflow
agent coding biasa secara adil.

Jangan mengukur “jumlah diagnostic” sebagai correctness.
Jangan mengklaim kemenangan sebelum corpus, oracle, held-out set, budget,
dan evidence provenance dibekukan.
```

## Sesi 11 — Roadmap, task contract, dan migrasi

```text
Prasyarat wajib: baca seluruh laporan Sesi 1–10 dan tabel rekonsiliasi terakhir.
Sesi ini hanya boleh memfinalkan migrasi setelah semua keputusan memiliki owner,
dependency, acceptance, evidence, prerequisite, dan disposition status yang
eksplisit.

Migrasikan blueprint lama ke arsitektur baru tanpa menghapus sejarah.

Tentukan:
- fitur yang dipertahankan;
- fitur yang harus ditulis ulang;
- fitur yang harus dipindah milestone;
- task yang invalid;
- task baru yang diperlukan;
- dependency baru;
- acceptance family baru;
- diagnostic baru;
- evidence baru;
- prerequisite eksternal.

Pastikan setiap task memiliki:
- objective;
- implementing owner;
- excluded owner;
- authority;
- semantic scope;
- diagnostic/response;
- evidence;
- positive acceptance;
- negative acceptance;
- limitations;
- external prerequisites;
- dependency yang tepat.

Jangan mengubah status live task.
Jangan menyatakan task READY hanya karena kontraknya sudah ditulis.
Pastikan baseline acceptance tetap terpisah dari dokumentasi preparation.
```

## Sesi 12 — Adversarial audit dan owner review package

```text
Prasyarat wajib: baca hasil Sesi 11. Jangan menyatakan owner review package
lengkap bila masih ada task `UNALLOCATED`, konflik `OPEN`, baseline yang belum
diterima, atau acceptance/evidence yang belum memiliki owner.

Lakukan audit adversarial terakhir terhadap blueprint hasil rombak.

Simulasikan setidaknya:
- agent menghapus requirement;
- agent melemahkan oracle;
- agent membuat tautological proof;
- agent mengubah policy tanpa authority;
- agent menggunakan stale evidence;
- solver menghasilkan false confidence;
- proof berlaku untuk IR lama tetapi source sudah berubah;
- adapter mengklaim exactly-once tanpa durable identity;
- database tidak menyediakan isolation yang dibutuhkan;
- actor restart setelah external effect;
- unsupported target diberi fallback yang mengubah makna;
- manusia mencoba memaksa pass tanpa keputusan bisnis yang sah;
- fuzzing pass tetapi invariant production gagal;
- generated implementation benar secara lokal tetapi salah secara bisnis.

Untuk setiap skenario, pastikan blueprint:
- mendeteksi;
- menolak atau memblokir;
- menghasilkan diagnostic;
- mempertahankan provenance;
- tidak meminta human code review sebagai solusi.

Buat owner review package berisi:
- Product Constitution;
- Trust Model;
- Assurance Ladder;
- Semantic Obligation Model;
- Proof Architecture;
- Agent Workflow;
- Runtime Boundary;
- Evidence Model;
- Release Criteria;
- Roadmap migration;
- unresolved decisions;
- known limitations;
- baseline acceptance checklist.

Jangan menyatakan blueprint frozen atau implementation-ready.
Status tersebut hanya boleh muncul setelah owner menerima hasilnya.
```

Urutan ini sengaja dimulai dari prinsip produk dan trust model, baru masuk ke bahasa, compiler, runtime, evidence, benchmark, dan task migration. Dengan urutan itu, Wolio tidak berubah menjadi kumpulan fitur formal yang terpisah-pisah, tetapi menjadi sistem lengkap untuk **business intent → agent implementation → machine assurance → industrial release**.

Saya menyarankan setiap sesi menghasilkan satu laporan `PREP` baru, tanpa mengubah `.execution/task-status.md` sampai seluruh rombakan diterima secara eksplisit.
