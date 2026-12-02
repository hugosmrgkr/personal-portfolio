# Product Requirements Document (PRD)

> **Amandemen Phase 4 Revisi 2:** desain Hybrid Editorial Engineering, single-page dan dark/light mengikuti [REQUIREMENTS_CHANGE.md](../06-design/REQUIREMENTS_CHANGE.md). Bagian baseline di bawah tetap dipertahankan sebagai riwayat.

## Personal Portfolio & Content Management System

| Atribut | Keterangan |
|---|---|
| Pemilik | Hugo Henock Morales Simorangkir |
| Versi dokumen | 1.0 |
| Versi produk | v1.0.0 |
| Tanggal | 1 Desember 2026 |
| Status | Rancangan untuk peninjauan |
| Branding | Nama pribadi; Software Engineer |
| Bahasa | Indonesia dan Inggris |
| Desain | Modern Futuristic + Bento Grid |
| Target biaya | Rp0/bulan dalam batas paket gratis |

## 1. Ringkasan dan tujuan

Website portofolio pribadi responsive dengan CMS untuk mengelola konten melalui CRUD tanpa perubahan source code atau deployment manual. Target pengunjung adalah recruiter, HRD, developer dan masyarakat umum. Tujuan: personal branding Software Engineer, dokumentasi proyek dan kontribusi yang dapat diverifikasi, akses CV, kontak, dan pembuktian kemampuan full-stack. Proyek AI, ML, data science dan analytics menjadi kemampuan pendukung. Tidak boleh mengklaim hasil atau prestasi yang belum dicapai.

| Masalah | Solusi |
|---|---|
| Informasi tersebar | Website terpusat |
| Konten statis sulit diperbarui | CMS dan REST API |
| Kontribusi teknis kurang jelas | Studi kasus proyek |
| Hambatan bahasa | Konten Indonesia dan Inggris |
| Biaya operasional | Layanan gratis dengan pengendalian kuota |

## 2. Aktor dan akses

- Visitor: membaca konten publik, mencari dan memfilter proyek, mengganti bahasa, mengunduh CV dan mengirim pesan; tidak perlu akun.
- Administrator: satu akun yang dibuat secara aman, login/logout, mengelola konten, media, CV, pesan dan pengaturan, serta melihat draft. Tidak ada registrasi publik.
- Semua operasi perubahan data dan pembacaan konten privat harus diperiksa di server; proteksi route React saja tidak cukup.

## 3. Ruang lingkup rilis

| Versi | Ruang lingkup |
|---|---|
| v1.0.0 | Public website, dashboard, autentikasi, CRUD utama, kategori dan teknologi, bilingual, draft/publish proyek, media, CV, kontak, pengujian, deployment |
| v1.1.0 | Blog, light mode, integrasi GitHub, peningkatan SEO dan animasi |
| v1.2.0 | Visitor analytics, activity logs dan dashboard lanjutan |
| v2.0.0 | AI assistant dan semantic search jika biaya memungkinkan |

Di luar MVP: akun pengunjung, pembayaran, multi-admin, komentar publik, chat real-time, aplikasi mobile native, chatbot, analitik perilaku pengunjung. SEO dasar tetap termasuk MVP.

## 4. Sitemap

| Public route | Fungsi |
|---|---|
| `/` | Hero, ringkasan profil, featured projects, CTA |
| `/about` | Profil dan pendidikan |
| `/projects` | Daftar, pencarian dan filter proyek |
| `/projects/:slug` | Studi kasus proyek |
| `/skills` | Kemampuan per kategori |
| `/experience` | Riwayat pengalaman |
| `/achievements` | Prestasi dan sertifikasi |
| `/resume` | CV aktif |
| `/contact` | Kontak dan formulir |
| `*` | Halaman 404 |

