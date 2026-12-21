# Bandit Level 13

## Tujuan

Di level ini, kita tidak diberikan kata sandi teks biasa untuk `bandit14`. Sebagai gantinya, di folder home (`~`) terdapat sebuah kunci SSH pribadi (`sshkey.private`). Tugas kita adalah menggunakan kunci tersebut untuk masuk (ssh) sebagai pengguna `bandit14` ke localhost, lalu membaca kata sandi asli yang tersimpan di `/etc/bandit_pass/bandit14`.

## Langkah

1. Salin password yang sudah didapatkan di level 12.
2. Jalankan perintah berikut dan masukkan passwordnya:

   ```bash
   ssh bandit13@bandit.labs.overthewire.org -p 2220
   ```

3. Cek isi folder home untuk memastikan nama file kunci SSH yang tersedia menggunakan perintah `ls`. Terminal akan menampilkan file bernama `sshkey.private`.
4. Masukkan perintah `cat sshkey.private` untuk melihat isi file dan salin seluruh teksnya mulai dari baris atas sampai bawah.
5. Keluar dari sesi bandit13: `exit`
6. Masuk ke folder home: `cd ~`
7. Buat dan buka file baru untuk menyimpan kunci dengan perintah `nano bandit14.key`. Paste isi kunci yang sudah disalin tadi, simpan dan keluar dari nano: tekan Ctrl+O, lalu Enter, lalu Ctrl+X.
8. Selanjutnya kita harus mengubah izin akses (permission) file kunci dengan perintah `chmod 600 bandit14.key`. Verifikasi dengan `ls -l bandit14.key`, pastikan di bagian kiri tertulis `-rw-------`.
9. Login ke bandit14 dengan kunci tersebut:

   ```bash
   ssh -i bandit14.key bandit14@bandit.labs.overthewire.org -p 2220
   ```

   Jika muncul pertanyaan konfirmasi authenticity, ketik `yes` lalu tekan Enter.
10. Setelah berhasil masuk, prompt berubah menjadi `bandit14@bandit:~$`, baca file passwordnya: `cat /etc/bandit_pass/bandit14`
11. Password berhasil ditemukan.

## Yang kupelajari

1. Penggunaan perintah `nano` untuk membuat dan membuka file baru.
2. Perintah `chmod` untuk mengubah izin akses file kunci (permission) agar SSH mau menggunakan file kunci, sehingga hanya bisa dibaca dan ditulis oleh pemiliknya (`-rw-------`).
3. Penggunaan private key untuk login SSH.
