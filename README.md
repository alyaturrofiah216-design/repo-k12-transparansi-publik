# Portal Transparansi Publik — Modul K10

**Kelompok 12 | STMIK Tazkia | Baitulmal Tazkia**

Repository `repo-k12-transparansi-publik` berisi dokumentasi analisis, kebutuhan, alur pengguna, rancangan antarmuka, dan bahan walkthrough untuk **Modul K10 — Pelaporan Publik dan Transparansi Dana**.

## Tentang proyek

Modul K10 bertujuan menyajikan informasi transparansi dana kepada publik dalam bentuk **data ringkasan** yang bersumber dari subsistem terkait. Informasi yang direncanakan mencakup ringkasan penerimaan donasi, posisi dan penggunaan dana/kepatuhan syariah, agregat penerima manfaat, periode data, serta timestamp pembaruan. Portal juga direncanakan menyediakan akses ke laporan publik PDF dan arsip laporan.

### Batasan lingkup dan status

- K10 berfokus pada penyajian ringkasan publik; bukan sistem penerimaan donasi, akuntansi/jurnal, atau verifikasi kelayakan individu.
- Portal tidak menyimpan atau menampilkan identitas pribadi donatur maupun penerima manfaat, kredensial, token, atau informasi sensitif.
- K10 menggunakan data ringkasan dari sistem hulu melalui antarmuka yang disepakati; K10 tidak menghitung ulang angka sumber atau mengakses basis data internal kelompok lain secara langsung.
- Data berjumlah sangat kecil perlu disamarkan atau tidak ditampilkan sesuai kebijakan agregasi yang nantinya disetujui.
- Dokumen dan rancangan dalam repository ini berstatus **draft**. Asumsi awal, kontrak integrasi, aturan publikasi, dan keputusan yang belum divalidasi harus ditandai **[ASUMSI AWAL - PERLU KONFIRMASI]**.
- Belum ada bagian yang dianggap sebagai baseline final sebelum walkthrough dan sign-off dari pihak berwenang.

> **Keamanan data:** selama perjanjian pemrosesan data dan komitmen kerahasiaan belum disepakati, gunakan data sintetis/contoh. Jangan melakukan commit terhadap data pribadi, data operasional asli, dump database, password, API key, token, secret, atau kredensial lainnya.

## Tim dan pembagian peran

| Peran | Anggota | Fokus tanggung jawab |
|---|---|---|
| BA (Business Analyst) | Alyatur Rofiah | Analisis kebutuhan, dokumentasi kebutuhan bisnis/fungsional, dan penelusuran kebutuhan. |
| TW (Technical Writer) | Karin | Penyusunan dan perapian dokumentasi proyek serta konsistensi struktur dokumen. |
| Dev (Developer) | Abrar | Rancangan dan implementasi teknis sesuai kebutuhan serta dokumentasi teknis terkait. |

Pembagian fokus di atas merupakan pembagian kerja tim; koordinasi dan review silang tetap dilakukan bersama.

## Struktur repository

| Lokasi | Isi / kegunaan |
|---|---|
| `BRS/` | Dokumen *Business Requirements Specification* (BRS) dan bahan kebutuhan bisnis. |
| `Artefak Minggu 1/` | Artefak awal proyek, seperti stakeholder register, RACI, project charter, dan bahan persiapan wawancara. |
| `docs/srs.md` | *Software Requirements Specification* (SRS) Modul K10. |
| `docs/fr.md` | Rincian *Functional Requirements* (FR), user story, aturan/validasi, dan acceptance criteria. |
| `docs/userflow.md` | Diagram dan uraian alur pengguna publik serta alur internal/PIC menggunakan Mermaid. |
| `docs/mockups/` | Rancangan/wireframe antarmuka portal dan bahan review tampilan. |
| `docs/walkthrough/wt-k12-template.md` | Template pencatatan walkthrough, temuan, keputusan, tindak lanjut, dan status sign-off. |

> Nama folder ditampilkan sebagai struktur yang dituju. Jika lokasi atau nama aktual berbeda di repository, perbarui tabel ini agar sesuai dengan struktur GitHub yang berlaku.

## Pedoman kontribusi

1. **Gunakan identitas Git masing-masing.** Pastikan `user.name` dan `user.email` Git sesuai dengan anggota yang melakukan commit.
2. **Buat perubahan terfokus.** Satu commit sebaiknya mewakili satu perubahan logis, bukan mencampur banyak pekerjaan yang tidak berkaitan.
3. **Gunakan pesan commit yang jelas**, misalnya:
   - `docs: tambah user flow Modul K10`
   - `docs: perbarui acceptance criteria FR-005`
   - `fix: rapikan tautan dokumen README`
4. **Review sebelum merge/push ke branch utama.** Periksa ejaan, tautan relatif, konsistensi ID FR, diagram Mermaid, dan kesesuaian perubahan dengan ruang lingkup K10.
5. **Sertakan bukti review/keputusan.** Catat masukan walkthrough, keputusan (diterima, ditolak beserta alasan, atau ditunda), PIC penanggung jawab, dan target tindak lanjut pada dokumen yang sesuai.
6. **Jaga konsistensi dokumen.** Jika kebutuhan berubah, periksa dampaknya pada BRS, SRS, FR, user flow, mockup, dan RTM; jangan memperbarui satu dokumen saja bila perubahan memengaruhi artefak lain.
7. **Jangan menandai baseline sebelum sign-off.** Perubahan setelah sign-off harus melalui change request tertulis, analisis dampak, dan persetujuan pemilik baseline.
8. **Jangan commit rahasia atau data sensitif.** `.gitignore` membantu mencegah file tertentu masuk ke commit berikutnya, tetapi tidak menghapus rahasia yang sudah ter-commit. Jika rahasia terlanjur terunggah, segera cabut/rotasi kredensial dan tangani riwayat repository.

## Status dokumentasi

Seluruh artefak yang belum mendapat persetujuan formal harus diperlakukan sebagai bahan review, bukan keputusan final. Gunakan penanda **[ASUMSI AWAL - PERLU KONFIRMASI]** pada informasi yang menunggu validasi PIC Keuangan, PIC Sekretariat, pemilik API kelompok hulu, atau dosen/penguji.

---

**Kelompok 12 — Portal Transparansi Publik, Modul K10**  
*Baitulmal Tazkia | STMIK Tazkia*
