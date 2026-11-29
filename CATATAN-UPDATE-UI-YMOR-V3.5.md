# YMOR V3.5 - UI, Glass, dan Performa

## Perubahan tampilan
- Halaman tab keempat menjadi **Kamu**, dengan judul dan sapaan yang lebih menonjol.
- Ditambahkan daftar sampai enam lagu yang baru diputar dalam kartu dua kolom dengan artwork, judul, artis, dan aksi putar.
- Riwayat dengar, statistik/streak, akun, Dengarkan Bersama, integrasi, dan pengaturan tersedia dari halaman Kamu.
- Pintasan akun/pengaturan/riwayat tidak lagi memenuhi bagian atas Beranda.
- Navigasi bawah empat tab memakai kapsul gelap transparan, teks putih, dan ikon lebih jelas.
- Navigasi bawah tersembunyi ketika sebuah halaman lanjutan seperti Pengaturan dibuka.
- Palet default beralih ke warna cocoa/netral; tema warna sampul lagu lebih terasa.
- Pencarian memakai label YMOR Music.

## Performa dan efek
- Mode Lite melewati perekaman seluruh halaman untuk blur, mematikan animasi item/rekomendasi yang tidak perlu, dan mempercepat transisi bottom sheet.
- Mode normal tetap dapat memakai blur glass langsung jika perangkat mendukungnya.
- Mode Lite menggunakan panel glass statis ringan; efek tidak memproses ulang seluruh daftar saat scroll.
- Warna sampul menggunakan lagu yang sedang diputar, atau lagu terbaru jika belum ada lagu aktif.
- Material You mengambil warna dinamis wallpaper Android pada Android 12+; platform lain memakai fallback cocoa.

## Streak dan berbagi
- Jumlah hari streak dihitung dari tanggal riwayat dengar lokal, tidak menggunakan angka contoh tetap.
- Tombol rekap membuka halaman Statistik dan fitur ekspor/share yang sudah ada.
- Ringkasan gambar berbagi menambahkan jumlah hari streak jika tersedia; gambar statistik yang ada juga memuat nama aplikasi Ymor sebagai branding.

## Yang belum dapat diklaim
- Build APK belum dijalankan tuntas pada lingkungan ini karena unduhan Gradle gagal tersambung. Kode, resource XML, dan referensi string sudah diperiksa secara statis.
- Efek blur real-time sengaja hanya aktif di mode normal. Mode Lite memakai panel kaca statis supaya tetap ringan saat menggulir.
