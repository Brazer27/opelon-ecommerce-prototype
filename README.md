# Opelon Indonesia — E-Commerce Prototype

Prototype web e-commerce Opelon Indonesia berdasarkan dokumen SKPL dan SDD.

## Aktor
- **Pelanggan**: katalog, detail produk, akun, alamat, keranjang, checkout tanpa payment gateway, dan riwayat pesanan.
- **Administrator**: dashboard, produk, kategori, varian, stok, pesanan, pelanggan, konten/promosi, dan laporan.

## Stack usulan
- Frontend: Vue 3, Vite, TypeScript, Vue Router, Pinia
- Backend: Node.js, Express, TypeScript
- Database: MySQL dengan Prisma ORM
- Version control: Git dan GitHub

Stack di atas merupakan pilihan implementasi untuk prototype; teknologi pada SDD belum ditetapkan secara final.

## Scope prototype
Integrasi payment gateway, transaksi pembayaran nyata, integrasi ekspedisi otomatis, deployment production, dan fitur wishlist tidak termasuk tahap awal. Checkout hanya membuat pesanan simulasi agar alur e-commerce dapat didemonstrasikan.

## Struktur repository
- `frontend/`: halaman dan komponen antarmuka.
- `backend/`: API, business logic, autentikasi, dan akses database.
- `docs/`: dokumentasi kerja serta dokumen acuan SKPL dan SDD.

> Scaffold ini berisi struktur dan placeholder saja. File fitur belum diimplementasikan sehingga aplikasi belum dapat dijalankan sebagai sistem lengkap.
