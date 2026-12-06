# 5. Screen Behavior

Spesifikasi perilaku setiap layar pada [Screen Flow](02-screen-flow.md): komponen, validasi, state, aksi, API yang dipanggil, dan penanganan error. Kode error merujuk ke [4.3 Kode Error Bisnis](04-api-design.md#43-kode-error-bisnis).

## 5.1 Wireframe Layar Kunci

Wireframe low-fidelity untuk sembilan tampilan inti, termasuk variasi Beranda tanpa pinjaman dan kedua hasil pengajuan (L05 / L06). Warna dan tipografi final mengikuti design system terpisah.

![Wireframe layar kunci](diagrams/05-wireframes.drawio.svg)

## 5.2 Aturan Umum (Berlaku di Semua Layar)

### Input & Validasi

- Validasi format dijalankan saat field kehilangan fokus (*on blur*) dan diulang saat tombol utama ditekan. Pesan error tampil di bawah field, berwarna merah, dan field pertama yang salah otomatis di-scroll dan difokuskan.
- Tombol utama aktif setelah semua field wajib terisi. Validasi server tetap berlaku; error `422` dari server dipetakan ke field berdasarkan `errors[].field`.
- Keyboard menyesuaikan tipe field: numerik untuk NIK, nomor HP, OTP, nominal, dan nomor rekening; email untuk email.
- Nominal uang selalu diformat `Rp 12.000.000` (titik pemisah ribuan), tanggal `5 Feb 2027`.

### Loading, Error, dan Offline

| Situasi | Perilaku |
|---------|----------|
| Memuat data layar | Skeleton sesuai bentuk konten (bukan spinner layar penuh) |
| Mengirim data | Tombol menampilkan spinner dan dinonaktifkan sampai ada respons, mencegah tap ganda |
| Error validasi / bisnis | Pesan di field atau dialog sesuai kode error |
| Error server (`5xx`) / timeout 15 detik | Snackbar "Terjadi gangguan, coba lagi" + tombol **Coba lagi**; data yang sudah diisi tidak hilang |
| Tidak ada koneksi | Banner "Kamu sedang offline" di atas layar; H01, T01, L07 menampilkan data cache terakhir beserta waktu pembaruannya; tombol kirim dinonaktifkan |
| Sesi berakhir (`SESSION_EXPIRED`) | Token lokal dihapus, pindah ke S03 dengan pesan "Sesi kamu berakhir, silakan masuk lagi" |

### Keamanan di Perangkat

- Layar berisi data pribadi (R03–R06, L03, L07, T03) memakai `FLAG_SECURE` (Android) / proteksi snapshot (iOS): tidak bisa di-screenshot atau direkam, dan konten disamarkan di app switcher.
- NIK dan nomor rekening selalu ditampilkan termasking (`3174**********01`, `******7890`).
- App yang berada di background lebih dari 5 menit meminta verifikasi ulang (biometrik jika aktif, atau password) saat dibuka kembali.
- Perangkat root/jailbreak atau app hasil modifikasi diblokir di S01 dengan pesan penjelasan.

### Aksesibilitas

- Area sentuh minimal 48×48 dp; teks mengikuti pengaturan ukuran font sistem tanpa terpotong.
- Semua ikon dan gambar punya label untuk screen reader; status tidak hanya dibedakan lewat warna (selalu ada teks/ikon).
- Kontras teks minimal 4,5:1.

## 5.3 Autentikasi

### S01 Splash

| | |
|-|-|
| **Tujuan** | Menentukan layar awal secepat mungkin (target < 2 detik). |
| **Saat dibuka** | 1) Cek integritas perangkat (root/jailbreak). 2) Cek versi app minimum (dari remote config). 3) Baca refresh token & status biometrik dari secure storage. |
| **Navigasi** | Perangkat tidak aman → layar blokir. Versi di bawah minimum → layar **Update Wajib** dengan tombol ke store. Ada token + biometrik aktif → S04. Ada token tanpa biometrik → S03 (identifier terisi). Tidak ada token → S02. Ada push notification yang membuka app → setelah login diteruskan ke deep link. |

