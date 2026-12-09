# STOKIN — Stock Inventory Management

Aplikasi web manajemen inventaris warung menggunakan HTML, CSS, dan Vanilla JavaScript.

## Menjalankan
1. Ekstrak folder `STOKIN`.
2. Buka `index.html` langsung di browser, atau gunakan Live Server di VS Code.
3. Data demo tersedia saat pertama kali dibuka.

## Fitur
- Dashboard dan grafik penjualan.
- CRUD data barang.
- Pencatatan barang masuk dan pembaruan stok otomatis.
- POS/keranjang, pembayaran, dan kembalian.
- Riwayat transaksi dan detail/cetak struk.
- Laporan, filter periode, ekspor CSV, dan cetak.
- Pengaturan warung dan batas minimum stok.
- Penyimpanan menggunakan LocalStorage.

## Catatan
Data disimpan di LocalStorage browser/perangkat yang digunakan, bukan database online. Chart.js, Lucide Icons, dan font Inter dimuat melalui CDN sehingga memerlukan koneksi internet untuk memuat aset tersebut. Untuk GitHub Pages, unggah seluruh isi folder dan pastikan `index.html` berada di root repository.
