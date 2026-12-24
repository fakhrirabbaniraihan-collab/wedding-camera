RAIHAN & ERLINDA — WEDDING CAMERA
================================

Isi paket:
- index.html : website kamera dan ucapan yang sudah dihubungkan ke project Supabase kamu.
- setup.sql  : SQL untuk membuat tabel, policy, dan bucket (sudah dijalankan menurut percakapan).

FITUR
- Kamera langsung dari website (tidak ada tombol upload dari galeri HP).
- Pratinjau foto, Foto Ulang, dan Simpan Foto.
- Foto masuk ke galeri bersama.
- Nama tamu tersimpan bersama foto dan ucapan.
- Galeri dan ucapan diperbarui otomatis secara berkala.

PENTING
- Website memakai Project URL dan publishable key yang kamu berikan.
- Jangan pernah menaruh service_role key atau secret key di website.
- Website harus dibuka melalui HTTPS agar izin kamera berfungsi.
- Galeri ini bersifat publik: siapa pun yang memiliki tautan dapat melihat foto/ucapan.
- Supabase Free memiliki batas penyimpanan dan transfer data. Pantau penggunaan setelah acara; kapasitas untuk 200 tamu tidak dijamin.
- Foto dikompres menjadi JPEG dan lebar maksimum 1600px untuk membantu menghemat storage.

CARA PASANG KE GITHUB PAGES (dari HP)
1. Ekstrak ZIP ini.
2. Buka repository GitHub yang sudah kamu buat.
3. Tekan Add file > Upload files.
4. Upload file index.html ke halaman utama/root repository (bukan di dalam folder lain).
5. Commit changes.
6. Buka Settings > Pages.
7. Pada Build and deployment, pilih Deploy from a branch.
8. Branch: main, folder: /(root), lalu Save.
9. Tunggu proses selesai. Alamat website biasanya:
   https://USERNAME.github.io/NAMA-REPOSITORY/

TES
- Buka website dari Safari/Chrome.
- Tekan Buka Kamera dan izinkan akses kamera.
- Isi nama, jepret foto, periksa pratinjau, lalu Simpan Foto.
- Coba kirim ucapan.
- Periksa apakah foto dan ucapan muncul di halaman.

Jika muncul error Supabase, kirim screenshot error-nya. Jangan kirim secret/service_role key.
