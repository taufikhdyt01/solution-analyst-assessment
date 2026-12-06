# 4. API Design

- **Spesifikasi lengkap**: [`api/openapi.yaml`](../api/openapi.yaml) (OpenAPI 3.0.3, sudah divalidasi dengan `openapi-spec-validator`). Bisa dibuka di [Swagger Editor](https://editor.swagger.io) atau Redocly.
- Dokumen ini menjelaskan konvensi, daftar endpoint, dan alur antar komponen. Detail field dan contoh payload ada di file OpenAPI.

## 4.1 Konvensi

| Aspek | Aturan |
|-------|--------|
| Base URL | `https://api.xyz.co.id/v1` (versi di path; versi baru hanya untuk perubahan yang tidak kompatibel) |
| Format | JSON UTF-8, nama field `snake_case` |
| Autentikasi | `Authorization: Bearer <access_token>` (JWT, 15 menit). Endpoint back-office hanya bisa diakses dari jaringan internal/VPN dan memakai token dari IdP perusahaan (OIDC, SSO + MFA) dengan klaim `role`. |
| Header wajib dari app | `X-Device-Id`, `X-App-Version`, `Accept-Language` (`id` / `en`) |
| Uang | String desimal (`"12000000.00"`), tidak pernah float |
| Waktu | ISO-8601 UTC (`2026-12-05T08:30:00Z`); tanggal tanpa jam `YYYY-MM-DD` |
| ID | UUID v7 di path (`/loans/{loanId}`) |
| Pagination | Cursor: `?cursor=...&limit=20`, response berisi `next_cursor` |
| Idempotency | Header `Idempotency-Key` (wajib di `POST /loans`). Response pertama disimpan 24 jam; request ulang dengan key sama mendapat response yang sama |
| Proses lama | Dijawab `202 Accepted` + status; hasil akhir dikirim lewat push notification dan bisa dicek ulang dengan `GET` |
| Tracing | Setiap response membawa `X-Request-Id`; nilai yang sama ada di log server dan `trace_id` pada error |

### Format Error

Semua error memakai bentuk yang sama, dengan `code` stabil yang dipakai app untuk menentukan layar/pesan:

```json
{
  "code": "ACTIVE_LOAN_EXISTS",
  "message": "Kamu masih punya pinjaman yang belum lunas.",
  "details": { "loan_id": "7d0c8a52-0d1e-7c3a-9a51-2b1f0e3a4c11" },
  "trace_id": "4bf92f3577b34da6"
}
```

Untuk `422 VALIDATION_ERROR`, detail per field ada di `errors: [{ "field": "amount", "message": "Nominal maksimal Rp12.000.000" }]`.

### HTTP Status yang Dipakai

| Status | Arti |
|--------|------|
| 200 / 201 / 204 | Berhasil / dibuat / berhasil tanpa body |
| 202 | Diterima, diproses asynchronous (pengajuan pinjaman, KYC) |
| 400 | Request tidak bisa diproses (OTP salah/kedaluwarsa) |
| 401 | Token tidak ada / tidak valid / sesi berakhir |
| 403 | Terautentikasi tapi tidak boleh (KYC belum terverifikasi, peran admin kurang) |
| 404 | Tidak ditemukan, **termasuk data milik user lain** (tidak membocorkan keberadaan data) |
| 409 | Bentrok dengan state: pinjaman aktif, masa jeda, sudah diputuskan, data sudah dipakai |
| 422 | Validasi input gagal |
| 423 | Akun terkunci sementara |
| 429 | Rate limit, dengan header `Retry-After` |

## 4.2 Daftar Endpoint

### Auth

| Method | Path | Layar | Keterangan |
|--------|------|-------|------------|
| POST | `/auth/register` | R01 | Buat akun, kirim OTP ke email & HP |
| POST | `/auth/otp/send` | R02, S05 | Kirim ulang OTP (maks. 1x / 60 detik) |
| POST | `/auth/otp/verify` | R02 | Verifikasi OTP; token sesi diberikan setelah kedua channel valid |
| POST | `/auth/login` | S03 | Login password |
| POST | `/auth/token/refresh` | S04, semua layar | Rotasi refresh token: login biometrik, dan otomatis saat access token kedaluwarsa |
| POST | `/auth/logout` | T03 | Cabut token perangkat ini |
| POST | `/auth/password/forgot` | S05 | Minta OTP reset password |
| POST | `/auth/password/reset` | S05 | Set password baru, cabut semua sesi |
| PATCH | `/auth/register/contact` | R02 | Ganti email / nomor HP akun yang belum terverifikasi, lalu kirim OTP baru |

### Profile & KYC

| Method | Path | Layar | Keterangan |
|--------|------|-------|------------|
| GET | `/me` | S03, T03 | Data akun + `onboarding_step` untuk melanjutkan registrasi |
| PUT | `/me/profile` | R03 | Simpan data diri (draft; boleh diulang selama KYC `NOT_SUBMITTED` atau `REJECTED`) |
| POST | `/me/kyc/documents/upload-url` | R04, R05 | Presigned URL upload KTP / selfie |
| POST | `/me/kyc/submit` | R06 | Kirim KYC → `PENDING` (202) |
| GET | `/me/kyc` | H01, M01, T03 | Status KYC + alasan penolakan |
| PUT | `/me/devices/current` | R08, T03 | Push token & status biometrik perangkat |
| PUT | `/me/password` | T03 | Ubah password (wajib password lama), cabut sesi di perangkat lain |
| GET | `/banks` | L02 | Daftar bank |
| GET / POST | `/me/bank-accounts` | L01, L02, T03 | Daftar / tambah rekening (inquiry nama ke bank) |

### Loan

| Method | Path | Layar | Keterangan |
|--------|------|-------|------------|
| GET | `/dashboard` | H01 | Sisa utang, tagihan berikutnya, status pinjaman & KYC dalam satu panggilan |
| GET | `/loans/eligibility` | H01 | Boleh mengajukan? Jika tidak, alasannya → M01 / M02 |
| POST | `/loans/simulate` | L01 | Hitung cicilan & jadwal tanpa menyimpan |
| POST | `/loans` | L03 | Ajukan pinjaman (202, scoring async) |
| GET | `/loans?status=ACTIVE\|CLOSED` | T01 | Riwayat pinjaman, filter tab Aktif / Selesai |
| GET | `/loans/{loanId}` | L04–L07 | Detail & status pinjaman |
| GET | `/loans/{loanId}/installments` | L07 | Jadwal cicilan |
| POST | `/loans/{loanId}/cancel` | L04 | Batalkan pengajuan yang belum diputuskan |

### Notification, Admin, Webhook

| Method | Path | Pemakai | Keterangan |
|--------|------|---------|------------|
| GET | `/notifications` | T02 | Inbox notifikasi + jumlah belum dibaca |
| POST | `/notifications/{id}/read` | T02 | Tandai dibaca |
| GET | `/admin/loans?status=MANUAL_REVIEW` | Back-office | Antrean review (FIFO) |
| GET | `/admin/loans/{loanId}` | Back-office | Detail + hasil scoring + dokumen KYC (dicatat di audit log) |
| POST | `/admin/loans/{loanId}/decision` | Back-office | Approve / reject pengajuan `MANUAL_REVIEW` |
| POST | `/admin/loans/{loanId}/cancel` | Back-office (ADMIN) | Batalkan pinjaman `APPROVED` yang gagal dicairkan |
| GET | `/admin/kyc?status=PENDING` | Back-office | Antrean verifikasi KYC manual (FIFO) |
| POST | `/admin/kyc/{verificationId}/decision` | Back-office | Approve / reject KYC manual |
| POST | `/webhooks/payment-gateway` | Payment gateway | Callback pencairan & pembayaran (signature HMAC, idempoten) |

## 4.3 Kode Error Bisnis

| Code | HTTP | Penanganan di app |
|------|------|-------------------|
| `EMAIL_TAKEN`, `PHONE_TAKEN` | 409 | Pesan di field terkait (R01) |
| `OTP_INVALID`, `OTP_EXPIRED` | 400 | Pesan di bawah input OTP; tombol kirim ulang (R02) |
| `UNAUTHORIZED` | 401 | Access token kedaluwarsa: app otomatis refresh token lalu mengulang request |
| `OTP_VERIFICATION_REQUIRED` | 403 | Registrasi belum selesai: lanjut ke R02 memakai `details.registration_token` |
| `INVALID_CREDENTIALS` | 401 | "Email/nomor HP atau password salah" (S03) |
| `ACCOUNT_LOCKED` | 423 | Hitung mundur sampai `locked_until` (S03) |
| `SESSION_EXPIRED` | 401 | Hapus token lokal → S03 |
| `NIK_TAKEN` | 409 | "NIK sudah terdaftar di akun lain" (R03) |
| `CURRENT_PASSWORD_INVALID` | 400 | "Password lama salah" (T03, Ubah Password) |
| `PROFILE_LOCKED` | 409 | Data diri terkunci karena KYC sedang/sudah diverifikasi → H01 |
| `KYC_ALREADY_SUBMITTED` | 409 | KYC sudah dikirim → R07 / H01 |
| `PROFILE_INCOMPLETE`, `DOCUMENT_NOT_FOUND` | 422 | Arahkan ke langkah yang belum lengkap (R06) |
| `KYC_NOT_VERIFIED` | 403 | Dialog M01 |
| `ACTIVE_LOAN_EXISTS` | 409 | Dialog M02 + tombol Lihat Pinjaman |
| `REAPPLY_COOLDOWN` | 409 | Dialog M02 dengan tanggal `reapply_at` |
| `AMOUNT_OUT_OF_RANGE`, `INVALID_TENOR` | 422 | Pesan di field (L01) |
| `BANK_ACCOUNT_INVALID`, `ACCOUNT_NAME_MISMATCH` | 422 | Pesan di form rekening (L02) |
| `IDEMPOTENCY_CONFLICT` | 409 | Bug di client; app membuat key baru dan meminta user mengulang |
| `LOAN_NOT_CANCELLABLE` | 409 | Refresh detail pinjaman (L04) |
| `LOAN_ALREADY_DECIDED`, `KYC_ALREADY_DECIDED` | 409 | Back-office me-refresh antrean |
| `RATE_LIMITED` | 429 | Tunggu sesuai `Retry-After` |
| `VALIDATION_ERROR` | 422 | Tampilkan pesan per field dari `errors[]` |
| `NOT_FOUND` | 404 | Data tidak ada / bukan milik user → kembali ke layar sebelumnya |
| `FORBIDDEN` | 403 | Peran back-office tidak berwenang untuk aksi ini |

## 4.4 Sequence Diagram

Warna panah: **hitam** = request sinkron, **putus-putus** = response, **ungu putus-putus** = pesan asynchronous (event/queue/push).

### 4.4.1 Registrasi & KYC (US-01)

![Sequence registrasi dan KYC](diagrams/04-seq-register.drawio.svg)

Catatan penting:
- File KTP dan selfie diunggah **langsung ke object storage** dengan presigned URL, sehingga API server tidak menanggung beban upload file besar dan tidak pernah menyimpan file di disk.
- Saat `submit`, server memeriksa (HEAD) bahwa file benar-benar ada dan ukurannya sesuai sebelum membuat verifikasi.
- Verifikasi e-KYC berjalan di worker; API langsung menjawab `202` agar user tidak menunggu pihak ketiga.

### 4.4.2 Login Password & Biometrik (US-02)

![Sequence login dan biometrik](diagrams/04-seq-login.drawio.svg)

Catatan penting:
- Biometrik **tidak pernah dikirim ke server**. Biometrik hanya membuka kunci di Keystore/Keychain yang melindungi refresh token; server melihatnya sebagai refresh token biasa.
- Refresh token dirotasi setiap dipakai. Pemakaian ulang token lama menandakan token bocor, sehingga semua token perangkat itu dicabut.
- Rate limit login di Redis (per IP dan per identifier) melengkapi penguncian akun di database.

### 4.4.3 Pengajuan Pinjaman sampai Notifikasi (US-04 s.d. US-07)

![Sequence pengajuan pinjaman](diagrams/04-seq-loan.drawio.svg)

Catatan penting:
- `POST /loans` hanya menyimpan pengajuan dan event dalam **satu transaksi** (transactional outbox), lalu menjawab `202`. Scoring, pemanggilan biro kredit, dan notifikasi berjalan di worker.
- Jika RabbitMQ sedang down, event tetap aman di tabel `outbox_events` dan dikirim saat broker pulih.
- Notifikasi approval dikirim ke **email dan SMS** sesuai user story (WhatsApp sebagai cadangan jika SMS gagal), ditambah push notification untuk membuka L05 langsung. Isi pesan ada di [5.7 Template Notifikasi](05-screen-behavior.md#57-template-notifikasi).
- Kegagalan kirim notifikasi di-retry (maks. 5x, exponential backoff) dan tidak membatalkan keputusan pinjaman.

### 4.4.4 Manual Review oleh Analis

![Sequence manual review](diagrams/04-seq-review.drawio.svg)

Catatan penting:
- Update memakai syarat `WHERE status = 'MANUAL_REVIEW'` (optimistic concurrency): jika dua analis memutuskan pengajuan yang sama, hanya yang pertama berhasil, yang kedua mendapat `409`.
- Setiap akses ke detail peminjam dan dokumen KYC dicatat di `audit_logs` (UU PDP).

## 4.5 Flowchart Validasi `POST /loans`

Urutan pengecekan sengaja dari yang paling murah ke yang paling mahal, dan pengecekan terakhir (unique index) menjadi pengaman jika dua request lolos bersamaan.

![Flowchart POST /loans](diagrams/04-flow-create-loan.drawio.svg)

## 4.6 Transisi Status Pinjaman per Endpoint

State machine lengkap ada di [0.2 Lifecycle Pinjaman](00-assumptions.md#02-lifecycle-pinjaman). Tabel ini memetakan siapa yang memicu setiap transisi:

| Transisi | Dipicu oleh | Endpoint / event |
|----------|-------------|------------------|
| — → `SUBMITTED` | User | `POST /loans` |
| `SUBMITTED` → `APPROVED` / `REJECTED` / `MANUAL_REVIEW` | Worker scoring | event `LoanSubmitted` |
| `MANUAL_REVIEW` → `APPROVED` / `REJECTED` | Analis | `POST /admin/loans/{id}/decision` |
| `SUBMITTED` / `MANUAL_REVIEW` → `CANCELLED` | User | `POST /loans/{id}/cancel` |
| `APPROVED` → `CANCELLED` | Admin (operasional) | `POST /admin/loans/{id}/cancel`, hanya jika pencairan gagal |
| `APPROVED` (pendanaan) | Worker | event `LoanApproved`: cocokkan lender institusi (`lender_id`, `funded_at`), lalu minta pencairan dari escrow |
| `APPROVED` → `DISBURSED` | Payment gateway | `POST /webhooks/payment-gateway` (`DISBURSEMENT`, `SUCCESS`) → jadwal cicilan dibuat. `FAILED` → retry 3x, lalu ditangani operasional (status tetap `APPROVED`) |
| `DISBURSED` → `PAID_OFF` | Payment gateway | webhook `REPAYMENT` untuk cicilan terakhir |

Setiap transisi menulis `loan_status_histories` dan event ke `outbox_events` dalam transaksi yang sama.

## 4.7 Katalog Event (Outbox)

| Event | Diterbitkan oleh | Konsumen | Efek |
|-------|------------------|----------|------|
| `OtpRequested` | Auth | Notification | Kirim OTP via email / SMS |
| `KycSubmitted` | User & KYC | Worker e-KYC | Verifikasi ke e-KYC provider |
| `KycVerified`, `KycRejected` | User & KYC | Notification | Push + email status KYC |
| `LoanSubmitted` | Loan | Scoring | Cek biro kredit, hitung skor, putuskan |
| `LoanApproved` | Loan | Notification, Loan (worker pendanaan) | Email + SMS + push; cocokkan lender, lalu minta pencairan dari escrow |
| `LoanRejected` | Loan | Notification | Email + push dengan alasan |
| `LoanManualReview` | Loan | Notification | Push "sedang ditinjau" |
| `InstallmentDueSoon` | Scheduler harian | Notification | Pengingat H-3 jatuh tempo |
| `PusdafilDailyReport` | Scheduler harian | Worker pelaporan | Kirim data pinjaman & pembayaran ke Pusdafil OJK |

Konsumen bersifat idempoten (menyimpan `event_id` yang sudah diproses), karena RabbitMQ menjamin *at-least-once delivery*.

## 4.8 Rate Limit

| Endpoint | Batas |
|----------|-------|
| `POST /auth/login` | 5 / menit per identifier, 20 / menit per IP |
| `POST /auth/otp/send` | 1 / 60 detik, 5 / jam per nomor/email |
| `POST /auth/otp/verify` | 3 percobaan salah per OTP, lalu OTP hangus |
| `POST /auth/register`, `/auth/password/forgot` | 5 / jam per IP |
| Endpoint lain (terautentikasi) | 120 / menit per user |