Admin routes yang diusulkan: `/admin/login`, `/admin`, `/admin/profile`, `/admin/educations`, `/admin/projects`, `/admin/project-categories`, `/admin/technologies`, `/admin/skills`, `/admin/skill-categories`, `/admin/experiences`, `/admin/achievements`, `/admin/certifications`, `/admin/resumes`, `/admin/social-links`, `/admin/messages`, `/admin/settings`. Nama route final ditetapkan saat desain teknis. Bahasa publik diusulkan memakai preferensi tersimpan; strategi URL per bahasa dan metadata akan ditetapkan saat desain SEO.

## 5. Functional requirements dan acceptance criteria

Semua FR di bawah termasuk MVP. P0 = inti sistem, P1 = wajib sebelum rilis namun dapat dikerjakan setelah inti.

| ID | Requirement | Prioritas | Acceptance criteria |
|---|---|---|---|
| FR-01 | Autentikasi admin | P0 | Kredensial valid membuka dashboard; invalid ditolak; logout mengakhiri sesi; akses privat tanpa sesi ditolak; login dibatasi lajunya |
| FR-02 | Dashboard | P1 | Menampilkan jumlah data nyata dan pesan belum dibaca; bukan visitor analytics |
| FR-03 | Profil | P0 | Admin melihat dan memperbarui profil; perubahan valid terlihat publik |
| FR-04 | Pendidikan | P1 | Admin CRUD; pengunjung melihat riwayat yang tersedia |
| FR-05 | Proyek | P0 | CRUD, slug unik, deskripsi dua bahasa, kategori, teknologi, status pengerjaan, draft/publish, featured, tautan opsional; draft tidak bisa diakses publik termasuk melalui slug |
| FR-06 | Kategori dan teknologi proyek | P0 | CRUD; relasi banyak-ke-banyak proyek-teknologi valid; data yang dirujuk tidak dihapus tanpa penanganan relasi |
| FR-07 | Skills dan kategori | P1 | CRUD dan pengelompokan; tidak ada persentase kemampuan palsu |
| FR-08 | Pengalaman | P1 | CRUD; tanggal akhir tidak mendahului tanggal mulai; pengalaman berjalan dapat tanpa tanggal akhir |
| FR-09 | Prestasi dan sertifikasi | P1 | CRUD; bukti/tautan verifikasi opsional; hanya pencapaian yang benar |
| FR-10 | Media | P0 | Upload melalui backend; file invalid ditolak; media dapat ditampilkan; penghapusan media yang dirujuk dikendalikan |
| FR-11 | CV | P1 | Upload, pilih CV aktif, unduh publik; CV lama tidak ditawarkan publik; hanya satu CV aktif per bahasa, fallback bila versi bahasa lain belum tersedia |
| FR-12 | Social links dan settings | P1 | Kelola tautan valid, urutan tampil, judul website dan pengaturan publik yang relevan |
| FR-13 | Contact form | P1 | Nama, email dan pesan valid tersimpan; respons sukses hanya setelah penyimpanan; input invalid ditolak; rate limit berjalan |
| FR-14 | Inbox | P1 | Admin membaca, menandai sudah/belum dibaca, menghapus dengan konfirmasi; isi tidak dapat diakses publik |
| FR-15 | Pencarian dan filter proyek | P1 | Pencarian judul/deskripsi serta filter kategori dan teknologi hanya mengembalikan proyek published; empty state tersedia |
| FR-16 | Bilingual | P0 | Switch EN/ID mengubah UI dan konten, preferensi bertahan saat reload, fallback jelas; draft proyek belum lengkap dapat disimpan |
| FR-17 | Public website | P0 | Semua route inti dapat diakses, navigasi bekerja, draft tidak bocor, loading/empty/error/404 tersedia |
| FR-18 | SEO dasar | P1 | Title dan description bermakna, metadata berbagi, sitemap publik dan robots policy; admin tidak diindeks; metode implementasi SPA diuji |
| FR-19 | Ketahanan akses publik | P1 | Konten publik memiliki snapshot/cache terakhir yang hanya memuat data publik, tanpa pesan atau draft; kegagalan API tidak menyebabkan halaman kosong; pemulihan menampilkan konten baru |

