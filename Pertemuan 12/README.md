# Pertemuan 12

## Ringkasan

Melanjutkan halaman profil dari pertemuan sebelumnya dengan integrasi database MySQL, pemrosesan formulir menggunakan metode `POST`, validasi sisi klien dan server, serta penyimpanan pesan validasi sementara menggunakan session.

## Isi folder

- `index.php` menampilkan profil dan data kontak dari database. Formulir divalidasi di sisi server, lalu disimpan menggunakan prepared statement. Setelah diproses, halaman melakukan redirect agar pengiriman formulir tidak terulang saat halaman dimuat ulang.
- `koneksi.php` mengatur koneksi MySQL menggunakan MySQLi.
- `fungsi.php` menyediakan fungsi untuk membersihkan teks sebelum ditampilkan sebagai HTML.
- `script.js` menangani navigasi responsif dan validasi awal formulir di browser.
- `style.css` mengatur tampilan halaman.
- `db_pwd_26115000036.sql` berisi struktur tabel dan contoh data kontak.

## Database

Konfigurasi pada `koneksi.php` menggunakan:

- Database: `db_pwd_26115000036`
- Tabel: `tbl_kontak_2611500036`
- Host: `localhost`
- User bawaan: `root` tanpa password

Tabel kontak menyimpan `id`, `nama`, `email`, `semester`, `tanggal`, `jenis_pesan`, `minat`, `prodi`, dan `pesan`. Kolom `id` menjadi primary key dan bertambah otomatis.

### Menyiapkan database di phpMyAdmin

1. Jalankan Apache dan MySQL melalui Laragon.
2. Buka `http://localhost/phpmyadmin/`.
3. Jika database belum tersedia, buat database bernama `db_pwd_26115000036`.
4. Pilih database tersebut, buka tab **Import**, lalu impor `db_pwd_26115000036.sql`.
5. Pastikan tabel `tbl_kontak_2611500036` muncul. Sesuaikan host, user, password, atau nama database pada `koneksi.php` bila konfigurasi MySQL berbeda.

File SQL ini membuat tabel di database yang sedang dipilih; pilih atau buat databasenya terlebih dahulu. Jika database sudah berisi data, jangan impor ulang tanpa mencadangkan data.

## Menjalankan halaman

Buka folder `Pertemuan 12` melalui localhost. Pada workspace ini alamatnya:

`http://localhost/pwd/2611500036-MARVELEFENDI-TI1J-2627G--1/Pertemuan%2012/`

Halaman membaca data dari `tbl_kontak_2611500036`, menampilkannya pada bagian **Data Kontak dari Basis Data**, dan menyediakan formulir kontak. Untuk menguji penyimpanan, isi seluruh kolom dengan data valid, pilih minimal satu topik minat, lalu tekan **Kirim**. Data yang berhasil disimpan akan muncul pada pemuatan halaman berikutnya.

## Hasil pemeriksaan

- **phpMyAdmin:** database `db_pwd_26115000036` dan tabel `tbl_kontak_2611500036` berhasil dibuka. Saat diperiksa, tabel memiliki 3 baris data.
- **localhost:** halaman profil berhasil dimuat dan bagian **Data Kontak dari Basis Data** menampilkan 3 baris tersebut. Formulir kontak dan bagian profil juga tampil.
- File SQL yang disertakan memiliki 2 contoh baris. Jumlah dan isi pada database lokal saat pemeriksaan berbeda dari contoh pada file SQL.
- Pengiriman formulir belum diuji sebagai bagian dari pemeriksaan ini.

### Catatan

Tampilan localhost yang diperiksa menampilkan profil **Marvel efendi** dengan NIM **2611500036**, sedangkan `index.php` di workspace saat ini berisi **Venecia Calista Steffanny** dengan NIM **2611500006**. Pastikan Apache menyajikan folder workspace yang benar dan muat ulang halaman jika perubahan profil belum terlihat.
