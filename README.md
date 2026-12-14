# PT PUTRA ARI SAFETY — Website rebuild (draft 1)

## Isi paket
- `index.html` — halaman website, CSS responsive sudah berada di dalam file.
- `assets/` — foto asli hasil ZIP Canva dan font Canva Sans yang ditemukan.

## Yang sudah diterapkan
- Urutan section mengikuti materi pada file asli: Hero, galeri, Tentang Kami, Produk Unggulan, dua bagian Pelatihan, Keunggulan, Testimoni, Footer.
- Tidak memakai mesin JavaScript Canva dan tidak memuat script Canva.
- Tampilan desktop tiga kolom untuk produk; pada layar kecil setiap kartu produk menjadi satu kelompok (gambar + nama + tombol).
- Tombol kontak menggunakan WhatsApp `https://wa.me/6288232817451`.
- Nomor lama tidak dipakai.
- Navigasi tombol diarahkan ke bagian website yang tersedia.
- Tidak ada tautan media sosial palsu.

## Aset yang perlu dilengkapi
1. Foto untuk bagian **Pelatihan & Simulasi Tanggap Bencana** tidak ditemukan sebagai foto tersendiri di dalam ZIP. Bagian itu sementara memakai placeholder abu-abu.
2. URL Facebook dan Instagram belum tersedia, jadi ikon sosial belum dibuat menjadi tautan.
3. Logo brand terpisah tidak digunakan karena aset yang tersedia belum dapat dipastikan sebagai logo perusahaan yang sesuai.

## Catatan penting tentang screenshot
File PNG yang diberikan berukuran **395 × 2048 px**. Karena itu, ukuran kanvas desktop dan jarak piksel desktop asli tidak dapat dipastikan hanya dari screenshot ini. Struktur, warna, gambar, dan konten ditiru dari referensi yang tersedia; ukuran desktop pada versi ini merupakan rekonstruksi responsif, bukan salinan piksel-per-piksel yang sudah terverifikasi.

## Cara memasang di Google Sites
Google Sites tidak dapat membaca folder `assets/` dari komputer pengunjung. Karena itu, file website dan folder aset harus di-hosting pada satu alamat HTTPS.

Cara yang relatif mudah:
1. Buat repository baru di GitHub.
2. Unggah `index.html` dan seluruh isi folder `assets` (jangan mengubah nama file).
3. Aktifkan **Settings → Pages → Deploy from a branch**, pilih branch `main` dan folder `/ (root)`.
4. Setelah GitHub Pages memberi alamat HTTPS, buka Google Sites.
5. Pilih **Insert → Embed → By URL**, lalu tempel alamat website GitHub Pages tersebut. Jika memilih **Embed Code**, gunakan iframe berikut dan ganti alamat contoh dengan alamat GitHub Pages milik Anda:

```html
<iframe
  src="https://USERNAME.github.io/NAMA-REPOSITORY/"
  title="PT PUTRA ARI SAFETY"
  style="width:100%;height:7200px;border:0;display:block;"
  loading="lazy"
  allow="fullscreen"
></iframe>
```

Tinggi `7200px` hanya nilai awal untuk pengujian, bukan angka final yang dijamin cocok. Sesuaikan tinggi widget embed di editor Google Sites setelah melihat hasil desktop dan HP. Konten di dalam iframe mengikuti lebar layar, tetapi tinggi iframe pada Google Sites tidak selalu otomatis mengikuti tinggi konten. Jika tinggi terlalu pendek, konten dapat terpotong atau memunculkan scroll di dalam iframe.

## Cara mengedit
- Teks: buka `index.html`, cari teks yang ingin diganti, lalu simpan.
- Gambar: ganti file di `assets/` dengan nama file yang sama agar kode tidak perlu diubah; atau ubah alamat `src="assets/nama-file"` di HTML.
- WhatsApp: cari `6288232817451` di `index.html` jika suatu saat nomor resmi berubah.
- Warna merah utama: ubah variabel `--red` di bagian awal CSS.

## Pengujian yang sudah dilakukan
- File HTML berhasil dibaca parser HTML dasar.
- Kurung kurawal CSS seimbang.
- Referensi gambar/font yang dicek tersedia di dalam paket.
- Nomor WhatsApp baru terpasang dan nomor lama tidak ditemukan.
- Belum dilakukan pengujian visual melalui browser desktop/HP dan belum dipasang di Google Sites. Jadi kompatibilitas final dan tinggi embed masih perlu diuji setelah hosting.
