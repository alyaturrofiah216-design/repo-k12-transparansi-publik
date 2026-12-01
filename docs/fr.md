# Functional Requirements (FR)
## Portal Transparansi Publik — Modul K10 Pelaporan Publik dan Transparansi Dana

| Metadata | Keterangan |
|---|---|
| Organisasi | Baitulmal Tazkia |
| Tim | Kelompok 12 — BA, TW, Dev (3 orang) |
| Dokumen sumber | `docs/srs.md` — SRS v0.1 Draft |
| Bagian sumber | 1.8 Apportioning of Requirements dan 3.2 Functions (FR-001 s.d. FR-012) |
| Status | Ekstraksi FR; draft, belum sign-off |
| Lokasi repository | `docs/fr.md` |

> Dokumen ini memisahkan kebutuhan fungsional dari SRS, bukan menetapkan baseline baru. Prioritas dan aturan yang belum disepakati tetap merupakan usulan. Jika terdapat perbedaan, rekonsiliasikan dengan `docs/srs.md` dan keputusan walkthrough yang disetujui.

## 1. Tujuan dan batas lingkup

Dokumen ini memuat seluruh 12 Functional Requirements (FR), termasuk ID, nama kebutuhan, deskripsi/User Story, aturan/validasi, Acceptance Criteria, prioritas, serta catatan asumsi/konfirmasi.

Modul K10 hanya menerima ringkasan melalui API Kelompok 1 (Penerimaan Donasi), Kelompok 4 (Kepatuhan Syariah dan Pemisahan Dana), dan Kelompok 10 (Verifikasi Kelayakan Penerima Manfaat); memvalidasi struktur dan metadata; menyimpan snapshot tanpa menghitung ulang angka sumber; menyediakan pemeriksaan/persetujuan; menyajikan ringkasan publik dan timestamp; mempertahankan snapshot valid terakhir; serta membuat dan mengarsipkan laporan PDF.

**Batasan wajib:** K10 tidak melakukan pencatatan/penerimaan transaksi donasi, jurnal/akuntansi, hitung ulang atau rekonsiliasi angka hulu, verifikasi kelayakan individu, penyimpanan identitas donatur/penerima manfaat, atau penyajian data mentah/rincian sensitif.

## 2. Ringkasan daftar FR dan prioritas

Prioritas awal menggunakan MoSCoW. Seluruh prioritas merupakan usulan Kelompok 12 dan belum menjadi baseline sampai disetujui PIC.

| ID | Nama kebutuhan fungsional | Prioritas |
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

## 3. Rincian Functional Requirements

### FR-001 — Terima rekap penghimpunan dari Kelompok 1

| Atribut | Spesifikasi |
|---|---|
| ID / Nama | FR-001 — Terima rekap penghimpunan dari Kelompok 1 |
| Deskripsi / User Story | Sebagai proses integrasi K10, saya ingin menerima rekap penghimpunan per peruntukan dari API Kelompok 1 agar portal menggunakan angka resmi dari pemilik data. |
| Prioritas | Must Have |
| Aturan / validasi | Response sesuai kontrak OpenAPI; catat sumber, versi kontrak, periode, dan timestamp. Tolak response untuk penyimpanan jika memuat identitas donatur/atribut pribadi yang tidak diizinkan dan catat kegagalan validasi. Jika endpoint timeout, catat kegagalan dan jangan hapus snapshot sebelumnya. |
| Acceptance Criteria | **AC-001.1** Given endpoint Kelompok 1 mengembalikan response sesuai kontrak OpenAPI, When proses pengambilan dijalankan, Then K10 menerima dan mencatat response beserta sumber, versi kontrak, periode, dan timestamp. **AC-001.2** Given response memuat identitas donatur atau atribut pribadi yang tidak diizinkan, When validasi dilakukan, Then response ditolak untuk penyimpanan dan kejadian dicatat sebagai kegagalan validasi. **AC-001.3** Given endpoint tidak merespons dalam batas timeout yang disepakati, When request berakhir, Then K10 mencatat kegagalan dan tidak menghapus snapshot sebelumnya. |
| Catatan asumsi/konfirmasi | Skema, nama field, kode peruntukan, format periode/timestamp, versi kontrak, dan batas timeout harus disepakati dengan pemilik API. Batas timeout final **[ASUMSI AWAL - PERLU KONFIRMASI PEMILIK API]**. |

