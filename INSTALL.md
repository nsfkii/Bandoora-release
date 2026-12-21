# Panduan instalasi Bandoora untuk Android

## Persyaratan

- Android 13 atau lebih baru.
- Unduh APK hanya dari halaman GitHub Releases resmi Bandoora.
- Jangan memasang APK yang diterima melalui mirror, pesan pribadi, atau tautan yang tidak terverifikasi.

## Verifikasi file

Versi 1.0 (versionCode 1) memiliki SHA-256 berikut:

`2F1233666A62CA265712EC66F1CF25B8378E5753E2714BD87604EDA9C19E883B`

Di Windows PowerShell, dari folder unduhan:

```powershell
Get-FileHash -Algorithm SHA256 .\bandoora-1.0-release-r1.apk
```

Pastikan hasilnya sama persis. Jika berbeda, jangan instal.

## Kelayakan instalasi Android

Tautan GitHub menyediakan berkas APK, tetapi tidak menjamin Android dapat memasangnya pada setiap perangkat. Pemeriksaan pengembang dan kelayakan paket bergantung pada perangkat dan jalur instalasi. Kelayakan pemasangan umum untuk paket Bandoora belum dikonfirmasi. Jika Android menyatakan pengembang atau paket belum dapat diverifikasi, hentikan dan hubungi Bandoora; jangan menonaktifkan Play Protect atau melewati pemeriksaan sistem.

## Instalasi baru

1. Unduh APK dari tombol di landing page atau GitHub Release resmi.
2. Buka berkas yang selesai diunduh dan ikuti dialog Android.
3. Android dapat meminta konfirmasi untuk memasang aplikasi dari browser atau menampilkan pemeriksaan verifikasi pengembang. Ikuti alur yang diberikan sistem. Jangan menonaktifkan Play Protect atau memakai ADB untuk melewati pemeriksaan. Jika pemasangan ditolak atau status pengembang tidak jelas, hentikan dan hubungi Bandoora.
4. Setelah terpasang, buka Bandoora dan gunakan Guest atau daftar akun USER melalui aplikasi.

## Memperbarui aplikasi

Unduh rilis resmi terbaru dan buka APK di perangkat yang sudah memiliki Bandoora. APK harus menggunakan nama paket dan sertifikat penandatanganan yang sama agar dapat memperbarui instalasi tanpa menghapus data. Jangan mencopot aplikasi atau menghapus datanya sebagai langkah pemecahan masalah; minta bantuan jika Android menolak pembaruan.

## Bantuan

Email resmi: [bandoora0101@gmail.com](mailto:bandoora0101@gmail.com).
