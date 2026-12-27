# XOR Locker

## Tujuan

Menemukan flag berformat `REDLIMIT{...}` dari file biner yang menyembunyikan flag menggunakan enkripsi repeating-key XOR (kunci statis berulang) dan tidak pernah mencetak hasil dekodenya ke layar saat dijalankan.

## Langkah

1. Download file challenge-nya.
2. Di terminal Linux buat folder khusus XOR Locker untuk menempatkan file challenge yang sudah diunduh:

   ```bash
   mkdir -p ~/ctf/redlimit/reverse/xor-locker
   cd ~/ctf/redlimit/reverse/xor-locker
   cp "/mnt/c/Users/Hype AMD/Downloads/xor-locker" .
   ```

3. Periksa jenis file menggunakan `file xor-locker`. Hasil yang muncul dapat diketahui bahwa `xor-locker` adalah file eksekusi Linux ELF 64-bit (x86-64), dynamically linked, dan not stripped (nama fungsi dan variabel masih tersimpan).
4. Karena flag-nya dienkripsi kita ekstrak seluruh string dari biner ke dalam file teks: `strings xor-locker > strings.txt`.
5. Cari petunjuk kata kunci menggunakan `grep`: `grep -inE 'pass|flag|redlimit|key|masukkan|akses' strings.txt`. Dari output yang muncul di baris 19 terlihat petunjuk kunci XOR 8 karakter yang diapit penanda `~KEYBEG~` dan `~KEYEND~`.
6. Karena biner berstatus not stripped, tabel simbol dapat dilihat untuk mencari alamat variabel data terenkripsi dan kunci menggunakan:

   ```bash
   nm xor-locker | grep -inE 'flag|key|main|enc|xor'
   ```

   Dari output yang muncul dapat diketahui bahwa variabel `enc_data` berada di alamat `0x4040`, sedangkan `key_data` berada di alamat `0x4070`.
7. Kita lihat isi memori segmen `.data` dengan `objdump` dengan memeriksa raw bytes dari kedua alamat tersebut untuk melihat batas data terenkripsi dan kunci:

   ```bash
   objdump -s --start-address=0x4040 --stop-address=0x4070 xor-locker
   objdump -s --start-address=0x4070 --stop-address=0x4090 xor-locker
   ```

   Dari output keduanya terlihat jelas bahwa `enc_data` dibungkus oleh penanda `~ENCBEG~` dan `~ENCEND~`, sedangkan `key_data` dibungkus oleh `~KEYBEG~` dan `~KEYEND~`.
8. Selanjutnya kita mendekripsi flag dengan Python `solve.py` karena bytes terenkripsi mengandung karakter non-ASCII dan null byte (`0x00`), data diekstrak langsung secara biner dari file `xor-locker` menggunakan penanda (marker) tersebut, lalu di-XOR ulang secara berulang dengan kunci `key`:

   ```python
   data = open('xor-locker', 'rb').read()

   enc = data.split(b'~ENCBEG~')[1].split(b'~ENCEND~')[0]
   key = data.split(b'~KEYBEG~')[1].split(b'~KEYEND~')[0]

   plain = bytes(b ^ key[i % len(key)] for i, b in enumerate(enc))
   print(plain.decode())
   ```

9. Jalankan `python3 solve.py`.
10. Flag berhasil ditemukan.

## Yang kupelajari

1. Analisis statis menggunakan `nm` dan `objdump` ketika data yang dienkripsi tidak bisa dibaca dengan `strings` (karena mengandung null byte `0x00` atau karakter non-ASCII), `nm` dapat digunakan untuk mencari alamat simbol di segmen `.data`, lalu `objdump -s` digunakan untuk membaca isi bytes-nya secara akurat.
2. Repeating-key XOR dengan `key[i % len(key)]`, penanda di binary memudahkan ekstraksi byte, dan flag yang tidak dicetak tetap bisa diambil dari bahan mentahnya.
3. Ekstraksi data biner secara otomatis dengan Python membaca file dalam mode biner (`'rb'`) dan memotong data menggunakan delimiter (`~ENCBEG~...~ENCEND~` dan `~KEYBEG~...~KEYEND~`) membuat script lebih rapi dan bebas dari risiko salah salin hex secara manual.
