# Tugas Pemrograman Berbasis Web — Pertemuan Minggu 12 (Materi Pertemuan 11: CRUD Data PHP)

## Identitas Mahasiswa

| Keterangan | Detail |
| --- | --- |
| **Nama** | Muhammad Handy Sebastian |
| **NIM** | A11.2025.16290 |
| **Kelas** | A11.43UG1 |
| **Mata Kuliah** | PEMROGRAMAN BERBASIS WEB |
| **Pertemuan** | Minggu 12 — Materi Pertemuan 11: Read, Create, Update, dan Delete Data (PHP) |

## Deskripsi Projek

Projek ini merupakan pengembangan lanjutan dari website **My Daily Journal** (`Tugas-Minggu-11-16290` → `Tugas-Minggu-12-16290`) yang dijalankan pada local server **Laragon** (`C:\laragon\www\Tugas-Minggu-12-16290`) dengan mengimplementasikan operasi **CRUD (Create, Read, Update, Delete)** penuh terhadap tabel `article` pada database MySQL `webdailyjournal`, lengkap dengan halaman panel admin berbasis Bootstrap yang menyesuaikan tema biru proyek.

## Penugasan

### Bagian 1 — Read Data (PHP)
1. **Persiapan Proyek & Database (`webdailyjournal`)**
   - Menduplikasi proyek ke `C:\laragon\www\Tugas-Minggu-12-16290` (tanpa `.git`) dan menyesuaikan koneksi `mysqli` pada `koneksi.php` dengan konfigurasi Laragon (`localhost`, user `root`, password kosong).
   - Melengkapi tabel `article` (`id` `INT(11)` `PRIMARY KEY` `AUTO_INCREMENT`, `judul`, `isi`, `gambar`, `tanggal`, `username`) beserta 5 data artikel awal yang gambarnya sesuai dengan isi folder `img/`.
2. **Menampilkan Artikel Dinamis di Halaman Utama (`index.php`)**
   - Mengubah `index.html` menjadi `index.php` dan menghapus `index.html`.
   - Menyertakan `koneksi.php` di bagian atas file dan mengganti daftar card artikel statis dengan perulangan `while` dari query `SELECT * FROM article ORDER BY tanggal DESC`.
3. **Halaman Induk Admin (`admin.php`)**
   - Membangun tata letak admin menggunakan Bootstrap (navbar, section content fleksibel dengan `min-vh-100 d-flex flex-column` dan `flex-grow-1`, serta footer) yang disesuaikan dengan tema biru batik proyek.
   - Menerapkan navigasi dinamis menggunakan parameter `$_GET['page']` (`dashboard` sebagai default dan `article`) yang memanggil file konten terkait dengan `include($page . ".php")`.
   - Menyertakan `koneksi.php` setelah `session_start()`.
4. **Halaman Dashboard (`dashboard.php`)**
   - Menghitung jumlah data artikel dari tabel `article` menggunakan `$hasil1->num_rows` dan menampilkannya pada card **Article** beserta card **Gallery** (sementara bernilai `0`).
5. **Halaman Read Data Article Admin (`article.php`)**
   - Menampilkan seluruh data artikel dalam tabel responsif (`No`, `Judul` beserta waktu & penulis, `Isi`, pratinjau `Gambar` dengan pengecekan `file_exists`, serta kolom `Aksi`).

### Bagian 2 — Create, Update, and Delete Data (PHP)
1. **Validasi & Unggah Gambar (`upload_foto.php`)**
   - Membuat fungsi `upload_foto($File)` untuk memvalidasi ukuran file (maksimal 500 KB) dan format file (`jpg`, `jpeg`, `png`, `gif`), lalu memindahkan file ke folder `img/` dengan nama unik berbasis timestamp (`YmdHis`).
2. **Tambah Data Artikel (Create — `article.php`)**
   - Menambahkan tombol **Tambah Article** dan modal `#modalTambah` berisi form `multipart/form-data` (`judul`, `isi`, `gambar`).
   - Memproses penyimpanan data baru ke tabel `article` menggunakan *prepared statement* `INSERT INTO article`.
3. **Ubah Data Artikel (Update — `article.php`)**
   - Menambahkan tombol edit dan modal `#modalEdit<id>` per baris artikel yang memuat data lama (`id`, `judul`, `isi`, dan `gambar_lama`).
   - Memproses pembaruan data menggunakan *prepared statement* `UPDATE article`, mempertahankan gambar lama apabila tidak ada gambar baru, atau menghapus file gambar lama (`unlink`) saat diganti.
4. **Hapus Data Artikel (Delete — `article.php`)**
   - Menambahkan tombol hapus dan modal konfirmasi `#modalHapus<id>` per baris artikel.
   - Memproses penghapusan file gambar dari folder `img/` (jika ada) serta menghapus baris data dari database menggunakan *prepared statement* `DELETE FROM article WHERE id = ?`.
