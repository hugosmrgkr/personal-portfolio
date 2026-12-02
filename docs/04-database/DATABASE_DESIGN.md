# Database Design & Data Dictionary

Owner: Hugo Henock Morales Simorangkir | PostgreSQL | v1.0.0

## Konvensi
18 tabel bisnis. id BIGINT identity PK kecuali pivot; timestamp created_at, updated_at TIMESTAMPTZ NOT NULL default now() (updated_at diperbarui aplikasi) pada semua tabel kecuali pivot. NN = NOT NULL, UQ = UNIQUE, FK = foreign key; selain yang ditandai NN dapat NULL. Semua FK BIGINT, delete RESTRICT kecuali dinyatakan. String harus trim dan validasi panjang di backend; nilai kosong untuk field opsional menjadi NULL. `*_id` pada pasangan teks di bawah berarti bahasa Indonesia, bukan FK; FK disebut eksplisit. `bilingual(X)` = X_id dan X_en (VARCHAR(255) untuk judul/nama/role, TEXT untuk narasi); nullable kecuali ditentukan. Slug lowercase ASCII, unik, panjang 160, format huruf/angka/hyphen; slug tetap stabil setelah publish kecuali perubahan disengaja.

## Data dictionary
| Tabel | Kolom selain id/timestamps | Constraint/aturan |
|---|---|---|
| users | name VARCHAR(150) NN; email VARCHAR(254) NN UQ; password VARCHAR(255) NN; remember_token VARCHAR(100) NULL; role VARCHAR(20) NN default admin | CHECK role='admin'; UNIQUE(role) menjamin maksimum satu akun admin; email lowercase. Provision aman, tidak ada CRUD publik. |
| profiles | full_name VARCHAR(150) NN; bilingual(headline,bio); avatar_media_id FK media_assets; location VARCHAR(150); public_email VARCHAR(254); is_available BOOLEAN NN default false | id=1; tidak menyimpan NIM/alamat detail. Nama diisi owner. |
| educations | institution VARCHAR(255) NN; bilingual(program,degree,description); start_date DATE NN; end_date DATE; sort_order INTEGER NN default 0 | end>=start atau NULL; sort_order>=0 |
| experiences | organization VARCHAR(255) NN; bilingual(role,description); start_date DATE NN; end_date DATE; location VARCHAR(150); sort_order INTEGER NN default 0 | end>=start atau NULL; sort_order>=0 |
| project_categories | slug VARCHAR(160) NN UQ; bilingual(name) NN | Kategori tidak boleh dihapus jika dirujuk |
| technologies | name VARCHAR(150) NN; slug VARCHAR(160) NN UQ; website_url TEXT | URL valid; slug unik |
| projects | slug VARCHAR(160) NN UQ; category_id FK project_categories; bilingual(title,summary,problem,solution,contribution,result,architecture); thumbnail_media_id FK media_assets; github_url TEXT; demo_url TEXT; start_date DATE; end_date DATE; work_status VARCHAR(20) NN default planned; publication_status VARCHAR(12) NN default draft; is_featured BOOLEAN NN default false; published_at TIMESTAMPTZ; sort_order INTEGER NN default 0 | status work planned/in_progress/completed/archived; publication draft/published; publish wajib kategori, judul & ringkasan ID/EN nonblank, published_at; draft published_at NULL dan featured false; date order valid; sort_order>=0 |
| project_images | project_id FK projects NN ON DELETE CASCADE; media_id FK media_assets NN; bilingual(alt_text,caption); sort_order INTEGER NN default 0 | UQ(project_id,media_id); alt text untuk gambar informatif; media harus image, ready |
| project_technologies | project_id FK projects NN ON DELETE CASCADE; technology_id FK technologies NN | PK(project_id,technology_id); tanpa id/timestamps; delete teknologi RESTRICT |
| skill_categories | slug VARCHAR(160) NN UQ; bilingual(name) NN; sort_order INTEGER NN default 0 | sort_order>=0 |
| skills | category_id FK skill_categories NN; name VARCHAR(150) NN; bilingual(description); sort_order INTEGER NN default 0 | UQ(category_id,name); sort_order>=0; tanpa persentase palsu |
| achievements | bilingual(title) NN; bilingual(description); organizer VARCHAR(255) NN; achieved_on DATE NN; evidence_url TEXT; evidence_media_id FK media_assets; sort_order INTEGER NN default 0 | bukti opsional; sort_order>=0 |
| certifications | bilingual(title) NN; bilingual(description); issuer VARCHAR(255) NN; issued_on DATE NN; expires_on DATE; credential_id VARCHAR(150); credential_url TEXT; evidence_media_id FK media_assets; sort_order INTEGER NN default 0 | expires>=issued atau NULL; bukti opsional |
| social_links | platform VARCHAR(100) NN; url TEXT NN; sort_order INTEGER NN default 0; is_visible BOOLEAN NN default true | UQ(platform,url); sort_order>=0 |
| resumes | language VARCHAR(2) NN; title VARCHAR(255) NN; media_id FK media_assets NN; is_active BOOLEAN NN default false | language IN ('id','en'); maksimum satu aktif/bahasa via partial unique; media PDF ready; hapus aktif ditolak sampai dinonaktifkan |
| messages | name VARCHAR(100) NN; email VARCHAR(254) NN; subject VARCHAR(150); message TEXT NN; status VARCHAR(6) NN default unread; read_at TIMESTAMPTZ | status unread/read; read iff read_at nonnull; validasi name 2-100, message 10-2000; tidak ada user_id visitor |
| site_settings | site_title VARCHAR(150) NN; bilingual(meta_description); default_language VARCHAR(2) NN default en; contact_enabled BOOLEAN NN default true | id=1; default_language id/en; allowlist publik; tidak menyimpan secret |
| media_assets | uploaded_by FK users NN; provider_asset_id VARCHAR(255) NN UQ; provider_public_id VARCHAR(255) NN; resource_type VARCHAR(20) NN; delivery_type VARCHAR(20) NN; mime_type VARCHAR(100) NN; bytes BIGINT NN; original_name VARCHAR(255) NN; status VARCHAR(20) NN default ready | resource_type/delivery_type sesuai provider; bytes>0; status ready/pending_delete; signed URL tidak disimpan; media ID immutable |

