# Panduan Pemula — Little Steps

## 1. Analisis singkat proyek

Little Steps adalah website bertema kesehatan mental dan kesejahteraan mahasiswa. Proyek ini terdiri dari halaman publik dan halaman-halaman fitur di bagian Langkahku. Arsitekturnya sederhana: HTML mengatur struktur dan isi halaman, sedangkan CSS mengatur tampilan serta sejumlah interaksi visual.

**Hal yang sudah tertata dengan baik:**

- Tampilan umum dipusatkan di `style.css`, sehingga warna, navigasi, kartu, tombol, dan komponen bersama dapat dikelola dari satu file.
- Gambar dan audio dipisahkan ke folder aset masing-masing.
- Warna utama dikelola menggunakan variabel CSS di `:root`.
- Ada aturan responsif untuk layar kecil dan preferensi pengurangan animasi.
- Struktur halaman sudah memanfaatkan elemen HTML seperti `header`, `nav`, `main`, `section`, `form`, dan `footer`.

**Batasan yang terlihat dari kode saat ini:**

- Tidak ditemukan elemen JavaScript (`<script>`). Karena itu, halaman yang menampilkan ringkasan, pola, atau percakapan merupakan contoh/simulasi, bukan fitur yang mengambil dan mengolah data pengguna secara dinamis.
- Empat formulir menggunakan `mailto`. Pengiriman bergantung pada aplikasi email di perangkat, bukan penyimpanan ke database website.
- Data contoh dan pilihan yang dibuat dengan CSS/HTML tidak otomatis tersimpan sebagai riwayat pengguna.
- Beberapa interaksi memakai selector CSS `:has()`. Gunakan browser modern agar perilaku visualnya tampil sesuai rancangan.
- Ada sejumlah tautan ke halaman yang belum disertakan dalam arsip. Daftarnya ada pada bagian 7.

Batasan di atas merupakan kondisi proyek yang ditemukan saat pemeriksaan, bukan perubahan yang dibuat dalam proses perapian.

## 2. Struktur folder

```text
projek pw/
├── index.html                 Halaman publik / beranda
├── style.css                  Gaya utama yang dipakai bersama
├── PANDUAN-PEMULA.md           Panduan proyek ini
│
├── audio/                     Berkas suara untuk fitur Suara Tenang
│   ├── angin.mp3
│   ├── badai.mp3
│   ├── hujan.mp3
│   ├── pepohonan.mp3
│   └── sesi-hujan-lembut-5-menit.mp3
│
├── images/                    Gambar untuk bagian hero beranda
│   ├── hero-little-steps.jpg
│   └── hero-little-steps.webp
│
└── langkahku/                 Halaman fitur setelah pengguna mulai
    ├── *.html                 Halaman-halaman Langkahku
    └── bg.css                 Latar belakang gradasi bergerak
```

### Fungsi berkas utama

- **`index.html`**: halaman publik yang memperkenalkan Little Steps dan mengarahkan pengguna ke fitur.
- **`style.css`**: stylesheet utama. Semua halaman menggunakan berkas ini untuk tampilan umum, komponen, navigasi, dan aturan responsif.
- **`langkahku/bg.css`**: efek latar gradasi yang bergerak. Berkas ini dimuat setelah `style.css` pada halaman Langkahku.
- **`audio/` dan `images/`**: aset gambar dan suara. Pertahankan nama serta lokasi berkas agar alamat `src` di HTML tetap cocok.

## 3. Isi halaman Langkahku

| Berkas | Isi halaman |
|---|---|
| `hari-ini.html` | Dashboard atau ringkasan hari ini |
| `perasaanku.html` | Pintu masuk ke fitur pencatatan perasaan |
| `pilih-mood.html` | Memilih mood |
| `tulis-catatan.html` | Menulis catatan atau jurnal |
| `jadwal.html` | Melihat jadwal |
| `atur-kegiatan.html` | Mengisi kegiatan |
| `alur-hari-ini.html` | Melihat contoh alur kegiatan |
| `kebiasaan.html` | Menu kebiasaan |
| `kebiasaan-hari-ini.html` | Daftar kebiasaan hari ini |
| `kemajuan-7-hari.html` | Tantangan kebiasaan selama tujuh hari |
| `tenangkan-diri.html` | Menu aktivitas untuk menenangkan diri |
| `latihan-napas.html` | Latihan napas berbasis animasi CSS |
| `suara-tenang.html` | Pemutar sesi hujan dan suara alam |
| `refleksi.html` | Menu refleksi |
| `ringkasan-minggu.html` | Ringkasan contoh aktivitas mingguan |
| `pola-kamu.html` | Contoh pola atau kebiasaan |
| `teman-refleksi.html` | Simulasi percakapan refleksi |
| `rencana-minggu-depan.html` | Mengisi fokus untuk minggu berikutnya |

