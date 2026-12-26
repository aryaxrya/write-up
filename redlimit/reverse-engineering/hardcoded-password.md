# Hardcoded Password

## Tujuan

Menemukan password admin yang tersimpan secara hardcoded di dalam file biner, lalu menggunakannya untuk menjalankan program dan membuka flag terenkripsi berformat `REDLIMIT{...}`.

## Langkah

1. Download file challenge-nya.
2. Di terminal Linux buat folder khusus Hardcoded Password untuk menempatkan file challenge yang sudah diunduh:

   ```bash
   mkdir -p ~/ctf/redlimit/reverse/hardcoded-password
   cd ~/ctf/redlimit/reverse/hardcoded-password
   cp "/mnt/c/Users/Hype AMD/Downloads/vault" .
   ```

3. Periksa jenis file menggunakan `file vault`. Hasil yang muncul dapat diketahui bahwa `vault` adalah file eksekusi Linux ELF 64-bit (x86-64), dynamically linked, dan stripped (simbol debug dan nama fungsi telah dihapus).
4. Karena flag-nya dienkripsi kita ekstrak seluruh string dari biner ke dalam file teks: `strings vault > strings.txt`, lalu hitung jumlah barisnya: `wc -l strings.txt`.
5. Cari petunjuk kata kunci menggunakan `grep` untuk menyaring baris yang mengandung kata kunci terkait password, flag, atau pesan aplikasi tanpa mempedulikan huruf besar/kecil:

   ```bash
   grep -inE 'pass|flag|redlimit|correct|wrong|denied|access|enter' strings.txt
   ```

   Outputnya akan menampilkan baris yang mengandung kata kunci:

   ```text
   23:GAP-Q@;IMasukkan password admin:
   26:Akses diterima. Flag: %s
   ```

6. Karena posisi string dalam segmen `.rodata` biasanya saling berdekatan, baris 15 sampai 35 ditampilkan lengkap dengan nomor barisnya:

   ```bash
   cat -n strings.txt | sed -n '15,35p'
   ```

   Jika outputnya diperhatikan di baris ke-24 terlihat kandidat password admin.
7. Kita tambahkan hak akses eksekusi pada file `vault`: `chmod +x vault`.
8. Jalankan filenya `./vault` dan masukkan password-nya.
9. Flag berhasil ditemukan.

## Yang kupelajari

1. Penggunaan perintah `grep -inE` untuk menyaring baris yang cocok dengan salah satu pola regex (`-E`), tidak peka huruf besar/kecil (`-i`), dan menampilkan nomor barisnya (`-n`). Dan perintah `sed -n '15,35p'` yang hanya mencetak rentang baris ke-15 hingga ke-35.
2. Biasanya password tidak mengandung kata "pass" atau langsung berada di bawah pola regex tertentu. Dengan kita memeriksa baris-baris di sekitar pesan seperti "Masukkan password admin:" dan "Akses ditolak!", nilai rahasia yang berdekatan di memori dapat langsung ditemukan.
3. Meskipun file biner sudah stripped (nama fungsi dan simbol debug dihapus), string literal seperti pesan teks dan password hardcoded tetap tersimpan jelas dan bisa dibaca dengan `strings`.
