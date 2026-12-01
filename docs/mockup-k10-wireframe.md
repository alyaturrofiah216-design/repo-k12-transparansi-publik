# Spesifikasi Mockup (Wireframe) UI
## Portal Transparansi Publik — Modul K10 Pelaporan Publik dan Transparansi Dana

| Metadata | Keterangan |
|---|---|
| Organisasi | Baitulmal Tazkia |
| Tim | Kelompok 12 — BA, TW, Dev (3 orang) |
| Acuan | `docs/srs.md`, SRS v0.1 Draft, 29 November 2026 |
| Status | Draft untuk walkthrough; belum disetujui / belum menjadi baseline |
| Tujuan repository | `docs/mockups/mockup-k10-wireframe.md` |

> SRS acuan masih berstatus draft dan belum sign-off. Setiap keputusan tampilan atau aturan yang belum eksplisit di SRS ditandai **[ASUMSI AWAL - PERLU KONFIRMASI]**.

## 1. Tujuan dan prinsip desain

Mockup ini merinci tiga layar publik: (1) halaman utama ringkasan transparansi, (2) filter periode dan rincian ringkasan, serta (3) arsip laporan PDF. Prinsip wajib:

- Angka berasal dari snapshot ringkasan yang telah lolos validasi dan disetujui; K10 tidak menghitung ulang, merekonsiliasi, atau mengubah angka sumber.
- Sumber data melalui kontrak API: Kelompok 1 — Penerimaan Donasi; Kelompok 4 — Kepatuhan Syariah dan Pemisahan Dana; Kelompok 10 — Verifikasi Kelayakan Penerima Manfaat.
- Halaman publik membaca snapshot tersimpan, bukan memanggil API hulu saat halaman dibuka.
- Snapshot yang belum disetujui tidak boleh ditampilkan sebagai angka publik final.
- Tidak menampilkan nama, NIK, alamat rinci, kontak, ID individu, identitas donatur/penerima manfaat, atau rincian yang memungkinkan identifikasi ulang.
- Agregat kecil disembunyikan/digabung sesuai ambang yang disetujui PIC. Jika ambang belum ditetapkan, tahan rincian agregat.
- Gunakan data sintetis saja sampai perjanjian pemrosesan data dan kerahasiaan ditandatangani.
- PDF terbit tidak ditimpa; penerbitan baru menghasilkan arsip/versi baru.

## 2. Pemetaan layar ke SRS

| Layar | UI SRS | FR utama | NFR terkait |
|---|---|---|---|
| 1. Halaman utama | UI-001 | FR-006, FR-007, FR-008, FR-009, FR-010 | NFR-USA-001/002/003, NFR-PER-001, NFR-AVL-001 |
| 2. Filter & rincian | Turunan UI-001 | FR-006, FR-007, FR-008, FR-009 | NFR-USA-002/003, NFR-PER-001 |
| 3. Arsip PDF | UI-002 | FR-011, FR-012 | NFR-USA-004/005, NFR-AVL-003 |

**Catatan:** UI-003 dalam SRS adalah antarmuka internal pemeriksaan/persetujuan PIC Sekretariat. Itu bukan layar publik dalam mockup ini. Layar 3 hanya menampilkan laporan yang telah diterbitkan.

---

# 3. Layar 1 — Halaman Utama Portal Transparansi Publik

### Tujuan layar
Memberi gambaran ringkas tentang penghimpunan per peruntukan, posisi dan penggunaan dana per peruntukan, agregat penerima manfaat yang aman dipublikasikan, serta periode dan timestamp pembaruan tiap kelompok data.

### Referensi SRS
UI-001; FR-006, FR-007, FR-008, FR-009, FR-010; NFR-USA-001, NFR-USA-002, NFR-USA-003, NFR-PER-001, NFR-AVL-001.

### Wireframe low-fidelity (desktop)