## 6. User stories

| ID | Sebagai | Saya ingin | Sehingga |
|---|---|---|---|
| US-01 | Recruiter | Melihat ringkasan profil dan featured projects | Dapat menilai relevansi kandidat |
| US-02 | Technical recruiter | Melihat studi kasus, peran, arsitektur dan repository | Dapat menilai kontribusi nyata |
| US-03 | Visitor | Memfilter proyek berdasarkan kategori/teknologi | Dapat menemukan proyek relevan |
| US-04 | Recruiter | Mengunduh CV | Dapat menyimpan profil kandidat |
| US-05 | Visitor | Mengganti bahasa | Dapat memahami konten |
| US-06 | Visitor | Mengirim pesan | Dapat menghubungi pemilik |
| US-07 | Admin | Login secara aman | Hanya saya dapat mengelola data |
| US-08 | Admin | Membuat draft proyek dan mempublikasikan setelah lengkap | Konten belum siap tidak terlihat |
| US-09 | Admin | Mengubah atau menghapus konten | Portofolio tetap mutakhir |
| US-10 | Admin | Mengelola CV dan media | Dokumen dan gambar tetap relevan |
| US-11 | Admin | Membaca pesan masuk | Dapat menindaklanjuti peluang |
| US-12 | Visitor | Melihat konten meski backend sedang tidak siap | Portofolio tetap berguna |

## 7. Data dan aturan bisnis

### 7.1. Proyek

Field bisnis: judul, ringkasan, masalah, solusi, kontribusi, teknologi, kategori, tanggal, status pengerjaan, status publikasi, thumbnail, galeri, GitHub URL, demo URL, hasil dan featured. Teks naratif tersedia ID/EN. URL dan nama teknologi dapat digunakan bersama. GitHub/demo opsional bila privat atau belum tersedia. Status pengerjaan (planned, in_progress, completed, archived) terpisah dari status publikasi (draft, published). Slug unik. Published membutuhkan judul dan ringkasan kedua bahasa serta kategori; draft boleh belum lengkap. Featured hanya tampil untuk proyek published. Hapus memerlukan konfirmasi; relasi ditangani secara aman. Status dan pencapaian tidak boleh direkayasa.

### 7.2. Profil, pendidikan, pengalaman, skill, prestasi, sertifikasi

Satu profil aktif. Data tanggal valid dan urutan tampil dapat dikelola bila relevan. Skill dikelompokkan berdasarkan bidang. Sertifikasi dan prestasi menyimpan penyelenggara/penerbit, tanggal dan bukti opsional. Konten CRUD selain proyek dapat ditampilkan segera setelah disimpan; mekanisme hide/show dapat dipertimbangkan pada desain, tidak wajib ada workflow draft untuk semua tabel.

### 7.3. CV dan media

Usulan batas upload: gambar JPEG/PNG/WebP maksimum 5 MB dan CV PDF maksimum 10 MB; validasi MIME dan ukuran di server, nama file aman, upload admin saja. Batas final menyesuaikan platform. File disimpan di storage eksternal, DB menyimpan referensi dan metadata. Maksimum satu CV aktif per bahasa; CV aktif harus tersedia untuk unduh. Jangan publikasikan data pribadi yang tidak diperlukan (NIM, alamat detail, nomor identitas).

### 7.4. Kontak

Nama 2-100 karakter, email valid maksimal 254 karakter, subjek opsional maksimal 150 karakter, pesan 10-2000 karakter (usulan). Status unread/read. Tidak ada pengiriman email otomatis wajib pada MVP. Pesan tidak ditampilkan ke publik, tidak dicatat utuh dalam log, dan dapat dihapus admin. Form menyampaikan tujuan penggunaan data.

### 7.5. Bilingual

