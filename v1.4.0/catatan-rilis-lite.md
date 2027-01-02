## Avanza Drive Lite 1.4.0

Versi untuk **diunduh langsung dari internet** (kagoemdigital.my.id), tanpa akses notifikasi (tanpa info lagu & halaman Pesan). Lihat `../v1.0.0/catatan-rilis-lite.md` untuk perbandingan lengkap dengan versi lengkap.

### Perubahan
- **Cuaca di dashboard** (opsional, bawaan **mati**): suhu & kondisi nyata dari Open-Meteo di widget **Cuaca**. Nyalakan di **Pengaturan › Cuaca**, lalu pilih **Pakai lokasi ponsel** (memakai lokasi perkiraan terakhir, tanpa menyalakan GPS) atau **Pilih kota** (tanpa izin apa pun). Hanya titik yang dibulatkan ~1 km atau nama kota yang dikirim; tidak ada data pribadi.
- **Tampilan dashboard** baru di **Pengaturan › Tampilan dashboard**:
  - **Latar belakang**: *Ikuti waktu* (warna ikut pagi/siang/sore/malam, bawaan), *Polos*, *Aurora*, *Garis halus* — semua tetap gelap agar tidak silau.
  - **Gaya jam**: *Digital* (bawaan), *Digital + detik*, *Analog*.
  - **Sapaan waktu**: "Selamat pagi/siang/sore/malam" di atas jam (bawaan menyala).
- **Izin baru**: **Lokasi perkiraan** (ACCESS_COARSE_LOCATION) — hanya diminta saat fitur Cuaca dipakai dengan lokasi ponsel, dan hanya memakai lokasi terakhir yang sudah ada (tidak menyalakan GPS). Boleh ditolak; pakai "Pilih kota" sebagai gantinya.

Semua pilihan tampilan hanya hiasan, tersimpan di ponsel, dan langsung berlaku.

Diuji di emulator. Belum divalidasi di ponsel sungguhan dan di head unit Toyota lewat T-Link.

Versi Lite: tombol **Lihat** › **Unduh** langsung mengunduh APK terbaru; buka file itu untuk memperbarui.

### Cara pasang / perbarui
1. Unduh `avanza-drive-lite.apk` di folder ini.
2. Buka file tersebut di HP Android; bila diminta, izinkan "Instal dari sumber tidak dikenal". Memperbarui dari 1.x tidak menghapus data.

Android 7.0 atau lebih baru.

SHA-256 `avanza-drive-lite.apk`: `1907a57a8e231d2cc698d113acb0b34f66594df5da1b2e57c82c17a937b85759`
