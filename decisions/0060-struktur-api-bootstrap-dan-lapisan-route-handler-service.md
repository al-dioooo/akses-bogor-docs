# ADR-0060: Struktur API dengan Modul Bootstrap dan Lapisan Route, Handler, dan Service

- Status: Proposed
- Tanggal: 2026-12-06
- Pengambil keputusan: Tim AksesBogor; diusulkan oleh Rizky Ramadhan Agmer (al-dioooo/akses-bogor-api#203)
- Issue: #174
- Melengkapi: [ADR-0029](0029-akun-better-auth-dan-sesi-lewat-server-web.md), [ADR-0052](0052-petunjuk-aksesibilitas-dari-mapbox-dan-google.md)

## Konteks dan Masalah

`src/app.ts` di API menyusun semuanya dalam satu fungsi: server, database, plugin, penanganan galat, 13 route, dan tiga penjadwal. Kode akun tersebar di route `routes/auth.ts` yang berisi handler, dan beberapa modul kecil di `src/auth/` (konfigurasi Better Auth, sesi, kode masuk, galat masuk, hapus akun, pembersihan). PR al-dioooo/akses-bogor-api#203 mengusulkan pola yang lebih tegas: penyusunan aplikasi di `src/bootstrap/*`, dan akun dalam tiga lapis, route → handler → service. Bagaimana struktur ini dipakai tanpa melanggar aturan yang sudah ada, dan bagaimana domain lain mengikutinya?

## Decision Drivers

- Tiap tahap penyusunan aplikasi bisa dibaca dan diubah sendiri, dengan urutan plugin dan route yang tetap sama.
- Pagar ADR-0052 tetap utuh: penyedia petunjuk Mapbox dan Google tidak pernah dioper bersama model AI.
- Route tetap mendapat tipe dari skema Zod, supaya perubahan skema tertangkap typecheck.
- Logika akun bisa diuji tanpa Fastify bila memungkinkan.
- Kontrak API (`docs/openapi.json`) tidak berubah karena pemindahan berkas.
- Perubahan datang dalam PR kecil, bukan satu pemindahan besar.

## Opsi yang Dipertimbangkan

1. Tetap seperti sekarang: satu `app.ts`, route berisi handler, modul domain kecil
2. Pola #203: `src/bootstrap/*` dan tiga lapis route → handler → service, mulai dari akun, lalu domain lain bertahap
3. Pola #203 untuk semua domain sekaligus

## Keputusan

Opsi terpilih: "Pola #203, mulai dari akun, lalu domain lain bertahap", karena memberi batas tanggung jawab yang jelas tanpa satu PR besar yang konflik dengan pekerjaan lain.

### Penyusunan aplikasi di `src/bootstrap/`

`buildApp(env, deps)` di `src/app.ts` tetap menjadi pintu masuk dengan tanda tangan yang sama, dan hanya memanggil tahap-tahap ini berurutan:

| Berkas | Fungsi | Isi |
| --- | --- | --- |
| `server-setup.ts` | `serverSetup` | Instance Fastify, logger, batas body, compiler Zod, dan tipe `App` |
| `database-setup.ts` | `databaseSetup` | `app.db` dari tes atau pool ke `DATABASE_URL` |
| `container-setup.ts` | `containerSetup` | Objek yang dipakai lebih dari satu route atau penjadwal: jam, kunci pengunjung, mailer, akun, penyimpanan foto, email laporan, peta, dan model AI |
| `app-plugin-setup.ts` | `appPluginSetup` | Swagger, CORS, dan rate limit umum |
| `error-handler-setup.ts` | `errorHandlerSetup` | Bentuk galat `{ galat, pesan }` dan 404 |
| `hint-routes-setup.ts` | `hintRoutesSetup` | Penyedia petunjuk dan route-nya (ADR-0052) |
| `routes-setup.ts` | `routesSetup` | Pendaftaran semua route dengan urutan tetap |
| `background-job-setup.ts` | `backgroundJobSetup` | Penjadwal latar belakang, kecuali saat tes |

Nama fungsi mengikuti nama berkas. Komentar yang menunjuk ADR ikut pindah ke samping kode yang dijelaskannya.

Penyedia petunjuk tidak masuk container. Container memegang model AI, jadi objek yang sama tidak boleh juga membawa data Mapbox atau Google. Tes `hints-not-for-ai` hanya mengizinkan `hint-routes-setup.ts` di antara modul bootstrap.

### Akun dalam tiga lapis

| Lapis | Berkas | Tanggung jawab |
| --- | --- | --- |
| Route | `src/routes/auth-route.ts` | Path, skema Zod, rate limit per klien, dan memasang handler |
| Handler | `src/auth/auth-handler.ts` | HTTP: memeriksa akun sudah diatur, batas per email dengan `retry-after`, memanggil service, dan bentuk balasan |
| Service | `src/auth/auth-service.ts` | Konfigurasi Better Auth dan sesi |
| Service | `src/auth/sign-in-service.ts` | Kode masuk lewat email, masuk dengan Google, dan keluar |
| Service | `src/auth/account-service.ts` | Hapus akun dan pembersihan berkala |

Service tidak mengimpor `FastifyRequest`; yang dibutuhkan hanya header. Service boleh melempar `HttpError`, karena galat itu adalah bahasa bersama API. Usulan #203 menaruh semua service dalam satu berkas sekitar 500 baris. Di sini service dibagi tiga per alur, dengan pola yang sama, supaya tiap berkas tetap di bawah 300 baris.

Handler mendapat tipe body dan jawaban dari skema Zod (`z.infer`), bukan tipe yang ditulis tangan. Pemeriksaan bersama tidak diduplikasi: `configuredAuth` (`src/http/guards.ts`) untuk akun yang belum diatur, dan `throwIfLimited` (`src/http/rate-limit.ts`) untuk 429.

### Domain lain ke depan

- Domain baru, atau domain yang berubah besar, memakai pola yang sama: `src/routes/<domain>-route.ts`, `src/<domain>/<domain>-handler.ts`, dan satu atau lebih `src/<domain>/<alur>-service.ts`. Skema Zod tetap di `src/<domain>/schemas.ts`.
- Route lama tidak dipindah sekaligus. Satu domain dipindah saat memang disentuh, dalam PR sendiri, dengan `docs/openapi.json` yang sama persis.
- Objek baru yang dipakai lebih dari satu route masuk `container-setup.ts`. Data pihak ketiga yang tidak boleh menjadi masukan AI dibuat di modul bootstrap yang mendaftarkan route-nya sendiri.

## Konsekuensi

- Positif: `app.ts` menjadi sekitar 30 baris dan setiap tahap punya berkas sendiri.
- Positif: logika akun terpisah dari HTTP, dan handler tetap diperiksa typecheck terhadap skema.
- Positif: pagar ADR-0052 dijaga oleh letak berkas, bukan hanya oleh daftar impor.
- Negatif: untuk sementara ada dua gaya route. Akun memakai tiga lapis, domain lain masih route berisi handler.
- Negatif: container mengumpulkan banyak objek di satu tempat, jadi setiap tambahan perlu diperiksa apakah memang dipakai bersama.
- Negatif: berkas `src/auth/` berganti nama, sehingga impor di route lain dan tes ikut berubah.

## Pro & Kontra tiap Opsi

### Tetap seperti sekarang

- Pro: tidak ada pemindahan berkas.
- Kontra: `app.ts` tetap mencampur semua tahap, dan handler akun tetap bercampur dengan definisi route.

### Pola #203, bertahap

- Pro: batas tanggung jawab jelas, dan setiap PR kecil serta mudah diperiksa.
- Kontra: dua gaya hidup berdampingan sampai semua domain dipindah.

### Pola #203 untuk semua domain sekaligus

- Pro: satu gaya di seluruh kode.
- Kontra: satu perubahan besar yang konflik dengan semua pekerjaan lain, dan sulit memastikan kontrak API tidak berubah.

## Referensi

- al-dioooo/akses-bogor-api#203: usulan awal oleh Rizky Ramadhan Agmer
- al-dioooo/akses-bogor-api#208: pembangunan ulang di atas `main`
- al-dioooo/akses-bogor-api#200: skema, pemeriksaan, dan pembantu di modul domain
- [ADR-0029](0029-akun-better-auth-dan-sesi-lewat-server-web.md), [ADR-0052](0052-petunjuk-aksesibilitas-dari-mapbox-dan-google.md)