English default, Indonesia alternatif (usulan dari blueprint). UI statis melalui react-i18next; teks dinamis dari DB; konten yang belum diterjemahkan memakai fallback yang jelas jika diizinkan. Publikasi proyek tetap memerlukan judul/ringkasan dua bahasa. Hindari API penerjemah berbayar. Desain kolom atau translation table ditetapkan di Phase 3.

## 8. Matriks CRUD

C = Create, R = Read, U = Update, D = Delete. Semua operasi di bawah adalah admin kecuali pembuatan pesan oleh visitor.

| Modul | C | R | U | D |
|---|:---:|:---:|:---:|:---:|
| Profil singleton | - | Ya | Ya | - |
| Pendidikan | Ya | Ya | Ya | Ya |
| Proyek | Ya | Ya | Ya | Ya |
| Gambar proyek | Ya | Ya | Ya | Ya |
| Kategori proyek | Ya | Ya | Ya | Ya |
| Teknologi | Ya | Ya | Ya | Ya |
| Skills / kategori | Ya | Ya | Ya | Ya |
| Pengalaman | Ya | Ya | Ya | Ya |
| Prestasi / sertifikasi | Ya | Ya | Ya | Ya |
| Social links | Ya | Ya | Ya | Ya |
| CV | Ya | Ya | Ya | Ya |
| Messages | Visitor | Ya | Status | Ya |
| Site settings | - | Ya | Ya | - |

## 9. Non-functional requirements

| ID | Aspek | Target dan verifikasi |
|---|---|---|
| NFR-01 | Responsiveness | Tidak ada horizontal overflow yang tidak perlu pada viewport 360, 768, 1280 px |
| NFR-02 | Performa | Target Lighthouse mobile performance >= 85 pada build production dengan konten representatif; dokumentasikan kondisi uji; cold start diukur terpisah |
| NFR-03 | Security | HTTPS, hashing password, server-side auth, CSRF sesuai metode auth, validasi request, rate limit, secret di environment, debug off |
| NFR-04 | Data integrity | PK/FK, unique constraint, transaksi untuk perubahan lintas tabel, validasi server |
| NFR-05 | Accessibility | Target WCAG 2.2 AA untuk alur inti, keyboard, label, fokus, alt text, contrast, reduced motion; audit manual dan otomatis |
| NFR-06 | Maintainability | Modul terpisah, migration, README, .env.example tanpa secret, lint dan tests |
| NFR-07 | Reliability | Error terkontrol, retry untuk read bila cocok, tidak menampilkan sukses saat gagal, fallback publik |
| NFR-08 | Compatibility | Uji browser modern Chrome, Edge, Firefox; Safari bila tersedia; catat keterbatasan |
| NFR-09 | Privacy | Pesan privat, minimalkan data, tidak ada analytics tracking MVP, hindari membocorkan PII di log |
| NFR-10 | Cost | Target Rp0/bulan dalam kuota; periksa syarat sebelum deployment; tidak aktifkan layanan berbayar tanpa keputusan pemilik |
| NFR-11 | Backup | Usulan backup mingguan dan sebelum migrasi besar, uji restore setidaknya sekali sebelum rilis, simpan salinan aman |
| NFR-12 | Quality | Semua test wajib lulus, tidak ada defect kritis/tinggi yang diketahui sebelum rilis |

## 10. Alur inti

1. Visitor: buka home -> lihat proyek -> filter -> detail -> CV atau kontak -> konfirmasi bila pesan tersimpan.
2. Admin: login -> dashboard -> pilih modul -> create/edit -> validasi -> simpan -> publish jika proyek siap -> periksa tampilan publik.
3. Media: pilih file -> server validasi -> upload ke storage -> simpan referensi DB -> tampilkan; jika gagal berikan error dan tangani file yatim.
4. Kontak: isi form -> validasi server + rate limit -> simpan -> feedback sukses -> admin baca dan tandai status.

## 11. Batasan teknis dan deployment

