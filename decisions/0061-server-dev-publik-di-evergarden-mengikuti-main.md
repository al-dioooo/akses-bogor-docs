# ADR-0061: Server Dev Publik di Evergarden Mengikuti `main` dengan Hot Reload

- Status: Accepted
- Tanggal: 2026-12-07
- Pengambil keputusan: Pemilik proyek
- Issue: #178

## Konteks dan Masalah

Sejak [ADR-0059](0059-produksi-pindah-ke-server-tim-di-karawang.md), produksi berjalan di fatir-mitya dan Evergarden OCI menjadi host pengembangan. Perubahan yang sudah di-merge ke `main` baru bisa dicoba tim setelah rilis ke produksi, atau dengan menjalankan web dan API sendiri. Setup dev di Evergarden sejak 2026-11-09 (port 3470 dan 8470, di tmux) hanya bisa dibuka lewat tunnel SSH dan diperbarui dengan tangan. Tim butuh satu alamat yang bisa dibuka dari ponsel dan laptop untuk mencoba `main` terbaru dan sesekali branch PR. Bagaimana server itu dijalankan, data apa yang boleh ada di sana, dan layanan pihak ketiga mana yang dinyalakan?

## Decision Drivers

- Perubahan di `main` terlihat dalam beberapa menit tanpa langkah manual.
- Produksi tidak tersentuh: tidak ada data, rahasia, bucket R2, atau tunnel produksi yang dipakai.
- Bisa dibuka tanpa SSH, tetapi tidak masuk mesin pencari.
- Evergarden dipakai bersama aplikasi lain dan tidak punya swap, jadi memori dibatasi.
- Biaya layanan berbayar (Claude API, Mapbox, Resend) tetap kecil walaupun alamatnya publik.

## Opsi yang Dipertimbangkan

1. `next dev` dan `tsx watch` dari checkout yang ditarik otomatis dari `main`, database dari seed, publik dengan `noindex`
2. Build seperti produksi dari `main` dengan deploy timer ([ADR-0048](0048-web-di-host-sendiri-di-evergarden-oci.md)), database dari seed
3. Opsi 1 dengan salinan database produksi
4. Opsi 1 di balik Cloudflare Access

## Keputusan

Opsi terpilih: "`next dev` dan `tsx watch` dari `main`, database dari seed, publik dengan `noindex`", karena perubahan langsung terlihat lewat hot reload, tidak ada data pribadi dari produksi yang disalin, dan tim bisa membuka alamatnya tanpa akun Cloudflare.

| Bagian | Pilihan |
| --- | --- |
| Alamat | <https://akses-bogor-dev.aldio.dev> (web) dan <https://akses-bogor-api-dev.aldio.dev> (API) lewat Cloudflare Tunnel "Evergarden OCI" ke 127.0.0.1:8091 dan 127.0.0.1:8090. Tidak ada port yang dibuka ke internet |
| Proses | `akses-bogor-dev-web.service` (`next dev`, MemoryMax 3G) dan `akses-bogor-dev-api.service` (`tsx watch`, MemoryMax 768M), keduanya sebagai user `aliceevr` dan menyala saat boot |
| Kode | Worktree khusus `wt/dev-server-web` dan `wt/dev-server-api` yang mengikuti `origin/main` secara fast-forward. `akses-bogor-dev-sync.timer` menariknya setiap 3 menit, lalu menjalankan `pnpm install` bila lockfile berubah dan migrasi bila ada berkas migrasi baru. Satu repo bisa diarahkan ke branch PR dengan `akses-bogor-dev pakai`; server kembali ke `main` sendiri setelah branch itu dihapus |
| Database | Database `aksesbogor_dev` dengan role dan password sendiri di cluster PostgreSQL 17 yang sudah ada, dibangun dari migrasi dan `pnpm db:seed`. Tidak ada data produksi |
| Rahasia | `BETTER_AUTH_SECRET`, `WEB_SERVER_SECRET`, dan password database dibuat baru khusus dev, di `/etc/akses-bogor-dev/` |
| Indeks | `SITE_INDEXABLE` kosong, jadi semua halaman `noindex` dan `robots.txt` melarang semua crawler, ditambah header `X-Robots-Tag: noindex, nofollow` dari Cloudflare |
| Menyala | Mapbox (token yang sama dengan produksi), Resend dengan pengirim "AksesBogor Dev", Masuk dengan Google (client yang sama, origin dev ditambahkan), dan Agen AI lewat Claude API dengan batas harian kecil |
| Rute OpenStreetMap | Valhalla dev sendiri, `akses-bogor-dev-valhalla.service` di 127.0.0.1:8002 (batas 512 MB), dari ubin di `~/dev/akses-bogor/.valhalla`. Valhalla produksi tidak dipakai: ia hanya mendengar di 127.0.0.1 di fatir-mitya, server itu kecil, dan klien Valhalla di API tidak mengirim kredensial |
| Mati | R2 (foto dev disimpan di disk, tidak pernah ke bucket produksi), Apify, petunjuk penyedia (berbayar), dan data disabilitas (belum ada izin Diskominfo) |

