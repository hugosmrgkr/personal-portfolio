# Setup Plan - Windows

Phase 5 baru dimulai setelah UI/UX diselesaikan. Folder frontend dan backend berisi placeholder, bukan framework yang sudah terpasang.

## Prasyarat yang akan diperiksa
Git, Node.js dan npm yang kompatibel dengan Vite, PHP dan ekstensi yang kompatibel dengan Laravel (termasuk pdo_pgsql), Composer, PostgreSQL, VS Code. Docker Desktop opsional untuk development; container backend diperlukan untuk rencana Render. Versi dependency dan runtime akan dipilih sesuai kompatibilitas dan dukungan saat Phase 5.

## Inisialisasi nantinya
Gunakan staging folder kosong atau pindahkan folder placeholder frontend/backend sementara sebelum menjalankan generator. Jangan menjalankan generator langsung ke folder berisi file tanpa memahami perilakunya. Setelah generate, gabungkan folder tambahan dari kerangka tanpa menimpa file hasil framework. Gunakan satu Git repository di root, tanpa nested `.git`.

Contoh perintah untuk Phase 5 (bukan dijalankan sekarang), dari root yang telah menyiapkan direktori target kosong:

```powershell
npm create vite@latest frontend -- --template react-ts
composer create-project laravel/laravel backend
```

Pin versi yang kompatibel, simpan lockfile, dan instal package pendukung hanya sesuai kebutuhan. Buat `.env` lokal dari contoh framework, set APP_KEY, sambungkan PostgreSQL, lalu buat migration berdasarkan data dictionary. Jangan menyimpan kredensial di Git.

## Rencana endpoint dan hosting
- Browser menggunakan `/api/v1` dan `/sanctum/csrf-cookie` melalui origin frontend sendiri.
- Vite local proxy dan Vercel production rewrite dibuat saat Phase 5, API route lebih dahulu daripada SPA fallback.
- Laravel berjalan pada backend terpisah; PostgreSQL hanya diakses backend.
- Dockerfile, Compose, CI workflow dan Render/Vercel config ditambahkan setelah versi runtime dipilih. Tidak ada konfigurasi aktif palsu dalam kerangka ini.
- Uji database session, CSRF, login/logout, media privat, PDF, cold start dan SEO sebelum melanjutkan fitur produksi.
