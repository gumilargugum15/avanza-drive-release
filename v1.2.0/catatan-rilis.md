## Avanza Drive 1.2.0 (versi lengkap)

### Perubahan
- **T-Link terbuka otomatis**: saat Avanza Drive dibuka, T-Link (aplikasi resmi JVCKENWOOD atau T Auto Link) ikut terbuka bila terpasang. Di atas T-Link muncul tombol melayang **"◀ Avanza Drive"**: tekan **Start now/Connect** di T-Link, lalu ketuk tombol itu untuk kembali ke dashboard.
- Hanya sekali setiap Avanza Drive baru dibuka, tidak setiap kembali dari Maps/YouTube.
- **Pengaturan › Buka T-Link otomatis**: sakelar untuk menyalakan/mematikan (bawaan menyala) dan tombol **Buka** untuk membuka T-Link kapan saja.
- Avanza Drive hanya **membuka** T-Link. Tombol "Start now" dan sambungan T-Link tetap ditekan sendiri (aturan Android), dan Avanza Drive tidak bisa mengetahui apakah T-Link sudah tersambung.
- Tidak ada izin baru dibanding 1.1.0.

Diuji di emulator. Belum divalidasi di ponsel sungguhan dan di head unit Toyota lewat T-Link.

Perubahan 1.1.0 (YouTube di dalam aplikasi, tombol kembali di atas Maps/Waze): lihat `../v1.1.0/catatan-rilis.md`.

### Cara pasang
Versi lengkap meminta akses notifikasi (info lagu & pesan), sehingga Google Play Protect memblokir pemasangan dari browser. Pasang lewat kabel USB:

```
adb install -r avanza-drive.apk
# ponsel dengan Dual App (mis. Infinix/XOS):
adb install -r --user 0 avanza-drive.apk
```

Memperbarui dari 1.x tidak menghapus data. Jangan mematikan Play Protect.

SHA-256 `avanza-drive.apk`: `fe2782e9c28561bd29de03dd71c687b7c18c020c1f76c4b06d9dbac69615327e`
