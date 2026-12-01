# User Flow — Portal Transparansi Publik (Modul K10)

| Atribut | Keterangan |
|---|---|
| Proyek | Portal Transparansi Publik — Modul K10 Pelaporan Publik dan Transparansi Dana |
| Kelompok / Tim | Kelompok 12 — BA, TW, Dev (3 orang) |
| Klien | Baitulmal Tazkia |
| Versi dokumen | 0.1 — Draft untuk presentasi dan walkthrough |
| Status | Belum sign-off; alur dan keputusan yang ditandai asumsi perlu divalidasi |
| Lokasi repository | `docs/userflow.md` |

> **Cara membaca:** Diagram memisahkan proses internal penyiapan/persetujuan snapshot dari pengalaman pengunjung publik. Panah dari proses internal ke portal menunjukkan data yang sudah disetujui untuk dipublikasikan. Halaman publik membaca snapshot tersimpan, bukan memanggil API hulu setiap kali pengunjung membuka halaman.

## 1. Tujuan dan aktor

Dokumen ini menggambarkan alur pengguna utama untuk bahan presentasi, walkthrough, dan pengejaran sign-off per modul/fitur.

| Aktor | Tujuan / tanggung jawab |
|---|---|
| Pengunjung / publik | Melihat ringkasan transparansi, memfilter informasi agregat, serta membuka atau mengunduh laporan PDF publik. |
| Proses integrasi K10 | Mengambil ringkasan secara berkala dari API Kelompok 1, Kelompok 4, dan Kelompok 10; memvalidasi metadata/struktur; dan menyimpan snapshot. |
| PIC / pemeriksa internal | Memeriksa ringkasan dan memutuskan apakah snapshot dapat dipublikasikan. Peran dan kewenangan final perlu dikonfirmasi. |
| Sekretariat | Peran pemeriksaan/persetujuan sebelum publikasi sebagaimana dirumuskan dalam SRS draft; pejabat yang berwenang dan mekanisme delegasinya perlu dikonfirmasi. |

## 2. Alur pengunjung / publik

```mermaid
flowchart TD
    A([Mulai]) --> B[Pengunjung membuka Portal Transparansi Publik]
    B --> C[Portal memuat halaman beranda]
    C --> D[Tampilkan kartu ringkasan dari snapshot publik]
    D --> D1[Penerimaan donasi per peruntukan]
    D --> D2[Kepatuhan syariah serta posisi dan penggunaan dana]
    D --> D3[Agregat penerima manfaat yang layak]
    D --> D4[Periode data dan timestamp pembaruan]
    D1 --> E
    D2 --> E
    D3 --> E
    D4 --> E
    E{Pengunjung ingin menyaring data?}
    E -- Tidak --> H[Lihat ringkasan pada beranda]
    E -- Ya --> F[Pilih periode dan/atau kategori yang tersedia]
    F --> G[Portal menampilkan rincian agregat sesuai filter]
    G --> H
    H --> I{Ingin melihat laporan PDF?}
    I -- Tidak --> Z([Selesai])
    I -- Ya --> J[Buka arsip laporan publik]
    J --> K[Pilih laporan/periode yang tersedia]
    K --> L{Laporan tersedia dan dapat diakses?}
    L -- Ya --> M[Buka pratinjau atau unduh PDF]
    L -- Tidak --> N[Tampilkan informasi laporan tidak tersedia]
    M --> Z
    N --> J
```

### Penjelasan langkah

1. **Membuka portal dan beranda.** Pengunjung masuk ke portal publik. Halaman mengambil data dari snapshot yang sudah dipublikasikan.
2. **Melihat kartu transparansi.** Beranda menyajikan ringkasan penerimaan donasi, posisi/penggunaan dana dan kepatuhan syariah, agregat penerima manfaat, periode data, serta timestamp pembaruan.
3. **Memfilter periode/kategori.** Pengunjung memilih filter yang disediakan antarmuka. Daftar kategori, pilihan periode, dan perilaku filter kosong masih perlu validasi.
4. **Melihat rincian agregat.** Portal menampilkan hasil agregasi yang telah disetujui. Informasi dengan jumlah kecil harus disembunyikan atau digabung sesuai kebijakan privasi yang disahkan.
5. **Membuka arsip laporan.** Pengunjung dapat menelusuri daftar laporan publik yang telah diterbitkan.
6. **Membuka atau mengunduh PDF.** Jika laporan tersedia, portal menyediakan pratinjau dan/atau unduhan sesuai keputusan desain. Jika tidak tersedia, portal memberi informasi yang jelas tanpa membocorkan informasi internal.

