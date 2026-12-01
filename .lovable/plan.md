# Rencana NUSA VIDEO

## Yang akan dibangun
- Etalase pembeli berbahasa Indonesia di halaman utama, detail produk yang dapat dibagikan dengan kode referral, masuk/daftar, referral saya, checkout, dan riwayat pesanan.
- Panel admin terlindungi dengan ringkasan penjualan serta pengelolaan produk, kategori, pesanan, pengguna Telegram, referral, pembayaran, pengaturan situs, bot, dan hak akses admin.
- Interaksi Telegram dua arah: pesan siaran, perintah, tombol kategori, bantuan, dan webhook penerima yang diverifikasi.

## Data dan keamanan
- Aktifkan Cloud untuk akun, database, dan penyimpanan gambar/bukti pembayaran; pisahkan profil dan peran admin agar hak Super Admin tidak bisa diubah dari browser.
- Terapkan RLS serta pemeriksaan izin di tindakan admin; simpan gambar bukti transfer secara privat dan jaga token bot hanya di sisi server.
- Isi tiga kategori awal sesuai harga dan deskripsi yang diberikan. Produk dan testimoni tetap kosong sampai ada konten asli, agar situs tidak menampilkan contoh fiktif sebagai fakta.
- Buat pesanan pending, konfirmasi admin, akses video setelah sukses, referral dengan komisi awal 10% yang dapat diubah, dan status pembayaran komisi.
- Akses Super Admin pertama hanya diberikan kepada akun email yang Anda tentukan; email tersebut masih saya tunggu.

## Rincian teknis
- Pertahankan TanStack Start, React, Tailwind, dan komponen shadcn yang sudah ada.
- Gunakan Cloud Auth, fungsi server untuk aksi terlindungi, dan aturan database untuk stok, status pesanan, komisi, serta peran.
- Integrasikan webhook Telegram publik yang memeriksa token verifikasi sebelum memproses pesan; jangan menaruh token bot di kode atau browser.
- Terapkan pengaturan tema, logo, hero, tautan sosial, rekening, QRIS, serta diskon dari data situs.

## Pemeriksaan
- Jalankan pengujian yang menyentuh rute dan aturan komisi/stok; periksa build, metadata halaman, log pratinjau, dan alur utama pembeli/admin.
