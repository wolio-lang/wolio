# Wolio Product Constitution

Draft Sesi 1 · PREP-0028 · 2026-12-08 · **non-normatif, belum diadopsi**.
Usulan prinsip produk ini tidak mengganti authority revision 3.0, menerima
baseline, mengubah task contract, atau menyatakan kemampuan telah tersedia.
Naskah dibatasi dua bagian halaman konseptual; pagination belum dirender.

## Halaman 1 — Authority dan acceptance

1. **No human code review.** Workflow produk tidak meminta manusia membaca
   source, diff, AST, atau implementasi agent untuk menentukan penerimaan.
   Kegagalan mesin menghasilkan repair, explicit unsupported, atau gate yang
   blocked; pemeriksaan code oleh manusia bukan fallback.

2. **Human business authority only.** Manusia menyatakan tujuan dan fakta bisnis,
   memilih policy, risiko, batas operasi dan konsekuensi, serta mengotorisasi
   keputusan bisnis yang belum dapat diturunkan dari authority sah. Persetujuan
   public API, capability, biaya dan deployment disajikan sebagai konsekuensi
   bisnis/operasional. Manusia tidak diminta menulis predicate pembuktian,
   memvalidasi diff, atau mengesahkan klaim teknis. Pilihan mesin dan perbaikan
   teknis tetap tanggung jawab agent serta verifier.

3. **Machine-enforced implementation acceptance.** Penerimaan implementasi
   ditentukan mekanisme terpercaya atas seluruh obligation yang berlaku.
   Otorisasi bisnis tidak dapat mengubah hasil teknis menjadi pass. Agent
   menghasilkan, memperbaiki, menguji, menyiapkan proof bila didukung, dan
   menjelaskan hasil; producer terpercaya menentukan evidence yang diterima.

4. **Requirements survive implementation.** Requirement, policy, oracle, expected
   root dan authority hidup di luar source yang dapat diubah generator.
   Menghapus simbol, test, dependency atau manifest pointer tidak menghapus
   kewajiban. Retirement memerlukan perubahan policy sah dengan alasan dan
   lineage; repair tidak boleh mengadopsinya sendiri.

5. **Contract-first boundaries remain mandatory.** Nominal/refinement types,
   closed sums, errors, effects, capabilities, resource ownership dan quota
   mempertahankan kewajiban masing-masing. Optional fuzz clauses tidak berubah
   diam-diam menjadi production guard. Unsupported syntax, verifier, target atau
   adapter harus ditolak secara eksplisit. Context Spine memberi fakta teknis
   turunan dan tidak menggantikan authority atau evidence.

6. **Business dialogue, never technical abdication.** Pertanyaan menyebut
   requirement dan scope, interpretasi, pilihan, konsekuensi dan alasan
   authority belum cukup. Jawaban sah serta delegation yang masih berlaku
   digunakan kembali. Ambiguitas tetap unresolved. Missing tool, unsupported
   runtime dan proof timeout ditangani sebagai keterbatasan teknis, bukan
   pertanyaan agar manusia memeriksa code.

## Halaman 2 — Proof, evidence dan operasi

7. **Explicit proof boundary.** Setiap klaim menyebut obligation, semantics dan
   versinya, asumsi, scope, enforcer, metode, verifier, artifact, trusted
   computing base (TCB), input dan hasil. Static typing, testing/fuzzing, runtime
   enforcement, model checking, deductive proof dan translation validation
   dibedakan. Proof hanya berlaku pada model dan asumsi yang dinyatakan;
   valid IR bukan bukti semantic preservation atau correctness bisnis.

8. **No evidence laundering.** Hash, signature, schema validity, declaration,
   seed, Critic opinion, agent stdout atau ringkasan bahasa alami tidak boleh
   dipromosikan menjadi hasil eksekusi maupun proof. Evidence harus berasal
   dari producer terpercaya dan terikat pada snapshot, dependency, policy/oracle,
   semantic model, toolchain/runtime/backend, adapter/enforcer dan input aktual.
   Perubahan binding menginvalidasi hasil terkait; reuse harus dibuktikan oleh
   pemeriksaan closure terpercaya dengan provenance asal tetap utuh.

9. **Unknown blocks required gates.** Required obligation yang missing, stale,
   failed, not_run atau unknown menghalangi gate terkait. Unknown bukan pass
   dan bukan bukti bahwa property salah; timeout bukan counterexample.
   Seluruh child result dipertahankan. Budget habis, zero valid samples,
   verifier tidak tersedia dan asumsi belum didukung tidak boleh menghasilkan
   keberhasilan. Exclusion membutuhkan alasan applicability yang sah.

10. **External business correctness requires a production enforcer.** Invariant
    lintas record/sistem membutuhkan adapter, database constraint atau guard
    wajib yang mencakup seluruh jalur commit, retry, recovery dan fallback pada
    state/isolation yang sesuai. Test dan proof model tidak memasang enforcer.
    Rollback lokal tidak membatalkan efek eksternal; commit_unknown memerlukan
    rekonsiliasi. Asumsi lingkungan yang tidak terpenuhi menghalangi klaim.

11. **Machine-enforced release gate.** Pre-effect admission, source acceptance,
    claim verification, toolchain release dan application deployment memiliki
    gate berbeda. Gate memeriksa required set lengkap, hasil segar, authority,
    target dan artifact yang benar sebelum tindakan. Generator tidak dapat
    mengganti harness, verifier, oracle atau disposition sendiri. Otorisasi
    deployment oleh manusia tetap keputusan bisnis/operasional dan tidak dapat
    melewati technical gate.

12. **Bounded claims and accountable evolution.** Keamanan compiler/runtime,
    soundness verifier, kelengkapan policy dan kebenaran sistem eksternal tidak
    diasumsikan dari nama produk. Batas TCB, capability yang tidak didukung dan
    risiko residual harus dijelaskan. Perubahan semantics, proof method, policy
    dan gate memerlukan authority, compatibility dan evidence baru yang dapat
    ditelusuri. Sejarah keputusan serta evidence gagal tetap dipertahankan.

Dasar audit, konflik dan usulan tindak lanjut: [PREP-0028](../reports/PREP-0028.md).
