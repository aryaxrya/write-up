# Bandit Level 12

## Tujuan

Mencari kata sandi untuk level 13 yang tersimpan dalam file `data.txt`, yang merupakan hexdump dari file yang telah dikompresi berulang kali.

## Langkah

1. Salin password yang sudah didapatkan di level 11.
2. Jalankan perintah berikut dan masukkan passwordnya:

   ```bash
   ssh bandit12@bandit.labs.overthewire.org -p 2220
   ```

3. Masukkan perintah `ls` untuk melihat daftar file dan folder saat ini, yaitu `data.txt`.
4. File `data.txt` adalah sebuah hexdump dari file biner yang telah dikompresi berulang kali menggunakan kombinasi gzip, bzip2, dan tar. Sesuai instruksi dari soal kita harus bekerja di dalam direktori sementara (`/tmp`) karena direktori home (`~`) tidak mengizinkan kita membuat atau memodifikasi file.
5. Buat folder kerja sementara dengan memasukkan perintah `mktemp -d`.
6. Lalu pindah ke foldernya dengan perintah `cd /tmp/tmp.uzUuyilG5k`.
7. Salin file `data.txt` dari folder home (`~`) ke folder saat ini (`.`) dengan perintah `cp ~/data.txt .` (jangan biarkan folder kosong terlalu lama).
8. Kembalikan hexdump menjadi file biner asli dengan perintah `xxd -r data.txt > data`.
9. Cek tipe file menggunakan perintah `file data`. Di sini kita harus selalu mengecek jenis kompresi file terlebih dahulu agar tahu perintah ekstrak mana yang harus dipakai.
10. Lakukan ekstrak berulang kali sesuai jenis kompresinya menggunakan pola file → ganti nama (`mv`) jika perlu → ekstrak terus-menerus hingga akhirnya muncul tipe ASCII text:
    - Jika hasil `file` adalah gzip compressed data:

      ```bash
      mv data data.gz
      gzip -d data.gz
      ```

    - Jika hasil `file` adalah bzip2 compressed data:

      ```bash
      mv data data.bz2
      bzip2 -d data.bz2
      ```

    - Jika hasil `file` adalah POSIX tar archive:

      ```bash
      tar -xvf data
      ```

    Perhatikan nama file baru yang keluar dari arsip, misalnya `data5.bin`, lalu gunakan nama file baru itu untuk langkah perintah `file` berikutnya dengan melakukan cek tipe dan ekstrak terus-menerus hingga akhirnya muncul tipe ASCII text.
11. Setelah perintah `file <nama_file>` menampilkan ASCII text, lanjutkan dengan memasukkan perintah `cat <nama_file>`.
12. Password berhasil ditemukan.

## Yang kupelajari

1. Penggunaan perintah `mktemp -d` agar mendapat nama folder acak yang unik di `/tmp`.
2. Menyalin data menggunakan perintah `cp`.
3. Penggunaan perintah `xxd -r` (reverse) mengubah teks heksadesimal kembali menjadi file biner mentah.
4. Mengecek tipe file menggunakan perintah `file`.
5. Cara ekstrak berulang kali dengan 3 jenis kompresi:
   - gzip compressed data: `gzip -d data.gz` (`-d` berarti decompress, hasilnya akan kembali bernama `data`)
   - bzip2 compressed data: `bzip2 -d data.bz2`
   - POSIX tar archive: `tar -xvf data` (`-x` ekstrak, `-v` tampilkan nama file yang keluar, `-f` baca dari file)
