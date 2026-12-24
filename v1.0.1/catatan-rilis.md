## Avanza Drive 1.0.1 (versi lengkap)

### Perubahan
- **Maps + YouTube berdampingan di Android 12 atau lebih lama**: Android versi ini tidak mengizinkan aplikasi membuka layar terbagi sendiri. Sebelumnya muncul pesan keliru ("Maps mungkin terbuka layar penuh"). Sekarang tampil jendela **"Layar terbagi harus diatur manual"** berisi cara manual dan tombol **Buka Maps/Waze** atau **Buka YouTube** untuk membuka salah satunya saja.
- Di Android 12L atau lebih baru, layar terbagi tetap dibuka otomatis seperti sebelumnya.
- Catatan: sebagian ponsel (mis. vivo Funtouch OS) hanya mengizinkan aplikasi tertentu untuk layar terbagi.

### Cara pasang
Versi lengkap meminta akses notifikasi (info lagu & pesan), sehingga Google Play Protect memblokir pemasangan dari browser. Pasang lewat kabel USB:

```
adb install -r avanza-drive.apk
# ponsel dengan Dual App (mis. Infinix/XOS):
adb install -r --user 0 avanza-drive.apk
```

Memperbarui dari 1.0.0 tidak menghapus data. Jangan mematikan Play Protect. Belum divalidasi di head unit Toyota sungguhan.

SHA-256 `avanza-drive.apk`: `0de802caf62d48fb4dbb88ba7e2bbf35459fdafeeedf9f4f97b4f2d5237ad1a8`
