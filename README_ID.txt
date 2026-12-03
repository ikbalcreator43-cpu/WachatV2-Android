WACHAT V2 - PROYEK APK ANDROID

Isi:
- www/index.html: versi HTML Wachat V2 yang sudah diperbaiki untuk panggilan video dan voice note.
- capacitor.config.json: konfigurasi aplikasi Android.
- .github/workflows/build-apk.yml: otomatis membuat APK debug lewat GitHub Actions.

CARA MEMBUAT APK DARI HP:
1. Ekstrak ZIP ini.
2. Buat repository baru di GitHub, misalnya bernama WachatV2-Android.
3. Upload seluruh ISI folder hasil ekstrak ke repository (pastikan folder .github ikut ter-upload).
4. Buka tab Actions di repository GitHub.
5. Pilih workflow "Build Wachat V2 APK" lalu tekan Run workflow. Jika workflow belum terlihat, pastikan file .github/workflows/build-apk.yml sudah ada di branch main.
6. Tunggu sampai proses selesai dengan tanda hijau.
7. Buka hasil run tersebut, bagian Artifacts, lalu unduh Wachat-V2-debug-APK.
8. Ekstrak ZIP artifact dan buka app-debug.apk di Android untuk memasang.

CATATAN:
- Ini menghasilkan APK debug untuk instalasi/pengujian, belum APK release bertanda tangan untuk Play Store.
- Izinkan instalasi dari sumber ini jika Android memintanya.
- Panggilan video/suara membutuhkan izin kamera dan mikrofon. Pastikan Supabase Realtime dan Storage tetap aktif.
- Kualitas panggilan antarjaringan bisa memerlukan server TURN. APK tidak dapat menjamin panggilan berhasil di semua jaringan tanpa konfigurasi TURN.
- Jangan unggah service-role key atau rahasia backend ke HTML/repository. File saat ini memakai konfigurasi client-side yang sudah ada.
