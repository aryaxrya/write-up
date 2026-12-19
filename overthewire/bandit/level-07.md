# Bandit Level 7

## Tujuan

Mencari kata sandi untuk level 8 yang tersimpan dalam file `data.txt` di sebelah kata `millionth`.

## Langkah

1. Salin password yang sudah didapatkan di level 6.
2. Jalankan perintah berikut dan masukkan passwordnya:

   ```bash
   ssh bandit7@bandit.labs.overthewire.org -p 2220
   ```

3. Masukkan perintah `ls` untuk melihat daftar file dan folder saat ini, yaitu `data.txt`.
4. Karena ada petunjuk dari soal bahwa kata sandinya ada di sebelah kata `millionth`, kita gunakan perintah `grep`.
5. Masukkan perintahnya:

   ```bash
   grep "millionth" data.txt
   ```

6. Password berhasil ditemukan.

## Yang kupelajari

Penggunaan perintah `grep` untuk mencari baris teks yang mengandung kata atau pola tertentu di dalam sebuah file.
