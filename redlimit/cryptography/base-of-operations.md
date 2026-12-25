# Base of Operations

## Tujuan

Menemukan flag berformat `REDLIMIT{...}` dari file yang diberikan dengan cara mengidentifikasi dan mendekode string yang terenkode secara berlapis menggunakan skema encoding berbasis Base hingga kembali ke teks aslinya.

## Langkah

1. Download file challenge-nya.
2. Di terminal Linux buat folder khusus Base of Operations untuk menempatkan file challenge yang sudah diunduh:

   ```bash
   mkdir -p ~/ctf/redlimit/crypto/base-of-operations
   cd ~/ctf/redlimit/crypto/base-of-operations
   ls -lt "/mnt/c/Users/Hype AMD/Downloads" | head
   cp "/mnt/c/Users/Hype AMD/Downloads/chall.txt" .
   ```

3. Lihat isi filenya dengan `cat chall.txt`. Karakter yang muncul hanya angka `0–9` dan huruf `a–f`, menandakan lapisan pertama adalah Hex (Base16).
4. Lapisan 1: decode Hex (Base16) dengan Python, karena `xxd` belum ada, decode dilakukan menggunakan fungsi bawaan Python `bytes.fromhex()`:

   ```bash
   python3 -c "print(bytes.fromhex(open('chall.txt').read().strip()).decode())"
   ```

   Output karakter yang tampil hanya terdiri dari huruf kapital `A–Z`, angka `2–7`, dan padding `=` di akhir. Ini menandakan lapisan kedua adalah Base32.
5. Lanjut lapisan 2: decode Base32 hasil decode Hex dengan `base64.b32decode()`:

   ```bash
   python3 -c "import base64; s=bytes.fromhex(open('chall.txt').read().strip()); print(base64.b32decode(s).decode())"
   ```

   Output string-nya kini berisi campuran huruf besar, huruf kecil, angka, serta padding `==` di akhir. Ini menandakan lapisan ketiga adalah Base64.
6. Lanjut lapisan 3: decode Base64 hasil Base32 dengan `base64.b64decode()`:

   ```bash
   python3 -c "import base64; s=bytes.fromhex(open('chall.txt').read().strip()); print(base64.b64decode(base64.b32decode(s)).decode())"
   ```

7. Flag berhasil ditemukan.
8. Buat file `solve.py` di folder challenge:

   ```python
   import base64

   s = bytes.fromhex(open('chall.txt').read().strip())
   flag = base64.b64decode(base64.b32decode(s)).decode()
   print(flag)
   ```

9. Jalankan `python3 solve.py`.

## Yang kupelajari

1. Mengenali jenis encoding dari pola karakter:
   - Hex (Base16): hanya menggunakan `0–9` dan `a–f`/`A–F`.
   - Base32: hanya menggunakan huruf kapital `A–Z`, angka `2–7`, dan sering memiliki padding `=` yang lebih banyak.
   - Base64: menggunakan huruf besar/kecil (`A–Z`, `a–z`), angka `0–9`, serta padding `==`.
2. Penggunaan Python saat utilitas Linux tidak tersedia.
3. Membuat dokumentasi dengan script `solve.py`.
