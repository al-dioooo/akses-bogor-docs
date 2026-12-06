# Runbook Server Dev di Evergarden

| | |
| --- | --- |
| Status | Berjalan sejak 2026-12-07 |
| Berlaku untuk | Evergarden OCI, server dev publik ([ADR-0061](../decisions/0061-server-dev-publik-di-evergarden-mengikuti-main.md)) |
| Issue | #178 |

Server dev menjalankan `next dev` dan `tsx watch` dari `main` terbaru, dengan database sendiri yang diisi seed. Ini bukan produksi: produksi ada di fatir-mitya ([ADR-0059](../decisions/0059-produksi-pindah-ke-server-tim-di-karawang.md)). Perintah `sudo` dijalankan admin Evergarden.

## 1. Bagian-bagiannya

| Bagian | Nilai |
| --- | --- |
| Web | <https://akses-bogor-dev.aldio.dev> → 127.0.0.1:8091, `akses-bogor-dev-web.service` (`next dev`) |
| API | <https://akses-bogor-api-dev.aldio.dev> → 127.0.0.1:8090, `akses-bogor-dev-api.service` (`tsx watch src/server.ts`) |
| Valhalla | 127.0.0.1:8002, `akses-bogor-dev-valhalla.service` (kontainer `akses-bogor-valhalla:3.9.3`), ubin dari `~/dev/akses-bogor/.valhalla/aktif` |
| Sinkronisasi | `akses-bogor-dev-sync.timer` setiap 3 menit → `akses-bogor-dev-sync.service` |
| Checkout | `/home/aliceevr/dev/akses-bogor/wt/dev-server-web` dan `.../wt/dev-server-api`, worktree detached dari clone di `~/dev/akses-bogor`. Jangan diedit; sinkronisasi menolak checkout yang punya perubahan lokal |
| Environment | `/etc/akses-bogor-dev/web.env` dan `/etc/akses-bogor-dev/api.env` (root:aliceevr, 0640). Salinannya di `~/credentials/akses-bogor/dev/` (0600), juga `db.env` |
| Database | `aksesbogor_dev` (role `aksesbogor_dev`) di cluster PostgreSQL 17 `17/main`, 127.0.0.1:5433 |
| Data dev | `/var/lib/akses-bogor-dev/`: foto (`foto/`), branch pilihan (`ref-web`, `ref-api`), dan commit terakhir yang berhasil disinkronkan |
| Skrip | `/usr/local/bin/akses-bogor-dev` → `/usr/local/lib/akses-bogor-dev/akses-bogor-dev`. Sumber skrip dan unit ada di [server-dev/](server-dev/) |
| Tunnel | Cloudflare Tunnel "Evergarden OCI", dikelola di dashboard Cloudflare Zero Trust, dengan header `X-Robots-Tag: noindex, nofollow` |

Setup dev lama di port 3470 dan 8470 (tmux `akses-dev`, `~/dev/akses-bogor-dev`) terpisah dan tidak dipakai server ini. Unit produksi lama di Evergarden (`akses-bogor-api`, `akses-bogor-web`, dan timer deploy-nya) tetap `disabled` dan tidak boleh dinyalakan.

## 2. Perintah Sehari-hari

```bash
akses-bogor-dev status                                   # branch, commit, keadaan service, sinkronisasi terakhir
journalctl -u akses-bogor-dev-web -f                     # log web; ganti -web dengan -api, -valhalla, atau -sync
sudo systemctl restart akses-bogor-dev-web               # setelah web.env diubah; -api untuk api.env
sudo systemctl start akses-bogor-dev-sync.service        # sinkronkan sekarang tanpa menunggu timer
```

## 3. Mencoba Branch PR

```bash
akses-bogor-dev pakai web fix/nama-branch   # web dev dari branch itu; API tetap
akses-bogor-dev pakai api feature/nama      # API dev dari branch itu
akses-bogor-dev pakai web main              # kembali ke main
```

`pakai` hanya menerima branch yang ada di repo tim (`origin`), langsung menyinkronkan, me-restart service-nya, dan mencetak log sinkronisasi. Setelah itu branch tersebut ikut ditarik setiap 3 menit. Bila branch-nya dihapus di GitHub, misalnya setelah PR di-merge, sinkronisasi berikutnya kembali ke `main` sendiri. Setelah force-push, jalankan `pakai` lagi dengan branch yang sama.

