# Aplikasi Pinjaman Online PT. XYZ — Application Design

Dokumen desain untuk technical assessment **Solution Analyst**: aplikasi mobile pinjaman online PT. XYZ.
Diagram dibuat dengan [draw.io](https://www.drawio.com/) dan disimpan sebagai `.drawio.svg` di [`docs/diagrams/`](docs/diagrams/). File ini tampil sebagai gambar di GitHub dan tetap bisa diedit langsung di draw.io. ERD ditulis dalam [DBML](https://dbml.dbdiagram.io/) dan bisa dibuka di [dbdiagram.io](https://dbdiagram.io/). Container diagram arsitektur dibuat dengan [stack-diagram](https://github.com/caru-ini/stack-diagram).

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
