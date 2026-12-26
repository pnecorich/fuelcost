# FuelCost — Catatan BBM

Aplikasi web progresif (PWA) ringan berbasis kalender untuk mencatat, memantau, dan mengelola pengeluaran BBM harian. Dibangun dengan HTML/CSS/JS murni di sisi frontend dan terintegrasi langsung dengan **Google Sheets** via **Google Apps Script** sebagai backend.

## Fitur Utama

- **Layar Kunci PIN 4-Digit** dengan verifikasi online ke Google Sheets serta dukungan cache offline.
- **Dashboard Ringkas & Responsif** — dioptimalkan untuk layar mobile (720×1612) dengan tipografi **Plus Jakarta Sans** dan performa ringan 60fps.
- **Total Pengeluaran Bulan Ini** yang menonjol di bagian tengah, lengkap dengan total liter, frekuensi pengisian, dan rata-rata per hari.
- **Kalender Interaktif** — ketuk tanggal 2x untuk membuka halaman catatan *full-screen* (tanpa efek *reload* ulang pada kotak tanggal).
- **4 Kartu Insight & Rincian Jenis BBM** — menampilkan rata-rata per isi, pengisian terakhir, isi terbesar, BBM favorit, serta *progress bar* distribusi pengeluaran per jenis BBM.
- **Mode Offline & Antrean Sinkronisasi** — catatan tetap bisa disimpan saat tanpa koneksi dan akan otomatis disinkronkan ketika online kembali.
- **Pengaturan Lengkap** — ubah daftar jenis BBM, harga per liter, warna indikator, tampilan catatan SPBU, dan PIN langsung dari dalam aplikasi.
- **Double-Back Exit Hint** — menekan tombol kembali di halaman utama menampilkan notifikasi singkat *"Ketuk sekali lagi untuk keluar"*.

## Struktur File

```text
.
├── index.html      # Frontend utama (Lock screen, Dashboard, Form & Pengaturan)
├── manifest.json   # Konfigurasi PWA (nama, tema, ikon)
├── sw.js           # Service Worker untuk caching & dukungan offline
├── icon.png        # Ikon aplikasi (fallback otomatis ke icon.svg jika tidak tersedia)
└── Code.gs         # Backend Google Apps Script (deploy sebagai Web App)