Branch API yang membawa migrasi baru ikut menjalankan migrasinya di `aksesbogor_dev`. Kembali ke `main` tidak membatalkan migrasi itu. Bila skema jadi tidak cocok, bangun ulang database (bagian 5).

## 4. Cara Kerja Sinkronisasi

Untuk setiap repo, `akses-bogor-dev sync`:

1. Mengambil `origin/<branch>` (bawaan `main`).
2. Berhenti dengan galat bila checkout punya perubahan lokal, atau bila branch yang sama tidak lagi fast-forward.
3. Checkout commit terbaru secara detached. `next dev` dan `tsx watch` memuat ulang berkas yang berubah sendiri.
4. Menjalankan `pnpm install --frozen-lockfile` bila `package.json`, `pnpm-lock.yaml`, atau `pnpm-workspace.yaml` berubah, dan `drizzle-kit migrate` dengan `api.env` bila ada perubahan di `drizzle/`.
5. Me-restart service yang dependensinya atau branch-nya berubah. Restart dijalankan root lewat `ExecStopPost=+` dan hanya untuk dua unit dev.

Perubahan dihitung dari commit terakhir yang berhasil, jadi install atau migrasi yang gagal dicoba lagi pada putaran berikutnya. Galat terlihat di `systemctl status akses-bogor-dev-sync` dan `journalctl -u akses-bogor-dev-sync`.

## 5. Database

```bash
set -a; . ~/credentials/akses-bogor/dev/db.env; set +a; psql   # masuk ke aksesbogor_dev
```

Membangun ulang dari kosong (semua akun dan laporan dev hilang):

```bash
sudo systemctl stop akses-bogor-dev-api
sudo -u postgres psql -p 5433 -c 'DROP DATABASE aksesbogor_dev' -c 'CREATE DATABASE aksesbogor_dev OWNER aksesbogor_dev'
sudo -u postgres psql -p 5433 -d aksesbogor_dev -c 'CREATE EXTENSION postgis' -c 'CREATE EXTENSION pg_trgm'
cd ~/dev/akses-bogor/wt/dev-server-api
(set -a; . /etc/akses-bogor-dev/api.env; set +a; corepack pnpm exec drizzle-kit migrate && corepack pnpm exec tsx scripts/seed.ts)
sudo systemctl start akses-bogor-dev-api
```

Seed mengisi 6 kecamatan dan 7 lokasi contoh. Basis pengetahuan Agen AI kosong sampai skrip `pnpm pengetahuan:*` dijalankan dengan `api.env` yang sama; skrip itu mengunduh dari sumber luar (lihat README akses-bogor-api).

## 6. Yang Menyala dan yang Mati

| Fitur | Di dev | Alasan |
| --- | --- | --- |
| Peta dan pencarian tempat (Mapbox) | Menyala | Token yang sama dengan produksi, dari `~/credentials/akses-bogor/mapbox.env` |
| Email kode masuk dan status laporan (Resend) | Menyala | Pengirim `AksesBogor Dev <noreply-dev@mailer.aldio.dev>` supaya tidak tertukar dengan produksi |
| Masuk dengan Google | Menyala setelah origin dev ditambahkan di Google Cloud | Client OAuth yang sama dengan produksi |
| Agen AI dan asisten rute | Menyala, `AGENT_REQUESTS_PER_DAY=20` dan `ROUTE_ASSISTANT_QUESTIONS_PER_DAY=30` | Alamatnya publik dan setiap pertanyaan memakai saldo Claude API |
| Foto laporan | Disk, `/var/lib/akses-bogor-dev/foto` | R2 kosong, supaya foto dev tidak pernah masuk bucket produksi. Foto yang sudah terbit tidak tampil karena `PHOTO_PUBLIC_URL` kosong |
| Rute OpenStreetMap (Valhalla) | Menyala, Valhalla dev di host ini | Valhalla produksi hanya mendengar di 127.0.0.1 di fatir-mitya. Ubin dev tidak diperbarui otomatis (bagian 6a) |
| Petunjuk Mapbox dan Google, Apify | Mati | Setiap panggilan berbayar, dan tidak ada API key Google Maps atau token Apify untuk dev |
| Prioritas kecamatan dari data disabilitas | Mati | Izin Diskominfo Kota Bogor belum ada |
| Pengindeksan | Mati | `SITE_INDEXABLE` kosong dan header `X-Robots-Tag` dari Cloudflare |