Cara menjalankan dan memeriksanya ada di [runbook server dev](../operations/server-dev.md).

## Konsekuensi

- Positif: merge ke `main` terlihat di alamat dev dalam sekitar 3 menit, dan branch PR bisa dicoba di ponsel sebelum di-merge.
- Positif: produksi dan datanya tidak dipakai sama sekali. Database dev bisa dibuang dan dibangun ulang dari seed kapan saja.
- Negatif: siapa pun yang tahu alamatnya bisa membuat akun, mengirim laporan dengan foto, dan memakai Agen AI. Email dan laporan penguji tersimpan di Evergarden (OCI, Batam). Kebijakan Privasi produksi tidak menyebut server dev, jadi akun di dev sebaiknya hanya untuk tim. Bila penguji di luar tim diundang, server dev perlu dicatat di [catatan kegiatan pemrosesan](../product/catatan-kegiatan-pemrosesan.md).
- Negatif: biaya Agen AI dan email dibatasi angka harian, bukan oleh siapa yang memakai. Batasnya ada di `/etc/akses-bogor-dev/api.env`.
- Negatif: `next dev` lebih lambat dan lebih boros memori daripada `next start`, dan perilakunya (overlay galat, tanpa cache build) tidak sama dengan produksi. Server dev bukan pengganti uji sebelum rilis.
- Negatif: foto yang sudah terbit tidak tampil, karena tanpa R2 tidak ada `PHOTO_PUBLIC_URL`. Agen AI belum punya basis pengetahuan sampai skrip `pnpm pengetahuan:*` dijalankan di database dev. Ubin Valhalla dev tidak diperbarui otomatis, jadi rute dev bisa memakai data OpenStreetMap yang lebih lama daripada produksi.
- Negatif: kode dari branch yang dipilih langsung jalan dengan rahasia dev. Sinkronisasi hanya mengambil dari repo tim (`origin`), bukan dari fork.

## Pro & Kontra tiap Opsi

### Opsi 1: hot reload dari `main`, seed, publik dengan `noindex`

- Pro: tanpa build, perubahan terlihat cepat; tanpa data produksi; bisa dibuka siapa pun di tim.
- Kontra: memori `next dev` lebih besar; alamat publik bisa dipakai orang luar.

### Opsi 2: build seperti produksi

- Pro: perilaku sama dengan produksi; skrip deploy ADR-0048 sudah ada.
- Kontra: setiap perubahan menunggu build sekitar 20 detik dengan puncak memori 2 GB; branch PR butuh langkah deploy terpisah.

### Opsi 3: salinan database produksi

- Pro: data mirip kenyataan untuk dicoba.
- Kontra: menyalin email dan laporan pengguna ke host lain tanpa dasar di Kebijakan Privasi ([ADR-0059](0059-produksi-pindah-ke-server-tim-di-karawang.md) justru meminta salinan lama di Evergarden dihapus).

### Opsi 4: Cloudflare Access

- Pro: hanya anggota tim yang bisa membuka.
- Kontra: setiap penguji butuh login Access, dan Masuk dengan Google di dalam aplikasi perlu diuji di balik dua lapis login.

## Referensi

- [Runbook server dev](../operations/server-dev.md)
- akses-bogor-web#302 dan akses-bogor-web#303: `ALLOWED_DEV_ORIGINS` supaya `next dev` menerima HMR dari alamat dev
- [ADR-0048](0048-web-di-host-sendiri-di-evergarden-oci.md), [ADR-0059](0059-produksi-pindah-ke-server-tim-di-karawang.md)
