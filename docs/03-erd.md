# 3. Entity Relationship Diagram

- **Source**: [`erd/schema.dbml`](erd/schema.dbml) (DBML). Paste isinya ke [dbdiagram.io](https://dbdiagram.io) untuk melihat versi interaktifnya.
- **Diagram online**: [dbdiagram.io — ERD Aplikasi Pinjaman Online](https://dbdiagram.io/d/ERD-Aplikasi-Pinjaman-Online-6a3a9339d0074fe75d065934)
- **Database**: PostgreSQL 16

![ERD](diagrams/03-erd.svg)

## 3.1 Pengelompokan Tabel per Modul

Setiap tabel dimiliki oleh satu modul backend (lihat [1.3 Modul Backend](01-architecture.md#13-modul-backend)). Modul lain tidak boleh menulis ke tabel itu secara langsung.

| Modul | Tabel |
|-------|-------|
| Auth | `users`, `devices`, `refresh_tokens`, `consents` |
| User & KYC | `user_profiles`, `kyc_documents`, `kyc_verifications`, `bank_accounts` |
| Loan | `loan_products`, `lenders`, `loans`, `loan_status_histories`, `installments`, `payments` |
| Scoring | `credit_assessments` |
| Notification | `notifications` |
| Admin & pendukung | `admin_users`, `audit_logs`, `outbox_events` |

Kode OTP dan counter rate limit tidak disimpan di PostgreSQL, melainkan di Redis dengan TTL (lihat [1.2](01-architecture.md#12-container-diagram)).

## 3.2 Relasi Utama

| Relasi | Kardinalitas | Keterangan |
|--------|--------------|------------|
| `users` → `user_profiles` | 1 : 1 | Data diri & KYC dipisah dari `users` supaya kolom sensitif (NIK, penghasilan) terisolasi. |
| `users` → `kyc_documents` | 1 : N | Foto KTP dan selfie; upload ulang saat KYC ditolak menambah baris baru. |
| `users` → `kyc_verifications` | 1 : N | Riwayat verifikasi; status terakhir disalin ke `users.kyc_status`. |
| `users` → `bank_accounts` | 1 : N | Rekening tujuan pencairan. |
| `users` → `loans` | 1 : N | Riwayat pinjaman. **Maksimal 1 pinjaman aktif** (lihat 3.4). |
| `loan_products` → `loans` | 1 : N | Parameter produk (limit, tenor, bunga). |
| `lenders` → `loans` | 1 : N (opsional) | Pemberi dana tiap pinjaman; kosong sampai pendanaan dicocokkan. |
| `loans` → `credit_assessments` | 1 : 1 | Hasil scoring per pengajuan. |
| `loans` → `installments` | 1 : N | Jadwal cicilan, dibuat saat dana cair (`DISBURSED`) sehingga jatuh tempo pertama dihitung dari tanggal pencairan sebenarnya. |
| `installments` → `payments` | 1 : N | Satu cicilan bisa dibayar lebih dari sekali (bayar sebagian). |
| `loans` → `loan_status_histories` | 1 : N | Jejak setiap perubahan status (audit). |
| `users` → `devices` → `refresh_tokens` | 1 : N : N | Token terikat ke perangkat; logout satu perangkat tidak memengaruhi perangkat lain. |
| `users` / `loans` → `notifications` | 1 : N | Riwayat pengiriman email, SMS, WhatsApp (cadangan SMS), dan push. `loan_id` opsional. |
| `admin_users` → `kyc_verifications` | 1 : N (opsional) | Analis yang memverifikasi KYC secara manual. |

## 3.3 Data Dictionary

Tipe data lengkap tiap kolom ada di diagram dan file DBML. Tabel di bawah menjelaskan fungsi tiap tabel dan kolom yang perlu penjelasan.

### Auth

| Tabel | Fungsi | Kolom penting |
|-------|--------|---------------|
| `users` | Akun peminjam. | `email`, `phone_number` (E.164) unik; `password_hash` (Argon2id); `email_verified_at` / `phone_verified_at` terisi setelah OTP; `kyc_status` salinan status KYC terakhir supaya cek "boleh mengajukan?" tidak perlu join; `failed_login_count` + `locked_until` untuk penguncian setelah 5x salah password. |
| `devices` | Perangkat yang pernah login. | `device_id` dibuat app saat install; `push_token` untuk FCM/APNs; `biometric_enabled` menandai perangkat yang mengaktifkan login biometrik. Unik per (`user_id`, `device_id`). |
| `refresh_tokens` | Refresh token per perangkat. | Hanya `token_hash` (SHA-256) yang disimpan; `replaced_by` menautkan ke token pengganti saat rotasi. Jika token lama dipakai lagi (indikasi pencurian), seluruh rantai token perangkat itu dicabut. |
| `consents` | Persetujuan syarat & ketentuan, kebijakan privasi, dan pemrosesan data (UU PDP). | `consent_type`, `version`, `agreed_at`, `ip_address`. |

### User & KYC

| Tabel | Fungsi | Kolom penting |
|-------|--------|---------------|
| `user_profiles` | Data diri sesuai KTP. | `nik_encrypted` (AES-256-GCM) untuk ditampilkan/diverifikasi; `nik_hash` (HMAC-SHA256) unik untuk mencegah satu NIK dipakai dua akun tanpa perlu mendekripsi; `monthly_income` dipakai rule cicilan ≤ 30% penghasilan. |
| `kyc_documents` | Metadata file KTP & selfie. | `object_key` = path di object storage (file tidak disimpan di DB); `mime_type`, `size_bytes` untuk validasi. |
| `kyc_verifications` | Riwayat proses verifikasi identitas. | `method` `AUTO` (e-KYC provider) atau `MANUAL`; `face_match_score`; `reviewed_by` diisi jika manual; `rejection_reason` ditampilkan ke user; `documents_to_resubmit` menentukan layar yang harus diulang (R03/R04/R05). |
| `bank_accounts` | Rekening pencairan. | Nomor rekening dienkripsi; `account_number_last4` untuk tampilan termasking; `is_verified` setelah nama pemilik dicocokkan lewat inquiry bank. |

### Loan

| Tabel | Fungsi | Kolom penting |
|-------|--------|---------------|
| `loan_products` | Parameter produk pinjaman. | `min_amount` 1.000.000, `max_amount` 12.000.000, `amount_step` 100.000, tenor 1–12 bulan, `monthly_interest_rate`. Mengubah aturan bisnis cukup dengan mengubah data, tanpa deploy. |
| `lenders` | Pemberi dana (P2P lending). | Fokus desain ini lender institusi (`lender_type = INSTITUTION`); `funding_quota` berkurang setiap pinjaman didanai. |
| `loans` | Pengajuan & pinjaman. | `loan_number` untuk ditampilkan ke user; `monthly_interest_rate` adalah **snapshot** saat pengajuan, supaya perubahan bunga produk tidak mengubah pinjaman yang sudah berjalan; `monthly_installment` dan `total_repayment` dihitung saat pengajuan; `idempotency_key` mencegah pengajuan ganda saat user menekan tombol dua kali atau koneksi retry; `agreement_version` mencatat versi perjanjian pinjaman yang disetujui; `disbursement_ref` (unik) menyimpan referensi pencairan dari payment gateway; `lender_id` + `funded_at` diisi saat pendanaan dicocokkan setelah `APPROVED`. |
| `loan_status_histories` | Jejak perubahan status. | `from_status` → `to_status`, siapa pelakunya (`actor_type` + `actor_id`), dan alasannya. |
| `installments` | Jadwal cicilan bulanan. | `installment_no` 1..tenor; `due_date`; `amount_due` = pokok + bunga; `amount_paid` bertambah setiap pembayaran; status `UNPAID` → `PAID`, atau `OVERDUE` oleh job harian jika lewat jatuh tempo. |
| `payments` | Pembayaran dari payment gateway. | `gateway_ref` unik supaya callback gateway yang terkirim dua kali tidak tercatat ganda. |

### Scoring, Notification, Admin & Pendukung

| Tabel | Fungsi | Kolom penting |
|-------|--------|---------------|
| `credit_assessments` | Hasil scoring per pengajuan. | `score` 0–100; `decision`; `rule_results` (JSONB) menyimpan hasil tiap rule supaya keputusan bisa dijelaskan ke user maupun auditor; `ruleset_version`. |
| `notifications` | Log pengiriman notifikasi sekaligus inbox (T02). | `channel`, `template_code`, `status`, `attempt_count` untuk retry; `recipient` disimpan apa adanya saat dikirim, karena email/HP user bisa berubah. Baris `PUSH` juga menyimpan `title`, `body`, `deep_link`, dan `read_at`, sehingga `GET /notifications` cukup membaca baris `PUSH`. |
| `admin_users` | Akun back-office. | `role` `ANALYST` (review pinjaman & KYC) atau `ADMIN`. |
| `audit_logs` | Catatan akses & aksi sensitif. | Contoh `action`: `VIEW_KTP`, `APPROVE_LOAN`. Append-only. |
| `outbox_events` | Transactional outbox. | Ditulis dalam transaksi yang sama dengan perubahan data; worker mengirimnya ke RabbitMQ lalu mengisi `published_at`. |

## 3.4 Constraint Penting

DBML tidak bisa menuliskan partial index dan CHECK constraint, jadi keduanya didefinisikan di migration SQL:

```sql
-- BR-16: satu user hanya boleh punya satu pinjaman aktif.
-- Request ganda yang lolos pengecekan aplikasi secara bersamaan tetap ditolak DB (unique violation → HTTP 409).
CREATE UNIQUE INDEX uq_loans_one_active_per_user
    ON loans (user_id)
    WHERE status IN ('SUBMITTED', 'MANUAL_REVIEW', 'APPROVED', 'DISBURSED');

-- BR-09 & BR-10: batas atas kebijakan/regulasi sebagai pengaman terakhir. Nilai operasional tetap diatur di
-- loan_products (BR-11) dan boleh diubah tanpa deploy selama masih di dalam batas ini; menaikkan batas atasnya
-- sengaja harus lewat migration karena perubahan limit pinjaman butuh persetujuan risk & compliance.
ALTER TABLE loans
    ADD CONSTRAINT ck_loans_amount CHECK (amount BETWEEN 1000000 AND 12000000 AND amount % 100000 = 0),
    ADD CONSTRAINT ck_loans_tenor  CHECK (tenor_months BETWEEN 1 AND 12);

ALTER TABLE installments
    ADD CONSTRAINT ck_installments_paid CHECK (amount_paid BETWEEN 0 AND amount_due);
```

## 3.5 Query untuk Dashboard (US-03)

Sisa utang dan tagihan bulan berjalan tidak disimpan sebagai kolom, melainkan dihitung dari `installments`, supaya tidak ada data turunan yang bisa tidak sinkron.

```sql
-- Sisa utang: total cicilan yang belum dibayar dari pinjaman aktif
SELECT COALESCE(SUM(i.amount_due - i.amount_paid), 0) AS outstanding_amount
FROM installments i
JOIN loans l ON l.id = i.loan_id
WHERE l.user_id = $1
  AND l.status = 'DISBURSED'
  AND i.status <> 'PAID';

-- Tagihan berikutnya: cicilan belum lunas dengan jatuh tempo paling dekat
SELECT i.installment_no, i.due_date, i.amount_due - i.amount_paid AS amount, i.status
FROM installments i
JOIN loans l ON l.id = i.loan_id
WHERE l.user_id = $1
  AND l.status = 'DISBURSED'
  AND i.status <> 'PAID'
ORDER BY i.due_date
LIMIT 1;
```

## 3.6 Catatan Desain

- **Uang** memakai `numeric(15,2)`, tidak pernah `float`, supaya tidak ada error pembulatan.
- **Primary key** memakai UUID (v7, urut waktu) agar ID tidak bisa ditebak dari URL dan tetap ramah index. Tabel log bervolume tinggi (`audit_logs`, `outbox_events`, `loan_status_histories`) memakai `bigint` identity.
- **Waktu** disimpan sebagai `timestamptz` (UTC) dan ditampilkan dalam WIB di aplikasi.
- **Data pribadi** (NIK, nomor rekening) dienkripsi di level aplikasi, dan kunci enkripsinya dikelola di KMS, terpisah dari database.
- **Tanpa hard delete** untuk data pinjaman dan KYC karena kewajiban retensi; penutupan akun dilakukan dengan `users.status = CLOSED` dan anonimisasi data pribadi setelah masa retensi berakhir.
