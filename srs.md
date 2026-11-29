# Software Requirements Specification (SRS)
## Portal Transparansi Publik — Baitulmal Tazkia
**Kelompok:** 12  
**Modul:** K10 — Pelaporan Publik dan Transparansi Dana  
**Repository path:** `docs/srs.md`  
**Versi:** 0.1 — Draft untuk review  
**Tanggal:** 29 November 2026  
**Status:** Belum disetujui / belum sign-off  
**Pemilik dokumen:** Kelompok 12, STMIK Tazkia  
**Klien:** Baitulmal Tazkia

> **Status dan aturan interpretasi.** Dokumen ini adalah draf SRS berbasis workbook Kelompok 12 Bab 3 dan Bab 7.1 (halaman 21–23), serta BRS Kelompok 12 versi 1.0 Draft. Angka volume dan batas waktu response yang belum ditetapkan oleh kontrak API diberi label **[ASUMSI AWAL — PERLU KONFIRMASI]**. Semua nama ID BPMN dalam RTM adalah ID elemen yang diusulkan untuk dipakai konsisten pada model BPMN Kelompok 12; sesuaikan dengan ID aktual pada file `.bpmn` setelah model as-is disahkan. Tidak ada kebutuhan yang dinyatakan telah disetujui PIC sebelum sign-off.

---

# 1.1 Purpose

SRS ini menetapkan kebutuhan perangkat lunak Portal Transparansi Publik (Modul K10) yang dikembangkan Kelompok 12 untuk Baitulmal Tazkia. Portal menyajikan ringkasan informasi penghimpunan dana, posisi dan penggunaan dana per peruntukan, serta rekap jumlah penerima manfaat yang dinyatakan layak. Portal juga menyediakan laporan berkala dalam format PDF dan menampilkan waktu pembaruan data.

Dokumen ini menjadi acuan bagi:
- PIC Keuangan dan PIC Sekretariat Baitulmal Tazkia untuk memvalidasi kebutuhan, batas publikasi, dan proses persetujuan;
- Kelompok 12 untuk analisis, perancangan, implementasi, dan pengujian;
- tiga kelompok hulu untuk menyepakati kontrak API dan data yang dipertukarkan;
- dosen/penguji untuk menelusuri setiap kebutuhan ke sumber, elemen proses, dan metode verifikasi.

Tujuan SRS adalah mengubah kebutuhan bisnis dalam BRS menjadi kebutuhan perangkat lunak yang dapat diuji. Dokumen ini bukan persetujuan atas kebijakan keuangan atau publikasi; keputusan tersebut tetap memerlukan validasi PIC.

# 1.2 Scope

## 1.2.1 Task as-is yang didukung aplikasi

Dalam batas subsistem K10, aplikasi mendukung task berikut:
1. menerima rekapitulasi penghimpunan dana per peruntukan dari Kelompok 1 — Penerimaan Donasi;
2. menerima posisi dana per peruntukan beserta penggunaannya dari Kelompok 4 — Kepatuhan Syariah dan Pemisahan Dana;
3. menerima rekap jumlah penerima manfaat yang dinyatakan layak dari Kelompok 10 — Verifikasi Kelayakan Penerima Manfaat;
4. mengambil data sumber secara berkala melalui kontrak API dan menyimpan snapshot beserta waktu pengambilannya;
5. mempertahankan snapshot terakhir yang valid agar halaman publik tetap dapat menampilkan data saat API hulu tidak tersedia;
6. menyediakan pemeriksaan dan persetujuan Sekretariat sebelum snapshot baru dipublikasikan;
7. menyajikan angka ringkasan kepada publik dengan waktu pembaruan yang jelas;
8. menyediakan laporan berkala yang dapat diunduh sebagai PDF dan mempertahankan arsip PDF yang telah diterbitkan tanpa menimpanya.

## 1.2.2 Task yang tetap manual atau berada di luar aplikasi

- Penentuan kebijakan angka yang boleh dibuka kepada publik dan ambang agregasi kecil dilakukan oleh PIC Keuangan bersama PIC Sekretariat.
- Pemeriksaan substantif dan persetujuan publikasi tetap menjadi tanggung jawab pejabat Baitulmal Tazkia yang berwenang.
- Penyelesaian ketidaksesuaian angka sumber dilakukan oleh pemilik data pada kelompok hulu dan PIC Keuangan; K10 tidak menghitung ulang angka.
- Pencatatan jurnal akuntansi dilakukan oleh Balaka.
- Laporan internal pimpinan dan pengawas dikerjakan kelompok Laporan Penghimpunan dan Tutup Periode.
- Pengelolaan penerimaan donasi, verifikasi kelayakan, dan pencatatan data pribadi penerima manfaat tetap berada pada subsistem hulu.
- Penetapan jadwal dan frekuensi publikasi final memerlukan keputusan PIC.

**Batas sistem:** K10 adalah subsistem pelaporan publik, bukan sistem akuntansi, sistem penerimaan donasi, atau sistem pengelolaan penerima manfaat.

# 1.3 Product perspective

Portal Transparansi Publik merupakan subsistem hilir dalam ekosistem sistem Baitulmal Tazkia. Portal tidak menjadi sumber utama angka. K10 menerima ringkasan dari tiga subsistem hulu melalui API dan tidak mengakses tabel/database internal kelompok lain.

**Konteks integrasi:**

| Kelompok hulu | Subsistem / pemilik data | Data yang disediakan untuk K10 |
|---|---|---|
| Kelompok 1 | Penerimaan Donasi | Rekapitulasi penghimpunan per peruntukan, tanpa identitas donatur |
| Kelompok 4 | Kepatuhan Syariah dan Pemisahan Dana | Posisi dana per peruntukan beserta penggunaannya |
| Kelompok 10 | Verifikasi Kelayakan Penerima Manfaat | Jumlah penerima manfaat yang dinyatakan layak dalam bentuk rekapitulasi, tanpa identitas perseorangan |

**Batas konteks:**
- K10 mengambil angka secara berkala dan menyimpan snapshot beserta waktu pengambilan; halaman publik membaca snapshot, bukan memanggil API hulu setiap kali dibuka.
- Setiap snapshot harus dapat dibedakan berdasarkan sumber, periode data, dan waktu pengambilan.
- Data dengan jumlah sangat kecil disembunyikan atau digabung sesuai kebijakan yang disetujui Sekretariat agar identitas penerima manfaat tidak dapat disimpulkan dari gabungan wilayah, asnaf, dan jumlah.
- PDF yang sudah diterbitkan disimpan sebagai arsip tetap dan tidak ditimpa.
- Rekapitulasi wilayah menggunakan kode wilayah administrasi Kementerian Dalam Negeri yang konsisten dengan kelompok terkait.
- BPMN as-is dan peta ketergantungan antarkelompok menjadi artefak rujukan. Lihat `docs/bpmn/as-is-k10.bpmn` dan peta dependensi kelompok jika sudah tersedia; nama/path aktual **[PERLU KONFIRMASI REPOSITORY]**.

# 1.4 Product functions

Fungsi utama produk:
1. menerima data ringkasan dari tiga API hulu;
2. memvalidasi struktur minimum, sumber, periode, dan timestamp data yang diterima;
3. menyimpan snapshot berkala tanpa menghitung ulang angka sumber;
4. mengelola status snapshot (diterima, perlu pemeriksaan, disetujui, ditolak/gagal);
5. menampilkan informasi penghimpunan, posisi dan penggunaan dana, serta ringkasan penerima manfaat yang telah lolos aturan agregasi;
6. menampilkan waktu pengambilan/pembaruan pada setiap kelompok informasi;
7. mempertahankan layanan baca publik menggunakan snapshot valid terakhir ketika API hulu gagal;
8. menyusun dan menerbitkan laporan PDF berkala serta mengarsipkan versi yang telah diterbitkan;
9. menyediakan akses publik untuk melihat dan mengunduh laporan.

