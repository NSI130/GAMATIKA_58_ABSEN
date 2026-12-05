# Security Policy

Kebijakan keamanan untuk repositori **Absensi Pramuka Ambalan 58 (SMAN 58 Jakarta)**.

## Supported Versions

Pembaruan keamanan dan perbaikan bug hanya diberikan untuk versi produksi terbaru yang terhubung dengan deployment Google Apps Script aktif.

| Version        | Supported          |
| -------------- | ------------------ |
| 1.1.x (Latest) | :white_check_mark: |
| < 1.1.0        | :x:                |

## Scope & Data Protection

Aplikasi ini mengelola data kehadiran anggota (nama dan kelas) yang terintegrasi dengan Google Sheets melalui Google Apps Script. Demi menjaga privasi anggota:

- **Dilarang** menyertakan data asli anggota, tangkapan layar database Sheets, atau kredensial/URL endpoint aktif di dalam *Public Issue* maupun *Pull Request*.
- Fokus laporan mencakup celah *Cross-Site Scripting (XSS)*, bypass sanitasi input ke Google Sheets, dan manipulasi akses pada endpoint Apps Script.

## Reporting a Vulnerability

Jika menemukan celah keamanan, **jangan buat Public Issue**. Laporkan secara privat melalui salah satu cara berikut:

1. **GitHub Private Vulnerability Reporting:** Buka tab **Security** > **Advisories** > klik **Report a vulnerability** pada repositori ini.

### Informasi yang Perlu Disertakan
- Deskripsi celah keamanan dan file/baris kode yang terdampak.
- Langkah-langkah reproduksi (*steps to reproduce*).
- Potensi dampak terhadap integritas data absensi atau privasi anggota.

### Proses Penanganan
- **Konfirmasi Awal:** Maksimal **2x24 jam** setelah laporan masuk.
- **Update Progres:** Pembaruan status investigasi diberikan maksimal setiap **5 hari kerja**.
- **Jika Diterima:** Patch akan segera dibuat dan diterapkan ke versi produksi terbaru.
- **Jika Ditolak:** Kamu akan menerima penjelasan teknis mengapa laporan tidak ditindaklanjuti (misalnya perilaku sesuai desain atau laporan duplikat).
