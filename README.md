# Private Library

Website perpustakaan pribadi khusus buku karya **Muhammad Yudya Ananda Hasibuan**. Project ini menampilkan koleksi buku penulis dalam satu rak digital yang interaktif, lengkap dengan sampul asli tiap buku, sinopsis, detail bibliografis, dan PDF asli yang bisa dibaca langsung di dalam website atau diunduh.

## Untuk Apa Project Ini

Private Library dibuat sebagai arsip hidup karya buku Muhammad Yudya Ananda Hasibuan. Tujuannya:

- **Mengumpulkan semua buku dalam satu tempat.** Seri Manusia (Kata, Otak, Data, Jiwa, Waktu), esai reflektif, dan buku lain yang sudah selesai tampil dalam satu rak digital.
- **Memudahkan pembaca menemukan buku.** Ada pencarian judul, filter kategori, dan daftar buku lain di rak.
- **Menampilkan identitas visual tiap buku apa adanya.** Warna, sampul, dan nuansa tiap kartu mengikuti desain buku aslinya, bukan template seragam.
- **Membaca tanpa berpindah tempat.** PDF asli tiap buku tertanam dan dibuka di penampil PDF dalam website, bisa layar penuh, dibuka di tab baru, atau diunduh.
- **Menjadi portofolio penulis.** Halaman Tentang memperkenalkan penulis dan statistik koleksi: jumlah buku dan total halaman.

Saat ini koleksinya berisi **10 buku** dengan total **1.412 halaman**:

| Buku | Kategori | Halaman |
| --- | --- | --- |
| Kata (Seri Manusia 1) | Seri Manusia | 81 |
| Otak (Seri Manusia 2) | Seri Manusia | 76 |
| Data (Seri Manusia 3) | Seri Manusia | 191 |
| Jiwa (Seri Manusia 4) | Seri Manusia | 160 |
| Waktu (Seri Manusia 5) | Seri Manusia | 177 |
| Untuk Apa Kita Hidup Hari Ini? | Esai | 145 |
| Kepala Penuh, Hidup Kosong | Esai | 176 |
| Seni Berkuasa | Esai | 200 |
| Kata yang Mengendalikan (pilot) | Esai | 45 |
| Benang Merah | Esai | 161 |

## Teknologi yang Dipakai

Project ini adalah website statis satu halaman. Tidak ada framework, tidak ada proses build, dan tidak ada server backend.

### HTML5

Struktur halaman ditulis langsung di `index.html`: bagian hero, rak buku 3D, grid koleksi, modal detail buku, penampil PDF, bagian Tentang, dan footer. Semua konten buku dirender dari data JavaScript di file yang sama.

### CSS3

Seluruh tampilan diatur dengan CSS murni di dalam `index.html`:

- Tata letak responsif dengan CSS Grid dan Flexbox, nyaman dibuka di ponsel maupun desktop.
- Variabel CSS (custom properties) untuk tema warna tiap buku, sehingga kartu, modal, dan aksen mengikuti palet buku aslinya.
- Animasi dan transisi untuk hover kartu, modal, dan marquee judul buku.
- Tipografi editorial dengan font serif untuk judul dan sans-serif untuk isi.

### JavaScript (Vanilla)

Logika interaksinya ditulis dengan JavaScript murni tanpa library tambahan:

- Data koleksi buku (`WORKS`) dan data PDF (`PDFS`) sebagai objek JavaScript.
- Render grid rak buku, pencarian, dan filter kategori secara dinamis.
- Modal detail buku berisi sinopsis, status, versi, jumlah halaman, dan format.
- Penampil PDF: file PDF disimpan sebagai teks base64 di folder `assets/`, lalu saat tombol Baca ditekan, JavaScript mengambil file itu dengan `fetch`, mengubahnya menjadi Blob PDF, dan menampilkannya di iframe. Cara ini membuat PDF tetap bisa dibaca dan diunduh tanpa server.

### Three.js (WebGL)

Rak buku tiga dimensi di bagian atas halaman dibuat dengan **Three.js**. Buku-buku Seri Manusia tampil sebagai objek 3D dengan tekstur sampul asli yang bisa diputar dan dieksplorasi, memberi kesan arsip yang hidup, bukan sekadar daftar gambar.

### PDF Asli Tertanam

Setiap buku memakai file PDF versi terbaru yang sama dengan arsip penulis, bukan teks yang diketik ulang. PDF disimpan di folder `assets/` dalam format base64 (`.b64`) agar website tetap statis dan bisa dihosting di mana saja.

## Struktur Project

```text
my-library/
├── index.html          # Seluruh website: struktur, gaya, data buku, dan logika
├── README.md           # Dokumentasi project ini
└── assets/             # PDF asli tiap buku dalam format base64
    ├── kata.b64
    ├── otak.b64
    ├── data.b64
    ├── jiwa.b64
    ├── waktu.b64
    ├── hidup.b64
    ├── kepala.b64
    ├── seni.b64
    ├── kendali.b64
    └── benang.b64
```

## Cara Menjalankan

Karena website ini statis, cara menjalankannya sederhana:

1. Clone atau unduh repository ini.
2. Jalankan server statis sederhana dari folder project, misalnya:

   ```bash
   python3 -m http.server 8000
   ```

3. Buka `http://localhost:8000` di browser.

Server statis diperlukan agar JavaScript bisa mengambil file PDF dari folder `assets/` dengan `fetch`. Membuka `index.html` langsung dari file manager (protokol `file://`) bisa membuat fitur Baca PDF gagal dimuat di sebagian browser.

Website ini juga bisa dihosting di layanan hosting statis mana pun, misalnya GitHub Pages, Netlify, atau Vercel, tanpa konfigurasi tambahan.

## Fitur

- Rak buku 3D interaktif untuk Seri Manusia.
- Grid koleksi dengan sampul asli tiap buku.
- Pencarian buku berdasarkan judul.
- Filter kategori: Semua, Seri Manusia, dan Esai.
- Modal detail berisi sinopsis dan data buku.
- Baca PDF asli langsung di website, layar penuh, buka di tab baru, dan unduh.
- Statistik koleksi dan halaman Tentang penulis.
- Desain responsif untuk ponsel dan desktop.

## Penulis

**Muhammad Yudya Ananda Hasibuan** — penulis buku kajian populer dan seri buku gabungan cerita-kajian berbahasa Indonesia.