Catatan: untuk `profiles` dan `site_settings` migration/seed singleton id=1, PK dengan CHECK(id=1); role unique menegakkan admin tunggal. Minimal seed hanya singleton, tanpa data karangan atau password default. Untuk kategori/nama/achievement bilingual yang wajib, kedua kolom NOT NULL. Teks naratif lain boleh fallback berlabel.

## Constraint PostgreSQL khusus (contoh desain migration)
```sql
CREATE UNIQUE INDEX resumes_one_active_per_language
ON resumes (language) WHERE is_active = true;

ALTER TABLE projects ADD CONSTRAINT project_publish_ready CHECK (
  (publication_status = 'draft' AND published_at IS NULL AND NOT is_featured)
  OR (publication_status = 'published' AND published_at IS NOT NULL
      AND category_id IS NOT NULL
      AND NULLIF(btrim(title_id), '') IS NOT NULL
      AND NULLIF(btrim(title_en), '') IS NOT NULL
      AND NULLIF(btrim(summary_id), '') IS NOT NULL
      AND NULLIF(btrim(summary_en), '') IS NOT NULL)
);
ALTER TABLE projects ADD CONSTRAINT project_dates_valid CHECK (
  end_date IS NULL OR start_date IS NULL OR end_date >= start_date
);
```
Tambahkan CHECK domain status, date order, sort_order nonnegatif, message/read_at, singleton. Ini potongan SQL ilustratif, bukan migration yang sudah dijalankan. Semua constraint fisik dibangun dan diuji saat initialization.

## Index
- PK/UQ otomatis; index setiap FK yang belum menjadi awalan index composite.
- projects(publication_status, published_at DESC), projects(category_id, publication_status), projects(publication_status,is_featured,sort_order), project_technologies(technology_id,project_id), project_images(project_id,sort_order), skills(category_id,sort_order), messages(status,created_at DESC).
- MVP search ILIKE terparameterisasi atas judul/ringkasan ID/EN (escape wildcard untuk pencarian literal); tambah pg_trgm hanya jika hasil profiling membutuhkan, tidak wajib.

## Normalisasi
1NF: tidak ada daftar teknologi sebagai string/array; satu gambar satu baris. 2NF: pivot project_technologies hanya kunci gabungan, tidak menyimpan atribut yang bergantung pada salah satu kunci. 3NF: nama kategori dan teknologi di tabel master, metadata file di media_assets; tidak diduplikasi ke proyek. Pasangan kolom ID/EN dipilih karena hanya dua bahasa tetap; bukan klaim semua atribut punya terjemahan wajib. Singleton tidak perlu relasi pemilik berulang.

## Transaksi dan lifecycle
- Create/edit project dan sync technology IDs dalam transaksi. Publish lock project, validasi kategori dan media yang dirujuk, set timestamp; unpublish set draft, published_at=NULL, featured=false. Semua query publik wajib where published, termasuk count/filter/slug. Hapus cascade pivot/gambar, media tetap hingga delete eksplisit.
- CV activation serialisasi perubahan per bahasa melalui lock singleton site_settings dalam transaksi, nonaktifkan sebelumnya, aktifkan yang dipilih; partial unique melindungi race. CV inactive tidak ditawarkan publik.
- Media attach lock media row, cek ready/type; delete media RESTRICT + status pending_delete. DB/provider tidak berbagi transaksi; kompensasi dan retry sesuai ARCHITECTURE.
- Internal Laravel: migrations, sessions, cache, cache_locks sesuai konfigurasi; tidak dihitung dalam 18. Jobs hanya jika diperlukan kemudian. Tidak membuat tabel blog/analytics/logs di MVP.
