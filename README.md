# RPL - Nexorika Memories (Kelompok 7)

Repositori proyek **Nexorika Digital Yearbook** — Buku Tahunan Digital Angkatan 2023.

## Struktur Repositori

| Lokasi | Isi |
| --- | --- |
| `/` (root) | Dokumen proyek: SRS, diagram (Use Case, Activity, Class, Object, Sequence, State, Deployment), dan dokumentasi UI/UX |
| `Documents/` | Aset UI/UX dan tautan desain Figma |
| `digital-yearbook/` | Kode aplikasi web (Next.js 16, React 19, TypeScript, Tailwind CSS 4, Prisma, Supabase) |

## Menjalankan Aplikasi

Panduan lengkap (setup Supabase, `.env.local`, migrasi database, dan menjalankan lokal) ada di
[`digital-yearbook/README.md`](digital-yearbook/README.md).

Ringkasnya:

```bash
cd digital-yearbook
npm install
# salin .env.example menjadi .env.local lalu isi kredensial Supabase
npm run db:generate
npm run db:migrate
npm run dev
```

Buka http://localhost:3000.

> Catatan: file `.env.local` tidak ikut di-commit. Kredensial Supabase (URL, key, dan
> connection string) harus diisi sendiri sesuai project masing-masing.
