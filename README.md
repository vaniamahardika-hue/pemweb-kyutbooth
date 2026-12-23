# Pembuatan Web Photobooth "KyutBooth"

**Proyek Mata Kuliah Pemrograman Web**  
Program Studi Statistika, FMIPA Universitas Jenderal Soedirman  
**Dosen Pengampu:** Ir. Nur Alfi Ekowati, S.Kom., M.Sc.

**Demo:** https://kyutbooth.netlify.app/

---

## 1. Deskripsi Singkat Proyek

KyutBooth adalah aplikasi photobooth berbasis web yang berjalan langsung di peramban tanpa instalasi. Pengguna dapat mengambil foto dari kamera atau galeri, memilih tata letak dan bingkai, mengatur urutan foto, lalu mengunduh hasilnya dalam format PNG. Admin dapat menambah bingkai PNG transparan, dan posisi lubang foto dideteksi otomatis dengan algoritma *flood fill*. Proyek dikembangkan dengan model Waterfall.

## 2. Anggota Kelompok

| No. | Nama Lengkap | NIM |
|---|---|---|
| 1 | Khalisha Lidya Paramitha | K1D025010 |
| 2 | Galang Rizqi Utomo | K1D025015 |
| 3 | Vania Gustin Mahardika | K1D025043 |

## 3. Fitur

- Ambil foto dari kamera dengan hitung mundur 3 detik dan efek kilat
- Flip mirror dan ganti kamera depan/belakang
- Unggah foto dari galeri
- Tiga layout: **Strip** (3 foto), **Grid** (2x2), dan **Single Portrait**
- Frame warna bawaan: Classic Black, Clean White, dan Soft Pink
- Frame custom PNG transparan, dengan deteksi otomatis posisi lubang foto
- Atur urutan, hapus, dan reset foto
- Unduh hasil sebagai PNG
- Mode Admin (dengan PIN) untuk menambah dan menghapus frame

## 4. Teknologi

- HTML5, CSS3, JavaScript
- Canvas API dan MediaDevices `getUserMedia()`
- Supabase (penyimpanan frame), dengan IndexedDB untuk mode lokal
- Font Awesome, serta font Fredoka dan Inter

## 5. Struktur Repositori

```
pemweb-kyutbooth/
├── kyutbooth.html              # Kode HTML antarmuka dan logika aplikasi
├── style.css                   # Gaya ikon (Font Awesome)
├── Font.css                    # Deklarasi font Fredoka dan Inter
├── Laporan_Akhir.pdf           # Dokumen laporan akhir proyek
├── PPT_Kyutbooth.pptx          # Slide presentasi
├── Video_Presentasi.mp4        # Video presentasi
└── README.md                   # Dokumentasi proyek
```

Keterangan:

- **kyutbooth.html**: halaman utama aplikasi, berisi struktur antarmuka dan kode JavaScript.
- **style.css** dan **Font.css**: berkas gaya untuk ikon dan font.
- **Laporan_Akhir.pdf**: dokumen laporan akhir proyek.
- **PPT_Kyutbooth.pptx**: slide yang digunakan saat presentasi.
- **Video_Presentasi.mp4**: rekaman presentasi proyek.
- **README.md**: dokumentasi proyek.

## 6. Petunjuk Menjalankan

Cara termudah: buka https://kyutbooth.netlify.app/ dan izinkan akses kamera.

Untuk menjalankan di komputer sendiri:

1. Clone repositori:

   ```bash
   git clone https://github.com/vaniamahardika-hue/pemweb-kyutbooth.git
   cd pemweb-kyutbooth
   ```

2. Jalankan server lokal:

   ```bash
   python -m http.server 8000
   ```

3. Buka `http://localhost:8000/kyutbooth.html`, lalu izinkan akses kamera.

> Kamera hanya bisa diakses melalui `localhost` atau HTTPS.

## 7. Konfigurasi Supabase

Isi `SUPABASE_URL` dan `SUPABASE_ANON_KEY` di `kyutbooth.html`. Jika salah satunya kosong, aplikasi berjalan dalam **mode lokal** dan frame hanya tersimpan di browser tersebut.

Backend yang dibutuhkan:

| Nama | Jenis | Keterangan |
|---|---|---|
| `frames` | Tabel | Kolom `id`, `name`, `data`, `created_at` |
| `check_pin(p_pin)` | Fungsi RPC | Memeriksa PIN admin |
| `add_frame(p_pin, p_name, p_data)` | Fungsi RPC | Menambah frame dan mengembalikan `id` |
| `delete_frame(p_pin, p_id)` | Fungsi RPC | Menghapus frame |

## 8. Menambah Frame Custom

1. Klik **Login Admin** dan masukkan PIN.
2. Isi nama frame, lalu pilih gambar (maksimal 3 MB).
3. Klik **Tambah Frame**.

Gunakan PNG dengan area transparan sebagai tempat foto. Jika tidak ada area transparan, gambar dipakai sebagai latar belakang.