### FR-002 — Terima posisi dan penggunaan dana dari Kelompok 4

| Atribut | Spesifikasi |
|---|---|
| ID / Nama | FR-002 — Terima posisi dan penggunaan dana dari Kelompok 4 |
| Deskripsi / User Story | Sebagai proses integrasi K10, saya ingin menerima posisi dan penggunaan dana per peruntukan dari API Kelompok 4 agar portal menampilkan ringkasan dari sumber yang berwenang. |
| Prioritas | Must Have |
| Aturan / validasi | Response harus sesuai kontrak dan field wajib posisi serta penggunaan harus tersedia. Jika salah satu field wajib tidak ada, batch tidak valid dan tidak menggantikan snapshot valid terakhir. Data jurnal/transaksi individual di luar kontrak tidak disimpan; kegagalan dicatat. |
| Acceptance Criteria | **AC-002.1** Given response sesuai kontrak, When data diterima, Then K10 menyimpan ringkasan posisi dan penggunaan beserta periode dan timestamp sumber. **AC-002.2** Given salah satu field wajib posisi atau penggunaan tidak tersedia, When validasi dijalankan, Then batch ditandai tidak valid dan tidak menggantikan snapshot valid terakhir. **AC-002.3** Given response berisi data jurnal/transaksi individual yang tidak termasuk kontrak, When validasi dilakukan, Then data tersebut tidak disimpan dan kegagalan dicatat. |
| Catatan asumsi/konfirmasi | Definisi posisi/penggunaan, field wajib, satuan, kode peruntukan, dan aturan periode perlu dikonfirmasi dengan Kelompok 4/PIC Keuangan. |

### FR-003 — Terima rekap penerima manfaat layak dari Kelompok 10

| Atribut | Spesifikasi |
|---|---|
| ID / Nama | FR-003 — Terima rekap penerima manfaat layak dari Kelompok 10 |
| Deskripsi / User Story | Sebagai proses integrasi K10, saya ingin menerima jumlah penerima manfaat layak dalam bentuk agregat dari API Kelompok 10 agar portal tidak memproses identitas individu. |
| Prioritas | Must Have |
| Aturan / validasi | Hanya agregat sesuai kontrak yang diterima; simpan per dimensi yang disetujui, periode, kode wilayah, dan timestamp. Nama, NIK, alamat rinci, kontak, atau ID perseorangan menyebabkan batch ditolak dan dicatat sebagai pelanggaran kontrak. Kode wilayah yang tidak mengikuti kode administrasi yang disepakati ditandai tidak valid dan tidak diterbitkan. |
| Acceptance Criteria | **AC-003.1** Given response hanya memuat agregat sesuai kontrak, When data diterima, Then K10 menyimpan agregat per dimensi yang disetujui, periode, kode wilayah, dan timestamp. **AC-003.2** Given response memuat nama, NIK, alamat rinci, kontak, atau ID perseorangan, When validasi dilakukan, Then batch ditolak untuk penyimpanan dan dicatat sebagai pelanggaran kontrak. **AC-003.3** Given kode wilayah tidak mengikuti kode administrasi yang disepakati, When validasi dilakukan, Then record ditandai tidak valid dan tidak diterbitkan. |
| Catatan asumsi/konfirmasi | Dimensi agregasi (misalnya asnaf/wilayah), kode wilayah, dan level rincian yang boleh diterima harus disepakati dengan Kelompok 10 dan PIC. Jangan menerima data individu. |

### FR-004 — Simpan snapshot data berkala

