# REST API Specification

Owner: Hugo Henock Morales Simorangkir | API v1 | MVP v1.0.0

## Kontrak umum
Base path /api/v1; JSON UTF-8 kecuali multipart upload dan redirect download. HTTPS production. Public locale `lang=en|id` default en atau site_settings; invalid locale 422. API publik hanya field yang diizinkan, teks terlokalisasi dan metadata fallback bila diperlukan; admin menerima seluruh kolom teks ID/EN yang diizinkan. ID bigint sebagai string dalam JSON untuk menghindari batas presisi JS; tanggal ISO 8601, UTC timestamps, date YYYY-MM-DD. Semua list yang dapat tumbuh menggunakan page (default 1), per_page (default 12, max 50), sort stabil; invalid params 422. Public overview adalah agregat ringkas, bukan seluruh daftar proyek.

```json
{"data":{"id":"1","slug":"example-project","title":"Example project","summary":"Example only","publication_status":"published"},"meta":{"lang":"en","fallback_fields":[]}}
```
Contoh ilustratif bukan data owner. List envelope data array, meta page/per_page/total/last_page; metadata locale ditambahkan pada publik. Error format:
```json
{"message":"Validation failed","errors":{"title_en":["Required for publication"]},"code":"VALIDATION_ERROR"}
```
401 unauthorized, 403 forbidden, 404 resource not found (termasuk draft publik), 409 conflict (referensi/active CV), 419 CSRF/session expiry, 422 invalid, 429 limit dengan Retry-After, 503 dependency unavailable (bila tepat), 500 unexpected. 200 GET/PATCH/action, 201 create, 204 delete/logout. Jangan retry POST/PATCH/DELETE otomatis. Jangan cache admin, auth, proyek/CV atau response signed URL. Public API Resources tidak mengeluarkan private media ID/provider credentials/pesan/admin email. Gunakan string ID pada route admin.

## Authentication
| Method | Path | Akses | Payload / hasil |
|---|---|---|---|
| GET | /sanctum/csrf-cookie (di luar prefix) | Browser | 204 + cookies |
| POST | /api/v1/auth/login | Guest | email,password; 200 user safe fields; regenerate session; rate limit |
| GET | /api/v1/auth/me | Admin | 200 id,name,email,role |
| POST | /api/v1/auth/logout | Admin | 204 invalidate session, regenerate CSRF |

## Public endpoints
Seluruh path berikut relatif terhadap /api/v1.
| Method | Path | Input / hasil | FR |
|---|---|---|---|
| GET | /public/overview | lang; profil ringkas, skill ringkas, settings/social links yang aman; tanpa signed URLs pada snapshot persist | 03,12,16,19 |
| GET | /public/profile | lang; profil publik | 03 |
| GET | /public/educations | lang; urutan riwayat | 04 |
| GET | /public/projects | lang,q,category,technology,featured,page,per_page; hanya published | 05,15 |
| GET | /public/projects/{slug} | lang; detail published, tech, galeri, link opsional | 05 |
| GET | /public/project-categories | lang; kategori dengan published projects untuk filter | 06,15 |
| GET | /public/technologies | master yang dipakai published projects | 06,15 |
| GET | /public/skills | lang; skill per kategori | 07 |
| GET | /public/experiences | lang; pengalaman | 08 |
| GET | /public/achievements | lang; prestasi | 09 |
| GET | /public/certifications | lang; sertifikasi | 09 |
| GET | /public/social-links | hanya visible | 12 |
| GET | /public/settings | allowlist judul, meta, bahasa, contact_enabled | 12,18 |
| GET | /public/resume | lang; metadata CV aktif, fallback language bila perlu | 11 |
| GET | /public/resume/download | lang; hanya CV aktif, 302 signed short-lived URL atau stream PDF, no-store | 11 |
| POST | /public/messages | name,email,subject?,message; 201 safe acknowledgement tanpa echo pesan | 13 |
| GET | /public/sitemap | metadata route/slug published untuk generator sitemap.xml; no admin | 18 |

`q` max 100 char, category dan technology berupa slug (opsional), featured boolean. Kombinasi filter AND; keyword mencari title/summary kedua bahasa; urut sort_order ASC, published_at DESC, id DESC sebagai tie-breaker. Unknown slug filter menghasilkan empty list, bukan private existence signal. Semua detail publik 404 jika draft. Public content lang yang tidak tersedia menggunakan fallback dengan meta fallback_fields. Pesan: name 2-100, email <=254 valid, subject <=150, message 10-2000; rate limit; 503 jika contact dinonaktifkan; sukses hanya setelah commit.

## Admin endpoints
Prefix /api/v1/admin. Semua menggunakan auth:sanctum + policy admin. Mutasi stateful membutuhkan CSRF. Untuk resource CRUD standar, setiap baris tabel di bawah berarti lima endpoint: GET /resource, POST /resource, GET /resource/{id}, PATCH /resource/{id}, DELETE /resource/{id}. List dan show 200, create 201, patch 200, delete 204. PATCH hanya field yang dikirim, null eksplisit untuk field nullable; reject unknown/immutable fields; Form Request dan DB constraint; konfirmasi delete di UI. Response admin tidak mengandung password, remember_token atau secret.

