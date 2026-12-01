# Nusa Tutorial Market

NUSA VIDEO dengan 2 bagian: Website Pembeli + Dashboard Super Admin.

TEMA & DESAIN:
- Dark mode premium, warna utama Ungu (#7C3AED) + Hitam (#0F0F0F) + Putih
- Font: Poppins / Inter
- Card rounded-2xl, shadow halus, animasi halus saat pindah halaman
- Responsive penuh, enak di HP dan Laptop
- Bahasa: Bahasa Indonesia semua
- Teknologi: React + Tailwind CSS + Supabase + shadcn/ui

BAGIAN 1: WEBSITE PEMBELI - NUSA VIDEO


1. HALAMAN UTAMA:
- Header: Logo NUSA VIDEO, Menu (Beranda, Katalog, Referral, Bantuan), Tombol Login, Tombol Beli via Telegram
- Hero Section: Judul besar "Belajar Apa Saja Lewat Video Tutorial Premium di NUSA VIDEO", Deskripsi, Tombol "Lihat Katalog" dan "Chat Telegram"
- 3 Kategori Utama dalam bentuk Card Besar:
  a. VIDEO MURAH - Rp 10.000 - Rp 25.000 - Untuk pemula, durasi pendek, tanpa file praktek
  b. VIDEO MAHAL - Rp 50.000 - Rp 100.000 - Materi lengkap + file praktek
  c. VIDEO PREMIUM - Rp 150.000 - Rp 300.000 - Materi lengkap + file praktek + grup konsultasi + update selamanya
- Setiap Card Kategori ada: Ikon, Nama, Harga Mulai Dari, Deskripsi, Tombol "Lihat Video"
- Bagian Katalog Produk: Grid semua video tutorial. Setiap produk menampilkan: Thumbnail, Judul, Kategori, Harga, Rating Bintang, Stok Tersisa, Tombol "Beli Sekarang" dan Tombol "Bagikan Link"
- Jika Stok = 0, tombol Beli berubah jadi "Stok Habis" dan tidak bisa diklik
- Bagian Testimoni, Bagian Cara Beli (3 langkah), Footer (NUSA VIDEO, Sosmed, WhatsApp)

2. HALAMAN DETAIL PRODUK:
- Thumbnail besar, Judul, Harga, Stok, Deskripsi lengkap, Isi Materi, Durasi
- Tombol Beli Sekarang, Beli via Telegram, Bagikan Link

3. SISTEM REFERRAL / BAGIKAN LINK - NUSA VIDEO:
- Setiap pengguna yang login bisa klik "Bagikan Link" di produk manapun
- Sistem membuat link unik: nusavideo.com/p/nama-produk?ref=KODE_UNIK_USER
- Jika ada yang beli lewat link itu, yang membagikan dapat komisi (default 10%, bisa diubah admin)
- Halaman "Referral Saya": Menampilkan Link Referral Saya, Total Klik, Total Penjualan dari Link Saya, Total Komisi, Status Komisi (Belum Dibayar / Sudah Dibayar), Tombol Copy Link dan Share ke WhatsApp / Telegram

4. SISTEM PEMBELIAN:
- Pembeli pilih produk -> Pilih Metode Pembayaran (QRIS / Transfer Bank) -> Muncul QRIS / No Rekening -> Pembeli upload bukti transfer -> Order masuk dengan status Pending -> Admin konfirmasi -> Status jadi Sukses -> Pembeli dapat akses Link Video
- Halaman "Pesanan Saya": List order pembeli + status + link video jika sudah sukses

BAGIAN 2: DASHBOARD SUPER ADMIN - NUSA VIDEO

Admin login dengan email + password. Sidebar kiri: Dashboard, Produk, Kategori, Order, Pengguna, Referral, Bot Telegram, Pembayaran, Pengaturan Website.

1. DASHBOARD UTAMA:
- 4 Kartu: Total Pendapatan Hari Ini (Rp), Total Order Hari Ini, Total Pengguna Telegram, Total Komisi Referral yang Harus Dibayar
- Grafik Pendapatan 7 Hari Terakhir (Line Chart)
- Grafik Order per Kategori (Pie Chart: Murah / Mahal / Premium)
- Tabel Order Terbaru (5 order terakhir)
- Notifikasi Live: Jika ada order baru, muncul notifikasi + bunyi "ting!" (bisa di-mute)

2. MANAJEMEN PRODUK (Admin Bisa Ubah Semua):
- Tabel Produk: Thumbnail, Judul, Kategori, Harga, Stok, Status (Aktif / Nonaktif)
- Tombol: Tambah Produk, Edit, Hapus, Duplikat Produk
- Form Produk: Judul Tutorial, Kategori (Pilih: Murah / Mahal / Premium), Harga, Stok, Deskripsi, Isi Materi, Durasi, Link Video (Google Drive / YouTube Unlisted), Upload Thumbnail, Status

3. MANAJEMEN KATEGORI (Admin Bisa Ubah Semua):
- Tabel Kategori: Nama, Ikon, Warna, Deskripsi
- Admin bisa Tambah Kategori Baru, Edit Nama Kategori, Ganti Warna & Ikon, Hapus Kategori
- Default ada 3: Video Murah, Video Mahal, Video Premium, tapi bisa diganti jadi nama apa saja

4. MANAJEMEN ORDER:
- Tabel Order: ID Order, Nama Produk, Nama Pembeli, Harga, Metode Pembayaran, Bukti Transfer (bisa dilihat), Status (Pending / Sukses / Gagal), Tanggal
- Admin bisa Ubah Status Order, Lihat Bukti Transfer, Hapus Order, Tambah Order Manual
- Tombol Export Order ke CSV

5. MANAJEMEN PENGGUNA:
- Tabel Pengguna: ID Telegram, Username, Nama, Tanggal Gabung, Total Order, Total Komisi
- Fitur Search, Filter, Ban / Unban Pengguna, Edit Nama, Hapus Pengguna

6. MANAJEMEN REFERRAL:
- Tabel Referral: Nama Pengguna, Kode Referral, Total Klik, Total Penjualan, Total Komisi, Status Komisi
- Admin bisa Ubah Status Komisi (Belum Dibayar -> Sudah Dibayar), Ubah Persentase Komisi (misal 10% jadi 15% atau 20%)

7. MANAJEMEN BOT TELEGRAM - NUSA VIDEO:
- Halaman khusus untuk setting Bot
- Input Telegram Bot API Key (tipe password, ada tombol show/hide, setelah tersimpan hanya tampil ****1234)
- Tombol: Hubungkan Bot, Cek Status Bot, Set Webhook
- Setelah terhubung tampilkan: Nama Bot, Username Bot (@...), Status Online (titik hijau)
- Setting Pesan Bot (Admin bisa ketik sendiri):
    - Pesan Selamat Datang (/start)
    - Pesan saat klik Video Murah
    - Pesan saat klik Video Mahal
    - Pesan saat klik Video Premium
    - Pesan saat klik Bagikan Link
    - Pesan saat klik Bantuan
- Setting Tombol Bot: Admin bisa Tambah Tombol Baru, Edit Nama Tombol, Hapus Tombol
- Contoh Tombol Default di Bot:
  [🎬 Video Murah] [💎 Video Mahal]
  [👑 Video Premium]
  [🔗 Bagikan Link] [📞 Bantuan]
- Halaman Broadcast: Textarea untuk kirim pesan ke semua pengguna Telegram + Tombol Kirim ke Semua
- PENTING: API Key HANYA disimpan di Supabase Secrets / Backend, TIDAK BOLEH tampil di frontend

8. MANAJEMEN PEMBAYARAN:
- Admin bisa Upload / Ganti Gambar QRIS
- Admin bisa Tambah / Edit / Hapus Rekening Bank (Nama Bank, No Rekening, Atas Nama)
- Admin bisa Aktif / Nonaktifkan Metode Pembayaran (QRIS Aktif / Nonaktif, Transfer Bank Aktif / Nonaktif)
- Admin bisa Setting Diskon (Nama Diskon, Persentase, Tanggal Mulai - Selesai)

9. PENGATURAN WEBSITE / SUPER ADMIN (Admin Bisa Ubah APAPUN):
- Nama Website: NUSA VIDEO (bisa diganti kapan saja)
- Logo Website (Upload logo baru)
- Warna Tema Utama (Pilih: Ungu, Biru, Merah, Hijau, Hitam - langsung berubah di seluruh website)
- Teks Hero / Judul Utama di halaman depan
- Teks Deskripsi di halaman depan
- Banner / Gambar Hero (Upload gambar baru)
- Nomor WhatsApp Admin
- Username Telegram Bot
- Link Instagram, TikTok, YouTube
- Semua perubahan langsung tersimpan ke database Supabase dan langsung berubah di website pembeli tanpa deploy ulang
- Ada tombol "Lihat Website Sebagai Pembeli"

10. MANAJEMEN ADMIN:
- Super Admin bisa Tambah Admin Baru
- Setiap admin baru bisa diatur hak aksesnya: (Bisa Edit Produk Saja / Bisa Edit Semua / Hanya Lihat Saja)

DATABASE SUPABASE - NUSA VIDEO

Buatkan tabel-tabel ini di Supabase:
- products (id, title, category, price, stock, description, video_link, thumbnail, status, created_at)
- categories (id, name, icon, color, description)
- orders (id, product_id, buyer_name, buyer_telegram_id, price, payment_method, proof_image, status, referral_code, created_at)
- users (id, telegram_id, username, name, joined_at, is_banned)
- referrals (id, user_id, referral_code, total_clicks, total_sales, total_commission, commission_status)
- site_settings (id, key, value)
- bot_settings (id, bot_token_encrypted, bot_username, is_active)
- payments (id, type, name, number, image, is_active)
Semua tabel pakai RLS agar hanya admin yang bisa edit, pembeli hanya bisa baca produk yang aktif.

Buatkan semuanya sekarang, lengkap dan langsung bisa dipakai untuk NUSA VIDEO.

This project was built with [Lovable](https://lovable.dev).

**Live app**: https://nusa-tutorial-market.lovable.app

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/49704397-790d-49c2-b26d-90bfc550c238).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