| Atribut | Spesifikasi |
|---|---|
| ID / Nama | FR-004 — Simpan snapshot data berkala |
| Deskripsi / User Story | Sebagai operator K10, saya ingin menyimpan snapshot data dari setiap sumber beserta waktu pengambilannya agar halaman publik tidak bergantung pada ketersediaan API saat dibuka. |
| Prioritas | Must Have |
| Aturan / validasi | Hanya batch lolos validasi yang disimpan sebagai snapshot valid. Metadata: payload ringkasan, sumber, periode data, timestamp sumber, timestamp pengambilan, dan versi kontrak. Snapshot periode sama yang baru menjadi versi baru atau mengikuti kebijakan versioning yang disetujui. Histori tidak dihapus tanpa aturan retensi yang disetujui. Jika penyimpanan gagal, snapshot valid sebelumnya tetap dapat dibaca. |
| Acceptance Criteria | **AC-004.1** Given batch dari sumber lolos validasi, When proses snapshot selesai, Then sistem menyimpan payload ringkasan, sumber, periode data, timestamp sumber, timestamp pengambilan, dan versi kontrak. **AC-004.2** Given snapshot untuk periode yang sama sudah tersimpan, When batch baru diterima, Then sistem membuat versi snapshot baru atau mengikuti kebijakan versioning yang disetujui dan tidak menghapus histori tanpa aturan retensi yang disetujui. **AC-004.3** Given proses penyimpanan gagal, When transaksi berakhir, Then snapshot valid sebelumnya tetap dapat dibaca. |
| Catatan asumsi/konfirmasi | Frekuensi pengambilan, strategi versioning, kebijakan retensi, dan definisi status snapshot **[ASUMSI AWAL - PERLU KONFIRMASI PIC/Tim Teknis]**. K10 menyimpan snapshot ringkasan, bukan transaksi mentah. |

### FR-005 — Periksa dan setujui snapshot sebelum publikasi

| Atribut | Spesifikasi |
|---|---|
| ID / Nama | FR-005 — Periksa dan setujui snapshot sebelum publikasi |
| Deskripsi / User Story | Sebagai PIC Sekretariat, saya ingin memeriksa dan menyetujui snapshot agar hanya informasi yang telah diperiksa yang tampil sebagai informasi publik. |
| Prioritas | Must Have |
| Aturan / validasi | Snapshot baru berstatus menunggu pemeriksaan dan menampilkan sumber, periode, timestamp. Snapshot belum disetujui tidak boleh tampil sebagai angka publik final. Persetujuan mengubah status menjadi disetujui dan mencatat waktu keputusan. Penolakan mencegah publikasi dan mencatat alasan. Aktor tanpa kewenangan tidak dapat menyetujui/menolak. |
| Acceptance Criteria | **AC-005.1** Given snapshot baru tersimpan dan menunggu pemeriksaan, When PIC Sekretariat membuka daftar pemeriksaan, Then snapshot ditampilkan bersama sumber, periode, dan timestamp. **AC-005.2** Given snapshot belum disetujui, When pengunjung publik membuka portal, Then snapshot tidak ditampilkan sebagai angka publik yang telah disetujui. **AC-005.3** Given PIC Sekretariat menyetujui snapshot, When keputusan disimpan, Then status berubah menjadi disetujui dan waktu keputusan tercatat. **AC-005.4** Given PIC Sekretariat menolak snapshot, When keputusan disimpan, Then snapshot tidak dipublikasikan dan alasan penolakan tercatat. **AC-005.5** Given aktor tidak memiliki peran persetujuan, When aktor mencoba menyetujui/menolak, Then sistem menolak tindakan tersebut. |
| Catatan asumsi/konfirmasi | Mekanisme autentikasi, pemetaan role, delegasi persetujuan, dan apakah persetujuan terpisah per sumber/periode **[ASUMSI AWAL - PERLU KONFIRMASI PIC Sekretariat]**. |

### FR-006 — Tampilkan penghimpunan per peruntukan

