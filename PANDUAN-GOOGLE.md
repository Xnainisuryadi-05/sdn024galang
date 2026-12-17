# Panduan Agar Web SDN 024 Galang Muncul di Google

## Isi paket
| File | Fungsi |
|---|---|
| `index.html` | Halaman web (sudah berisi tag SEO dan data sekolah untuk Google) |
| `robots.txt` | Mengizinkan Google membaca web dan menunjuk lokasi sitemap |
| `sitemap.xml` | Daftar halaman untuk Google |
| `favicon.svg`, `favicon-48.png`, `favicon-192.png` | Ikon sekolah di tab browser dan hasil pencarian |
| `og-image.png` | Gambar pratinjau saat web dibagikan di WhatsApp, Facebook, dan lainnya |
| `site.webmanifest` | Agar web bisa dipasang di layar utama HP |

## Langkah 1. Upload ke hosting
Upload **semua file** ke folder utama hosting (satu folder dengan `index.html`), bukan di dalam subfolder.
Gunakan alamat HTTPS (gembok hijau). Pilih satu bentuk alamat saja, `www` atau tanpa `www`, dan pakai konsisten.

## Langkah 2. Isi alamat web yang benar
`robots.txt` dan `sitemap.xml` di paket ini masih berisi tulisan `GANTI-DENGAN-ALAMAT-WEB-ANDA`.
Cara termudah:
1. Buka web, login admin (tambahkan `#admin` di akhir alamat), klik **Mulai edit** lalu **Tampilan**.
2. Di bagian **Pencarian Google (SEO)**, isi **Alamat web lengkap**, misalnya `https://www.sdn024galang.sch.id`.
3. Klik **Unduh robots.txt** dan **Unduh sitemap.xml**. File ini sudah berisi alamat yang benar.
4. Klik **Unduh HTML** (tombol di bar bawah) agar tag canonical dan data sekolah tertanam di `index.html`.
5. Upload ketiga file hasil unduhan, timpa yang lama.

Di panel yang sama Anda juga bisa menulis **Deskripsi singkat** (maksimal 160 huruf). Ini yang sering tampil di bawah judul hasil pencarian.
Di halaman **Kontak** isi alamat lengkap, nomor telepon, dan email sekolah. Data ini ikut dikirim ke Google.

## Langkah 3. Daftarkan di Google Search Console
1. Buka https://search.google.com/search-console lalu login dengan akun Google sekolah.
2. Klik **Tambahkan properti**, pilih **Awalan URL**, isi alamat web Anda.
3. Pilih verifikasi **Tag HTML**. Salin isi `content="..."` dari tag yang diberikan.
4. Tempel ke kolom **Kode verifikasi Google Search Console** di panel Tampilan, klik **Unduh HTML**, upload, lalu klik **Verifikasi** di Search Console.
   (Alternatif: unggah file `googleXXXX.html` dari Google ke folder utama hosting.)
5. Menu **Sitemap**: masukkan `sitemap.xml` lalu kirim.
6. Menu **Pemeriksaan URL**: tempel alamat web, lalu klik **Minta pengindeksan**.

## Langkah 4. Daftarkan di Google Maps (paling berpengaruh untuk pencarian lokal)
Buat atau klaim **Profil Bisnis Google** untuk "SD Negeri 024 Galang" di https://business.google.com.
Isi alamat, jam belajar, telepon, foto, dan **alamat web**. Banyak orang mencari sekolah lewat Maps.

## Langkah 5. Perbanyak tautan ke web sekolah
- Minta dicantumkan di situs Dinas Pendidikan Kota Batam.
- Pastikan profil sekolah di Referensi Kemendikdasmen / Dapodik memuat alamat web.
- Tempel alamat web di akun media sosial sekolah (isi di footer web agar saling terhubung).

## Yang perlu diketahui
- Google akan mengindeks **halaman utama** saja. Menu seperti Profil, Kelas, dan Galeri berada dalam satu halaman, jadi tidak muncul sebagai hasil pencarian terpisah.
- Munculnya web di Google butuh waktu, biasanya beberapa hari sampai beberapa minggu. Tidak ada jaminan urutan teratas.
- Mencari persis "SD Negeri 024 Galang" biasanya lebih cepat muncul daripada kata umum seperti "sekolah di Batam".
- Isi web yang rutin diperbarui (pengumuman, foto kegiatan) membantu.
- Untuk memakai logo sekolah sebagai ikon, ganti `favicon.svg`, `favicon-48.png`, dan `favicon-192.png` dengan logo Anda (nama file tetap sama).
- Untuk pratinjau saat dibagikan, ganti `og-image.png` dengan gambar ukuran 1200 x 630 piksel.
