# Split Slip Gaji PDF ke Gambar (PNG/JPEG)

Aplikasi web berbasis browser untuk memecah satu file PDF berisi ratusan slip gaji menjadi file gambar terpisah (**PNG** atau **JPEG**) secara otomatis, lengkap dengan penamaan file sesuai nama masing-masing karyawan.

## Keamanan & Privasi Data
**100% Aman & Privat.** Seluruh proses pembacaan PDF, ekstraksi nama, dan konversi gambar berjalan sepenuhnya di komputer pengguna (*client-side* melalui browser). File PDF slip gaji **tidak pernah diunggah, dikirim, atau disimpan** ke server mana pun.

## Fitur Utama
- **Tanpa Instalasi:** Pemangku kebijakan cukup membuka tautan website di browser (Chrome, Edge, Safari, atau Firefox).
- **Auto-Rename Nama Karyawan:** Otomatis mendeteksi nama karyawan dari teks di dalam slip gaji untuk dijadikan nama file gambar.
- **Pilihan Format Output:** Mendukung format **PNG** (teks lebih tajam) dan **JPEG** (ukuran file lebih ringan).
- **Unduh Sekali Klik:** Seluruh file gambar otomatis dibungkus ke dalam satu file `.zip` agar praktis diunduh.

## Cara Penggunaan
1. Buka tautan aplikasi melalui browser.
2. Klik **Pilih File PDF Slip Gaji**, lalu pilih file PDF yang berisi kumpulan slip gaji karyawan.
3. Pada kolom **Kata Kunci Sebelum Nama Karyawan**, ketikkan label teks yang persis berada sebelum nama karyawan pada slip gaji (contoh: `Nama :` atau `Nama Karyawan :`).
   - *Opsional:* Kosongkan kolom ini jika ingin file dinamai secara berurutan berdasarkan nomor halaman (`Slip_001`, `Slip_002`, dst.).
4. Pilih format gambar yang diinginkan (**PNG** atau **JPEG**).
5. Klik tombol **Proses & Unduh ZIP**, lalu tunggu hingga seluruh halaman selesai diproses.
6. File `Slip_Gaji_Karyawan.zip` akan otomatis terunduh. Ekstrak file tersebut, dan seluruh slip gaji siap dibagikan ke masing-masing pegawai.

## Catatan Teknis
- **Format PDF:** Fitur penamaan otomatis hanya bekerja pada file PDF berbasis teks (teks dapat di-blok/di-copy), bukan PDF hasil *scan* gambar.
- **Nama Kembar:** Jika terdapat karyawan dengan nama yang sama persis, aplikasi akan otomatis menambahkan angka di belakang nama file (contoh: `Budi Santoso_2.png`) agar file tidak saling menimpa.
- **Teknologi:** Dibangun menggunakan HTML/JavaScript murni dengan bantuan pustaka [PDF.js](https://mozilla.github.io/pdf.js/) dan [JSZip](https://stuk.github.io/jszip/).