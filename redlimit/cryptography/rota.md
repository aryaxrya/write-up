# ROTA

## Tujuan

Menemukan flag berformat `REDLIMIT{...}` dari file `output.txt` dengan cara membalikkan pergeseran karakter yang mencakup seluruh karakter ASCII yang dapat dicetak (printable ASCII, kode 33–126) menggunakan ROT47.

## Langkah

1. Download file challenge-nya.
2. Di terminal Linux buat folder khusus ROTA untuk menempatkan file challenge yang sudah diunduh:

   ```bash
   mkdir -p ~/ctf/redlimit/crypto/rota
   cd ~/ctf/redlimit/crypto/rota
   ls -lt "/mnt/c/Users/Hype AMD/Downloads" | head
   cp "/mnt/c/Users/Hype AMD/Downloads/output.txt" .
   ```

3. Lihat isi filenya dengan `cat output.txt`. Outputnya akan menampilkan teks acak, berdasarkan deskripsi "memutar SEMUA karakter yang bisa dicetak, termasuk angka dan simbol", tanda kurung kurawal maupun angka ikut tergeser. Ini merupakan ciri khas cipher pergeseran pada rentang 94 karakter printable ASCII dari `!` kode 33 hingga `~` kode 126, atau ROT47.
4. Kita lakukan dekripsi otomatis dengan Python brute force `solve.py`. Script Python-nya dibuat dengan mencoba seluruh 94 kemungkinan pergeseran pada rentang kode ASCII 33 sampai 126 hingga menemukan teks berawalan `REDLIMIT{`:

   ```python
   cipher = open('output.txt').read().strip()

   for shift in range(94):
       plain = ''
       for c in cipher:
           if 33 <= ord(c) <= 126:
               plain += chr(33 + (ord(c) - 33 - shift) % 94)
           else:
               plain += c
       if plain.startswith('REDLIMIT{'):
           print(shift, plain)
   ```

5. Jalankan `python3 solve.py`.
6. Flag berhasil ditemukan.

## Yang kupelajari

1. Perbedaan antara ROT13 dan ROT47: di mana ROT13 hanya memutar 26 huruf alfabet (`A–Z` dan `a–z`) dengan pergeseran 13, sedangkan ROT47 memutar 94 karakter ASCII yang dapat dicetak (kode 33–126, termasuk huruf, angka, dan simbol seperti `{`, `}`, `_`) dengan pergeseran 47.
2. Logika modulo untuk rentang karakter khusus: dengan menggeser basis dari kode ASCII 33 (`!`), menggunakan `% 94`, lalu menambahkan kembali 33, setiap karakter yang didekripsi akan selalu berputar rapi di dalam rentang printable ASCII.
