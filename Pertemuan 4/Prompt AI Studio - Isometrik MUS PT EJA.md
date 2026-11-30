# Prompt Google AI Studio — Pertemuan 4 (Arens Bab 17)

Salin seluruh teks di dalam kotak di bawah ini ke **Google AI Studio → Build**. Hasilnya berupa aplikasi 3D isometrik bergaya "AuditCraft": papan grid dengan 14 modul langkah Arens, panel kontrol di bawah, tombol Kertas Kerja (KKA), dan perbandingan Bab 15 vs Bab 17. Kalau hasil pertama belum sesuai, pakai prompt lanjutan di bagian bawah.

```
Buatkan aplikasi web 3D isometrik berjudul "AuditCraft 3D: Isometric Sampling Builder" untuk mata kuliah Auditing 2, materi Arens Bab 17: Audit Sampling for Tests of Details of Balances, dengan studi kasus piutang usaha PT Enos Jaya Abadi.
Semua teks antarmuka dalam Bahasa Indonesia.

## Teknologi & gaya visual
- React + TypeScript + Three.js (boleh @react-three/fiber dan @react-three/drei). Satu halaman, tanpa server, tanpa model atau tekstur eksternal.
- Tema gelap navy (#0b1220) dengan aksen cyan/biru elektrik. Lantai berupa papan grid besar dengan garis grid bercahaya tipis, dilihat dari kamera isometrik (orthographic, sudut ±35°/45°).
- 14 modul langkah Arens berupa "mesin" low-poly kecil di atas papan (silinder, kubah, cincin bercahaya, panel layar kecil, antena), masing-masing bentuknya berbeda. Modul dikelompokkan dalam 3 zona fase dengan warna aksen: Fase 1 Perencanaan = biru, Fase 2 Seleksi & Pengujian = hijau, Fase 3 Evaluasi = ungu.
- Modul dihubungkan pipa/garis cyan bercahaya. Saat simulasi berjalan, "paket data" berupa bola kecil bercahaya mengalir dari modul ke modul.
- Hover modul: modul terangkat sedikit dan muncul tooltip nama langkah. Klik modul: kamera bergerak halus ke modul itu dan panel detail langkah terbuka.

## Tata letak layar
1. **Header kiri**: ikon, judul "AuditCraft 3D", badge "ARENS CH. 17", subjudul "Tests of Details of Balances • Piutang Usaha (Accounts Receivable)".
2. **Header kanan**: dropdown "Klien / Skenario" berisi:
   - PT Enos Jaya Abadi — sebelum AJE (Rp 41,38 Miliar) [default]
   - PT Enos Jaya Abadi — sesudah AJE-1 & AJE-2
   - PT Enos Jaya Abadi — semua AJE + Depo Semarang diuji 100%
3. **Toolbar kamera** (kiri atas, di atas kanvas): tombol Isometrik, Denah (tampak atas), Fase 1, Fase 2, Fase 3 (zoom ke zona fase), lalu tombol "Kertas Kerja (KKA)", tombol "Ch.15 vs 17", dan tombol suara (Web Audio API, bunyi klik/deru lembut; default mati).
4. **Kanvas 3D** di tengah, memenuhi layar.
5. **Panel bawah** yang bisa disembunyikan ("Sembunyikan Panel"), dengan 3 tab:
   - **Simulasi Audit**: pilihan "Metode Sampling (Chapter 17)": Nonstatistik | MUS / PPS | Variabel (default MUS). Pilihan "Tingkat Salah Saji Lapangan": Rendah | Sedang | Tinggi (default Sedang). Tombol besar "Jalankan Audit Sampling 3D" dan teks status di bawahnya (misalnya "Langkah 9: menghitung ukuran sampel...").
   - **14 Langkah Arens**: daftar langkah 1–14 yang bisa diklik (menyorot modulnya di 3D), dengan status selesai/berjalan/belum.
   - **Tata Letak Modul 3D**: legenda bentuk modul dan warna fase.
   Di kanan atas panel: badge opini saldo, merah "DITOLAK — PERLU PENYESUAIAN" atau hijau "DITERIMA — SALDO WAJAR", dan tautan "Buka KKA".

## 14 modul (langkah Arens untuk uji rincian saldo)
Fase 1 Perencanaan: (1) Tetapkan tujuan pengujian, (2) Putuskan apakah sampling dapat diterapkan, (3) Definisikan kondisi salah saji, (4) Definisikan populasi, (5) Definisikan unit sampel, (6) Tetapkan salah saji yang dapat ditoleransi (TM), (7) Tetapkan ARIA, (8) Perkirakan salah saji populasi (EM), (9) Tentukan ukuran sampel — modul paling besar, beri label "ALGORITMA UTAMA".
Fase 2 Seleksi & Pengujian: (10) Pilih sampel, (11) Lakukan prosedur audit (konfirmasi).
Fase 3 Evaluasi: (12) Generalisasi dari sampel ke populasi, (13) Analisis salah saji, (14) Putuskan apakah populasi dapat diterima — gerbang keputusan "Bound ≤ TM?".
Jika keputusan "Tidak", tampilkan pipa merah putus-putus yang berkedip dari modul 14 kembali ke modul 9 (perluas sampel / minta AJE / prosedur lain). Jika "Ya", gerbang modul 14 menyala hijau.
Panel detail tiap modul berisi: penjelasan konsep Bab 17 (2–3 kalimat), angka PT EJA untuk langkah itu, dan satu "kesalahan umum".

## Data kasus PT Enos Jaya Abadi (wajib dipakai persis)
- Nilai buku piutang usaha 31/12/2025: Rp 41.380.000.000 (360 pelanggan).
- TM = materialitas pelaksanaan Rp 532.500.000. ARIA 5% (pengendalian A1, A3, A5 tidak efektif di Bab 15). EM = 0.
- Hasil konfirmasi pada pelanggan sampel:
  - PT Graha Karya Konstruksi: buku 1.749.360.000, audit 879.120.000 → lebih saji 870.240.000 (bill-and-hold)
  - PT Wijaya Kusuma Kontraktor: buku 1.165.278.000, audit 445.998.000 → lebih saji 719.280.000 (cutoff)
  - TB Jaya Sakti: buku 176.641.500, audit 108.391.500 → lebih saji 68.250.000 (lapping)
  - TB Sentosa Abadi: buku 112.680.000, audit 101.010.000 → lebih saji 11.670.000 (lapping)
  - TB Karya Mandiri: buku 111.329.250, audit 239.534.250 → KURANG saji 128.205.000
- Tingkat Salah Saji Lapangan:
  - **Sedang** = data di atas (kondisi sebenarnya PT EJA).
  - **Rendah** = hanya TB Sentosa Abadi (tidak ada salah saji top stratum).
  - **Tinggi** = data Sedang + 3 pelanggan Depo Semarang lain dengan tainting 25%, 18%, dan 12%.

## Rumus per metode
**MUS / PPS (utama):**
- Faktor keyakinan ARIA 5%: 3,00 (0 salah saji), lalu 4,75; 6,30; 7,76; 9,16; 10,52.
- Interval J = TM ÷ 3,00 = Rp 177.500.000. Ukuran sampel n = nilai buku ÷ J = 234 (dibulatkan ke atas).
- Pelanggan dengan saldo ≥ J adalah top stratum: salah sajinya dijumlahkan langsung, tidak diproyeksikan.
- Item di bawah J: tainting = salah saji ÷ nilai buku; proyeksi = tainting × J.
- Precision dasar = J × 3,00.
- Tambahan risiko sampling: urutkan proyeksi dari tainting terbesar; kalikan masing-masing dengan (kenaikan faktor − 1) = 0,75; 0,55; 0,46; 0,40; 0,36.
- UML lebih saji = top stratum + proyeksi + precision dasar + tambahan risiko sampling. Kurang saji dihitung terpisah.
- Keputusan: diterima jika UML ≤ TM.

**Variabel (difference estimation):**
- Sampel acak 100 dari 360 pelanggan; rata-rata selisih (audit − buku) = −Rp 4.200.000; simpangan baku selisih Rp 18.500.000; koefisien keyakinan ARIA 5% = 1,64.
- Estimasi titik = N × rata-rata selisih. Presisi = N × Z × SD ÷ √n × √(1 − n/N).
- Batas atas salah saji = |estimasi titik| + presisi. Diterima jika ≤ TM.

**Nonstatistik:**
- Sampel 60 pelanggan dengan nilai buku Rp 18.200.000.000; salah saji ditemukan Rp 1.669.440.000.
- Proyeksi = salah saji ÷ nilai buku sampel × nilai buku populasi. Bandingkan dengan TM memakai pertimbangan auditor; tampilkan catatan bahwa risiko sampling tidak terukur secara kuantitatif.

## Angka kontrol (aplikasi harus menghasilkan angka ini)
- MUS, Sedang, sebelum AJE: J Rp 177.500.000; n 234; top stratum 1.589.520.000; proyeksi 86.964.957; precision dasar 532.500.000; tambahan 61.547.067; **UML 2.270.532.024 → DITOLAK**. UML kurang saji 890.210.827.
- MUS, sesudah AJE-1 & AJE-2: **UML 681.012.024 → DITOLAK**.
- MUS, semua AJE + Semarang 100%: tidak ada proyeksi tersisa, **UML = 532.500.000 = TM → DITERIMA**.
- MUS, Rendah: UML 564.680.750 → DITOLAK tipis. MUS, Tinggi: UML 2.412.302.790 → DITOLAK.
- Variabel: estimasi titik −1.512.000.000; presisi 928.225.512; batas atas 2.440.225.512 → DITOLAK.
- Nonstatistik: proyeksi 3.795.682.813 → DITOLAK.

## Simulasi "Jalankan Audit Sampling 3D"
- Paket data bergerak berurutan dari modul 1 sampai 14 (±0,8 detik per modul). Modul aktif menyala dan teks status menjelaskan langkahnya.
- Di modul 10, tampilkan animasi "drone" yang menembak titik-titik interval di sepanjang rel kumulatif Rupiah kecil di samping modul.
- Di modul 11, munculkan amplop konfirmasi kecil yang terbang kembali; amplop berselisih berwarna merah.
- Di modul 12, tampilkan menara batang bertumpuk (top stratum, proyeksi, precision dasar, tambahan) dengan garis merah horizontal setinggi TM.
- Di modul 14, gerbang menyala hijau atau merah sesuai keputusan, lalu badge opini diperbarui.

## Modal "Kertas Kerja (KKA)"
Tampilkan kertas kerja bergaya dokumen putih (bisa dicetak dengan window.print):
- Header: indeks KKA "E-300", klien PT Enos Jaya Abadi, akun piutang usaha, periode 31/12/2025, disusun/direviu oleh (kosong untuk diisi).
- Parameter: nilai buku, TM, ARIA, EM, metode, J, n.
- Tabel salah saji sampel (pelanggan, nilai buku, nilai audit, salah saji, tainting, proyeksi).
- Tabel perhitungan UML per komponen.
- Kesimpulan dan usulan AJE: AJE-1 cutoff 719.280.000, AJE-2 bill-and-hold 870.240.000, AJE-3 belum ditagih 128.205.000 (kurang saji), AJE-4 lapping 75.924.000.

## Modal "Ch.15 vs 17"
Tabel perbandingan: yang diukur (tingkat penyimpangan vs salah saji Rupiah), risiko (ARO vs ARIA), batas (TER vs TM), hasil (CUER vs UML), contoh PT EJA (93 faktur, CUER A1 8,1% vs 234 unit Rupiah, UML Rp 2,27 M).

## Kualitas
- Semua angka diformat Rupiah Indonesia (titik pemisah ribuan).
- Responsif: di layar sempit, panel bawah menjadi lembar yang bisa digeser ke atas.
- Footer kecil: "Data kasus fiktif untuk pembelajaran Auditing 2 Kelas G — lanjutan kasus PT Enos Jaya Abadi Pertemuan 1–3."
```