```text
┌───────────────────────────────────────────────────────────────────────────┐
│ [LOGO / BAITULMAL TAZKIA]        PORTAL TRANSPARANSI PUBLIK                │
│ Beranda     Ringkasan Dana     Arsip Laporan                              │
├───────────────────────────────────────────────────────────────────────────┤
│ TRANSPARANSI DANA                                                         │
│ Ringkasan informasi penghimpunan, posisi/penggunaan, dan penerima manfaat │
│ Periode: [ Januari 2026 ▼ ]   [Lihat rincian & filter →]                  │
│ Status: ● Snapshot disetujui     Pembaruan terakhir: 05 Feb 2026 09.30 WIB│
│                         [SELURUH DATA CONTOH DI SINI ADALAH DUMMY]        │
├───────────────────────────────────────────────────────────────────────────┤
│ RINGKASAN PENGHIMPUNAN — SUMBER: KELOMPOK 1                               │
│ ┌───────────────────┐ ┌───────────────────┐ ┌──────────────────────────┐ │
│ │ Zakat             │ │ Infak/Sedekah     │ │ Wakaf                    │ │
│ │ Rp125.000.000     │ │ Rp42.500.000      │ │ Rp18.000.000             │ │
│ │ Periode Jan 2026  │ │ Periode Jan 2026  │ │ Periode Jan 2026         │ │
│ └───────────────────┘ └───────────────────┘ └──────────────────────────┘ │
│ Snapshot: 05 Feb 2026 09.30 WIB [DUMMY]                                   │
├───────────────────────────────────────────────────────────────────────────┤
│ POSISI & PENGGUNAAN DANA — SUMBER: KELOMPOK 4                             │
│ Peruntukan       Posisi dana             Penggunaan dana                  │
│ Zakat            Rp80.000.000            Rp45.000.000                     │
│ Infak/Sedekah    Rp25.000.000            Rp17.500.000                     │
│ Wakaf            Rp12.000.000            Rp 6.000.000                     │
│ Periode: Jan 2026 | Snapshot: 05 Feb 2026 09.35 WIB [DUMMY]                │
├───────────────────────────────────────────────────────────────────────────┤
│ RINGKASAN PENERIMA MANFAAT — SUMBER: KELOMPOK 10                          │
│ 120 penerima manfaat [DUMMY; hanya contoh agregat aman]                   │
│ [Grafik agregat sederhana / kategori yang lolos ambang publikasi]         │
│ Snapshot: 05 Feb 2026 09.40 WIB [DUMMY]                                    │
│ Rincian kategori kecil dapat disembunyikan/digabung untuk menjaga privasi.│
├───────────────────────────────────────────────────────────────────────────┤
│ [Lihat rincian berdasarkan periode →]       [Arsip laporan PDF →]        │
│ Portal menyajikan ringkasan publik; bukan data individu atau transaksi.  │
└───────────────────────────────────────────────────────────────────────────┘
```

### Komponen UI dan tata letak

| Area | Komponen | Isi/perilaku | Validasi BA |
|---|---|---|---|
| Header | Logo/nama dan navigasi | Beranda, Ringkasan Dana, Arsip Laporan | Konfirmasi identitas visual dan label resmi. |
| Hero | Judul/deskripsi | Menjelaskan tujuan portal | Jangan menyebut real-time jika pembaruan berkala. |
| Periode | Label periode dan tautan filter | Periode konteks tampilan | Periode harus ditampilkan per kelompok bila cut-off berbeda. |
| Status/timestamp | Status snapshot dan waktu | Menunjukkan snapshot yang sedang ditampilkan | Bedakan timestamp sumber dan pengambilan jika berbeda; jangan ganti dengan waktu akses halaman. |
| Kartu penghimpunan | Kartu per peruntukan | Nilai sumber, label, periode | Angka identik dengan snapshot; tanpa kalkulasi ulang. |
| Tabel posisi/penggunaan | Tabel ringkasan | Posisi dan penggunaan per peruntukan | Label jelas; jangan menyamakan periode yang berbeda. |
| Penerima manfaat | Angka/grafik agregat | Hanya agregat yang lolos aturan privasi | Bila ambang belum ditetapkan, jangan tampilkan rincian. |
| CTA/footer | Tautan filter/arsip dan catatan | Navigasi serta batas informasi publik | Maksimal 3 interaksi menuju unduh PDF dari halaman utama. |