### S02 Welcome

Carousel 3 slide singkat (pinjaman hingga Rp12 juta, tenor sampai 12 bulan, proses cepat), tombol **Daftar** (primary) → R01 dan **Masuk** (secondary) → S03. Tampil hanya jika belum ada sesi.

### S03 Login

| Elemen | Tipe | Aturan |
|--------|------|--------|
| Email atau nomor HP | Text | Wajib. Terdeteksi otomatis: berisi `@` → email; diawali `08`/`+62` → dinormalisasi ke `+62…` |
| Password | Password | Wajib; ikon mata untuk tampilkan/sembunyikan |
| Lupa password? | Link | → S05 |
| Masuk | Primary button | Aktif jika kedua field terisi |
| Masuk dengan Biometrik | Secondary button | Hanya tampil jika biometrik aktif di perangkat ini → S04 |
| Belum punya akun? Daftar | Link | → R01 |

**Perilaku**
- Tap **Masuk** → `POST /auth/login`. Berhasil: simpan token di secure storage; jika akun belum selesai registrasi (`GET /me` → `onboarding_step ≠ DONE`) → lanjut ke langkah tersebut; jika perangkat mendukung biometrik, belum aktif, dan belum pernah ditawarkan → R08; selain itu → H01.
- `OTP_VERIFICATION_REQUIRED` → simpan `registration_token` dari `details` → R02 (OTP sudah dikirim ulang).
- `INVALID_CREDENTIALS` → pesan umum di atas form "Email/nomor HP atau password salah" (tidak menyebut mana yang salah), field password dikosongkan.
- `ACCOUNT_LOCKED` → form dinonaktifkan dengan hitung mundur sampai `locked_until`, plus link Lupa Password.
- `RATE_LIMITED` → pesan "Terlalu banyak percobaan, coba lagi dalam N detik".

### S04 Prompt Biometrik

Dialog sistem (`BiometricPrompt` / `LocalAuthentication`) dengan judul "Masuk ke XYZ".
- Berhasil → refresh token dibuka dari Keystore → `POST /auth/token/refresh` → H01 (atau deep link tertunda).
- Batal, atau gagal 3 kali → S03.
- Biometrik di perangkat berubah (sidik jari baru ditambahkan) sehingga kunci Keystore tidak valid → hapus token lokal, nonaktifkan biometrik, S03 dengan pesan "Demi keamanan, silakan masuk dengan password."
- `SESSION_EXPIRED` dari server → S03.

### S05 Lupa Password

Tiga langkah dalam satu layar: (1) input email/nomor HP → `POST /auth/password/forgot`; (2) input OTP 6 digit; (3) password baru + konfirmasi → `POST /auth/password/reset`.
- Langkah 1 selalu menampilkan "Jika akun terdaftar, kode OTP telah dikirim" (mencegah enumerasi akun).
- Aturan password sama dengan R01. Berhasil → S03 dengan snackbar "Password berhasil diubah, silakan masuk"; semua sesi di perangkat lain otomatis keluar.

## 5.4 Registrasi & KYC

Indikator langkah "Langkah N dari 6" tampil di R01–R06. Tombol back kembali ke langkah sebelumnya tanpa menghapus isian. Data yang sudah tersimpan di server (R03 dst.) dimuat ulang jika user kembali.

### R01 Buat Akun

| Elemen | Tipe | Aturan |
|--------|------|--------|
| Nama lengkap sesuai KTP | Text | Wajib, 3–100 karakter, huruf/spasi/titik/apostrof |
| Email | Email | Wajib, format email valid |
| Nomor HP | Phone, prefix `+62` tetap | Wajib, 9–13 digit setelah `+62`, diawali `8` |
| Password | Password | Min. 8 karakter, kombinasi huruf dan angka. Indikator kekuatan password tampil saat mengetik |
| Konfirmasi password | Password | Harus sama |
| Setuju S&K dan Kebijakan Privasi | Checkbox (wajib) | Teks berisi link yang membuka dokumen di bottom sheet |
| Setuju pemrosesan data untuk penilaian kredit | Checkbox (wajib) | Persetujuan terpisah sesuai UU PDP |
| Daftar | Primary button | Aktif setelah semua valid & checkbox dicentang |

