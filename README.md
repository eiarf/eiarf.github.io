# Download APK - Valentina

Website download APK buatan Valentina (eiarf), di-hosting di GitHub Pages.
File APK disimpan di GitHub Releases (`DumbOS-ROM/releases`), bukan di repo ini
dan bukan di Discord (link file Discord kedaluwarsa sekitar 24 jam).

## Prinsip

- Satu file `index.html`, tanpa JavaScript, tanpa aset eksternal.
- CSS seperlunya dan kompatibel browser lama, tombol download besar.
- Target: ringan di HP lama yang masih bisa HTTPS modern.
  Browser bawaan Android 4 kemungkinan gagal karena GitHub Pages mewajibkan
  TLS 1.2+ dan sertifikat Let's Encrypt tidak dipercaya Android di bawah 7.1.1.

## Menambah / memperbarui APK

1. Upload APK ke GitHub Releases, catat URL asset-nya
   (`https://github.com/<owner>/<repo>/releases/download/<tag>/<file>.apk`).
2. Tambah/ubah blok `<div class="app">` di `index.html`: nama, versi, ukuran,
   Android minimum, deskripsi singkat, link download, SHA-256.
3. Push. GitHub Pages memperbarui situs dalam beberapa menit.