### Alur interaksi
1. Pengunjung membuka halaman utama.
2. Sistem membaca snapshot lokal yang sudah disetujui; tidak memanggil API hulu.
3. Sistem menampilkan nilai, sumber, periode, dan timestamp masing-masing snapshot.
4. Jika API gagal tetapi snapshot valid terakhir tersedia, snapshot tersebut tetap ditampilkan dengan timestamp aslinya. Label “data terakhir tersedia” **[ASUMSI AWAL - PERLU KONFIRMASI]**.
5. Jika belum ada snapshot disetujui, tampilkan “Data belum tersedia”, bukan angka pengganti.
6. Pengunjung menuju Layar 2 melalui “Lihat rincian” atau Layar 3 melalui “Arsip laporan”.

### Variasi/keadaan
- **Normal:** semua snapshot disetujui; tampilkan tiap bagian dengan periode dan timestamp.
- **API gagal:** gunakan snapshot valid terakhir dan tampilkan timestamp snapshot tersebut.
- **Belum ada snapshot disetujui:** tampilkan empty state, tanpa angka.
- **Agregat tidak aman:** sembunyikan/gabung; jika aturan belum disepakati, tahan rincian.
- **Periode berbeda:** tampilkan periode masing-masing, jangan menyatakan satu periode gabungan.

### Catatan validasi BA
- [ ] Setiap angka memiliki label, sumber, periode, dan timestamp.
- [ ] Nilai tampilan sama dengan snapshot; UI tidak menjumlahkan/menghitung ulang.
- [ ] Tidak ada identitas donatur/penerima, NIK, alamat rinci, kontak, atau ID individu.
- [ ] Kombinasi asnaf/wilayah/kategori tidak membuka kembali agregat kecil.
- [ ] Timestamp adalah timestamp snapshot, bukan waktu render.
- [ ] Kegagalan API tidak menghapus snapshot lama.
- [ ] Istilah peruntukan, posisi, penggunaan, asnaf, dan penerima manfaat divalidasi PIC.
- [ ] Akses tanpa login **[ASUMSI AWAL - PERLU KONFIRMASI PIC]**.

---

# 4. Layar 2 — Filter Periode & Rincian Ringkasan Dana

### Tujuan layar
Memungkinkan publik memilih bulan/tahun dan kategori untuk membaca ringkasan agregat. Filter ini adalah rancangan turunan UI-001; SRS belum menetapkan kontrol filter secara eksplisit. Filter hanya menyaring snapshot yang tersimpan, bukan memicu pengambilan API atau hitung ulang.

### Referensi SRS
UI-001; FR-006, FR-007, FR-008, FR-009; NFR-USA-002, NFR-USA-003, NFR-PER-001.

### Wireframe low-fidelity (desktop)

```text
┌───────────────────────────────────────────────────────────────────────────┐
│ [LOGO / BAITULMAL TAZKIA]        PORTAL TRANSPARANSI PUBLIK                │
│ Beranda     Ringkasan Dana     Arsip Laporan                              │
├───────────────────────────────────────────────────────────────────────────┤
│ RINCIAN RINGKASAN DANA                                                     │
│ Bulan [ Januari ▼ ]  Tahun [ 2026 ▼ ]  Kategori [ Semua ▼ ]               │
│ [Terapkan filter] [Reset]                                                 │
│ Periode terpilih: Januari 2026 | Kategori: Semua                          │
│ Snapshot: 05 Feb 2026 09.30–09.40 WIB [DUMMY; per sumber berbeda]          │
├───────────────────────────────────────────────────────────────────────────┤
│ [Penghimpunan] [Posisi & Penggunaan] [Penerima Manfaat]                    │
├───────────────────────────────────────────────────────────────────────────┤
│ PENGHIMPUNAN — KELOMPOK 1                                                 │
│ Peruntukan       Nilai ringkasan       Periode                             │
│ Zakat            Rp125.000.000         Jan 2026                            │
│ Infak/Sedekah    Rp 42.500.000         Jan 2026                            │
│ Wakaf            Rp 18.000.000         Jan 2026                            │
│ [Grafik batang agregat opsional]                                          │
├───────────────────────────────────────────────────────────────────────────┤
│ POSISI & PENGGUNAAN — KELOMPOK 4                                          │
│ Peruntukan       Posisi dana           Penggunaan dana                     │
│ Zakat            Rp80.000.000          Rp45.000.000                        │
│ Infak/Sedekah    Rp25.000.000          Rp17.500.000                        │
├───────────────────────────────────────────────────────────────────────────┤
│ PENERIMA MANFAAT — KELOMPOK 10                                            │
│ [Grafik agregat aman / pesan kategori disembunyikan untuk privasi]        │
│ [Tidak ada rincian di bawah ambang publikasi]                             │
│ [Kembali ke Beranda]                            [Arsip Laporan →]         │
└───────────────────────────────────────────────────────────────────────────┘
```