Rincian fungsi dan acceptance criteria terdapat pada Bagian 3.2. Diagram use case merupakan artefak terpisah; tautkan diagram final pada repository setelah tersedia.

# 1.5 User characteristics

Peran berikut diturunkan dari stakeholder register dan domain proses. Nama individu, kewenangan final, serta pemetaan lane BPMN perlu dikonfirmasi dengan Baitulmal Tazkia.

| Peran | Karakteristik dan kebutuhan |
|---|---|
| PIC Keuangan — Pengelola Rekapitulasi Keuangan/Posisi Dana | Memahami istilah peruntukan, posisi dan penggunaan dana, periode pelaporan, serta pemeriksaan konsistensi angka. Memvalidasi angka sumber sebelum diteruskan untuk persetujuan. |
| PIC Sekretariat — Pemeriksa dan Pemberi Persetujuan Publikasi | Menetapkan batas keterbukaan, memeriksa ringkasan, memutuskan persetujuan/penolakan publikasi, dan memastikan informasi penerima manfaat tidak mengungkap identitas. |
| Staf Layanan Donatur | Menjelaskan jenis laporan dan pertanyaan yang diterima dari donatur; dapat memberi masukan keterbacaan, tetapi kewenangan publikasi **[PERLU KONFIRMASI]**. |
| Pengunjung Portal Transparansi Publik | Membaca informasi ringkasan dan mengunduh laporan PDF; tidak memerlukan akun untuk informasi yang memang ditetapkan terbuka **[PERLU KONFIRMASI PIC]**. |
| Perwakilan Kelompok 1 — Penerimaan Donasi | Pemilik data rekap penghimpunan; bertanggung jawab pada kontrak dan kualitas data sumbernya. |
| Perwakilan Kelompok 4 — Kepatuhan Syariah dan Pemisahan Dana | Pemilik data posisi/penggunaan dana per peruntukan; bertanggung jawab pada kontrak dan definisi data sumber. |
| Perwakilan Kelompok 10 — Verifikasi Kelayakan Penerima Manfaat | Pemilik rekap jumlah penerima manfaat layak; bertanggung jawab pada agregasi aman dan kontrak sumber. |
| Operator teknis Kelompok 12 | Mengelola konfigurasi integrasi, snapshot, publikasi teknis, dan arsip sesuai persetujuan bisnis; akses administratif dibatasi. |

# 1.6 Limitations

1. K10 tidak menghitung ulang angka yang diterima dari subsistem hulu.
2. K10 tidak menyimpan data pribadi donatur atau penerima manfaat. Data hulu yang diterima harus berupa ringkasan tanpa identitas perseorangan.
3. Akses ke subsistem lain hanya melalui kontrak API; tidak boleh ada foreign key atau akses langsung ke tabel database kelompok lain.
4. Sebelum perjanjian pemrosesan data Baitulmal Tazkia–STMIK Tazkia dan perjanjian kerahasiaan per mahasiswa ditandatangani, pengembangan dan pengujian menggunakan data sintetis.
5. Kredensial production tidak boleh dimasukkan ke repository.
6. Jumlah penerima manfaat yang terlalu kecil harus disembunyikan atau digabung; ambang numeriknya **[PERLU KONFIRMASI PIC]**.
7. PDF yang sudah diterbitkan tidak boleh ditimpa.
8. Ruang lingkup kelompok kecil dan hanya mencakup portal pelaporan publik; permintaan untuk membangun fungsi akuntansi, penghimpunan, atau verifikasi penerima manfaat merupakan perubahan lingkup.
9. Batas teknologi dan lingkungan deployment mengikuti ketentuan program studi/MISI.302 dan keputusan arsitektur Kelompok 12; rincian stack final **[PERLU KONFIRMASI TIM TEKNIS]**.

# 1.7 Assumptions and dependencies

## Asumsi

- Setiap kelompok hulu menyediakan kontrak API dan contoh response sebelum integrasi nyata.
- API hulu mengirim ringkasan tanpa identitas pribadi.
- Definisi peruntukan, periode, timestamp, satuan, serta kode wilayah disepakati lintas kelompok.
- PIC Keuangan memvalidasi kesesuaian angka dan PIC Sekretariat menentukan persetujuan serta batas publikasi.
- Kebijakan ambang jumlah kecil disediakan/ditetapkan oleh Baitulmal Tazkia.
- Jadwal pengambilan snapshot berkala disepakati setelah wawancara; nilai awal belum ditetapkan.
- Saat API hulu tidak tersedia, portal menggunakan snapshot valid terakhir dan menampilkan timestamp snapshot tersebut.

## Dependensi dan tindakan jika tidak terpenuhi

| Dependensi | Pemilik | Risiko jika tidak terpenuhi | Tindakan K10 |
|---|---|---|---|
| API rekap penghimpunan | Kelompok 1 — Penerimaan Donasi | Angka penghimpunan tidak dapat diperbarui | Gunakan data contoh saat pengembangan; pada operasi, pertahankan snapshot valid terakhir dan catat kegagalan pengambilan |
| API posisi/penggunaan dana | Kelompok 4 — Kepatuhan Syariah dan Pemisahan Dana | Informasi posisi/penggunaan tidak dapat diperbarui | Gunakan data contoh saat pengembangan; pertahankan snapshot valid terakhir dan tampilkan timestamp |
| API rekap penerima manfaat | Kelompok 10 — Verifikasi Kelayakan Penerima Manfaat | Ringkasan penerima manfaat tidak tersedia atau tidak aman | Jangan tampilkan agregat yang belum memenuhi aturan privasi; pertahankan snapshot valid terakhir yang telah disetujui |
| Keputusan PIC Keuangan | Baitulmal Tazkia | Definisi angka/periode tidak konsisten | Tandai kebutuhan terkait belum disetujui; jangan mengarang angka atau aturan rekonsiliasi |
| Keputusan PIC Sekretariat | Baitulmal Tazkia | Risiko publikasi data sensitif atau tanpa otorisasi | Tahan publikasi snapshot baru sampai ada persetujuan |
| Perjanjian pemrosesan data dan kerahasiaan | Baitulmal Tazkia dan STMIK Tazkia | Penggunaan data asli tidak diizinkan | Gunakan data sintetis saja |

# 1.8 Apportioning of requirements

Prioritas awal menggunakan MoSCoW. Prioritas ini merupakan usulan Kelompok 12 dan belum menjadi baseline sampai disetujui PIC.

| ID | Kebutuhan | Prioritas |
|---|---|---|
| FR-001 | Menerima rekap penghimpunan dari API Kelompok 1 | Must Have |
| FR-002 | Menerima posisi/penggunaan dana dari API Kelompok 4 | Must Have |
| FR-003 | Menerima rekap penerima manfaat layak dari API Kelompok 10 | Must Have |
| FR-004 | Menyimpan snapshot beserta sumber, periode, dan timestamp | Must Have |
| FR-005 | Menyediakan pemeriksaan dan persetujuan Sekretariat sebelum publikasi | Must Have |
| FR-006 | Menampilkan ringkasan penghimpunan per peruntukan | Must Have |
| FR-007 | Menampilkan posisi dan penggunaan dana per peruntukan | Must Have |
| FR-008 | Menampilkan rekap penerima manfaat dengan perlindungan agregasi kecil | Must Have |
| FR-009 | Menampilkan waktu pembaruan pada informasi angka | Must Have |
| FR-010 | Menyediakan snapshot valid terakhir saat API hulu tidak tersedia | Must Have |
| FR-011 | Membuat dan mengarsipkan PDF berkala tanpa menimpa PDF terbit | Must Have |
| FR-012 | Menyediakan daftar/akses unduh laporan PDF untuk publik | Must Have |
| NFR-001 | Mematuhi larangan penyimpanan identitas perseorangan di K10 | Must Have |
| NFR-002 | Memastikan API hulu tidak dipanggil saat halaman publik dibuka | Must Have |
| NFR-003 | Menyediakan metadata periode dan waktu pengambilan untuk setiap snapshot | Must Have |
| NFR-004 | Memenuhi target response API/halaman setelah disepakati dan diuji | Should Have — angka final perlu konfirmasi |
| NFR-005 | Menyediakan dokumentasi kontrak API berversi | Should Have |
| NFR-006 | Menyediakan log operasional untuk keberhasilan/kegagalan pengambilan | Should Have; cakupan log perlu konfirmasi |

