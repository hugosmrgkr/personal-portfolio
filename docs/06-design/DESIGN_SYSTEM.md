# Design System - Editorial Engineering

## Konsep
Editorial Minimalist (tipografi serif, whitespace, ivory) bertemu Engineering Journal (grid teknis, garis, nomor, charcoal). Tidak menggunakan gradient, glassmorphism, neon, emoji, atau kartu dashboard pada halaman publik. Identitas berupa konstruksi monogram H geometris berbasis garis, bukan motif budaya. Dark/light menggunakan satu keluarga warna olive yang tetap konsisten. Light mode mengikuti preferensi sistem; pilihan manual disimpan.

| Token | Light | Dark | Fungsi |
|---|---|---|---|
| background | #F4F1E8 | #191B17 | Kanvas |
| surface | #EBE8DD | #23271F | Gambar dan sidebar |
| text | #242820 | #ECEADE | Teks |
| muted | #5C6257 | #B7BCAC | Metadata |
| border | #C6C9BD | #454B40 | Garis pembatas |
| accent | #536B46 | #B7CA9D | CTA dan indeks |
| on-accent | #FFFFFF | #20271B | Teks CTA |

## Typography
Target produksi Instrument Serif (heading) dan Satoshi (body), maksimal dua keluarga font. Verifikasi lisensi dan sumber resmi sebelum bundling; gunakan WOFF2 subset dan font-display: swap. Prototipe offline menggunakan fallback yang tersedia pada perangkat: Baskerville/Liberation Serif/Georgia dan Lato/Trebuchet MS/Arial. Tidak ada Inter atau Poppins. Hero clamp 68–145 px desktop; section 42–72 px; body 16–19 px; metadata 11–13 px. Judul serif tidak digunakan untuk kontrol form.

## Layout dan komponen
Max width 1224px; gutter 19px mobile dan 44px desktop. Hero asimetris, monogram di kanan. Project row memakai rasio gambar 16:10, posisi gambar bergantian; tidak ada kartu tiga kolom seragam. About photo rasio 4:5, skill dalam baris teks tanpa persentase, timeline dengan tanggal di kiri. Admin tetap memakai sidebar, tabel, dialog dan form. Radius 0–4 px, garis tipis. CTA primer solid; CTA sekunder tautan bergaris bawah. Hover sederhana, fokus terlihat, no autoplay, prefers-reduced-motion.

## Aksesibilitas/performa produksi
Target Lighthouse 90+ masing-masing kategori, WCAG 2.2 AA sebagai acuan, semantic landmarks, fokus keyboard, skip link, form label, alt text bermakna, ukuran gambar eksplisit, WebP dan lazy-load di bawah fold; hero/LCP tidak lazy-load. Target belum diukur. Jangan merilis placeholder, noindex khusus prototype. Optimalkan gambar dan bundel JS pada Phase 8–9.
