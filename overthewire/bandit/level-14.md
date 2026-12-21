# Bandit Level 14

## Tujuan

Mengirimkan kata sandi level saat ini ke port 30000 di localhost untuk memperoleh kata sandi level 15.

## Langkah

1. Salin password yang sudah didapatkan di level 13.
2. Login kembali di bandit14 menggunakan kunci `bandit14.key`:

   ```bash
   ssh -i bandit14.key bandit14@bandit.labs.overthewire.org -p 2220
   ```

3. Kemudian kirim password bandit14 ke port 30000 di localhost:

   ```bash
   echo "<password>" | nc localhost 30000
   ```

   Bisa juga dengan perintah:

   ```bash
   cat /etc/bandit_pass/bandit14 | nc localhost 30000
   ```

4. Password berhasil ditemukan.

## Yang kupelajari

1. Perintah `echo` yang digunakan untuk menampilkan teks password ke output standar agar bisa diteruskan ke perintah berikutnya.
2. Perintah jaringan `nc` (Netcat) untuk membuka koneksi TCP/UDP ke alamat dan port tertentu.