- Frontend React + TypeScript + Vite, Tailwind, shadcn/ui, Motion, React Router, TanStack Query, Axios, react-i18next.
- Backend Laravel/PHP, REST API, Eloquent, Sanctum; PostgreSQL.
- Monorepo `frontend/`, `backend/`, `docs/`, `infrastructure/`; GitHub Flow, CI/CD, Docker untuk backend deployment.
- Hosting rencana: Vercel, Render, Neon, Cloudinary dan GitHub; target gratis, belum diverifikasi ulang saat dokumen dibuat.
- Same-origin API proxy untuk Sanctum cookie merupakan opsi desain, perlu proof-of-concept CSRF, cookie, session persistence, HTTPS dan authorization. CORS saja tidak menyelesaikan autentikasi lintas domain. Session tidak bergantung filesystem ephemeral; database session dapat dipertimbangkan.
- Snapshot publik harus punya strategi refresh/invalidation otomatis agar pembaruan konten tidak membutuhkan deploy manual; jangan cache response admin atau CSRF/session. Mekanisme diputuskan pada desain teknis; ukur cold start dan batas proxy.
- Media eksternal termasuk CV harus diuji dukungan delivery PDF dan akses publik; jika paket tidak memenuhi, evaluasi alternatif gratis.

## 12. Risiko dan mitigasi

| Risiko | Mitigasi |
|---|---|
| Cold start dan timeout | Snapshot/cache publik, loading state, ukur dan uji |
| Perubahan free tier | Cek limit dan pricing saat deploy, hindari billing tanpa persetujuan |
| Cookie auth lintas domain | Uji same-origin proxy, CSRF, session persistence lebih awal |
| File hilang pada redeploy | Media storage eksternal |
| Konten bilingual belum lengkap | Validasi publikasi dan fallback |
| Scope terlalu besar | P0 dahulu, P1 sebelum release; backlog v1.1+ |
| Kebocoran draft/pesan/secret | Policy server, test negatif, redaksi log, environment secrets |
| Spam kontak | Rate limit, validasi, honeypot bila dibutuhkan |

## 13. Release acceptance / Definition of Done

- [ ] Public routes inti, navigasi, pencarian/filter, detail, CV, kontak berfungsi.
- [ ] Admin login/logout dan CRUD seluruh modul MVP berfungsi; akses tanpa otorisasi ditolak.
- [ ] Draft tidak dapat diakses public API maupun route detail.
- [ ] Data bilingual dan preferensi bahasa berfungsi.
- [ ] Media dan CV dapat diakses setelah restart/redeploy.
- [ ] Error, loading, empty state dan 404 tersedia; fallback publik teruji.
- [ ] Test backend (Pest), frontend (Vitest) dan alur E2E (Playwright) lulus; API diuji; audit aksesibilitas dan performa tercatat.
- [ ] Database migration dan restore diuji, CI lulus, secret tidak masuk repository.
- [ ] Deployment cloud berhasil, HTTPS, auth production dan kuota tervalidasi.
- [ ] README, dokumentasi API, database dan deployment lengkap; tidak ada defect kritis/tinggi yang diketahui.

## 14. Keputusan dan open items

Telah disepakati: React, Laravel, PostgreSQL; CRUD CMS; nama pribadi; Software Engineer; bilingual; Modern Futuristic + Bento Grid; target hosting gratis. Usulan yang belum disetujui secara eksplisit: English default, detail batas input/upload, target performa, backup mingguan, satu CV per bahasa, satu akun admin, status proyek, batas MVP, proxy auth dan mekanisme snapshot. Belum dilakukan implementasi, pengujian, atau verifikasi ulang paket hosting. ERD, atribut/constraint fisik, endpoint lengkap, desain UI dan konfigurasi deployment merupakan pekerjaan Phase 3 dan tahap berikutnya.

## 15. Tahap berikutnya

Phase 3: System & Database Design. Buat use case diagram dan specification, ERD, normalisasi, data dictionary, arsitektur teknis dan API specification. Gunakan ID FR/US/NFR sebagai traceability untuk desain dan test.
