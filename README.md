# Konten MRZ Multi Verse

Repo ini berisi banner carousel yang tampil di halaman Home aplikasi **MRZ Multi Verse**.
Aplikasi membaca `banner.json` dari sini, jadi banner bisa diganti **tanpa update APK**.

Hanya akun `mrz-dico` yang bisa mengubah isi repo ini. Orang lain hanya bisa melihat.

## Cara mengganti / menambah banner

1. Siapkan gambar landscape **16:9** (disarankan 1280 x 720 px, JPG, di bawah 1 MB).
2. Upload gambarnya ke repo ini (tombol **Add file > Upload files**).
3. Edit `banner.json`:
   1. Tambah/ubah baris `{"gambar": "nama-file.jpg", "tautan": ""}`.
   2. `tautan` boleh diisi alamat web (mis. link Instagram/Mayar) agar banner bisa diketuk; kosongkan kalau tidak perlu.
   3. Urutan di daftar = urutan tampil.
   4. `interval_detik` = lama tiap banner tampil (3 sampai 30 detik).
4. Kalau mengganti gambar **dengan nama file yang sama**, naikkan angka `versi` (mis. "1" jadi "2") supaya HP mengunduh ulang.
5. Aplikasi memeriksa banner baru paling lama tiap 3 jam (atau saat aplikasi dibuka ulang).

Maksimal 10 banner.
