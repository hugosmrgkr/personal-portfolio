# Project Blueprint - Personal Portfolio & CMS

> **Amandemen Phase 4 Revisi 2:** desain Hybrid Editorial Engineering, single-page dan dark/light mengikuti [REQUIREMENTS_CHANGE.md](../06-design/REQUIREMENTS_CHANGE.md). Bagian baseline di bawah tetap dipertahankan sebagai riwayat.

| Atribut | Nilai |
|---|---|
| Project Owner | Hugo Henock Morales Simorangkir |
| Branding | Nama pribadi; Software Engineer |
| Bahasa | Indonesia dan Inggris |
| Design concept | Modern Futuristic + Bento Grid |
| Target release | v1.0.0 |
| Target hosting | Rp0/bulan dalam batas free tier |
| Repository | personal-portfolio |

Dokumen ini merupakan ringkasan Blueprint Phase 1 yang diselaraskan dengan identitas pemilik dan PRD revisi. Rancangan teknis terperinci mengikuti dokumen Phase 3.

## Tujuan
Membangun personal branding profesional untuk recruiter, menunjukkan kemampuan Software Engineering melalui studi kasus proyek yang nyata, dan memperbarui konten tanpa mengedit source code atau melakukan deployment manual. AI, ML, dan data science dapat menjadi kemampuan pendukung apabila relevan dengan pengalaman pemilik yang dapat diverifikasi.

## Scope
Visitor melihat profil, pendidikan, skill, proyek, pengalaman, sertifikasi, prestasi, CV dan mengirim pesan. Admin tunggal login dan mengelola konten, kategori, teknologi, media, CV, pesan, dan pengaturan. Proyek dapat disimpan sebagai draft dan dipublikasikan. Tidak ada registrasi publik.

## Arsitektur dan teknologi
Monorepo dengan frontend React + TypeScript + Vite, Tailwind CSS, shadcn/ui, Motion, React Router, Axios, TanStack Query, react-i18next; backend Laravel + PHP, Eloquent, Sanctum, REST API; PostgreSQL. Testing Pest, Vitest, Playwright dan Postman. GitHub Flow, Docker dan GitHub Actions. Vercel untuk frontend, Render untuk backend, Neon untuk database, Cloudinary untuk media. HTTPS wajib. Rancangan same-origin proxy perlu POC.

## Identitas visual (usulan)
Dark mode utama, English default, Bento Grid, animasi halus, navigasi sticky. Warna Midnight Technology: #080B12, #111827, #1E293B, #38BDF8, #818CF8, #F8FAFC, #94A3B8. Font Space Grotesk, Inter, JetBrains Mono. Validasi kontras, responsivitas dan aksesibilitas pada Phase 4. Nama pribadi sebagai identitas utama, bukan brand fiktif.

## Rilis
- v1.0.0: CMS, portofolio publik, bilingual, autentikasi, CRUD, media, CV, kontak, SEO dasar, testing, deployment.
- v1.1.0: Blog, light mode, integrasi GitHub dan peningkatan SEO/animasi.
- v1.2.0: Visitor analytics, activity logs.
- v2.0.0: AI assistant dan semantic search jika biaya memungkinkan.

## Data dan keamanan
Blueprint awal mengusulkan 17 tabel MVP. Phase 3 mengusulkan tambahan media_assets menjadi 18 tabel bisnis; tabel internal Laravel tidak dihitung. Gunakan data dictionary dan ERD Phase 3 untuk detail. Secret tidak disimpan di repository. Server memeriksa semua otorisasi admin. Draft dan media privat tidak boleh bocor ke publik.

## Rencana pengembangan
10 fase; estimasi awal delapan minggu, fleksibel. Lihat ROADMAP.md. Rilis hanya setelah seluruh acceptance criteria PRD dan deployment gate terpenuhi. Fase 1–3 selesai pada tingkat rancangan, belum implementasi. Keputusan teknis usulan dapat ditinjau ulang sebelum coding.
