# CRUD Sistem Informasi Perpustakaan (PHP Native)

Tugas Praktikum Basis Data: Studi Kasus 1, CRUD Dasar.

- **Nama:** Tauriq Agung Fauzan Taqwa
- **NIM:** 26091397147
- **Teknologi:** PHP Native (PDO) + MySQL/MariaDB + Bootstrap 5

## Fitur

**Modul Buku**
- Read: daftar buku dan pencarian judul/pengarang
- Create: tambah buku dengan validasi (ID berformat `Bxxx`)
- Update: ubah data buku (ID tidak dapat diubah)
- Delete: hapus buku, ditolak jika sudah memiliki riwayat peminjaman (error 1451)

**Modul Peminjaman**
- Read: daftar transaksi dengan `INNER JOIN`, filter status, dan penanda keterlambatan
- Create: catat peminjaman memakai transaksi (`SELECT ... FOR UPDATE`), stok berkurang 1
- Update: proses pengembalian, stok bertambah 1
- Delete: hapus transaksi (stok dikembalikan jika masih berstatus dipinjam)

**Keamanan dan kualitas**
- Prepared statement (PDO) untuk semua query
- Validasi input di sisi server
- Escape HTML dengan `htmlspecialchars` untuk mencegah XSS
- Operasi ubah/hapus memakai metode POST
- Pola Post/Redirect/Get dengan pesan flash

## Struktur Project

```
perpus-php/
├── index.php
├── db_perpustakaan.sql
├── config/config.php
├── includes/        (functions.php, header.php, footer.php)
├── assets/css/style.css
├── buku/            (index, tambah, edit, hapus, _form)
├── peminjaman/      (index, tambah, kembalikan, hapus)
└── screenshots/
```

## Cara Menjalankan

1. Jalankan **Apache** dan **MySQL** melalui XAMPP.
2. Buka `http://localhost/phpmyadmin`, tab **Import**, pilih `db_perpustakaan.sql`, lalu **Import**.
3. Salin folder project ke `C:\xampp\htdocs\perpus-php\`.
4. Buka `http://localhost/perpus-php/` di browser.

Konfigurasi koneksi ada di `config/config.php` (default: user `root`, tanpa password).

## Hasil Pengujian

### Modul Buku

**Skenario 1: Halaman Buku menampilkan 7 buku**

![Skenario 1](screenshots/scenario01.png)

**Skenario 2: Pencarian `munir` menampilkan B003 dan B007**

![Skenario 2](screenshots/scenario02.png)

**Skenario 3: Tambah buku B008 berhasil**

![Skenario 3](screenshots/scenario03.png)

**Skenario 4: Tambah buku dengan ID B008 lagi ditolak (error 1062)**

![Skenario 4](screenshots/scenario04.png)

**Skenario 5: Tambah buku dengan ID `X1` ditolak validasi format**

![Skenario 5](screenshots/scenario05.png)

**Skenario 6: Edit B008, stok diubah menjadi 8 (ID tidak dapat diubah)**

![Skenario 6](screenshots/scenario06.png)

**Skenario 7: Hapus B008 berhasil**

![Skenario 7](screenshots/scenario07.png)

**Skenario 8: Hapus B001 ditolak karena memiliki riwayat peminjaman (error 1451)**

![Skenario 8](screenshots/scenario08.png)

### Modul Peminjaman

**Skenario 9: Halaman Peminjaman menampilkan 12 transaksi (JOIN)**

![Skenario 9](screenshots/scenario09.png)

**Skenario 10: Filter status `dipinjam`**

![Skenario 10](screenshots/scenario10.png)

**Skenario 11: Nadia Putri (A006) meminjam B007, stok B007 turun menjadi 6**

![Skenario 11](screenshots/scenario11.png)

**Skenario 12: Pengembalian B007, status menjadi kembali dan stok kembali 7**

![Skenario 12](screenshots/scenario12.png)

**Skenario 13: B006 (stok 2) dipinjam dua kali, stok menjadi 0 dan hilang dari dropdown**

![Skenario 13](screenshots/scenario13.png)

**Skenario 14: Hapus transaksi B006 yang masih dipinjam, stok B006 bertambah 1**

![Skenario 14](screenshots/scenario14.png)