| Resource | Payload utama (sesuai data dictionary) | FR |
|---|---|---|
| /educations | institution, program_id/en, degree_id/en, description_id/en, start_date,end_date,sort_order | 04 |
| /projects | slug, category_id, title_id/en, summary_id/en, problem/solution/contribution/result/architecture ID/EN, thumbnail_media_id, github_url,demo_url,start_date,end_date,work_status,sort_order,technology_ids; is_featured hanya published | 05 |
| /project-categories | slug,name_id,name_en | 06 |
| /technologies | name,slug,website_url | 06 |
| /skill-categories | slug,name_id,name_en,sort_order | 07 |
| /skills | category_id,name,description_id/en,sort_order | 07 |
| /experiences | organization,role_id/en,description_id/en,start_date,end_date,location,sort_order | 08 |
| /achievements | title_id/en,description_id/en,organizer,achieved_on,evidence_url,evidence_media_id,sort_order | 09 |
| /certifications | title_id/en,description_id/en,issuer,issued_on,expires_on,credential_id,credential_url,evidence_media_id,sort_order | 09 |
| /social-links | platform,url,sort_order,is_visible | 12 |
| /resumes | language,title,media_id; is_active hanya via activation action; language/media immutable saat aktif | 11 |
| /projects/{projectId}/images | media_id,alt_text_id/en,caption_id/en,sort_order; nested binding image must belong to project | 10 |

Project create selalu draft; title/summary bilingual opsional saat draft; slug required (admin UI dapat generate slug unik dari judul atau placeholder). Publication status/published_at hanya action, bukan mass assignment. `technology_ids` array distinct ID, sync jika dikirim; omitted berarti tidak berubah pada PATCH. Published edit tetap harus memenuhi publish constraint. Delete kategori/technology/media yang dirujuk =409; delete proyek cascade gambar/pivot, media tidak otomatis terhapus. Delete CV aktif =409. Resume create nonactive; aktifkan terpisah.

### Endpoint khusus
| Method | Path relatif /admin | Payload / hasil | FR |
|---|---|---|---|
| GET | /dashboard | count nyata proyek by status, skill, pengalaman, prestasi, sertifikat, messages unread | 02 |
| GET/PATCH | /profile | singleton; full_name,headline_id/en,bio_id/en,avatar_media_id,location,public_email,is_available | 03 |
| GET/PATCH | /settings | singleton; site_title,meta_description_id/en,default_language,contact_enabled | 12 |
| POST | /projects/{id}/publish | validasi lengkap; 200 published project | 05 |
| POST | /projects/{id}/unpublish | 200 draft, featured false | 05 |
| GET | /media | daftar metadata status; filter resource_type/status | 10 |
| GET | /media/{id} | metadata dan signed preview bila ready | 10 |
| POST | /media | multipart `file`; 201 metadata; image/PDF limits | 10,11 |
| DELETE | /media/{id} | jika unreferenced; 204 setelah provider+DB sukses; 409 referenced, 503 pending cleanup | 10 |
| POST | /resumes/{id}/activate | 200; transaksi satu aktif per bahasa | 11 |
| POST | /resumes/{id}/deactivate | 200; tidak lagi ditawarkan publik | 11 |
| GET | /messages | page, per_page,status; newest first | 14 |
| GET | /messages/{id} | detail pesan privat, tidak otomatis mutasi | 14 |
| PATCH | /messages/{id} | {"status":"read"} atau unread; update read_at | 14 |
| DELETE | /messages/{id} | 204 | 14 |

## Contoh create draft
```http
POST /api/v1/admin/projects
Content-Type: application/json
X-XSRF-TOKEN: (token dari cookie)
```
```json
{"slug":"example-project","title_id":"Contoh proyek","title_en":"Example project","category_id":"1","technology_ids":["1","2"],"work_status":"in_progress"}
```
Contoh ID fiktif; backend validasi existence. Publish ditolak sampai summary ID/EN dan kategori valid; published response hanya lewat action. Contoh ini bukan record owner.

## Pengujian kontrak dan traceability
| FR | Skenario minimum |
|---|---|
| 01 | login valid/invalid, CSRF, logout, 401/403, rate limit, session setelah restart |
| 02-04 | angka dashboard sesuai DB, singleton, CRUD education |
| 05-06 | draft hidden termasuk slug dan filter; publish incomplete 422; relasi pivot valid; conflict delete |
| 07-09 | CRUD, FK category, tanggal invalid, URL invalid |
| 10-11 | invalid file, media draft tidak publik, referenced delete 409, provider failure, dua CV activate bersamaan, fallback locale |
| 12-14 | visible social links, contact valid tersimpan, invalid/429, inbox private/status/read_at |
| 15-17 | combined filters, empty/404, fallback terjemahan, preferensi bahasa, responsive routes |
| 18-19 | sitemap/metadata crawler, no admin index, cold start, first visit tanpa snapshot, refresh dan tidak ada draft/pesan/cache signed URL |

Spec ini berupa kontrak desain Markdown, bukan OpenAPI executable atau API yang telah diuji. Versi OpenAPI dan test implementasi dibuat saat development.