| Atribut | Spesifikasi |
|---|---|
| ID / Nama | FR-006 — Tampilkan penghimpunan per peruntukan |
| Deskripsi / User Story | Sebagai pengunjung portal, saya ingin melihat ringkasan penghimpunan per peruntukan agar dapat memahami dana yang dihimpun. |
| Prioritas | Must Have |
| Aturan / validasi | Jika snapshot penghimpunan disetujui, tampilkan angka sesuai nilai sumber tanpa menghitung ulang. Jika tidak ada snapshot disetujui, tampilkan status data belum tersedia dan jangan tampilkan angka yang belum disetujui. Setiap angka disertai label peruntukan dan periode data. |
| Acceptance Criteria | **AC-006.1** Given terdapat snapshot penghimpunan berstatus disetujui, When pengunjung membuka halaman transparansi, Then sistem menampilkan angka sesuai nilai sumber tanpa menghitung ulang. **AC-006.2** Given tidak ada snapshot penghimpunan disetujui, When halaman dibuka, Then sistem menampilkan status data belum tersedia dan tidak menampilkan angka yang belum disetujui. **AC-006.3** Given beberapa peruntukan tersedia, When ringkasan ditampilkan, Then setiap angka ditampilkan bersama label peruntukan dan periode data. |
| Catatan asumsi/konfirmasi | Bentuk visual, urutan peruntukan, dan label publik mengikuti istilah yang disetujui PIC. Tidak ada fitur input atau koreksi transaksi. |

### FR-007 — Tampilkan posisi dan penggunaan dana per peruntukan

| Atribut | Spesifikasi |
|---|---|
| ID / Nama | FR-007 — Tampilkan posisi dan penggunaan dana per peruntukan |
| Deskripsi / User Story | Sebagai pengunjung portal, saya ingin melihat posisi dan penggunaan dana per peruntukan agar dapat memahami ringkasan pengelolaan dana. |
| Prioritas | Must Have |
| Aturan / validasi | Tampilkan nilai posisi dan penggunaan sesuai response sumber. Data yang belum disetujui tidak boleh tampil sebagai informasi final. Jika periode posisi dan penggunaan berbeda, tampilkan periode masing-masing dan jangan menyatakannya sebagai satu periode yang sama. |
| Acceptance Criteria | **AC-007.1** Given snapshot posisi/penggunaan disetujui, When halaman dibuka, Then sistem menampilkan nilai posisi dan penggunaan sesuai response sumber. **AC-007.2** Given data posisi atau penggunaan belum disetujui, When halaman dibuka, Then data tersebut tidak ditampilkan sebagai informasi final. **AC-007.3** Given nilai posisi dan penggunaan memiliki periode berbeda, When halaman menampilkan kedua nilai, Then sistem menampilkan periode masing-masing dan tidak menyatakan keduanya sebagai satu periode yang sama. |
| Catatan asumsi/konfirmasi | Definisi/label posisi dan penggunaan, periode cut-off, serta cara menyajikan pemisahan dana/kepatuhan syariah **[ASUMSI AWAL - PERLU KONFIRMASI PIC Keuangan]**. K10 tidak menghitung saldo/posisi baru dari transaksi. |

### FR-008 — Tampilkan agregat penerima manfaat dengan perlindungan jumlah kecil

