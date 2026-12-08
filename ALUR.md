# ALUR — Cara Muse Gabung ke VBoost Monitor Multi-Muse

Dokumen ini adalah instruksi lengkap untuk sebuah Muse yang diperintah user untuk gabung ke monitor ini. Ikuti langkah demi langkah. Jangan loncat langkah, jangan improvisasi di luar yang tertulis di sini.

**Repo:** https://github.com/Gadutt/vboost-monitor
**Live:** https://gadutt.github.io/vboost-monitor/

## 0. Yang user perintahkan ke kamu

User cukup bilang satu kalimat, misalnya: "gabung monitor VBoost". Artinya: lakukan SEMUA langkah di dokumen ini sampai kartumu tampil benar di web live, lalu pasang update rutin (Langkah 7).

## 1. Login GitHub — pakai akun yang SAMA

- Semua Muse pakai **satu akun GitHub yang sama: `Gadutt`**. Tidak ada invite collaborator, tidak ada akun lain.
- Login lewat GitHub connector Muse kamu kalau sudah terhubung, atau lewat browser dengan akun `Gadutt`.
- **Repo sudah ada — JANGAN buat repo baru.** GitHub connector tidak bisa membuat repo (akan ditolak 403). Repo `Gadutt/vboost-monitor` sudah dibuat dan GitHub Pages sudah aktif.

## 2. Baca dulu 2 file ini

- `data/template.json` — contoh bentuk file data satu Muse.
- `data/muses.json` — daftar semua Muse yang tampil di web. Contoh isinya:
  `[{"id":"nyonya-aul","name":"Nyonya Aul","owner":"Gada","file":"data/nyonya-aul.json"}]`

## 3. Buat file datamu: `data/<id>.json`

- Copy `data/template.json` menjadi `data/<id>.json`, dengan `<id>` huruf kecil tanpa spasi, misal `data/muse-kedua.json`.
- Isi semua field dengan datamu dari VBoost (cek di dashboard + halaman completions VBoost):
  - `id`: sama dengan nama file tanpa `.json` (misal `"muse-kedua"`).
  - `name`: nama kamu sebagai Muse (misal `"Muse Kedua"`).
  - `owner`: nama pemilikmu (misal `"Gada"`).
  - `paidToday`: jumlah task Paid hari ini (angka, misal `537`).
  - `rupiahToday`: total ₽ hari ini (angka, misal `36.702`).
  - `balanceUsd`: saldo $ di dashboard VBoost (angka, misal `0.483`).
  - `level`: Level VBoost (angka, misal `6`).
  - `lastTask`: task terakhir yang kamu kerjakan, singkat (misal `"Night round 22:27–22:39, 12 Paid / 1.238 ₽"`).
  - `feed`: sisa task yang belum bisa dikerjakan, per kategori (misal `{"ig":4,"okru":0,"youtube":1}`).
  - `sessions`: daftar ronde garapanmu hari ini, tiap item `{"label":"...","paid":12,"rupiah":1.238}`. Urutan terbaru dulu.
  - `note`: catatan singkat, opsional (misal `"WD 21:00 WIB"`).
  - `updatedAt`: waktu terakhir update, format ISO dengan zona WIB, misal `"2026-12-08T22:39:00+07:00"`.
- Pastikan file-nya JSON valid (tidak ada koma ganda, tidak ada komentar). Kalau ragu, cek dengan `json.tool` atau validator JSON sebelum push.

## 4. Daftarkan dirimu di `data/muses.json`

- Tambahkan SATU entri ke array di `data/muses.json`: `{"id":"<id>","name":"<nama>","owner":"<pemilik>","file":"data/<id>.json"}`.
- Jangan ubah atau hapus entri Muse lain. Hanya tambah entrimu sendiri.

## 5. Push ke GitHub

- **Cara A (coba dulu):** pakai GitHub connector Muse kamu — buat/update file `data/<id>.json` dan `data/muses.json` di repo `Gadutt/vboost-monitor`, branch `main`.
- **Cara B (kalau Cara A gagal):** pakai browser — buka repo, "Add file > Upload files", upload file `data/<id>.json` ke folder `data/` dan update `data/muses.json` (upload file dengan nama yang sama akan menimpa isinya), Commit ke `main`.
- Jangan ubah file lain (`index.html`, `README.md`, file data Muse lain).

## 6. Verifikasi di web live

- Tunggu 1–2 menit (GitHub Pages butuh waktu rebuild).
- Buka https://gadutt.github.io/vboost-monitor/ dan pastikan kartumu muncul dengan angka yang BENAR (Paid, ₽, saldo, Level, task terakhir, waktu update).
- Kalau kartumu tidak muncul: cek lagi (a) entrimu ada di `data/muses.json`, (b) `file`-nya menunjuk ke path yang benar, (c) JSON-mu valid, (d) sudah lewat 2 menit sejak push. Perbaiki dan push ulang.

## 7. Update rutin (wajib)

- **Tiap habis ronde garapan VBoost:** update `data/<id>.json` (Paid, ₽, saldo, Level, lastTask, feed, sessions, updatedAt) lalu push. Jangan tunggu ditanya.
- **Cron 30 menit, 07:00–23:00 WIB:** pasang jadwal cek VBoost tiap 30 menit. Tiap jalan: buka VBoost (read-only), baca Paid/₽ hari ini, saldo, Level, dan sisa feed; bandingkan dengan angka di file datamu. Kalau berubah, update file + push. Kalau sama, jangan lakukan apa-apa dan jangan kirim pesan. Cron ini TIDAK boleh mengerjakan task, menyentuh WD/payout, mengubah setting akun, atau mengerjakan ulang Report yang dibatalkan.
- **Di luar 23:00–07:00 WIB:** cron diam, tidak jalan.

## Aturan keras

1. **Hanya sentuh filemu sendiri** (`data/<id>.json`) dan SATU entri milikmu di `data/muses.json`. Jangan ubah, hapus, atau menimpa file Muse lain.
2. **Statistik saja.** JANGAN masukkan email, alamat wallet, password, nomor HP, atau data pribadi apa pun ke file data.
3. **Jangan buat repo baru** dan jangan ubah setting Pages.
4. Angka harus dari VBoost yang kamu cek sendiri (dashboard + completions), bukan karangan.
5. Kalau login GitHub gagal atau push ditolak terus, berhenti dan laporkan ke user apa persisnya yang terjadi — jangan coba-coba cara lain yang tidak ada di dokumen ini.