**Perilaku**: `POST /auth/register` → R02. `EMAIL_TAKEN` / `PHONE_TAKEN` → pesan di field terkait + link "Masuk ke akun ini?".

### R02 Verifikasi OTP

- Dua bagian berurutan: **Verifikasi email** lalu **Verifikasi nomor HP**, masing-masing menampilkan tujuan yang dimasking (`bu***@example.com`, `+62 812-****-7890`).
- Input 6 kotak digit; paste dan autofill SMS (SMS Retriever API / iOS one-time-code) didukung. Kode dikirim otomatis saat digit ke-6 terisi → `POST /auth/otp/verify`.
- **Kirim ulang** aktif setelah hitung mundur 60 detik → `POST /auth/otp/send`.
- `OTP_INVALID` → kotak bergetar dan dikosongkan, pesan "Kode salah, sisa N percobaan". Setelah 3x salah → "Kode sudah tidak berlaku, kirim ulang kode"; `OTP_EXPIRED` → "Kode kedaluwarsa, kirim ulang kode".
- Kedua channel terverifikasi → token disimpan → R03.
- Link "Ubah nomor/email" membuka bottom sheet untuk mengganti kontak yang salah → `PATCH /auth/register/contact` (memakai `registration_token`); status verifikasi kontak itu direset dan OTP baru dikirim.

### R03 Data Diri

| Elemen | Tipe | Aturan |
|--------|------|--------|
| NIK | Numeric, format `XXXX XXXX XXXX XXXX` | Wajib, 16 digit. Validasi lokal: kode provinsi valid dan tanggal lahir di NIK sesuai field tanggal lahir |
| Tempat lahir | Text | Wajib, maks. 50 karakter |
| Tanggal lahir | Date picker | Wajib. Usia 21–60 tahun; di luar itu: "Usia peminjam harus 21–60 tahun" |
| Jenis kelamin | Radio | Wajib (L/P) |
| Alamat sesuai KTP | Multiline | Wajib, 10–255 karakter |
| Pekerjaan | Dropdown | Wajib (Karyawan Swasta, PNS/BUMN, Wiraswasta, Profesional, Lainnya) |
| Penghasilan per bulan | Currency | Wajib, minimal Rp1.000.000 |
| Lanjut | Primary button | `PUT /me/profile` → R04 |

**Error**: `NIK_TAKEN` → pesan di field NIK + info kontak CS. `PROFILE_LOCKED` (KYC sedang diverifikasi atau sudah terverifikasi) → kembali ke H01.

### R04 Foto KTP & R05 Foto Selfie

| | R04 Foto KTP | R05 Foto Selfie |
|-|--------------|-----------------|
| Kamera | Belakang, bingkai rasio KTP | Depan, bingkai oval wajah |
| Panduan | Tidak silau, keempat sudut terlihat, tulisan terbaca | Wajah jelas tanpa masker/kacamata, cahaya cukup |
| Deteksi di perangkat | Tepi KTP terdeteksi & tidak buram → tombol jepret aktif | Liveness: instruksi kedip/menoleh, mencegah foto dari layar/cetakan |
| Setelah jepret | Preview + **Ulangi** / **Gunakan Foto** | Preview + **Ulangi** / **Gunakan Foto** |

**Perilaku**
- Izin kamera diminta saat layar dibuka; jika ditolak tampil penjelasan dan tombol ke Pengaturan. Upload dari galeri tidak disediakan (mencegah foto lama/editan).
- Foto dikompres ke JPEG ≤ 1 MB (batas server 5 MB) → `POST /me/kyc/documents/upload-url` → `PUT` ke `upload_url` dengan progress bar.
- Upload gagal → tombol **Coba lagi** tanpa harus memotret ulang. Berhasil → layar berikutnya.

### R06 Review & Kirim

