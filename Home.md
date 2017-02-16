# Deskripsi Modul

## Modul Entri

Base URL: http://localhost/EntriJadwalDosen (tentatif, disesuaikan dengan catatan)

### `/`: Lihat Jadwal (dosen yang sedang login)

Isi:

1. Tabel jadwal Senin-Jumat, 8.00-17.00 seperti di XLS
2. Setiap entri jadwal di tabel bisa diklik, akan membuka popup untuk edit
3. Tombol "Tambah" membuka popup untuk menambah
4. Tombol "Export to XLS" untuk mengekspor ke XLS

### `/add`: Tambah Jadwal

Parameter:

* Date/time dalam format `YYYY-MM-DD HH:MM:SS` (SQL format) atau [UNIX Time](https://en.wikipedia.org/wiki/Unix_time)
* Durasi dalam jam
* Jenis
* Label

Fungsi:

* Periksa apakah ada bentrok dengan jadwal lain
* Jika tidak, tambahkan ke db

### `/remove`: Hapus Jadwal

**Pastikan pemilik jadwal adalah user yang login!**

Parameter:

* id jadwal

### `/update`: Update Jadwal

**Pastikan pemilik jadwal adalah user yang login!**

Parameter:

* id jadwal
* Date/time dalam format `YYYY-MM-DD HH:MM:SS` (SQL format) atau [UNIX Time](https://en.wikipedia.org/wiki/Unix_time)
* Durasi dalam jam
* Jenis
* Label

Fungsi:

* Periksa apakah ada bentrok dengan jadwal lain
* Jika tidak, update di db

### `/xls`: Ekspor ke XLS

Fungsi:

* Mengekspor seluruh jadwal ke format XLS

## Modul Lihat

Base URL: http://localhost/LihatJadwalDosen (tentatif, disesuaikan dengan catatan)

### `/`: Menampilkan Seluruh Jadwal Dosen

Isi:

* Jadwal dosen dalam format tabel, dalam _tabbed interface_ (setiap dosen dapat 1 tab)
* Tombol "Ekspor ke XLS" untuk mengekspor jadwal seluruh dosen ke XLS, 1 tab 1 dosen. Nama tab diambil dari nama dosen.

### `/xls`: Ekspor ke XLS

Fungsi:

* Mengekspor seluruh jadwal ke format XLS