### Komponen UI dan tata letak

| Area | Komponen | Isi/perilaku | Validasi BA |
|---|---|---|---|
| Filter bulan/tahun | Dropdown | Memilih periode snapshot tersedia | **[ASUMSI AWAL - PERLU KONFIRMASI]** Bulan/tahun yang tersedia harus berdasarkan snapshot, bukan kalender kosong. |
| Kategori | Dropdown | Peruntukan/kategori | **[ASUMSI AWAL - PERLU KONFIRMASI]** “Program” hanya boleh ditampilkan jika tersedia di kontrak API dan disetujui PIC. |
| Terapkan/reset | Tombol | Membaca snapshot sesuai filter atau mengembalikan nilai awal | Tidak ada request ke API hulu; nilai awal perlu dikonfirmasi. |
| Tab/section | Navigasi bagian | Penghimpunan, posisi/penggunaan, penerima manfaat | **[ASUMSI AWAL - PERLU KONFIRMASI]** Tab dapat diganti section vertikal. |
| Tabel/grafik | Visual agregat | Menampilkan angka ringkasan sumber | Grafik merepresentasikan angka yang sama; tanpa kalkulasi tambahan. |
| Timestamp | Metadata per sumber | Timestamp snapshot dan periode | Jangan gunakan satu timestamp global jika sumber berbeda waktu. |
| Empty state | Pesan | “Data untuk pilihan ini belum tersedia” | Tidak menampilkan angka pengganti atau alasan sensitif. |

### Alur interaksi
1. Pengunjung masuk dari Layar 1.
2. Sistem menampilkan opsi filter yang memiliki snapshot publik disetujui.
3. Pengunjung memilih bulan, tahun, kategori/peruntukan, lalu menekan “Terapkan”.
4. Sistem menyaring snapshot tersimpan dan memperbarui tabel/grafik beserta periode/timestamp.
5. Jika tidak ada data cocok, tampilkan empty state.
6. Jika hasil filter menghasilkan agregat terlalu kecil, sembunyikan/gabung sesuai kebijakan. Bila ambang belum disetujui, jangan tampilkan rincian.
7. Pengunjung dapat reset, kembali, atau membuka arsip.

### Aturan validasi & keamanan
- Hanya snapshot publik yang telah disetujui yang boleh difilter.
- Tidak ada pencarian berdasarkan nama, NIK, telepon, alamat, atau ID individu.
- Tidak ada transaksi mentah, jurnal, bukti pembayaran, atau input data hulu.
- Tidak ada tombol hitung ulang, rekonsiliasi, koreksi nilai, atau unggah transaksi.
- Kategori/program hanya boleh digunakan jika tersedia pada kontrak API dan disetujui sebagai dimensi publik.
- Periode sumber yang berbeda harus tetap dibedakan.
- Filter tidak boleh memungkinkan inferensi kategori yang disembunyikan melalui selisih antarfilter. Aturan suppression sekunder **[ASUMSI AWAL - PERLU KONFIRMASI]**.
- Saat memakai snapshot lama, timestamp lama tetap ditampilkan.

