# 1. High Level Design Architecture

## 1.1 System Context

Gambaran sistem dari luar: siapa yang memakai dan sistem eksternal apa saja yang terlibat.

```mermaid
flowchart LR
    user(["👤 Peminjam<br/>(Mobile App)"])
    analyst(["👤 Analis Kredit / Admin<br/>(Back-office Web)"])

    system["<b>Sistem Pinjaman Online PT. XYZ</b><br/>Registrasi, KYC, pengajuan,<br/>scoring, tagihan, notifikasi"]

    ekyc["e-KYC Provider<br/>(verifikasi NIK Dukcapil<br/>& face match)"]
    bureau["Biro Kredit / SLIK OJK"]
    email["Email Provider"]
    sms["SMS / WhatsApp Gateway"]
    push["FCM / APNs<br/>(Push Notification)"]
    pay["Payment Gateway<br/>(pencairan & pembayaran)"]

    user -- "HTTPS / REST" --> system
    analyst -- "HTTPS / REST" --> system
    system --> ekyc
    system --> bureau
    system --> email
    system --> sms
    system --> push
    system <--> pay
```

## 1.2 Container Diagram

```mermaid
flowchart LR
    subgraph clients["Clients"]
        mobile["📱 Mobile App<br/><i>Flutter</i>"]
        web["🖥️ Back-office Web<br/><i>React SPA</i>"]
    end

    waf["WAF +<br/>Load Balancer"]

    subgraph app["Go Modular Monolith"]
        api["<b>API Server</b><br/>Auth · User & KYC<br/>Loan · Scoring<br/>Notification · Admin"]
        mq[["RabbitMQ<br/><i>event & job queue</i>"]]
        worker["<b>Worker</b><br/>scoring, notifikasi,<br/>scheduler tagihan"]
        api -- "publish<br/>(outbox)" --> mq -- "consume" --> worker
    end

    subgraph data["Data Stores"]
        pg[("PostgreSQL<br/><i>primary + replica</i>")]
        redis[("Redis<br/><i>OTP, rate limit,<br/>token denylist</i>")]
        s3[("Object Storage<br/><i>KTP & selfie,<br/>private + SSE</i>")]
    end

    subgraph ext["External Services"]
        ekyc["e-KYC Provider"]
        bureau["Biro Kredit"]
        notif["Email · SMS/WA<br/>FCM/APNs"]
        pay["Payment Gateway"]
    end

    mobile --> waf
    web --> waf
    waf --> api
    mobile -. "presigned URL" .-> s3
    api --> pg
    api --> redis
    api --> s3
    worker --> pg
    worker --> ekyc
    worker --> bureau
    worker --> notif
    worker <--> pay
```

### Tanggung Jawab Tiap Container

| Container | Tanggung jawab |
|-----------|----------------|
| **Mobile App** | UI peminjam, validasi input di sisi client, secure storage untuk token, prompt biometric, upload foto langsung ke object storage. |
| **Back-office Web** | Antrean manual review, verifikasi KYC manual, melihat detail peminjam. Akses dibatasi per peran (RBAC). |
| **WAF + Load Balancer** | TLS termination, proteksi OWASP (SQLi, XSS), rate limiting per IP, membagi beban ke instance API. |
| **API Server** | Semua endpoint REST. Stateless, jadi bisa di-scale horizontal. Menjalankan logika sinkron: validasi, simpan data, cek aturan satu pinjaman aktif. |
| **Worker** | Pekerjaan yang lambat atau bergantung pada pihak ketiga: scoring, panggilan e-KYC & biro kredit, kirim email/SMS/push, job harian (pengingat jatuh tempo). Ada retry dengan exponential backoff dan dead-letter queue. |
| **PostgreSQL** | Sumber data utama (users, loans, installments, dst.). Read replica untuk query dashboard dan laporan. |
| **Redis** | Data berumur pendek: kode OTP (TTL 5 menit), counter rate limit & percobaan login, denylist token yang di-logout. |
| **Object Storage** | Foto selfie dan KTP. Bucket private; client hanya mendapat presigned URL berumur 5 menit. |
| **RabbitMQ** | Memisahkan request user dari proses lambat. Event ditulis ke tabel `outbox` dalam transaksi yang sama dengan perubahan data, lalu diteruskan ke queue (transactional outbox), jadi event tidak hilang walau broker sedang down. |

## 1.3 Modul Backend

