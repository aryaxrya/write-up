# Hardcoded Heart

## Tujuan

Menemukan password yang disimpan secara plaintext di dalam file biner, lalu menggunakannya untuk menjalankan program dan mendapatkan flag berformat `REDLIMIT{...}`.

## Langkah

1. Download file challenge-nya.
2. Di terminal Linux buat folder khusus Hardcoded Heart untuk menempatkan file challenge yang sudah diunduh:

   ```bash
   mkdir -p ~/ctf/redlimit/reverse/hardcoded-heart
   cd ~/ctf/redlimit/reverse/hardcoded-heart
   cp "/mnt/c/Users/Hype AMD/Downloads/hardcoded-heart" .
   ```

3. Periksa jenis file menggunakan `file hardcoded-heart`. Hasil yang muncul dapat diketahui bahwa `hardcoded-heart` adalah file eksekusi Linux ELF 64-bit (x86-64), dynamically linked, dan not stripped (nama fungsi dan variabel masih tersimpan).
4. Karena flag-nya dienkripsi kita ekstrak seluruh string dari biner ke dalam file teks: `strings hardcoded-heart > strings.txt`, lalu hitung jumlah barisnya: `wc -l strings.txt`.
5. Cari petunjuk kata kunci menggunakan `grep`:

   ```bash
   grep -inE 'pass|flag|redlimit|correct|wrong|denied|access|enter|masukkan|akses' strings.txt
   ```

   Outputnya akan menampilkan baris yang mengandung kata kunci:

   ```text
   22:Enter password:
   23:Wrong password!
   37:PASSWORD
   38:enc_flag
   ```

6. Karena posisi string dalam segmen `.rodata` biasanya saling berdekatan, kita tampilkan baris ke-18 hingga ke-32 beserta nomor barisnya untuk melihat teks yang berdekatan di memori:

   ```bash
   cat -n strings.txt | sed -n '18,32p'
   ```

   Jika outputnya diperhatikan di baris ke-21 terlihat kandidat password.
7. Kita tambahkan hak akses eksekusi pada file `hardcoded-heart`: `chmod +x hardcoded-heart`.
8. Jalankan filenya `./hardcoded-heart` dan masukkan password-nya.
9. Flag berhasil ditemukan.

## Yang kupelajari

Password hardcoded duduk berdekatan dengan prompt-nya di `.rodata`, dan binary not stripped membocorkan nama variabel seperti `PASSWORD` dan `enc_flag`.