## 3. Alur internal / PIC — penyiapan sampai publikasi

```mermaid
flowchart TD
    A([Jadwal pengambilan data]) --> B[Proses K10 meminta ringkasan melalui API hulu]
    B --> C1[API Kelompok 1: rekap penerimaan donasi]
    B --> C2[API Kelompok 4: posisi dan penggunaan dana]
    B --> C3[API Kelompok 10: rekap penerima manfaat layak]
    C1 --> D[Validasi struktur, sumber, periode, timestamp, dan batas data]
    C2 --> D
    C3 --> D
    D --> E{Data valid dan aman untuk diproses?}
    E -- Tidak --> F[Catat kegagalan validasi; jangan jadikan snapshot publik]
    F --> G[Pertahankan snapshot valid terakhir]
    E -- Ya --> H[Simpan snapshot berkala beserta metadata]
    H --> I[Siapkan snapshot untuk pemeriksaan internal]
    I --> J[PIC/pemeriksa meninjau angka ringkasan dan aturan publikasi]
    J --> K{Disetujui untuk publikasi?}
    K -- Tidak --> L[Tolak atau minta perbaikan; catat alasan dan tindak lanjut]
    L --> I
    K -- Ya --> M[Publikasikan snapshot yang disetujui ke portal]
    M --> N[Susun laporan PDF berkala]
    N --> O[Arsipkan PDF terbit sebagai versi tersendiri]
    O --> P([Selesai / menunggu siklus berikutnya])
```

### Penjelasan langkah

1. **Pengambilan berkala.** K10 menerima ringkasan melalui API dari Kelompok 1 (Penerimaan Donasi), Kelompok 4 (Kepatuhan Syariah dan Pemisahan Dana), dan Kelompok 10 (Verifikasi Kelayakan Penerima Manfaat). Frekuensi/jadwal dan kontrak API final belum dikonfirmasi.
2. **Validasi.** K10 memeriksa struktur minimum serta metadata sumber, periode, dan timestamp; data yang tidak sesuai batas privasi tidak boleh disimpan sebagai data publik.
3. **Penyimpanan snapshot.** Snapshot menyimpan data ringkasan dan metadata pengambilannya. K10 tidak menghitung ulang angka sumber atau melakukan rekonsiliasi.
4. **Pemeriksaan internal.** Snapshot baru menunggu pemeriksaan/persetujuan sebelum dipublikasikan. Pemeriksa memvalidasi substansi, periode, dan kelayakan informasi untuk konsumsi publik.
5. **Keputusan.** Jika ditolak, snapshot tidak dipublikasikan; alasan dan tindak lanjut dicatat. Jika disetujui, snapshot dapat dipublikasikan.
6. **Publikasi dan arsip.** Portal menyajikan snapshot yang disetujui. Laporan PDF berkala disimpan sebagai arsip versi terbit dan tidak menimpa PDF terdahulu.

> **Catatan alur:** Jika API hulu tidak tersedia atau pengambilan gagal, sistem mempertahankan snapshot valid terakhir. Snapshot lama yang masih ditampilkan harus tetap disertai periode dan timestamp agar pengunjung memahami usia data. Aturan label/peringatan data lama perlu dikonfirmasi.

## 4. Batas sistem dan aturan data