Kebutuhan Won’t Have atau kebutuhan yang mengubah proses bisnis dicatat sebagai kandidat change request, bukan disisipkan langsung ke SRS. Tidak ada fitur akuntansi, pencatatan donasi, pengelolaan identitas penerima manfaat, atau laporan internal dalam baseline ini.

# 2 References

| Referensi | Penggunaan |
|---|---|
| Workbook Proyek Kelompok 12 — Portal Transparansi Publik, Bab 2 | Konteks klien, stakeholder domain, dan batasan data |
| Workbook Proyek Kelompok 12, Bab 3.1–3.7 | Kondisi yang perlu dikonfirmasi, lingkup, pertanyaan klien, batas lingkup, dependensi, risiko, dan catatan teknis |
| Workbook Proyek Kelompok 12, Bab 7.1, halaman 21–23 | Struktur wajib SRS dan isi yang harus dijelaskan pada setiap bagian |
| BRS Portal Transparansi Publik Kelompok 12, versi 1.0 Draft | Kebutuhan bisnis dan aturan bisnis turunan; belum sign-off |
| Stakeholder Register Kelompok 12 | Nama peran dan stakeholder terkait proses |
| Catatan wawancara PIC Keuangan dan PIC Sekretariat | **Belum tersedia — tambahkan tautan/catatan setelah wawancara** |
| Hasil survei donatur/publik | Tidak tersedia pada saat penyusunan; **[PERLU KONFIRMASI apakah survei dilakukan]** |
| Peta ketergantungan antarkelompok Minggu 2 | **Belum tersedia/tautan repository perlu diisi** |
| BPMN as-is K10 (`.bpmn`) | **Tautan/ID elemen final perlu diisi setelah model disahkan** |
| Kontrak OpenAPI Kelompok 1, 4, dan 10 | Belum diterbitkan/ditautkan pada saat draf ini; gunakan kontrak berversi sebagai sumber field dan skema final |
| ISO/IEC/IEEE 29148:2018 | Kerangka SRS sesuai arahan workbook, subklausul 8.5.2 dan klausul 9.6 |

# 3.1 External interfaces

## 3.1.1 Antarmuka pengguna

| ID | Antarmuka | Aktor | Data/aksi | Kriteria antarmuka |
|---|---|---|---|---|
| UI-001 | Halaman ringkasan transparansi | Pengunjung Portal | Melihat penghimpunan, posisi/penggunaan dana, rekap penerima manfaat | Menampilkan hanya snapshot yang telah disetujui; menampilkan periode dan waktu pembaruan |
| UI-002 | Halaman/komponen laporan PDF | Pengunjung Portal | Melihat daftar laporan dan mengunduh PDF | Setiap item menampilkan periode/tanggal; unduhan menghasilkan file arsip yang sama dengan versi diterbitkan |
| UI-003 | Antarmuka pemeriksaan publikasi | PIC Sekretariat | Melihat snapshot yang menunggu pemeriksaan; menyetujui/menolak | Akses dibatasi ke peran berwenang; setiap keputusan memiliki waktu dan identitas peran pemeriksa |
| UI-004 | Antarmuka status integrasi/snapshot | Operator teknis Kelompok 12 | Melihat status pengambilan dan timestamp | Tidak menampilkan kredensial atau data pribadi |

Ketersediaan login, metode autentikasi, dan kanal administrasi **[PERLU KONFIRMASI PIC/Tim Teknis]**. Jika pengelolaan persetujuan dilakukan melalui mekanisme internal yang sudah ada, UI-003 dapat diganti dengan integrasi/prosedur manual yang disepakati; perubahan harus tercermin dalam BPMN dan SRS.

## 3.1.2 Antarmuka antarsistem

Angka volume dan timeout berikut adalah **asumsi awal untuk perencanaan pengujian**, bukan spesifikasi kelompok hulu. Nilai final wajib disepakati melalui peta dependensi Minggu 2 dan kontrak OpenAPI Minggu 5. Perkiraan awal mengasumsikan satu batch ringkasan per sumber per periode, bukan transaksi individual.

| ID | Sumber / pemilik data | Data yang diterima K10 | Perkiraan volume awal | Batas waktu response awal | Trigger/frekuensi | Validasi dan kegagalan |
|---|---|---|---|---|---|---|
| IF-API-001 | Kelompok 1 — Penerimaan Donasi; pemilik: PIC/kelompok Penerimaan Donasi | Rekap jumlah/nilai penghimpunan per peruntukan; kode peruntukan; periode/cut-off; mata uang/satuan bila relevan; waktu data dibuat/diperbarui. Tidak menerima nama, kontak, atau identitas donatur. | **[ASUMSI AWAL]** 1–200 baris ringkasan per batch; payload JSON ≤ 1 MB | **[ASUMSI AWAL]** timeout 5 detik per request; paling banyak 2 retry dengan jeda bertahap. Konfirmasi dengan pemilik API. | Pengambilan berkala sesuai jadwal yang disetujui; jadwal final **[PERLU KONFIRMASI]** | Validasi schema, kode peruntukan, periode, timestamp, dan nilai numerik. Jika gagal, jangan mengganti snapshot valid terakhir; catat kegagalan. |
| IF-API-002 | Kelompok 4 — Kepatuhan Syariah dan Pemisahan Dana; pemilik: PIC/kelompok Kepatuhan Syariah dan Pemisahan Dana | Posisi dana per peruntukan dan ringkasan penggunaan dana per peruntukan; kode peruntukan; periode/cut-off; satuan; timestamp. Tidak meminta jurnal transaksi individual. | **[ASUMSI AWAL]** 1–200 baris ringkasan per batch; payload JSON ≤ 1 MB | **[ASUMSI AWAL]** timeout 5 detik per request; paling banyak 2 retry dengan jeda bertahap. Konfirmasi dengan pemilik API. | Pengambilan berkala; harus selaras dengan periode data Kelompok 1 sejauh disepakati | Validasi schema, periode, kode peruntukan, satuan, timestamp, dan kelengkapan field posisi/penggunaan. Jika gagal, pertahankan snapshot sebelumnya. |
| IF-API-003 | Kelompok 10 — Verifikasi Kelayakan Penerima Manfaat; pemilik: PIC/kelompok Verifikasi Kelayakan Penerima Manfaat | Jumlah penerima manfaat yang dinyatakan layak dalam agregat per asnaf dan/atau kode wilayah administrasi Kemendagri; periode; timestamp. Tidak menerima nama, NIK, alamat rinci, kontak, atau ID perseorangan. | **[ASUMSI AWAL]** 1–500 baris agregat per batch; payload JSON ≤ 1 MB | **[ASUMSI AWAL]** timeout 5 detik per request; paling banyak 2 retry dengan jeda bertahap. Konfirmasi dengan pemilik API. | Pengambilan berkala sesuai jadwal; frekuensi final **[PERLU KONFIRMASI]** | Validasi schema, kode wilayah, kategori asnaf, periode, dan timestamp. Terapkan aturan penyembunyian/penggabungan agregat kecil sebelum publikasi. Jika gagal, pertahankan snapshot terakhir yang disetujui. |

### Persyaratan kontrak umum API

