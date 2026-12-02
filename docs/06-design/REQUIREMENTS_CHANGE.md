# Requirements Change - Phase 4 Revision 2

Keputusan pengguna 1 Desember 2026: Hybrid A dan B, palet mengikuti konsep, tujuan semua (magang/kerja/lomba), tipografi dan garis geometris, dark/light. Dokumen ini menjadi amandemen visual dan navigasi terhadap baseline Phase 1–3. Backend, database 18 tabel, endpoint, hak akses dan kebutuhan CRUD tetap sama.

| Perubahan | Baseline | Revisi |
|---|---|---|
| Visual | Modern Futuristic + Bento | Editorial Engineering, ivory/charcoal/olive |
| Sitemap publik FR-17 | Halaman terpisah | Single page + detail studi kasus; anchor untuk section |
| Light mode | v1.1 | v1.0 |
| Audience | Recruiter/developer/publik | Tambah dosen/juri; fokus 30–60 detik |
| Featured | Grid | 3–5 mini case study dengan masalah/peran/stack/hasil/link |
| Skills | Kategori | Kategori tanpa skor/persentase |
| Content | Demo | [ISI] pada prototype; hanya data benar di production |
| Quality | Responsive dan SEO | Target Lighthouse 90+, WebP, lazy-load selain LCP, keyboard, alt text, reduced motion |

Acceptance tambahan: toggle light/dark berlaku untuk public dan admin; mobile nav dapat digunakan; section anchor navigable; perubahan bahasa mempertahankan section; publik tidak melihat draft; layout tidak overflow pada 390/768/1440; placeholder tidak dipublikasikan pada production. Rancangan SEO URL, sitemap, OG, prerender, favicon dan canonical hreflang harus diuji Phase 8–9. Tidak ada perubahan kontrak API atau skema database saat ini. Baseline Phase 1–3 dipertahankan untuk jejak keputusan; apabila bertentangan, amandemen ini berlaku untuk desain dan scope visual.
