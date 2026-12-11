# 📨 Sistem Agenda Surat Digital — SD Negeri Cancung 1 Bubulan

Aplikasi **Progressive Web App (PWA)** dan **Android (.apk)** untuk pengelolaan, pencatatan, pengarsipan, serta pelaporan agenda surat masuk dan surat keluar secara digital di lingkungan **SD Negeri Cancung 1 Bubulan**, Kabupaten Bojonegoro.

---

## ✨ Fitur Utama

* **Autentikasi Terintegrasi (Google & belajar.id)**
  Login aman menggunakan akun Google atau akun **belajar.id** yang telah terdaftar pada Database PTK sekolah.
* **Dashboard Ringkasan Real-Time**
  Menampilkan statistik jumlah **Total Surat**, **Surat Masuk**, dan **Surat Keluar** secara langsung.
* **Manajemen Agenda Surat (CRUD)**
  * Tambah data surat masuk maupun surat keluar beserta nomor surat, tanggal, perihal, instansi asal/tujuan, keterangan, dan lampiran file.
  * Lihat file lampiran surat secara langsung, ubah (Edit), atau hapus data surat.
* **Pencarian & Filter Cepat**
  Cari arsip berdasarkan nomor surat, perihal, atau nama instansi, serta filter berdasarkan jenis surat (*Surat Masuk* / *Surat Keluar*).
* **Rekap & Laporan Resmi Otomatis (Format A4)**
  * Cetak atau simpan laporan bulanan/tahunan dalam format **PDF (A4)** lengkap dengan kop surat resmi sekolah dan kolom tanda tangan Kepala Sekolah.
  * Ekspor rekap data agenda surat ke format **Microsoft Excel (`.xlsx`)**.
* **Dukungan Multi-Platform (PWA & Android APK)**
  Dapat diakses melalui browser sebagai PWA (mendukung instalasi ke layar utama & *service worker*) maupun diinstal langsung di perangkat Android melalui file `Agenda Surat C1.apk`.

---

## 📂 Struktur Repositori

```text
├── Agenda Surat C1.apk     # File instalasi aplikasi Android
├── index.html              # Halaman utama & antarmuka aplikasi
├── manifest.json           # Konfigurasi Progressive Web App (PWA)
├── sw.js                   # Service Worker untuk caching & dukungan PWA
├── icon.png                # Ikon utama aplikasi
├── icon_maskable.png       # Ikon adaptif (maskable) untuk Android/PWA
├── logo-bojonegoro.png     # Logo Pemerintah Kabupaten Bojonegoro
└── logo-sekolah.png        # Logo SD Negeri Cancung 1 Bubulan
