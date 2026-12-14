# Sistem Agenda Surat Digital — SD Negeri Cancung I Bubulan

Aplikasi web dan Android berbasis **Google Workspace** untuk mengelola pencatatan buku agenda surat masuk dan surat keluar secara digital, cepat, dan terdokumentasi di **SD Negeri Cancung I Bubulan**, Kecamatan Bubulan, Kabupaten Bojonegoro.

🌐 **Alamat Web Resmi:** [https://surat.sdncancung1.sch.id](https://surat.sdncancung1.sch.id)

---

## Fitur Utama

* **Autentikasi Akun Google & belajar.id:** Akses masuk dibatasi hanya untuk Kepala Sekolah, Guru, dan Operator yang terdaftar pada `Database_PTK`.
* **Pencatatan Surat Masuk & Keluar:** Kelola nomor surat, tanggal, kategori, perihal, asal/tujuan instansi, dan keterangan secara real-time.
* **Scan Kamera & Unggah Lampiran:** Ambil foto surat langsung menggunakan kamera ponsel atau unggah dokumen PDF/gambar yang otomatis tersimpan rapi di Google Drive.
* **Geotagging GPS Otomatis:** Mencatat koordinat dan nama lokasi penginputan surat secara otomatis (dilengkapi proteksi anti-*Mock Location* pada versi Android).
* **Cetak Laporan Resmi A4 & Ekspor Excel:** Unduh rekap bulanan maupun tahunan dalam format **Excel (`.xlsx`)** atau cetak langsung ke **PDF ukuran A4** lengkap dengan kop surat dan tanda tangan Kepala Sekolah.
* **Arsitektur Template Dinamis:** Profil sekolah, kop surat, dan penandatangan diatur langsung dari tab `Profil_Sekolah` di Google Spreadsheet.

---

## Teknologi yang Digunakan

* **Frontend:** HTML5, Tailwind CSS, Vanilla JavaScript
* **Backend & Database:** Google Apps Script, Google Spreadsheet, Google Drive API
* **Autentikasi:** Google Identity Services (OAuth 2.0)
* **Hosting & Domain:** GitHub Pages + Custom Domain (`surat.sdncancung1.sch.id`)
* **Mobile App (Android):** Capacitor + Native Google Sign-In

---

## Pengelola

**SD Negeri Cancung I Bubulan**  
Alamat: Dukuh Rejo, Desa Cancung, Kec. Bubulan, Kab. Bojonegoro, Jawa Timur 62172  
Website: [https://sdncancung1.sch.id](https://sdncancung1.sch.id)