- **Hanya data ringkasan/agregat.** K10 menerima dan menampilkan ringkasan dari tiga API hulu; tidak menjadi sumber utama angka.
- **Tanpa data pribadi.** Jangan menyimpan atau menampilkan identitas donatur, penerima manfaat, atau atribut yang dapat mengidentifikasi individu, termasuk melalui kombinasi agregat yang terlalu kecil.
- **Tanpa kredensial di artefak.** Token, password, secret, production credentials, data asli, dan dump database tidak boleh dimasukkan ke repository, diagram, contoh payload, atau bahan presentasi.
- **Tidak mengakses database hulu secara langsung.** Integrasi dilakukan melalui kontrak API yang disepakati; halaman publik membaca snapshot K10, bukan memanggil API hulu secara langsung.
- **Tidak menghitung ulang angka sumber.** K10 tidak melakukan pencatatan transaksi donasi, jurnal/akuntansi, rekonsiliasi angka hulu, atau verifikasi kelayakan individu.
- **Persetujuan sebelum publikasi.** Snapshot baru tidak ditampilkan kepada publik sebelum melalui pemeriksaan dan persetujuan pihak berwenang.
- **Snapshot dan arsip berversi.** Simpan metadata sumber/periode/timestamp; PDF yang sudah terbit tidak ditimpa.
- **Data pengembangan.** Gunakan data sintetis sampai perjanjian pemrosesan data dan perjanjian kerahasiaan yang relevan telah ditandatangani.

## 5. Titik asumsi awal yang perlu dikonfirmasi saat walkthrough

Semua butir berikut adalah pertanyaan terbuka, bukan keputusan yang telah disepakati.

| ID | Titik alur | Penanda / hal yang perlu dikonfirmasi | Pihak konfirmasi |
|---|---|---|---|
| UF-01 | Pengambilan ringkasan berkala | [ASUMSI AWAL - PERLU KONFIRMASI] Frekuensi, jadwal, cut-off, timeout, dan mekanisme retry pengambilan API. | Pemilik API Kelompok 1, 4, 10; PIC Keuangan; Tim Teknis |
| UF-02 | Validasi data | [ASUMSI AWAL - PERLU KONFIRMASI] Field wajib, format periode/timestamp, zona waktu, versi kontrak, dan aturan penolakan response. | Pemilik API terkait; PIC Keuangan; Tim Teknis |
| UF-03 | Pemeriksaan/persetujuan | [ASUMSI AWAL - PERLU KONFIRMASI] Siapa pejabat yang berwenang, apakah pemeriksaan dilakukan per snapshot atau per kategori, serta mekanisme delegasi. | PIC Sekretariat |
| UF-04 | Penolakan/perbaikan | [ASUMSI AWAL - PERLU KONFIRMASI] Status setelah ditolak, pihak yang memperbaiki data, pencatatan alasan, dan jalur pengajuan ulang. | PIC Sekretariat; PIC Keuangan; pemilik API |
| UF-05 | Agregat penerima manfaat | [ASUMSI AWAL - PERLU KONFIRMASI] Ambang jumlah minimum, suppression sekunder, dan kombinasi kategori/wilayah yang boleh ditampilkan. | PIC Sekretariat; Kelompok 10 |
| UF-06 | Filter publik | [ASUMSI AWAL - PERLU KONFIRMASI] Filter kategori/peruntukan, wilayah, asnaf, rentang periode, dan apakah semua dimensi tersebut boleh dibuka. | PIC Keuangan; PIC Sekretariat |
| UF-07 | Snapshot valid terakhir | [ASUMSI AWAL - PERLU KONFIRMASI] Umur maksimum snapshot, label data lama, dan kapan informasi harus disembunyikan. | PIC Keuangan; PIC Sekretariat; Tim Teknis |
| UF-08 | Laporan PDF | [ASUMSI AWAL - PERLU KONFIRMASI] Frekuensi, template, metadata wajib, pratinjau, penamaan versi, retensi, dan kebijakan koreksi/penarikan PDF. | PIC Sekretariat; PIC Keuangan |
| UF-09 | Publikasi | [ASUMSI AWAL - PERLU KONFIRMASI] Apakah persetujuan snapshot sekaligus mengotorisasi publikasi portal dan pembuatan PDF, atau diperlukan persetujuan terpisah. | PIC Sekretariat |

## 6. Pemetaan alur ke Functional Requirements

