# Bandit Level 16

## Tujuan

Mengirimkan kata sandi level saat ini ke port dalam rentang 31000 hingga 32000 untuk memperoleh kredensial level 17.

## Langkah

1. Salin password yang sudah didapatkan di level 15.
2. Jalankan perintah berikut dan masukkan passwordnya:

   ```bash
   ssh bandit16@bandit.labs.overthewire.org -p 2220
   ```

3. Lakukan scan port 31000-32000 menggunakan `nmap` sekaligus deteksi layanan SSL/TLS-nya dengan perintah berikut, `nmap` akan menampilkan beberapa port yang berstatus open:

   ```bash
   nmap -p 31000-32000 -sV localhost
   ```

4. Port yang mendukung SSL/TLS akan tertulis `ssl/echo` atau `ssl/unknown`. Catat nomor-nomor port yang memiliki label `ssl/`.
5. Kirim password bandit16 ke masing-masing port SSL menggunakan `openssl s_client`:

   ```bash
   cat /etc/bandit_pass/bandit16 | openssl s_client -connect localhost:<NOMOR_PORT> -ign_eof -quiet
   ```

6. Jika port tersebut salah, server hanya akan memantulkan kembali password bandit16 yang kita kirim. Jika port tersebut benar, server akan membalas dengan pesan Correct! diikuti oleh kunci SSH private untuk bandit17. Salin dan simpan kunci SSH private bandit17 dari atas sampai bawah.
7. Keluar dari bandit16 dengan `exit`, lalu di folder home `cd ~` buat file baru `nano bandit17.key`, paste kunci tersebut dan simpan.
8. Ubah izinnya dengan `chmod 600 bandit17.key`.
9. Masuk ke bandit17:

   ```bash
   ssh -i bandit17.key bandit17@bandit.labs.overthewire.org -p 2220
   ```

## Yang kupelajari

1. Penggunaan perintah `nmap` (Network Mapper) untuk memindai jaringan dan mencari port dalam rentang tertentu dengan `-p 31000-32000`.
2. Opsi `-sV` (Service Version detection) pada `nmap` yang digunakan untuk memeriksa layanan dan protokol yang berjalan di balik setiap port terbuka, sehingga kita bisa langsung melihat port mana yang menggunakan `ssl/`.
3. Opsi `-quiet` di akhir perintah `openssl` ini untuk menyembunyikan detail informasi sertifikat SSL yang panjang agar output kunci SSH mudah disalin.
