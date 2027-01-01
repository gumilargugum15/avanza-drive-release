## Avanza Drive 1.3.0 (versi lengkap)

### Perubahan
- **YouTube layar penuh**: bilah atas dihapus, dan bilah status/navigasi ponsel disembunyikan selama YouTube terbuka (usap dari tepi layar untuk memunculkannya sebentar). Untuk kembali ke dashboard: tombol bulat kecil transparan **←** di pojok kiri atas, atau tombol **Kembali** ponsel.
- **Pemberitahuan versi baru**: saat dibuka, Avanza Drive menanyakan nomor versi terbaru ke kagoemdigital.my.id (tanpa data pribadi). Bila ada, muncul **"Versi baru … tersedia"** › **Lihat**.
- **Pengaturan › Tentang**: **Versi aplikasi** dengan tombol **Cek**/**Perbarui**, dan sakelar **"Beri tahu bila ada versi baru"** (bawaan menyala).
- Tidak ada izin baru dibanding 1.2.0.

Catatan: pemberitahuan versi baru berlaku mulai 1.3.0. Dari versi sebelumnya, perbarui manual sekali ini.

Diuji di emulator. Belum divalidasi di ponsel sungguhan dan di head unit Toyota lewat T-Link.

Versi lengkap: tombol **Lihat** membuka halaman rilis ini, karena pemasangan harus lewat kabel USB.

### Cara pasang
Versi lengkap meminta akses notifikasi (info lagu & pesan), sehingga Google Play Protect memblokir pemasangan dari browser. Pasang lewat kabel USB:

```
adb install -r avanza-drive.apk
# ponsel dengan Dual App (mis. Infinix/XOS):
adb install -r --user 0 avanza-drive.apk
```

Memperbarui dari 1.x tidak menghapus data. Jangan mematikan Play Protect.

SHA-256 `avanza-drive.apk`: `e562b1391089b6156425e7e11c59873787ef7ddf34550bf00edb399d8a6fc06d`