### 6a. Memperbarui Ubin Valhalla

Ubin dibangun 2026-11-26 dari ekstrak Jawa 2026-11-25. Timer ubin mingguan tidak dipasang, karena setiap pembaruan mengunduh ekstrak Jawa 900 MB. Untuk memperbarui dengan tangan (puncak memori sekitar 1,9 GB):

```bash
cd ~/dev/akses-bogor/wt/dev-server-api
VALHALLA_DATA_DIR=~/dev/akses-bogor/.valhalla deploy/valhalla/ubin.sh   # tambah --lokal untuk memakai ekstrak yang sudah ada
sudo systemctl restart akses-bogor-dev-valhalla
```

API membaca ulang `jalur.json` sendiri dalam satu menit.

Rahasia di `/etc/akses-bogor-dev/` (`BETTER_AUTH_SECRET`, `WEB_SERVER_SECRET`, password database) khusus dev. Jangan menyalinnya ke produksi, dan jangan menyalin rahasia produksi ke sini.

## 7. Di Luar Host

- Cloudflare: DNS dan public hostname `akses-bogor-dev.aldio.dev` → `http://127.0.0.1:8091` dan `akses-bogor-api-dev.aldio.dev` → `http://127.0.0.1:8090` di tunnel "Evergarden OCI", serta header `X-Robots-Tag`. Websocket harus tetap menyala supaya hot reload jalan.
- Google Cloud, client OAuth AksesBogor: tambahkan `https://akses-bogor-dev.aldio.dev` di Authorized JavaScript origins. Redirect URI tidak dipakai, karena web memakai ID token dari Google Identity Services.

## 8. Memasang Ulang

Dari root clone akses-bogor-docs, dengan worktree dan database dari bagian 1 dan 5 sudah ada, dan `api.env`/`web.env` di `~/credentials/akses-bogor/dev/`:

```bash
sudo install -d -m 750 -o root -g aliceevr /etc/akses-bogor-dev
sudo install -m 640 -o root -g aliceevr ~/credentials/akses-bogor/dev/{api,web}.env /etc/akses-bogor-dev/
sudo install -d -m 755 /usr/local/lib/akses-bogor-dev
sudo install -m 755 operations/server-dev/akses-bogor-dev /usr/local/lib/akses-bogor-dev/
sudo ln -sf /usr/local/lib/akses-bogor-dev/akses-bogor-dev /usr/local/bin/akses-bogor-dev
sudo install -d -m 750 -o aliceevr -g aliceevr /var/lib/akses-bogor-dev
sudo install -m 644 operations/server-dev/akses-bogor-dev-*.service operations/server-dev/akses-bogor-dev-sync.timer /etc/systemd/system/
sudo systemctl daemon-reload
docker build -t akses-bogor-valhalla:3.9.3 ~/dev/akses-bogor/wt/dev-server-api/deploy/valhalla
sudo systemctl enable --now akses-bogor-dev-valhalla akses-bogor-dev-api akses-bogor-dev-web akses-bogor-dev-sync.timer
```

Web memerlukan `ALLOWED_DEV_ORIGINS=akses-bogor-dev.aldio.dev` (akses-bogor-web#302). Tanpa itu, `next dev` menjawab 403 untuk `/_next/*` dan websocket HMR yang datang dari alamat dev.

## 9. Memeriksa dari Host

Permintaan dari cloudflared membawa `Host` publik dan `X-Forwarded-Proto: https`. Tiru itu saat memeriksa:

```bash
curl -s -o /dev/null -w '%{http_code}\n' -H 'Host: akses-bogor-dev.aldio.dev' -H 'X-Forwarded-Proto: https' http://127.0.0.1:8091/
curl -s -o /dev/null -w '%{http_code}\n' -H 'Host: akses-bogor-dev.aldio.dev' -H 'X-Forwarded-Proto: https' http://127.0.0.1:8091/lokasi/00000000-0000-4000-8000-000000000000
curl -s -H 'Host: akses-bogor-api-dev.aldio.dev' -H 'X-Forwarded-Proto: https' http://127.0.0.1:8090/healthz
```

Yang diharapkan: `200`, `404` (bukan 500), dan `{"status":"ok"}`.
