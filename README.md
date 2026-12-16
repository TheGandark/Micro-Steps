# Target & Kebiasaan 2027 (Siap Build APK Android)

Paket proyek ini berisi kode lengkap aplikasi **Target & Kebiasaan 2027** yang sudah dikonfigurasi untuk dibungkus menjadi **APK Android** menggunakan Capacitor atau layanan builder instan.

## Struktur Folder
- `www/index.html` — Aplikasi utama (Beranda Grid 9x9, Fokus Pilar, Daftar Harian, Pengingat, Statistik)
- `www/manifest.json` — Konfigurasi PWA / instalasi layar utama HP
- `capacitor.config.json` — Konfigurasi ID & nama aplikasi Android
- `package.json` — Dependensi Capacitor untuk kompilasi APK

## Cara Menjadikan File `.APK` Android

### Opsi 1: Tanpa Coding / Tanpa Android Studio (Tercepat - 2 Menit)
1. Upload folder `www` ini ke **GitHub Pages**, **Netlify**, atau **Vercel** hingga mendapatkan link URL (misal: `https://target2027.netlify.app`).
2. Buka situs **PWABuilder.com** atau **AppsGeyser** / **WebIntoApp**.
3. Masukkan link URL aplikasi Anda, lalu klik **Build / Generate APK**.
4. Unduh file `.apk` dan langsung instal di HP Android Anda.

### Opsi 2: Build APK Resmi via Capacitor & Android Studio
1. Ekstrak file ZIP ini dan buka terminal di dalam folder `target_kebiasaan_2027`.
2. Jalankan perintah berikut:
   ```bash
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
3. Setelah terbuka di **Android Studio**, pilih menu **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. File `app-debug.apk` akan otomatis tersimpan di folder `android/app/build/outputs/apk/debug/`.
