# 2. Screen Flow

![Screen flow](diagrams/02-screen-flow.drawio.svg)

## 2.1 Daftar Layar

Kode layar dipakai juga di [API Design](04-api-design.md) dan [Screen Behavior](05-screen-behavior.md).

| Kode | Layar | Fungsi | User story |
|------|-------|--------|------------|
| S01 | Splash | Cek integritas perangkat (root/jailbreak), versi app, dan sesi tersimpan. | — |
| S02 | Welcome | Pilihan **Masuk** atau **Daftar** untuk user yang belum punya sesi. | — |
| S03 | Login | Login dengan email/nomor HP + password; tombol biometrik tampil jika aktif di perangkat ini. | US-02 |
| S04 | Prompt Biometrik | Dialog sidik jari / Face ID milik OS. | US-02 |
| S05 | Lupa Password | Reset password via OTP ke email atau nomor HP. | US-02 |
| R01 | Buat Akun | Nama lengkap, email, nomor HP, password, persetujuan S&K dan kebijakan privasi. | US-01 |
| R02 | Verifikasi OTP | Verifikasi email dan nomor HP (dua OTP, satu per channel). | US-01 |
| R03 | Data Diri | NIK, tempat & tanggal lahir, jenis kelamin, alamat, pekerjaan, penghasilan per bulan. | US-01 |
| R04 | Foto KTP | Kamera dengan bingkai KTP, preview, ulangi. | US-01 |
| R05 | Foto Selfie | Kamera depan dengan liveness check (kedip / gerak kepala). | US-01 |
| R06 | Review & Kirim | Ringkasan data dan foto sebelum dikirim. | US-01 |
| R07 | Registrasi Berhasil | Konfirmasi bahwa data terkirim dan KYC sedang diverifikasi. | US-01 |
| R08 | Aktivasi Biometrik | Tawaran mengaktifkan login biometrik (hanya jika perangkat mendukung). | US-02 |
| H01 | Beranda | Sisa utang, tagihan berikutnya, status KYC / pengajuan, tombol **Ajukan Pinjaman**. | US-03 |
| M01 | Info Status KYC | Dialog saat KYC belum `VERIFIED`: sedang diproses, atau ditolak + tombol perbaiki data. | US-01, US-04 |
| M02 | Info Belum Bisa Mengajukan | Dialog saat masih ada pinjaman berjalan / dalam proses, atau masih dalam masa jeda setelah ditolak. | US-07 |
| L01 | Ajukan Pinjaman | Slider nominal & pilihan tenor dengan simulasi cicilan langsung, tujuan pinjaman, rekening tujuan. | US-04 |
| L02 | Tambah Rekening | Bank, nomor rekening, nama pemilik (dicek ke bank). | US-04 |
| L03 | Konfirmasi | Ringkasan pinjaman, rincian biaya, persetujuan perjanjian pinjaman, konfirmasi dengan biometrik/password. | US-04 |
| L04 | Pengajuan Diproses | Status pengajuan (`SUBMITTED` / `MANUAL_REVIEW`) dengan estimasi waktu. | US-05 |
| L05 | Pinjaman Disetujui | Hasil disetujui, jadwal pencairan, info notifikasi email & SMS sudah dikirim. | US-05, US-06 |
| L06 | Pinjaman Ditolak | Hasil ditolak beserta alasan singkat dan tanggal paling cepat boleh mengajukan lagi (BR-18). | US-05 |
| L07 | Detail Pinjaman | Detail pinjaman, status, sisa utang, dan jadwal cicilan per bulan. | US-03 |
| T01 | Riwayat Pinjaman | Daftar semua pinjaman (aktif & selesai). | US-03 |
| T02 | Notifikasi | Inbox notifikasi; tap untuk membuka layar terkait. | US-06 |
| T03 | Profil & Pengaturan | Data diri (NIK termasking), status KYC, rekening, toggle biometrik, ubah password, logout. | US-02 |

## 2.2 Alur Utama

### A. Pengguna baru: registrasi sampai Beranda