### Catatan validasi BA
- [ ] Konfirmasi apakah filter bulan/tahun wajib atau cukup periode laporan.
- [ ] Konfirmasi kategori/program versus peruntukan.
- [ ] Konfirmasi apakah filter berlaku seragam untuk ketiga sumber.
- [ ] Konfirmasi perilaku bila salah satu sumber tidak memiliki snapshot.
- [ ] Uji bahwa filter tidak membuka agregat kecil melalui kombinasi pilihan.
- [ ] Pastikan angka tabel dan grafik identik dengan snapshot.
- [ ] Pastikan filter tidak memanggil API hulu.
- [ ] Review istilah, cut-off, satuan, dan timestamp dengan PIC Keuangan.

---

# 5. Layar 3 — Arsip & Unduh Laporan Publik Resmi

### Tujuan layar
Menyediakan daftar PDF yang telah diterbitkan, dengan periode, tanggal publikasi, status publikasi, dan versi. Pengunjung dapat melihat pratinjau atau mengunduh file arsip yang sama. Layar publik ini tidak memiliki tombol persetujuan, penolakan, edit, atau hapus.

### Referensi SRS
UI-002; FR-011, FR-012; NFR-USA-004, NFR-USA-005, NFR-AVL-003.

### Wireframe low-fidelity (desktop)

```text
┌───────────────────────────────────────────────────────────────────────────┐
│ [LOGO / BAITULMAL TAZKIA]        PORTAL TRANSPARANSI PUBLIK                │
│ Beranda     Ringkasan Dana     Arsip Laporan                              │
├───────────────────────────────────────────────────────────────────────────┤
│ ARSIP LAPORAN PUBLIK RESMI                                                │
│ Laporan resmi yang telah disetujui dan diterbitkan untuk publik.           │
│ Cari periode [____________________]  Tahun [Semua ▼] [Cari]               │
├───────────────────────────────────────────────────────────────────────────┤
│ Laporan Transparansi Dana — Januari 2026                                  │
│ Periode: 01–31 Jan 2026 | Diterbitkan: 05 Feb 2026                         │
│ Status: ● Terpublikasi/disetujui | Versi: 1.0 [DUMMY]                     │
│ [Pratinjau PDF] [Unduh PDF]                                               │
├───────────────────────────────────────────────────────────────────────────┤
│ Laporan Transparansi Dana — Desember 2025                                 │
│ Periode: 01–31 Des 2025 | Diterbitkan: 06 Jan 2026                        │
│ Status: ● Terpublikasi/disetujui | Versi: 1.0 [DUMMY]                     │
│ [Pratinjau PDF] [Unduh PDF]                                               │
├───────────────────────────────────────────────────────────────────────────┤
│ [< Sebelumnya]                 Halaman 1 dari 1             [Berikutnya >] │
│ Hanya laporan terbit tersedia untuk diunduh. PDF terbit tidak ditimpa.    │
└───────────────────────────────────────────────────────────────────────────┘
```

### Komponen UI dan tata letak

| Area | Komponen | Isi/perilaku | Validasi BA |
|---|---|---|---|
| Header | Navigasi utama | Konsisten dengan layar lain | Label “Arsip Laporan” konsisten. |
| Intro | Judul/deskripsi | Menjelaskan arsip laporan resmi | Draft/menunggu persetujuan tidak boleh ditampilkan. |
| Pencarian/filter | Input periode, dropdown tahun | Menyaring laporan terbit | **[ASUMSI AWAL - PERLU KONFIRMASI]** Pencarian dan pagination belum dirinci SRS. |
| Item laporan | Judul, periode, tanggal terbit | Metadata identifikasi PDF | Bedakan periode laporan dan tanggal penerbitan. |
| Status | Label terpublikasi | Hanya laporan yang sudah diterbitkan | Jangan tampilkan antrean internal atau alasan penolakan. |
| Versi | Nomor versi | Versi dokumen yang diarsipkan | **[ASUMSI AWAL - PERLU KONFIRMASI]** Format versi/revisi perlu disepakati. |
| Pratinjau | Tautan/button | Membuka file arsip yang sama | **[ASUMSI AWAL - PERLU KONFIRMASI]** Viewer tertanam atau tab baru. |
| Unduh | Tautan/button | Mengunduh PDF resmi | File harus identik dengan versi yang diterbitkan. |
| Empty state | Pesan belum ada laporan | Tanpa tautan unduh aktif | Tidak membuat link palsu. |

