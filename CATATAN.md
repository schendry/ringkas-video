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
  
# Rangkuman Proyek Ringkas Video
Per 25 Desember 2026

Aplikasi Android untuk mencari video YouTube dan meringkasnya dengan Gemini.
Repo: github.com/schendry/ringkas-video
Alur: ubah index.html > commit ke main > Actions hijau > Update di Obtainium

## Sudah terlihat jalan di ponsel
- Hasil pencarian berbentuk daftar, gambar muncul saat diketuk
- Label durasi video
- Hitungan pemakaian menit dan token

## Kode sudah dibuat, perlu dipasang atau dites
- Coba ulang otomatis saat server Gemini sibuk
- Saran pencarian saat mengetik
- Halaman Riwayat (30 pencarian, 200 ringkasan)
- Panduan API key di Pengaturan
- Arah beli/jual/netral/dua arah, 5 video sekali analisis
- Menu arah hanya muncul untuk topik pasar (perubahan kecil terakhir)
- Versi Windows: windows/package.json, windows/main.js,
  .github/workflows/windows.yml

## Belum dikerjakan
1. PENTING: jika repo publik, pindahkan release.p12 ke GitHub Secrets.
   Simpan cadangan file dan kata sandinya dulu. Perlu isi build.yml.
2. Ikon baru. Saran: A (hijau, tombol putar + baris teks).
   Perlu isi build.yml.
3. Format ringkasan sesuai jenis video:
   - Trading: arah, skenario, target
   - Review: kelebihan, kekurangan, layak atau tidak
   - Tutorial: bahan/alat, langkah-langkah
   - Lainnya: inti dan poin penting
4. Tombol update di dalam aplikasi

## Ingat
- Jangan bagikan API key, kata sandi, atau release.p12
- Pemakaian: sekitar 5.500 token per menit video
- Arah beli/jual adalah pendapat pembuat video, bukan saran investasi
- Bagikan APK: github.com/schendry/ringkas-video/releases/latest
- Unduhan Windows: github.com/schendry/ringkas-video/releases/tag/windows
- Kalau update bermasalah: ambil versi lama dari History di GitHub
