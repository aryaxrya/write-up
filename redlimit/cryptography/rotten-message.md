# Rotten Message

## Tujuan

Menemukan flag berformat `REDLIMIT{...}` dari pesan intelijen yang tersadap di dalam file `chall.txt` dengan cara membalikkan pergeseran huruf menggunakan Caesar Cipher (ROT).

## Langkah

1. Download file challenge-nya.
2. Di terminal Linux buat folder khusus Rotten Message untuk menempatkan file challenge yang sudah diunduh:

   ```bash
   mkdir -p ~/ctf/redlimit/crypto/rotten-message
   cd ~/ctf/redlimit/crypto/rotten-message
   ls -lt "/mnt/c/Users/Hype AMD/Downloads" | head
   cp "/mnt/c/Users/Hype AMD/Downloads/chall.txt" .
   ```

3. Lihat isi filenya dengan `cat chall.txt`. Outputnya akan menampilkan teks acak, sesuai petunjuk pada deskripsi "hanya digeser beberapa huruf saja", teks tersebut mempertahankan pola format flag (8 huruf kapital diikuti `{...}` dan angka/underscore tidak berubah). Selisih posisi alfabet antara `Y` ke `R` (atau `L` ke `E`) adalah 7 huruf, yang mengindikasikan teks digeser ke kanan sebanyak 7 langkah.
4. Kita lakukan dekripsi langsung menggunakan perintah `tr` dengan menggeser setiap huruf mundur 7 posisi:

   ```bash
   cat chall.txt | tr 'A-Za-z' 'T-ZA-St-za-s'
   ```

5. Flag berhasil ditemukan.
6. Buat file `solve.py` di folder challenge:

   ```python
   cipher = open('chall.txt').read().strip()

   for shift in range(26):
       plain = ''
       for c in cipher:
           if c.isupper():
               plain += chr((ord(c) - 65 - shift) % 26 + 65)
           elif c.islower():
               plain += chr((ord(c) - 97 - shift) % 26 + 97)
           else:
               plain += c
       if plain.startswith('REDLIMIT{'):
           print(shift, plain)
   ```

7. Jalankan `python3 solve.py`.

## Yang kupelajari

1. Kelemahan klasik Caesar Cipher: karena ruang kuncinya sangat kecil (hanya 25 kemungkinan pergeseran selain 0), cipher ini sangat mudah dipecahkan hanya dengan brute force atau analisis format teks yang diketahui (known-plaintext, seperti awalan `REDLIMIT{`).
2. Operasi modulo pada kode ASCII: dalam Python, kombinasi `ord()`, pengurangan basis alfabet (65 untuk `A` dan 97 untuk `a`), operator modulo `% 26`, serta `chr()` memastikan huruf yang digeser tetap berputar rapi di dalam rentang `A–Z` atau `a–z`.
