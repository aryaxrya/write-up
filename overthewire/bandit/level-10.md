# Bandit Level 10

## Tujuan

Mencari kata sandi untuk level 11 yang tersimpan dalam file `data.txt`, yang berisi data yang dikodekan Base64.

## Langkah

1. Salin password yang sudah didapatkan di level 9.
2. Jalankan perintah berikut dan masukkan passwordnya:

   ```bash
   ssh bandit10@bandit.labs.overthewire.org -p 2220
   ```

3. Masukkan perintah `ls` untuk melihat daftar file dan folder saat ini, yaitu `data.txt`.
4. Masukkan perintah `cat data.txt` untuk menampilkan isi filenya.
5. Karena isi file yang tampil di terminal masih dalam format Base64, kita perlu melakukan decode untuk mengembalikan teks Base64 ke bentuk aslinya.
6. Masukkan perintahnya:

   ```bash
   base64 -d data.txt
   ```

7. Password berhasil ditemukan.

## Yang kupelajari

Penggunaan perintah `base64` untuk melakukan encode dengan mengubah teks menjadi format Base64 atau decode (`-d`) dengan mengembalikan teks Base64 ke bentuk aslinya.
