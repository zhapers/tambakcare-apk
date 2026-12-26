# Changelog

Semua perubahan aplikasi Android TambakCare. Unduh APK terbaru di halaman [Releases](https://github.com/zhapers/tambakcare-apk/releases/latest).

## v0.2.36 (2026-12-26)

- Dukungan role ROOT sebagai Superadmin utama, termasuk klaim baru dan transisi dari SUPERADMIN tier high lama.
- SUPERADMIN tanpa tier atau dengan tier low tetap memakai hak Superadmin biasa.
- Kolom Token bot dan Webhook URL tidak lagi menerima autofill dari password manager.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.
## v0.2.35 (2026-12-01)

- Akun yang belum aktif bisa membuka "Lihat preview aplikasi" untuk mencoba Beranda, Riwayat, dan Perawatan dengan data contoh.
- Beli voucher dari dalam aplikasi: pilih paket, transfer sesuai instruksi, lalu tunggu persetujuan admin.
- "Pesanan saya" menampilkan status pesanan. Setelah disetujui, kode voucher langsung bisa ditukar.
- Form Daftar menolak alamat email @tambakcare.com.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.
## v0.2.34 (2026-11-30)

- Email verifikasi dan reset password kini dikirim dari TambakCare (noreply@tambakcare.my.id) dengan tampilan baru berbahasa Indonesia.
- Kalau terlalu sering meminta email, muncul pesan untuk mencoba lagi nanti.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.33 (2026-11-30)

- Riwayat: ringkasan per sensor (rata-rata, terendah, tertinggi, berapa kali di luar batas).
- Riwayat: filter sensor dan pilihan Hanya di luar batas.
- Perawatan: ringkasan Terlambat, Hari ini, Minggu ini, dan Selesai minggu ini.
- Perawatan: filter Semua, Terlambat, Hari ini, Selesai. Tugas terlambat tampil paling atas.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.32 (2026-11-30)

- Halaman login baru dengan pilihan Masuk | Daftar.
- Daftar akun langsung dari aplikasi: verifikasi email, lalu tukar kode sewa untuk aktivasi.
- Tambah Lupa password? untuk kirim email reset.
- Menu bawah menyesuaikan peran: Pekerja, Petambak (ada tab Tambak), dan Superadmin (Member, Voucher, Alat, Akun).
- Superadmin bisa Intip dashboard Petambak, lalu Kembali lewat banner atau tombol back.
- Label peran diperbaiki: Pekerja, Petambak, Superadmin.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.31 (2026-11-30)

- Tab Superadmin didesain ulang jadi tiga bagian: Member, Voucher, dan Alat.
- Member: kartu tiap Admin, yang bermasalah di atas, dengan tombol Intip dashboard dan Atur batas sensor.
- Voucher: buat voucher langsung, filter status, dan salin kode.
- Alat: jumlah alat tersedia, disewa, nonaktif, dan terkunci, dengan daftar yang bisa difilter.
- Menu lain (Kelola pengguna, Jadwal perawatan, Telegram & backup, Akun alat) dipindah ke bagian Lainnya.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.30 (2026-11-30)

- Login tidak lagi tertahan di "Memproses..." tanpa akhir. Kalau server tidak merespons dalam 20 detik, muncul pesan yang jelas dan bisa dicoba lagi. Percobaan ini tidak dihitung sebagai password salah.
- Layar loading yang lebih dari 15 detik kini menampilkan tombol Coba lagi dan Keluar.

Kalau login sering tertahan, coba perbarui Layanan Google Play di HP, lalu ganti jaringan.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.29 (2026-11-29)

- Perbaikan aplikasi yang kadang tertahan di layar loading saat dibuka. Kalau pemeriksaan akun ke server lebih dari 10 detik, aplikasi lanjut memakai data akun yang tersimpan di HP, atau meminta login ulang dengan pesan yang jelas.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.28 (2026-11-12)

- Akun bisa dihapus sendiri dari Pengaturan. Ketik HAPUS untuk konfirmasi. Kalau sudah lama login, aplikasi minta password lagi.
- Di bagian Tentang aplikasi ada Kebijakan Privasi, Syarat & Ketentuan, dan Lisensi.
- Sebelum minta izin notifikasi, aplikasi menjelaskan dulu gunanya.
- Pesan yang lebih jelas saat batas suhu, pH, salinitas, atau pengaturan Telegram tidak valid.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.27 (2026-11-11)

- Aturan otomatis satu sakelar tidak lagi bisa ikut terhapus. Ikon jam baru bisa ditekan setelah aturan selesai dimuat.
- Kalau masa sewa habis, tombol dan aturan otomatis dikunci dengan keterangan "Masa sewa habis". Data dan riwayat tetap bisa dilihat.
- Angka pada aturan Kondisi dibatasi antara -50 dan 1000. Ada keterangan baru kalau alat dinonaktifkan saat aturan otomatis aktif.
- Password akun baru dan password pengganti minimal 8 karakter.
- Email peringatan sekarang dikirim dari server. Notifikasi di HP tetap muncul seperti biasa.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.26 (2026-11-09)

- Sakelar bisa diatur otomatis. Ketuk ikon jam di samping sakelar, lalu pilih:
  - Jadwal: menyala di antara jam Nyala dan jam Mati (WITA), boleh lewat tengah malam.
  - Kondisi: menyala saat suhu, pH, atau salinitas lebih dari atau kurang dari angka tertentu, lalu mati saat kembali normal.
- Aturan dijalankan oleh alat, jadi tetap jalan walau aplikasi ditutup. Alat perlu firmware terbaru.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.25 (2026-11-09)

- Isi Metode pencegahan diperbarui mengikuti rujukan budidaya tambak yang terpercaya. Langkah yang tidak ada dasarnya dihapus.
- Ada peringatan penting baru: pakai kapur pertanian (bukan kapur tohor), selisih suhu air baru maksimal 3°C, pH naik di sore hari itu wajar, dan jangan pakai air sumur untuk mengencerkan.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.24 (2026-11-09)

- Tombol Excel di Cadangan data tidak terpotong lagi.
- Card Metode pencegahan lebih ringkas dan mudah dipahami: pilih masalahnya (misalnya Suhu tinggi atau pH rendah), lihat alasan singkat dan 2 langkah utama, langkah lain bisa dibuka lewat "Lihat langkah lain".
- Batas yang tertulis di card kini sesuai dengan batas yang kamu atur di aplikasi.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.23 (2026-11-09)

- Tombol WhatsApp di Cadangan data dihapus kembali. Tampilan sama seperti v0.2.21.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.22 (2026-11-09)

- Rekapan data kini bisa dibagikan ke WhatsApp: buka Pengaturan > Cadangan data, pilih rentang, tekan WhatsApp, lalu pilih kontak atau grup. File CSV terkirim bersama pesan singkat.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.21 (2026-11-09)

- Aplikasi tidak lagi sering melempar kembali ke Beranda saat kamu sedang di menu lain, misalnya setelah kembali dari aplikasi lain atau menyalakan layar.
- Filter Riwayat kini berada dalam satu card agar lebih jelas terlihat.
- Label jam di Grafik gabungan tidak lagi mepet ke tepi, dan jaraknya kini rata.
- Card Anomali lebih ringkas: tombol CSV, Excel, dan TXT kini satu baris.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.20 (2026-11-09)

- Info alat di atas Beranda kini tampil dalam satu card ringkas yang lebih menarik: nama alat dan status tersambung jadi satu, dengan warna hijau saat tersambung dan abu-abu saat terputus.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.19 (2026-11-09)

- Beranda lebih fokus ke kondisi air: card alat di atas kini berupa strip tipis berisi nama alat dan status tersambung.
- Card air berganti nama menjadi "Kondisi Air Saat Ini" dan menampilkan waktu cek terakhir. Kalau data terakhir bukan dari hari ini, tanggalnya ikut tampil.
- Riwayat lebih ringkas: filter Alat, Parameter, dan Status kini satu baris, sehingga grafik gabungan terlihat utuh.
- Card Anomali lebih ringkas dan mudah dibaca.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.18 (2026-11-09)

- Laporan dan peringatan lewat Email kini terkirim lagi. Sebelumnya email dari aplikasi bisa gagal karena alamat penerima tidak terbaca.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.17 (2026-11-09)

- Aplikasi lebih ringan dan lancar di detik-detik awal setelah dibuka. Pekerjaan yang tidak mendesak, seperti cek update dan setup notifikasi, kini ditunda sebentar.
- Garis biru di header dan menu bawah lebih hemat baterai dan tidak bikin HP berat.
- Beranda tidak lagi menggambar ulang seluruh layar setiap ada data sensor baru.
- Riwayat dimuat lebih cepat dan diperbarui otomatis tiap 1 menit. Tarik ke bawah untuk memuat ulang.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.16 (2026-11-09)

- Notifikasi peringatan air kini tetap masuk walau aplikasi ditutup. Judulnya langsung menunjukkan status: 🔴 Kritis, 🟡 Waspada, 📴 Offline, atau ✅ Normal, beserta nama alat. Satu akun di beberapa HP juga semua dapat.
- Kartu Saluran notifikasi lebih rapi: cukup ketuk Telegram, Email, atau Discord untuk membuka halamannya sendiri, lengkap dengan tombol Simpan dan Kirim tes. Token, ID obrolan, email, dan webhook tidak lagi terlihat di kartu.
- Isi pesan notifikasi dan backup ke Telegram, Discord, dan Email kini lebih singkat, rapi, dan mudah dibaca.

Kalau notifikasi telat masuk, izinkan TambakCare berjalan tanpa batasan baterai di pengaturan HP. Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.15 (2026-11-09)

- Tombol sakelar bisa dikustomisasi: tombol "Ubah nama tombol" kini bernama "Kustomisasi", dan selain nama kamu bisa memilih ikon untuk tiap sakelar (Daya, Lampu, Kincir air, Pompa air, Aliran air, Pemanas, Blower, Colokan).
- Header kini berwarna putih dengan tulisan TAMBAKCARE yang sama seperti di web. Lonceng dan avatar berwarna biru.
- Header dan menu bawah punya garis tepi biru dengan cahaya yang bergerak pelan. Garisnya diam bila animasi dimatikan di pengaturan HP.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.14 (2026-11-09)

- Akun Admin kini bisa menyalakan dan mematikan Sakelar 1 dan Sakelar 2 di kartu Kontrol alat. Tulisan "Kontrol tombol hanya untuk pemilik tambak" tidak muncul lagi untuk Admin.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.13 (2026-11-09)

- Kartu Kontrol alat kini tampil tepat di bawah panel Kondisi air tambak, jadi tombol Sakelar 1 dan Sakelar 2 lebih cepat dijangkau tanpa scroll jauh.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.12 (2026-11-09)

- Kotak Suhu di panel Kondisi air tambak tidak mengecil sendiri lagi. Ketiga kotak (Suhu, pH, Salinitas) kini sama tinggi dan angkanya sama besar. Suhu di kotak tampil satu angka desimal.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.11 (2026-11-09)

- Aplikasi sekarang terhubung ke alamat web baru `www.tambakcare.my.id`, termasuk link situs web di Tentang aplikasi.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.10 (2026-11-09)

- Akun Admin kini punya tab Admin sendiri di menu bawah, berisi Batas aman sensor, Telegram & backup, Kelola jadwal perawatan, dan Kelola pengguna. Menu bawah bisa digeser ke samping.
- Aplikasi tidak lagi langsung menawarkan update saat dibuka. Kalau ada versi baru, muncul pemberitahuan kecil berisi ringkasan isi update.
- Tentang aplikasi punya tombol Cek update. Tombol Update sekarang hanya muncul kalau ada versi baru.
- Setelah update, catatan perubahan lengkap tampil sekali saat aplikasi pertama kali dibuka.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.9 (2026-11-08)

- Menu bawah Superadmin tidak sumpek lagi: kalau tab tidak muat, menu bisa digeser ke samping. Tab yang aktif otomatis terlihat, dan ada bayangan tipis di tepi sebagai tanda masih ada menu lain.
- File installer update otomatis dihapus saat aplikasi versi baru dibuka, jadi tidak memakan memori HP.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.8 (2026-11-08)

- Mode Superadmin: tab baru Superadmin berisi pilihan pemilik tambak, pemantauan semua Admin (alat online, status, peringatan 24 jam, perawatan, masa sewa) dengan tombol Buka dashboard, dan semua menu admin.
- Tanda Superadmin di header dan keterangan "Masuk sebagai Superadmin" di Beranda.
- Kontrol alat kini selalu 2 tombol. Yang bisa diubah hanya namanya, maksimal 14 karakter supaya tidak terpotong.
- Menu bawah kini melayang, konten terlihat bergulir di belakangnya.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.7 (2026-11-08)

- Menu Akun alat sekarang khusus Superadmin, sama seperti web. Admin cukup menukar kode voucher, lalu alatnya muncul sendiri.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.6 (2026-11-08)

- Menu Admin baru: Kelola pengguna (buat, aktifkan/nonaktifkan, hapus; Superadmin juga bisa ubah peran, ganti password, prioritas, dan pindah pemilik).
- Akun alat: buat dan hapus login alat. Ganti password akun alat khusus Superadmin.
- Voucher (Superadmin): buat kode sewa baru atau perpanjang, salin kode, dan batalkan voucher.
- Kelola alat: tombol Lepas perangkat untuk alat yang sewanya sudah terkunci.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.5 (2026-11-08)

- Batas aman sensor kini bisa diatur per alat. Pilih "Semua alat (default)" atau satu alat, lalu pakai tombol "Pakai batas default" untuk kembali ke batas bersama.
- Jam tampil anomali punya form sendiri dan berlaku untuk semua alat.
- Status, peringatan, dan backup memakai batas alat yang bersangkutan.
- Nama tombol relay kini tersimpan per alat.
- Keterangan cakupan di saluran notifikasi, rekap Telegram, dan jadwal perawatan diperjelas.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.4 (2026-11-08)

- Teks kecil di label status dan kartu berwarna kini lebih mudah dibaca.
- Saat alat terputus, panel sensor menulis jelas "Alat terputus". Jam data terakhir tetap ada di kartu alat.
- Nama alat yang panjang dipotong rapi dengan tanda titik tiga.
- Ikon pemberitahuan di halaman masuk diperbaiki.
- Jalur data lama sebelum pembaruan multi pemilik dihapus. Akun yang belum terhubung ke tambak kini mendapat pesan jelas.

Update dari dalam aplikasi atau pasang langsung di atas versi lama, tidak perlu uninstall.

## v0.2.3 (2026-11-08)

- Menu Admin baru di tab Akun, hanya untuk admin dan superadmin:
  - Batas aman sensor (Suhu, pH, Salinitas) beserta riwayat perubahannya.
  - Pengaturan Telegram dan kirim backup data sekarang ke Discord, Telegram, atau Email.
  - Kelola jadwal perawatan: tambah, ubah, hapus.
  - Kelola alat (superadmin): aktifkan atau nonaktifkan alat.
- Jadwal perawatan bisa ditujukan ke pekerja tertentu (diatur dari web). Pekerja hanya melihat jadwal umum dan jadwal untuk dirinya, ditandai "Untuk: kamu".

Update dari dalam aplikasi (v0.2.2) atau pasang langsung di atas versi lama, tidak perlu uninstall.
## v0.2.2 (2026-11-08)

- Update aplikasi kini diunduh langsung di dalam aplikasi, tanpa membuka browser. Tinggal tekan Install di akhir.
- File update dicek dulu sebelum dipasang, harus sama persis dengan rilis resmi.
- Semua ikon diganti ke Bootstrap Icons, selaras dengan web.

Update langsung di atas v0.2.1, tidak perlu uninstall. Mulai versi ini, update berikutnya bisa dari dalam aplikasi.
## v0.2.1 (2026-11-08)

- Panel Kondisi air tambak di Beranda kini ringkas: Suhu, pH, dan Salinitas berdampingan dalam satu kartu berwarna.
- Tiap parameter punya warna sendiri, juga di grafik Riwayat.
- Data lama tetap berwarna, ditandai jam terakhir di bagian atas panel.
- Satu kartu sorotan berwarna di Riwayat, Perawatan, dan Akun.
- Navbar baru: tab aktif ditandai garis kecil di atas ikon.

Update langsung di atas v0.2.0, tidak perlu uninstall.
## v0.2.0 (2026-11-08)

Tampilan baru di seluruh aplikasi.

- Desain baru: header lebih ringkas, kartu lebih rapi, warna dan ikon seragam.
- Geser layar ke kiri atau kanan untuk pindah tab. Navbar ikut bergerak mengikuti jari.
- Perpindahan tab, buka tutup layar, dan lembar bawah lebih halus.
- Panel Suhu, pH, dan Salinitas baru: angka besar, bar batas aman, dan status Normal, Waspada, atau Kritis.
- Tanda jelas saat data sudah lama atau alat terputus.
- Filter Riwayat dan Kotak masuk lebih ringkas.
- Halaman masuk baru dan splash screen yang tidak terpotong.
- Bagian Tentang aplikasi di tab Akun: pengembang, versi, dan tautan situs TambakCare.
- Alat berstatus Prioritas mendapat masa tenggang 7 hari setelah langganan habis.
- Perbaikan stabilitas dan keamanan.

Update langsung di atas v0.1.3, tidak perlu uninstall.

## v0.1.3 (2026-11-07)

- Tombol Tukar kode voucher kini selalu ada di halaman Settings, bagian Akun (khusus Admin).
- Kode sewa baru bisa ditukar walau akun belum punya alat.
- Perbaikan tulisan satuan suhu (sebelumnya tampil Â°C).

## v0.1.2 (2026-11-07)

- Dukungan multi pemilik tambak: daftar alat, batas parameter, dan jadwal perawatan kini mengikuti tambak masing masing.
- Aplikasi otomatis memilih alat milik akun sendiri.
- Aplikasi tetap aman saat alat dicabut atau akun belum punya alat.
- Peringatan anomali tidak dikirim berulang.
- Perbaikan stabilitas dan keamanan.

## v0.1.1 (2026-11-07)

- Ikon baru (Atlas), sama dengan versi web.
- Cek update otomatis saat aplikasi dibuka.
- APK kini ditandatangani kunci rilis resmi. Pengguna v0.1.0 perlu uninstall dulu sebelum memasang versi ini.

## v0.1.0 (2026-11-07)

- Rilis pertama aplikasi Android TambakCare.
