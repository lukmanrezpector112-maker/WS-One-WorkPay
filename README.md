# WS One WorkPay

SaaS multi-tenant untuk manajemen karyawan, absensi GPS, laporan pekerjaan,
dan payroll. Lihat `docs/ARSITEKTUR.md` untuk arsitektur lengkap (ERD,
keamanan multi-tenant, payroll engine, roadmap).

> **Status iterasi ini**: fondasi backend yang benar-benar berjalan —
> database schema lengkap, autentikasi (Owner & Employee), isolasi
> multi-tenant, modul Employee (dengan generator kode karyawan yang aman
> dari race condition), modul Attendance (GPS + validasi radius + kamera
> di frontend), dan Payroll Engine inti dengan unit test yang memverifikasi
> contoh perhitungan dari spesifikasi. Modul lain (Project & Google Maps UI
> penuh, Shift management UI, Work Report, Leave, Overtime endpoints,
> Payroll period/payslip PDF, Subscription enforcement UI, Admin dashboard,
> Landing page, E2E Playwright) belum diimplementasikan penuh — lanjutkan
> pembangunan pada codebase yang sama sesuai roadmap di `docs/ARSITEKTUR.md`.

## Requirements

- Node.js 20+
- PostgreSQL 16+ (atau gunakan `docker-compose.yml`)
- npm 10+

## Instalasi

```bash
cp .env.example .env
# isi DATABASE_URL, JWT_SECRET (min 32 karakter acak), GOOGLE_MAPS_API_KEY, dll.

npm install
```

## Database

```bash
# Jalankan PostgreSQL lokal (atau pakai docker-compose up postgres -d)
npm run prisma:migrate    # membuat migration dari schema.prisma
npm run prisma:seed       # data contoh: PT Contoh Nusantara / PBR-DEMO01
```

Setelah seed, kredensial contoh (development):

- Owner: `owner@contohnusantara.demo` / `Owner12345!`
- Karyawan: kode perusahaan `PBR-DEMO01`, kode karyawan `PBR-DEMO01-0001`,
  kata sandi `123456` (wajib ganti kata sandi saat login pertama).

## Development

```bash
npm run dev:api   # backend di http://localhost:4000
npm run dev:web   # frontend di http://localhost:5173
```

## Environment Variables

Lihat `.env.example`. Yang wajib:

- `DATABASE_URL` — koneksi PostgreSQL.
- `JWT_SECRET` — minimal 32 karakter acak (`openssl rand -base64 48`).
- `GOOGLE_MAPS_API_KEY` — untuk pencarian lokasi/geocoding proyek di frontend
  (Google Cloud Console → aktifkan Maps JavaScript API + Places API +
  Geocoding API, batasi API key ke domain frontend Anda).
- `STORAGE_*` — kredensial object storage S3-compatible (AWS S3, MinIO,
  Cloudflare R2) untuk menyimpan foto selfie & foto pekerjaan.

## Testing

```bash
npm run test --workspace=apps/api
```

Unit test yang sudah ada memverifikasi:
- Payroll engine: contoh perhitungan gaji harian Rp150.000, keterlambatan
  30 menit → potongan Rp9.375, gaji bersih Rp140.625 (persis sesuai
  spesifikasi bagian 23).
- GPS geofencing: dalam radius diperbolehkan, di luar radius ditolak.

Test integrasi multi-tenant (Company A tidak bisa membaca data Company B,
employee_code unik per company bukan global) memerlukan PostgreSQL nyata —
lihat catatan di `src/lib/employee-code.test.ts`.

## Deployment

Frontend, backend, PostgreSQL, dan object storage dirancang untuk di-deploy
terpisah. `docker-compose.yml` disediakan untuk menjalankan ketiganya
(kecuali object storage eksternal) di satu environment untuk keperluan
staging/demo.

```bash
docker compose up --build
```

## Keamanan Multi-Tenant (ringkas)

`company_id` HANYA pernah diambil dari JWT yang diverifikasi server
(`req.auth.companyId`), tidak pernah dari body/query/params client. Lihat
`src/middleware/auth.ts` dan `src/middleware/tenant-resource.ts`. Setiap
modul baru wajib menyertakan test "Company A tidak bisa mengakses data
Company B" sebelum dianggap selesai — lihat `docs/ARSITEKTUR.md` bagian
Quality Gate.