| Bagian alur | FR terkait |
|---|---|
| Mengambil ringkasan dari API tiga kelompok hulu | FR-001, FR-002, FR-003 |
| Validasi dan penyimpanan snapshot beserta metadata | FR-004 |
| Pemeriksaan dan persetujuan sebelum publikasi | FR-005 |
| Kartu penerimaan dan rincian penghimpunan | FR-006 |
| Kartu posisi/penggunaan dana dan rincian peruntukan | FR-007 |
| Agregat penerima manfaat dan perlindungan jumlah kecil | FR-008 |
| Periode dan timestamp pembaruan | FR-009 |
| Kegagalan API dan penggunaan snapshot valid terakhir | FR-010 |
| Pembuatan dan pengarsipan PDF tanpa menimpa versi terbit | FR-011 |
| Arsip, pratinjau/akses, dan unduhan PDF publik | FR-012 |

## 7. Checklist sign-off per modul/fitur

Gunakan tabel ini saat presentasi/walkthrough. Isi kolom keputusan dan bukti setelah memperoleh konfirmasi; jangan mengubah status menjadi disetujui hanya karena diagram telah dipresentasikan.

| ID / fitur | Yang perlu diperlihatkan dan disepakati | Reviewer/PIC | Status | Bukti / catatan |
|---|---|---|---|---|
| UF-S01 — Beranda dan kartu ringkasan | Jenis kartu, label, periode, timestamp, dan sumber angka | PIC Keuangan / PIC Sekretariat | Belum direview | [Isi saat walkthrough] |
| UF-S02 — Filter periode/kategori | Pilihan filter, kombinasi filter, dan perilaku hasil kosong | PIC Keuangan / PIC Sekretariat | Belum direview | [Isi saat walkthrough] |
| UF-S03 — Rincian agregat | Tingkat rincian yang boleh dibuka dan perlindungan jumlah kecil | PIC Sekretariat | Belum direview | [Isi saat walkthrough] |
| UF-S04 — Snapshot dan fallback | Frekuensi pengambilan, metadata, validasi, dan aturan snapshot lama | PIC Keuangan / Tim Teknis | Belum direview | [Isi saat walkthrough] |
| UF-S05 — Pemeriksaan/persetujuan | Otoritas, tahapan, penolakan, dan pengajuan ulang | PIC Sekretariat | Belum direview | [Isi saat walkthrough] |
| UF-S06 — Publikasi portal | Kondisi snapshot boleh terlihat publik dan penanganan kegagalan | PIC Sekretariat | Belum direview | [Isi saat walkthrough] |
| UF-S07 — PDF dan arsip | Jadwal, format, versi, retensi, pratinjau, dan unduhan | PIC Sekretariat / PIC Keuangan | Belum direview | [Isi saat walkthrough] |

**Status yang disarankan:** `Belum direview` → `Disetujui`, `Perlu revisi`, atau `Ditunda` (sertakan alasan dan tanggal tindak lanjut). Catat keputusan, nama/jabatan reviewer, tanggal, versi dokumen, serta tautan notulen atau bukti persetujuan.

## 8. Catatan presentasi

- Tampilkan **Alur Pengunjung / Publik** terlebih dahulu untuk menjelaskan manfaat portal.
- Lanjutkan dengan **Alur Internal / PIC** untuk menunjukkan asal data, kontrol sebelum publikasi, dan penanganan kegagalan.
- Saat membahas titik berlabel asumsi, minta keputusan eksplisit atau catat sebagai tindak lanjut; jangan mengubah asumsi menjadi aturan final tanpa persetujuan.
- Jika ada perubahan yang memengaruhi ruang lingkup atau kebutuhan, catat sebagai temuan/change request dan perbarui SRS, `docs/fr.md`, RTM, serta diagram terkait secara konsisten.
- Setelah sign-off formal, tetapkan versi baseline sesuai prosedur proyek. Jangan membuat tag baseline sebelum persetujuan benar-benar diberikan.

## 9. Riwayat revisi

| Versi | Tanggal | Perubahan | Status |
|---|---|---|---|
| 0.1 | 01 Desember 2026 | Penyusunan alur publik dan internal berdasarkan SRS K10 draft serta FR-001–FR-012 | Draft; belum sign-off |

---

**Akhir dokumen — `docs/userflow.md`.**
