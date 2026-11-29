<div align="center">
  <img src="docs/logo.png" alt="Logo TambakCare" width="84" height="84">
  <h1>TambakCare</h1>
  <p>
    <strong>Pantau Kualitas Air Tambak dari Mana Saja, Kapan Saja</strong><br>
    <sub>Sistem monitoring tambak berbasis IoT: sensor di kolam membaca suhu, pH, dan salinitas terus-menerus, lalu datanya langsung tampil di HP dan dashboard web Anda.</sub>
  </p>
  <p>
    <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/zhapers/tambakcare-apk?style=for-the-badge&label=Versi&color=1FA68A&labelColor=0F2A2E" alt="Versi terbaru"></a>
    <img src="https://img.shields.io/badge/Android-7.0%2B-0F2A2E?style=for-the-badge&logo=android&logoColor=3DDC84" alt="Android 7.0+">
    <a href="../../releases/latest"><img src="https://img.shields.io/github/downloads/zhapers/tambakcare-apk/total?style=for-the-badge&label=Unduhan&color=1FA68A&labelColor=0F2A2E" alt="Total unduhan"></a>
    <a href="https://www.tambakcare.my.id"><img src="https://img.shields.io/badge/Web-tambakcare.my.id-0F2A2E?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Dashboard web"></a>
  </p>
  <p>
    <a href="../../releases/latest/download/tambakcare.apk"><strong>⬇️ Unduh APK</strong></a> &nbsp;·&nbsp;
    <a href="#-fitur">Fitur</a> &nbsp;·&nbsp;
    <a href="#-cara-pasang">Cara Pasang</a> &nbsp;·&nbsp;
    <a href="#-kebutuhan-hp">Kebutuhan HP</a> &nbsp;·&nbsp;
    <a href="#-pertanyaan-umum">FAQ</a> &nbsp;·&nbsp;
    <a href="CHANGELOG.md">Riwayat Versi</a>
  </p>
</div>

---

## 🔄 Cara Kerjanya

```text
Sensor suhu · pH · salinitas di kolam
   └─▶ Alat TambakCare (ESP32) membaca & mengirim data, menjalankan aerator otomatis
         └─▶ Server cloud
               ├─▶ Aplikasi Android: pantau, kontrol, dan terima peringatan
               └─▶ Dashboard web: pantau lewat browser
```

> [!NOTE]
> **Aerator otomatis tetap jalan walau HP Anda mati.** Aturan otomatis disimpan dan dijalankan langsung oleh alat di kolam, bukan oleh aplikasi.

---

<a name="-fitur"></a>
## ✨ Fitur

| Kategori | Yang Bisa Dilakukan |
|---|---|
| **Data Real-time** | Suhu, pH, dan salinitas/TDS (ppt) tampil langsung dari kolam, lengkap dengan status **Normal / Waspada / Kritis** dan grafik tren. |
| **Peringatan Dini** | Notifikasi ke HP saat kondisi air melewati batas aman, plus laporan ke Telegram, Email, atau Discord. |
| **Kontrol Aerator** | Nyalakan atau matikan aerator dari HP, atau atur supaya menyala otomatis berdasarkan kondisi air. |
| **Riwayat & Laporan** | Semua data tersimpan dan bisa diunduh sebagai CSV, Excel, atau TXT untuk laporan. |
| **Jadwal Perawatan** | Catat dan tandai perawatan kolam beserta foto buktinya. |
| **Banyak Kolam, Satu Akun** | Kelola beberapa alat sekaligus dan atur batas aman per kolam. |
| **Update Mudah** | Aplikasi memberi tahu kalau ada versi baru dan bisa langsung dipasang, tanpa uninstall. |

---

<a name="-cara-pasang"></a>
## 📲 Cara Pasang

1. Buka halaman **[Rilis terbaru](../../releases/latest)**, lalu unduh **`tambakcare.apk`**.
2. Buka file yang sudah diunduh. Kalau Android meminta izin **"Instal aplikasi tidak dikenal"**, izinkan untuk browser atau pengelola file yang Anda pakai.
3. Buka TambakCare, lalu masuk dengan akun TambakCare Anda.

> [!TIP]
> Akun dibuatkan oleh tim kami setelah pembelian, dan aktif setelah voucher sewa ditukarkan. Versi berikutnya bisa dipasang langsung di atas versi lama, data Anda tetap aman.

> [!IMPORTANT]
> Unduh APK **hanya dari halaman ini**. Setiap rilis ditandatangani dengan kunci yang sama. Android akan menolak memasang update palsu di atas aplikasi asli.

---

<a name="-kebutuhan-hp"></a>
## 📋 Kebutuhan HP

| Komponen | Minimum | Rekomendasi |
|---|---|---|
| **Android** | 7.0 | 12 ke atas |
| **RAM** | 2 GB | 4 GB ke atas |
| **Penyimpanan** | ±150 MB kosong | ±300 MB kosong |
| **Layanan Google Play** | Terpasang | Versi terbaru |
| **Internet** | Wi-Fi atau data seluler | Koneksi stabil |

---

<a name="-pertanyaan-umum"></a>
## ❓ Pertanyaan Umum

<details>
<summary><strong>Muncul peringatan Play Protect saat memasang.</strong></summary>

Ini wajar untuk aplikasi yang dipasang di luar Play Store. Pilih **Detail lainnya → Tetap instal**.
</details>

<details>
<summary><strong>Login tertahan lama saat pakai Wi-Fi.</strong></summary>

Biasanya karena pengaturan IPv6 di router bermasalah. Coba login pakai data seluler. Kalau berhasil, matikan IPv6 di pengaturan router atau hubungi penyedia internet Anda.
</details>

<details>
<summary><strong>Apakah harus uninstall dulu sebelum update?</strong></summary>

Tidak perlu. Pasang versi baru langsung di atas versi lama, atau update dari dalam aplikasi.
</details>

<details>
<summary><strong>Tidak punya HP Android?</strong></summary>

Gunakan dashboard web di **[tambakcare.my.id](https://www.tambakcare.my.id)** lewat browser apa saja.
</details>

---

## 🤝 Tertarik?

Kunjungi **[tambakcare.my.id](https://www.tambakcare.my.id)** lalu tekan **HUBUNGI KAMI**. Riwayat perubahan tiap versi ada di **[CHANGELOG](CHANGELOG.md)**.