- Setiap endpoint harus memiliki dokumentasi OpenAPI berversi dan contoh response sintetis.
- Response memuat identitas sumber/versi kontrak, periode data, timestamp sumber, serta struktur agregat yang disepakati.
- K10 tidak mengakses database kelompok hulu secara langsung dan tidak menyimpan foreign key ke tabel kelompok lain.
- Skema, nama field, format tanggal/waktu, satuan nilai, kode peruntukan, dan kode wilayah harus disepakati lintas kelompok.
- Pengambilan data berjalan sebagai proses terjadwal/terkendali; halaman publik membaca snapshot tersimpan.
- Kegagalan API tidak boleh menghapus atau menimpa snapshot valid terakhir.
- Data yang belum memenuhi validasi atau belum disetujui tidak boleh ditampilkan sebagai angka publik final.
- Batas response 5 detik dan volume pada tabel adalah target awal untuk negosiasi, bukan komitmen hulu sampai disetujui.

# 3.2 Functions

## 3.2.1 Konvensi

Setiap fungsi ditulis sebagai User Story dengan ID stabil `FR-xxx`. Acceptance Criteria menggunakan Given–When–Then dan memiliki hasil yang dapat diamati. Nilai periode, jadwal, ambang agregasi, serta beberapa batas teknis masih memerlukan persetujuan PIC.

## 3.2.2 User stories dan acceptance criteria

### FR-001 — Terima rekap penghimpunan dari Kelompok 1

**User Story:** Sebagai proses integrasi K10, saya ingin menerima rekap penghimpunan per peruntukan dari API Kelompok 1 agar portal menggunakan angka resmi dari pemilik data.

- **AC-001.1** — Given endpoint Kelompok 1 mengembalikan response yang sesuai kontrak OpenAPI, When proses pengambilan dijalankan, Then K10 menerima dan mencatat response beserta sumber, versi kontrak, periode, dan timestamp.
- **AC-001.2** — Given response memuat identitas donatur atau atribut pribadi yang tidak diizinkan, When validasi dilakukan, Then response ditolak untuk penyimpanan dan kejadian dicatat sebagai kegagalan validasi.
- **AC-001.3** — Given endpoint tidak merespons dalam batas timeout yang disepakati, When request berakhir, Then K10 mencatat kegagalan dan tidak menghapus snapshot sebelumnya.

### FR-002 — Terima posisi dan penggunaan dana dari Kelompok 4

**User Story:** Sebagai proses integrasi K10, saya ingin menerima posisi dan penggunaan dana per peruntukan dari API Kelompok 4 agar portal menampilkan ringkasan dari sumber yang berwenang.

- **AC-002.1** — Given response sesuai kontrak, When data diterima, Then K10 menyimpan ringkasan posisi dan penggunaan beserta periode dan timestamp sumber.
- **AC-002.2** — Given salah satu field wajib posisi atau penggunaan tidak tersedia, When validasi dijalankan, Then batch ditandai tidak valid dan tidak menggantikan snapshot valid terakhir.
- **AC-002.3** — Given response berisi data jurnal/transaksi individual yang tidak termasuk kontrak, When validasi dilakukan, Then data tersebut tidak disimpan dan kegagalan dicatat.

### FR-003 — Terima rekap penerima manfaat layak dari Kelompok 10

**User Story:** Sebagai proses integrasi K10, saya ingin menerima jumlah penerima manfaat layak dalam bentuk agregat dari API Kelompok 10 agar portal tidak memproses identitas individu.

- **AC-003.1** — Given response hanya memuat agregat yang sesuai kontrak, When data diterima, Then K10 menyimpan agregat per dimensi yang disetujui, periode, kode wilayah, dan timestamp.
- **AC-003.2** — Given response memuat nama, NIK, alamat rinci, kontak, atau ID perseorangan, When validasi dilakukan, Then batch ditolak untuk penyimpanan dan dicatat sebagai pelanggaran kontrak.
- **AC-003.3** — Given kode wilayah tidak mengikuti kode administrasi yang disepakati, When validasi dilakukan, Then record ditandai tidak valid dan tidak diterbitkan.

### FR-004 — Simpan snapshot data berkala

**User Story:** Sebagai operator K10, saya ingin menyimpan snapshot data dari setiap sumber beserta waktu pengambilannya agar halaman publik tidak bergantung pada ketersediaan API saat dibuka.

- **AC-004.1** — Given batch dari sumber lolos validasi, When proses snapshot selesai, Then sistem menyimpan payload ringkasan, sumber, periode data, timestamp sumber, timestamp pengambilan, dan versi kontrak.
- **AC-004.2** — Given snapshot untuk periode yang sama sudah tersimpan, When batch baru diterima, Then sistem membuat versi snapshot baru atau mengikuti kebijakan versioning yang disetujui dan tidak menghapus histori tanpa aturan retensi yang disetujui.
- **AC-004.3** — Given proses penyimpanan gagal, When transaksi berakhir, Then snapshot valid sebelumnya tetap dapat dibaca.

### FR-005 — Periksa dan setujui snapshot sebelum publikasi

**User Story:** Sebagai PIC Sekretariat, saya ingin memeriksa dan menyetujui snapshot agar hanya informasi yang telah diperiksa yang tampil sebagai informasi publik.

- **AC-005.1** — Given snapshot baru telah tersimpan dan berstatus menunggu pemeriksaan, When PIC Sekretariat membuka daftar pemeriksaan, Then snapshot ditampilkan bersama sumber, periode, dan timestamp.
- **AC-005.2** — Given snapshot belum disetujui, When pengunjung publik membuka portal, Then snapshot tersebut tidak ditampilkan sebagai angka publik yang telah disetujui.
- **AC-005.3** — Given PIC Sekretariat menyetujui snapshot, When keputusan disimpan, Then status snapshot berubah menjadi disetujui dan waktu keputusan tercatat.
- **AC-005.4** — Given PIC Sekretariat menolak snapshot, When keputusan disimpan, Then snapshot tidak dipublikasikan dan alasan penolakan tercatat.
- **AC-005.5** — Given aktor tidak memiliki peran persetujuan, When aktor mencoba menyetujui/menolak, Then sistem menolak tindakan tersebut.

### FR-006 — Tampilkan penghimpunan per peruntukan

**User Story:** Sebagai pengunjung portal, saya ingin melihat ringkasan penghimpunan per peruntukan agar dapat memahami dana yang dihimpun.

- **AC-006.1** — Given terdapat snapshot penghimpunan berstatus disetujui, When pengunjung membuka halaman transparansi, Then sistem menampilkan angka sesuai nilai sumber tanpa menghitung ulang.
- **AC-006.2** — Given tidak ada snapshot penghimpunan yang disetujui, When halaman dibuka, Then sistem menampilkan status data belum tersedia dan tidak menampilkan angka yang belum disetujui.
- **AC-006.3** — Given beberapa peruntukan tersedia, When ringkasan ditampilkan, Then setiap angka ditampilkan bersama label peruntukannya dan periode data.

### FR-007 — Tampilkan posisi dan penggunaan dana per peruntukan

**User Story:** Sebagai pengunjung portal, saya ingin melihat posisi dan penggunaan dana per peruntukan agar dapat memahami ringkasan pengelolaan dana.

- **AC-007.1** — Given snapshot posisi/penggunaan telah disetujui, When halaman dibuka, Then sistem menampilkan nilai posisi dan penggunaan sesuai response sumber.
- **AC-007.2** — Given data posisi atau penggunaan belum disetujui, When halaman dibuka, Then data tersebut tidak ditampilkan sebagai informasi final.
- **AC-007.3** — Given nilai posisi dan penggunaan memiliki periode berbeda, When halaman menampilkan kedua nilai, Then sistem menampilkan periode masing-masing dan tidak menyatakan keduanya sebagai satu periode yang sama.

### FR-008 — Tampilkan agregat penerima manfaat dengan perlindungan jumlah kecil

**User Story:** Sebagai pengunjung portal, saya ingin melihat rekap penerima manfaat dalam bentuk agregat agar transparansi tidak mengungkap identitas individu.

