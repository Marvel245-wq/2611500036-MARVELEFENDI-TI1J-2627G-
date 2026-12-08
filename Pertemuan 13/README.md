# Pertemuan 13

pada p13, yang saya lakukan adalah:

1. menyalin file pada p12, dan menjadikan sebagai baseline pada P13

## B.1 Pemeriksaan Artefak Baseline P12

- Direktori sumber: `pertemuan - 12/`
- Status aplikasi: Dapat dijalankan
- Tampilan profil dan navigasi: Berfungsi
- Formulir Kontak: Dapat ditampilkan
- Fitur READ: Data kontak berhasil ditampilkan
- Fitur CREATE: Data kontak baru berhasil disimpan
  Catatan hasil pemeriksaan:
  Aplikasi P12 dapat dijalankan melalui localhost. Data kontak dari tabel `tbl_kontak_nim` berhasil
  ditampilkan. Formulir tambah juga dapat digunakan untuk menyimpan data kontak baru.
  Status pemeriksaan: Berhasil
  Catatan kendala:
  [Tuliskan kendala yang ditemukan = "Tidak ada".]

## B.2 Pemeriksaan Struktur Direktori dan Lingkungan Pengembangan

**Lokasi direktori proyek:**
`C:\KULIAH\www\pwd\TI1A\2611500006-venecia-calista-steffanny-TI1A-2627G\pertemuan-13\`
**Hasil pemeriksaan struktur direktori:**

- `index.php`: Sesuai
- `fungsi.php`: Tersedia
- `koneksi.php`: Tersedia
- `script.js`: Tersedia
- `style.css`: Tersedia
- `README.md`: Tersedia
- `db_pwd_2611500006.sql`: Tersedia
- Direktori `img/` dan berkas `foto-profil.jpg`: Tersedia
  **Hasil pemeriksaan layanan:**
- Apache: Berjalan (halaman P13 merespons HTTP 200 melalui localhost)
- MySQL: Berjalan (halaman P13 berhasil memuat bagian data kontak)
  **Alamat aplikasi P13:**
  `http://localhost/pwd/TI1A/2611500006-venecia-calista-steffanny-TI1A-2627G/pertemuan-13/`
  **Hasil pengujian aplikasi:**
- Halaman utama: Dapat diakses (HTTP 200)
- Tampilan profil dan navigasi: Sesuai
- Formulir Kontak: Dapat ditampilkan
- Penyajian data kontak: Bagian data kontak berhasil ditampilkan
  **Catatan hasil pemeriksaan:**
  Halaman aplikasi P13 dapat diakses melalui localhost. Bagian formulir kontak dan penyajian data kontak tersedia. Tidak ditemukan kendala pada pemeriksaan ini.
  **Status pemeriksaan:** Berhasil
  **Catatan kendala:**
  Tidak ada.

## B.3 Pemeriksaan Basis Data dan Tabel Kontak

- Nama basis data: db_pwd_2611500006
- Nama tabel: tbl_kontak_2611500006
- Atribut primary key: id
- Tipe data id: INT
- AUTO_INCREMENT: Ya
- Jumlah record saat pemeriksaan: [4]
- Record yang tersedia untuk pengujian: [1,2,3,5]

Hasil pemeriksaan:

- Basis data tersedia: Ya
- Tabel kontak tersedia: Ya
- Primary key dan AUTO_INCREMENT sesuai: Ya
- Record kontak tersedia: Ya
  Catatan: [Data berhasil dibaca dari tabel. Tidak ditemukan kendala..]

## D.3 Pengujian Tautan Edit dan Pengiriman Primary Key

**Hasil pemeriksaan tautan Edit:**
| ID Record | Tautan Edit | Parameter ID pada URL | Hasil |
| --- | --- | --- | --- |
| 1 | Dipilih | `id=1` | [Sesuai] |
| 5 | Dipilih | `id=5` | [Sesuai] |
**Contoh URL yang dihasilkan:**

- Record ID 1: `http://localhost/pwd/TI1A/2611500006-venecia-calista-steffanny-TI1A-2627G/pertemuan-13/index.php?id=1#contact`
- Record ID 5: `http://localhost/pwd/TI1A/2611500006-venecia-calista-steffanny-TI1A-2627G/pertemuan-13/index.php?id=5#contact`
  **Catatan hasil pengujian:**
  [nilai parameter ID pada URL sesuai dengan ID record
  yang dipilih dan tampilan diarahkan ke bagian formulir Kontak.]
  **Status pengujian:** [Berhasil]
  **Catatan kendala:**
  ["Tidak ada".]

## E.4 Pengujian Penerimaan dan Validasi Primary Key melalui GET

