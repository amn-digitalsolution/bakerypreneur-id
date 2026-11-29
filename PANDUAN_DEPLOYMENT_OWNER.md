# Panduan pemilik — review dan publikasi Release 01

Panduan ini tidak melakukan deployment. Berhenti setelah meninjau perubahan; merge hanya setelah pemilik memberi persetujuan.

## Status rilis

Rilis memakai branch `release/keuangan-01` (sudah dikirim ke GitHub) dan dirancang untuk target `main`, yang merupakan satu-satunya branch remote yang berhasil diperiksa. PR belum terbentuk karena GitHub menolak permintaan API dari environment (HTTP 403); tidak ada perubahan production. Repository tidak berisi workflow GitHub Actions. Sumber GitHub Pages (branch/folder atau workflow) tidak dapat dibaca dari environment ini; pastikan dahulu di GitHub sebelum merge.

## Sebelum menyetujui

1. Buka repository `amn-digitalsolution/bakerypreneur-id` di GitHub.
2. Pilih **Settings → Pages**. Catat bagian **Build and deployment → Source**. Pastikan apakah publikasi berasal dari branch `main` dan folder `/ (root)`, atau dari workflow.
3. Jika sumber publikasi berbeda, jangan merge PR sampai target PR disesuaikan dengan branch publikasi yang benar.
4. Setelah memastikan branch target, buka [halaman Compare GitHub untuk branch release](https://github.com/amn-digitalsolution/bakerypreneur-id/compare/main...release/keuangan-01?expand=1). Klik **Compare & pull request**. Periksa **base** (branch tujuan) dan **compare** (`release/keuangan-01`), lalu klik **Create pull request**. Ini hanya membuat permintaan review, tidak menerbitkan website.
5. Tinjau tab **Files changed**. Pastikan tidak ada data pelanggan, file database, secret, `node_modules`, atau konfigurasi staging.
6. Periksa `CNAME` tetap berisi `keuangan.amndigitalsolution.my.id`, manifest, service worker, aset vendor Excel, dan panduan PDF v22.
7. Coba aplikasi pada preview/URL uji menggunakan profil browser baru. Jangan memakai data usaha produksi saat pengujian.

## Ketika siap menerbitkan

1. Pastikan ada salinan backup production `CBP_Production_Backup_a7a3c75.zip`.
2. Setelah Anda menyetujui rilis, buka PR dan pilih **Merge pull request**. Jangan klik merge sebelum persetujuan itu diberikan.
3. Bila Pages memakai branch langsung, merge dapat menerbitkan website otomatis. Bila memakai workflow, periksa **Actions** hingga job deployment berhasil.
4. Setelah publikasi, buka domain aplikasi pada browser biasa dan aplikasi PWA. Periksa gate/trial, dashboard, satu transaksi dummy, laporan, unduh Excel dan backup JSON. Jangan melakukan restore pada database usaha asli.
5. Jika service worker masih menampilkan versi lama, buka aplikasi lalu pilih **Segarkan** dari panel Panduan & AI atau muat ulang setelah jaringan tersedia.

## Fitur pada rilis

**Aktif:** aplikasi keuangan lokal, aktivasi/trial, HPP dan produksi, pembelian/persediaan, penjualan dan laporan, ekspor Excel lokal, backup/restore, PWA, panduan web/PDF v22.

**Sementara nonaktif:** AI online dan pembuatan resep generatif; sinkronisasi Cloud Pro. Panduan cepat, tur, dan jawaban pengetahuan lokal tetap tersedia. Data bisnis lokal tetap dapat dibuka tanpa layanan tersebut.

## Rollback

1. Jika ada masalah, buka PR/commit rilis pada GitHub.
2. Bila belum merge, tutup PR tanpa merge.
3. Bila sudah merge, buat PR revert dari commit merge rilis, lalu minta persetujuan pemilik sebelum merge revert. Jika Pages memakai workflow, tunggu deployment revert selesai.
4. Backup production yang dibuat dari commit `a7a3c75` menjadi acuan pemulihan source. Jangan mengganti `DB_KEY`, menghapus cache di luar cache aplikasi, atau memulihkan database pengguna dengan file contoh.
5. Data keuangan disimpan lokal per perangkat; jangan menghapus storage browser ketika rollback.