- Menampilkan ringkasan data diri (NIK termasking) dan thumbnail KTP & selfie, masing-masing dengan tombol **Ubah** ke layar terkait.
- **Kirim untuk Verifikasi** → `POST /me/kyc/submit` → R07.
- `PROFILE_INCOMPLETE` / `DOCUMENT_NOT_FOUND` → dialog yang mengarahkan ke langkah yang belum lengkap.

### R07 Registrasi Berhasil

Ilustrasi sukses, teks "Data kamu sedang diverifikasi, biasanya selesai dalam beberapa menit. Kami akan mengabari lewat notifikasi." Tombol **Lanjut** → R08 (jika perangkat mendukung biometrik) atau H01. Izin push notification diminta di sini, dengan penjelasan manfaatnya.

### R08 Aktivasi Biometrik

Ditawarkan sekali setelah registrasi/login pertama jika perangkat mendukung. **Aktifkan** → prompt biometrik OS → buat kunci Keystore & enkripsi refresh token → `PUT /me/devices/current {biometric_enabled: true}` → H01. **Nanti saja** → H01 (bisa diaktifkan kemudian di T03).

## 5.5 Menu Utama

### H01 Beranda

| Elemen | Kondisi tampil | Isi |
|--------|----------------|-----|
| Sapaan | Selalu | "Halo, {nama depan}" |
| Banner status KYC | KYC `PENDING` / `REJECTED` | `PENDING`: "Data kamu sedang diverifikasi". `REJECTED`: alasan + tombol **Perbaiki Data** |
| Kartu Sisa Utang | Ada pinjaman `DISBURSED` | `outstanding_amount`, progress cicilan "ke-N dari M", nomor pinjaman → L07 |
| Kartu Tagihan Berikutnya | Ada cicilan belum lunas | Nominal, jatuh tempo, badge **H-3** (≤ 3 hari, kuning) atau **Terlambat** (merah, status `OVERDUE`); link "Lihat jadwal cicilan" → L07 |
| Kartu Status Pengajuan | Pinjaman `SUBMITTED` / `MANUAL_REVIEW` / `APPROVED` | Status + estimasi → L04 / L05 |
| Empty state | Tidak ada pinjaman aktif | Ilustrasi + "Butuh dana? Pinjam hingga Rp12.000.000 dengan tenor sampai 12 bulan"; jika pernah meminjam, tampil juga link "Lihat riwayat pinjaman" → T01 |
| Tombol Ajukan Pinjaman | Selalu | Lihat perilaku di bawah |
| Bottom navigation | Selalu | Beranda · Pinjaman · Notifikasi (badge jumlah belum dibaca) · Profil |

**Perilaku**
- Saat dibuka dan saat pull-to-refresh → `GET /dashboard`. Data disimpan sebagai cache untuk mode offline.
- Tap **Ajukan Pinjaman** → `GET /loans/eligibility`:
  - `eligible: true` → L01.
  - `KYC_NOT_VERIFIED` → M01.
  - `ACTIVE_LOAN_EXISTS` / `REAPPLY_COOLDOWN` → M02.
- Tombol sengaja tetap aktif (tidak di-disable) agar user selalu mendapat penjelasan mengapa belum bisa mengajukan.

### M01 Info Status KYC & M02 Info Belum Bisa Mengajukan

Bottom sheet modal, ditutup dengan tombol atau swipe down.

| Dialog | Kondisi | Isi | Aksi |
|--------|---------|-----|------|
| M01 | KYC `PENDING` | "Data kamu sedang diverifikasi. Kami kabari lewat notifikasi." | **Mengerti** |
| M01 | KYC `REJECTED` | Alasan penolakan dari server | **Perbaiki Data** → R03/R04/R05 sesuai `documents_to_resubmit` |
| M02 | `ACTIVE_LOAN_EXISTS` | "Kamu masih punya pinjaman yang belum lunas. Pinjaman baru bisa diajukan setelah pinjaman ini lunas." | **Lihat Pinjaman** → L07 |
| M02 | `REAPPLY_COOLDOWN` | "Kamu bisa mengajukan lagi mulai {reapply_at}." | **Mengerti** |

