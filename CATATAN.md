# Catatan Ringkas Video

Aplikasi Android untuk mencari video YouTube dan meringkasnya
dengan Gemini.

## File
- index.html: tampilan dan fungsi aplikasi
- .github/workflows/build.yml: merakit dan merilis APK
- release.p12: tanda tangan tetap, JANGAN dihapus

## Cara memperbarui
1. Ubah index.html, lalu commit ke main.
2. Tunggu centang hijau di tab Actions.
3. Buka Obtainium, lalu tekan Update. Key tetap tersimpan.

## API key
- YouTube: Google Cloud Console > APIs & Services > Credentials
- Gemini: aistudio.google.com/apikey
- Diisi di Pengaturan aplikasi, jangan ditaruh di GitHub.
- KEYSTORE_PASSWORD ada di GitHub Secrets. Jangan diganti.

## Kalau bermasalah
- "High demand": server Gemini penuh, coba lagi nanti.
- Model cadangan: gemini-3.5-flash-lite, gemini-3.6-flash
- Bar kuota hanya perkiraan dari aplikasi ini.

## Ide berikutnya
- Tombol update di dalam aplikasi
- Google Play internal testing (perlu PC)
