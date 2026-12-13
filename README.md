# BBMA Analyzer (PWA)

Aplikasi analisis BBMA yang berjalan di browser HP dan bisa dipasang sebagai aplikasi di layar utama. Data harga live diambil langsung dari Deriv (tanpa API key).

## Isi folder
- `index.html`: aplikasi lengkap (indikator, deteksi setup, validasi skor, scan, notifikasi)
- `manifest.json`: data pemasangan aplikasi
- `sw.js`: service worker agar aplikasi bisa dibuka saat offline (data harga tetap live)

## Cara publikasi ke GitHub Pages
1. Buat repository baru di GitHub, misalnya `bbma-analyzer` (publik).
2. Upload ketiga file di atas ke root repository (tombol **Add file → Upload files**).
3. Buka **Settings → Pages**. Di bagian **Build and deployment**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Tunggu sekitar 1 menit. Alamatnya akan berbentuk `https://USERNAME.github.io/bbma-analyzer/`.

## Cara pasang di HP (Android, Chrome)
1. Buka alamat di atas di Chrome.
2. Tekan menu (⋮) lalu **Install app** atau **Tambahkan ke layar utama**.
3. Ikon BBMA Analyzer akan muncul di layar utama dan dibuka seperti aplikasi biasa.

## Cara pakai
- **Scan sekarang**: ambil data BTCUSD, XAUUSD, EURUSD, GBPUSD dari Deriv dan hitung sinyal.
- **Auto: 15 menit**: scan ulang otomatis selama aplikasi terbuka.
- **Izin notifikasi**: izinkan agar muncul pemberitahuan di HP.
- **Pengaturan Telegram** (opsional): isi bot token dan chat ID agar sinyal juga dikirim ke Telegram.

## Batasan yang perlu diketahui
- Scan hanya berjalan saat aplikasi terbuka. Browser HP menghentikan proses di latar belakang, jadi untuk alert saat layar mati gunakan Telegram dengan server/VPS, atau biarkan tab tetap aktif.
- Definisi ReE, EXT, MA50, RBB, dan CSAK adalah pendekatan umum BBMA. Sesuaikan dengan aturan indikator BBMA Anda.
- Belum diuji dengan data Deriv live. Jika simbol error, cek nama simbol di `index.html` (bagian `SYMS`).
- Bukan nasihat keuangan. Uji dulu di akun demo.
