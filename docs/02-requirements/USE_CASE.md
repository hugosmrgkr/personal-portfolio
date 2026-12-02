# Use Case Specification

Personal Portfolio & CMS | Hugo Henock Morales Simorangkir | v1.0.0 | 1 Desember 2026

Acuan: PRD_Revisi.md (FR-01 sampai FR-19). Status: rancangan teknis, belum diimplementasikan.

## Aktor
Visitor tanpa akun; administrator tunggal dengan sesi. Layanan eksternal Cloudinary membantu penyimpanan media, bukan aktor yang memiliki hak admin.

```mermaid
flowchart LR
 V[Visitor] --> P[Melihat portofolio]
 V --> F[Mencari dan memfilter proyek]
 V --> D[Detail proyek]
 V --> L[Mengubah bahasa]
 V --> R[Mengunduh CV]
 V --> C[Mengirim pesan]
 A[Administrator] --> AU[Login dan logout]
 A --> M[Mengelola konten dan media]
 A --> PB[Publikasi proyek]
 A --> CV[Mengelola CV]
 A --> IN[Inbox]
 A --> S[Dashboard dan settings]
 M -. membutuhkan sesi .-> AU
 PB -. membutuhkan sesi .-> AU
 CV -. membutuhkan sesi .-> AU
 IN -. membutuhkan sesi .-> AU
 S -. membutuhkan sesi .-> AU
```

## Spesifikasi
| ID | Aktor dan prasyarat | Alur normal | Alternatif dan hasil | FR |
|---|---|---|---|---|
| UC-01 | Visitor | Buka route, baca data publik sesuai bahasa | Loading/error/empty; fallback aman; tidak ada draft | 17,18,19 |
| UC-02 | Visitor | Masukkan kata kunci/filter, pilih proyek | Tidak ditemukan: empty state; slug draft: 404 | 05,06,15 |
| UC-03 | Visitor | Pilih EN/ID, simpan preferensi | Fallback berlabel bila terjemahan belum lengkap; reload tetap sama | 16 |
| UC-04 | Visitor | Pilih CV aktif sesuai bahasa, unduh | Fallback bahasa lain berlabel; 404 jika tidak tersedia | 11 |
| UC-05 | Visitor | Isi nama/email/subjek/pesan, kirim | 422 invalid, 429 limit, gagal simpan tidak sukses; 201 jika tersimpan | 13 |
| UC-06 | Admin belum login | Ambil CSRF, isi kredensial, server regenerasi sesi | 422 kredensial salah tanpa enumerasi; 429; logout invalidasi sesi | 01 |
| UC-07 | Admin login | Buka dashboard, baca jumlah konten/pesan unread | 401 jika sesi hilang; angka hanya dari DB | 02 |
| UC-08 | Admin login | Baca dan ubah profil/settings | 422 invalid; hanya singleton yang tersedia | 03,12 |
| UC-09 | Admin login | Buat/edit/hapus pendidikan, skill, kategori, pengalaman, prestasi, sertifikat, social links | Validasi, konfirmasi hapus, 409 bila kategori masih dirujuk | 04,07,08,09,12 |
| UC-10 | Admin login | Buat draft proyek, isi relasi dan gambar, preview admin | Draft boleh belum lengkap; tidak bisa dibaca publik; 422/409 bila tidak valid | 05,06,10 |
| UC-11 | Admin login, draft ada | Publish setelah judul/ringkasan ID/EN dan kategori valid; unpublish bila diperlukan | 422 bila belum lengkap; publik hanya published; featured hanya published | 05,15 |
| UC-12 | Admin login | Upload media valid melalui server, gunakan di konten, hapus jika tidak dirujuk | Gagal upload/DB: kompensasi; 409 bila masih dirujuk | 10 |
| UC-13 | Admin login | Upload CV, pilih aktif per bahasa, ubah/hapus CV nonaktif | Aktivasi atomik; 409 hapus CV aktif sampai dinonaktifkan | 11 |
| UC-14 | Admin login | Baca inbox, tandai read/unread, hapus dengan konfirmasi | 401/403 jika tanpa izin; pesan tidak pernah publik | 14 |

## Kriteria lintas use case
- Setiap endpoint privat memakai auth dan policy server. Tidak ada registrasi publik.
- Konfirmasi delete di UI, transaksi DB bila banyak perubahan, validasi server.
- Test sukses, invalid, tanpa autentikasi, referensi tidak valid, dan error dependency.