| Atribut | Spesifikasi |
|---|---|
| ID / Nama | FR-008 — Tampilkan agregat penerima manfaat dengan perlindungan jumlah kecil |
| Deskripsi / User Story | Sebagai pengunjung portal, saya ingin melihat rekap penerima manfaat dalam bentuk agregat agar transparansi tidak mengungkap identitas individu. |
| Prioritas | Must Have |
| Aturan / validasi | Tampilkan hanya agregat disetujui yang memenuhi ambang publikasi, menurut dimensi asnaf/wilayah yang disetujui. Agregat di bawah ambang disembunyikan/digabung sesuai aturan PIC. Jika ambang numerik belum ditetapkan, tahan publikasi agregat rinci. Data sumber yang mengandung identitas individu tidak diteruskan ke keluaran publik. |
| Acceptance Criteria | **AC-008.1** Given agregat disetujui dan memenuhi ambang publikasi, When halaman ditampilkan, Then agregat ditampilkan menurut dimensi asnaf/wilayah yang disetujui. **AC-008.2** Given agregat di bawah ambang PIC, When sistem menyiapkan keluaran publik, Then agregat disembunyikan atau digabung sesuai aturan. **AC-008.3** Given ambang numerik belum ditetapkan, When data penerima manfaat disiapkan untuk publikasi, Then publikasi agregat rinci ditahan sampai aturan disetujui. **AC-008.4** Given data sumber mengandung identitas individu, When validasi berjalan, Then data tidak diteruskan ke keluaran publik. |
| Catatan asumsi/konfirmasi | Ambang minimum, suppression sekunder, dimensi asnaf/wilayah, dan metode penggabungan **[ASUMSI AWAL - PERLU KONFIRMASI PIC Sekretariat]**. Sampai ambang disetujui, jangan tampilkan rincian agregat kecil. |

### FR-009 — Tampilkan waktu pembaruan informasi

| Atribut | Spesifikasi |
|---|---|
| ID / Nama | FR-009 — Tampilkan waktu pembaruan informasi |
| Deskripsi / User Story | Sebagai pengunjung portal, saya ingin mengetahui kapan angka terakhir diambil agar dapat menilai kebaruan informasi. |
| Prioritas | Must Have |
| Aturan / validasi | Setiap angka menampilkan timestamp pengambilan snapshot sumber angka tersebut. Jika timestamp sumber berbeda dari timestamp pengambilan, kedua waktu dibedakan atau label waktu dijelaskan eksplisit. Jika snapshot lama digunakan karena API gagal, timestamp snapshot lama tetap ditampilkan dan tidak diganti waktu akses halaman. |
| Acceptance Criteria | **AC-009.1** Given angka ditampilkan, When halaman dirender, Then sistem menampilkan timestamp pengambilan snapshot sumber angka. **AC-009.2** Given timestamp sumber berbeda dari timestamp pengambilan, When informasi ditampilkan, Then kedua waktu dibedakan atau label waktu dijelaskan eksplisit. **AC-009.3** Given data berasal dari snapshot lama karena API gagal, When angka ditampilkan, Then timestamp snapshot lama tetap ditampilkan dan tidak diganti waktu akses halaman. |
| Catatan asumsi/konfirmasi | Format tanggal/jam, zona waktu, label “diperbarui pada” versus “diambil pada”, serta kebutuhan menampilkan kedua timestamp **[ASUMSI AWAL - PERLU KONFIRMASI PIC]**. |

### FR-010 — Sajikan snapshot valid terakhir ketika API hulu tidak tersedia

| Atribut | Spesifikasi |
|---|---|
| ID / Nama | FR-010 — Sajikan snapshot valid terakhir ketika API hulu tidak tersedia |
| Deskripsi / User Story | Sebagai pengunjung portal, saya ingin tetap melihat snapshot terakhir yang valid ketika API hulu tidak tersedia agar halaman tidak menjadi kosong hanya karena gangguan sumber. |
| Prioritas | Must Have |
| Aturan / validasi | Jika snapshot valid dan disetujui tersedia, portal tetap menampilkannya beserta timestamp pengambilan saat API gagal. Jika belum pernah ada snapshot valid dan API gagal, tampilkan status data belum tersedia dan jangan membuat angka pengganti. Kegagalan pengambilan baru tidak mengubah snapshot terakhir. |
| Acceptance Criteria | **AC-010.1** Given snapshot valid dan disetujui tersedia, When API hulu gagal diakses, Then portal tetap menampilkan snapshot tersebut beserta timestamp pengambilannya. **AC-010.2** Given tidak pernah ada snapshot valid dan API hulu gagal, When halaman dibuka, Then portal menampilkan status data belum tersedia dan tidak membuat angka pengganti. **AC-010.3** Given pengambilan data baru gagal, When proses gagal berakhir, Then snapshot terakhir tidak berubah. |
| Catatan asumsi/konfirmasi | Label publik saat snapshot lama digunakan, indikator kesegaran, dan kebijakan maksimum umur snapshot **[ASUMSI AWAL - PERLU KONFIRMASI PIC/Tim Teknis]**. Snapshot yang ditampilkan harus tetap valid dan disetujui. |

