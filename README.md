# Sistem Clocking Pekerja (PWA) — Versi 1.2

Fail disusun secara **rata (flat)** tanpa folder tambahan supaya mudah dimuat naik terus ke GitHub Pages dari telefon atau komputer.

## Nota Versi (Changelog)
- **v1.2 (Terkini):** Skrin log masuk, sokongan **Sign in with Google** (Firebase Auth), profil berasingan mengikut akaun, penyegerakan awan Firestore (pilihan), dan lencana versi `v1.2`.
- **v1.0:** Keluaran asal PWA (Clock In/Out, Rehat, garis masa harian, sejarah & KPI, eksport CSV, luar talian).

## Cara Kemas Kini ke GitHub Pages
1. Muat naik dan gantikan `index.html`, `manifest.json`, dan `sw.js` (serta `icon-192.png` & `icon-512.png` jika belum ada).
2. Pastikan `CACHE_NAME` dalam `sw.js` ialah `clocking-pwa-v1.2`.
3. Tunggu 1–2 minit sehingga tab **Actions** bertanda hijau.

## Cara Aktifkan Log Masuk Google (Firebase — Percuma)
1. Buka **https://console.firebase.google.com** dan cipta projek percuma.
2. Tambah aplikasi **Web (`</>`)** dan salin objek `firebaseConfig`.
3. Pergi ke **Authentication → Sign-in method → Google** dan tekan **Enable**.
4. Pergi ke **Authentication → Settings → Authorized domains** → tekan **Add domain** → masukkan domain GitHub Pages anda (contoh: `namapengguna.github.io`).
5. *(Pilihan)* Aktifkan **Firestore Database** untuk simpanan awan automatik.
6. Tampal objek `firebaseConfig` ke dalam `DEFAULT_FIREBASE_CONFIG` dalam `index.html` di GitHub (supaya aktif untuk semua pekerja), atau tampal terus di menu **Tetapan → Konfigurasi Firebase (Google)** dalam aplikasi.
