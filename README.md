# Personal Portfolio & CMS

**Project Owner:** Hugo Henock Morales Simorangkir  
**Personal Branding:** Software Engineer  
**Target release:** v1.0.0  
**Current stage:** Phase 4 - UI/UX Design (revisi 2 tersedia untuk review)

Website portofolio bilingual dengan CMS untuk mengelola konten secara dinamis. React + TypeScript sebagai frontend, Laravel sebagai REST API, dan PostgreSQL sebagai database. Desain Hybrid Editorial Minimalist + Engineering Journal (single-page, light/dark).

## Status repository

Ini adalah kerangka repository untuk fase perencanaan, bukan aplikasi siap jalan. Folder frontend dan backend berisi placeholder `.gitkeep`; framework, dependensi, migration, pengujian, dan konfigurasi deployment aktif akan dibuat setelah Phase 4 (UI/UX) pada Phase 5. Tidak ada data profil, password, API key, atau hasil proyek fiktif.

## Tech stack

| Layer | Rencana |
|---|---|
| Frontend | React, TypeScript, Vite, Tailwind CSS, shadcn/ui, Motion, React Router, Axios, TanStack Query, react-i18next |
| Backend | Laravel, PHP, Sanctum, Eloquent, REST API |
| Database | PostgreSQL |
| Testing | Pest, Vitest, Playwright, Postman |
| DevOps | Git, GitHub, Docker, GitHub Actions |
| Hosting | Vercel, Render, Neon, Cloudinary (target free tier) |

## Dokumentasi

- [Project Blueprint](docs/01-planning/PROJECT_BLUEPRINT.md)
- [Product Requirements Document](docs/02-requirements/PRD.md)
- [Use Case](docs/02-requirements/USE_CASE.md)
- [Architecture & Security](docs/03-architecture/ARCHITECTURE.md)
- [Phase 3 Notes](docs/03-architecture/PHASE_3_NOTES.md)
- [ERD](docs/04-database/ERD.md)
- [Database Design](docs/04-database/DATABASE_DESIGN.md)
- [API Specification](docs/05-api/API_SPECIFICATION.md)
- [Phase 4 UI/UX Design](docs/06-design/README.md)
- [Roadmap](ROADMAP.md)
- [Development setup plan](docs/00-guide/SETUP.md)

## Cara menggunakan (Windows)

1. Ekstrak ZIP ke `E:\PROJECT` (hasilnya `E:\PROJECT\personal-portfolio`).
2. Buka PowerShell:
   ```powershell
   cd E:\PROJECT\personal-portfolio
   code .
   ```
3. Baca dokumen Phase 1–4 dan buka `docs/06-design/prototype/index.html` untuk review. Tidak perlu menjalankan npm atau Composer sekarang.
4. Jika ingin membuat repository Git lokal sekarang:
   ```powershell
   git init -b main
   git add .
   git commit -m "docs: initialize portfolio project blueprint and system design"
   ```
   Konfigurasi identitas Git jika belum ada. Buat repository GitHub kosong saat siap mengunggah; jangan commit `.env` asli.

## Keputusan yang belum diuji

Sanctum same-origin proxy, Cloudinary private/PDF delivery, SEO SPA, cold start Render, batas free tier, dan migration database perlu divalidasi. Biaya Rp0 adalah target, bukan jaminan. Desain arah visual telah disetujui; prototype revisi tersedia untuk review. Lisensi belum dipilih oleh pemilik proyek.
