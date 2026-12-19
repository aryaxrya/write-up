# Bandit Level 11

## Tujuan

Mencari kata sandi untuk level 12 yang disimpan dalam file `data.txt`, di mana semua huruf kecil (a-z) dan huruf besar (A-Z) telah diputar sebanyak 13 posisi.

## Langkah

1. Salin password yang sudah didapatkan di level 10.
2. Jalankan perintah berikut dan masukkan passwordnya:

   ```bash
   ssh bandit11@bandit.labs.overthewire.org -p 2220
   ```

3. Masukkan perintah `ls` untuk melihat daftar file dan folder saat ini, yaitu `data.txt`.
4. Masukkan perintah `cat data.txt` untuk menampilkan isi filenya.
5. Karena isi file yang tampil di terminal masih disandikan menggunakan ROT13, kita perlu menggabungkan perintah `cat` dan `tr` menggunakan tanda pipe (`|`) untuk mengembalikannya ke teks asli.
6. Masukkan perintahnya:

   ```bash
   cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
   ```

7. Password berhasil ditemukan.

## Yang kupelajari

1. Metode enkripsi sederhana ROT13 atau Rotate by 13 places dengan cara kerja menggeser setiap huruf kecil (a-z) dan huruf besar (A-Z) sebanyak 13 posisi dalam alfabet.
2. Penggunaan perintah `tr 'A-Za-z' 'N-ZA-Mn-za-m'` (translate) yang digabung dengan perintah `cat` menggunakan tanda pipe (`|`) berfungsi untuk mengganti setiap huruf pada rentang pertama dengan huruf di posisi yang sama pada rentang kedua:
   - A-M digeser 13 posisi menjadi N-Z, dan N-Z menjadi A-M.
   - a-m digeser 13 posisi menjadi n-z, dan n-z menjadi a-m.