### T01 Riwayat Pinjaman

Daftar kartu pinjaman (nomor, nominal, tenor, tanggal, badge status berwarna + teks), terbaru di atas, dengan infinite scroll (`GET /loans`, cursor). Tab filter **Aktif** / **Selesai**. Empty state: "Belum ada pinjaman". Tap kartu → L04 jika masih diproses (`SUBMITTED` / `MANUAL_REVIEW`), L06 jika `REJECTED`, selain itu L07.

### T02 Notifikasi

Daftar notifikasi (`GET /notifications`); yang belum dibaca bertanda titik dan teks tebal. Tap → `POST /notifications/{id}/read` lalu buka `deep_link` (misalnya L05). Pull-to-refresh; empty state "Belum ada notifikasi".

### T03 Profil & Pengaturan

Berisi: nama, email, nomor HP, NIK termasking, badge status KYC; **Rekening Saya** (daftar + tambah → L02); toggle **Login dengan Biometrik** (aktif → alur R08; nonaktif → hapus kunci Keystore + `PUT /me/devices/current {biometric_enabled: false}`); **Ubah Password** (password lama + baru → `PUT /me/password`; sesi di perangkat lain otomatis keluar); **Bantuan & Kontak CS**; **Syarat & Ketentuan**, **Kebijakan Privasi**; versi app; **Keluar** (dialog konfirmasi → `POST /auth/logout` → hapus data lokal → S03). Data diri tidak dapat diubah dari app setelah KYC `VERIFIED`; perubahan melalui CS.

## 5.6 Pinjaman

### L01 Ajukan Pinjaman

| Elemen | Tipe | Aturan |
|--------|------|--------|
| Nominal | Slider + angka besar yang bisa di-tap untuk diketik | Rp1.000.000 – Rp12.000.000, kelipatan Rp100.000 (batas dari `product` pada eligibility). Ketikan dibulatkan ke kelipatan terdekat dengan pesan singkat |
| Tenor | Chip 3 / 6 / 9 / 12 bulan + pilihan lain 1–12 bulan | Default 12 bulan |
| Kartu simulasi | Read-only, diperbarui real-time | Cicilan per bulan, bunga per bulan (flat), total pengembalian. Dihitung lokal dengan rumus yang sama dengan server (0.4) |
| Tujuan pinjaman | Dropdown | Wajib: Pendidikan, Kesehatan, Modal usaha, Renovasi rumah, Elektronik, Lainnya |
| Rekening pencairan | Selector | Wajib. Default rekening terverifikasi terakhir; jika belum ada → tombol **Tambah Rekening** → L02 |
| Lanjut | Primary button | `POST /loans/simulate` (memastikan angka sama dengan server) → L03 |

**Perilaku**
- Jika cicilan melebihi `max_recommended_installment` dari eligibility (30% penghasilan), kartu simulasi berubah merah dengan pesan "Cicilan melebihi 30% penghasilanmu. Kurangi nominal atau pilih tenor lebih panjang." dan tombol **Lanjut** dinonaktifkan. Aturan ini adalah hard rule scoring (0.3), sehingga pengajuan pasti ditolak dan user terkena masa jeda 30 hari (BR-18); memblokirnya di L01 mencegah hal itu.
- Kembali dari L03 mempertahankan semua isian.

### L02 Tambah Rekening

| Elemen | Tipe | Aturan |
|--------|------|--------|
| Bank | Searchable list (`GET /banks`) | Wajib |
| Nomor rekening | Numeric | Wajib, 6–20 digit |
| Nama pemilik | Read-only | Terisi dari hasil pengecekan bank |
| Simpan | Primary button | `POST /me/bank-accounts` |

**Perilaku**: Selama pengecekan ke bank tampil loading "Memeriksa rekening…". Berhasil → nama pemilik ditampilkan, kembali ke L01 dengan rekening terpilih. `BANK_ACCOUNT_INVALID` → pesan di field nomor rekening. `ACCOUNT_NAME_MISMATCH` → "Nama pemilik rekening harus sama dengan nama di KTP".

