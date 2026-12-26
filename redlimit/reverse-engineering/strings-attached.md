# Strings Attached

## Tujuan

Menemukan flag berformat `REDLIMIT{...}` yang nyangkut di dalam file biner yang hanya mencetak "Access Denied.".

## Langkah

1. Download file challenge-nya.
2. Di terminal Linux buat folder khusus Strings Attached untuk menempatkan file challenge yang sudah diunduh:

   ```bash
   mkdir -p ~/ctf/redlimit/reverse/strings-attached
   cd ~/ctf/redlimit/reverse/strings-attached
   cp "/mnt/c/Users/Hype AMD/Downloads/strings-attached" .
   ```

3. Periksa jenis file menggunakan `file strings-attached`. Hasil yang muncul dapat diketahui bahwa `strings-attached` adalah file eksekusi Linux ELF 64-bit (x86-64), dynamically linked, dan not stripped (simbol debug/nama fungsi masih ada).
4. Kita lakukan ekstrak teks di dalam biner menggunakan `strings` dan `grep`. Sesuai petunjuk pada judul dan deskripsi tantangan "flag-nya 'nyangkut' di dalam binary", seluruh rangkaian karakter terbaca di dalam file diekstrak lalu disaring berdasarkan awalan format flag (redlimit) tanpa mempedulikan huruf besar/kecil:

   ```bash
   strings strings-attached | grep -i redlimit
   ```

5. Flag berhasil ditemukan.

## Yang kupelajari

1. Langkah pertama atau Static Analysis sebelum menjalankan program atau membongkar kode mesin dengan decompiler adalah memeriksa jenis file dengan `file` dan mencari teks tersembunyi menggunakan `strings`.
2. Penggunaan perintah `strings strings-attached` untuk mengekstrak dan menampilkan seluruh rangkaian karakter yang dapat dicetak (printable ASCII strings) dari dalam file biner dan perintah `| grep -i redlimit` untuk menyaring output dari `strings` agar hanya menampilkan baris yang mengandung kata redlimit, dengan opsi `-i` (case-insensitive) agar tidak terpengaruh huruf besar atau kecil.
3. Dalam biner ELF string literal yang tidak dienkripsi atau disamarkan dalam kode sumber seperti flag dan yang lainnya akan tersimpan sebagai teks terbaca atau plaintext di dalam file biner hasil kompilasi ELF, sehingga mudah dibaca langsung dari file.
