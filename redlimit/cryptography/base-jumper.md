# Base Jumper

## Tujuan

Menemukan flag berformat `REDLIMIT{...}` dari file `output.txt` dengan cara mengidentifikasi dan mendekode string yang dienkode sebanyak 15 lapis secara acak menggunakan kombinasi base64, base32, base16, base85, dan ascii85 hingga kembali ke teks aslinya.

## Langkah

1. Download file challenge-nya.
2. Di terminal Linux buat folder khusus Base Jumper untuk menempatkan file challenge yang sudah diunduh:

   ```bash
   mkdir -p ~/ctf/redlimit/crypto/base-jumper
   cd ~/ctf/redlimit/crypto/base-jumper
   ls -lt "/mnt/c/Users/Hype AMD/Downloads" | head
   cp "/mnt/c/Users/Hype AMD/Downloads/output.txt" .
   wc -c output.txt
   ```

3. Karena ukuran file cukup besar (19.736 byte), isi file dicek sebagian saja menggunakan `head` agar terminal tidak dipenuhi teks panjang:

   ```bash
   head -c 200 output.txt; echo
   ```

   Outputnya akan menampilkan karakter yang mencakup huruf, angka, dan banyak simbol seperti `>`, `=`, `<`, `` ` ``, `^`, `$`, `{`, dan `|`. Pola ini merupakan ciri khas encoding berbasis Base85 / Ascii85.
4. Kita lakukan dekode berlapis secara otomatis dengan Python `solve.py`. Sesuai deskripsi tantangan yang menyebutkan encoding dilakukan sebanyak 15 kali secara acak, kita buat script Python dengan pendekatan pencarian rekursif (backtracking / DFS). Pada setiap lapisan, fungsi `candidates()` mendeteksi semua skema encoding yang valid (base16, base32, base64, ascii85, dan base85), lalu fungsi `solve()` mencoba jalur tersebut satu per satu hingga menemukan string yang diawali `REDLIMIT{`:

   ```python
   import base64
   import re

   data = open('output.txt', 'rb').read().strip()

   def candidates(s):
       hasil = []
       teks = s.decode()
       if re.fullmatch(r'[0-9a-fA-F]+', teks) and len(teks) % 2 == 0:
           hasil.append(('base16', bytes.fromhex(teks)))
       if re.fullmatch(r'[A-Z2-7]+={0,6}', teks) and len(teks) % 8 == 0:
           hasil.append(('base32', base64.b32decode(s)))
       if re.fullmatch(r'[A-Za-z0-9+/]+={0,2}', teks) and len(teks) % 4 == 0:
           hasil.append(('base64', base64.b64decode(s, validate=True)))
       if all(33 <= b <= 117 for b in s):
           try:
               hasil.append(('ascii85', base64.a85decode(s)))
           except Exception:
               pass
       try:
           hasil.append(('base85', base64.b85decode(s)))
       except Exception:
           pass
       return hasil

   def solve(s, jalur):
       if s.startswith(b'REDLIMIT{'):
           print(' -> '.join(jalur))
           print(s.decode())
           return True
       if len(jalur) >= 20:
           return False
       for nama, decoded in candidates(s):
           decoded = decoded.strip()
           if decoded and len(decoded) < len(s) and all(33 <= b <= 126 for b in decoded):
               if solve(decoded, jalur + [nama]):
                   return True
       return False

   solve(data, [])
   ```

5. Jalankan `python3 solve.py`.
6. Terminal akan menampilkan 15 lapisan encoding yang sesuai dengan petunjuk soal hingga flag berhasil ditemukan.

## Yang kupelajari

1. Terlebih dahulu memeriksa file besar menggunakan `wc -c` dan `head -c 200` jauh lebih efisien dibanding `cat` saat menghadapi file ciphertext berukuran belasan kilobyte.
2. Perbedaan karakter pada berbagai skema Base:
   - base16 (Hex): `0–9`, `a–f`/`A–F` dengan panjang genap.
   - base32: `A–Z`, `2–7`, padding `=` hingga 6 karakter, panjang kelipatan 8.
   - base64: `A–Z`, `a–z`, `0–9`, `+`, `/`, padding `=` maksimal 2 karakter, panjang kelipatan 4.
   - ascii85: rentang kode ASCII 33–117 (`!` sampai `u`).
   - base85 (RFC 1924): mencakup lebih banyak simbol hingga kode ASCII 126, termasuk karakter seperti `{`, `}`, dan `|`.
3. Keunggulan dari pendekatan rekursif atau backtracking ini adalah saat sebuah string kebetulan lolos validasi lebih dari satu skema encoding, pencarian rekursif dengan validasi tambahan (`len(decoded) < len(s)` dan seluruh karakter berupa printable ASCII) memastikan program tetap bisa mundur dan mencoba kandidat lain jika satu jalur menemui jalan buntu.
4. Kemudian pembatasan kedalaman atau depth limit yang penting untuk menetapkan batas `len(jalur) >= 20` dalam mencegah rekursi berjalan tanpa henti sehingga performa script tetap cepat.