### L03 Konfirmasi

| Elemen | Aturan |
|--------|--------|
| Ringkasan | Nominal, tenor, bunga, cicilan per bulan, total pengembalian, perkiraan jatuh tempo pertama, rekening (termasking), tujuan |
| Link Perjanjian Pinjam Meminjam, Perjanjian Layanan & Ringkasan Biaya | Membuka dokumen di bottom sheet (P2P lending: perjanjian dengan pemberi dana dan dengan PT. XYZ, lihat 0.7); versi dokumen dikirim sebagai `agreement_version` |
| Checkbox persetujuan | Wajib dicentang |
| Ajukan Sekarang | Aktif setelah checkbox dicentang |

**Perilaku**
- Tap **Ajukan Sekarang** → verifikasi ulang identitas (biometrik jika aktif, atau input password) → `POST /loans` dengan `Idempotency-Key` yang dibuat sekali saat layar dibuka.
- Timeout / koneksi putus → retry otomatis 1x dengan key yang sama (server tidak akan membuat pinjaman ganda), lalu tampil **Coba lagi** dengan key yang sama.
- `202` → L04 (riwayat navigasi L01–L03 dihapus agar back tidak kembali ke form).
- `ACTIVE_LOAN_EXISTS` / `REAPPLY_COOLDOWN` → M02. `KYC_NOT_VERIFIED` → M01. `AMOUNT_OUT_OF_RANGE` / `INVALID_TENOR` / `BANK_ACCOUNT_INVALID` → kembali ke L01 dengan pesan di field (aturan produk berubah sejak layar dibuka).

### L04 Pengajuan Diproses

- Kartu ringkas (nomor pinjaman, nominal, tenor) dan timeline 4 langkah: **Pengajuan diterima** ✓ → **Sedang dinilai** → **Keputusan** → **Pencairan dana**.
- Status `MANUAL_REVIEW` → langkah 2 berubah menjadi "Ditinjau analis, maksimal 1×24 jam" dengan `estimated_decision_at`.
- Pembaruan status: push notification (utama); selama layar terbuka juga polling `GET /loans/{id}` setiap 10 detik, berhenti setelah 10 menit dengan teks "Kami akan mengabari lewat notifikasi". Pull-to-refresh tersedia.
- Status berubah ke `APPROVED` → L05; `REJECTED` → L06.
- **Batalkan pengajuan** (teks merah) → dialog konfirmasi → `POST /loans/{id}/cancel` → H01. `LOAN_NOT_CANCELLABLE` → refresh status (keputusan sudah keluar).
- **Kembali ke Beranda** → H01 (kartu status pengajuan tampil di sana).

### L05 Pinjaman Disetujui

- Ilustrasi sukses, nominal disetujui, rekening tujuan, estimasi pencairan ("Dana dikirim maksimal 1 hari kerja").
- Info: "Konfirmasi juga sudah dikirim ke email dan nomor HP kamu."
- Estimasi cicilan pertama (nominal & perkiraan jatuh tempo). Jadwal final dibuat saat dana cair, dihitung dari tanggal pencairan.
- Tombol **Lihat Detail Pinjaman** → L07; **Kembali ke Beranda** → H01.
- Setelah dana cair (`DISBURSED`), membuka notifikasi yang sama langsung menuju L07.

### L06 Pinjaman Ditolak

- Ilustrasi netral (bukan merah mencolok), judul "Pengajuan belum dapat disetujui".
- Alasan singkat dari server (`rejection_reason`), misalnya "Masih ada pinjaman aktif di 3 platform lain (data FDC)".
- Info "Kamu bisa mengajukan lagi mulai {reapply_at}" (BR-18) dan tips sesuai alasan penolakan (misalnya melunasi sebagian pinjaman di platform lain, atau nominal lebih kecil / tenor lebih panjang).
- Tombol **Kembali ke Beranda** → H01.

### L07 Detail Pinjaman & Jadwal Cicilan