**Hasil pengujian:**
| Parameter ID | Kondisi yang Diuji | Hasil Aktual |
| ------------ | ------------------------ | ------------------------ |
| `9` | Bilangan bulat positif | [Lolos validasi] |9 | Bilangan bulat positif | Lolos validasi; record ID 9 tidak tersedia, formulir tetap kosong
| `abc` | Bukan bilangan bulat | [Ditolak] |
| `0` | Di bawah batas minimal 1 | [Ditolak] |
**Contoh URL yang diuji:**

- ID valid: `index.php?id=9#contact`
- ID tidak valid: `index.php?id=abc#contact`
- ID tidak valid: `index.php?id=0#contact`
  **Catatan hasil pengujian:**
  [bilangan 4,9,dll masih menampilkan formulir kosong dan tidak ada tulisan id tidak valid dan data dgn id tsb masih kosong karena memang belom ada di tambahkan,sedangkan id='0' id-'abc' menampilkan tulisan id tidak valid ]
  **Status pengujian:** [Berhasil]
  **Catatan kendala:**
  ["Tidak ada".]

## F.7 Pengujian Pengambilan Satu Record Menggunakan MySQLi Prepared Statement

### 1. Kueri SELECT

Kueri yang digunakan untuk mengambil satu record berdasarkan primary key:

```sql
SELECT * FROM tbl_kontak_nim WHERE id = ?
```

### 2. Penggunaan MySQLi Prepared Statement

- `mysqli_prepare()`: menyiapkan statement SELECT.
- `mysqli_stmt_bind_param()`: mengikat parameter ID menggunakan tipe `i` (integer).
- `mysqli_stmt_execute()`: menjalankan statement.
- `mysqli_stmt_get_result()`: mengambil hasil kueri.
- `mysqli_fetch_assoc()`: mengambil satu record dalam bentuk larik asosiatif.
- `mysqli_free_result()`: melepaskan hasil kueri.
- `mysqli_stmt_close()`: menutup statement.

### 3. Penanganan Kondisi

| Kondisi                   | Pesan aplikasi                           |
| ------------------------- | ---------------------------------------- |
| Persiapan statement gagal | Kueri pengambilan data gagal disiapkan.  |
| Eksekusi kueri gagal      | Kueri pengambilan data gagal dijalankan. |
| Hasil kueri gagal dibaca  | Hasil pengambilan data gagal dibaca.     |
| Record tidak ditemukan    | Data dengan ID tersebut tidak ditemukan. |
| Record ditemukan          | Data berhasil ditemukan.                 |

### 4. Hasil Pengujian

| ID yang Diuji | Kondisi Record        | Pesan Aktual                               | Hasil    |
| ------------- | --------------------- | ------------------------------------------ | -------- |
| 5             | Record tersedia       | [Data berhasil ditemukan.]                 | [Sesuai] |
| 4             | Record tidak tersedia | [Data dengan ID tersebut tidak ditemukan.] | [Sesuai] |

### 5. Catatan Hasil Pengujian

[Saat diuji dengan ID 5, muncul pesan “Data berhasil ditemukan.” Saat diuji dengan ID 4 yang tidak tersedia, muncul pesan “Data dengan ID tersebut tidak ditemukan.” Kedua pengujian merespons tanpa galat PHP.]
**Status pengujian:** [Berhasil]
**Catatan kendala:**
["Tidak ada".]

## G.1 Penentuan Sumber Nilai Formulir

**Variabel yang digunakan:**
| Variabel | Fungsi |
| ------------------ | ---------------------------------------------------------- |
| `$modeEdit` | Menentukan apakah URL memuat parameter `id` |
| `$recordDitemukan` | Menentukan apakah record berhasil diperoleh melalui SELECT |
| `$nilaiForm` | Menentukan sumber nilai awal formulir |
| `$oldInput` | Mempertahankan masukan sebelumnya pada formulir tambah |
**Hasil pemeriksaan kode:**

- Kode pengambilan `$oldInput` dari session: Tetap tersedia
- Deklarasi `$modeEdit`: Sesuai
- Deklarasi `$recordDitemukan`: Sesuai
- Penentuan `$nilaiForm`: Sesuai
  **Catatan hasil pemeriksaan:**
  Saat diuji dengan URL `?id=1`, formulir menampilkan kembali data record ID 1, termasuk pilihan topik. Tanpa parameter `id`, formulir tambah tetap kosong. Pengujian validasi gagal juga memastikan nilai sebelumnya dari session tetap terisi. Nilai formulir dibaca melalui `$nilaiForm`, dengan `$oldInput` tetap dipertahankan untuk formulir tambah.
  **Status pemeriksaan:** Sesuai
  **Catatan kendala:**
  Tidak ada.

## G. 2 Pengolahan Data Minat untuk Checkbox

**Kode pengolahan:**

```php
$minatForm = $recordDitemukan
    ? array_map("strtoupper", array_map("trim", explode(",", $dataEdit["minat"])))
    : ($oldInput["minat"] ?? []);
```

