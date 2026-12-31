# Arranger Pro 5X — Android WebView (Fase 1)

Proyek Android Studio minimal yang membungkus prototipe UI `arranger_pa5x_phase1.html` dalam mode **fullscreen landscape**, layar selalu menyala (*keep screen on*), dan Web Audio API aktif.

## Cara Build APK Otomatis di GitHub (Tanpa Android Studio)
1. Ekstrak file ZIP ini.
2. Buat repositori baru di **GitHub** (misalnya `pa5x-android-webview`).
3. Unggah seluruh **isi** folder `Pa5X_Android_WebView` (termasuk folder `.github/workflows/build-apk.yml`, `app/`, `build.gradle`, `settings.gradle`, dan `gradle.properties`) ke root repositori.
   - *Catatan:* Saat mengunggah lewat web GitHub, folder tersembunyi `.github` kadang tidak ikut terseret. Jika perlu, buat file baru langsung di GitHub dengan nama `.github/workflows/build-apk.yml` lalu tempel isinya.
4. Buka tab **Actions** di repositori GitHub kamu. Workflow **Build Android Debug APK** akan berjalan otomatis (bisa juga dijalankan manual lewat tombol **Run workflow**).
5. Setelah centang hijau (sekitar 2–4 menit), klik hasil run tersebut, lalu unduh **`Arranger-Pro-5X-debug-apk`** di bagian **Artifacts** → ekstrak untuk mendapatkan **`app-debug.apk`**.

## Cara Build APK di Android Studio (Lokal)
1. Buka **Android Studio** → **Open** → pilih folder `Pa5X_Android_WebView`.
2. Tunggu **Gradle Sync** selesai.
3. Klik **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. File APK berada di `app/build/outputs/apk/debug/app-debug.apk`.