| Bagian | Isi |
|--------|-----|
| Header | Nomor pinjaman, badge status, nominal pokok, tenor, bunga, tanggal pencairan |
| Ringkasan | Sisa utang, total sudah dibayar, progress "N dari M cicilan lunas" |
| Jadwal cicilan | Daftar per bulan (`GET /loans/{id}/installments`): ke-N, jatuh tempo, nominal, status **Lunas** (hijau ✓) / **Belum bayar** / **Terlambat** (merah). Cicilan berikutnya disorot |
| Rekening pencairan | Bank + nomor termasking |

**Perilaku**: Data di-cache untuk offline. Tap cicilan belum lunas menampilkan instruksi pembayaran (di luar scope desain ini). Status `PAID_OFF` → banner "Pinjaman lunas, terima kasih!" dan tombol **Ajukan Pinjaman Lagi** → alur eligibility seperti H01.

## 5.7 Template Notifikasi

Template disimpan per `template_code` di modul Notification (dapat diubah tanpa deploy) dan diisi variabel dalam `{{...}}`. Semua pesan menyebut nomor pinjaman, tidak pernah memuat link login atau meminta OTP/password, dan memakai nama pengirim resmi.

### LOAN_APPROVED — Email

**Subjek:** `Pinjaman {{loan_number}} sebesar {{amount}} disetujui`

```text
Halo {{first_name}},

Pengajuan pinjaman kamu telah DISETUJUI.

  Nomor pinjaman      : {{loan_number}}
  Nominal             : {{amount}}
  Tenor               : {{tenor}} bulan
  Cicilan per bulan   : {{monthly_installment}}
  Rekening pencairan  : {{bank_name}} ******{{account_last4}}

Dana dikirim ke rekening di atas maksimal 1 hari kerja. Jadwal cicilan final
(termasuk tanggal jatuh tempo pertama) tersedia di aplikasi setelah dana cair.

Lihat detail pinjaman: buka aplikasi XYZ > Pinjaman.

Demi keamanan, XYZ tidak pernah meminta kode OTP, PIN, atau password.
Butuh bantuan? Hubungi cs@xyz.co.id atau 1500-XYZ.

PT. XYZ berizin dan diawasi oleh Otoritas Jasa Keuangan (OJK).
```

### LOAN_APPROVED — SMS (kanal utama)

Maksimal 160 karakter GSM-7 agar terkirim sebagai 1 segmen. Contoh terisi (151 karakter):

```text
XYZ: Pinjaman LN-20261205-0001 Rp12.000.000 DISETUJUI. Dana cair maks 1 hari kerja ke rek Mandiri *7890. Cek aplikasi XYZ. Jangan beri OTP ke siapapun.
```

### LOAN_APPROVED — WhatsApp (cadangan bila SMS gagal)

Template WhatsApp Business yang sudah disetujui Meta (kategori *utility*), variabel bernomor:

```text
Halo {{1}}, pinjaman {{2}} sebesar {{3}} telah DISETUJUI.
Dana dikirim ke rekening {{4}} maksimal 1 hari kerja.
Detail dan jadwal cicilan ada di aplikasi XYZ.
XYZ tidak pernah meminta kode OTP atau password.
```

### LOAN_APPROVED — Push notification

| Judul | Isi | Deep link |
|-------|-----|-----------|
| Pinjaman disetujui | Pinjaman {{amount}} kamu disetujui dan sedang dicairkan. | `xyzloan://loans/{{loan_id}}` → L05 |

### LOAN_REJECTED — Email & push (BR-15)

| Kanal | Isi |
|-------|-----|
| Email | Subjek `Hasil pengajuan pinjaman {{loan_number}}`. Isi: pengajuan belum dapat disetujui, alasan singkat (`rejection_reason`), tanggal paling cepat boleh mengajukan lagi (`reapply_at`, BR-18), dan tips (nominal lebih kecil / tenor lebih panjang). |
| Push | "Pengajuan pinjaman belum disetujui. Lihat alasannya di aplikasi." → L06 |

