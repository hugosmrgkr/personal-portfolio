# Entity Relationship Diagram (ERD)

Owner: Hugo Henock Morales Simorangkir | MVP v1.0.0

18 tabel bisnis (17 rencana sebelumnya + media_assets). Tabel internal Laravel tidak digambarkan. Crow's Foot/Mermaid.

```mermaid
erDiagram
 USERS ||--o{ MEDIA_ASSETS : uploads
 MEDIA_ASSETS o|--o{ PROFILES : avatar
 MEDIA_ASSETS o|--o{ PROJECTS : thumbnail
 MEDIA_ASSETS ||--o{ PROJECT_IMAGES : file
 MEDIA_ASSETS o|--o{ CERTIFICATIONS : evidence
 MEDIA_ASSETS o|--o{ ACHIEVEMENTS : evidence
 MEDIA_ASSETS ||--o{ RESUMES : file
 PROJECT_CATEGORIES o|--o{ PROJECTS : categorizes
 PROJECTS ||--o{ PROJECT_IMAGES : contains
 PROJECTS ||--o{ PROJECT_TECHNOLOGIES : uses
 TECHNOLOGIES ||--o{ PROJECT_TECHNOLOGIES : links
 SKILL_CATEGORIES ||--o{ SKILLS : groups
 USERS {
  bigint id PK
  varchar email UK
  varchar password
 }
 MEDIA_ASSETS {
  bigint id PK
  bigint uploaded_by FK
  varchar provider_asset_id UK
  varchar status
 }
 PROFILES {
  bigint id PK
  bigint avatar_media_id FK
  varchar full_name
 }
 PROJECT_CATEGORIES {
  bigint id PK
  varchar slug UK
 }
 PROJECTS {
  bigint id PK
  bigint category_id FK
  bigint thumbnail_media_id FK
  varchar slug UK
  varchar publication_status
 }
 PROJECT_IMAGES {
  bigint id PK
  bigint project_id FK
  bigint media_id FK
 }
 TECHNOLOGIES {
  bigint id PK
  varchar slug UK
 }
 PROJECT_TECHNOLOGIES {
  bigint project_id PK,FK
  bigint technology_id PK,FK
 }
 SKILL_CATEGORIES {
  bigint id PK
  varchar slug UK
 }
 SKILLS {
  bigint id PK
  bigint category_id FK
 }
 EDUCATIONS {
  bigint id PK
  varchar institution
 }
 EXPERIENCES {
  bigint id PK
  varchar organization
 }
 ACHIEVEMENTS {
  bigint id PK
  bigint evidence_media_id FK
 }
 CERTIFICATIONS {
  bigint id PK
  bigint evidence_media_id FK
 }
 RESUMES {
  bigint id PK
  bigint media_id FK
  varchar language
  boolean is_active
 }
 SOCIAL_LINKS {
  bigint id PK
  varchar url
 }
 MESSAGES {
  bigint id PK
  varchar email
  varchar status
 }
 SITE_SETTINGS {
  bigint id PK
  varchar site_title
 }
```

## Relasi dan aturan
- Category proyek opsional saat draft; wajib saat published. Project images anak proyek. Project/technology N:M melalui pivot composite PK.
- Skill wajib memiliki kategori. Media dapat dirujuk beberapa record; seluruh FK media menggunakan RESTRICT saat delete.
- Education, experience, messages, social links, site settings mandiri karena satu pemilik, tidak memerlukan user_id duplikat. Profil/settings singleton; users satu admin melalui aturan DB dan provisioning.
- Delete proyek cascade pivot dan gambar proyek, bukan file media; hapus teknologi/kategori yang masih digunakan ditolak sampai relasi dilepas. Detail lengkap ada di DATABASE_DESIGN.md.
