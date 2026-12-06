# 1. High Level Design Architecture

## 1.1 System Context

Gambaran sistem dari luar: siapa yang memakai dan sistem eksternal apa saja yang terlibat.

![System context diagram](diagrams/01-system-context.png)

*Source: [`01-system-context.html`](diagrams/01-system-context.html) (stack-diagram).*

## 1.2 Container Diagram

![Container diagram](diagrams/01-architecture-stack.png)

*Dibuat dengan [stack-diagram](https://github.com/caru-ini/stack-diagram) memakai logo resmi. Source-nya [`01-architecture-stack.html`](diagrams/01-architecture-stack.html), satu file self-contained yang bisa dibuka langsung di browser.*

### Tanggung Jawab Tiap Container

| Container | Tanggung jawab |
|-----------|----------------|
| **Mobile App** | UI peminjam, validasi input di sisi client, secure storage untuk token, prompt biometrik, upload foto langsung ke object storage. |
| **Back-office Web** | Antrean manual review, verifikasi KYC manual, melihat detail peminjam, membatalkan pinjaman yang gagal dicairkan. **Tidak diekspos ke internet**: hanya bisa diakses lewat VPN / jaringan kantor, login dengan SSO perusahaan (OIDC) + MFA, dan dibatasi per peran (RBAC). |
| **WAF + Load Balancer** | Pintu masuk publik untuk mobile app dan webhook payment gateway: TLS termination, proteksi OWASP (SQLi, XSS), rate limiting per IP, membagi beban ke instance API. |
| **API Server** | Semua endpoint REST. Stateless, jadi bisa di-scale horizontal. Menjalankan logika sinkron: validasi, simpan data, cek aturan satu pinjaman aktif. |
| **Worker** | Pekerjaan yang lambat atau bergantung pada pihak ketiga: scoring, panggilan e-KYC, FDC & biro kredit, pencocokan pendanaan ke lender, permintaan pencairan dari escrow, kirim email/SMS/push, job harian (pengingat jatuh tempo, pelaporan Pusdafil). Ada retry dengan exponential backoff dan dead-letter queue. |
| **PostgreSQL** | Sumber data utama (users, loans, installments, dst.). Read replica untuk query dashboard dan laporan. |
| **Redis** | Data berumur pendek: kode OTP (TTL 5 menit), counter rate limit & percobaan login, denylist token yang di-logout. |
| **Object Storage** | Foto selfie dan KTP. Bucket private; client hanya mendapat presigned URL berumur 5 menit. |
| **RabbitMQ** | Memisahkan request user dari proses lambat. Event ditulis ke tabel `outbox` dalam transaksi yang sama dengan perubahan data, lalu diteruskan ke queue (transactional outbox), jadi event tidak hilang walau broker sedang down. |

## 1.3 Modul Backend

![Modul backend dan event antar modul](diagrams/01-backend-modules.drawio.svg)

Aturan antar modul:
- Tiap modul memiliki tabelnya sendiri; modul lain tidak boleh query tabel itu langsung, hanya lewat interface Go modul pemiliknya.
- Komunikasi yang tidak perlu hasil langsung memakai event (garis berlabel event di atas).
- Dengan batas seperti ini, modul yang bebannya berbeda (misalnya Notification atau Scoring) bisa dipecah jadi service sendiri nanti tanpa menulis ulang.

### Kenapa Modular Monolith, Bukan Microservices?

| Pertimbangan | Modular monolith | Microservices |
|--------------|------------------|---------------|
| Konsistensi data (aturan satu pinjaman aktif, pencairan + buat jadwal cicilan) | Cukup satu transaksi database | Perlu saga / distributed transaction |
| Ukuran tim di fase awal | Cocok untuk 1–2 tim | Butuh tim platform & DevOps yang matang |
| Biaya operasional | Satu pipeline deploy, satu service yang dimonitor | Banyak service, service mesh, tracing lintas service |
| Skalabilitas | API dan Worker di-scale terpisah; sudah cukup untuk ratusan ribu user | Lebih granular, tapi belum dibutuhkan |
| Jalur evolusi | Modul bisa diekstrak jadi service saat ada kebutuhan nyata | — |

## 1.4 Tech Stack

| Layer | Teknologi | Alasan |
|-------|-----------|--------|
| Mobile | Flutter (Dart), state management Bloc, `local_auth`, `flutter_secure_storage` | Satu codebase Android & iOS; plugin biometrik dan secure storage sudah matang. |
| Back-office | React + TypeScript | Ekosistem komponen tabel/form untuk aplikasi internal. |
| Backend | Go | Performa tinggi, konsumsi memori kecil, concurrency bawaan untuk worker. |
| Database | PostgreSQL 16 | ACID untuk data keuangan; partial unique index untuk aturan satu pinjaman aktif; `NUMERIC` untuk nominal uang. |
| Cache | Redis | OTP, rate limit, denylist token. |
| Queue | RabbitMQ | Retry, dead-letter queue, delayed message untuk pengingat. |
| Storage | S3-compatible object storage | Murah untuk file, mendukung presigned URL dan enkripsi at-rest. |
| Infrastruktur | Container di Kubernetes (managed), region **Jakarta** | Data pribadi dan transaksi wajib disimpan di Indonesia (regulasi OJK & PP 71/2019). |
| Observability | OpenTelemetry → Prometheus/Grafana (metrik), Loki (log), Tempo (tracing); Sentry/Crashlytics di mobile | Memantau latensi, error rate, dan kegagalan job. |
| CI/CD | GitHub Actions → registry → deploy rolling ke Kubernetes | Test, lint, dan security scan di setiap PR. |

## 1.5 Arsitektur Mobile App

![Layer arsitektur mobile app](diagrams/01-mobile-layers.drawio.svg)

Kode dikelompokkan per fitur (`auth`, `registration`, `dashboard`, `loan`, `profile`), masing-masing dengan lapisan di atas. Interceptor HTTP otomatis memperbarui access token yang kedaluwarsa memakai refresh token.

## 1.6 Keamanan

| Area | Kontrol |
|------|---------|
| Transport | TLS 1.2+ di semua koneksi; certificate pinning di mobile app. |
| Autentikasi | Password di-hash dengan **Argon2id**. Access token JWT berumur 15 menit; refresh token opaque berumur 30 hari, dirotasi setiap dipakai, disimpan sebagai hash di DB dan terikat ke `device_id`. |
| Biometrik | Saat biometrik diaktifkan, app membuat **key pair asimetris** di Keystore/Keychain; private key diberi flag *user authentication required*. Refresh token dienkripsi dengan public key (tanpa prompt), sehingga token hasil rotasi bisa disimpan diam-diam setiap kali refresh; dekripsi dengan private key hanya bisa setelah verifikasi biometrik. Server cukup tahu bahwa device tersebut mengaktifkan biometrik; data sidik jari/wajah tidak pernah keluar dari perangkat. |
| OTP & brute force | OTP 6 digit, TTL 5 menit, maks. 3x salah; resend dibatasi 1x per 60 detik. Login dikunci 30 menit setelah 5x salah. |
| Data pribadi | Enkripsi at-rest di DB dan object storage. Kolom NIK dienkripsi di level aplikasi (AES-256-GCM) dan disimpan juga sebagai hash (HMAC) untuk cek keunikan. NIK ditampilkan termasking di semua UI. |
| File KTP & selfie | Bucket private; upload & download hanya via presigned URL 5 menit; validasi tipe file dan ukuran di server. |
| Otorisasi | Peminjam hanya bisa mengakses datanya sendiri (cek kepemilikan di setiap query). Back-office memakai RBAC (`ANALYST`, `ADMIN`) dan setiap akses ke data pribadi dicatat di audit log. |
| Back-office | Hanya dari jaringan internal / VPN; token diterbitkan IdP perusahaan (OIDC) setelah SSO + MFA; sesi berakhir otomatis setelah 15 menit tidak aktif. |
| API | Rate limit per user & per IP, header `Idempotency-Key` untuk pengajuan pinjaman, validasi input di semua endpoint. |
| Mobile | Deteksi root/jailbreak, blokir screenshot di layar sensitif (KTP, data diri), obfuscation build release. Mengacu ke OWASP MASVS. |

## 1.7 Non-Functional Requirements

| Aspek | Target |
|-------|--------|
| Availability | 99,5% per bulan (API & database multi-AZ) |
| Latensi | p95 < 500 ms untuk endpoint sinkron |
| Waktu keputusan pinjaman | Auto-scoring < 1 menit; manual review ≤ 1×24 jam |
| Notifikasi | Terkirim < 1 menit setelah approval; retry s.d. 5x |
| Backup | Backup harian + point-in-time recovery; RPO 15 menit, RTO 4 jam |
| Skalabilitas | API dan Worker stateless, autoscale berdasarkan CPU dan panjang antrean |
| Retensi data | Data pinjaman & KYC disimpan sesuai ketentuan OJK; data user yang ditolak/menutup akun dihapus atau dianonimkan sesuai UU PDP |
