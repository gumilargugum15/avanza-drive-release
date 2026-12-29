## Avanza Drive 1.1.0 (versi lengkap)

### Perubahan
- **YouTube di dalam Avanza Drive**: tombol YouTube (menu Aplikasi, favorit, Musik, Maps + YouTube) sekarang membuka YouTube versi web **di dalam** Avanza Drive, tidak keluar ke aplikasi YouTube. Di kiri atas ada tombol **← Dashboard**; tombol Kembali ponsel juga kembali ke dashboard. Ada tombol kembali ke halaman YouTube sebelumnya dan muat ulang. Setiap dibuka muncul peringatan **"Jangan menonton video saat mengemudi"**.
- **Tombol "◀ Avanza Drive" di atas Maps/Waze**: Maps dan Waze tetap dibuka sebagai aplikasinya sendiri, tetapi kini muncul tombol melayang (bisa digeser). Ketuk untuk kembali ke dashboard. Bisa dimatikan di **Pengaturan › Tombol kembali di atas Maps/Waze**.
- **Maps + YouTube berdampingan**: Maps di satu sisi, YouTube Avanza Drive di sisi lain.

### Izin baru
- **Tampilkan di atas aplikasi lain**: hanya untuk tombol melayang. Ditanyakan saat pertama membuka Maps/Waze, dengan pilihan **Izinkan** atau **Buka tanpa tombol**.
- **Internet**: hanya dipakai halaman YouTube. Avanza Drive sendiri tetap tidak mengirim data ke server mana pun.

### Keterbatasan
- Login akun Google biasanya diblokir Google di dalam aplikasi lain, jadi YouTube di sini tanpa akun/riwayat/langganan.
- Mode layar penuh video belum didukung.
- Belum divalidasi di ponsel sungguhan dan di head unit Toyota lewat T-Link (diuji di emulator).

### Cara pasang
Versi lengkap meminta akses notifikasi (info lagu & pesan), sehingga Google Play Protect memblokir pemasangan dari browser. Pasang lewat kabel USB:

```
adb install -r avanza-drive.apk
# ponsel dengan Dual App (mis. Infinix/XOS):
adb install -r --user 0 avanza-drive.apk
```

Memperbarui dari 1.0.x tidak menghapus data. Jangan mematikan Play Protect.

SHA-256 `avanza-drive.apk`: `e0c4756044bf3dcdbfd2e39a6aa21337398a42cc0a2aebffb227cfbb0d5fd904`
