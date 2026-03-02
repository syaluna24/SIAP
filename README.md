# 🚔 SIAP — Sistem Informasi Absensi & Presensi
## Polres Metro Kota Tangerang

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?logo=supabase)
![Vercel](https://img.shields.io/badge/Deploy-Vercel-000000?logo=vercel)

---

## 📋 Daftar Isi
1. [Fitur Aplikasi](#fitur)
2. [Tech Stack](#tech-stack)
3. [Persiapan Database (Supabase)](#step-1-persiapan-database-supabase)
4. [Upload ke GitHub](#step-2-upload-ke-github)
5. [Deploy ke Vercel](#step-3-deploy-ke-vercel)
6. [Setup GitHub Actions CI/CD](#step-4-setup-github-actions-cicd)
7. [Kredensial Login](#kredensial-login)
8. [Struktur Project](#struktur-project)

---

## Fitur

| Role | Fitur |
|------|-------|
| 👮 **Admin** | Dashboard real-time, Live Tracking GPS, Manajemen Presensi, Data Personel CRUD, Laporan, Pengaturan |
| 🧑 **Personel** | Absensi Selfie + GPS, Riwayat Kehadiran, Pengajuan Izin/Cuti, Profil |
| 📊 **Management** | Dashboard Eksekutif, Monitoring Real-time, Analitik, Evaluasi Kinerja |

---

## Tech Stack

- **Frontend**: React 19 + TypeScript + Vite 7 + Tailwind CSS 4
- **Database**: Supabase (PostgreSQL) — gratis hingga 500MB
- **Hosting**: Vercel — gratis untuk personal project
- **CI/CD**: GitHub Actions

---

## STEP 1: Persiapan Database (Supabase)

### 1.1 Buat Akun & Project Supabase

1. Buka **https://supabase.com** → klik **"Start your project"**
2. Login dengan GitHub account
3. Klik **"New project"**
4. Isi form:
   - **Organization**: pilih atau buat baru
   - **Name**: `siap-polres-tangerang`
   - **Database Password**: buat password kuat (simpan baik-baik!)
   - **Region**: pilih `Southeast Asia (Singapore)`
5. Klik **"Create new project"** → tunggu ±2 menit

### 1.2 Jalankan Schema Database

1. Di dashboard Supabase, klik menu **"SQL Editor"** (ikon database di sidebar kiri)
2. Klik **"New query"**
3. Buka file `supabase/schema.sql` di project ini
4. **Copy semua isinya** → paste ke SQL Editor
5. Klik tombol **"Run"** (atau `Ctrl+Enter`)
6. Tunggu hingga muncul pesan **"Success. No rows returned"**

### 1.3 Ambil API Keys

1. Di sidebar Supabase, klik **"Project Settings"** (ikon gear ⚙️)
2. Klik **"API"**
3. Catat dua nilai berikut:
   ```
   Project URL  : https://xxxxxxxxxxxxxxxxxxxx.supabase.co
   anon/public  : eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.xxxxx...
   ```
4. Kedua nilai ini akan dipakai sebagai **environment variable**

### 1.4 Konfigurasi Authentication Supabase (opsional)

Karena app ini menggunakan custom auth (NRP + password), tidak perlu setup Supabase Auth.
Namun jika ingin menggunakan Supabase Auth di masa depan:
1. Klik **"Authentication"** di sidebar
2. **"Providers"** → aktifkan **"Email"**

---

## STEP 2: Upload ke GitHub

### 2.1 Buat Repository GitHub

1. Buka **https://github.com** → Login
2. Klik tombol **"+"** → **"New repository"**
3. Isi:
   - **Repository name**: `siap-polres-tangerang`
   - **Visibility**: Private (disarankan) atau Public
   - **JANGAN** centang "Add a README file" (sudah ada)
4. Klik **"Create repository"**

### 2.2 Upload Project dari Komputer

Buka Terminal / Command Prompt di folder project, jalankan:

```bash
# 1. Inisialisasi git (jika belum)
git init

# 2. Tambahkan semua file
git add .

# 3. Commit pertama
git commit -m "🚀 Initial commit - SIAP Polres Metro Kota Tangerang"

# 4. Ganti nama branch ke main
git branch -M main

# 5. Hubungkan ke repository GitHub (ganti USERNAME dengan username GitHub Anda)
git remote add origin https://github.com/USERNAME/siap-polres-tangerang.git

# 6. Push ke GitHub
git push -u origin main
```

### 2.3 Verifikasi

Buka `https://github.com/USERNAME/siap-polres-tangerang` — semua file harus sudah muncul.

---

## STEP 3: Deploy ke Vercel

### 3.1 Buat Akun Vercel

1. Buka **https://vercel.com** → klik **"Sign Up"**
2. Pilih **"Continue with GitHub"** → authorize Vercel

### 3.2 Import Project dari GitHub

1. Di dashboard Vercel, klik **"Add New..."** → **"Project"**
2. Cari repository `siap-polres-tangerang` → klik **"Import"**
3. Vercel akan otomatis mendeteksi ini adalah **Vite** project

### 3.3 Konfigurasi Build

Di halaman konfigurasi, pastikan:

| Setting | Value |
|---------|-------|
| **Framework Preset** | Vite |
| **Root Directory** | `./` |
| **Build Command** | `npm run build` |
| **Output Directory** | `dist` |
| **Install Command** | `npm install` |

### 3.4 Tambahkan Environment Variables ⚠️ PENTING!

Klik **"Environment Variables"** → tambahkan satu per satu:

| Name | Value |
|------|-------|
| `VITE_SUPABASE_URL` | `https://xxxx.supabase.co` (dari Step 1.3) |
| `VITE_SUPABASE_ANON_KEY` | `eyJhbGci...` (dari Step 1.3) |
| `VITE_APP_ENV` | `production` |

### 3.5 Deploy

1. Klik **"Deploy"**
2. Tunggu ±2-3 menit
3. Setelah selesai, Vercel akan memberikan URL seperti:
   ```
   https://siap-polres-tangerang.vercel.app
   ```

### 3.6 Custom Domain (Opsional)

1. Di project Vercel, klik **"Settings"** → **"Domains"**
2. Ketik domain Anda, contoh: `siap.polrestangerang.go.id`
3. Ikuti instruksi untuk menambahkan DNS record

---

## STEP 4: Setup GitHub Actions CI/CD

Agar setiap kali ada perubahan kode di GitHub otomatis ter-deploy ke Vercel:

### 4.1 Dapatkan Vercel Token

1. Di Vercel, klik avatar → **"Account Settings"**
2. Klik **"Tokens"** → **"Create"**
3. Name: `github-actions-siap`
4. Scope: `Full Account`
5. Klik **"Create Token"** → **copy tokennya** (hanya tampil sekali!)

### 4.2 Dapatkan Vercel Org ID & Project ID

1. Di terminal, install Vercel CLI:
   ```bash
   npm install -g vercel
   vercel login
   vercel link
   ```
2. Setelah `vercel link`, akan muncul file `.vercel/project.json`:
   ```json
   {
     "orgId": "team_xxxxxxxxxxxx",
     "projectId": "prj_xxxxxxxxxxxx"
   }
   ```

### 4.3 Tambahkan Secrets ke GitHub

1. Di repository GitHub, klik **"Settings"** → **"Secrets and variables"** → **"Actions"**
2. Klik **"New repository secret"** → tambahkan satu per satu:

| Secret Name | Value |
|-------------|-------|
| `VERCEL_TOKEN` | Token dari Step 4.1 |
| `VERCEL_ORG_ID` | orgId dari `.vercel/project.json` |
| `VERCEL_PROJECT_ID` | projectId dari `.vercel/project.json` |
| `VITE_SUPABASE_URL` | URL Supabase Anda |
| `VITE_SUPABASE_ANON_KEY` | Anon Key Supabase Anda |

### 4.4 Test CI/CD

```bash
# Buat perubahan kecil di file apapun
echo "# Updated" >> README.md

# Commit & push
git add .
git commit -m "test: trigger CI/CD pipeline"
git push origin main
```

Buka tab **"Actions"** di GitHub repository → lihat pipeline berjalan otomatis!

---

## Kredensial Login

| Role | NRP | Password |
|------|-----|----------|
| 🛡️ Admin | `75060291` | `Admin@2025` |
| 👮 Personel | `92081234` | `Bripda@2025` |
| 📊 Management | `80050567` | `Kompol@2025` |

> ⚠️ **Catatan**: Saat ini aplikasi berjalan dalam **mode demo** dengan data mock lokal.
> Setelah Supabase dikonfigurasi dengan environment variables, data akan tersimpan ke database nyata.

---

## Struktur Project

```
siap-polres-tangerang/
├── .github/
│   └── workflows/
│       └── deploy.yml          # CI/CD GitHub Actions
├── supabase/
│   └── schema.sql              # Schema database PostgreSQL
├── src/
│   ├── components/
│   │   ├── Sidebar.tsx         # Navigasi sidebar
│   │   └── FaceAttendance.tsx  # Komponen absensi wajah + GPS
│   ├── context/
│   │   └── AuthContext.tsx     # State management autentikasi
│   ├── data/
│   │   └── mockData.ts         # Data mock untuk demo
│   ├── lib/
│   │   ├── supabase.ts         # Konfigurasi Supabase client
│   │   └── database.ts         # Query functions ke database
│   ├── pages/
│   │   ├── LoginPage.tsx       # Halaman login (3 role)
│   │   ├── AdminDashboard.tsx  # Dashboard Admin
│   │   ├── PersonelDashboard.tsx # Dashboard Personel
│   │   └── ManagementDashboard.tsx # Dashboard Management
│   ├── types/
│   │   └── index.ts            # TypeScript types
│   ├── utils/
│   │   └── cn.ts               # Utility class names
│   ├── App.tsx                 # Entry point
│   ├── main.tsx                # React root
│   └── vite-env.d.ts           # Vite env type definitions
├── .env.example                # Template environment variables
├── .gitignore                  # File yang tidak di-commit
├── vercel.json                 # Konfigurasi Vercel
├── index.html                  # HTML template
├── package.json                # Dependencies
├── tsconfig.json               # TypeScript config
└── vite.config.ts              # Vite config
```

---

## 🔒 Keamanan

- File `.env` **TIDAK** di-commit ke GitHub (sudah ada di `.gitignore`)
- Supabase Anon Key aman untuk dipakai di frontend (Row Level Security aktif)
- Password personel di-hash menggunakan **bcrypt** di database
- HTTPS otomatis oleh Vercel

---

## 📞 Support

**IT Support Polres Metro Kota Tangerang**
- Telepon: 021-5522-1234 Ext. 101
- Email: it@polrestangerang.go.id

---

*© 2025 Polres Metro Kota Tangerang — SIAP v1.0.0*
