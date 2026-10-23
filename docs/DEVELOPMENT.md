# Development Notes

## Prasyarat
- Git
- Node.js versi LTS
- npm
- MySQL lokal (saat database mulai diimplementasikan)
- Visual Studio Code

## Folder kerja
Frontend dan backend merupakan project terpisah dalam satu repository GitHub. Jalankan instalasi dependency di masing-masing folder setelah implementasi dimulai.

## Konvensi awal
- Komponen Vue menggunakan PascalCase, misalnya `ProductCard.vue`.
- File TypeScript backend menggunakan nama domain dengan akhiran `.controller.ts`, `.service.ts`, `.repository.ts`, atau `.routes.ts`.
- Jangan commit `.env` yang berisi secret atau password.
- Perubahan besar sebaiknya dibuat pada branch terpisah lalu di-merge ke `main`.
