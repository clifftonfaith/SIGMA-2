SIGMA — PROYEK APK ANDROID (Capacitor)
=======================================
Isi:
  www/index.html            website SIGMA (satu file, foto sudah tertanam)
  assets/                   ikon dan splash screen sumber (diubah otomatis ke semua ukuran)
  capacitor.config.json     nama app "SIGMA", ID paket id.sigma.app
  package.json              daftar dependensi
  .github/workflows/        build APK otomatis di GitHub (tanpa Android Studio)

=== JALUR A — TANPA MEMASANG APA PUN DI LAPTOP (paling mudah) ===
1. Buat akun gratis di github.com, lalu buat repositori baru (misal "sigma-app").
2. Unggah SEMUA isi folder ini ke repositori (termasuk folder tersembunyi .github).
3. Buka tab "Actions" -> "Build SIGMA APK" -> "Run workflow". Tunggu sekitar 5-10 menit.
4. Buka hasil run yang berwarna hijau -> bagian "Artifacts" -> unduh "SIGMA-apk" (zip berisi app-debug.apk).
5. Kirim app-debug.apk ke HP Android (WhatsApp/Drive/kabel), buka file, izinkan
   "Instal dari sumber tidak dikenal", lalu pasang.

=== JALUR B — BUILD DI LAPTOP ===
Kebutuhan: Node.js 22+, JDK 21, Android Studio.
  npm install
  npx cap add android
  npx capacitor-assets generate --android
  npx cap sync android
  npx cap open android      (Android Studio terbuka -> Build > Build APK(s))
Hasil: android/app/build/outputs/apk/debug/app-debug.apk

=== MENGUBAH ISI ===
Edit www/index.html, lalu jalankan "npx cap sync android" dan build ulang
(Jalur A: cukup unggah ulang index.html lalu jalankan workflow lagi).
Ganti ikon: timpa file di assets/ (icon-only.png 1024x1024, splash.png 2732x2732).

=== CATATAN PENTING ===
- APK ini bertipe DEBUG: cocok untuk dibagikan dan dipresentasikan, TIDAK untuk Play Store.
  Rilis Play Store butuh APK/AAB bertanda tangan (release keystore) + akun developer Google ($25).
- Android akan menampilkan peringatan keamanan saat memasang APK dari luar Play Store; itu normal.
- Font Google butuh internet; tanpa internet memakai font sistem.
- Login/Register hanya simulasi tanpa backend.
- Aplikasi iPhone (IPA) butuh Mac + Xcode + akun Apple Developer; untuk iPhone gunakan paket PWA.