## 4. Cara membaca `style.css`

Urutan besar berkas `style.css` adalah:

1. **Variabel warna (`:root`)** — tempat menyimpan warna dan nilai bersama.
2. **Aturan umum dan navigasi** — gaya dasar halaman, header, menu, serta tampilan seluler.
3. **Komponen** — judul, kartu, tombol, tab, formulir, dan komponen lain yang digunakan berulang.
4. **Halaman Langkahku** — tata letak dashboard, mood, pemutar audio, serta fitur lainnya.
5. **Halaman publik** — bagian hero dan section pada `index.html`.
6. **Kartu afirmasi** — tipografi dan tata letak kartu pengingat harian.

Untuk mencoba mengganti warna tema, mulailah dari variabel di bagian `:root`. Contohnya:

```css
:root {
    --ivory: #F2EFEA;
    --burg: #A92B3D;
    --sage: #8F9E8B;
}
```

Variabel dipakai kembali menggunakan `var(--nama-variabel)`. Dengan begitu, warna yang sama dapat diperbarui dari satu tempat.

## 5. Cara kerja interaksi yang sudah digunakan

- **Navigasi** menggunakan tautan HTML (`<a href="...">`).
- **Pemutar suara** menggunakan elemen HTML `<audio controls>` sehingga tombol pemutar disediakan oleh browser.
- **Formulir** menggunakan elemen HTML seperti `<input>`, `<select>`, `<textarea>`, dan `<button>`.
- Beberapa pilihan visual menggunakan checkbox/radio dan selector CSS seperti `:checked` serta `:has()`.
- Menu ringkas menggunakan elemen `<details>` dan `<summary>`.
- Animasi latihan napas dan latar gradasi dibuat menggunakan CSS.

**Catatan penting:** tidak ada elemen `<script>` pada 19 halaman HTML yang ada di proyek ini. Empat formulir menggunakan alamat `mailto`, sehingga pengiriman akan bergantung pada aplikasi email yang tersedia di perangkat pengguna. Data formulir tidak otomatis disimpan ke database website. Beberapa angka dan ringkasan pada halaman juga merupakan contoh tampilan, sesuai keterangan di halaman terkait.

## 6. Menjalankan website

1. Ekstrak seluruh folder proyek.
2. Buka folder `projek pw` di editor seperti Visual Studio Code.
3. Buka `index.html` melalui browser atau jalankan menggunakan ekstensi server lokal seperti Live Server.
4. Jangan memindahkan file HTML keluar dari foldernya karena alamat CSS, gambar, audio, dan tautan antarhalaman menggunakan jalur relatif.

## 7. Hal yang perlu diperhatikan

Ada beberapa tautan yang mengarah ke halaman yang belum disertakan di dalam arsip ini: `artikel.html`, `bantuan.html`, `darurat.html`, `hubungi.html`, `kebijakan.html`, `kesehatan-mental.html`, `mitos-fakta.html`, dan `pelajari.html`. Tautan tersebut tetap dipertahankan agar kode dan alur yang sudah ada tidak diubah. Halaman-halaman itu perlu ditambahkan pada tahap pengembangan berikutnya agar seluruh tautan terkait dapat dibuka.

Beberapa atribut `style="..."` di HTML juga tetap dipertahankan, terutama untuk nilai yang berbeda pada tiap elemen, seperti tinggi batang grafik dan lebar indikator progres. Nilai tersebut sengaja tidak dipindahkan atau diubah pada proses perapian ini.

---

**Catatan revisi:** perapian pada paket ini berfokus pada indentasi HTML, pemisahan aturan dan deklarasi CSS, serta penambahan peta isi stylesheet. Struktur elemen HTML, atribut, isi halaman, selector CSS, urutan deklarasi, dan nilai CSS dipertahankan.