- **AC-008.1** — Given agregat telah disetujui dan nilainya memenuhi ambang publikasi, When halaman ditampilkan, Then agregat ditampilkan menurut dimensi asnaf/wilayah yang disetujui.
- **AC-008.2** — Given agregat berada di bawah ambang yang disetujui PIC, When sistem menyiapkan keluaran publik, Then agregat disembunyikan atau digabung sesuai aturan yang disetujui.
- **AC-008.3** — Given ambang numerik belum ditetapkan, When data penerima manfaat disiapkan untuk publikasi, Then publikasi agregat rinci ditahan sampai aturan disetujui.
- **AC-008.4** — Given data sumber mengandung identitas individu, When proses validasi berjalan, Then data tidak diteruskan ke keluaran publik.

### FR-009 — Tampilkan waktu pembaruan informasi

**User Story:** Sebagai pengunjung portal, saya ingin mengetahui kapan angka terakhir diambil agar dapat menilai kebaruan informasi.

- **AC-009.1** — Given angka ditampilkan, When halaman dirender, Then sistem menampilkan timestamp pengambilan snapshot yang menjadi sumber angka tersebut.
- **AC-009.2** — Given timestamp sumber berbeda dari timestamp pengambilan, When informasi ditampilkan, Then kedua waktu dibedakan atau label waktu yang digunakan dijelaskan secara eksplisit.
- **AC-009.3** — Given data berasal dari snapshot lama karena API gagal, When angka ditampilkan, Then timestamp snapshot lama tetap ditampilkan dan tidak diganti dengan waktu akses halaman.

### FR-010 — Sajikan snapshot valid terakhir ketika API hulu tidak tersedia

**User Story:** Sebagai pengunjung portal, saya ingin tetap melihat snapshot terakhir yang valid ketika API hulu tidak tersedia agar halaman tidak menjadi kosong hanya karena gangguan sumber.

- **AC-010.1** — Given snapshot valid dan disetujui tersedia, When API hulu gagal diakses, Then portal tetap menampilkan snapshot tersebut beserta timestamp pengambilannya.
- **AC-010.2** — Given tidak pernah ada snapshot valid dan API hulu gagal, When halaman dibuka, Then portal menampilkan status data belum tersedia dan tidak membuat angka pengganti.
- **AC-010.3** — Given pengambilan data baru gagal, When proses gagal berakhir, Then snapshot terakhir tidak berubah.

### FR-011 — Buat dan arsipkan laporan PDF berkala

**User Story:** Sebagai PIC Sekretariat, saya ingin menerbitkan laporan PDF dari data yang telah disetujui agar publik dapat mengunduh laporan periode tertentu.

- **AC-011.1** — Given data periode telah disetujui, When proses penerbitan dijalankan, Then sistem menghasilkan PDF yang memuat periode laporan dan tanggal penyusunan.
- **AC-011.2** — Given PDF periode sebelumnya telah diterbitkan, When PDF periode baru diterbitkan, Then file periode sebelumnya tetap tersedia dan byte file lama tidak berubah.
- **AC-011.3** — Given proses pembuatan PDF gagal, When proses berakhir, Then sistem tidak menandai laporan sebagai terbit dan tidak membuat tautan unduhan aktif.
- **AC-011.4** — Given laporan PDF diterbitkan, When arsip dibuka kembali, Then file yang diunduh sama dengan file yang diterbitkan.

### FR-012 — Temukan dan unduh laporan PDF

**User Story:** Sebagai pengunjung portal, saya ingin menemukan dan mengunduh laporan PDF yang telah diterbitkan agar dapat membaca laporan periode sebelumnya.

- **AC-012.1** — Given satu atau lebih PDF telah diterbitkan, When pengunjung membuka daftar laporan, Then daftar menampilkan periode dan tanggal penerbitan setiap PDF.
- **AC-012.2** — Given pengunjung memilih satu laporan, When tautan unduh diaktifkan, Then browser menerima file PDF arsip yang sesuai dengan laporan terpilih.
- **AC-012.3** — Given laporan belum diterbitkan atau ditarik sesuai prosedur resmi, When pengunjung meminta file, Then sistem tidak menyediakan tautan unduhan aktif.

# 3.3 Usability requirements

| ID | Kebutuhan terukur | Metode ukur / kriteria |
|---|---|---|
| NFR-USA-001 | Pengunjung dapat mencapai ringkasan penghimpunan, posisi/penggunaan dana, dan penerima manfaat dari halaman utama dalam maksimal 2 interaksi (klik/aktivasi) per bagian. | Uji tugas dengan minimal 5 peserta; seluruh peserta menyelesaikan navigasi tiap bagian dalam ≤2 interaksi. Target peserta adalah rancangan uji, validasi dosen/PIC. |
| NFR-USA-002 | Label peruntukan, posisi dana, dan penggunaan dana dibedakan secara eksplisit pada tampilan. | Inspeksi UI; 100% komponen angka memiliki label kategori dan periode. |
| NFR-USA-003 | Timestamp pembaruan dapat ditemukan tanpa membuka halaman detail tambahan. | Uji inspeksi; timestamp terlihat pada komponen informasi angka di halaman yang sama. |
| NFR-USA-004 | Pengunjung dapat mencapai daftar PDF dari halaman utama dalam maksimal 2 interaksi dan mengunduh laporan terpilih dalam maksimal 1 interaksi tambahan. | Uji tugas; maksimal 3 interaksi dari halaman utama hingga memulai unduhan. |
| NFR-USA-005 | Istilah domain yang tidak umum disertai label/penjelasan pada halaman atau daftar istilah. | Review PIC Sekretariat; seluruh istilah domain pada tampilan publik tercakup dalam daftar istilah/tooltip/penjelasan. |

Target peserta uji dan batas interaksi merupakan target rancangan Kelompok 12; validasi UAT tetap diperlukan.

# 3.4 Performance requirements

Target final harus dikonfirmasi dengan PIC dan pemilik API. Untuk memungkinkan pengujian awal, nilai berikut ditetapkan sebagai **target sementara**, bukan jaminan kapasitas production.

| ID | Kebutuhan | Target sementara dan metode verifikasi |
|---|---|---|
| NFR-PER-001 | Halaman publik membaca snapshot tersimpan dan tidak memanggil API hulu saat halaman dibuka. | 0 request ke tiga API hulu selama pengujian pembukaan halaman publik; diverifikasi melalui log/mock server. |
| NFR-PER-002 | K10 menerima satu batch ringkasan dari setiap sumber hulu. | Target awal volume: Kelompok 1 ≤200 baris/batch; Kelompok 4 ≤200 baris/batch; Kelompok 10 ≤500 baris/batch; payload per sumber ≤1 MB. Uji beban menggunakan data sintetis. **[PERLU KONFIRMASI PEMILIK API]** |
| NFR-PER-003 | Halaman publik menampilkan snapshot yang tersedia dalam batas waktu terukur. | Target awal p95 ≤3 detik untuk 100 pengguna virtual dan dataset uji yang disepakati. **[PERLU KONFIRMASI TIM TEKNIS]** |
| NFR-PER-004 | Setiap request API hulu memiliki batas waktu. | Timeout awal 5 detik per request dan maksimum 2 retry; uji dengan mock API lambat/tidak merespons. **[PERLU KONFIRMASI PEMILIK API]** |
| NFR-PER-005 | Pembuatan PDF selesai dalam batas waktu terukur. | Target awal ≤30 detik untuk satu laporan dengan dataset uji maksimal 500 baris agregat; ukur dari mulai proses hingga file siap. **[PERLU KONFIRMASI PIC/Tim Teknis]** |
| NFR-PER-006 | Proses pengambilan snapshot dapat menyelesaikan ketiga sumber dalam satu siklus. | Target awal satu siklus ≤60 detik, tidak termasuk waktu menunggu persetujuan; uji integrasi dengan mock API. **[PERLU KONFIRMASI]** |

# 3.5 Logical database requirements

K10 menyimpan data ringkasan/snapshot dan arsip publikasi, bukan data perseorangan. Skema fisik mengikuti rancangan database dan kontrak API yang disetujui; tabel berikut menjelaskan entitas logis minimum.

