# Aplikasi Pinjaman Online PT. XYZ — Application Design

Dokumen desain untuk technical assessment **Solution Analyst**: aplikasi mobile pinjaman online PT. XYZ.
Semua diagram ada di [`docs/diagrams/`](docs/diagrams/), dalam tiga format: **stack-diagram** (PNG + source HTML) untuk system context dan container diagram, **draw.io** (`.drawio.svg`, tampil di GitHub dan bisa langsung diedit di draw.io) untuk state, modul, screen flow, sequence, flowchart, dan wireframe, serta **dbdiagram.io** untuk ERD (source [`schema.dbml`](docs/erd/schema.dbml)).

## Daftar Isi

| No | Dokumen | Isi | Tugas |
|----|---------|-----|-------|
| 0 | [Asumsi & Business Rules](docs/00-assumptions.md) | Tafsiran user story, aturan bisnis, batasan scope | — |
| 1 | [High Level Architecture](docs/01-architecture.md) | Context & container diagram, tech stack, keamanan | Tugas 1 |
| 2 | [Screen Flow](docs/02-screen-flow.md) | Alur antar layar aplikasi mobile | Tugas 2 |
| 3 | [ERD](docs/03-erd.md) | Entity relationship diagram + data dictionary | Tugas 2 |
| 4 | [API Design](docs/04-api-design.md) | Daftar endpoint, sequence diagram, flowchart, state machine | Tugas 3 |
| 5 | [Screen Behavior](docs/05-screen-behavior.md) | Perilaku tiap layar: field, validasi, state, error | Tugas 4 |
| — | [OpenAPI Spec](api/openapi.yaml) | Spesifikasi API (OpenAPI 3.0) | Tugas 3 |

## Matriks Traceability

Setiap user story di soal dipetakan ke business rule, layar, endpoint, dan tabel yang memenuhinya.

| User story | Business rule | Layar | Endpoint utama | Tabel |
|------------|---------------|-------|----------------|-------|
| **US-01** Registrasi data diri, email, HP, foto + KTP | BR-01 – BR-04 | R01 – R07 | `POST /auth/register`, `/auth/otp/*`, `PUT /me/profile`, `POST /me/kyc/documents/upload-url`, `POST /me/kyc/submit` | `users`, `consents`, `user_profiles`, `kyc_documents`, `kyc_verifications` |
| **US-02** Login password atau biometrik | BR-05 – BR-07 | S01 – S05, R08, T03 | `POST /auth/login`, `POST /auth/token/refresh`, `PUT /me/devices/current`, `PUT /me/password` | `users`, `devices`, `refresh_tokens` |
| **US-03** Lihat sisa utang & tagihan | BR-08 | H01, T01, L07 | `GET /dashboard`, `GET /loans`, `GET /loans/{id}/installments` | `loans`, `installments`, `payments` |
| **US-04** Pinjam maks. Rp12 juta, tenor maks. 1 tahun | BR-09 – BR-11 | L01 – L03 | `GET /loans/eligibility`, `POST /loans/simulate`, `POST /loans` | `loan_products`, `loans`, `bank_accounts` |
| **US-05** Hasil diterima / ditolak | BR-12, BR-13, BR-18 | L04 – L06 | `GET /loans/{id}`, `POST /admin/loans/{id}/decision` | `credit_assessments`, `loan_status_histories`, `lenders` |
| **US-06** Notifikasi ke email & nomor HP | BR-14, BR-15 | L05, T02 | event `LoanApproved`, `GET /notifications` | `notifications`, `outbox_events` |
| **US-07** Tidak bisa pinjam jika masih ada pinjaman aktif | BR-16, BR-17 | H01, M02 | `GET /loans/eligibility`, `POST /loans` → `409 ACTIVE_LOAN_EXISTS` | `loans` (partial unique index) |

## Ringkasan Keputusan Desain

| Aspek | Keputusan |
|-------|-----------|
| Model bisnis | P2P lending (LPBBTI, POJK 10/2022): dana dari lender institusi lewat rekening escrow bank mitra |
| Mobile | Flutter (Android & iOS dari satu codebase) |
| Backend | Go, **modular monolith** (Auth, User & KYC, Loan, Scoring, Notification) |
| Data | PostgreSQL, Redis, object storage S3-compatible untuk foto & KTP |
| Async | Message queue untuk scoring dan notifikasi |
| Approval pinjaman | Auto-scoring oleh rule engine; kasus borderline masuk antrean manual review di back-office |
| Login | Password, atau biometric sebagai pembuka refresh token yang disimpan di secure storage perangkat |
| Notifikasi | Email + SMS saat pinjaman disetujui (WhatsApp sebagai cadangan SMS), plus push notification |
