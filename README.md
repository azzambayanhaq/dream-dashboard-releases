# Dream Dashboard untuk Windows

Dream Dashboard membantu kamu mengatur tugas, catatan, kebiasaan, dan keuangan di satu tempat.

Nice Dream Production menyediakan Dream Dashboard secara gratis untuk penggunaan pribadi dan bisnis. Kode sumber aplikasi tetap privat.

[Catatan v2.2.0](v2.2.0.md) · [Catatan v2.1.0](v2.1.0.md) · [Catatan v2.0.0](v2.0.0.md) · [Lisensi dan privasi](EULA.txt)

[Lihat daftar rilis resmi](https://github.com/azzambayanhaq/dream-dashboard-releases/releases)

## Mengunduh dan memeriksa installer

Buka versi stabil yang kamu inginkan dan cari bagian **Assets**. Unduh installer `Dream-Dashboard-X.Y.Z-x64-setup.exe` dan `SHA256SUMS.txt` dari versi yang sama. Arsip otomatis *Source code* hanya berisi dokumentasi repository ini.

Buka PowerShell di folder unduhan. Ganti X.Y.Z dengan nomor versi yang kamu unduh.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\Dream-Dashboard-X.Y.Z-x64-setup.exe"
```

Cocokkan nilai Hash dengan SHA256SUMS.txt. Jika berbeda, jangan jalankan installer. Pemeriksaan ini membantu mendeteksi berkas yang berubah. Tanda tangan digital penerbit perlu diperiksa secara terpisah.

## Sebelum memperbarui

Cadangkan data dari aplikasi desktop dan tutup aplikasi sepenuhnya melalui menu tray Windows. Baca catatan versi untuk mengetahui perubahan dan persyaratan instalasi.
