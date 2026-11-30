# Prompt Google AI Studio — Pertemuan 5 (Arens Bab 18)

> **Cek dulu:** prompt ini memakai topik **Bab 18 = Audit Siklus Pembelian dan Pembayaran (Acquisition and Payment Cycle): pengujian pengendalian, uji substantif transaksi, dan utang usaha**. Ini urutan bab yang biasa di buku Arens, tetapi belum bisa dipastikan dari daftar isi edisi 18. Kalau di bukumu Bab 18 berbeda, kabari aku dan prompt-nya akan disesuaikan.

Salin seluruh teks di dalam kotak di bawah ini ke **Google AI Studio → Build**.

```
Buatkan game edukasi berbentuk DIORAMA 3D interaktif berjudul "Diorama Gudang Enos: Berburu Utang yang Hilang".
Game ini untuk mahasiswa Auditing 2 mempelajari Arens Bab 18: audit siklus pembelian dan pembayaran (acquisition and payment cycle) — pengujian pengendalian, uji substantif atas transaksi, dan pengujian saldo utang usaha.
Semua teks dalam Bahasa Indonesia.

## Teknologi & gaya
- React + TypeScript + Three.js (boleh @react-three/fiber). Satu halaman, berjalan di browser tanpa server.
- Diorama low-poly di atas sebuah "papan meja" persegi dengan tepi kayu, seperti maket miniatur. Kamera orbit terbatas (bisa diputar dan di-zoom, tidak bisa masuk ke bawah papan), cahaya hangat dengan bayangan lembut.
- Palet: krem, abu baja, biru tua, aksen oranye untuk objek yang bisa diklik. Objek yang bisa diklik berdenyut pelan.
- Performa ringan: geometri sederhana, tanpa model eksternal dan tanpa tekstur dari internet.

## Isi diorama (6 stasiun, dari kiri ke kanan mengikuti alur dokumen)
1. Meja Bagian Produksi — Permintaan Pembelian (Purchase Requisition)
2. Kantor Pembelian — Purchase Order (PO) dan daftar pemasok resmi
3. Dok Penerimaan Gudang Cikarang — Laporan Penerimaan Barang (Receiving Report), dengan truk, forklift, dan tumpukan coil baja
4. Bagian Utang — Faktur pemasok & voucher (pencocokan tiga arah: PO, receiving report, faktur)
5. Bagian Keuangan — Pembayaran (transfer bank) dan cek
6. Ruang Audit — meja auditor dengan papan "Kertas Kerja" tempat temuan dikumpulkan

Klik stasiun → kamera bergerak halus ke stasiun itu, muncul panel dokumen bergaya kertas (nomor dokumen, tanggal, pemasok, qty, harga, total, tanda tangan).

## Data kasus (wajib dipakai)
Klien: PT Enos Jaya Abadi (EJA), produsen baja ringan, genteng metal, bata ringan. Tanggal neraca 31 Desember 2025.
- Saldo utang usaha di buku: Rp 18.640.000.000. Materialitas keseluruhan Rp 710.000.000; materialitas pelaksanaan Rp 532.500.000; batas trivial Rp 35.500.000.
- Pemasok: PT Baja Coil Nusantara (coil baja), PT Semen Abadi Perkasa (semen untuk bata ringan), CV Silika Mandiri (pasir silika), UD Logistik Jaya (angkutan), CV Sinar Logam Prima (pemasok yang mencurigakan).

## Lima anomali yang harus ditemukan pemain
1. **Utang tidak dicatat (unrecorded liability)** — Receiving report RR-25-3318 tanggal 30/12/2025: 45 ton coil baja dari PT Baja Coil Nusantara, Rp 1.245.000.000. Faktur pemasok baru datang 06/01/2026 dan dicatat Januari. Utang 2025 kurang saji Rp 1.245.000.000 (di atas materialitas pelaksanaan).
   Petunjuk: ada di Dok Penerimaan dan di tumpukan "faktur Januari" di Bagian Utang.
2. **Pemasok fiktif** — CV Sinar Logam Prima menerima 3 pembayaran total Rp 386.400.000. Alamatnya sama dengan alamat rumah staf pembelian (terlihat di data karyawan), tidak ada receiving report, dan rekening banknya atas nama pribadi.
3. **Pembayaran ganda** — Faktur PT Semen Abadi Perkasa No. SAP/1187 Rp 212.750.000 dibayar dua kali (17/11 dan 02/12) karena voucher pertama tidak dicap "LUNAS".
4. **Selisih harga tanpa persetujuan** — PO-25-2204 untuk pasir silika harga Rp 410.000/m³, tetapi faktur CV Silika Mandiri Rp 455.000/m³ untuk 1.200 m³ (selisih Rp 54.000.000) dan dibayar tanpa persetujuan manajer pembelian.
5. **Pemisahan tugas lemah** — Staf yang sama membuat PO dan menyetujui pemasok baru (log persetujuan pemasok di Kantor Pembelian).

Tambahkan 4–6 dokumen "normal" yang benar, supaya pemain harus benar-benar membandingkan dokumen, bukan asal klik.

## Mekanik game
- Pemain berperan sebagai auditor junior. Di layar ada "Lembar Kerja Auditor": daftar prosedur Bab 18 yang bisa dipilih di setiap stasiun, misalnya pencocokan tiga arah, telusuri receiving report ke faktur dan jurnal, periksa daftar pemasok resmi, pencarian utang tidak dicatat (periksa pembayaran dan faktur Januari 2026), konfirmasi/rekonsiliasi laporan pemasok (vendor statement).
- Setiap kali pemain memilih prosedur yang tepat di stasiun yang tepat, temuan muncul sebagai kartu yang terbang ke papan Kertas Kerja di Ruang Audit. Kartu berisi: kondisi, kriteria, akibat (Rp), rekomendasi.
- Prosedur yang salah tempat memberi umpan balik singkat kenapa prosedur itu tidak cocok (misalnya: "Konfirmasi tidak efektif untuk menemukan utang yang tidak dicatat, karena pemasok yang tidak dicatat tidak akan dikirimi konfirmasi; gunakan pencarian utang tidak dicatat").
- Skor: +20 per temuan benar, −5 per prosedur salah tempat, bonus waktu. Tampilkan bintang 1–3 di akhir.
- Akhir permainan: layar ringkasan berisi tabel Usulan Jurnal Penyesuaian (AJE) dan kesimpulan:
  - AJE utang tidak dicatat: Dr Persediaan Rp 1.245.000.000 / Cr Utang Usaha Rp 1.245.000.000
  - Pembayaran ganda: Dr Piutang lain-lain (tagihan ke PT Semen Abadi Perkasa) Rp 212.750.000 / Cr Utang Usaha (atau Kas)
  - Pemasok fiktif: Rp 386.400.000 dieskalasi sebagai indikasi kecurangan (SA 240), bukan sekadar AJE
  - Selisih harga dan pemisahan tugas: dilaporkan di surat manajemen
  Lalu bandingkan total salah saji utang dengan materialitas dan tampilkan kesimpulannya.

## Panel edukasi
- Tombol "Konsep" di setiap stasiun: 2–3 kalimat penjelasan Bab 18 (fungsi bisnis siklus pembelian, dokumen yang terlibat, asersi yang diuji, kenapa utang lebih berisiko KURANG saji daripada lebih saji).
- Mode "Tur Terpandu" yang menjelaskan alur dokumen dari permintaan pembelian sampai pembayaran sebelum permainan dimulai.

## Kualitas
- Responsif (di HP, panel dokumen muncul sebagai lembar dari bawah).
- Format Rupiah Indonesia dengan titik pemisah ribuan.
- Tombol "Main lagi" mengacak posisi dokumen normal, tetapi anomali tetap sama.
- Footer: "Data kasus fiktif untuk pembelajaran Auditing 2 Kelas G — lanjutan kasus PT Enos Jaya Abadi."
```

## Prompt lanjutan (pakai bila perlu)

- **Bila diorama terlalu polos:**
  ```
  Tambahkan detail miniatur: rak gudang dengan tumpukan baja ringan, palet bata ringan, pagar, lampu gantung, pot tanaman, papan nama stasiun yang melayang di atas tiap area, dan orang-orangan low-poly di tiap meja.
  ```
- **Bila game terlalu mudah:**
  ```
  Sembunyikan petunjuk anomali. Pemain harus membuka minimal dua dokumen dan menekan tombol "Bandingkan" untuk melihat perbedaannya berdampingan sebelum boleh mencatat temuan.
  ```
- **Bila ingin menyambung ke Bab 17:**
  ```
  Tambahkan level bonus: pemain memilih sampel faktur pemasok dengan monetary unit sampling (interval Rp 177.500.000) lalu mengevaluasi hasilnya.
  ```