`S01 → S02 → R01 → R02 → R03 → R04 → R05 → R06 → R07 → R08 → H01`

1. Di **R01**, akun dibuat setelah email dan nomor HP lolos cek unik.
2. **R02** wajib selesai sebelum lanjut. Jika app ditutup di tengah, login berikutnya langsung diarahkan ke langkah registrasi yang belum selesai: akun yang belum verifikasi OTP mendapat `OTP_VERIFICATION_REQUIRED` beserta `registration_token` baru dan dibawa ke R02; akun yang sudah verifikasi diarahkan sesuai `onboarding_step` dari `GET /me`.
3. **R03–R05** disimpan per langkah (draft) di server, sehingga user bisa melanjutkan tanpa mengulang.
4. Setelah **R06** dikirim, status KYC = `PENDING`. User sudah bisa masuk Beranda, tapi tombol Ajukan Pinjaman akan menampilkan **M01** sampai KYC `VERIFIED`.

### B. Pengguna lama: membuka aplikasi

- Ada refresh token **dan** biometrik aktif → **S04**. Berhasil → **H01**; gagal 3x atau batal → **S03**.
- Ada refresh token tanpa biometrik → **S03** (email/HP sudah terisi).
- Tidak ada token / token kedaluwarsa → **S02**.

### C. Mengajukan pinjaman (happy path)

`H01 → [KYC VERIFIED] → [tidak ada pinjaman aktif] → L01 → L03 → L04 → L05 → L07`

- Pengecekan KYC dan pinjaman aktif dilakukan lagi oleh server saat **L03** dikirim; pengecekan di **H01** hanya untuk UX.
- **L04** menunggu hasil lewat push notification. Jika push tidak masuk (izin notifikasi ditolak), layar melakukan polling ringan setiap 10 detik selama layar terbuka (maksimal 10 menit), plus pull-to-refresh.
- Jika hasil `MANUAL_REVIEW`, **L04** menampilkan "Sedang ditinjau analis, maksimal 1×24 jam" dan user boleh menutup aplikasi.

### D. Pengajuan diblokir

| Kondisi | Layar | Aksi yang ditawarkan |
|---------|-------|----------------------|
| KYC `PENDING` | M01 | "Data kamu sedang diverifikasi." Tutup. |
| KYC `REJECTED` | M01 | Alasan penolakan + **Perbaiki Data** (kembali ke R03/R04/R05 sesuai dokumen yang ditolak). |
| Ada pinjaman `SUBMITTED` / `MANUAL_REVIEW` / `APPROVED` / `DISBURSED` | M02 | "Kamu masih punya pinjaman yang belum lunas." + **Lihat Pinjaman** → L07. |
| Pengajuan terakhir `REJECTED` kurang dari 30 hari lalu (BR-18) | M02 | "Kamu bisa mengajukan lagi mulai {tanggal}." Tutup. |

### E. Notifikasi pinjaman disetujui

Push notification (selain email dan SMS) membuka aplikasi langsung ke **L05** (deep link `xyzloan://loans/{id}`). Jika sesi sudah habis, user login dulu (S04/S03), lalu diteruskan ke L05.

## 2.3 Aturan Navigasi Global

Navigasi yang berlaku di banyak layar tidak digambar sebagai panah agar diagram tetap terbaca:

- **Bottom navigation** di H01, T01, T02, T03: Beranda · Pinjaman · Notifikasi · Profil.
- **Kembali** dari L05, L06, M01, M02 kembali ke H01. Tombol back Android pada R01–R06 kembali ke langkah sebelumnya tanpa menghapus data yang sudah diisi.
- **Logout** dari T03 menghapus token di perangkat, mencabut refresh token di server, lalu membuka **S03**.
- **Sesi berakhir** (refresh token ditolak server) di layar mana pun → **S03** dengan pesan "Sesi kamu berakhir, silakan masuk lagi."
- **Tidak ada koneksi**: layar tetap tampil dengan data cache terakhir (khusus H01, T01, L07) dan banner offline; aksi kirim data dinonaktifkan.
