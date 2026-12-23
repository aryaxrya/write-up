# Bandit Level 20

## Tujuan

Di folder home milik bandit20 terdapat sebuah program biner setuid bernama `suconnect` yang melakukan hal berikut: program ini membuat koneksi ke localhost pada port yang kita tentukan sebagai argumen baris perintah. Kemudian, program ini membaca satu baris teks dari koneksi dan membandingkannya dengan kata sandi pada level sebelumnya (bandit20). Jika kata sandi benar, program akan mengirimkan kata sandi untuk level 21.

## Langkah

1. Salin password yang sudah didapatkan di level 19.
2. Jalankan perintah berikut dan masukkan passwordnya:

   ```bash
   ssh bandit20@bandit.labs.overthewire.org -p 2220
   ```

3. Pastikan nama binary setuid `suconnect` di folder home dengan `ls -la`.
4. Jalankan listener `nc` di background yang siap mengirimkan password bandit20 begitu ada koneksi masuk:

   ```bash
   echo "<password>" | nc -l -p 12345 &
   ```

5. Jalankan `./suconnect` ke port yang sama (12345):

   ```bash
   ./suconnect 12345
   ```

6. Password berhasil ditemukan.

## Yang kupelajari

1. Cara cepat menjalankan `nc` di background menggunakan `&` dengan satu terminal.
2. Perintah `nc -l -p 12345` setelah pipe, di mana fungsi dari `-l` (listen) untuk mengubah netcat menjadi mode server/pendengar yang menunggu koneksi masuk dan `-p 12345` untuk menentukan nomor port tempat `nc` mendengarkan koneksi.
3. Perintah `&` (ampersand) di paling ujung setelah `nc` untuk menjalankan perintah di background agar kita bisa langsung mengetik perintah `./suconnect` di terminal yang sama tanpa harus menunggu `nc` selesai.
