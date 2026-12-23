# Pembuatan Web Photobooth Interaktif "Kyutbooth"

## 1. Deskripsi Singkat Proyek

Proyek ini membangun sebuah aplikasi web *photobooth* digital bernama **Kyutbooth** yang dapat dijalankan langsung melalui peramban (*browser*) tanpa memerlukan instalasi tambahan. Tujuannya adalah menyediakan media dokumentasi foto yang praktis, interaktif, dan bebas biaya sewa perangkat keras. Aplikasi ini dikembangkan menggunakan teknologi web standar (HTML5, CSS3, dan JavaScript tanpa *framework*) dengan fitur akses kamera langsung (*Media Capture and Streams API*), pengolahan gambar pada *HTML5 Canvas*, pilihan tata letak (*strip*, *grid*, dan *single portrait*), serta deteksi lubang foto otomatis pada bingkai kustom (*custom frame*) menggunakan algoritma *flood fill*.

Tautan Aplikasi Langsung: [https://netlify.app](https://netlify.app)

## 2. Anggota Kelompok

1. Khalisha Lidya Paramitha — K1D025010
2. Galang Rizqi Utomo — K1D025015
3. Vania Gustin Mahardika — K1D025043

## 3. Struktur Repository

```text
├── css/
├── html/
├── laporan/
├── ppt/
├── presentasi/
└── README.md
```

Keterangan:
* **css/**: Folder yang berisi berkas pengaturan gaya, warna tema, animasi, dan tata letak responsif aplikasi.
* **html/**: Folder yang berisi kode sumber utama halaman web dan logika JavaScript aplikasi.
* **laporan/**: Folder yang berisi dokumen laporan akhir perancangan, implementasi, dan pengujian proyek.
* **ppt/**: Folder yang berisi salindia (*slide*) bahan presentasi proyek.
* **presentasi/**: Folder yang berisi berkas pendukung dokumentasi presentasi kelompok.
* **README.md**: Dokumentasi utama repositori proyek.

## 4. Petunjuk Menjalankan Aplikasi

Aplikasi dapat dijalankan langsung secara daring maupun secara lokal melalui langkah-langkah berikut:

### A. Akses Secara Daring (Online)
1. Buka peramban modern seperti Google Chrome, Mozilla Firefox, atau Microsoft Edge.
2. Kunjungi alamat [https://netlify.app](https://netlify.app).
3. Berikan izin akses kamera saat diminta oleh peramban, atau gunakan tombol **Upload** untuk memakai foto dari galeri.

### B. Menjalankan Secara Lokal (Localhost)
1. Buka halaman repositori GitHub ini dan unduh seluruh berkas proyek (atau lakukan *clone* repositori).
2. Buka folder proyek menggunakan aplikasi *code editor* seperti Visual Studio Code.
3. Jalankan berkas utama di dalam folder `html/` menggunakan server lokal seperti ekstensi **Live Server** agar berjalan pada protokol `http://localhost` (wajib untuk izin akses kamera).
4. Pilih tata letak (*Strip*, *Grid*, atau *Single Portrait*) dan desain bingkai yang diinginkan, ambil foto, lalu klik **Download Hasil (PNG)** untuk menyimpan hasilnya.
