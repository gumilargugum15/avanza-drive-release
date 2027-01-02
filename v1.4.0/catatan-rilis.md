## Avanza Drive 1.4.0 (versi lengkap)

### Perubahan
- **Cuaca di dashboard** (opsional, bawaan **mati**): suhu & kondisi nyata dari Open-Meteo di widget **Cuaca**. Nyalakan di **Pengaturan › Cuaca**, lalu pilih **Pakai lokasi ponsel** (memakai lokasi perkiraan terakhir, tanpa menyalakan GPS) atau **Pilih kota** (tanpa izin apa pun). Hanya titik yang dibulatkan ~1 km atau nama kota yang dikirim; tidak ada data pribadi.
- **Tampilan dashboard** baru di **Pengaturan › Tampilan dashboard**:
  - **Latar belakang**: *Ikuti waktu* (warna ikut pagi/siang/sore/malam, bawaan), *Polos*, *Aurora*, *Garis halus* — semua tetap gelap agar tidak silau.
  - **Gaya jam**: *Digital* (bawaan), *Digital + detik*, *Analog*.
  - **Sapaan waktu**: "Selamat pagi/siang/sore/malam" di atas jam (bawaan menyala).
- **Izin baru**: **Lokasi perkiraan** (ACCESS_COARSE_LOCATION) — hanya diminta saat fitur Cuaca dipakai dengan lokasi ponsel, dan hanya memakai lokasi terakhir yang sudah ada (tidak menyalakan GPS). Boleh ditolak; pakai "Pilih kota" sebagai gantinya.

Semua pilihan tampilan hanya hiasan, tersimpan di ponsel, dan langsung berlaku.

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

SHA-256 `avanza-drive.apk`: `29f298d42b8b56c545781f7b978a055cde23b3809ad2f02c49697876f6ad316a`
