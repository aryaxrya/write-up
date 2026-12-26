# StringsOn

## Tujuan

Menemukan flag asli berformat `REDLIMIT{...}` yang tersimpan di dalam file biner yang sudah di-compile.

## Langkah

1. Download file challenge-nya.
2. Di terminal Linux buat folder khusus StringsOn untuk menempatkan file challenge yang sudah diunduh:

   ```bash
   mkdir -p ~/ctf/redlimit/reverse/stringson
   cd ~/ctf/redlimit/reverse/stringson
   cp "/mnt/c/Users/Hype AMD/Downloads/strings_only" .
   ```

3. Periksa jenis file menggunakan `file strings_only`. Hasil yang muncul dapat diketahui bahwa `strings_only` adalah file eksekusi Linux ELF 64-bit (x86-64), dynamically linked, dan not stripped.
4. Kita lakukan ekstrak teks di dalam biner menggunakan `strings` dan `grep` untuk mencari seluruh rangkaian karakter terbaca yang mengandung awalan format flag (redlimit) tanpa mempedulikan huruf besar/kecil:

   ```bash
   strings strings_only | grep -i redlimit
   ```

   Hasilnya akan menampilkan 4 flag berbeda dengan awalan redlimit.
5. Kita harus menentukan flag aslinya dengan melihat isi dari masing-masing flag, di mana 3 dari 4 flag mengindikasikan flag palsu atau umpan jika diperhatikan, sedangkan 1 flag-nya merupakan flag asli yang isinya sesuai dengan konteks tantangan.
6. Flag berhasil ditemukan.

## Yang kupelajari

Meskipun sebuah program sudah di-compile menjadi biner ELF, string literal yang ditulis langsung di dalam kode sumber tetap dapat dibaca dengan mudah menggunakan perintah `strings`. Dan juga flag umpan yang bisa dibedakan dengan flag asli melalui isinya yang masih bisa dibaca.
