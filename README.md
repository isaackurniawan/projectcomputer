# NEXUSGEAR — E-Commerce Perlengkapan Komputer & Admin Dashboard

Website e-commerce bertema perlengkapan komputer & komponen PC yang dibangun sepenuhnya menggunakan **HTML statis** (HTML5 + CSS3 + Vanilla JavaScript) agar siap langsung di-hosting di **GitHub Pages** tanpa backend atau build tools.

## Struktur File
- `index.html` — Halaman toko (Storefront) lengkap dengan katalog produk, filter kategori, pencarian (`Ctrl+K`), wishlist, keranjang slide-over, kode promo, checkout, dan pelacakan status pesanan.
- `admin.html` — Dashboard Admin lengkap dengan ringkasan KPI, grafik pendapatan per kategori, CRUD produk, manajemen status pesanan, cetak invoice, kontrol inventaris/restock cepat, serta pengaturan promo & backup JSON.

## Fitur Sinkronisasi Real-Time
Kedua halaman menggunakan `localStorage` dengan skema yang sama sehingga:
- Menambah, mengubah, atau menghapus produk di `admin.html` langsung memperbarui katalog di `index.html`.
- Checkout dari `index.html` otomatis mengurangi stok produk dan memunculkan pesanan baru di `admin.html`.
- Mengubah status pesanan di `admin.html` otomatis memperbarui status di modal **Pesanan** pada `index.html`.

## Cara Deploy ke GitHub Pages
1. Buat repository baru di GitHub (misalnya `nexusgear-ecommerce`).
2. Upload `index.html`, `admin.html`, dan `README.md` ke branch `main`.
3. Buka **Settings → Pages** pada repository GitHub Anda.
4. Pada bagian **Build and deployment**, pilih **Source: Deploy from a branch**, lalu pilih branch `main` dan folder `/ (root)`.
5. Klik **Save**, tunggu sekitar 1 menit, dan website portofolio Anda akan aktif di `https://<username>.github.io/<nama-repo>/`.
