# XOR Me Once

## Tujuan

Menemukan flag berformat `REDLIMIT{...}` dari file `chall.txt` dengan cara membalikkan operasi single-byte XOR menggunakan brute force terhadap seluruh 256 kemungkinan kunci (0–255).

## Langkah

1. Download file challenge-nya.
2. Di terminal Linux buat folder khusus XOR Me Once untuk menempatkan file challenge yang sudah diunduh:

   ```bash
   mkdir -p ~/ctf/redlimit/crypto/xor-me-once
   cd ~/ctf/redlimit/crypto/xor-me-once
   ls -lt "/mnt/c/Users/Hype AMD/Downloads" | head
   cp "/mnt/c/Users/Hype AMD/Downloads/chall.txt" .
   ```

3. Lihat isi filenya dengan `cat chall.txt`. Outputnya akan menampilkan string acak yang terdiri dari karakter heksadesimal (`0–9` dan `a–f`), menandakan data biner hasil XOR disimpan dalam format Hex. Sesuai deskripsi tantangan, ciphertext hanya di-XOR dengan satu byte kunci sehingga hanya memiliki 256 kemungkinan nilai kunci (0 hingga 255).
4. Kita lakukan dekripsi otomatis dengan Python brute force `solve.py`. Script-nya untuk mengubah string Hex menjadi bytes, mencoba operasi XOR (`^`) dengan setiap kemungkinan kunci dari 0 sampai 255, lalu mencetak hasil yang diawali dengan `REDLIMIT{`:

   ```python
   cipher = bytes.fromhex(open('chall.txt').read().strip())

   for key in range(256):
       plain = bytes(b ^ key for b in cipher)
       if plain.startswith(b'REDLIMIT{'):
           print(key, plain.decode())
   ```

5. Jalankan `python3 solve.py`.
6. Flag berhasil ditemukan.

## Yang kupelajari

1. Sifat XOR yang membalik dirinya sendiri. Kalau plaintext di-XOR dengan kunci jadi ciphertext, maka ciphertext di-XOR kunci yang sama akan kembali jadi plaintext.
2. Konversi Hex ke bytes di Python: operasi bitwise XOR (`^`) bekerja pada nilai integer/byte, bukan string hex mentah. Fungsi `bytes.fromhex()` memudahkan konversi string heksadesimal langsung menjadi urutan byte.
3. Kelemahan single-byte XOR: ruang kunci untuk 1 byte hanya berjumlah 256 kemungkinan (`0x00–0xFF`), sehingga sangat mudah dipecahkan secara instan dengan brute force yang dipadukan dengan pengecekan known-plaintext (`b'REDLIMIT{'`).
