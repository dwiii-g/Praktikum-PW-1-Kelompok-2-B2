# Little Steps

Little Steps adalah website pendamping kesehatan mental untuk mahasiswa yang menghadirkan langkah-langkah kecil, mudah dilakukan, dan tidak menekan. Website ini membantu pengguna mengenali perasaan, menenangkan diri, membangun kebiasaan baik, dan mempelajari informasi dasar mengenai kesehatan mental.

## Tujuan

- Membantu mahasiswa memulai perawatan diri dalam durasi singkat.
- Menyediakan latihan napas dan suara alam untuk membantu relaksasi.
- Menjadi ruang untuk mencatat mood dan refleksi harian.
- Membantu pengguna membangun kebiasaan kecil secara bertahap.
- Memberikan informasi mengenai kesehatan mental, mitos dan fakta, serta bantuan darurat.

## Fitur

### Beranda

Halaman beranda berisi:

- pengantar dan pendekatan Little Steps;
- tantangan umum yang dialami mahasiswa;
- ringkasan fitur;
- alur penggunaan;
- materi edukasi;
- privasi dan penafian layanan;
- pertanyaan umum;
- tautan bantuan darurat.

### Langkahku

Area interaktif berisi simulasi dashboard harian dengan:

- ringkasan kegiatan;
- pemilihan mood;
- jadwal harian;
- kebiasaan hari ini;
- kemajuan selama 7 hari;
- latihan napas;
- refleksi dan catatan;
- rencana mingguan;
- pengingat harian.

### Latihan napas

Latihan napas menggunakan lingkaran panduan dengan pola:

- tarik napas selama 4 detik;
- tahan napas selama 4 detik;
- hembuskan napas selama 6 detik;
- dapat diulang selama 3-5 menit.

### Suara tenang

Tersedia sesi relaksasi hujan selama 5 menit dan pencampur suara alam:

- hujan;
- badai;
- angin;
- pepohonan.

Setiap suara dapat diputar secara terpisah dan berulang.

### Privasi dan penafian

Website ini tidak memerlukan akun atau login. Catatan mood dan refleksi merupakan tampilan statis/simulasi dan tidak dikirim atau disimpan oleh website.

Little Steps bukan pengganti psikolog, psikiater, atau tenaga kesehatan profesional. Jika keluhan mengganggu aktivitas harian atau pengguna merasa dalam kondisi darurat, sebaiknya menghubungi layanan konseling kampus, tenaga profesional, atau layanan bantuan setempat.

## Teknologi

Website ini dibangun sebagai aplikasi statis menggunakan:

- HTML5;
- CSS3;
- Google Fonts;
- berkas audio MP3;
- gambar hero berformat JPG dan WebP.

Tidak menggunakan database, framework, atau backend.

## Struktur proyek

```text
.
|-- index.html
|-- style.css
|-- README.md
|-- audio/
|   |-- angin.mp3
|   |-- badai.mp3
|   |-- hujan.mp3
|   |-- pepohonan.mp3
|   `-- sesi-hujan-lembut-5-menit.mp3
|-- images/
|   |-- hero-little-steps.jpg
|   `-- hero-little-steps.webp
`-- langkahku/
    |-- hari-ini.html
    |-- perasaanku.html
    |-- jadwal.html
    |-- kebiasaan.html
    |-- tenangkan-diri.html
    |-- refleksi.html
    |-- latihan-napas.html
    |-- suara-tenang.html
    `-- halaman pendukung Langkahku lainnya
```

## Cara menjalankan

1. Unduh atau klon repositori.
2. Buka folder proyek.
3. Jalankan [index.html](index.html) langsung melalui browser, atau gunakan server lokal.

Contoh menjalankan server lokal di Windows PowerShell:

```powershell
py -m http.server 8000
```

Kemudian buka:

```text
http://localhost:8000
```

Untuk menjalankan melalui VS Code, dapat juga memakai extension Live Server.

## Catatan pengembangan

- Website ini merupakan hasil tugas praktik pembuatan website.
- Sebagian isi halaman ditampilkan sebagai simulasi atau contoh tampilan.
- Proyek belum menggunakan penyimpanan browser atau database.
- Beberapa tautan pada beranda masih dapat mengarah ke halaman publik yang belum tersedia dalam repositori ini.
