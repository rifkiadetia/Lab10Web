# Lab10Web - PHP OOP dan Framework Modular

Praktikum 10 Pemrograman Web: PHP OOP, class library (Form dan Database), dan aplikasi modular dengan routing.

- **Nama: Rifki Ade Tia**
- **NIM: 312510334**
- **Kelas: I253C**

## Deskripsi Project

Aplikasi CRUD artikel yang dibangun dengan konsep OOP dan struktur modular:

- **Class Form** membuat form dinamis (text, password, textarea, select, radio, checkbox, date), mendukung atribut `required`, nilai default, serta menampilkan ulang data input dan pesan error.
- **Class Database** mengelola koneksi MySQLi dan operasi data dengan prepared statement.
- **Front controller** (`index.php`) dengan routing whitelist dan halaman 404.
- **Template** header, sidebar, dan footer yang dipakai bersama.
- **URL rewrite** lewat `.htaccess`, sehingga URL tidak perlu menuliskan `index.php`.

## Kebutuhan Perangkat

- PHP 8.0 atau lebih baru
- Apache dengan `mod_rewrite` aktif dan `AllowOverride All` (XAMPP atau Laragon)
- MySQL atau MariaDB
- Browser dan Visual Studio Code

## Instalasi

1. Salin folder project ke `htdocs` (XAMPP) atau `www` (Laragon) dengan nama `lab10_php_oop`.
2. Jalankan **Apache** dan **MySQL**.
3. Buat database (lihat bagian Konfigurasi Database di bawah).
4. Sesuaikan `config.php` jika username atau password MySQL berbeda.
5. Jika nama folder berbeda, ubah `RewriteBase` di `.htaccess` dan `BASE_URL` di `index.php`.
6. Buka `http://localhost/lab10_php_oop/artikel/index`.

## Konfigurasi Database

1. Buka `http://localhost/phpmyadmin`, lalu pilih tab **SQL**.
2. Jalankan isi file `database.sql`:

```sql
CREATE DATABASE IF NOT EXISTS latihan_oop;
USE latihan_oop;

CREATE TABLE IF NOT EXISTS users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nama VARCHAR(100) NOT NULL,
    email VARCHAR(120) NOT NULL UNIQUE
);

CREATE TABLE IF NOT EXISTS artikel (
    id INT AUTO_INCREMENT PRIMARY KEY,
    judul VARCHAR(150) NOT NULL,
    kategori VARCHAR(50) NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'draft',
    tag VARCHAR(255) NOT NULL DEFAULT '',
    isi TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

3. Pengaturan koneksi ada di `config.php`:

```php
$config = [
    "host"     => "localhost",
    "username" => "root",
    "password" => "",
    "db_name"  => "latihan_oop"
];
```

## Struktur Folder

```
lab10_php_oop/
├── .htaccess
├── config.php
├── index.php             
├── database.sql
├── mobil.php              
├── mahasiswa.php          
├── produk.php             
├── form_input.php        
├── terima.php             
├── tes_koneksi.php        
├── tambah_user.php        
├── assets/
│       └── style.css
├── class/
│   ├── Form.php
│   └── Database.php
├── module/
│       ├── _form.php      
│       ├── index.php
│       ├── tambah.php
│       ├── ubah.php
│       └── hapus.php
└── template/
    ├── header.php
    ├── sidebar.php
    └── footer.php
```

## Daftar Route

| URL | Fungsi |
|---|---|
| `/lab10_php_oop/artikel/index` | Daftar artikel |
| `/lab10_php_oop/artikel/tambah` | Tambah artikel |
| `/lab10_php_oop/artikel/ubah?id=N` | Ubah artikel |
| `/lab10_php_oop/artikel/hapus` | Hapus artikel (hanya lewat POST) |
| URL lain | Halaman 404 |

Route didaftarkan pada array whitelist `$routes` di `index.php`, sehingga file yang dipanggil tidak dibentuk langsung dari input URL.

## Halaman Praktik

| URL | Keterangan |
|---|---|
| `/lab10_php_oop/mobil.php` | Class dan object Mobil |
| `/lab10_php_oop/mahasiswa.php` | Latihan 1 |
| `/lab10_php_oop/produk.php` | Pengayaan A |
| `/lab10_php_oop/form_input.php` | Class Form |
| `/lab10_php_oop/tes_koneksi.php` | Uji koneksi database |
| `/lab10_php_oop/tambah_user.php` | Form dan Database terintegrasi |

## Langkah Pengujian

1. Buka `tes_koneksi.php` dan pastikan muncul "Koneksi database berhasil."
2. Buka `/artikel/index` dan pastikan layout (header, sidebar, footer) tampil.
3. **Create:** buka `/artikel/tambah`, isi form, lalu simpan. Artikel muncul di daftar.
4. **Validasi:** kosongkan judul lalu simpan. Pesan error muncul dan data lain tidak hilang.
5. **Karakter khusus:** isi judul `Judul 'uji' "kutip"`. Data tersimpan dan tampil benar.
6. **Update:** klik **Ubah**, form terisi data lama, ubah lalu simpan.
7. **Delete:** klik **Hapus**, konfirmasi, lalu data hilang dari daftar.
8. **404:** buka `/lab10_php_oop/admin/rahasia`. Halaman 404 tampil.
9. Cek data di phpMyAdmin pada tabel `artikel` tab **Jelajahi**.

## Fitur Keamanan

- Prepared statement pada semua query yang menerima input (mencegah SQL injection).
- `htmlspecialchars()` pada semua data yang dicetak (mencegah XSS).
- Routing whitelist.
- Validasi server-side pada form artikel.
- Penghapusan data hanya melalui method POST.

## Kendala dan Solusi

| Kendala | Solusi |
|---|---|
| (isi kendala yang Anda alami) | (isi solusinya) |
| (contoh: URL `/artikel/index` menampilkan 404 Apache) | (contoh: mengaktifkan `mod_rewrite` dan mengubah `AllowOverride` menjadi `All`) |