| Entitas logis | Atribut logis minimum | Data pribadi? | Aturan penyimpanan |
|---|---|---|---|
| SourceSnapshot | snapshot_id, source_group, source_contract_version, reporting_period, source_timestamp, fetched_at, status, payload_reference | Tidak, jika payload hanya agregat sesuai kontrak | Simpan snapshot yang diperlukan untuk publikasi dan audit perubahan; retensi final **[PERLU KONFIRMASI PIC]** |
| DonationSummary | snapshot_id, allocation_code, allocation_label, period, amount/value, currency/unit | Tidak boleh memuat identitas donatur | Nilai sama dengan ringkasan sumber; K10 tidak menghitung ulang |
| FundPositionSummary | snapshot_id, allocation_code, period, position_amount, usage_amount, currency/unit | Tidak | Simpan sesuai periode dan definisi sumber |
| BeneficiaryAggregate | snapshot_id, asnaf_code, administrative_region_code, period, beneficiary_count, publication_state | Tidak boleh memuat identitas penerima | Terapkan penyembunyian/penggabungan jumlah kecil sebelum publikasi |
| PublicationApproval | approval_id, snapshot_id, decision, decision_time, approver_role, reason | Nama personal approver tidak diperlukan dalam model publik; identitas internal mengikuti kebijakan akses | Simpan bukti keputusan sesuai kebijakan audit **[PERLU KONFIRMASI]** |
| PublicReport | report_id, reporting_period, generated_at, published_at, file_reference, version, publication_status | Tidak | File terbit immutable; versi baru menghasilkan record/file baru |
| IntegrationEvent | event_id, source_group, request_time, response_time, outcome, error_category, contract_version | Tidak | Jangan menyimpan token, secret, atau payload pribadi pada log |

**Atribut pribadi yang dilarang pada data K10:** nama donatur, alamat/kontak donatur, nama penerima manfaat, NIK, alamat rinci, nomor telepon, identitas keluarga, atau identifier yang dapat mengidentifikasi individu.

**Masa simpan:** masa simpan snapshot, log, metadata persetujuan, dan PDF **[PERLU KONFIRMASI PIC Sekretariat/Keuangan serta kebijakan retensi organisasi]**. Sampai ada keputusan, jangan menetapkan periode retensi sebagai fakta. PDF terbit tidak boleh ditimpa; penghapusan/retensi arsip hanya boleh mengikuti kebijakan resmi yang disetujui.

# 3.6 Design constraints

1. Implementasi mengikuti batas teknologi dan lingkungan yang ditetapkan program studi dan mata kuliah terkait; rincian stack dicatat pada dokumen desain/ADR.
2. Data subsistem lain hanya boleh diakses melalui API yang terdokumentasi; tidak ada query langsung ke database kelompok hulu.
3. Tidak ada foreign key lintas database kelompok.
4. K10 tidak melakukan kalkulasi ulang angka sumber.
5. Data pribadi tidak disimpan; pengembangan sebelum perjanjian pemrosesan data dan kerahasiaan ditandatangani menggunakan data sintetis.
6. Kredensial dan secret tidak disimpan di repository atau log.
7. Pengambilan data dilakukan berkala ke snapshot; rendering halaman publik tidak memanggil ulang API hulu.
8. Snapshot valid terakhir dipertahankan ketika pengambilan berikutnya gagal.
9. Agregat jumlah kecil disembunyikan/digabung sesuai kebijakan yang disetujui.
10. PDF yang telah diterbitkan tidak ditimpa.
11. Kode wilayah menggunakan kode wilayah administrasi Kementerian Dalam Negeri yang konsisten dengan kelompok terkait.
12. Penggunaan gateway, template pipeline, dan observability dari Tim 4 bersifat pilihan; kelompok tetap memiliki jalur deployment sendiri.

# 3.7 Standards compliance

| Standar/peraturan | Penerapan pada K10 | Bukti verifikasi |
|---|---|---|
| ISO/IEC/IEEE 29148:2018 | Struktur dan dokumentasi kebutuhan SRS mengikuti kerangka yang dirujuk workbook (subklausul 8.5.2 dan klausul 9.6). | Inspeksi kelengkapan seluruh bagian 1.1–5 dan review dosen. |
| Undang-Undang Republik Indonesia Nomor 27 Tahun 2022 tentang Pelindungan Data Pribadi | K10 tidak menyimpan data pribadi; data penerima manfaat dan donatur yang diterima/ditampilkan harus berupa agregat tanpa identitas perseorangan. Pemrosesan data asli hanya setelah perjanjian yang dipersyaratkan ditandatangani. | Inspeksi skema, payload API, log, halaman publik, dan PDF; review perjanjian pemrosesan data/kerahasiaan. |
| Ketentuan pengelolaan zakat yang berlaku bagi Baitulmal Tazkia | Informasi yang dipublikasikan harus mengikuti kebijakan dan ketentuan pengelolaan zakat yang berlaku bagi organisasi. Ketentuan spesifik yang menjadi dasar publikasi **[PERLU KONFIRMASI PIC/Bagian Kepatuhan]**. | Daftar kebijakan/regulasi resmi yang disahkan Baitulmal; review PIC Sekretariat/Keuangan. |
| Kontrak API antarkelompok | Integrasi mengikuti kontrak API berversi dan contoh response yang disepakati. | Inspeksi dokumen OpenAPI dan uji kontrak. |

Bagian ini tidak menggantikan telaah hukum. Identifikasi peraturan teknis pengelolaan zakat yang spesifik harus dikonfirmasi oleh Baitulmal Tazkia.

# 3.8 Software system attributes

| ID | Atribut | Kebutuhan/ukuran |
|---|---|---|
| NFR-REL-001 | Keandalan | Kegagalan satu request API tidak menghapus snapshot valid sebelumnya; diuji dengan simulasi timeout dan response invalid. |
| NFR-AVL-001 | Ketersediaan | Jika API hulu tidak tersedia dan snapshot valid tersedia, portal tetap menyajikan snapshot terakhir beserta timestamp; diuji dengan mematikan mock API. |
| NFR-AVL-002 | Integritas snapshot | Snapshot tersimpan tidak berubah akibat kegagalan pengambilan berikutnya; diverifikasi dengan membandingkan hash/isi sebelum dan sesudah uji kegagalan. |
| NFR-AVL-003 | Persistensi arsip PDF | PDF yang sudah diterbitkan tetap tersedia dan tidak berubah ketika periode baru diterbitkan; diverifikasi dengan hash file. |
| NFR-SEC-001 | Keamanan dan privasi | Tidak ada data pribadi pada payload yang disimpan, halaman publik, PDF, atau log; diverifikasi melalui inspeksi dan uji data sintetis yang mengandung field terlarang. |
| NFR-SEC-002 | Kontrol akses | Hanya peran yang berwenang dapat menyetujui/menolak publikasi; diuji dengan akun/peran yang diizinkan dan tidak diizinkan. Mekanisme autentikasi **[PERLU KONFIRMASI]**. |
| NFR-MNT-001 | Kemudahan pemeliharaan | Setiap API memiliki dokumentasi OpenAPI dan contoh response; diverifikasi melalui inspeksi repository. |
| NFR-MNT-002 | Versioning | Perubahan kontrak API memiliki nomor versi dan riwayat perubahan; diverifikasi melalui diff dokumen kontrak. |
| NFR-MNT-003 | Dokumentasi keputusan | Keputusan arsitektur relevan dicatat dalam Architecture Decision Record (ADR); diverifikasi dengan inspeksi direktori ADR. |
| NFR-PORT-001 | Portabilitas | Aplikasi dapat dibangun dan dijalankan pada lingkungan deployment yang disepakati menggunakan instruksi repository; diuji dengan build/deployment pada lingkungan target. |
| NFR-OBS-001 | Observability | Kegagalan/keberhasilan pengambilan dan waktu proses tercatat tanpa secret atau data pribadi; diverifikasi melalui inspeksi log dan skenario kegagalan. |

Target ketersediaan layanan dalam persentase dan masa retensi log **[PERLU KONFIRMASI PIC/Tim Teknis]**; jangan menetapkan SLA production tanpa persetujuan.