**Hasil pemeriksaan kode:**

- Sumber data mode edit: `$dataEdit["minat"]`
- Pemisah data: koma (`,`)
- Fungsi pemisah teks: `explode()`
- Fungsi penghapus spasi: `array_map("trim", ...)`
- Sumber data mode tambah: `$oldInput["minat"]`
  **Contoh perubahan data:**
  Data teks: `HTML, CSS`
  Hasil larik: `["HTML", "CSS"]`
  **Catatan hasil pemeriksaan:**
  Pada mode edit, nilai minat dari database dipisahkan berdasarkan koma, spasinya dibersihkan, lalu hurufnya dinormalkan menjadi kapital agar cocok dengan nilai checkbox. Pengujian record ID 1 menunjukkan checkbox CSS terpilih. Pada mode tambah, nilai minat tetap menggunakan `$oldInput["minat"]`.
  **Status pemeriksaan:** Sesuai
  **Catatan kendala:**
  Tidak ada.

## G.3 Penerapan Nilai Awal pada Input dan Textarea

**Elemen formulir yang diperbarui:**
| Elemen | Sumber nilai | Pengamanan keluaran |
| -------- | ------------------------ | ------------------- |
| Nama | `$nilaiForm["nama"]` | `bersihkan()` |
| Email | `$nilaiForm["email"]` | `bersihkan()` |
| Semester | `$nilaiForm["semester"]` | `bersihkan()` |
| Tanggal | `$ nilaiForm["tanggal"]` | `bersihkan()` |
| Pesan | `$nilaiForm["pesan"]` | `bersihkan()` |
**Hasil pemeriksaan kode:**

- Input nama: [Sesuai]
- Input email: [Sesuai]
- Input semester: [Sesuai]
- Input tanggal: [Sesuai]
- Textarea pesan: [Sesuai]
  **Catatan hasil pemeriksaan:**
  [elima elemen menggunakan nilai dari $nilaiForm dan fungsi bersihkan() untuk mengamankan output. Pengujian dengan ?id=1 menampilkan nilai record pada formulir dengan benar.]
  **Status pemeriksaan:** [Sesuai]
  **Catatan kendala:**
  ["Tidak ada".]

## G.4 Pengujian Prefill Radio, Checkbox, dan Select

**Data pilihan pada record yang diuji:**

- ID record: [1]
- Jenis pesan: [Saran]
- Minat: [CSS]
- Program studi: [Teknik Informatika]
  **Hasil pemeriksaan formulir edit:**
  | Elemen | Data pada record | Hasil tampilan |
  | -------------------- | ----------------------- | --------------------- |
  | Radio jenis pesan | [Nilai record] | [ SesuaI] |
  | Checkbox HTML | [Dipilih/Tidak dipilih] | [Sesuai] |
  | Checkbox CSS | [Dipilih/Tidak dipilih] | [Sesuai] |
  | Select program studi | [Nilai record] | [Sesuai] |
  **Pemeriksaan formulir tambah:**
- Radio jenis pesan: [Sesuai]
- Checkbox minat: [Sesuai]
- Select program studi: [Sesuai]
  **Catatan hasil pengujian:**
  [ilihan pada formulir edit sesuai dengan data record ID 1. Pada formulir tambah, pilihan yang dimasukkan tetap terisi kembali setelah validasi gagal.]
  **Status pengujian:** [Berhasil]
  **Catatan kendala:**
  [Tuliskan kendala yang ditemukan atau "Tidak ada".]

Catat hasil pemeriksaan aktual pada pertemuan - 13 \ README.md.

## G.5 Pengujian Mode Formulir Tambah dan Edit

### 1. Mode Tambah

- Tombol Kirim: [Ditampilkan]
- Tombol Batal: [Ditampilkan]
- Validasi JavaScript: [Berfungsi]

### 2. Mode Edit

- Data awal formulir: [Sesuai]
- Tombol Kirim: [Tidak ditampilkan]
- Tombol Batal: [Tidak ditampilkan]
- Keterangan penyimpanan perubahan P14: [Ditampilkan]
- Pengiriman formulir edit: [Dicegah]
  **Catatan hasil pengujian:**
  [ Mode tambah menampilkan tombol dan validasi JavaScript menampilkan pesan saat formulir kosong dikirim. Mode edit menampilkan data record dan keterangan bahwa penyimpanan perubahan dilakukan pada P14; tombol tidak ditampilkan dan pengiriman formulir dicegah dan muncul tulisan ]["formulir edit sedang dalam tahap penyajian data. Penyimpanan perubahan akan diterapkan pada P14]
  **Batas implementasi P13:**
  Formulir edit belum memiliki mekanisme penyimpanan perubahan. Operasi UPDATE akan dikembangkan
  pada P14.
  **Status pengujian:** [Berhasil]
  **Catatan kendala:**
  ["Tidak ada".]