```mermaid
flowchart LR
    auth["<b>Auth</b><br/>login, token, OTP,<br/>device & biometric"]
    user["<b>User & KYC</b><br/>profil, dokumen,<br/>status KYC"]
    loan["<b>Loan</b><br/>simulasi, pengajuan,<br/>jadwal cicilan, tagihan"]
    scoring["<b>Scoring</b><br/>hard rule, skor,<br/>keputusan"]
    notif["<b>Notification</b><br/>template, channel,<br/>riwayat kirim"]
    admin["<b>Admin</b><br/>manual review,<br/>RBAC, audit"]

    loan -- "cek KYC" --> user
    loan -- "LoanSubmitted" --> scoring
    scoring -- "LoanDecided" --> loan
    loan -- "LoanApproved / Rejected" --> notif
    user -- "KycVerified / Rejected" --> notif
    admin -- "keputusan manual" --> loan
    admin -- "verifikasi manual" --> user
    auth -. "identitas user" .-> user
```

Aturan antar modul:
- Tiap modul memiliki tabelnya sendiri; modul lain tidak boleh query tabel itu langsung, hanya lewat interface Go modul pemiliknya.
- Komunikasi yang tidak perlu hasil langsung memakai event (garis berlabel event di atas).
- Dengan batas seperti ini, modul yang bebannya berbeda (misalnya Notification atau Scoring) bisa dipecah jadi service sendiri nanti tanpa menulis ulang.

### Kenapa Modular Monolith, Bukan Microservices?

| Pertimbangan | Modular monolith | Microservices |
|--------------|------------------|---------------|
| Konsistensi data (aturan satu pinjaman aktif, approve + buat jadwal cicilan) | Cukup satu transaksi database | Perlu saga / distributed transaction |
| Ukuran tim di fase awal | Cocok untuk 1–2 tim | Butuh tim platform & DevOps yang matang |
| Biaya operasional | Satu pipeline deploy, satu service yang dimonitor | Banyak service, service mesh, tracing lintas service |
| Skalabilitas | API dan Worker di-scale terpisah; sudah cukup untuk ratusan ribu user | Lebih granular, tapi belum dibutuhkan |
| Jalur evolusi | Modul bisa diekstrak jadi service saat ada kebutuhan nyata | — |

## 1.4 Tech Stack

| Layer | Teknologi | Alasan |
|-------|-----------|--------|
| Mobile | Flutter (Dart), state management Bloc, `local_auth`, `flutter_secure_storage` | Satu codebase Android & iOS; plugin biometric dan secure storage sudah matang. |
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

```mermaid
flowchart TB
    ui["<b>Presentation</b><br/>Screen & Widget"]
    bloc["<b>State</b><br/>Bloc / Cubit per fitur"]
    domain["<b>Domain</b><br/>Use case & entity"]
    repo["<b>Data</b><br/>Repository"]
    remote["API Client<br/><i>Dio + interceptor token</i>"]
    local["Local Storage<br/><i>secure storage (token),<br/>cache dashboard</i>"]
    platform["Platform<br/><i>biometric, kamera,<br/>push notification</i>"]

    ui --> bloc --> domain --> repo
    repo --> remote
    repo --> local
    domain --> platform
```

Kode dikelompokkan per fitur (`auth`, `registration`, `dashboard`, `loan`, `profile`), masing-masing dengan lapisan di atas. Interceptor HTTP otomatis memperbarui access token yang kedaluwarsa memakai refresh token.

## 1.6 Keamanan

| Area | Kontrol |
|------|---------|
| Transport | TLS 1.2+ di semua koneksi; certificate pinning di mobile app. |
| Autentikasi | Password di-hash dengan **Argon2id**. Access token JWT berumur 15 menit; refresh token opaque berumur 30 hari, dirotasi setiap dipakai, disimpan sebagai hash di DB dan terikat ke `device_id`. |
| Biometric | Biometric hanya membuka refresh token di Keystore/Keychain (key dengan flag *user authentication required*). Server cukup tahu bahwa device tersebut mengaktifkan biometric; data sidik jari/wajah tidak pernah keluar dari perangkat. |
| OTP & brute force | OTP 6 digit, TTL 5 menit, maks. 3x salah; resend dibatasi 1x per 60 detik. Login dikunci 30 menit setelah 5x salah. |
| Data pribadi | Enkripsi at-rest di DB dan object storage. Kolom NIK dienkripsi di level aplikasi (AES-256-GCM) dan disimpan juga sebagai hash (HMAC) untuk cek keunikan. NIK ditampilkan termasking di semua UI. |
| File KTP & selfie | Bucket private; upload & download hanya via presigned URL 5 menit; validasi tipe file dan ukuran di server. |
| Otorisasi | Peminjam hanya bisa mengakses datanya sendiri (cek kepemilikan di setiap query). Back-office memakai RBAC (`ANALYST`, `ADMIN`) dan setiap akses ke data pribadi dicatat di audit log. |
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
