# Phase 3 - System & Database Design

Personal Portfolio & CMS | Hugo Henock Morales Simorangkir | 1 Desember 2026

Dokumen rancangan teknis berdasarkan PRD_Revisi.md. Salin folder docs ke E:\PROJECT\personal-portfolio\docs (pertahankan struktur). Tidak ada kode aplikasi, migration lengkap, atau hasil pengujian production pada paket ini.

| File | Isi |
|---|---|
| docs/02-requirements/USE_CASE.md | Use case dan traceability FR |
| docs/03-architecture/ARCHITECTURE.md | Arsitektur, auth, security, media, cold start dan deployment gates |
| docs/04-database/ERD.md | Mermaid ERD 18 tabel |
| docs/04-database/DATABASE_DESIGN.md | Data dictionary, constraint, index dan normalisasi |
| docs/05-api/API_SPECIFICATION.md | Kontrak REST API, payload, response, error dan test |

## Keputusan desain yang diusulkan
- Tambah media_assets (17 menjadi 18 tabel bisnis) untuk metadata file, referensi dan lifecycle. Tabel internal framework tidak dihitung.
- English default, pasangan kolom *_id/*_en, route publik /en dan /id (usulan SEO; sitemap PRD merupakan route logis), slug stabil, satu admin, satu CV aktif/bahasa, batas upload/pesan mengikuti usulan PRD.
- Sanctum same-origin proxy + database session/cache; perlu POC pada hosting gratis. Tidak menyimpan access token di localStorage.
- Public fallback terbatas pada shell dan snapshot profil/skill non-sensitif; tidak menyimpan proyek/CV yang bisa ditarik publikasinya, draft/pesan atau signed URLs. FR-19 perlu review terutama first visit dan cold start. Refresh otomatis pada load/reconnect; tidak perlu deploy manual.
- Cloudinary private/authenticated delivery dan PDF download perlu diuji. Belum ada bukti seluruh limit dan layanan cocok; target biaya Rp0 bukan jaminan.
- API path dan DTO, constraint dan index merupakan rancangan; belum dijalankan pada PostgreSQL. Diagram Mermaid dapat dilihat di GitHub atau preview Mermaid.

## Gate menuju Phase 4
Phase 3 rancangan selesai untuk review. Phase 4 UI/UX Design (design system, wireframe public/admin desktop/mobile, prototype Figma, states, bilingual). Coding setelah desain; POC auth, storage, SEO dan deployment saat initialization. Jangan menganggap blueprint/PRD telah diubah otomatis; perubahan usulan di atas perlu diselaraskan ketika disetujui.
