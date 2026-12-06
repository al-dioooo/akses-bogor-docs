# PRD: AksesBogor MVP

| | |
| --- | --- |
| Status | Draft |
| Versi | 0.6 |
| Tanggal | 2026-12-05 |
| Pemilik | Tim AksesBogor |
| Issue | #14, #172 |

Bagian yang ditandai *(usulan)* belum menjadi keputusan dan perlu disepakati lewat review PR atau ADR.

## 1. Ringkasan

AksesBogor adalah web mobile-first yang membantu difabel dan pendampingnya mengetahui aksesibilitas fasilitas publik di Kota Bogor sebelum berangkat. Data lokasi berasal dari laporan warga yang sudah login, lalu diverifikasi tim sebelum tayang. Admin juga bisa menerbitkan tempat langsung dengan label publik tersendiri ([ADR-0051](../decisions/0051-kelola-tempat-oleh-admin-dan-terbit-langsung.md)), dan tim memverifikasi tempat dari bukti gambar Street View ([ADR-0057](../decisions/0057-verifikasi-dengan-bukti-street-view.md), [ADR-0058](../decisions/0058-tempat-street-view-tampil-sebagai-terverifikasi-tim.md)). MVP mencakup empat kategori tempat (Kampus, Masjid, Halte, Rumah Sakit) dan empat fasilitas (Ramp, Toilet Difabel, Guiding Block, Lift), dibangun dengan design system datar berpalet "Ungu Inklusi" dan ilustrasi adegan 3D ([ADR-0027](../decisions/0027-design-system-datar-dan-ilustrasi-3d.md), [ADR-0028](../decisions/0028-adegan-3d-three-js-untuk-hero-dan-rute.md)).

## 2. Masalah

- Difabel sulit mengetahui sebelum berangkat apakah sebuah tempat bisa dipakai: ada ramp atau tidak, toilet difabel, guiding block, atau lift *(asumsi, perlu divalidasi lewat riset pengguna)*.
- Akibatnya perjalanan bisa sia-sia, pengguna bergantung pada orang lain, atau terjebak di lokasi yang ternyata tidak aksesibel.
- Informasi yang ada tersebar dan tidak terverifikasi, sehingga sulit dipercaya *(asumsi)*.

## 3. Tujuan dan Non-tujuan

### Tujuan

| ID | Tujuan |
| --- | --- |
| G1 | Pengguna bisa menilai aksesibilitas sebuah tempat di Kota Bogor dalam waktu kurang dari satu menit sejak membuka situs. |
| G2 | Warga bisa melaporkan tempat dari ponsel, langsung di lokasi, dalam waktu kurang dari tiga menit. |
| G3 | Semua data yang tayang sudah diverifikasi tim, dan pengguna bisa melihat kapan terakhir diverifikasi. |
| G4 | Produk sendiri memenuhi WCAG 2.2 level AA ([ADR-0021](../decisions/0021-wcag-22-aa-dan-pengujian-berlapis.md)). |

**Keadaan G3 saat ini.** Sejak [ADR-0051](../decisions/0051-kelola-tempat-oleh-admin-dan-terbit-langsung.md) dan [ADR-0057](../decisions/0057-verifikasi-dengan-bukti-street-view.md), laporan warga yang diverifikasi orang kedua bukan lagi satu-satunya jalur data tayang:

- Tempat yang diterbitkan langsung oleh admin tayang tanpa pemeriksaan orang kedua, dengan label publik "Diterbitkan langsung oleh admin" dan tidak pernah ditulis "Diverifikasi" (FR-81).
- Tempat yang dinilai tim dari gambar Street View tayang dengan label verifikasi tim biasa. Asal datanya hanya terlihat publik di keterangan foto (FR-83, [ADR-0058](../decisions/0058-tempat-street-view-tampil-sebagai-terverifikasi-tim.md)).
- Kandidat OpenStreetMap dan petunjuk dari sumber lain tampil terpisah dengan label "belum diperiksa tim" dan tidak dihitung sebagai data AksesBogor (FR-70, FR-73).

