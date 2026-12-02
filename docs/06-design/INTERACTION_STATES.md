# Interaction States

- Theme: mengikuti sistem pada kunjungan awal, toggle manual, persist jika localStorage tersedia.
- Bahasa: English/Indonesia, switch mempertahankan section atau studi kasus; preferensi disimpan bila tersedia.
- Navigasi: anchor pada satu halaman; halaman detail tersendiri; menu mobile toggle dan fokus terlihat. Prototipe memakai hash routes. Reduced motion menonaktifkan smooth scroll dan transisi.
- Projects: filter published saja; kosong menampilkan empty state; draft/slug yang tidak valid -> 404. Publish mensyaratkan judul, ringkasan kedua bahasa dan kategori; hasil/peran harus dilengkapi secara jujur sebelum rilis nyata. Featured hanya untuk published. 
- Form contact: required name, valid email, message 10–2000 chars, status feedback; prototype menyimpan di memori. Production harus menyimpan ke PostgreSQL dan menerapkan rate limiting.
- Admin: dialog create/edit, konfirmasi delete, draft/publish, feedback status; autentikasi hanya simulasi. File picker memeriksa tipe/ukuran lokal, bukan upload. CV publik dinonaktifkan hingga ada PDF nyata.
- Production: skeleton ringan untuk loading, retry ketika API gagal, empty state informatif, offline snapshot hanya data publik, status sesi 401/419, validasi 422 dan rate limit 429. Tidak diimplementasikan dalam prototype offline.