# 3.9 Supporting information

Dokumen pendukung yang harus ditautkan di repository:
- stakeholder register dan matriks pengaruh-kepentingan Kelompok 12;
- BRS Portal Transparansi Publik;
- catatan wawancara PIC Keuangan dan PIC Sekretariat yang telah disetujui untuk disimpan;
- hasil survei donatur/publik jika dilakukan;
- BPMN as-is K10 dan use case diagram;
- peta dependensi tiga kelompok hulu;
- kontrak OpenAPI dan contoh response sintetis Kelompok 1, 4, dan 10;
- kebijakan resmi Baitulmal tentang publikasi informasi, privasi, dan ambang agregasi kecil;
- contoh formulir/dokumen klien yang telah dibersihkan dari data pribadi.

**Tidak berlaku:** lampiran formulir/dokumen klien belum dapat disertakan karena belum ada contoh dokumen yang telah dibersihkan dari data pribadi dan disetujui untuk dibagikan. Jangan menambahkan dokumen asli yang mengandung data pribadi ke repository.

# 4 Verification

Setiap kebutuhan diverifikasi melalui satu atau lebih metode berikut:
- **Inspection (I):** pemeriksaan dokumen, konfigurasi, skema, tampilan, metadata, atau file;
- **Test (T):** pengujian otomatis/manual dengan data sintetis dan hasil yang terukur;
- **Demonstration (D):** demonstrasi alur fungsi kepada PIC/penguji.

Rincian penelusuran per kebutuhan terdapat pada RTM Bagian 5.2. Prinsip verifikasi:
1. seluruh pengujian integrasi memakai mock API atau data sintetis sampai perjanjian yang dipersyaratkan ditandatangani;
2. setiap acceptance criteria FR diuji dengan skenario normal, alternatif, dan kegagalan yang relevan;
3. uji privasi mencakup payload API, snapshot, log, halaman publik, dan PDF;
4. uji konsistensi memeriksa sumber, periode, timestamp, dan nilai yang ditampilkan tanpa perhitungan ulang;
5. uji ketersediaan mematikan salah satu/seluruh mock API dan memastikan snapshot valid terakhir tetap tersedia;
6. uji arsip PDF membandingkan hash file sebelum dan sesudah penerbitan periode baru;
7. kebutuhan dengan target **[PERLU KONFIRMASI]** belum dapat dinyatakan lulus sampai target disepakati dan dimasukkan ke test plan.

# 5 Appendices

## 5.1 Daftar istilah, akronim, dan singkatan

| Istilah | Arti |
|---|---|
| Baitulmal | Lembaga pengelola dana zakat, infak, sedekah, dan wakaf dalam konteks proyek ini |
| K10 | Modul Pelaporan Publik dan Transparansi Dana |
| K12 / Kelompok 12 | Tim mahasiswa pengembang Portal Transparansi Publik |
| PIC | Person in Charge / penanggung jawab |
| API | Application Programming Interface |
| OpenAPI | Spesifikasi kontrak antarmuka API |
| Snapshot | Salinan ringkasan data pada waktu pengambilan tertentu |
| Peruntukan | Kategori/alokasi dana yang digunakan dalam pengelompokan informasi |
| Asnaf | Golongan penerima zakat sesuai ketentuan yang berlaku |
| PDF | Portable Document Format |
| BPMN | Business Process Model and Notation |
| RTM | Requirements Traceability Matrix |
| FR | Functional Requirement |
| NFR | Non-Functional Requirement |
| UAT | User Acceptance Test |
| MoSCoW | Must Have, Should Have, Could Have, Won’t Have |
| Cut-off | Batas waktu/periode data yang digunakan dalam suatu laporan |
| Data sintetis | Data buatan untuk pengembangan/pengujian yang tidak merepresentasikan individu nyata |

## 5.2 Requirements Traceability Matrix (RTM) — arah kebutuhan ke proses dan verifikasi

**Catatan BPMN:** ID `BPMN-K10-*` di bawah adalah ID elemen logis yang diusulkan untuk konsistensi RTM. Setelah BPMN as-is/to-be final dibuat, ID tersebut harus diganti atau dipetakan satu per satu ke `bpmn:id` aktual. Jangan mengklaim keterlacakan ke diagram final sebelum pemetaan ini dilakukan.

| Requirement ID | Ringkasan kebutuhan | ID elemen BPMN (usulan) | Metode verifikasi | Artefak/bukti |
|---|---|---|---|---|
| FR-001 | Terima rekap penghimpunan Kelompok 1 | BPMN-K10-T01, BPMN-K10-D01 | T, I | Uji kontrak API; contoh response; log penerimaan |
| FR-002 | Terima posisi/penggunaan Kelompok 4 | BPMN-K10-T02, BPMN-K10-D02 | T, I | Uji kontrak API; contoh response; log penerimaan |
| FR-003 | Terima agregat penerima manfaat Kelompok 10 | BPMN-K10-T03, BPMN-K10-D03 | T, I | Uji kontrak API; inspeksi field terlarang |
| FR-004 | Simpan snapshot dengan metadata | BPMN-K10-T04, BPMN-K10-D04 | T, I | Uji persistensi; inspeksi metadata |
| FR-005 | Pemeriksaan dan persetujuan Sekretariat | BPMN-K10-T05, BPMN-K10-G01, BPMN-K10-E01 | T, D | Uji role; demo persetujuan/penolakan; audit trail |
| FR-006 | Tampilkan penghimpunan | BPMN-K10-T06, BPMN-K10-E02 | T, D | Uji nilai sama dengan sumber; screenshot UAT |
| FR-007 | Tampilkan posisi/penggunaan | BPMN-K10-T07, BPMN-K10-E02 | T, D | Uji nilai dan periode; screenshot UAT |
| FR-008 | Tampilkan agregat penerima manfaat aman | BPMN-K10-T08, BPMN-K10-G02, BPMN-K10-E02 | T, I | Uji ambang agregasi; inspeksi tampilan |
| FR-009 | Tampilkan timestamp pembaruan | BPMN-K10-T09, BPMN-K10-E02 | T, I | Uji timestamp sumber/snapshot |
| FR-010 | Sajikan snapshot terakhir saat API gagal | BPMN-K10-T10, BPMN-K10-G03, BPMN-K10-E02 | T, D | Simulasi API down; bukti snapshot tetap terbaca |
| FR-011 | Buat dan arsipkan PDF immutable | BPMN-K10-T11, BPMN-K10-E03 | T, I | PDF; metadata; perbandingan hash |
| FR-012 | Temukan dan unduh PDF | BPMN-K10-T12, BPMN-K10-E04 | T, D | Uji unduh; bukti file sama dengan arsip |
| NFR-USA-001 | Navigasi ringkasan ≤2 interaksi | BPMN-K10-E02 | T, D | Catatan uji usability |
| NFR-USA-002 | Label angka/periode jelas | BPMN-K10-E02 | I, D | Checklist inspeksi UI/UAT |
| NFR-USA-003 | Timestamp terlihat pada komponen angka | BPMN-K10-E02 | I, T | Screenshot dan uji tampilan |
| NFR-USA-004 | Akses unduh PDF ≤3 interaksi | BPMN-K10-E03, BPMN-K10-E04 | T, D | Catatan uji tugas |
| NFR-USA-005 | Istilah domain dijelaskan | BPMN-K10-E02, BPMN-K10-E04 | I | Checklist istilah UI |
| NFR-PER-001 | Halaman tidak memanggil API hulu | BPMN-K10-T13, BPMN-K10-E02 | T | Log/mock server |
| NFR-PER-002 | Volume batch API terukur | BPMN-K10-T01, BPMN-K10-T02, BPMN-K10-T03 | T | Hasil uji beban data sintetis |
| NFR-PER-003 | p95 halaman sesuai target sementara | BPMN-K10-E02 | T | Laporan uji beban |
| NFR-PER-004 | Timeout/retry API terukur | BPMN-K10-T01, BPMN-K10-T02, BPMN-K10-T03 | T | Hasil simulasi timeout |
| NFR-PER-005 | Waktu pembuatan PDF terukur | BPMN-K10-T11 | T | Log durasi pembuatan PDF |
| NFR-PER-006 | Siklus pengambilan tiga sumber terukur | BPMN-K10-T01, BPMN-K10-T02, BPMN-K10-T03, BPMN-K10-T04 | T | Log waktu satu siklus |
| NFR-REL-001 | Kegagalan API tidak menghapus snapshot | BPMN-K10-T10 | T | Uji kegagalan dan perbandingan data |
| NFR-AVL-001 | Portal tetap menampilkan snapshot saat API down | BPMN-K10-T10, BPMN-K10-E02 | T, D | Uji API down |
| NFR-AVL-002 | Integritas snapshot terjaga | BPMN-K10-T04, BPMN-K10-T10 | T | Hash/isi snapshot |
| NFR-AVL-003 | PDF arsip tidak berubah | BPMN-K10-T11, BPMN-K10-E03 | T, I | Hash file PDF |
| NFR-SEC-001 | Tidak menyimpan data pribadi | BPMN-K10-T01, BPMN-K10-T02, BPMN-K10-T03, BPMN-K10-T08 | T, I | Inspeksi payload, DB, log, PDF |
| NFR-SEC-002 | Hanya peran berwenang menyetujui | BPMN-K10-T05, BPMN-K10-G01 | T | Uji otorisasi |
| NFR-MNT-001 | OpenAPI tersedia | BPMN-K10-T01, BPMN-K10-T02, BPMN-K10-T03 | I | File OpenAPI |
| NFR-MNT-002 | Versi kontrak dapat dilacak | BPMN-K10-T01, BPMN-K10-T02, BPMN-K10-T03 | I | Riwayat versi/diff |
| NFR-MNT-003 | ADR tersedia | BPMN-K10-T04, BPMN-K10-T11 | I | Direktori ADR |
| NFR-PORT-001 | Build/deployment dapat diulang | BPMN-K10-E02, BPMN-K10-E03 | T, I | Log build/deployment |
| NFR-OBS-001 | Log operasional tanpa secret/PII | BPMN-K10-T01, BPMN-K10-T10, BPMN-K10-T11 | T, I | Inspeksi log dan uji kegagalan |