Rumusan G3 sendiri belum diubah lewat ADR; lihat [bagian 14](#14-pertanyaan-terbuka).

### Non-tujuan untuk MVP

- Wilayah di luar Kota Bogor ([ADR-0010](../decisions/0010-cakupan-wilayah-kota-bogor.md)).
- Aplikasi native Android atau iOS ([ADR-0012](../decisions/0012-web-mobile-first-pwa.md)).
- Navigasi langsung belokan demi belokan yang mengikuti posisi pengguna. Agen AI (FR-60 sampai FR-66) hanya menampilkan kartu rute jalan kaki, dan tidak pernah menjamin sebuah rute bisa dilewati ([ADR-0050](../decisions/0050-asisten-rute-publik.md), [ADR-0055](../decisions/0055-rute-pejalan-kaki-aksesibel-dengan-valhalla.md)).
- Ulasan bebas, rating bintang, komentar, atau forum.
- Kategori dan fasilitas di luar daftar MVP ([ADR-0004](../decisions/0004-empat-kategori-lokasi-untuk-mvp.md), [ADR-0017](../decisions/0017-empat-jawaban-ketersediaan-fasilitas.md)).
- Antarmuka dwibahasa.

## 4. Pengguna

| Peran | Kebutuhan utama | Kebutuhan aksesibilitas |
| --- | --- | --- |
| Pengguna kursi roda | Tahu ada ramp, lift, dan toilet difabel sebelum berangkat | Target sentuh besar; informasi tersedia di peta dan daftar |
| Pengguna tunanetra dan low vision | Tahu ada guiding block; memahami status tempat | Semua informasi berupa teks untuk pembaca layar; kontras AA; zoom 200% |
| Pendamping dan keluarga | Merencanakan kunjungan bersama difabel | Ringkasan cepat di halaman detail |
| Kontributor (warga, mahasiswa) | Melapor cepat dari ponsel di lokasi | Login dan formulir yang sederhana |
| Verifikator (tim AksesBogor) | Memeriksa, memperbaiki, dan menerbitkan laporan | Antrean yang jelas dan alasan penolakan yang terstandar |
| Admin (tim AksesBogor) | Mengelola tempat, menerbitkan langsung, menurunkan tempat, dan mengatur tim verifikator | Daftar dengan saringan dan riwayat setiap tempat |

## 5. Cakupan MVP

| Area | Isi | Desain |
| --- | --- | --- |
| Beranda | Kategori, edukasi singkat, statistik dampak, ajakan melapor | Landing · DS v1 |
| Explore | Pencarian, filter, daftar lokasi | Explore · DS v1 |
| Peta | Marker per status dan kategori, batas kota, legenda, tampilan daftar, kandidat "Belum ada data", peta tematik | Map · DS v1; tambahan sesudahnya tanpa frame Figma |
| Detail lokasi | Status, fasilitas, ringkasan "X dari Y", foto, peta mini | Detail · DS v1 |
| Akun | Daftar, masuk, keluar, profil, hapus akun, dasbor menurut peran *(usulan)* | Masuk, Kode Masuk, Lengkapi Akun, Akun Saya, Hapus Akun (desktop dan mobile) |
| Laporkan tempat | Formulir tiga langkah, edit lokasi, laporkan kekurangan | Laporkan · Langkah 1–3 · DS v1, Laporan Berhasil · DS v1 |
| Panel verifikator | Antrean, pemeriksaan, terbit, klarifikasi, atau tolak, cek ulang, Tim verifikator | Tanpa frame Figma; dibangun langsung di web ([ADR-0035](../decisions/0035-peran-dan-panel-verifikator-di-web-yang-sama.md)) |
| Kelola tempat | Daftar tempat, tambah, ubah, turunkan, terbit langsung oleh admin | Tanpa frame Figma ([ADR-0051](../decisions/0051-kelola-tempat-oleh-admin-dan-terbit-langsung.md)) |
| Notifikasi | Email status laporan | Tanpa frame Figma ([ADR-0039](../decisions/0039-email-status-laporan.md)) |
| Halaman statis | Tentang, Kebijakan Privasi, Syarat Layanan | Tanpa frame Figma; dibangun langsung di web |
| Edukasi | Halaman Aksesibilitas, tayang sebagai draf | Tanpa frame Figma ([ADR-0041](../decisions/0041-halaman-edukasi-sebagai-draf-sampai-ditinjau-komunitas.md)) |
| Agen AI | Obrolan untuk semua pengunjung, kartu rute, alat kontributor | Tanpa frame Figma ([ADR-0054](../decisions/0054-agen-ai-satu-pintu.md)) |

Semua layar dirancang mulai dari lebar 360 px ([ADR-0012](../decisions/0012-web-mobile-first-pwa.md)). Kedelapan layar dan layar akun sudah punya versi mobile di Figma ([Referensi Figma](referensi-figma.md#frame-mobile)). Area yang ditandai tanpa frame Figma dibangun langsung di akses-bogor-web dengan design system datar. Figma tertinggal dari kode sampai variable dan frame-nya diperbarui ([ADR-0027](../decisions/0027-design-system-datar-dan-ilustrasi-3d.md)).

## 6. Kebutuhan Fungsional

Prioritas memakai MoSCoW: Must (wajib untuk MVP), Should (sebaiknya ada), Could (bila sempat).

### Penemuan lokasi

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-01 | Beranda menampilkan empat kategori dengan jumlah lokasi terverifikasi dan statistik dampak yang dihitung dari data, bukan angka tetap. | Must |
| FR-02 | Pengguna bisa mencari lokasi berdasarkan nama, termasuk kecocokan sebagian kata. | Must |
| FR-03 | Pengguna bisa memfilter berdasarkan kategori (boleh lebih dari satu), kecamatan, fasilitas yang tersedia, dan status. | Must |
| FR-04 | Hasil tampil sebagai Location card; jumlah hasil sesuai data yang tampil. | Must |
| FR-05 | Peta Kota Bogor menampilkan marker per status (warna, ikon, dan label di legenda), kontrol zoom, dan tombol ke tampilan daftar dengan filter yang sama. Setiap marker juga memuat ikon kategori, dan garis batas Kota Bogor selalu tampil ([ADR-0053](../decisions/0053-peta-tematik-dan-batas-kota.md)). | Must |
| FR-06 | Detail lokasi menampilkan nama, kategori, kecamatan, status, keempat fasilitas beserta ketersediaan, alasan bila Tidak tersedia, dan catatannya, deskripsi, foto, peta mini, dan tanggal verifikasi terakhir. | Must |
| FR-07 | Detail menampilkan ringkasan "X dari Y fasilitas tersedia" dan satu kalimat alasan status ([ADR-0018](../decisions/0018-status-pintu-masuk-dulu-dan-ringkasan-fasilitas.md)). | Must |
| FR-08 | Pengguna bisa membagikan tautan lokasi. | Could |

### Peta dan sumber data lain ([ADR-0049](../decisions/0049-lapisan-kandidat-openstreetmap-belum-ada-data.md), [ADR-0052](../decisions/0052-petunjuk-aksesibilitas-dari-mapbox-dan-google.md), [ADR-0053](../decisions/0053-peta-tematik-dan-batas-kota.md), [ADR-0056](../decisions/0056-impor-atribut-aksesibilitas-google-maps-lewat-apify.md))

Prioritas di bagian ini *(usulan)*; ADR-nya tidak menetapkan prioritas.

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-70 | Peta menampilkan tempat OpenStreetMap dari empat kategori yang belum punya data AksesBogor sebagai lapisan "Belum ada data" yang terpisah: tanpa status, ringkasan fasilitas, tanggal verifikasi, atau warna dan ikon status, dan tidak dihitung di Beranda, Jelajahi, atau angka mana pun. Tag `wheelchair` hanya tampil sebagai "Menurut OpenStreetMap: …". Lapisan bisa dimatikan dari legenda, atribusi OpenStreetMap tampil selama lapisan menyala, dan bagian "Belum ada data" di panel daftar menjadi alternatifnya. "Laporkan tempat ini" membuka Laporkan dengan nama, kategori, dan pin awal terisi. Kandidat hilang setelah lokasi berkategori sama terbit dalam 50 m ([ADR-0049](../decisions/0049-lapisan-kandidat-openstreetmap-belum-ada-data.md)). | Should *(usulan)* |
| FR-71 | Peta punya pemilih "Peta tematik" per kecamatan: Prioritas pemetaan, Persebaran disabilitas, dan Kecamatan paling aksesibel, satu lapisan sekaligus, dengan skala ungu yang terpisah dari warna status. Setiap lapisan punya kunci, kalimat batas data dan sumbernya, dan tabel sebagai alternatif. Dua lapisan pertama memakai data Dinas Sosial dan hanya ada selama `DISABILITY_DATA_ENABLED` menyala. Skor kecamatan selalu ditemani jumlah tempat yang punya keterangan dan berapa yang belum diperiksa tim, dan kecamatan dengan kurang dari 5 tempat ber-keterangan ditulis "Data belum cukup" ([ADR-0053](../decisions/0053-peta-tematik-dan-batas-kota.md)). | Could *(usulan)* |
| FR-72 | Di Peta, pengguna bisa menekan "Tampilkan lokasi saya". Lokasi perangkat baru dibaca setelah penjelasan dan izin, hanya dipakai di browser untuk menggeser peta dan menaruh titik, tidak dikirim ke server AksesBogor, dan tidak disimpan ([Kebijakan Privasi](kebijakan-privasi.md); belum ada ADR). | Could *(usulan)* |
| FR-73 | Detail lokasi dan kartu Peta bisa menampilkan bagian "Petunjuk dari sumber lain (belum diperiksa tim)" dari Mapbox dan Google. Petunjuk diambil langsung tanpa disimpan, menyebut penyedia dan atribusinya, tidak pernah mengubah status, jawaban fasilitas, atau ringkasan, dan tidak diberikan ke Agen AI. Fitur ini berada di balik `PROVIDER_HINTS_ENABLED`, yang mati secara bawaan ([ADR-0052](../decisions/0052-petunjuk-aksesibilitas-dari-mapbox-dan-google.md)). Salinan tersimpan untuk kandidat OpenStreetMap tampil dengan tanggal pengambilannya, kecuali yang sudah disembunyikan oleh putaran Street View (FR-83, [ADR-0057](../decisions/0057-verifikasi-dengan-bukti-street-view.md)). | Could *(usulan)* |
| FR-74 | Admin bisa mengisi salinan atribut aksesibilitas Google Maps untuk kandidat OpenStreetMap yang bernama, lewat aktor Apify. Hasil dicocokkan menurut kategori, nama, dan jarak paling jauh 400 m. Hanya grup Aksesibilitas yang disimpan, dengan sumber, tanggal, dan tanda belum diperiksa tim. Impor dijalankan dengan tangan setelah dry run diperiksa, dan tidak pernah menambah atau mengubah lokasi AksesBogor ([ADR-0056](../decisions/0056-impor-atribut-aksesibilitas-google-maps-lewat-apify.md), [runbook impor](../operations/impor-atribut-google-maps.md)). Apakah impor berikutnya masih dijalankan belum diputuskan ([ADR-0057](../decisions/0057-verifikasi-dengan-bukti-street-view.md)). | Could *(usulan)* |

### Akun ([ADR-0011](../decisions/0011-pelapor-wajib-login.md))

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-10 | Pengguna bisa daftar dan masuk dengan Google atau kode 6 digit lewat email ([ADR-0014](../decisions/0014-login-google-dan-kode-email.md)), tanpa tes kognitif seperti CAPTCHA teka-teki. | Must |
| FR-11 | Saat daftar, pengguna menyetujui Kebijakan Privasi. | Must |
| FR-12 | Profil minimal: nama tampilan dan email. | Must |
| FR-13 | Pengguna bisa menghapus akun beserta data pribadinya. Laporan yang belum terbit ikut dihapus; data lokasi dan foto yang sudah terbit tetap tayang tanpa nama pelapor ([ADR-0024](../decisions/0024-data-setelah-akun-dihapus.md)). | Must |
| FR-14 | Halaman "Laporan saya" menampilkan status setiap laporan: menunggu verifikasi, diterbitkan, atau ditolak beserta alasannya. | Should |
| FR-15 | *(usulan)* Halaman yang butuh akun berada dalam satu dasbor dengan menu menurut peran: Ringkasan (`/akun`) yang menunjukkan apa yang menunggu pemilik akun, Laporan saya, meja verifikasi untuk verifikator dan admin, Tim verifikator dan Kelola tempat untuk admin, dan Pengaturan akun. URL lama tetap, semua halaman dasbor diberi `noindex`, dan peran tetap diperiksa di server ([ADR-0046](../decisions/0046-dasbor-akun-di-route-group-dengan-ringkasan-per-peran.md), masih Proposed; menu Kelola tempat dari [ADR-0051](../decisions/0051-kelola-tempat-oleh-admin-dan-terbit-langsung.md)). | Should *(usulan)* |
| FR-16 | Pemilik akun bisa meminta lewat email kontak: salinan lengkap datanya dalam berkas JSON, penggantian email atau perbaikan data lain, penahanan laporannya yang belum diputuskan, penghentian email status laporan, dan penghapusan akun. Permintaan hanya dijalankan bila dikirim dari email akun itu, dicatat, dan dijawab serta dijalankan admin paling lambat 3 × 24 jam ([Kebijakan Privasi](kebijakan-privasi.md) bagian "Hak Anda", [runbook permintaan hak subjek data](../operations/permintaan-subjek-data.md); belum ada ADR). | Must *(usulan)* |

### Pelaporan ([ADR-0006](../decisions/0006-laporan-warga-diverifikasi-sebelum-tayang.md))

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-20 | Tombol "Laporkan tempat" ada di semua halaman. Pengguna yang belum login diarahkan ke login, lalu kembali ke formulir tanpa kehilangan isian. | Must |
| FR-21 | Langkah 1 meminta nama tempat, kategori (pilih satu), lokasi, dan patokan opsional. Lokasi ditentukan lewat peta dengan pin di tengah, tombol "Gunakan lokasi saya", atau pencarian tempat; yang disimpan adalah pin yang dikonfirmasi pelapor ([ADR-0015](../decisions/0015-input-lokasi-peta-gps-pencarian.md)). | Must |
| FR-22 | Kecamatan dihitung otomatis dari koordinat. Lokasi di luar Kota Bogor ditolak dengan pesan yang menjelaskan cakupan wilayah. | Must |
| FR-23 | Sebelum lanjut, sistem menampilkan lokasi terdaftar dalam radius sekitar 50 m yang namanya mirip, dengan pilihan melaporkan kekurangan pada lokasi itu. | Should |
| FR-24 | Langkah 2 meminta jawaban untuk keempat fasilitas: Tersedia, Tidak tersedia, Tidak perlu, atau Belum tahu, dengan bawaan Belum tahu ([ADR-0017](../decisions/0017-empat-jawaban-ketersediaan-fasilitas.md)). Tidak tersedia boleh diberi alasan (Tidak ada, Rusak, Terhalang, Terbatas, Tidak sesuai), dan setiap jawaban boleh diberi catatan maksimal 200 karakter ([ADR-0022](../decisions/0022-tersedia-berarti-bisa-dipakai.md)). | Must |
| FR-25 | Langkah 3 menerima hingga 10 foto (JPEG, PNG, atau WebP, hingga 20 MB mentah) yang diperkecil di browser dan diberi tag objek, deskripsi tambahan, dan menampilkan ringkasan sebelum dikirim. Teks alternatif foto dibuat dari tag dan nama lokasi ([ADR-0023](../decisions/0023-hingga-sepuluh-foto-bertag-per-laporan.md)). | Must |
| FR-26 | Setelah kirim, pengguna melihat konfirmasi dan langkah selanjutnya. | Must |
| FR-27 | "Edit lokasi" dan "Laporkan kekurangan" di halaman Detail membuka formulir yang sama, terisi data saat ini, dan masuk antrean verifikasi. | Must |

### Verifikasi ([ADR-0006](../decisions/0006-laporan-warga-diverifikasi-sebelum-tayang.md))

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-30 | Verifikator melihat antrean laporan baru dan laporan perubahan, diurutkan dari yang terlama. | Must |
| FR-31 | Halaman laporan menampilkan semua isian, foto, titik di peta, dan data lokasi saat ini untuk dibandingkan. | Must |
| FR-32 | Verifikator bisa menerbitkan, meminta klarifikasi, atau menolak dengan alasan dari daftar baku. Klarifikasi yang tidak dijawab dalam 7 hari membuat laporan ditolak ([ADR-0019](../decisions/0019-verifikasi-tim-dan-mitra-terlatih.md)). | Must |
| FR-33 | Status dihitung otomatis dari jawaban fasilitas yang sudah diverifikasi dengan aturan "pintu masuk dulu" ([ADR-0018](../decisions/0018-status-pintu-masuk-dulu-dan-ringkasan-fasilitas.md)). Verifikator memeriksa setiap jawaban dan mengubah jawaban tanpa bukti menjadi Belum tahu ([ADR-0019](../decisions/0019-verifikasi-tim-dan-mitra-terlatih.md)). | Must |
| FR-34 | Verifikator bisa menyembunyikan atau mengaburkan foto yang memperlihatkan wajah atau pelat nomor. | Should |
| FR-35 | Setiap perubahan data lokasi tercatat di log audit (siapa, kapan, apa). | Should |
| FR-36 | Peran verifikator hanya bisa diberikan oleh admin. | Must |
| FR-37 | Verifikator tidak bisa memverifikasi laporannya sendiri dan hanya melihat nama tampilan pelapor. Pengecualian khusus peran admin: admin boleh menerbitkan laporannya sendiri secara langsung (FR-81, [ADR-0051](../decisions/0051-kelola-tempat-oleh-admin-dan-terbit-langsung.md)). | Must |
| FR-38 | Lokasi yang terakhir diverifikasi lebih dari 12 bulan lalu ditandai perlu dicek ulang. | Could |

### Kelola tempat dan verifikasi dari Street View ([ADR-0051](../decisions/0051-kelola-tempat-oleh-admin-dan-terbit-langsung.md), [ADR-0057](../decisions/0057-verifikasi-dengan-bukti-street-view.md), [ADR-0058](../decisions/0058-tempat-street-view-tampil-sebagai-terverifikasi-tim.md))

Prioritas di bagian ini *(usulan)*; ADR-nya tidak menetapkan prioritas.

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-80 | Admin punya halaman Kelola tempat di dasbor (`/verifikasi/tempat`): daftar tempat dengan pencarian dan saringan kategori, kecamatan, status, asal data, dan keadaan tayang; tambah dan ubah tempat dengan bagian formulir Laporkan; membuat tempat dari kandidat OpenStreetMap; dan riwayat setiap tempat dari log audit. Jawaban Tersedia dan Tidak perlu butuh foto bertag fasilitas itu; tanpa foto, jawabannya disimpan sebagai Belum tahu. Foto dari admin tidak melewati penyunting kaburkan (FR-34), jadi admin bertanggung jawab tidak mengunggah wajah atau pelat nomor. Setiap tindakan wajib diberi alasan dan tercatat di log audit ([ADR-0051](../decisions/0051-kelola-tempat-oleh-admin-dan-terbit-langsung.md)). | Should *(usulan)* |
| FR-81 | Admin bisa memilih "Terbitkan langsung (admin)" di ringkasan Laporkan. Laporan itu melewati validasi yang sama dengan verifikasi, lalu langsung tayang. Detail, Jelajahi, dan Peta menulis "Diterbitkan langsung oleh admin" beserta tanggalnya, tidak pernah "Diverifikasi", dan nama admin tidak tampil. Agen AI memakai sebutan yang sama. Bila verifikator kemudian menerbitkan laporan warga tentang tempat itu, tempat kembali berlabel verifikasi biasa ([ADR-0051](../decisions/0051-kelola-tempat-oleh-admin-dan-terbit-langsung.md)). | Should *(usulan)* |
| FR-82 | "Hapus" di Kelola tempat menurunkan tempat dari tayang dengan alasan wajib, bukan menghapusnya. Tempat yang diturunkan hilang dari semua halaman publik, angka, dan Agen AI, dan admin bisa menayangkannya lagi. Hapus permanen tidak tersedia ([ADR-0051](../decisions/0051-kelola-tempat-oleh-admin-dan-terbit-langsung.md)). | Should *(usulan)* |
| FR-83 | Tim bisa memverifikasi data yang belum diperiksa (salinan petunjuk, tempat admin, dan kandidat OpenStreetMap) dari gambar resmi Google Street View bertanggal 2022 atau lebih baru. Hanya yang terlihat jelas yang dihitung; Toilet Difabel dan Lift selalu Belum tahu. Data terjawab bila jawaban pintu masuk bukan Belum tahu: tempatnya dibuat atau diperbarui, gambarnya dipasang sebagai foto bertag Pintu masuk dengan keterangan "Sumber: Google Street View" dan bulan gambarnya, dan tanggal verifikasi terakhir diisi awal bulan gambar itu, sehingga FR-38 dihitung dari umur gambar. Tempat itu tampil di publik dan di Agen AI sama seperti tempat yang diverifikasi tim ([ADR-0058](../decisions/0058-tempat-street-view-tampil-sebagai-terverifikasi-tim.md)); asal datanya tetap tersimpan di database, log audit, dan Kelola tempat ("Dari Street View"). Data yang tidak terjawab disembunyikan tanpa dihapus dan bisa dikembalikan. Laporan warga tidak disentuh. Penilaian ditulis orang, dan hasil dry run diperiksa sebelum diterapkan ([ADR-0057](../decisions/0057-verifikasi-dengan-bukti-street-view.md), [runbook verifikasi Street View](../operations/verifikasi-street-view.md)). | Could *(usulan)* |

### Notifikasi dan konten

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-40 | Email dikirim saat laporan diterbitkan atau ditolak (beserta alasan). | Must |
| FR-41 | Email dikirim saat verifikator meminta klarifikasi. | Should |
| FR-50 | Halaman Tentang, Kebijakan Privasi, dan Syarat Layanan tersedia sebelum peluncuran. | Must |
| FR-51 | Halaman edukasi Aksesibilitas, tayang sebagai draf sampai ditinjau komunitas penyandang disabilitas ([ADR-0041](../decisions/0041-halaman-edukasi-sebagai-draf-sampai-ditinjau-komunitas.md)). Halaman Disabilitas dan Tips sempat tayang, lalu sejak 2026-11-24 dihapus dan dialihkan ke Aksesibilitas (dicatat di [ADR-0042](../decisions/0042-agen-rute-jalan-kaki-dan-informasi-aksesibilitas.md); ADR-0041 sendiri belum diperbarui). | Could |

### Agen AI dan rute ([ADR-0042](../decisions/0042-agen-rute-jalan-kaki-dan-informasi-aksesibilitas.md), [ADR-0050](../decisions/0050-asisten-rute-publik.md), [ADR-0054](../decisions/0054-agen-ai-satu-pintu.md), [ADR-0055](../decisions/0055-rute-pejalan-kaki-aksesibel-dengan-valhalla.md))

Semua kebutuhan di bagian ini berada di balik saklar di API (`ROUTE_ASSISTANT_ENABLED`, `ROUTE_AGENT_ENABLED`, `ACCESSIBLE_ROUTER_URL`, dan `DISABILITY_DATA_ENABLED`) dan bisa dimatikan tanpa rilis kode. Prioritas bertanda *(usulan)* belum disepakati.

| ID | Kebutuhan | Prioritas |
| --- | --- | --- |
| FR-60 | Semua pengunjung, dengan atau tanpa akun, bisa bertanya kepada Agen AI di halaman obrolan `/agen`: mencari lokasi AksesBogor, menanyakan aksesibilitasnya, menanyakan regulasi dan aturan AksesBogor dengan sitasi, dan meminta kartu rute jalan kaki ke sebuah lokasi. Alamat lama `/tanya-rute` dan `/laporkan/bantu-memetakan` dialihkan ke `/agen`. Percakapan hanya disimpan di tab browser itu dan hilang saat tab ditutup ([ADR-0050](../decisions/0050-asisten-rute-publik.md), [ADR-0054](../decisions/0054-agen-ai-satu-pintu.md)). Ini bukan navigasi langsung. | Could |
| FR-61 | Agen tidak pernah menyebut rute aksesibel, ramah kursi roda, aman, atau bebas hambatan. Aksesibilitas tempat hanya dijelaskan dari jawaban fasilitas yang diperiksa tim, tanpa saran medis, dan tanpa kata "cacat". Aturan ini ada di instruksi sistem dan dijaga juga di kode ([ADR-0050](../decisions/0050-asisten-rute-publik.md)). Agen tidak pernah mengatakan ada orang yang memeriksa di lokasi; bila ditanya, agen menjawab bahwa tim memeriksa dari foto ([ADR-0058](../decisions/0058-tempat-street-view-tampil-sebagai-terverifikasi-tim.md)). | Could *(usulan)* |
| FR-62 | Model yang dipakai adalah Claude Haiku 5.5 lewat Claude API, dan alat dijalankan di server AksesBogor ([ADR-0047](../decisions/0047-model-agen-kontributor-claude-haiku-lewat-claude-api.md)). Model tidak pernah menerima posisi pengguna, garis atau langkah rute, hambatan di rute, keluaran Mapbox, email, nama tampilan, id akun, atau alamat IP. Petunjuk dari sumber lain dan skor kecamatan juga tidak diberikan ke model ([ADR-0052](../decisions/0052-petunjuk-aksesibilitas-dari-mapbox-dan-google.md), [ADR-0053](../decisions/0053-peta-tematik-dan-batas-kota.md)). Server tidak menyimpan pertanyaan atau jawaban. Sebelum pertanyaan pertama, pengunjung melihat pemberitahuan bahwa pertanyaan dikirim ke Anthropic, dengan tautan ke Kebijakan Privasi. | Could *(usulan)* |
| FR-63 | Kartu rute digambar aplikasi, bukan model, dari titik awal yang dipilih pengguna setelah penjelasan: lokasi perangkat atau titik di peta. Kartu lebih dulu meminta rute dari data OpenStreetMap lewat Valhalla di server sendiri dengan profil Kursi roda, yang menghindari tangga yang tercatat, dan pengguna bisa beralih ke profil Jalan kaki. Kartu menampilkan jarak, waktu, langkah, kelengkapan data di sepanjang rute (trotoar, permukaan, dan kerb yang tercatat), peringatan, hambatan OpenStreetMap di dekat rute, label tetap "Dihitung dari data OpenStreetMap; kondisi lapangan bisa berbeda.", dan atribusi. Bila rute OpenStreetMap belum aktif, kartu memakai rute Mapbox dengan peringatan tetap. Bila tidak ada rute kursi roda, kartu mengatakannya dan menawarkan rute jalan kaki. Kartu tidak pernah menyebut rute dijamin bisa dilewati ([ADR-0042](../decisions/0042-agen-rute-jalan-kaki-dan-informasi-aksesibilitas.md), [ADR-0055](../decisions/0055-rute-pejalan-kaki-aksesibel-dengan-valhalla.md)). | Could *(usulan)* |
| FR-64 | Akun yang sudah lengkap, selama agen kontributor dibuka, bisa bertanya di percakapan yang sama tempat umum mana (kampus, masjid, halte, rumah sakit) yang belum punya data, urut menurut prioritas kecamatan, lalu melihat kartu tempat dengan ajakan Laporkan. Prioritas kecamatan memakai jumlah penyandang disabilitas yang terdaftar di Dinas Sosial, dan hanya ada selama `DISABILITY_DATA_ENABLED` menyala ([ADR-0043](../decisions/0043-agen-untuk-kontributor-dengan-model-gratis-openrouter.md), masih Proposed; [ADR-0054](../decisions/0054-agen-ai-satu-pintu.md)). | Could |
| FR-65 | Pemakaian dibatasi: 5 pertanyaan per hari WIB per IP untuk pengunjung tanpa akun dan per akun untuk yang sudah masuk, batas harian untuk semua penanya (bawaan 300 pertanyaan), dan batas per jam. Bila jatah habis atau penyedia model gangguan, agen menjawab dengan pesan yang jelas dan bagian lain situs tetap berjalan. Alamat IP tidak disimpan ke database atau log ([ADR-0047](../decisions/0047-model-agen-kontributor-claude-haiku-lewat-claude-api.md), [ADR-0050](../decisions/0050-asisten-rute-publik.md), [ADR-0054](../decisions/0054-agen-ai-satu-pintu.md)). | Could *(usulan)* |
| FR-66 | *(usulan)* Pencarian basis pengetahuan agen memakai stemmer bahasa Indonesia, daftar padanan kata, dan peringkat yang diperbaiki, tanpa layanan luar ([ADR-0044](../decisions/0044-retrieval-dengan-stemmer-dan-padanan-kata.md), masih Proposed). | Could *(usulan)* |

## 7. Kebutuhan Non-fungsional

| Area | Kebutuhan |
| --- | --- |
| Aksesibilitas | WCAG 2.2 AA sebagai syarat rilis, diuji di CI, di setiap PR, dengan pembaca layar setiap rilis, dan lewat audit sebelum alpha dan beta ([ADR-0021](../decisions/0021-wcag-22-aa-dan-pengujian-berlapis.md)): navigasi keyboard penuh, label dan landmark yang benar, cincin fokus terlihat, status selalu berupa teks + ikon + warna, peta punya alternatif daftar, tampilan tetap utuh di lebar 320 px dan zoom 200%, target sentuh minimal 44 × 44 px. |
| Preferensi pengguna | Dua mode warna: Terang (bawaan) dan Gelap, dengan `prefers-color-scheme: dark` memakai mode Gelap. Mode Kaca dan Solid sudah dihapus, jadi `prefers-reduced-transparency` tidak perlu ditangani lagi. Bila perangkat meminta gerak dikurangi (`prefers-reduced-motion`) atau pengguna memilih "Kurangi gerakan", adegan 3D berhenti dan gambar diam yang tampil ([ADR-0027](../decisions/0027-design-system-datar-dan-ilustrasi-3d.md), [ADR-0028](../decisions/0028-adegan-3d-three-js-untuk-hero-dan-rute.md)). |
| Pengujian aksesibilitas | Uji dengan TalkBack dan VoiceOver, plus uji kegunaan bersama pengguna difabel sebelum beta. Uji kegunaan mencatat keberhasilan tugas, SEQ setelah tiap tugas, dan SUS di akhir sesi (target di [bagian 10](#10-metrik-keberhasilan)). Kuesioner SEQ dan SUS bisa diisi semua peserta: versi Bahasa Indonesia yang terbaca pembaca layar atau dibacakan fasilitator untuk peserta netra, serta teks tertulis atau juru bahasa isyarat untuk peserta Tuli. |
| Mobile dan performa | Dirancang mulai 360 px. *(usulan)* Largest Contentful Paint ≤ 2,5 detik di jaringan 4G pada ponsel kelas menengah; gambar dikompres dan dimuat bertahap. Hero menampilkan poster diam lebih dulu; three.js baru dimuat setelah Beranda tampil, dan tidak dimuat sama sekali bila gerak dikurangi atau WebGL tidak tersedia ([ADR-0028](../decisions/0028-adegan-3d-three-js-untuk-hero-dan-rute.md)). |
| PWA | Bisa dipasang ke layar utama. Halaman yang pernah dibuka tetap tampil saat offline (Could). |
| Privasi dan keamanan | Sesuai UU No. 27 Tahun 2022: data pribadi minimal, HTTPS, metadata lokasi (EXIF) dihapus dari foto, akun bisa dihapus, dan permintaan hak subjek data dijawab paling lambat 3 × 24 jam (FR-16). Penyedia yang memproses data pribadi disebut di [Kebijakan Privasi](kebijakan-privasi.md), dan setiap perubahan penyedia atau fitur yang memproses data pribadi menaikkan versinya dan meminta persetujuan ulang. Posisi pengguna untuk rute tidak disimpan dan tidak dikirim ke model. Kegiatan pemrosesan dicatat di [catatan kegiatan pemrosesan](catatan-kegiatan-pemrosesan.md), risikonya dinilai di [penilaian dampak](penilaian-dampak-pdp.md), dan kegagalan pelindungan data ditangani menurut [runbook kegagalan pelindungan data](../operations/kegagalan-pelindungan-data.md). Cadangan database dienkripsi sebelum disalin ke R2 dan dihapus setelah 30 hari ([runbook cadangan](../operations/cadangan-database.md), [ADR-0059](../decisions/0059-produksi-pindah-ke-server-tim-di-karawang.md)). |
| Bahasa | Bahasa Indonesia sederhana, string di berkas pesan agar siap i18n, `lang="id"` ([ADR-0020](../decisions/0020-antarmuka-bahasa-indonesia-siap-i18n.md)). |
| Browser | Chrome Android dan Safari iOS dua versi terakhir; Chrome, Firefox, Safari, dan Edge versi terbaru di desktop. |
| Peta | Mapbox GL JS dan pencarian Mapbox dengan token berumur pendek dari Fastify; logo Mapbox dan "© Mapbox © OpenStreetMap" selalu terlihat; perangkat tanpa WebGL diarahkan ke Explore ([ADR-0016](../decisions/0016-peta-dan-pencarian-mapbox.md)). |
| Konsistensi UI | Semua layar memakai komponen dan token design system datar: tanpa kaca dan blur, permukaan putih bergaris tipis, dan ungu sebagai warna aksi. Sumber token adalah snapshot di akses-bogor-web; variable dan frame Figma diperbarui menyusul. Ilustrasi dan pin 3D bersifat dekoratif, dan informasinya selalu tertulis di teks halaman ([ADR-0027](../decisions/0027-design-system-datar-dan-ilustrasi-3d.md), [ADR-0028](../decisions/0028-adegan-3d-three-js-untuk-hero-dan-rute.md), [Fondasi Visual](../design/fondasi-visual.md)). |
| Tech stack | Next.js (`next start`) dan API Fastify sebagai layanan systemd, PostgreSQL 17 + PostGIS, dan Valhalla untuk rute OpenStreetMap, semuanya di server milik tim di Karawang, Jawa Barat, yang dibuka lewat Cloudflare Tunnel. Web dan API di-deploy dari branch `release` oleh timer setiap 5 menit, dan web punya rollback otomatis. Foto di Cloudflare R2. Web tidak lagi di Vercel, dan produksi tidak lagi di Evergarden (VM OCI region Batam) ([ADR-0013](../decisions/0013-tech-stack-nextjs-fastify.md), [ADR-0025](../decisions/0025-api-dan-postgresql-di-vps-sendiri.md), [ADR-0048](../decisions/0048-web-di-host-sendiri-di-evergarden-oci.md), [ADR-0055](../decisions/0055-rute-pejalan-kaki-aksesibel-dengan-valhalla.md), [ADR-0059](../decisions/0059-produksi-pindah-ke-server-tim-di-karawang.md); menggantikan sebagian [ADR-0026](../decisions/0026-api-dan-postgresql-di-evergarden-oci.md)). |
| Alamat | Web di `akses-bogor.aldio.dev`, API di `akses-bogor-api.aldio.dev`, dan foto di `akses-bogor-foto.aldio.dev`. Domain produksi akhir belum diputuskan dan dipilih di ADR tersendiri ([ADR-0045](../decisions/0045-alamat-staging-di-aldio-dev.md)). |

## 8. Alur Utama

### A. Menemukan tempat

1. Pengguna membuka Beranda atau Explore.
2. Mencari nama tempat atau memfilter kategori, kecamatan, dan fasilitas.
3. Membuka Detail dan membaca status, fasilitas, foto, serta tanggal verifikasi.
4. Di Peta, tempat yang belum punya data tampil sebagai "Belum ada data". Pengguna bisa memilih "Laporkan tempat ini" untuk memulai laporan.

### B. Melaporkan tempat baru

1. Pengguna menekan "Laporkan tempat" dan login bila belum.
2. Mengisi tiga langkah: informasi dan lokasi, fasilitas, foto dan deskripsi.
3. Mengirim laporan dan melihat konfirmasi.
4. Menerima email saat laporan diterbitkan atau ditolak.

### C. Melaporkan kekurangan

1. Dari Detail, pengguna memilih "Laporkan kekurangan".
2. Formulir terisi data saat ini; pengguna mengubah fasilitas atau menambah foto dan catatan.
3. Laporan masuk antrean verifikasi; data lama tetap tayang sampai perubahan diterbitkan.

### D. Memverifikasi laporan

1. Verifikator membuka antrean dan memilih laporan terlama.
2. Membandingkan laporan dengan data saat ini dan foto.
3. Menerbitkan, meminta klarifikasi, atau menolak dengan alasan.

### E. Mengelola tempat sebagai admin

1. Admin membuka Kelola tempat dari dasbor.
2. Menambah tempat (dari awal atau dari kandidat OpenStreetMap), mengubah, atau menurunkan tempat, selalu dengan alasan.
3. Tempat tayang berlabel "Diterbitkan langsung oleh admin", dan tindakannya tercatat di riwayat tempat.

### F. Bertanya kepada Agen AI

1. Pengunjung membuka Agen AI dari menu, atau memilih "Tanya rute ke sini" di Detail lokasi.
2. Membaca pemberitahuan privasi, lalu menulis pertanyaan atau memilih saran pertanyaan.
3. Agen menjawab dengan sumbernya. Bila rute diminta, pengguna memilih titik awal dan aplikasi menampilkan kartu rute beserta peringatannya.
4. Akun yang sudah masuk bisa menanyakan tempat yang belum punya data, lalu membuka Laporkan dari kartu tempat.

## 9. Model Data (ringkas)

| Entitas | Atribut utama |
| --- | --- |
| Pengguna | id, nama tampilan, email, peran (pengguna, verifikator, admin), waktu dan versi persetujuan Kebijakan Privasi, waktu email status laporan dimatikan atas permintaan |
| Lokasi | id, nama, kategori, kecamatan, kota, koordinat, patokan, status dan ringkasan fasilitas (dihitung), deskripsi, tanggal verifikasi terakhir, sumber verifikasi (laporan atau Street View) dengan bulan gambar Street View, waktu dan akun terbit langsung admin, keadaan tayang (tayang atau diturunkan) |
| Fasilitas lokasi | lokasi, jenis fasilitas, ketersediaan (Tersedia, Tidak tersedia, Tidak perlu, Belum diketahui), alasan, catatan |
| Laporan | id, pelapor (kosong bila akunnya dihapus), jenis (baru, perubahan, kekurangan), lokasi terkait, isian, status (menunggu, klarifikasi, diterbitkan, ditolak), alasan, waktu, waktu dan alasan ditahan atas permintaan pelapor |
| Foto | id, laporan, lokasi, berkas, tag objek, teks alternatif, status moderasi, sumber (mis. Street View) |
| Permintaan subjek data | id, jenis (salinan, perbaikan, pembatasan, penghapusan, keberatan, pertanyaan), akun, waktu diterima, admin yang menangani, waktu selesai, hasil (selesai atau ditolak), catatan |
| Kandidat OpenStreetMap | id OpenStreetMap, nama, kategori, kecamatan, koordinat, tag `wheelchair`, salinan petunjuk pihak ketiga dengan sumber dan tanggalnya, tanda disembunyikan |
| Data disabilitas kecamatan | kecamatan, jenis, tahun, jumlah terdaftar di Dinas Sosial |
| Log audit | entitas, pengubah (akun atau skrip), waktu, perubahan, alasan |

## 10. Metrik Keberhasilan

Target *(usulan)* tiga bulan setelah beta dibuka:

| Metrik | Target |
| --- | --- |
| Lokasi terverifikasi di Kota Bogor (metrik utama) | ≥ 150 |
| Kontributor dengan minimal satu laporan diterbitkan | ≥ 50 |
| Median waktu dari laporan dikirim sampai diputuskan | ≤ 3 hari kerja |
| Proporsi laporan yang diterbitkan | ≥ 70% |
| Keberhasilan tugas "temukan tempat X dan sebutkan fasilitasnya" dalam uji kegunaan dengan minimal lima pengguna difabel | ≥ 80% |
| Skor SUS (System Usability Scale) dari peserta uji kegunaan yang sama | ≥ 75 |
| Rata-rata SEQ (Single Ease Question, skala 1–7) per tugas | ≥ 5,5 |
| Temuan WCAG level A atau AA yang kritis saat audit sebelum rilis | 0 |

## 11. Tahapan Rilis

Jadwal ada di rencana proyek terpisah; dokumen ini hanya mengatur urutan.

1. **Persiapan**: desain mobile untuk delapan layar dan layar akun (sudah ada); panel verifikator dibangun langsung di web tanpa frame Figma; rekrut dan latih verifikator mitra; kumpulkan data awal lewat survei lapangan, kandidat OpenStreetMap, dan verifikasi dari Street View.
2. **Alpha internal**: semua kebutuhan Must untuk penemuan, akun, pelaporan, dan verifikasi; diuji oleh tim.
3. **Beta terbuka di Kota Bogor**: notifikasi dan kebutuhan Should; uji kegunaan bersama komunitas difabel.
4. **Setelah MVP**: kebutuhan Could dan evaluasi perluasan wilayah lewat ADR baru.

Urutan di atas tidak lagi sama dengan yang berjalan. Beberapa kebutuhan Could, yaitu Agen AI, rute dari data OpenStreetMap, dan peta tematik, sudah dibangun sebelum beta dibuka, di balik saklar. Tahapan ini belum disusun ulang; lihat [bagian 14](#14-pertanyaan-terbuka).

## 12. Risiko dan Mitigasi

| Risiko | Mitigasi |
| --- | --- |
| Data awal terlalu sedikit sehingga produk terasa kosong | Kandidat OpenStreetMap "Belum ada data" sebagai jalan pintas melapor ([ADR-0049](../decisions/0049-lapisan-kandidat-openstreetmap-belum-ada-data.md)), verifikasi dari Street View ([ADR-0057](../decisions/0057-verifikasi-dengan-bukti-street-view.md)), Kelola tempat ([ADR-0051](../decisions/0051-kelola-tempat-oleh-admin-dan-terbit-langsung.md)), survei lapangan oleh tim, dan kerja sama komunitas (PT-12) |
| Petunjuk pihak ketiga terbaca sebagai data AksesBogor, atau terpasang ke tempat yang salah | Bagian terpisah berlabel "belum diperiksa tim", sumber dan tanggal selalu disebut, syarat pencocokan nama dan jarak yang ketat, dan saklar untuk mematikannya ([ADR-0052](../decisions/0052-petunjuk-aksesibilitas-dari-mapbox-dan-google.md), [ADR-0053](../decisions/0053-peta-tematik-dan-batas-kota.md)) |
| Kewajiban login menurunkan jumlah laporan | Login cepat, isian formulir tidak hilang saat diarahkan ke login |
| Antrean verifikasi menumpuk | Verifikator mitra terlatih, target waktu verifikasi, dan alasan penolakan baku ([ADR-0019](../decisions/0019-verifikasi-tim-dan-mitra-terlatih.md)) |
| Data cepat usang | Tanggal verifikasi terakhir di Detail dan alur "Laporkan kekurangan" |
| Adegan 3D membebani GPU ponsel kelas bawah | Poster diam sampai three.js siap, rasio piksel dan peta bayangan dibatasi, gerak berhenti saat gerak dikurangi atau hero tidak terlihat, dan tombol hentikan selalu ada ([ADR-0028](../decisions/0028-adegan-3d-three-js-untuk-hero-dan-rute.md)) |
| Figma tertinggal dari kode sejak design system datar | Snapshot token di akses-bogor-web menjadi sumber sampai variable dan frame Figma diperbarui ([ADR-0027](../decisions/0027-design-system-datar-dan-ilustrasi-3d.md)) |
| Foto memuat data pribadi orang lain | Moderasi foto dan penghapusan EXIF |
| Data tayang tanpa pemeriksaan orang kedua (tempat admin), atau dari bukti yang lebih lemah (Street View hanya melihat pintu masuk dari jalan, dan gambarnya bisa berumur beberapa tahun) | Label publik untuk tempat admin, aturan bukti foto, dan log audit ([ADR-0051](../decisions/0051-kelola-tempat-oleh-admin-dan-terbit-langsung.md)); untuk Street View hanya gambar 2022 atau lebih baru, hanya yang terlihat jelas, dry run diperiksa orang, dan asal data tetap tersimpan sehingga label sumbernya bisa dipasang lagi ([ADR-0057](../decisions/0057-verifikasi-dengan-bukti-street-view.md), [ADR-0058](../decisions/0058-tempat-street-view-tampil-sebagai-terverifikasi-tim.md)) |
| Google meminta gambar Street View atau salinan atribut Google Maps dihapus, karena cara pengambilannya bertentangan dengan syarat Google Maps | Risiko ini diterima pemilik produk. Setiap foto dan salinan diberi sumber dan tanggal, dan bisa didaftar, dibatalkan, atau dihapus dengan langkah di runbook ([ADR-0056](../decisions/0056-impor-atribut-aksesibilitas-google-maps-lewat-apify.md), [ADR-0057](../decisions/0057-verifikasi-dengan-bukti-street-view.md)) |
| Pemakaian Mapbox melewati kuota gratis | Pantau pemakaian bulanan, batasi token per domain, dan cache data peta yang tidak berubah |
| Agen AI atau kartu rute memberi rasa aman palsu, mis. rute yang melewati tangga atau kerb tinggi | Peringatan tetap di setiap rute, rute tidak pernah disebut aksesibel atau dijamin bisa dilewati, kelengkapan data OpenStreetMap tampil di kartu, dan pemeriksaan di kode membuang klaim yang dilarang ([ADR-0042](../decisions/0042-agen-rute-jalan-kaki-dan-informasi-aksesibilitas.md), [ADR-0050](../decisions/0050-asisten-rute-publik.md), [ADR-0055](../decisions/0055-rute-pejalan-kaki-aksesibel-dengan-valhalla.md)) |
| Rute hanya sebaik data OpenStreetMap: trotoar dan kerb banyak yang belum tercatat, kerb tinggi tidak dihindari, dan kemiringan belum dihitung | Persen kelengkapan data dan peringatan di setiap kartu rute; ubin rute dibangun ulang setiap minggu ([ADR-0055](../decisions/0055-rute-pejalan-kaki-aksesibel-dengan-valhalla.md)) |
| Saldo atau kuota Claude API habis, atau penyedia model gangguan | Jatah per IP dan per akun, batas harian, dan batas pengeluaran di Claude Console; agen menjawab sibuk dan bagian lain situs tetap berjalan ([ADR-0047](../decisions/0047-model-agen-kontributor-claude-haiku-lewat-claude-api.md), [ADR-0050](../decisions/0050-asisten-rute-publik.md)) |
| Pertanyaan pengguna diproses Anthropic di luar Indonesia | Disebut di Kebijakan Privasi dan di pemberitahuan sebelum pertanyaan pertama; model tidak menerima posisi atau identitas pengguna ([ADR-0047](../decisions/0047-model-agen-kontributor-claude-haiku-lewat-claude-api.md)) |
| Satu server kecil milik tim (sekitar 3,8 GB RAM) menjalankan web, API, database, dan Valhalla: bila server atau koneksinya mati, situs tidak bisa dibuka, dan build web atau pembangunan ubin rute bisa gagal saat memori sempit | Dump database setiap malam dengan salinan terenkripsi di R2 privat, uji pemulihan, batas memori layanan dan unit deploy, rollback otomatis web, dan build yang gagal tidak mengganti versi aktif ([ADR-0048](../decisions/0048-web-di-host-sendiri-di-evergarden-oci.md), [ADR-0055](../decisions/0055-rute-pejalan-kaki-aksesibel-dengan-valhalla.md), [ADR-0059](../decisions/0059-produksi-pindah-ke-server-tim-di-karawang.md), [runbook cadangan](../operations/cadangan-database.md)) |
| Salinan data pribadi lama masih ada di server OCI setelah produksi pindah | Tindakan tersisa di [ADR-0059](../decisions/0059-produksi-pindah-ke-server-tim-di-karawang.md): hapus database dan dump lama di Evergarden setelah cadangan di server baru terbukti berjalan |

## 13. Keputusan Terkait

| ADR | Ringkasan |
| --- | --- |
| [0004](../decisions/0004-empat-kategori-lokasi-untuk-mvp.md) | Empat kategori lokasi |
| [0006](../decisions/0006-laporan-warga-diverifikasi-sebelum-tayang.md) | Laporan warga diverifikasi sebelum tayang; sebagian diganti 0057 |
| [0009](../decisions/0009-design-system-kaca-ungu-inklusi.md) | Design system kaca, palet Ungu Inklusi; diganti 0027 |
| [0010](../decisions/0010-cakupan-wilayah-kota-bogor.md) | Cakupan wilayah Kota Bogor |
| [0011](../decisions/0011-pelapor-wajib-login.md) | Pelapor wajib login |
| [0012](../decisions/0012-web-mobile-first-pwa.md) | Web mobile-first (PWA) |
| [0013](../decisions/0013-tech-stack-nextjs-fastify.md) | Next.js + Fastify, Cloudflare R2; hosting API dan database diganti 0025, hosting web diganti 0048 |
| [0014](../decisions/0014-login-google-dan-kode-email.md) | Login dengan Google atau kode email |
| [0015](../decisions/0015-input-lokasi-peta-gps-pencarian.md) | Lokasi lewat peta, lokasi perangkat, atau pencarian |
| [0016](../decisions/0016-peta-dan-pencarian-mapbox.md) | Peta dan pencarian Mapbox |
| [0017](../decisions/0017-empat-jawaban-ketersediaan-fasilitas.md) | Empat fasilitas dengan empat jenis jawaban |
| [0018](../decisions/0018-status-pintu-masuk-dulu-dan-ringkasan-fasilitas.md) | Status "pintu masuk dulu" dan ringkasan X dari Y |
| [0019](../decisions/0019-verifikasi-tim-dan-mitra-terlatih.md) | Verifikasi oleh tim dan mitra terlatih |
| [0020](../decisions/0020-antarmuka-bahasa-indonesia-siap-i18n.md) | Antarmuka berbahasa Indonesia, siap i18n |
| [0021](../decisions/0021-wcag-22-aa-dan-pengujian-berlapis.md) | WCAG 2.2 AA dan pengujian berlapis |
| [0022](../decisions/0022-tersedia-berarti-bisa-dipakai.md) | "Tersedia" berarti bisa dipakai, dengan alasan |
| [0023](../decisions/0023-hingga-sepuluh-foto-bertag-per-laporan.md) | Hingga 10 foto bertag per laporan |
| [0024](../decisions/0024-data-setelah-akun-dihapus.md) | Data setelah akun dihapus |
| [0025](../decisions/0025-api-dan-postgresql-di-vps-sendiri.md) | API dan PostgreSQL di VPS milik tim; server produksi diganti 0026 |
| [0026](../decisions/0026-api-dan-postgresql-di-evergarden-oci.md) | API dan PostgreSQL produksi di Evergarden (OCI Batam); sebagian diganti 0045, 0048, dan 0059 |
| [0027](../decisions/0027-design-system-datar-dan-ilustrasi-3d.md) | Design system datar dengan ilustrasi lingkungan 3D, pengganti 0009; ilustrasinya diganti 0028 |
| [0028](../decisions/0028-adegan-3d-three-js-untuk-hero-dan-rute.md) | Adegan 3D three.js untuk hero dan Rute ke pintu |
| [0029](../decisions/0029-akun-better-auth-dan-sesi-lewat-server-web.md) | Akun dengan Better Auth, sesi disimpan server web |
| [0030](../decisions/0030-email-transaksional-resend.md) | Email transaksional lewat Resend |
| [0031](../decisions/0031-foto-laporan-di-bucket-r2-privat.md) | Foto laporan diproses API, disimpan di bucket R2 privat sampai terbit |
| [0032](../decisions/0032-pencarian-tempat-lewat-api-mapbox-search-box.md) | Pencarian tempat lewat API dengan Mapbox Search Box |
| [0033](../decisions/0033-isi-dulu-masuk-saat-kirim-dan-draf-di-perangkat.md) | Laporan diisi dulu, masuk saat kirim, draf di perangkat |
| [0034](../decisions/0034-batas-kecamatan-dari-openstreetmap.md) | Batas kecamatan dari OpenStreetMap |
| [0035](../decisions/0035-peran-dan-panel-verifikator-di-web-yang-sama.md) | Peran verifikator dan admin, panel verifikator di web yang sama |
| [0036](../decisions/0036-keputusan-verifikasi-dan-klarifikasi-di-laporan-saya.md) | Keputusan verifikasi per jawaban, klarifikasi dijawab di Laporan saya |
| [0037](../decisions/0037-foto-dikaburkan-di-api-dan-asli-dihapus.md) | Foto dikaburkan API saat terbit, foto asli dihapus |
| [0038](../decisions/0038-log-audit-perubahan-data.md) | Log audit tanpa data pribadi |
| [0039](../decisions/0039-email-status-laporan.md) | Email status laporan dengan coba ulang |
| [0040](../decisions/0040-syarat-layanan-lisensi-laporan-dan-persetujuan.md) | Izin luas atas isi laporan, Syarat Layanan disetujui lewat tombol Lengkapi Akun |
| [0041](../decisions/0041-halaman-edukasi-sebagai-draf-sampai-ditinjau-komunitas.md) | Halaman edukasi sebagai draf sampai ditinjau komunitas, label "Disabilitas" |
| [0042](../decisions/0042-agen-rute-jalan-kaki-dan-informasi-aksesibilitas.md) | Agen rute: aplikasi menampilkan rute jalan kaki, model gratis OpenRouter menjawab soal aksesibilitas tujuan; sebagian diganti 0047 dan 0050 |
| [0043](../decisions/0043-agen-untuk-kontributor-dengan-model-gratis-openrouter.md) | Agen untuk kontributor: tempat tanpa data per prioritas kecamatan, kartu dinamis, data Dinsos di balik flag, model gratis OpenRouter (Proposed; sebagian diganti 0047, 0050, dan 0054) |
| [0044](../decisions/0044-retrieval-dengan-stemmer-dan-padanan-kata.md) | Retrieval basis pengetahuan dengan stemmer bahasa Indonesia, padanan kata, dan peringkat yang diperbaiki (Proposed) |
| [0045](../decisions/0045-alamat-staging-di-aldio-dev.md) | Alamat staging web, API, dan foto di aldio.dev; sebagian diganti 0048 |
| [0046](../decisions/0046-dasbor-akun-di-route-group-dengan-ringkasan-per-peran.md) | Dasbor akun dengan Ringkasan per peran, URL lama tetap (Proposed) |
| [0047](../decisions/0047-model-agen-kontributor-claude-haiku-lewat-claude-api.md) | Model agen: Claude Haiku 5.5 lewat Claude API, tanpa cadangan otomatis ke OpenRouter |
| [0048](../decisions/0048-web-di-host-sendiri-di-evergarden-oci.md) | Web di-host sendiri dengan systemd dan `next start`, deploy dari `release`, rollback otomatis; servernya diganti 0059 |
| [0049](../decisions/0049-lapisan-kandidat-openstreetmap-belum-ada-data.md) | Tempat OpenStreetMap tampil di Peta sebagai kandidat "Belum ada data", tanpa status |
| [0050](../decisions/0050-asisten-rute-publik.md) | Asisten rute untuk semua pengunjung, kartu rute dari aplikasi, jatah per IP; halaman dan namanya diganti 0054 |
| [0051](../decisions/0051-kelola-tempat-oleh-admin-dan-terbit-langsung.md) | Admin mengelola tempat dan boleh terbit langsung, dengan label publik "Diterbitkan langsung oleh admin" |
| [0052](../decisions/0052-petunjuk-aksesibilitas-dari-mapbox-dan-google.md) | Petunjuk aksesibilitas Mapbox dan Google berlabel "belum diperiksa tim", tanpa disimpan dan tanpa diberikan ke AI; salinan tersimpan diganti 0057 |
| [0053](../decisions/0053-peta-tematik-dan-batas-kota.md) | Batas Kota Bogor, ikon kategori di marker, dan peta tematik per kecamatan |
| [0054](../decisions/0054-agen-ai-satu-pintu.md) | Satu Agen AI di `/agen` untuk semua pengunjung, dengan alat kontributor bagi akun yang sudah masuk |
| [0055](../decisions/0055-rute-pejalan-kaki-aksesibel-dengan-valhalla.md) | Rute pejalan kaki dari data OpenStreetMap lewat Valhalla, dengan profil kursi roda dan peringatan kelengkapan data |
| [0056](../decisions/0056-impor-atribut-aksesibilitas-google-maps-lewat-apify.md) | Atribut aksesibilitas Google Maps untuk kandidat OpenStreetMap diambil lewat Apify dan disimpan sebagai salinan pihak ketiga |
| [0057](../decisions/0057-verifikasi-dengan-bukti-street-view.md) | Verifikasi dari bukti Street View; data yang tidak terjawab disembunyikan; label publiknya diganti 0058 |
| [0058](../decisions/0058-tempat-street-view-tampil-sebagai-terverifikasi-tim.md) | Tempat dari Street View tampil sebagai terverifikasi tim; asal datanya tetap tersimpan |
| [0059](../decisions/0059-produksi-pindah-ke-server-tim-di-karawang.md) | Produksi pindah ke server milik tim di Karawang, dengan tata letak dan alur rilis yang sama |

## 14. Pertanyaan Terbuka

- **PT-12**: sumber data awal. Belum ada ADR yang menjawabnya secara langsung. Yang sudah berjalan: kandidat OpenStreetMap (ADR-0049), salinan atribut Google Maps (ADR-0056), dan verifikasi dari Street View (ADR-0057, ADR-0058). Survei lapangan, data pemerintah kota, dan kerja sama komunitas belum diputuskan.

Rincian setiap pertanyaan ada di [Pertanyaan Terbuka](pertanyaan-terbuka.md).

Hal lain yang belum diputuskan lewat ADR:

- **Rumusan G3.** "Semua data yang tayang sudah diverifikasi tim" tidak lagi cocok dengan tempat yang diterbitkan langsung oleh admin (ADR-0051), dan tempat dari Street View tampil sebagai terverifikasi tim tanpa label sumber (ADR-0058). Apakah kedua jenis tempat itu ikut dihitung di metrik "lokasi terverifikasi" ([bagian 10](#10-metrik-keberhasilan)) juga belum diputuskan.
- **Data "belum diperiksa" yang masih tampil.** ADR-0057 bertujuan menghilangkan data belum diperiksa dari tampilan publik, tetapi pertanyaan terbukanya belum dijawab: apakah kandidat OpenStreetMap termasuk, apakah petunjuk langsung Mapbox dan Google ikut dimatikan, dan apakah impor Google Maps berikutnya masih dijalankan. Terbit langsung oleh admin (ADR-0051) juga tetap tersedia.
- **ADR yang masih Proposed tetapi sudah menjadi dasar ADR lain**: ADR-0043 (agen kontributor), ADR-0044 (retrieval), dan ADR-0046 (dasbor akun).
- **Prioritas** kebutuhan baru (FR-15, FR-16, FR-61 sampai FR-66, FR-70 sampai FR-74, FR-80 sampai FR-83) dan urutan [tahapan rilis](#11-tahapan-rilis).
- **Domain produksi akhir** (ADR-0045).
- **Rute**: data ketinggian untuk kemiringan, dan apakah rute OpenStreetMap ditampilkan di halaman Peta (ADR-0055).
- **Halaman edukasi**: ADR-0041 masih mencatat tiga halaman, sedangkan Disabilitas dan Tips sudah dihapus (FR-51).

## 15. Referensi

- [Ringkasan Produk](ringkasan-produk.md)
- [Referensi Figma](referensi-figma.md)
- [Kebijakan Privasi (draf)](kebijakan-privasi.md)
- [Syarat Layanan (draf)](syarat-layanan.md)
- [Catatan Kegiatan Pemrosesan Data Pribadi](catatan-kegiatan-pemrosesan.md)
- [Penilaian Dampak Pelindungan Data Pribadi](penilaian-dampak-pdp.md)
- [Pemeriksaan UU PDP 2026-11-27](pemeriksaan-uu-pdp-2026-11-27.md)
- [Fondasi Visual](../design/fondasi-visual.md)
- [Decision log](../decisions/README.md)
- [Panduan Verifikasi](../operations/panduan-verifikasi.md)
- [Runbook Verifikasi Street View](../operations/verifikasi-street-view.md)
- [Runbook Impor Atribut Google Maps](../operations/impor-atribut-google-maps.md)
- [Runbook Rute Aksesibel (Valhalla)](../operations/valhalla-rute-aksesibel.md)
- [Runbook Permintaan Hak Subjek Data](../operations/permintaan-subjek-data.md)
- [Runbook Kegagalan Pelindungan Data Pribadi](../operations/kegagalan-pelindungan-data.md)
- [Runbook Cadangan Database](../operations/cadangan-database.md)
- [Figma: AksesBogor](https://www.figma.com/design/aTaMQUxVF2P1zQlJY3s4du/AksesBogor)
