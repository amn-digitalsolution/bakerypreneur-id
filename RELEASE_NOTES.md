# Release 01 — Cake & Bakery Preneur

## Cakupan

Rilis ini memperbarui aplikasi web statis pada direktori publik root, berbasis checkpoint 02B dan dimaksudkan untuk ditinjau sebelum publikasi.

- Perbaikan perhitungan serta penyajian biaya produksi pada laporan keuangan.
- Perbaikan HPP, produksi, pembelian, validasi transaksi, nomor invoice, dan informasi ringkasan pembelian yang telah tersedia pada checkpoint 02B.
- Ekspor Excel menggunakan bundle lokal, tanpa ketergantungan CDN saat ekspor.
- Perlindungan konflik penulisan antar-tab, penyimpanan transaksi, validasi backup, kompatibilitas database lama, dan alur backup/restore dari checkpoint.
- Pembaruan service worker dengan cache release baru dan aset Excel lokal. Cache aplikasi lama saja yang dibersihkan saat aktivasi; data bisnis localStorage tidak dihapus.
- Tautan panduan PDF menunjuk ke versi v22.
- Tampilan AI menjelaskan bahwa layanan online sementara tidak aktif. Panduan cepat dan tur lokal tetap dapat dipakai.

## Batas layanan pada rilis ini

- AI online, chat generatif, dan pembuatan resep oleh AI dinonaktifkan sampai autentikasi pembeli produksi melalui Member Area siap. Konfigurasi worker, OAuth, dan staging tidak disertakan.
- Sinkronisasi Cloud Pro tidak melakukan permintaan ke Supabase karena kredensial/konfigurasi server production tidak tersedia dan keamanan akses lama belum dapat diverifikasi. Fitur lokal tidak bergantung pada Cloud Pro. Tidak ada perubahan pada Supabase.
- Kode akses aplikasi dan trial yang sudah berlaku dipertahankan.
- `index2.html` tetap disimpan apa adanya untuk menjaga URL lama; halaman utama yang dituju oleh aplikasi adalah `index.html`.

## Tidak termasuk

Database pengujian, kredensial, secret, `.git`, `node_modules`, konfigurasi staging `.invalid`, worker AI, OAuth callback, laporan audit internal, hasil browser sementara, dan file konfigurasi Cloudflare.

## Pemeriksaan

- `npm test`: lulus 24/24 pada source checkpoint 02B.
- Browser Playwright pada snapshot release: 4/4 suite lulus. Smoke tambahan lulus untuk AI nonaktif tanpa request jaringan AI, panduan lokal, aktivasi trial, aktivasi service worker/cache vendor, unduh backup, dan restore ke profil sintetis sebelumnya dengan salinan pre-restore.
- Website production tidak dapat diakses dari environment ini karena koneksi HTTP melalui proxy ditolak (403). Pengaturan GitHub Pages hanya dapat dipastikan melalui GitHub Settings.

Rilis ini belum dipublikasikan. Jangan merge PR atau mengubah sumber publikasi tanpa persetujuan pemilik.
