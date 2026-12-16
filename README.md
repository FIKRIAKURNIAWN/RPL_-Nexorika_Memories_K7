<div align="center">

# Nexorika — Anthology of Memories

**Buku Tahunan Digital Kelas R71 — Teknik Informatika Universitas Indraprasta PGRI (2023–2027)**

<br/>

<p>
  <a href="#tentang-nexorika">Tentang</a> •
  <a href="#fitur--modul">Fitur</a> •
  <a href="#tampilan-aplikasi">Tampilan</a> •
  <a href="#arsitektur--alur-data">Arsitektur</a> •
  <a href="#role--hak-akses">Role</a> •
  <a href="#menjalankan-secara-lokal">Instalasi</a> •
  <a href="#dokumentasi-proyek">Dokumentasi</a>
</p>

![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Status](https://img.shields.io/badge/Status-Aktif-2EA44F?style=for-the-badge)

</div>

> [!NOTE]
> Repositori ini memuat **source code aplikasi web Nexorika Digital Yearbook** di folder [`digital-yearbook/`](./digital-yearbook) beserta seluruh **dokumen perancangan dan diagram UML** proyek (SRS, Use Case, Activity, Sequence, State Machine, Class, Object, Deployment Diagram, serta UI/UX) dalam satu tempat.

---

| 👥 Role Pengguna | 🧩 Modul Utama | 📐 Dokumen Proyek | 🗄️ Arsitektur |
| :---: | :---: | :---: | :---: |
| **2 Role** (Siswa & Admin) | **10+ Modul** | **Dokumen SRS + 7 Jenis Diagram + UI/UX** | **Next.js App Router + Prisma + Supabase** |

## Daftar Isi

- [Tentang Nexorika](#tentang-nexorika)
- [Fitur / Modul](#fitur--modul)
- [Tampilan Aplikasi](#tampilan-aplikasi)
- [Arsitektur & Alur Data](#arsitektur--alur-data)
- [Role & Hak Akses](#role--hak-akses)
- [Keamanan](#keamanan)
- [Tech Stack](#tech-stack)
- [Struktur Repositori](#struktur-repositori)
- [Menjalankan Secara Lokal](#menjalankan-secara-lokal)
- [Perintah & Script](#perintah--script)
- [Dokumentasi Proyek](#dokumentasi-proyek)
- [Tim Pengembang](#tim-pengembang)

---

## Tentang Nexorika

Buku tahunan konvensional membutuhkan proses pengumpulan data yang manual, rawan hilang, dan sulit diakses kembali. **Nexorika (Anthology of Memories)** menghadirkan buku tahunan digital Kelas R71 dalam satu aplikasi web bertema sakura yang interaktif.

Siswa dapat melengkapi profil, mengunggah foto, dan menulis pesan tanda tangan secara mandiri; pengunjung dapat menjelajahi katalog profil serta album kegiatan yang sudah dipublikasikan; dan admin (panitia) memverifikasi profil, mengelola album, serta memantau seluruh aktivitas dari satu Admin Console.

### Menu & Halaman Pilihan

| Menu / Halaman | Rute | Deskripsi |
| :--- | :---: | :--- |
| 🔐 **Login** | `/` | Masuk sebagai siswa (NPM/NISN) atau admin (email) dengan verifikasi Supabase Auth |
| 🏠 **Beranda** | `/beranda` | Highlight profil, galeri momen, kutipan, dan CTA ke halaman tanda tangan |
| 👤 **Jelajahi Profil** | `/profil` | Katalog siswa berstatus **VERIFIED** dengan pencarian/filter |
| 📄 **Detail Profil** | `/profil/[nisn]` | Halaman profil lengkap siswa: bio, kutipan, kontak, dan pesan untuknya |
| 🖼️ **Album & Kegiatan** | `/album` | Katalog album **PUBLISHED** dengan filter kategori & pencarian |
| 📸 **Detail Album** | `/album/[slug]` | Galeri foto kegiatan lengkap dengan kontributor |
| ✍️ **Tanda Tangan** | `/tanda-tangan` | Tembok kesan & pesan digital untuk angkatan |
| ⚙️ **Kelola** | `/kelola` | Dasbor siswa: edit profil, unggah berkas, dan pengaturan privasi |
| 🛠️ **Admin Console** | `/admin` | Dasbor panitia: kelola siswa, verifikasi profil, dan kelola album |
| 📝 **Registrasi** | `/registrasi` | Pendaftaran akun baru menggunakan kode undangan |
| 🔑 **Lupa Sandi** | `/lupa-sandi` | Permintaan tautan reset kata sandi via email Supabase Auth |
| 🆘 **Pusat Bantuan** | `/bantuan` | Panduan masuk, album, akun, FAQ, dan kontak panitia |
| 🔒 **Privasi** | `/privasi` | Kebijakan privasi dan penggunaan data |

---

## Fitur / Modul

| Modul | Yang Bisa Dilakukan |
| :--- | :--- |
| 🔐 **Autentikasi & Sesi** | Login multi-role (siswa via NPM/NISN, admin via email), sesi cookie aman lewat Supabase SSR, lupa sandi, dan rute privat terproteksi |
| 🪪 **Registrasi Undangan** | Membuat akun baru dengan kode undangan yang divalidasi terhadap hash di tabel `invite_codes` (bukan konstanta di kode) |
| 👥 **Katalog Profil Siswa** | Menampilkan hanya siswa `VERIFIED`, pencarian/filter berdasarkan kelas & jurusan, halaman detail profil dengan quote dan tautan sosial/portofolio |
| 🖼️ **Album & Galeri Kegiatan** | Daftar album per kategori (Wisuda, Perjalanan, Olahraga, Seni, Akademik, Sosial), detail album dengan foto dan kontributor |
| ✍️ **Tanda Tangan Digital** | Mengirim pesan 10–280 karakter ke tembok kenangan, bisa ditujukan ke siswa tertentu, dengan pencarian pesan |
| ⚙️ **Kelola Profil Siswa** | Mengubah data profil, foto avatar/cover (dengan posisi crop), privasi (profil publik, tanda tangan, unduhan, notifikasi), serta mengunggah berkas foto/dokumen |
| 📦 **Manajemen Berkas** | Unggah berkas ke bucket privat `kelola-files`, tautan diakses via signed URL, hapus berkas ikut membersihkan storage |
| 🛠️ **Admin Console** | Tambah/edit/hapus siswa, ubah status verifikasi, buat/edit/hapus album, ubah status `DRAFT`/`PUBLISHED`, tandai album unggulan, dan pantau log aktivitas |
| 🚩 **Konten Dinamis** | Timeline, kategori album, daftar dosen, email kontak, cover default, kuota media, dan tahun akademik dibaca dari tabel `app_settings` |
| 🎨 **Pengalaman Interaktif** | Tema sakura, animasi reveal/parallax/tilt, progress scroll, page curtain, count-up, marquee, dan backsound yang bisa di-toggle |
| 📱 **Responsif & Aksesibel** | Tampilan mobile-first dengan Tailwind CSS, dukungan `prefers-reduced-motion`, metadata sitemap/robots/Open Graph |

---

## Tampilan Aplikasi

### Halaman Publik & Autentikasi

| Login & Register | Beranda | Profil |
| :---: | :---: | :---: |
| ![Login](Documents/UIUX/loginregister.png) | ![Beranda](Documents/UIUX/beranda.jpeg) | ![Profil](Documents/UIUX/profile.jpeg) |

### Katalog & Album

| Jelajahi Profil | Album Kenangan |
| :---: | :---: |
| ![Jelajahi Profil](Documents/UIUX/jelajahi%20profile.jpeg) | ![Album Kenangan](Documents/UIUX/album%20kenangan.jpeg) |

### Area Siswa & Admin

| Kelola Profil | Panel Admin | Pengaturan Akun | Pusat Bantuan |
| :---: | :---: | :---: | :---: |
| ![Kelola Profil](Documents/UIUX/kelola%20profile.jpeg) | ![Panel Admin](Documents/UIUX/panel%20admin.jpeg) | ![Pengaturan Akun](Documents/UIUX/pengauran%20akun.jpeg) | ![Pusat Bantuan](Documents/UIUX/helpdesk.jpeg) |

> Desain antarmuka lengkap dapat dilihat pada tautan Figma di [`Documents/UIUX/Link Figma.md`](./Documents/UIUX/Link%20Figma.md).

---

## Arsitektur & Alur Data

```mermaid
flowchart TD
    A["Browser<br/>(Siswa / Admin / Pengunjung)"] -->|HTTP & Server Actions| B["Next.js 16 App Router<br/>(Server Components + Tailwind CSS)"]
    B <-->|Server Action & Query| C["Prisma ORM"]
    C <-->|PostgreSQL| D[("Supabase Database<br/>(tabel public + RLS)")]
    B <-->|Auth Cookie SSR| E["Supabase Auth"]
    B <-->|Upload / Signed URL| F[("Supabase Storage<br/>avatars · album-photos · kelola-files")]
```

### Alur Verifikasi Konten

Konten siswa tidak langsung tampil publik sebelum diverifikasi panitia:

```mermaid
stateDiagram-v2
    [*] --> PENDING : Siswa mengisi profil / mengunggah konten
    PENDING --> VERIFIED : Admin menyetujui di Admin Console
    VERIFIED --> [*] : Profil tampil di katalog publik
```

### Alur Publikasi Album

```mermaid
stateDiagram-v2
    [*] --> DRAFT : Admin membuat album baru
    DRAFT --> PUBLISHED : Admin mempublikasikan album
    PUBLISHED --> DRAFT : Admin menarik album
    PUBLISHED --> [*] : Album tampil di katalog publik
```

> [!IMPORTANT]
> Hanya siswa berstatus **`VERIFIED`** dan album berstatus **`PUBLISHED`** yang ditampilkan di halaman publik. Perubahan dari Admin Console langsung menyimpan ke database dan meng-invalidasi cache halaman publik (`updateTag`).

---

## Role & Hak Akses

| Fitur / Hak Akses | Pengunjung | Siswa | Admin |
| :--- | :---: | :---: | :---: |
| Lihat beranda, katalog profil terverifikasi, album terpublikasi, dan pusat bantuan | ✅ | ✅ | ✅ |
| Mengirim tanda tangan digital | ✅ | ✅ | ✅ |
| Login, kelola profil & privasi, unggah berkas pribadi | ❌ | ✅ | ❌ |
| Registrasi akun baru dengan kode undangan | ✅ | ❌ | ❌ |
| Akses Admin Console (kelola siswa, verifikasi, kelola & publikasi album) | ❌ | ❌ | ✅ |
| Melihat audit log aktivitas | ❌ | ❌ | ✅ |

---

## Keamanan

- **Autentikasi Supabase + SSR:** Sesi dikelola melalui cookie HTTP-only menggunakan `@supabase/ssr`; `proxy.ts` menyegarkan sesi dan menutup rute privat (`/kelola`, `/admin`).
- **Otorisasi Berlapis:** Setiap Server Action memeriksa sesi dengan `requireUser` / `requireStudent` / `requireAdmin` sebelum melakukan operasi tulis.
- **Kode Undangan Ter-hash:** Validasi registrasi membandingkan hash kode undangan terhadap tabel `invite_codes`, bukan nilai konstan di source code.
- **RLS & Service Role:** Policy RLS aktif di tabel `public` dan `storage.objects`; `SUPABASE_SERVICE_ROLE_KEY` hanya dipakai di server/seed, tidak pernah diekspos ke client.
- **Penyimpanan Berkas Privat:** Berkas siswa di bucket privat `kelola-files` diakses via signed URL yang diperbarui saat dibaca.
- **Validasi Input & Batas Ukuran:** Validasi panjang pesan, ukuran/tipe berkas, dan kuota media (diatur di `app_settings`).
- **Isolasi Kredensial:** Semua kunci rahasia disimpan di `.env.local` yang sudah di-ignore oleh Git; `.env.example` hanya berisi placeholder.
- **Audit Log:** Aktivitas penting admin/sistem dicatat pada tabel `audit_logs`.

---

## Tech Stack

| Layer | Pilihan |
| :--- | :--- |
| **Framework** | Next.js 16.4.6 (App Router, Turbopack, Cache Components) |
| **Bahasa & UI** | TypeScript 5, React 19, Tailwind CSS 4, Motion (animasi) |
| **Database & ORM** | PostgreSQL (Supabase) + Prisma 6 |
| **Autentikasi** | Supabase Auth (`@supabase/ssr`, `@supabase/supabase-js`) |
| **File Storage** | Supabase Storage (3 bucket: `avatars`, `album-photos`, `kelola-files`) |
| **Tooling** | ESLint 9, tsx, Prisma Studio |
| **Deployment (disarankan)** | Vercel + Supabase |

---

## Struktur Repositori

```text
RPL_-Nexorika_Memories_K7/
├── Documents/
│   └── UI/UX/                      # Screenshot antarmuka & tautan Figma
├── digital-yearbook/               # Source code aplikasi
│   ├── app/                        # Halaman & rute App Router (publik, kelola, admin)
│   ├── components/                 # Komponen UI & animasi (curtain, sakura, parallax, dll.)
│   ├── lib/
│   │   ├── actions.ts              # Server Action (semua operasi tulis)
│   │   ├── queries.ts              # Query baca Prisma + cache tag
│   │   ├── auth.ts                 # Helper sesi & otorisasi
│   │   ├── site-config.ts          # Konten dinamis dari app_settings
│   │   └── supabase/               # Klien browser, server, admin
│   ├── prisma/
│   │   ├── schema.prisma           # Skema database
│   │   └── migrations/             # Migrasi + policy RLS + bucket storage
│   ├── public/                     # Aset gambar & backsound
│   ├── scripts/                    # Seed data & script database
│   ├── proxy.ts                    # Refresh sesi Supabase & proteksi rute
│   └── .env.example                # Contoh variabel environment
├── SRS_KENANGAN_BukuTahunanDigital (1).docx   # Dokumen SRS
├── *.pdf                           # Diagram UML & dokumen penjelasannya
└── README.md
```

---

## Menjalankan Secara Lokal

### Prasyarat

- **Node.js** 20+ (disarankan 22/24) dan **npm**
- Akun **Supabase** untuk database, auth, dan storage (project sendiri)

### 1. Clone Repository

```bash
git clone https://github.com/FIKRIAKURNIAWN/RPL_-Nexorika_Memories_K7.git
cd RPL_-Nexorika_Memories_K7/digital-yearbook
```

### 2. Install Dependensi

```bash
npm install
```

### 3. Siapkan Environment

Salin `.env.example` menjadi `.env.local`, lalu isi nilainya dari **Supabase Dashboard**:

```bash
cp .env.example .env.local
```

| Variabel | Keterangan |
| :--- | :--- |
| `NEXT_PUBLIC_SUPABASE_URL` | Project URL Supabase (Settings → API) |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Publishable/anon key |
| `SUPABASE_SERVICE_ROLE_KEY` | Secret/service role key (server-only) |
| `DATABASE_URL` | Connection pooler Supabase port `6543` (`?pgbouncer=true`) |
| `DIRECT_URL` | Connection direct/session Supabase port `5432` |
| `NEXT_PUBLIC_SITE_URL` | `http://localhost:3000` saat lokal |
| `SEED_ADMIN_EMAIL` | Email akun admin untuk seed (opsional) |
| `SEED_ADMIN_PASSWORD` | Password admin untuk seed (opsional) |
| `SEED_SISWA_PASSWORD` | Password siswa untuk seed (opsional) |

### 4. Migrasi & Seed Database

```bash
npm run db:generate
npm run db:migrate
npm run db:seed
```

> [!WARNING]
> Gunakan `npm run db:migrate` (memanggil `prisma migrate deploy`), **bukan** `prisma migrate dev`. Migration awal membuat skema `auth` dan `storage` khas Supabase sehingga `migrate dev` akan gagal pada shadow database.
> Lakukan `npm run db:seed` sekali saja pada database yang masih kosong; jangan jalankan ulang setelah ada data asli.

### 5. Jalankan Aplikasi

```bash
npm run dev
```

Buka **http://localhost:3000**.

> [!TIP]
> Jika PowerShell Windows memblokir `npm` karena execution policy, gunakan `npm.cmd` (mis. `npm.cmd install`) atau jalankan `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` sekali saja.

---

## Perintah & Script

Jalankan dari folder `digital-yearbook/`:

| Perintah | Fungsi |
| :--- | :--- |
| `npm run dev` | Menjalankan server pengembangan Next.js |
| `npm run build` | Build produksi |
| `npm run start` | Menjalankan hasil build produksi |
| `npm run lint` | Pemeriksaan ESLint |
| `npx tsc --noEmit` | Pemeriksaan tipe TypeScript |
| `npm run db:generate` | Generate Prisma Client |
| `npm run db:migrate` | Terapkan migrasi database (`migrate deploy`) |
| `npm run db:seed` | Isi data awal & akun demo |
| `npm run db:studio` | Buka Prisma Studio |

### Deployment

Aplikasi disarankan di-deploy ke **Vercel** dengan mengarahkan **Root Directory** ke `digital-yearbook`, lalu isi seluruh environment variable dari `.env.local` (dengan `NEXT_PUBLIC_SITE_URL` berisi domain produksi) di dashboard Vercel.

---

## Dokumentasi Proyek

- [x] [SRS (Software Requirements Specification)](./SRS_KENANGAN_BukuTahunanDigital%20(1).docx)
- [x] [Desain UI/UX & Tautan Figma](./Documents/UIUX/Link%20Figma.md)
- [x] [Use Case Diagram](./01-UseCase-Sistem-Nexorika.drawio.pdf) — [Penjelasan](./Penjelasan-UseCase-Nexorika.pdf)
- [x] [Activity Diagram](./ActivityDiagram-Nexorika.pdf)
- [x] [Sequence Diagram](./SequenceDiagram-Nexorika.pdf)
- [x] [State Machine Diagram](./Penjelasan-StateDiagram-Nexorika.pdf)
- [x] [Class Diagram](./class_diagram_nexorika_dengan_deskripsi.pdf) — [Penjelasan](./Penjelasan%20Class%20Diagram%20Nexorika.pdf)
- [x] [Object Diagram](./object_diagram_nexorika_dengan_deskripsi.pdf) — [Penjelasan](./Penjelasan%20Object%20Diagram%20Nexorika.pdf)
- [x] [Deployment Diagram](./Penjelasan-DeploymentDiagram-Nexorika%20v2.pdf)
- [x] [Laporan Pengujian Perangkat Lunak (White Box & Black Box)](./Documents/Pengujian/Laporan_Pengujian_WhiteBox_BlackBox_Nexorika.pdf)
- [x] [Panduan Teknis Aplikasi](./digital-yearbook/README.md)

> Catatan: sebagian diagram memiliki lebih dari satu versi (file terpisah). File `SRS_SIPARKIR_Digital.docx` tidak terkait dengan proyek Nexorika.

---

## Tim Pengembang

| Nama | Peran |
| :--- | :--- |
| **Ibnu Thoriq Al Ghifari** | Pengembang |
| **Fadhila Pasha Pra Dahlan** | Pengembang |
| **Fikri A. Kurniawan** | Pengembang |

**Kelas R71 — Teknik Informatika — Universitas Indraprasta PGRI (UNINDRA)**
Mata Kuliah **Rekayasa Perangkat Lunak** • Angkatan 2023–2027

---

<div align="center">
  <sub>Nexorika — Anthology of Memories • Buku Tahunan Digital Kelas R71</sub>
</div>
