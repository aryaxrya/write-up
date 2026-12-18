# Bandit Level 2

## Tujuan

Mencari kata sandi untuk ke level 3 yang tersimpan dalam sebuah file bernama `--spaces in this filename--` yang terletak di folder utama.

## Langkah

1. Salin password yang sudah didapatkan di level 1.
2. Jalankan perintah berikut dan masukkan passwordnya:

   ```bash
   ssh bandit2@bandit.labs.overthewire.org -p 2220
   ```

3. Memasukkan perintah `ls` untuk melihat daftar file dan direktori saat ini, yaitu `--spaces in this filename--`.
4. Masukkan perintah berikut untuk melihat seluruh isi file:

   ```bash
   cat "./--spaces in this filename--"
   ```

5. Password berhasil ditemukan.

## Yang kupelajari

1. Ketika kita memasukkan perintah `cat --spaces in this filename--`, itu malah menampilkan error karena file diawali tanda `--`, Linux mengira `--spaces` adalah sebuah option/flag perintah, bukan nama file.
2. Dan juga ketika kita memasukkan perintah `cat ./--spaces in this filename--`, malah muncul 4 file berbeda. Itu karena ada spasi, shell menganggapnya sebagai 4 file terpisah (`./--spaces`, `in`, `this`, dan `filename--`).
3. Solusinya adalah kita harus menggabungkan `./` (agar `--` tidak dibaca sebagai opsi) dengan tanda kutip agar spasi dibaca sebagai satu kesatuan nama file: `cat "./--spaces in this filename--"`.
