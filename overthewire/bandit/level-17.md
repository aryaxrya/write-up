# Bandit Level 17

## Tujuan

Mencari kata sandi untuk level 18, di mana di folder utama (`~`) terdapat 2 file teks yaitu `passwords.old` dan `passwords.new`. Kata sandinya sendiri ada di `passwords.new` dan merupakan satu-satunya baris yang telah diubah dari password lama ke password baru.

## Langkah

1. Masuk ke bandit17 menggunakan kunci yang sudah kita dapat di level 16:

   ```bash
   ssh -i bandit17.key bandit17@bandit.labs.overthewire.org -p 2220
   ```

2. Pastikan kedua file ada di folder saat ini dengan `ls`.
3. Bandingkan isi kedua file menggunakan perintah `diff`:

   ```bash
   diff passwords.old passwords.new
   ```

4. Terminal akan menampilkan satu pasang baris yang berbeda dengan format seperti ini:

   ```text
   42c42
   < teks_lama_di_passwords_old
   ---
   > teks_baru_di_passwords_new
   ```

   Baris yang diawali tanda `>` (berasal dari `passwords.new`) adalah password untuk login ke bandit18.
5. Password berhasil ditemukan.

## Yang kupelajari

Perintah `diff` (difference) yang digunakan untuk membandingkan isi dua file baris demi baris dan hanya menampilkan bagian yang berbeda saja.