### Alur interaksi
1. Pengunjung membuka Arsip Laporan dari navigasi atau CTA halaman utama.
2. Sistem menampilkan hanya PDF dengan status telah diterbitkan.
3. Pengunjung mencari/memfilter periode jika fitur tersebut disetujui.
4. Pengunjung memilih Pratinjau atau Unduh.
5. Sistem menyajikan file arsip yang sama dengan versi terbit.
6. Jika belum ada laporan atau file tidak tersedia, tampilkan status yang sesuai dan nonaktifkan unduhan.

### Validasi status, versi, dan arsip
- Daftar publik hanya memuat laporan yang telah diterbitkan setelah persetujuan yang diwajibkan.
- Status “Menunggu persetujuan” dan “Ditolak” adalah status internal; apakah status “Disetujui” boleh tampil publik **[ASUMSI AWAL - PERLU KONFIRMASI PIC]**.
- Metadata minimum: judul, periode, tanggal terbit, status publikasi, dan versi.
- Format versi dan perlakuan revisi/penarikan laporan perlu dikonfirmasi.
- Versi baru tidak menimpa byte PDF lama; unduhan harus sama dengan file arsip.
- Laporan belum terbit/ditarik sesuai prosedur tidak memiliki tautan unduh aktif.

### Catatan validasi BA
- [ ] Konfirmasi metadata publik yang wajib.
- [ ] Konfirmasi label status publik: “Terpublikasi” atau “Disetujui dan Terpublikasi”.
- [ ] Konfirmasi format versi dan mekanisme revisi.
- [ ] Konfirmasi perlakuan laporan yang ditarik.
- [ ] Pastikan pratinjau dan unduh merujuk file yang sama.
- [ ] Pastikan PDF lama tidak tertimpa.
- [ ] Pastikan tidak ada draft/menunggu persetujuan di daftar publik.
- [ ] Pastikan isi PDF bebas PII dan agregat yang tidak aman.

---

## 6. Navigasi dan alur lintas layar

```text
             ┌─────────────────────────────┐
             │ Layar 1 — Halaman Utama     │
             └──────────────┬──────────────┘
                            │
               ┌────────────┴────────────┐
               │                         │
       [Rincian/filter]            [Arsip PDF]
               ▼                         ▼
    ┌─────────────────────┐   ┌────────────────────────┐
    │ Layar 2             │   │ Layar 3                │
    │ Filter & Rincian    │   │ Arsip & Unduh PDF      │
    └──────────┬──────────┘   └────────────────────────┘
               │
        [Kembali ke beranda]
```

Sesuai SRS: ringkasan dapat dicapai maksimal dua interaksi per bagian (NFR-USA-001); timestamp terlihat tanpa membuka detail tambahan (NFR-USA-003); akses daftar PDF dan mulai unduh maksimal tiga interaksi dari halaman utama (NFR-USA-004).

## 7. Data dummy untuk prototipe

Seluruh nilai berikut sintetis dan bukan data Baitulmal Tazkia.

