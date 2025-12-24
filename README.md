# 📚 Sistem Perpustakaan SMAN 47 Jakarta
#PENGEMBANGAN SISTEM PERPUSTAKAAN BERBASIS WEB UNTUK MENINGKATKAN EFISIENSI LAYANAN PEMINJAMAN DAN PENGEMBALIAN BUKU DI SMAN 47 JAKARTA#
Aplikasi manajemen perpustakaan sekolah berbasis desktop dengan Python & Tkinter.


	Fitur Utama

- Login Admin - Sistem autentikasi untuk admin perpustakaan
- Input Peminjaman - Catat peminjaman buku dengan pencarian otomatis kode buku
- Lihat Peminjaman - Filter data peminjaman (Semua / Dipinjam / Dikembalikan)
- Pengembalian Buku - Proses pengembalian dengan perhitungan otomatis tanggal jatuh tempo
- Data Siswa - Manajemen data siswa dan kelas
- Data Buku - Manajemen koleksi buku perpustakaan
- Database SQLite - Penyimpanan data lokal yang ringan dan cepat
- Background Custom - Tampilan GUI dengan background gambar

	 Download & Instalasi

	Untuk User (Tanpa Install Python)

#Recommended untuk siswa/staff yang hanya ingin menggunakan aplikasi

1. Download aplikasi:
   - Klik tab [Releases](../../releases) di atas
   - Download file `perpustakaan.exe` (versi terbaru)

2. Jalankan aplikasi:
   - Double-click file `perpustakaan.exe`
   - Aplikasi siap digunakan!

3.	Login:
   - Username: `admin`
   - Password: `admin123`

4. Notes:
   - File database `perpustakaan_final.db` akan otomatis dibuat di folder yang sama
   - Simpan file gambar background (`logo1.jpeg`, `smar47.jpeg`) di folder yang sama untuk tampilan optimal


	Untuk Developer (Jalankan dari Source Code)

Untuk yang ingin modify atau develop lebih lanjut

1. Clone Repository
```bash
git clone https://github.com/username/perpustakaan-sman47.git
cd perpustakaan-sman47
```

2. Install Dependencies
```bash
pip install -r requirements.txt
```

3. Jalankan Aplikasi
```bash
python perpustakaan.py
```
4. Build .exe Sendiri (Opsional)
```bash
pip install pyinstaller
pyinstaller --onefile --windowed perpustakaan.py
```

File `.exe` akan tersimpan di folder `dist/`

Teknologi yang Digunakan Untuk Membuat Aplikasi Ini Sebagai Berikut :

- Python 3.8+ - Bahasa pemrograman utama
- Tkinter - GUI Framework bawaan Python
- SQLite3 - Database management
- **PIL (Pillow) - Image processing untuk background
- **PyInstaller - Packaging menjadi executable

	Struktur Database

Aplikasi menggunakan SQLite dengan struktur tabel:

- `user` - Data admin perpustakaan
- `kelas` - Data kelas siswa
- `siswa` - Data siswa terdaftar
- `buku`- Koleksi buku perpustakaan
- `peminjaman` - Record transaksi peminjaman

	Cara Penggunaan

	1. Input Peminjaman Buku
1. Login sebagai admin
2. Pilih menu "📖 Input Peminjaman"
3. Isi data siswa dan kelas
4. Cari buku dengan kode buku
5. Sistem otomatis set tanggal pengembalian (3 hari)
6. Klik "Simpan Peminjaman"
7. Receipt akan muncul sebagai bukti

	2.Lihat Data Peminjaman
1. Pilih menu "📋 Lihat Peminjaman"
2. Filter berdasarkan status:
   - Semua - Tampilkan semua transaksi
   - Sedang Dipinjam - Buku yang belum dikembalikan
   - Sudah Dikembalikan - History pengembalian

	3. Pengembalian Buku
1. Pilih menu "✅ Pengembalian Buku"
2. Lihat daftar buku yang sedang dipinjam
3. Pilih ID peminjaman
4. Klik "Proses Pengembalian"
5. Status otomatis berubah menjadi "dikembalikan"

	4. Manajemen Data
- Data Siswa: Lihat semua siswa terdaftar beserta kelasnya
- Data Buku: Tambah buku baru atau lihat koleksi

	Catatan Penting

⚠️ Default Login:
- Username: `admin`
- Password: `admin123`
- Segera ganti password setelah instalasi pertama!

💾 	Database:
- File database tersimpan di: `perpustakaan_final.db`
- Backup database secara berkala
- Jangan share database yang berisi data siswa

🖼️ 	File Gambar:
- `logo1.jpeg` - Background halaman login
- `smar47.jpeg` - Background menu utama
- Letakkan file gambar di folder yang sama dengan `.exe`



	Troubleshooting

	Aplikasi tidak bisa dibuka
- Pastikan file gambar (`logo1.jpeg`, `smar47.jpeg`) ada di folder yang sama
- Cek apakah antivirus memblokir aplikasi
- Jalankan sebagai Administrator

	Database error
- Pastikan tidak ada aplikasi lain yang mengakses file `.db`
- Cek permission write di folder aplikasi

	Gambar background tidak muncul
- Pastikan nama file gambar sesuai: `logo1.jpeg` dan `smar47.jpeg`
- Letakkan di folder yang sama dengan aplikasi

Kontribusi Untuk aplikasi ini 

Aplikasi ini dikembangkan oleh Mahasiswa PKM Universitas Pamulang untuk SMAN 47 Jakarta.

Jika ingin berkontribusi:
1. Fork repository ini
2. Buat branch baru (`git checkout -b feature/AmazingFeature`)
3. Commit perubahan (`git commit -m 'Add some AmazingFeature'`)
4. Push ke branch (`git push origin feature/AmazingFeature`)
5. Buat Pull Request


📄 Lisensi

© 2025 SMAN 47 Jakarta  
Created By PKM Universitas Pamulang

🔄 Changelog

Version 1.0.0 (21 Desember 2025)
- Initial release
- ✅ Login system
- ✅ Input & lihat peminjaman
- ✅ Pengembalian buku
- ✅ Manajemen data siswa & buku
- ✅ Database SQLite integration


Jangan lupa star repository ini jika bermanfaat!