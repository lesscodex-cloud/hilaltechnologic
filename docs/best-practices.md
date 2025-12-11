# Hilal Technologic – Best Practices

Panduan ini merangkum praktik yang disarankan untuk membangun platform company profile + e-commerce + admin dashboard dengan stack Next.js, TypeScript, Tailwind CSS, Prisma, dan PostgreSQL.

## 1. Arsitektur & Struktur
- **Monolith modular:** gunakan Next.js App Router dengan pemisahan domain di `src/lib/{auth,product,order,payment,content}` dan komponen UI di `src/components`.
- **Lapisan layanan:** setiap domain memiliki service (logika bisnis), repository (akses Prisma), validator (zod) dan handler API. Hindari logika langsung di route handler.
- **API RESTful:** desain endpoint konsisten (`/api/products`, `/api/orders`, `/api/payment/midtrans`), gunakan metode HTTP sesuai operasi.
- **Schema terpusat:** kelola `prisma/schema.prisma` dan migrasi untuk menjaga integritas data.
- **Konfigurasi lint/format:** aktifkan ESLint + Prettier + TypeScript strict untuk konsistensi kode.

## 2. Security Minimum
- **Hash password:** gunakan bcrypt/argon2; jangan simpan plaintext. Untuk NextAuth, custom credential provider tetap wajib hashing.
- **RBAC:** simpan role `ADMIN`/`CUSTOMER` di tabel user; middleware untuk memblokir akses admin routes & API jika bukan admin.
- **Validasi & sanitasi:** gunakan zod atau validator lain pada setiap payload masuk (API, form). Tolak request invalid sebelum menyentuh DB.
- **Rate limit & anti-abuse:** terapkan rate limiting pada endpoint autentikasi, checkout, dan webhook (dengan IP allowlist jika memungkinkan).
- **Webhook verification:** verifikasi signature Midtrans/Xendit sebelum memperbarui status order/payment; catat log audit.
- **Transport:** HTTPS di semua environment; set `Secure`/`HttpOnly` cookie; gunakan `NEXTAUTH_URL` dan `NEXTAUTH_SECRET` sesuai lingkungan.
- **Storage izin minimal:** bucket S3 dengan kebijakan publik hanya untuk GET; upload via signed URL; jangan menyimpan credential dalam kode.

## 3. Data Integrity
- **Transaksi atomik:** bungkus pembuatan order + order item + pembayaran dalam transaksi Prisma/SQL untuk menghindari inkonsistensi.
- **Idempotensi:** gunakan `externalId`/`orderId` unik untuk webhook & checkout sehingga callback berulang tidak menggandakan data.
- **Stok & harga:** lakukan cek stok saat checkout; kurangi stok saat pembayaran sukses atau gunakan reservasi stok dengan TTL jika diperlukan.
- **Audit log:** catat aksi admin (CRUD produk, update order) untuk jejak perubahan.

## 4. Coding & Project Management
- **Branching:** gunakan main untuk stable, feature branches untuk pengembangan, pull request wajib review.
- **Commit:** ikuti konvensi singkat (`feat:`, `fix:`, `docs:`, `chore:`). Sertakan konteks fitur atau bug.
- **Testing:** minimal unit test untuk utilitas & service; integration test untuk API kritikal (auth, checkout, webhook). CI menjalankan lint + test.
- **Docs dekat kode:** tambahkan README per domain (mis. `src/lib/order/README.md`) saat perlu menjelaskan aturan bisnis.
- **Issue tracking:** gunakan ticket dengan scope jelas (feature/bug/tech debt); definisikan acceptance criteria sebelum mulai.

## 5. API & Error Handling
- **Response standar:** gunakan pola `{data, error}` atau HTTP status sesuai; sertakan kode error machine-readable.
- **Logging terstruktur:** log JSON dengan korlasi `requestId`; jangan log data sensitif (token, password, full PAN).
- **Observability:** gunakan Sentry untuk error FE/BE; simpan log webhook & payment state transition di DB.
- **Pagination & filter:** wajib untuk listing produk & order; hindari full-table fetch.

## 6. Frontend Practices
- **Rendering:** gunakan ISR/SSG untuk halaman publik (landing, katalog) demi SEO; gunakan CSR hanya bila perlu interaksi berat.
- **State:** gunakan React Query untuk data remote (produk, order) + cache; Zustand untuk cart lokal bila perlu kontrol penuh.
- **Aksesibilitas & UI:** gunakan komponen Headless UI/Radix; gunakan `next/image` dan `next/font` untuk optimasi.
- **Form & validation:** react-hook-form + zod resolver untuk UX yang baik dan konsistensi validasi FE/BE.

## 7. Deployment & Environment
- **Secrets:** kelola melalui Vercel/Railway secrets; jangan commit `.env`. Gunakan `.env.example` sebagai template.
- **Database:** gunakan managed Postgres; aktifkan backup & pemantauan. Migrasi hanya lewat Prisma migrate yang diaudit di PR.
- **Build & release:** CI cek lint/test/build; gunakan preview deploy per PR; main branch auto deploy ke production setelah approval.
- **Caching:** gunakan revalidate atau `fetch` dengan cache untuk data yang jarang berubah; invalidasi setelah update konten/produk.

## 8. Performance & Reliability
- **N+1 guard:** gunakan Prisma `include`/`select` dan batching; hindari query di loop.
- **Timeout & retry:** tetapkan timeout untuk panggilan ke gateway pembayaran/storage; retry dengan backoff untuk operasi idempotent.
- **Graceful degradation:** tampilkan status order dan instruksi manual jika webhook tertunda; sediakan endpoint sync status dengan Midtrans.

## 9. Security Checklist Sebelum Go-Live
- [ ] Semua endpoint kritikal divalidasi & di-rate-limit.
- [ ] Middleware admin aktif di halaman dashboard & API admin.
- [ ] Webhook Midtrans diverifikasi signature dan dicatat.
- [ ] Env prod terisi (`DATABASE_URL`, `NEXTAUTH_SECRET`, `MIDTRANS_SERVER_KEY`, dsb.).
- [ ] Backup DB terjadwal dan diuji restore-nya.
- [ ] CSP dasar diterapkan, `X-Frame-Options` set untuk non-embed page.
- [ ] Password policy dan reset flow aman (token satu kali pakai, expiring).

## 10. Rujukan Implementasi Cepat
- Mulai dengan `create-next-app` (TypeScript, App Router), pasang Tailwind & Prisma.
- Buat `src/lib/db.ts` untuk PrismaClient singleton; `src/lib/auth.ts` untuk NextAuth config; `src/lib/payment/midtrans.ts` untuk adapter.
- Tambahkan middleware role guard di `middleware.ts` untuk `/admin` path dan API admin.
- Siapkan `.env.example` dengan variabel dasar (DB, NextAuth, Midtrans, storage).
- Tambahkan script npm: `lint`, `test`, `prisma:migrate`, `prisma:generate`, `dev`, `build`.

Dokumen ini sebaiknya diperbarui tiap penambahan fitur atau perubahan arsitektur.