| Data | Nilai contoh | Sumber mock |
|---|---:|---|
| Periode | Januari 2026 | Fixture sintetis |
| Penghimpunan zakat | Rp125.000.000 | Mock API Kelompok 1 |
| Penghimpunan infak/sedekah | Rp42.500.000 | Mock API Kelompok 1 |
| Penghimpunan wakaf | Rp18.000.000 | Mock API Kelompok 1 |
| Posisi dana zakat | Rp80.000.000 | Mock API Kelompok 4 |
| Penggunaan dana zakat | Rp45.000.000 | Mock API Kelompok 4 |
| Posisi dana infak/sedekah | Rp25.000.000 | Mock API Kelompok 4 |
| Penggunaan dana infak/sedekah | Rp17.500.000 | Mock API Kelompok 4 |
| Agregat penerima manfaat | 120 | Mock API Kelompok 10; tidak dipecah tanpa aturan ambang |
| Timestamp | 05 Feb 2026, 09.30–09.40 WIB | Fiktif |
| Metadata PDF | Januari 2026, terbit 05 Feb 2026, versi 1.0 | Fiktif |

**Catatan Dev:** fixture dummy harus terpisah dari konfigurasi produksi dan diberi penanda `SYNTHETIC`/`DEMO`. Jangan hard-code angka demo sebagai nilai produksi.

## 8. Konsistensi label dan istilah

| Istilah/komponen | Aturan |
|---|---|
| Periode | Format konsisten, misalnya “Januari 2026”; rentang tanggal ditulis eksplisit bila perlu. |
| Timestamp | Sertakan zona waktu; bedakan timestamp sumber dan pengambilan bila berbeda. |
| Nilai uang | Format Rupiah konsisten; satuan mengikuti kontrak API. |
| Peruntukan | Gunakan mapping istilah yang disepakati dengan pemilik data. |
| Posisi dana | Jangan disamakan dengan penghimpunan atau saldo hasil kalkulasi K10. |
| Penggunaan dana | Tampilkan sesuai ringkasan Kelompok 4; tanpa detail transaksi. |
| Penerima manfaat | Gunakan istilah yang disetujui PIC untuk jumlah penerima yang dinyatakan layak. |
| Agregat kecil | Pesan penyembunyian netral dan tidak membocorkan nilai. |
| Status PDF | “Terpublikasi” untuk laporan yang diterbitkan; status internal perlu keputusan PIC. |

## 9. Batasan eksplisit — bukan bagian dari mockup publik

Jangan menambahkan:
- form input donasi, transaksi, jurnal, atau data mentah subsistem hulu;
- fungsi edit/koreksi nilai, hitung ulang, kalkulator, atau rekonsiliasi;
- daftar nama, NIK, alamat, telepon, akun, ID donatur/penerima manfaat;
- detail transaksi, bukti transfer, histori pembayaran perseorangan;
- fungsi verifikasi kelayakan penerima manfaat atau pengumpulan donasi;
- dashboard internal pimpinan/pengawas;
- tombol persetujuan/penolakan snapshot di halaman publik;
- akses langsung ke database kelompok hulu;
- snapshot yang belum lolos validasi/persetujuan;
- penggantian/penimpaan PDF yang sudah diterbitkan.

Persetujuan snapshot dan status integrasi adalah proses internal terpisah (UI-003/UI-004 SRS), bukan layar publik pada dokumen ini.

## 10. Pembagian tindak lanjut review — Tim 3 orang

| Anggota | Fokus | Tugas | Bukti keluaran |
|---|---|---|---|
| **BA** | Validasi alur & FR | Telusuri komponen tiap layar ke FR/UI SRS; uji alur normal, empty state, snapshot lama, agregasi kecil, dan status publikasi; siapkan pertanyaan untuk PIC. | Checklist FR per layar, daftar temuan, keputusan walkthrough, usulan update SRS/RTM. |
| **TW** | Konsistensi label teks & istilah | Review ejaan, istilah domain, format periode/timestamp/Rupiah, pesan status, label privasi, dan navigasi. | Glosarium UI, daftar revisi microcopy, hasil proofreading. |
| **Dev** | Kelayakan komponen & integrasi | Review kartu/tabel/grafik/filter/PDF viewer; petakan komponen ke snapshot/field API; pastikan halaman tidak memanggil API hulu; siapkan mock API dan fixture sintetis. | Peta komponen-ke-data, risiko teknis, mock data/API, estimasi implementasi. |

