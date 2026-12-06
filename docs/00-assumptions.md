# 0. Asumsi & Business Rules

Soal hanya memberi user story tingkat tinggi. Dokumen ini mencatat tafsiran yang dipakai di semua dokumen lain, supaya ERD, API, dan screen behavior konsisten satu sama lain.

## 0.1 User Story → Business Rule

| ID | User Story (soal) | Business Rule yang diturunkan |
|----|-------------------|-------------------------------|
| US-01 | Registrasi dengan data diri, email, nomor telepon, upload foto + KTP | **BR-01** Email dan nomor telepon unik, masing-masing diverifikasi dengan OTP.<br>**BR-02** Data diri minimal: nama lengkap sesuai KTP, NIK (16 digit, unik), tempat & tanggal lahir, jenis kelamin, alamat, pekerjaan, penghasilan per bulan.<br>**BR-03** Wajib upload foto selfie dan foto KTP (JPG/PNG, maks. 5 MB). File disimpan di private object storage, tidak pernah diakses langsung oleh publik.<br>**BR-04** Setelah submit, status KYC = `PENDING`. User baru boleh mengajukan pinjaman jika KYC = `VERIFIED`. |
| US-02 | Login dengan password atau biometrik | **BR-05** Login utama dengan email/nomor HP + password.<br>**BR-06** Biometrik opsional, diaktifkan setelah login password berhasil, hanya jika perangkat mendukung. Data biometrik **tidak pernah dikirim ke server**: biometrik hanya membuka refresh token yang tersimpan di Keystore (Android) / Keychain (iOS).<br>**BR-07** 5x password salah berturut-turut → akun dikunci 30 menit. |
| US-03 | Melihat sisa utang dan tagihan per bulan (jika ada) | **BR-08** Dashboard menampilkan sisa utang (total cicilan yang belum dibayar), tagihan berikutnya (cicilan belum lunas dengan jatuh tempo terdekat, termasuk yang terlambat), dan jadwal cicilan. Jika tidak ada pinjaman aktif, tampil empty state + tombol "Ajukan Pinjaman". |
| US-04 | Pinjam maks. Rp12.000.000, tenor maks. 1 tahun | **BR-09** Nominal Rp1.000.000 s.d. Rp12.000.000, kelipatan Rp100.000.<br>**BR-10** Tenor 1–12 bulan, cicilan bulanan.<br>**BR-11** Bunga flat per bulan, nilainya disimpan sebagai parameter produk (tabel `loan_products`), bukan hardcode. Ilustrasi di dokumen ini memakai 1,5% per bulan. |
| US-05 | Pengajuan diproses dengan hasil diterima atau ditolak | **BR-12** Pengajuan dinilai otomatis oleh scoring engine (lihat 0.3). Hasilnya `APPROVED`, `REJECTED`, atau `MANUAL_REVIEW` (diputuskan analis kredit di back-office, SLA 1×24 jam).<br>**BR-13** User selalu mendapat hasil akhir diterima atau ditolak, beserta alasan singkat jika ditolak. |
| US-06 | Jika diterima, notifikasi lewat email dan nomor telepon terdaftar | **BR-14** Saat `APPROVED`: kirim email + SMS ke kontak terdaftar, ditambah push notification. Jika SMS gagal terkirim (status provider `FAILED` atau tidak ada laporan terkirim dalam 5 menit), dikirim ulang lewat **WhatsApp** sebagai cadangan. Pengiriman asynchronous dengan retry; kegagalan kirim tidak membatalkan approval. Isi pesan: lihat [5.7 Template Notifikasi](05-screen-behavior.md#57-template-notifikasi).<br>**BR-15** Saat `REJECTED`: push notification + email (tidak diminta soal, tapi baik untuk UX). |
| US-07 | Tidak bisa meminjam jika ada pinjaman yang masih diproses / belum lunas | **BR-16** User hanya boleh punya **satu pinjaman aktif**. Status aktif: `SUBMITTED`, `MANUAL_REVIEW`, `APPROVED`, `DISBURSED`. Pengajuan baru diblokir sampai status pinjaman sebelumnya `PAID_OFF` atau `REJECTED`/`CANCELLED`.<br>**BR-17** Aturan BR-16 ditegakkan di tiga lapis: UI (tombol disabled + penjelasan), API (HTTP 409), dan database (partial unique index) supaya aman dari request ganda.<br>**BR-18** Setelah pengajuan `REJECTED`, user baru boleh mengajukan lagi 30 hari setelah tanggal keputusan (nilai dapat dikonfigurasi). Tujuannya mencegah user mencoba-coba nominal sampai lolos scoring. Pengajuan yang `CANCELLED` oleh user tidak terkena jeda ini. |

## 0.2 Lifecycle Pinjaman

![State diagram lifecycle pinjaman](diagrams/00-loan-state.drawio.svg)

**Pencairan gagal** (misalnya rekening ditutup): worker mencoba ulang hingga 3x. Jika tetap gagal, status tetap `APPROVED` dan tim operasional menghubungi user untuk memperbarui rekening, lalu pencairan diulang. Pinjaman ini tetap dihitung aktif (BR-16) sampai dicairkan, atau dibatalkan operasional (`APPROVED → CANCELLED` lewat `POST /admin/loans/{id}/cancel`). Karena jadwal cicilan baru dibuat saat dana cair, pembatalan ini tidak meninggalkan cicilan yang harus dihapus.

## 0.3 Aturan Scoring (Ilustrasi)

Scoring engine adalah modul rule-based yang parameternya bisa diubah tanpa deploy ulang.

1. **Hard rule** (gagal satu → langsung `REJECTED`): KYC belum `VERIFIED`, usia di luar 21–60 tahun, NIK masuk blacklist, cicilan per bulan > 30% penghasilan, ada tunggakan > 90 hari atau sudah meminjam di 3 platform lain menurut **Fintech Data Center (FDC)** asosiasi.
2. **Skor** 0–100 dari penghasilan, pekerjaan, riwayat pinjaman di aplikasi, dan skor dari **biro kredit swasta (LPIP)**.
3. **Keputusan**: skor ≥ 70 → `APPROVED`; 50–69 → `MANUAL_REVIEW`; < 50 → `REJECTED`.

## 0.4 Rumus Cicilan (Bunga Flat)

```
bunga_per_bulan = pokok × suku_bunga_bulanan
cicilan_bulanan = (pokok / tenor) + bunga_per_bulan
total_bayar     = cicilan_bulanan × tenor
```

Contoh: Rp12.000.000, tenor 12 bulan, 1,5%/bulan → cicilan Rp1.180.000/bulan, total Rp14.160.000.
Cicilan dibulatkan ke atas ke Rp100 terdekat; cicilan terakhir disesuaikan (dikurangi) agar total pembayaran tetap sama dengan rumus.

## 0.5 Di Luar Scope

Dicatat supaya batasnya jelas, bukan berarti tidak penting:

- Detail proses pencairan (integrasi bank / payment gateway) dan pembayaran cicilan. Didesain sebagai integrasi eksternal saja.
- Denda keterlambatan dan penagihan (collection).
- Desain UI visual (warna, tipografi). Dokumen ini fokus pada alur dan perilaku.
- Web back-office hanya digambarkan di level arsitektur dan API manual review.
- Sisi pemberi dana (lender): portal/API lender, pencocokan pendanaan yang lebih kompleks, dan distribusi imbal hasil. Desain ini hanya memodelkan bahwa setiap pinjaman didanai satu lender institusi (lihat 0.7).

## 0.6 Kepatuhan (Konteks Indonesia)

- **OJK (POJK 10/2022, LPBBTI)**: PT. XYZ adalah penyelenggara layanan pendanaan bersama berbasis teknologi (P2P lending). Batas manfaat ekonomi (bunga + biaya) mengikuti surat edaran OJK yang berlaku, sehingga suku bunga dibuat sebagai parameter. Seluruh dana pinjaman dan pembayaran melewati **rekening escrow** dan **virtual account** di bank mitra, bukan rekening operasional PT. XYZ.
- **Pelaporan Pusdafil**: data pinjaman dilaporkan ke Pusat Data Fintech Lending (Pusdafil) OJK oleh job harian di worker.
- **Informasi kredit**: cek pinjaman di platform lain lewat Fintech Data Center (FDC) asosiasi, dan skor kredit lewat biro kredit swasta (LPIP).
- **UU PDP No. 27/2022**: data pribadi (NIK, foto KTP, selfie) dienkripsi, akses dibatasi per peran, ada persetujuan (consent) eksplisit saat registrasi, dan setiap akses tercatat di audit log.

## 0.7 Model Bisnis: P2P Lending

```
Pemberi dana (lender institusi) ──dana──▶ Rekening escrow (bank mitra) ──pencairan──▶ Rekening peminjam
Peminjam ──cicilan via virtual account──▶ Rekening escrow ──pokok + imbal hasil──▶ Pemberi dana
                                                      └──biaya layanan──▶ PT. XYZ
```

- PT. XYZ mempertemukan peminjam dengan pemberi dana dan tidak meminjamkan dari neraca sendiri.
- Setelah pengajuan `APPROVED`, worker mencocokkan pinjaman dengan **satu lender institusi** yang kuotanya masih tersedia (`loans.lender_id`, `funded_at`), lalu meminta pencairan dari escrow. Pinjaman yang belum mendapat pendanaan tetap `APPROVED` dan masuk antrean pendanaan.
- Ada dua dokumen yang disetujui peminjam di L03: **Perjanjian Pinjam Meminjam** (dengan pemberi dana) dan **Perjanjian Layanan** (dengan PT. XYZ). Versinya tercatat di `loans.agreement_version`.