## Prompt lanjutan (pakai bila perlu)

- **Bila angka tidak sama dengan angka kontrol:**
  ```
  Angka UML belum sesuai angka kontrol. Periksa ulang: top stratum tidak diproyeksikan, proyeksi = tainting × interval, dan tambahan risiko sampling memakai (kenaikan faktor − 1) = 0,75; 0,55; ... berurutan dari tainting terbesar. Tampilkan tabel perhitungan langkah demi langkah di KKA.
  ```
- **Bila modul 3D terlalu polos:**
  ```
  Buat setiap modul lebih detail seperti mesin miniatur: alas segi delapan, layar kecil yang menampilkan angka langkah itu, cincin bercahaya yang berputar pelan saat aktif, dan antena atau kubah yang berbeda di tiap fase. Tambahkan label melayang di atas modul.
  ```
- **Bila ingin mode kuis:**
  ```
  Tambahkan mode kuis: sebelum langkah 14, mahasiswa diminta menebak apakah saldo akan diterima, lalu aplikasi menunjukkan jawaban dan penjelasannya.
  ```

## Catatan untuk kamu

- Faktor keyakinan MUS dan koefisien 1,64 diambil dari tabel standar yang setara dengan tabel di Arens Bab 17. Cocokkan sekali dengan bukumu.
- Angka kontrol sudah aku hitung ulang dan sama dengan flowchart dan laporan Pertemuan 4, jadi semua output P4 saling cocok.