## 5.3 RTM arah balik — elemen BPMN ke kebutuhan

Tabel ini menyediakan penelusuran balik: setiap elemen proses yang diusulkan menunjukkan kebutuhan yang terkait. Elemen yang belum memiliki kebutuhan sistem eksplisit ditandai untuk review.

| ID elemen BPMN (usulan) | Nama elemen/proses | Requirement ID terkait |
|---|---|---|
| BPMN-K10-T01 | Ambil rekap penghimpunan Kelompok 1 | FR-001, NFR-PER-002, NFR-PER-004, NFR-MNT-001, NFR-MNT-002, NFR-SEC-001, NFR-OBS-001 |
| BPMN-K10-T02 | Ambil posisi/penggunaan dana Kelompok 4 | FR-002, NFR-PER-002, NFR-PER-004, NFR-MNT-001, NFR-MNT-002, NFR-SEC-001, NFR-OBS-001 |
| BPMN-K10-T03 | Ambil agregat penerima manfaat Kelompok 10 | FR-003, NFR-PER-002, NFR-PER-004, NFR-MNT-001, NFR-MNT-002, NFR-SEC-001, NFR-OBS-001 |
| BPMN-K10-T04 | Validasi dan simpan snapshot | FR-004, NFR-AVL-002, NFR-MNT-003 |
| BPMN-K10-T05 | Pemeriksaan/persetujuan snapshot | FR-005, NFR-SEC-002 |
| BPMN-K10-G01 | Keputusan disetujui? | FR-005, NFR-SEC-002 |
| BPMN-K10-T06 | Siapkan ringkasan penghimpunan | FR-006 |
| BPMN-K10-T07 | Siapkan posisi/penggunaan dana | FR-007 |
| BPMN-K10-T08 | Terapkan aturan agregasi kecil | FR-008, NFR-SEC-001 |
| BPMN-K10-T09 | Ambil/siapkan timestamp publikasi | FR-009 |
| BPMN-K10-T10 | Tangani kegagalan API dan gunakan snapshot terakhir | FR-010, NFR-REL-001, NFR-AVL-001, NFR-AVL-002 |
| BPMN-K10-G02 | Agregat memenuhi ambang publikasi? | FR-008 |
| BPMN-K10-G03 | Snapshot valid tersedia? | FR-010, NFR-AVL-001 |
| BPMN-K10-T11 | Buat dan arsipkan PDF | FR-011, NFR-PER-005, NFR-AVL-003 |
| BPMN-K10-T12 | Sajikan daftar/unduh PDF | FR-012 |
| BPMN-K10-T13 | Render halaman dari snapshot lokal | NFR-PER-001 |
| BPMN-K10-E01 | Snapshot disetujui / keputusan tercatat | FR-005 |
| BPMN-K10-E02 | Halaman transparansi ditampilkan | FR-006, FR-007, FR-008, FR-009, FR-010, NFR-USA-001, NFR-USA-002, NFR-USA-003, NFR-PER-001, NFR-PER-003, NFR-AVL-001 |
| BPMN-K10-E03 | Laporan PDF diterbitkan/diarsipkan | FR-011, NFR-USA-004, NFR-AVL-003 |
| BPMN-K10-E04 | Laporan PDF diunduh | FR-012, NFR-USA-004, NFR-USA-005 |

## 5.4 Kandidat change request

| ID | Kandidat perubahan | Alasan belum menjadi kebutuhan baseline |
|---|---|---|
| CR-CAND-001 | Menambahkan dashboard internal pimpinan/pengawas | Berada di luar lingkup K10 dan dikerjakan kelompok Laporan Penghimpunan dan Tutup Periode |
| CR-CAND-002 | Menambahkan pencatatan jurnal akuntansi | Dilakukan oleh Balaka |
| CR-CAND-003 | Menyimpan identitas donatur atau penerima manfaat | Bertentangan dengan batasan K10 untuk tidak menyimpan data pribadi |
| CR-CAND-004 | Menghitung ulang atau merekonsiliasi nilai dari subsistem hulu | K10 harus menggunakan angka ringkasan sumber tanpa menghitung ulang |
| CR-CAND-005 | Menambahkan dimensi publikasi baru (misalnya rincian program/wilayah tambahan) | Memerlukan validasi kebijakan privasi dan persetujuan PIC serta kontrak data hulu |
| CR-CAND-006 | Mengubah frekuensi pengambilan/publikasi setelah baseline | Memerlukan analisis dampak API, konsistensi periode, dan persetujuan change control |

## 5.5 Riwayat perubahan

| Versi | Tanggal | Perubahan | Status |
|---|---|---|---|
| 0.1 | 29 November 2026 | Draf awal SRS berdasarkan workbook Bab 7.1 dan BRS Kelompok 12; target teknis yang belum disepakati ditandai asumsi | Draft — belum sign-off |

## 5.6 Persetujuan

| Peran | Nama | Tanda tangan | Tanggal |
|---|---|---|---|
| PIC Keuangan Baitulmal Tazkia | [Perlu Konfirmasi PIC] |  |  |
| PIC Sekretariat Baitulmal Tazkia | [Perlu Konfirmasi PIC] |  |  |
| Koordinator Kelompok 12 | [Isi nama] |  |  |
| Dosen/penguji (jika dipersyaratkan) | [Isi nama] |  |  |

---

**Akhir dokumen — SRS v0.1 Draft.** SRS baru menjadi baseline setelah review dosen, walkthrough dengan PIC, revisi, dan sign-off. Perubahan setelah sign-off harus melalui change control dan memperbarui SRS, RTM, BPMN, kontrak API, serta test case yang terdampak.
