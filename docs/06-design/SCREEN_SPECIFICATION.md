# Screen Specification - Revisi Phase 4

## Public route
Production: `/en` dan `/id` dengan anchor `#work`, `#about`, `#skills`, `#timeline`, `#contact`. `/en/projects/:slug` dan `/id/projects/:slug` untuk studi kasus; unknown/draft -> 404. Rute lama dapat diarahkan ke anchor yang sesuai. Prototype offline memakai hash routing `#/en/home`, `#/en/work`, dst. Tidak mengubah REST API Phase 3.

| Section | Konten | Interaksi |
|---|---|---|
| Hero | Nama, peran, konteks TRPL, monogram garis | Lihat proyek, hubungi saya |
| Selected work | Target 3–5 studi kasus unggulan; daftar publikasi tersedia di bawah filter | Search, kategori, teknologi, detail, repo/demo jika ada |
| About | Foto asli, 2–3 paragraf, pendidikan | Foto dan bio dari CMS |
| Skills | Kategori dan nama skill | Tidak ada progress bar |
| Timeline | Pengalaman, lomba, organisasi, kepanitiaan, sertifikat | Tanggal dan bukti nyata |
| Contact | Email, LinkedIn, GitHub, CV dan formulir | Pesan, unduh CV aktif, social link |

Tiga slot proyek ditampilkan hanya untuk desain kosong di prototipe. Produksi tidak menampilkan [ISI] atau data belum terverifikasi; tampilkan empty state. Detail proyek tetap mengikuti field Phase 3: masalah, solusi, kontribusi, hasil, arsitektur, status, stack dan media. Target 3–5 featured dipilih melalui dashboard; daftar proyek lainnya dapat dicari. 

## Admin
Pertahankan seluruh modul MVP: dashboard, profile, education, projects, project categories, technologies, skills, skill categories, experience, achievements, certifications, media, resumes, social links, messages, settings. Tidak ada registrasi publik. Layout sidebar desktop, navigasi horizontal mobile. Prototype memakai modul CRUD lama yang didesain ulang; media/CV hanya metadata simulasi. Tidak ada autentikasi nyata.

## Responsive
390 px: satu kolom, menu toggle; 768 px: grid adaptif; 1440 px: hero asimetris dan project row bergantian. Tabel admin dapat scroll horizontal tanpa membuat keseluruhan halaman overflow.
