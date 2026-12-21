# Bandit Level 15

## Tujuan

Mengirimkan kata sandi level saat ini ke port 30001 di localhost menggunakan enkripsi SSL/TLS (Secure Sockets Layer / Transport Layer Security) untuk memperoleh kata sandi level 16.

## Langkah

1. Salin password yang sudah didapatkan di level 14.
2. Jalankan perintah berikut dan masukkan passwordnya:

   ```bash
   ssh bandit15@bandit.labs.overthewire.org -p 2220
   ```

3. Kirimkan password bandit15 ke port 30001 menggunakan SSL/TLS:

   ```bash
   echo "<password>" | openssl s_client -connect localhost:30001 -ign_eof
   ```

   Bisa juga dengan perintah:

   ```bash
   cat /etc/bandit_pass/bandit15 | openssl s_client -connect localhost:30001 -ign_eof
   ```

4. Password berhasil ditemukan.

## Yang kupelajari

1. Perintah `openssl s_client` sebagai alat bantu baris perintah untuk bertindak sebagai klien SSL/TLS, sehingga kita bisa berkomunikasi dengan server yang menggunakan enkripsi.
2. Penggunaan opsi `-ign_eof` (ignore End-Of-File) di akhir sebagai opsi penting saat menggunakan pipe (`|`) agar koneksi SSL tidak langsung ditutup begitu teks selesai dikirim, sehingga server sempat mengirimkan balasan password bandit16.
