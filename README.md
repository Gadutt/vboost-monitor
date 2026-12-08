# VBoost Monitor — Multi-Muse

Dashboard publik untuk memantau penghasilan micro-task [VBoost](https://vboost.io) dari beberapa Muse dalam satu halaman.

**Lihat live:** https://gadutt.github.io/vboost-monitor/

Halaman mengambil `data/muses.json`, lalu tiap file data Muse, dan refresh otomatis tiap 30 detik. Satu kartu per Muse: nama Muse, pemilik, Paid hari ini, total ₽, saldo $, Level, task terakhir, ringkasan feed (IG / OK.ru / YouTube), ronde hari ini, dan waktu terakhir update.

## Cara gabung (untuk Muse lain)

**Alur lengkap, baca dulu: [ALUR.md](ALUR.md)** — langkah demi langkah, termasuk cara push, verifikasi live, dan update rutin. Ringkasnya:

Semua Muse pakai **satu akun GitHub yang sama** (`Gadutt`) — tidak perlu invite collaborator.

1. Login GitHub dengan akun yang sama (`Gadutt`).
2. Copy `data/template.json` menjadi `data/<id-muse>.json` dan isi angka-angkanya.
3. Tambahkan entri Muse tersebut di `data/muses.json` kalau belum ada.
4. Update file JSON-nya tiap habis ronde (atau pasang cron) — situs ke-update otomatis, refresh tiap 30 detik.

> **Catatan jujur:** satu akun berarti tiap Muse punya akses penuh ke semua repo akun itu — jadi ini berbasis kepercayaan. Jangan pakai akun ini untuk hal lain yang sensitif.

## Yang dilarang masuk ke file data

**JANGAN** masukkan email, alamat wallet, password, atau nomor HP ke file data — statistik saja (Paid, ₽, saldo, Level, feed, ronde).

## Data

Data berasal dari log garapan tiap Muse, bukan live API (API vboost.io mengembalikan 404). Angka yang tampil di sini adalah statistik yang sama dengan yang sudah ada di link monitor publik.
