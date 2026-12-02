# System Architecture & Security Design

Owner: Hugo Henock Morales Simorangkir | v1.0.0 | 1 Desember 2026

## Arsitektur
Decoupled client-server, modular monolith Laravel, satu monorepo. React/Vite pada Vercel, Laravel Docker pada Render, PostgreSQL Neon, Cloudinary media. Tidak ada microservices, queue worker permanen, Redis berbayar, atau AI API pada MVP.

```mermaid
flowchart TD
 V[Visitor] --> FE[React public website]
 A[Admin] --> AD[React admin dashboard]
 FE --> PR[Vercel same-origin API proxy]
 AD --> PR
 PR --> R[Laravel routes and middleware]
 R --> C[Controllers and Form Requests]
 C --> S[Services and Policies]
 S --> M[Eloquent models]
 M --> DB[(Neon PostgreSQL)]
 S --> CL[Cloudinary media]
```

| Layer | Rancangan |
|---|---|
| React | pages, features, layouts, components, api client, hooks, types, i18n; TanStack Query untuk server state, Axios untuk HTTP; admin cache terpisah dari publik |
| Laravel | routes, middleware, policies, Form Requests, controllers tipis, service untuk transaksi/publikasi/media, Eloquent, API Resources dengan allowlist |
| Database | FK, unique/check, partial unique untuk CV aktif, migration, transaksi; timestamps UTC |
| Infra | Docker PHP dengan ekstensi pdo_pgsql, HTTPS, secret env; session/cache/rate limit database, bukan filesystem ephemeral |

## Auth dan keamanan
- Browser memanggil origin Vercel sendiri: /sanctum/csrf-cookie, /api/v1/auth/*, /api/v1/admin/*. Rewrite/proxy mengarah ke Render; route API harus mendahului SPA fallback. Vite dev proxy menyamai pola ini secara lokal.
- POC wajib: Sanctum stateful domains berisi host frontend (termasuk port dev), Origin/Referer/forwarded headers tepercaya, cookie host-only (jangan Domain=onrender.com), HttpOnly untuk session, Secure di produksi, SameSite=Lax, XSRF-TOKEN readable untuk Axios, X-XSRF-TOKEN untuk mutation; withCredentials/withXSRFToken sesuai konfigurasi. Jangan mematikan CSRF atau menyimpan token/session di localStorage. Batasi trusted proxy dan origin; jangan mengandalkan CORS untuk authorization.
- Login POST memakai session guard, regenerate session, logout invalidate dan regenerate CSRF. Admin dibuat via command interaktif aman, tidak ada register publik; password hash oleh Laravel. Middleware auth:sanctum + policy admin; admin route React hanya UX.
- Auth, admin dan CSRF endpoints no-store; tidak boleh masuk CDN/service worker/public snapshot. Clear admin query cache saat logout. Login limit usulan 5/min kombinasi email/IP; kontak 5/10 menit per IP; rate limit pada cache DB; test forwarded IP. Kontak publik tidak memerlukan akun; validasi Origin untuk browser bila diterapkan, honeypot opsional; jangan log isi pesan.
- DB TLS, secret env (APP_KEY stabil, DB credentials, Cloudinary), APP_DEBUG=false; API hanya mengirim field yang diizinkan; error production generik, request ID tanpa PII; URL hanya http/https dengan HTTPS preferred; render teks biasa/Markdown tersanitasi tanpa raw HTML.
- Upload hanya admin: JPEG/PNG/WebP <=5 MB; PDF <=10 MB, validasi MIME, ukuran dan format aktual. File draft/media belum terpublikasi menggunakan authenticated/private delivery yang perlu POC dengan Cloudinary; URL signed berumur pendek hanya setelah izin server (atau proxy terotorisasi bila perlu). Simpan provider ID, bukan signed URL; jangan menganggap URL acak sebagai kontrol akses. File yang pernah publik tidak dapat dijamin ditarik dari salinan pengguna. CV lama jangan ditawarkan; tautan sementara akan kedaluwarsa. Tidak aktifkan delivery PDF publik tanpa keputusan dan pengujian. Hindari membocorkan file sensitif dalam portofolio.
- Upload: provider dahulu, DB insert setelah sukses; bila DB gagal lakukan kompensasi delete dan catat orphan tanpa secret. Delete: lock baris media, periksa semua FK, tandai pending_delete, commit; hapus provider lalu hapus row setelah sukses; bila gagal retry lewat tindakan admin/command, jangan klaim sukses. Attach menolak media pending_delete. Tidak perlu worker selalu hidup.

## Alur publik dan cold start (FR-19)
- Render free dapat sleep setelah 15 menit; filesystem ephemeral. Jangan mengandalkan disk atau ping keep-alive.
- Public shell statis (nama, layout, pesan kontak umum yang disetujui), tanpa draft/pesan. Endpoint /api/v1/public/overview mengembalikan profil publik, skill, pendidikan, social links, settings yang diizinkan. Snapshot fallback browser hanya untuk field profil/skill yang diizinkan sebagai data non-sensitif; versi schema, locale, fetchedAt, TTL usulan 24 jam, label waktu dan stale; refresh otomatis saat halaman dibuka/reconnect, replace setelah GET sukses. Tidak cache proyek, CV, pesan, draft, signed media URL dalam snapshot persisten. Public proyek/CV selalu read dari server (no-store dan tanpa persisted query); ketika API gagal tampilkan state unavailable, bukan data proyek lama yang mungkin sudah di-unpublish. User dapat retry. Setelah admin mutation invalidate queries dan refetch. Snapshot di perangkat lain berubah setelah refetch, tidak bisa dipaksa menghapus salinan offline.
- First visit tanpa snapshot: shell tetap tampil, data dinamis menunggu API; cold start tidak hilang sepenuhnya. FR-19 harus diuji/ditinjau apakah fallback parsial cukup, tanpa mengorbankan privasi draft.
- SEO dasar: usulan route /en dan /id untuk URL publik yang dapat dibagikan, / redirect ke preferensi/default EN; canonical/hreflang, title, description, OG, sitemap hanya published, robots admin disallow + noindex. React SPA tidak menjamin crawler OG/SEO; POC HTML metadata melalui prerender/edge rewrite atau mekanisme gratis lain, refresh tanpa manual deploy. Jangan klaim hasil sebelum pengujian.

## Deployment readiness gates
1. Verifikasi paket gratis dan limit pada saat deploy (Vercel, Render, Neon, Cloudinary). Jangan aktifkan billing tanpa izin.
2. Proxy login, csrf, logout, 401/403/419, cookies, restart session, private media, PDF delivery, upload limit dan timeout cold start diuji lebih awal. Jika gagal, revisi desain (misalnya frontend build disajikan Laravel same-origin) dengan persetujuan owner; jangan diam-diam mengganti stack.
3. Migration PostgreSQL staging lokal, backup pg_dump mingguan terenkripsi dan restore sebelum rilis. Backup DB tidak menyertakan media bytes: inventaris dan backup file penting secara terpisah.
4. CI lint, typecheck, Pest PostgreSQL, Vitest, Playwright; deploy main setelah checks lulus; tidak menyimpan secret dalam repo.

## Referensi teknis
- https://laravel.com/docs/sanctum (stateful SPA dan CSRF)
- https://render.com/docs/free (sleep dan disk ephemeral)
- https://cloudinary.com/documentation/paged_and_layered_media (PDF free delivery restriction)
