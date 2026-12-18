# Bandit Level 1

## Tujuan

Mencari kata sandi untuk ke level 2 yang tersimpan dalam sebuah file bernama `-` yang terletak di folder utama.

## Langkah

1. Salin password yang sudah didapatkan di level 0.
2. Jalankan perintah berikut dan masukkan passwordnya:

   ```bash
   ssh bandit1@bandit.labs.overthewire.org -p 2220
   ```

3. Memasukkan perintah `ls` untuk melihat daftar file dan direktori saat ini, yaitu `-`.
4. Memasukkan perintah `cat ./-` untuk melihat seluruh isi file.
5. Password berhasil ditemukan.

## Yang kupelajari

Di Linux, memasukkan `cat -` dianggap sebagai perintah untuk membaca input dari keyboard, sehingga terminal hanya diam menunggu kita mengetik. Solusinya ditambah dengan `./` di depan nama filenya jadi `cat ./-`, karena untuk membaca file bernama `-` yang berada di direktori saat ini, kita harus menentukan path relatifnya.