### FR-011 — Buat dan arsipkan laporan PDF berkala

| Atribut | Spesifikasi |
|---|---|
| ID / Nama | FR-011 — Buat dan arsipkan laporan PDF berkala |
| Deskripsi / User Story | Sebagai PIC Sekretariat, saya ingin menerbitkan laporan PDF dari data yang telah disetujui agar publik dapat mengunduh laporan periode tertentu. |
| Prioritas | Must Have |
| Aturan / validasi | PDF dibuat dari data periode yang telah disetujui dan memuat periode laporan serta tanggal penyusunan. PDF periode sebelumnya tetap tersedia dan byte file lama tidak berubah saat periode baru diterbitkan. Jika pembuatan gagal, laporan tidak ditandai terbit dan tautan unduh tidak aktif. File yang diambil dari arsip harus sama dengan file yang diterbitkan. |
| Acceptance Criteria | **AC-011.1** Given data periode disetujui, When proses penerbitan dijalankan, Then sistem menghasilkan PDF yang memuat periode laporan dan tanggal penyusunan. **AC-011.2** Given PDF periode sebelumnya telah diterbitkan, When PDF periode baru diterbitkan, Then file periode sebelumnya tetap tersedia dan byte file lama tidak berubah. **AC-011.3** Given proses pembuatan PDF gagal, When proses berakhir, Then sistem tidak menandai laporan sebagai terbit dan tidak membuat tautan unduh aktif. **AC-011.4** Given laporan PDF diterbitkan, When arsip dibuka kembali, Then file yang diunduh sama dengan file yang diterbitkan. |
| Catatan asumsi/konfirmasi | Frekuensi/periode penerbitan, template PDF, metadata versi, retensi arsip, dan proses koreksi/penarikan **[ASUMSI AWAL - PERLU KONFIRMASI PIC Sekretariat]**. PDF terbit tidak boleh ditimpa. |

### FR-012 — Temukan dan unduh laporan PDF

| Atribut | Spesifikasi |
|---|---|
| ID / Nama | FR-012 — Temukan dan unduh laporan PDF |
| Deskripsi / User Story | Sebagai pengunjung portal, saya ingin menemukan dan mengunduh laporan PDF yang telah diterbitkan agar dapat membaca laporan periode sebelumnya. |
| Prioritas | Must Have |
| Aturan / validasi | Daftar laporan menampilkan periode dan tanggal penerbitan setiap PDF. Unduhan mengembalikan file arsip sesuai laporan terpilih. Laporan belum diterbitkan atau ditarik sesuai prosedur resmi tidak menyediakan tautan unduhan aktif. |
| Acceptance Criteria | **AC-012.1** Given satu atau lebih PDF telah diterbitkan, When pengunjung membuka daftar laporan, Then daftar menampilkan periode dan tanggal penerbitan setiap PDF. **AC-012.2** Given pengunjung memilih satu laporan, When tautan unduh diaktifkan, Then browser menerima file PDF arsip yang sesuai laporan terpilih. **AC-012.3** Given laporan belum diterbitkan atau ditarik sesuai prosedur resmi, When pengunjung meminta file, Then sistem tidak menyediakan tautan unduhan aktif. |
| Catatan asumsi/konfirmasi | Pencarian/filter arsip, pagination, metadata versi publik, viewer pratinjau, dan prosedur penarikan **[ASUMSI AWAL - PERLU KONFIRMASI PIC Sekretariat]**. |

## 4. Aturan lintas-FR dan batasan keamanan