### Agenda walkthrough yang disarankan
1. BA memandu tujuan dan alur tiga layar.
2. TW memeriksa label, istilah, dan pesan status.
3. Dev menjelaskan snapshot, metadata, filter, dan arsip PDF.
4. PIC Keuangan memvalidasi istilah dan keterbacaan angka.
5. PIC Sekretariat memvalidasi batas publikasi, agregasi kecil, status laporan, dan privasi.
6. Catat setiap masukan sebagai **Diterima**, **Ditolak (dengan alasan)**, atau **Ditunda (dengan target tanggal)**. Jangan membuat baseline sebelum persetujuan formal.

## 11. Daftar keputusan walkthrough

| ID | Pertanyaan/keputusan | Pemilik konfirmasi | Status |
|---|---|---|---|
| W-01 | Apakah portal publik tanpa login? | PIC Sekretariat | [ASUMSI AWAL - PERLU KONFIRMASI] |
| W-02 | Apakah dimensi publik hanya peruntukan atau termasuk program? | PIC Keuangan + pemilik API | [ASUMSI AWAL - PERLU KONFIRMASI] |
| W-03 | Apakah filter periode seragam atau berbeda per sumber? | PIC Keuangan + Kelompok 1/4/10 | [ASUMSI AWAL - PERLU KONFIRMASI] |
| W-04 | Berapa ambang agregasi kecil dan perlu suppression sekunder? | PIC Sekretariat | [ASUMSI AWAL - PERLU KONFIRMASI] |
| W-05 | Apa label publik saat snapshot lama digunakan? | PIC Sekretariat | [ASUMSI AWAL - PERLU KONFIRMASI] |
| W-06 | Apakah timestamp sumber dan pengambilan ditampilkan keduanya? | PIC Keuangan/Sekretariat | [ASUMSI AWAL - PERLU KONFIRMASI] |
| W-07 | Apakah status publik cukup “Terpublikasi”? | PIC Sekretariat | [ASUMSI AWAL - PERLU KONFIRMASI] |
| W-08 | Bagaimana format versi PDF dan revisi/penarikan laporan? | PIC Sekretariat | [ASUMSI AWAL - PERLU KONFIRMASI] |
| W-09 | Pratinjau PDF memakai tab baru atau viewer tertanam? | PIC Sekretariat + Dev | [ASUMSI AWAL - PERLU KONFIRMASI] |
| W-10 | Apakah arsip memerlukan filter tahun/bulan atau cukup kronologis? | PIC Sekretariat + BA | [ASUMSI AWAL - PERLU KONFIRMASI] |

## 12. Kriteria penerimaan mockup

- [ ] Tiga layar memiliki tujuan, referensi FR/UI, komponen, alur interaksi, dan catatan validasi BA.
- [ ] Semua angka dummy ditandai dan bukan data organisasi/individu.
- [ ] Tidak ada input transaksi mentah, kalkulasi ulang, atau data pribadi.
- [ ] Setiap kelompok angka menampilkan periode dan timestamp yang relevan.
- [ ] Aturan agregasi kecil dikonfirmasi; bila belum, rincian penerima manfaat ditahan.
- [ ] Arsip hanya menampilkan laporan terbit; PDF lama tidak ditimpa.
- [ ] Filter hanya menyaring snapshot dan tidak memanggil API hulu.
- [ ] Semua asumsi tetap ditandai sampai diputuskan.
- [ ] BA, TW, Dev melakukan review dan menyimpan bukti.
- [ ] Hasil walkthrough dicatat dan SRS/RTM diperbarui bila diperlukan.

## 13. Riwayat revisi

| Versi | Tanggal | Perubahan | Status |
|---|---|---|---|
| 0.1 | 01 Desember 2026 | Draft wireframe tiga layar publik berdasarkan SRS v0.1 | Untuk review; belum sign-off |

---
**Akhir dokumen — `mockup-k10-wireframe.md`.** Dokumen ini adalah rancangan awal walkthrough, bukan pengganti SRS, kontrak API, kebijakan publikasi, atau persetujuan PIC.
