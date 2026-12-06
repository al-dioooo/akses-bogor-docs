# Decision Log (ADR)

Folder ini berisi catatan keputusan proyek AksesBogor dalam format [MADR](https://adr.github.io/madr/). Satu file berisi satu keputusan. Cakupannya semua jenis keputusan: produk, desain, teknis, dan proses.

## Kapan Menulis ADR

- Keputusan sulit dibalik atau berdampak ke lebih dari satu orang.
- Ada beberapa opsi yang masuk akal dan alasan memilih perlu diingat.
- Keputusan sudah tercermin di desain atau kode tetapi belum tercatat. Tulis secara retroaktif dan tandai demikian.

## Cara Menulis

1. Buat issue dengan template "Usulan keputusan (ADR)".
2. Salin [template.md](template.md) menjadi `NNNN-judul-singkat.md`, dengan `NNNN` nomor urut berikutnya (4 digit) dan judul dalam kebab-case.
3. Isi semua bagian. Status awal `Proposed`.
4. Buka pull request. Diskusi keputusan terjadi di PR.
5. Sebelum merge, ubah status menjadi `Accepted` atau `Rejected` sesuai hasil review.
6. Tambahkan baris di [index](#index).

## Status

| Status | Arti |
| --- | --- |
| `Proposed` | Diusulkan, belum diputuskan |
| `Accepted` | Disetujui dan berlaku |
| `Rejected` | Ditolak; tetap disimpan sebagai catatan |
| `Deprecated` | Tidak berlaku lagi, tanpa pengganti |
| `Superseded` | Digantikan ADR lain (tautkan penggantinya) |

ADR yang sudah `Accepted` tidak diubah isinya. Mengubah keputusan berarti menulis ADR baru yang men-supersede ADR lama, lalu memperbarui status ADR lama. Perbaikan typo dan link tetap boleh.

## Index

| No | Judul | Status | Tanggal |
| --- | --- | --- | --- |
| [0001](0001-mencatat-keputusan-dengan-madr.md) | Mencatat keputusan proyek dengan ADR format MADR | Accepted | 2026-10-21 |
| [0002](0002-bahasa-indonesia-untuk-dokumentasi.md) | Bahasa Indonesia sebagai bahasa dokumentasi | Accepted | 2026-10-21 |
| [0003](0003-github-issues-dan-alur-kontribusi.md) | GitHub Issues sebagai ticket tracker dan alur kontribusi repo docs | Accepted | 2026-10-21 |
| [0004](0004-empat-kategori-lokasi-untuk-mvp.md) | Empat kategori lokasi untuk MVP | Accepted | 2026-10-21 |
| [0005](0005-empat-fasilitas-aksesibilitas.md) | Empat fasilitas aksesibilitas dicatat sebagai tersedia atau tidak | Superseded oleh 0017 | 2026-10-21 |
| [0006](0006-laporan-warga-diverifikasi-sebelum-tayang.md) | Laporan warga lewat formulir tiga langkah, diverifikasi sebelum tayang | Accepted, sebagian di-supersede oleh 0057 | 2026-10-21 |
| [0007](0007-fondasi-visual-dari-desain-figma.md) | Fondasi visual mengikuti desain Figma, kecuali warna status | Superseded oleh 0009 | 2026-10-21 |
| [0008](0008-peta-leaflet-dan-openstreetmap.md) | Peta interaktif dengan Leaflet dan tile berbasis OpenStreetMap | Superseded oleh 0016 | 2026-10-21 |
| [0009](0009-design-system-kaca-ungu-inklusi.md) | Design system kaca dengan palet Ungu Inklusi | Superseded oleh 0027 | 2026-10-21 |
| [0010](0010-cakupan-wilayah-kota-bogor.md) | Cakupan wilayah MVP adalah Kota Bogor | Accepted | 2026-10-21 |
| [0011](0011-pelapor-wajib-login.md) | Pelapor wajib login | Accepted | 2026-10-21 |
| [0012](0012-web-mobile-first-pwa.md) | Web mobile-first yang bisa dipasang (PWA) | Accepted | 2026-10-21 |
| [0013](0013-tech-stack-nextjs-fastify.md) | Tech stack Next.js + Fastify, Neon, Azure, dan Cloudflare R2 | Accepted, sebagian di-supersede oleh 0025 dan 0048 | 2026-10-21 |
| [0014](0014-login-google-dan-kode-email.md) | Login dengan Google atau kode email | Accepted | 2026-10-21 |
| [0015](0015-input-lokasi-peta-gps-pencarian.md) | Lokasi laporan diisi lewat peta, lokasi perangkat, atau pencarian | Accepted | 2026-10-21 |
| [0016](0016-peta-dan-pencarian-mapbox.md) | Peta dan pencarian lokasi memakai Mapbox | Accepted | 2026-10-21 |
| [0017](0017-empat-jawaban-ketersediaan-fasilitas.md) | Empat jawaban untuk ketersediaan fasilitas | Accepted | 2026-10-21 |
| [0018](0018-status-pintu-masuk-dulu-dan-ringkasan-fasilitas.md) | Status "pintu masuk dulu" dan ringkasan "X dari Y fasilitas" | Accepted | 2026-10-21 |
| [0019](0019-verifikasi-tim-dan-mitra-terlatih.md) | Verifikasi oleh tim dan mitra terlatih | Accepted | 2026-10-21 |
| [0020](0020-antarmuka-bahasa-indonesia-siap-i18n.md) | Antarmuka berbahasa Indonesia dengan string siap i18n | Accepted | 2026-10-21 |
| [0021](0021-wcag-22-aa-dan-pengujian-berlapis.md) | WCAG 2.2 level AA sebagai syarat rilis, dengan pengujian berlapis | Accepted | 2026-10-21 |
| [0022](0022-tersedia-berarti-bisa-dipakai.md) | "Tersedia" berarti bisa dipakai, dengan alasan untuk "Tidak tersedia" | Accepted | 2026-10-21 |
| [0023](0023-hingga-sepuluh-foto-bertag-per-laporan.md) | Hingga sepuluh foto bertag per laporan | Accepted | 2026-10-21 |
| [0024](0024-data-setelah-akun-dihapus.md) | Data pribadi dihapus, data lokasi yang sudah terbit tetap tayang tanpa nama | Accepted | 2026-10-22 |
| [0025](0025-api-dan-postgresql-di-vps-sendiri.md) | API dan PostgreSQL berjalan di VPS milik tim | Accepted, sebagian di-supersede oleh 0026 | 2026-10-26 |
| [0026](0026-api-dan-postgresql-di-evergarden-oci.md) | API dan PostgreSQL produksi pindah ke Evergarden (OCI Batam) | Accepted, sebagian di-supersede oleh 0045, 0048, dan 0059 | 2026-10-31 |
| [0027](0027-design-system-datar-dan-ilustrasi-3d.md) | Design system datar dengan ilustrasi lingkungan 3D | Accepted, sebagian di-supersede oleh 0028 | 2026-10-31 |
| [0028](0028-adegan-3d-three-js-untuk-hero-dan-rute.md) | Adegan 3D three.js untuk hero dan Rute ke pintu, pengganti ilustrasi AI | Accepted | 2026-11-01 |
| [0029](0029-akun-better-auth-dan-sesi-lewat-server-web.md) | Akun dengan Better Auth di API, sesi disimpan server web | Accepted | 2026-11-07 |
| [0030](0030-email-transaksional-resend.md) | Email transaksional lewat Resend | Accepted | 2026-11-07 |
| [0031](0031-foto-laporan-di-bucket-r2-privat.md) | Foto laporan diproses API dan disimpan di bucket R2 privat sampai terbit | Accepted | 2026-11-07 |
| [0032](0032-pencarian-tempat-lewat-api-mapbox-search-box.md) | Pencarian tempat di formulir laporan lewat API dengan Mapbox Search Box | Accepted | 2026-11-07 |
| [0033](0033-isi-dulu-masuk-saat-kirim-dan-draf-di-perangkat.md) | Formulir laporan diisi dulu, masuk saat kirim, dan draf disimpan di perangkat | Accepted | 2026-11-07 |
| [0034](0034-batas-kecamatan-dari-openstreetmap.md) | Batas kecamatan Kota Bogor dari OpenStreetMap | Accepted | 2026-11-07 |
| [0035](0035-peran-dan-panel-verifikator-di-web-yang-sama.md) | Peran disimpan di akun, admin pertama lewat skrip server, panel verifikator di web yang sama | Accepted | 2026-11-08 |
| [0036](0036-keputusan-verifikasi-dan-klarifikasi-di-laporan-saya.md) | Keputusan verifikasi per jawaban, dan klarifikasi dijawab di Laporan saya | Accepted | 2026-11-08 |
| [0037](0037-foto-dikaburkan-di-api-dan-asli-dihapus.md) | Foto dikaburkan API saat terbit, dan foto asli dihapus | Accepted | 2026-11-08 |
| [0038](0038-log-audit-perubahan-data.md) | Log audit mencatat perubahan data tanpa data pribadi | Accepted | 2026-11-08 |
| [0039](0039-email-status-laporan.md) | Email status laporan dikirim setelah keputusan dan dicoba ulang selama 3 hari | Accepted | 2026-11-08 |
| [0040](0040-syarat-layanan-lisensi-laporan-dan-persetujuan.md) | Pelapor memberi izin luas atas laporan, dan Syarat Layanan disetujui lewat tombol Lengkapi Akun | Accepted | 2026-11-08 |
| [0041](0041-halaman-edukasi-sebagai-draf-sampai-ditinjau-komunitas.md) | Halaman edukasi Aksesibilitas, Disabilitas, dan Tips tayang sebagai draf sampai ditinjau komunitas | Accepted | 2026-11-09 |
| [0042](0042-agen-rute-jalan-kaki-dan-informasi-aksesibilitas.md) | Aplikasi menampilkan rute jalan kaki ke pintu masuk, dan agen dengan model gratis OpenRouter menjawab soal aksesibilitas tujuan | Accepted, sebagian di-supersede oleh 0047 dan 0050 | 2026-11-22 |
| [0043](0043-agen-untuk-kontributor-dengan-model-gratis-openrouter.md) | Agen AksesBogor membantu kontributor menemukan tempat yang belum dipetakan, dengan model gratis OpenRouter, prioritas kecamatan, dan kartu dinamis | Proposed, sebagian di-supersede oleh 0047, 0050, dan 0054 | 2026-11-22 |
| [0044](0044-retrieval-dengan-stemmer-dan-padanan-kata.md) | Retrieval basis pengetahuan memakai stemmer bahasa Indonesia, padanan kata, dan peringkat yang diperbaiki | Proposed | 2026-11-22 |
| [0045](0045-alamat-staging-di-aldio-dev.md) | Alamat staging web, API, dan foto pindah ke aldio.dev, dengan `akses-bogor.vercel.app` sebagai alias | Accepted, sebagian di-supersede oleh 0048 | 2026-11-22 |
| [0046](0046-dasbor-akun-di-route-group-dengan-ringkasan-per-peran.md) | Dasbor akun di route group yang sama, dengan Ringkasan per peran dan URL lama tetap | Proposed | 2026-11-22 |
| [0047](0047-model-agen-kontributor-claude-haiku-lewat-claude-api.md) | Model agen kontributor: Claude Haiku 5.5 lewat Claude API, OpenRouter tetap bisa dipilih tanpa cadangan otomatis | Accepted | 2026-11-22 |
| [0048](0048-web-di-host-sendiri-di-evergarden-oci.md) | Web di-host sendiri di Evergarden dengan systemd dan `next start`, di-deploy dari `release` seperti API, dengan rollback otomatis | Accepted, sebagian di-supersede oleh 0059 | 2026-11-22 |
| [0049](0049-lapisan-kandidat-openstreetmap-belum-ada-data.md) | Tempat OpenStreetMap tampil di Peta sebagai kandidat "Belum ada data" yang terpisah, tanpa status, dengan atribusi ODbL dan ajakan melapor | Accepted | 2026-11-22 |
| [0050](0050-asisten-rute-publik.md) | Asisten rute publik untuk semua pengunjung, dengan kartu rute dari aplikasi dan jatah per IP | Accepted, sebagian di-supersede oleh 0054 | 2026-11-23 |
| [0051](0051-kelola-tempat-oleh-admin-dan-terbit-langsung.md) | Admin mengelola tempat dan boleh menerbitkan laporannya sendiri, dengan label publik "Diterbitkan langsung oleh admin" | Accepted | 2026-11-23 |
| [0052](0052-petunjuk-aksesibilitas-dari-mapbox-dan-google.md) | Petunjuk aksesibilitas Mapbox dan Google tampil langsung dengan label "belum diperiksa tim", tanpa disimpan, tanpa diberikan ke AI, dan bisa dimatikan | Accepted, sebagian di-supersede oleh 0057 | 2026-11-23 |
| [0053](0053-peta-tematik-dan-batas-kota.md) | Peta menampilkan batas Kota Bogor, ikon kategori di setiap marker, dan pemilih peta tematik per kecamatan yang selalu menyebut sumber datanya | Accepted | 2026-11-26 |
| [0054](0054-agen-ai-satu-pintu.md) | Satu Agen AI di `/agen` untuk semua pengunjung, dengan alat kontributor bagi akun yang sudah masuk | Accepted | 2026-11-26 |
| [0055](0055-rute-pejalan-kaki-aksesibel-dengan-valhalla.md) | Rute pejalan kaki dari data OpenStreetMap lewat Valhalla di server sendiri, dengan profil kursi roda dan peringatan kelengkapan data | Accepted | 2026-11-26 |
| [0056](0056-impor-atribut-aksesibilitas-google-maps-lewat-apify.md) | Atribut aksesibilitas Google Maps untuk kandidat OSM diambil lewat aktor Apify, dicocokkan per titik, dan disimpan sebagai salinan pihak ketiga | Accepted | 2026-11-26 |
| [0057](0057-verifikasi-dengan-bukti-street-view.md) | Data yang belum diperiksa diverifikasi dari bukti Street View dengan label "Diverifikasi dari Street View", dan yang tidak terjawab disembunyikan tanpa dihapus | Accepted, sebagian di-supersede oleh 0058 | 2026-11-27 |
| [0058](0058-tempat-street-view-tampil-sebagai-terverifikasi-tim.md) | Tempat dari Street View tampil di publik dan di Agen AI sebagai terverifikasi tim; asal datanya tetap di database, log audit, Kelola tempat, dan keterangan foto | Accepted | 2026-11-27 |
| [0059](0059-produksi-pindah-ke-server-tim-di-karawang.md) | Produksi (API, web, PostgreSQL, Valhalla, dan cadangan) pindah dari Evergarden OCI ke server milik tim di Karawang, dengan tata letak dan alur rilis yang sama | Accepted | 2026-11-27 |
| [0060](0060-struktur-api-bootstrap-dan-lapisan-route-handler-service.md) | Struktur API: penyusunan aplikasi di `src/bootstrap/`, akun dalam lapisan route, handler, dan service, dan domain lain mengikuti bertahap | Proposed | 2026-12-06 |
| [0061](0061-server-dev-publik-di-evergarden-mengikuti-main.md) | Server dev publik di Evergarden: `next dev` dan `tsx watch` mengikuti `main` dengan sinkronisasi otomatis, database dari seed, publik dengan `noindex`, R2 mati, dan Valhalla sendiri untuk dev | Accepted | 2026-12-07 |