| Area | Aturan wajib |
|---|---|
| Integrasi hulu | Hanya melalui kontrak API berversi Kelompok 1, 4, dan 10. K10 tidak mengakses database hulu secara langsung. |
| Snapshot | Simpan ringkasan dan metadata sumber/periode/timestamp/versi kontrak; jangan simpan transaksi mentah. |
| Persetujuan | Data belum disetujui tidak boleh tampil sebagai angka publik final. |
| Angka | Tampilkan nilai sumber; K10 tidak menghitung ulang, merekonsiliasi, atau mengoreksi angka hulu. |
| Data pribadi | Jangan menerima/menyimpan nama, NIK, alamat rinci, kontak, ID individu, atau identitas donatur/penerima manfaat. |
| Agregat kecil | Sembunyikan/gabung sesuai ambang disetujui. Jika ambang belum ditetapkan, tahan publikasi agregat rinci. |
| Timestamp | Tampilkan timestamp snapshot yang benar; jangan menggantinya dengan waktu akses halaman. |
| Gangguan API | Pertahankan dan sajikan snapshot valid terakhir yang telah disetujui; jangan membuat angka pengganti. |
| PDF | PDF dibuat dari data disetujui; arsip immutable; unduhan harus cocok dengan file terbit. |
| Data pengembangan | Gunakan data sintetis sampai perjanjian pemrosesan data dan kerahasiaan ditandatangani. |
| Rahasia | Jangan menyimpan kredensial, token, secret, data asli, atau dump database dalam repository. |

## 5. Hal yang masih perlu dikonfirmasi

| Topik | FR terkait | Pihak konfirmasi |
|---|---|---|
| Skema API, kode peruntukan, versi kontrak, format periode/timestamp, timeout | FR-001 | Kelompok 1 / pemilik API |
| Definisi posisi/penggunaan, field wajib, satuan, cut-off | FR-002, FR-007 | Kelompok 4 / PIC Keuangan |
| Dimensi agregasi, kode wilayah, kategori asnaf/wilayah | FR-003, FR-008 | Kelompok 10 / PIC Sekretariat |
| Frekuensi pengambilan, versioning snapshot, retensi | FR-004 | PIC Keuangan / Tim Teknis |
| Autentikasi, role, delegasi, kewenangan persetujuan | FR-005 | PIC Sekretariat |
| Ambang agregasi minimum dan suppression sekunder | FR-008 | PIC Sekretariat |
| Format/label timestamp dan zona waktu | FR-009 | PIC Keuangan / PIC Sekretariat |
| Umur maksimum snapshot dan label snapshot lama | FR-010 | PIC / Tim Teknis |
| Frekuensi PDF, template, versi, retensi, koreksi/penarikan | FR-011 | PIC Sekretariat |
| Filter arsip, pagination, pratinjau, metadata publik | FR-012 | PIC Sekretariat / Tim Teknis |

## 6. Potongan referensi untuk ditempelkan di `docs/srs.md`

Tambahkan potongan berikut pada bagian `# 3.2 Functions` atau tepat sebelum uraian fungsi FR:

```markdown
> **Pemisahan detail Functional Requirements:** Daftar lengkap FR-001 sampai FR-012, termasuk User Story, prioritas, aturan/validasi, dan Acceptance Criteria, dipelihara pada [`docs/fr.md`](fr.md). Bagian ini tetap menjadi bagian dari SRS induk dan harus dibaca bersama dokumen FR tersebut. Jika terjadi perubahan kebutuhan, perbarui kedua dokumen dan RTM secara konsisten.
```

## 7. Riwayat revisi

| Versi | Tanggal | Perubahan | Status |
|---|---|---|---|
| 0.1 | 01 Desember 2026 | Ekstraksi FR-001 s.d. FR-012 dari SRS v0.1 ke dokumen terpisah | Draft; belum sign-off |

---

**Akhir dokumen — `docs/fr.md`.** Tinjau bersama BA, TW, Dev, PIC Keuangan, PIC Sekretariat, dan pemilik API terkait sebelum ditetapkan sebagai baseline.
