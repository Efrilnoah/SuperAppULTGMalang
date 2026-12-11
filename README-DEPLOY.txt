SUPER APP ULTG MALANG — PAKET AWAL
=================================

ISI PAKET
- index.html       Halaman utama + Agenda Harian + dashboard admin
- giat.html        GIAT Flyer Maker V11 (file asli dipertahankan)
- worker.js        API Cloudflare Worker
- schema.sql       Struktur database D1
- wrangler.toml    Konfigurasi deploy (isi database_id)
- manifest.json    Identitas PWA
- sw.js            Service worker
- assets/          Logo ULTG Malang 192 dan 512

FITUR FRONTEND YANG SUDAH DIBUAT
- Halaman utama dengan dua modul Agenda Harian dan GIAT Flyer.
- Agenda satu Gardu Induk per laporan.
- Checklist aktivitas, isian manual, Counter OLTC/AVR Trafo 1–6, cuaca, dan unggah beberapa foto.
- Pengiriman laporan dan penguncian untuk pengguna (tidak tersedia fitur edit pengguna).
- Login admin, daftar laporan, edit dan hapus laporan.
- Rekap Minggu–Sabtu; pergantian periode pada Minggu 00.00 WIB. Riwayat tidak dihapus.
- Cetak laporan melalui dialog cetak browser (pilih Save as PDF).
- PWA dapat dipasang dari browser yang mendukung.

PERSIAPAN CLOUDFLARE (BELUM DIJALANKAN)
1. Buat database D1 bernama ultg-malang-db.
2. Jalankan schema.sql pada database D1.
3. Buat bucket R2 bernama ultg-malang-dokumentasi.
4. Salin database ID ke wrangler.toml, mengganti ISI_DATABASE_ID_SETELAH_MEMBUAT_D1.
5. Buat Worker/Pages project dan deploy folder ini.
6. Atur secrets/environment variables:
   ADMIN_USERNAME = username admin pilihan sendiri
   ADMIN_PASSWORD = password admin pilihan sendiri
   SESSION_SECRET = string acak panjang minimal 32 karakter
7. Pastikan binding D1 bernama DB dan R2 bernama PHOTOS sesuai wrangler.toml.

CATATAN PENTING
- Jangan kirim username/password admin atau SESSION_SECRET melalui chat.
- Worker ini menerima foto maksimal 20 file per laporan dan 8 MB per foto.
- Versi awal API menyimpan foto di R2 dan metadata/laporan di D1.
- Untuk menampilkan foto kembali pada halaman admin, endpoint foto privat dan UI galeri perlu ditambahkan pada tahap berikutnya.
- Statistik mingguan dihitung dari tanggal kegiatan yang dipilih, bukan waktu unggah.
- Saat ini file statis dan API disiapkan untuk Cloudflare Worker dengan Static Assets.
- Uji dahulu pada deployment percobaan sebelum digunakan untuk data operasional resmi.
