# Tugas Besar Analisis Kompleksitas Algoritma (AKA)
**Fitur Urutkan Buku Berdasarkan Harga — Insertion Sort (Iteratif) vs Merge Sort (Rekursif)**

## Anggota Kelompok
| Nama | NIM | Kelas |
|---|---|---|
| Nathan Johanes Sibuea | 103022500011 | SE-49-04 |
| Alexander Nelson Jose | 103022500013 | SE-49-04 |

## Studi Kasus
Sebagai pustakawan digital, pengguna ingin mengurutkan daftar buku berdasarkan harga (`Price`) menggunakan dataset **Books Dataset** (`kaggle.com/datasets/elvinrustam/books-dataset`) agar dapat menemukan buku sesuai anggaran pembaca.

Aplikasi mengimplementasikan **Strategy Pattern** melalui satu kontrak bersama (`BookLibraryService`) sehingga kedua algoritma dapat ditukar tanpa mengubah kode pemanggil:
- **Insertion Sort (Iteratif)** — membandingkan dan menyisipkan elemen satu per satu ke posisi yang tepat secara *in-place*.
- **Merge Sort (Rekursif)** — pendekatan *divide and conquer* yang membagi daftar menjadi dua bagian secara rekursif lalu menggabungkannya kembali secara terurut.

## Screenshot Aplikasi

### 1. Tampilan Utama Aplikasi
![Tampilan Utama](screenshots/01-tampilan-utama.png)
Antarmuka utama yang menampilkan daftar buku dari Books Dataset, pilihan algoritma (iteratif/rekursif), dan pengaturan ukuran input (`n`).

### 2. Hasil Pengurutan — Insertion Sort (Iteratif)
![Hasil Iteratif](screenshots/02-hasil-iteratif.png)
Hasil pengurutan buku berdasarkan harga menggunakan Insertion Sort beserta waktu eksekusi dan jumlah perbandingan.

### 3. Hasil Pengurutan — Merge Sort (Rekursif)
![Hasil Rekursif](screenshots/03-hasil-rekursif.png)
Hasil pengurutan buku berdasarkan harga menggunakan Merge Sort beserta waktu eksekusi dan jumlah perbandingan.

### 4. Tabel Perbandingan Running Time
![Tabel Running Time](screenshots/04-tabel-running-time.png)
Tabel perbandingan waktu eksekusi untuk 6 ukuran data (`n = 100` s.d. `1000`) pada skenario hampir terurut (*best case*), acak (*average case*), dan terurut terbalik (*worst case*).

### 5. Grafik Perbandingan Running Time
![Grafik Running Time](screenshots/05-grafik-running-time.png)
Visualisasi grafik perbandingan *running time* vs ukuran input (`n`) antara Insertion Sort dan Merge Sort menggunakan HTML `<canvas>` murni.

## Analisis Perbandingan & Mini ADR
- **Best Case (Data Hampir Terurut):** Insertion Sort berjalan dalam $O(n)$ sehingga lebih unggul untuk pembaruan inkremental (penambahan buku baru pada katalog yang sudah terurut) karena bekerja *in-place* tanpa overhead rekursi atau alokasi memori tambahan.
- **Average & Worst Case (Data Acak / Terbalik):** Merge Sort konsisten di $O(n \log n)$ pada semua skenario, sedangkan Insertion Sort menurun menjadi $O(n^2)$. Untuk pengurutan ulang dataset besar dari nol, Merge Sort jauh lebih efisien.

## Cara Menjalankan Aplikasi
1. Extract file ZIP ini.
2. Buka file `index.html` langsung di browser (Chrome / Edge / Firefox) — tidak memerlukan library eksternal maupun koneksi internet.
3. (Opsional) Upload file `BooksDataset.csv` melalui tombol import CSV.
