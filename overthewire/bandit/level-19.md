# Bandit Level 19

## Tujuan

Mencari kata sandi untuk level 20, untuk mengaksesnya harus menggunakan binary setuid di folder home, dengan dijalankan tanpa argumen untuk mengetahui cara menggunakannya. Kata sandi untuk level ini dapat ditemukan di tempat biasa (`/etc/bandit_pass`), setelah kita menggunakan binary setuid.

## Langkah

1. Salin password yang sudah didapatkan di level 18.
2. Jalankan perintah berikut dan masukkan passwordnya:

   ```bash
   ssh bandit19@bandit.labs.overthewire.org -p 2220
   ```

3. Cek isi folder home untuk melihat nama binary setuid `bandit20-do` dan izin aksesnya `-rwsr-x---` menggunakan `ls -la`.
4. Jalankan binary tanpa argumen untuk melihat cara penggunaannya: `./bandit20-do`
5. Jalankan perintah `cat` melalui `bandit20-do` untuk membaca password bandit20:

   ```bash
   ./bandit20-do cat /etc/bandit_pass/bandit20
   ```

6. Password berhasil ditemukan.

## Yang kupelajari

1. Binary setuid (`s` pada permission `-rwsr-x---`) yang merupakan izin khusus di Linux yang memungkinkan pengguna lain (dalam hal ini bandit19) menjalankan sebuah program dengan hak akses pemilik file tersebut (bandit20).
2. Perintah `cat /etc/bandit_pass/bandit20` yang dititipkan sebagai argumen ke `bandit20-do`. Karena dieksekusi oleh `bandit20-do` dengan hak akses bandit20, jadinya kita diizinkan membaca isi file passwordnya.
