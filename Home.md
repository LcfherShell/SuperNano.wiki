# SuperNano

**SuperNano** adalah editor teks berbasis konsol yang dirancang untuk mempermudah pengelolaan file dan direktori secara langsung dari command line. Dengan menggunakan `win-curses`, aplikasi ini menawarkan antarmuka pengguna yang interaktif dan fungsional di lingkungan berbasis teks. Di bawah ini, Anda akan menemukan dokumentasi lengkap mengenai fitur, pengaturan, dan panduan penggunaan SuperNano.

## Daftar Isi

1. [Fitur Utama](#fitur-utama)
2. [Instalasi](#instalasi)
3. [Panduan Penggunaan](#panduan-penggunaan)
   - [Antarmuka Pengguna](#antarmuka-pengguna)
   - [Perintah dan Pintasan](#perintah-dan-pintasan)
4. [Kustomisasi](#kustomisasi)
5. [Pengembangan dan Kontribusi](#pengembangan-dan-kontribusi)
6. [Troubleshooting](#troubleshooting)
7. [Lisensi](#lisensi)

## Fitur Utama

- **Antarmuka Pengguna Interaktif**: Menggunakan `win-curses` untuk menyediakan antarmuka berbasis teks yang responsif dan mudah digunakan.
- **Manajemen File**: Mengelola file dan direktori dengan kemampuan untuk membuka, menyimpan, dan menghapus file.
- **Undo/Redo**: Menyediakan fitur undo dan redo untuk mengelola perubahan teks.
- **Pencarian File**: Mencari file dan direktori di dalam folder yang dipilih.
- **Kustomisasi**: Mendukung pengaturan tampilan dan fungsi sesuai kebutuhan pengguna.

## Instalasi

### Prasyarat

- Python 3.6 atau lebih baru
- Pip versi terbaru

### Langkah Instalasi

1. **Clone Repository**

   ```bash
   git clone https://github.com/LcfherShell/SuperNano.git
   cd supernano
   ```

2. **Install Dependensi**

   ```bash
   pip install -r requirements.txt
   ```

3. **Jalankan Aplikasi**

   ```bash
   python supernano.py <path-to-directory-or-file>
   ```

## Panduan Penggunaan

### Antarmuka Pengguna

Aplikasi ini memiliki beberapa elemen utama:

- **File Menu**: Menampilkan daftar file dan direktori di lokasi saat ini.
- **Search Box**: Mengizinkan pengguna untuk mencari file berdasarkan nama.
- **Text Block**: Area utama untuk menampilkan dan mengedit isi file.
- **Current Directory Box**: Menampilkan direktori saat ini.
- **Footer**: Menyediakan informasi tentang pintasan keyboard yang tersedia.

### Perintah dan Pintasan

- **Ctrl + S**: Simpan file yang sedang dibuka.
- **Ctrl + D**: Hapus file yang sedang dipilih.
- **Ctrl + Z**: Undo perubahan terakhir.
- **Enter**: Pilih file atau direktori dari menu.
- **Backspace**: Kembali ke direktori sebelumnya.

## Kustomisasi

Anda dapat mengkustomisasi SuperNano dengan mengedit berkas `config.py` yang terletak di direktori proyek. Beberapa pengaturan yang dapat diubah termasuk:

- **Tampilan Konsol**: Mengubah judul dan warna jendela konsol.
- **Pengaturan Pintasan Keyboard**: Menambahkan atau mengubah pintasan keyboard yang tersedia.

## Pengembangan dan Kontribusi

Jika Anda tertarik untuk berkontribusi pada pengembangan SuperNano, silakan ikuti langkah-langkah berikut:

1. **Fork Repository**: Buat salinan repositori untuk pengembangan pribadi Anda.
2. **Buat Branch Baru**: Buat branch baru untuk fitur atau perbaikan yang Anda usulkan.
3. **Lakukan Perubahan**: Implementasikan fitur atau perbaikan yang diinginkan.
4. **Push dan Pull Request**: Kirim pull request untuk review.

## Troubleshooting

Jika Anda mengalami masalah dengan SuperNano, pertimbangkan langkah-langkah berikut:

- **Periksa Log**: Cek file log untuk melihat jika ada kesalahan yang terdeteksi.
- **Cek Koneksi dan Path**: Pastikan path yang digunakan valid dan dapat diakses.
- **Lihat Dokumentasi**: Kunjungi halaman wiki untuk panduan dan solusi masalah umum.

<video width="320" height="240" controls>
  <source src="https://github.com/LcfherShell/SuperNano/blob/main/demo/ccccc.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>
## Lisensi

SuperNano dilisensikan di bawah [MIT License](LICENSE). Lihat berkas LICENSE untuk detail lebih lanjut.

---