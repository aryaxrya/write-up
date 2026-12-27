# Kentongan

## Tujuan

Menemukan flag berformat `REDLIMIT{...}` dari alat tanda tangan digital DSA pos ronda. Ada dua berkas tergembok, `arsip.enc` dan `brankas.bin`, yang masing-masing hanya bisa dibuka dengan kunci privat pemiliknya, jadi kedua kunci privat itu harus dipulihkan dari tanda tangan yang tersedia.

## Langkah

1. Download file challenge-nya, ada lima file: `arsip.enc`, `brankas.bin`, `buku_jaga.json`, `deskripsi.txt`, dan `kentongan.py`.
2. Di terminal Linux buat folder khusus Kentongan untuk menempatkan file challenge yang sudah diunduh:

   ```bash
   mkdir -p ~/ctf/redlimit/crypto/kentongan
   cd ~/ctf/redlimit/crypto/kentongan
   cp "/mnt/c/Users/Hype AMD/Downloads/arsip.enc" "/mnt/c/Users/Hype AMD/Downloads/brankas.bin" "/mnt/c/Users/Hype AMD/Downloads/buku_jaga.json" "/mnt/c/Users/Hype AMD/Downloads/deskripsi.txt" "/mnt/c/Users/Hype AMD/Downloads/kentongan.py" .
   ls -l
   cat deskripsi.txt
   cat kentongan.py
   ```

3. Dari kode `kentongan.py` dapat diketahui bahwa alatnya adalah tanda tangan DSA biasa dengan grup `(p, q, g)` di `buku_jaga.json`, dengan rumus `r = g^k mod p mod q` dan `s = k^-1 (h + x*r) mod q`, di mana `x` adalah kunci privat dan `k` adalah angka acak sekali pakai (nonce). Ada dua kelemahan yang sengaja ditanam:
   - Alat jaga pos: `k` berikutnya dihitung dari `k` sebelumnya memakai polinomial derajat 5 dengan enam koefisien rahasia `KOEF` yang tidak ikut disalin. Nonce-nya memang tidak pernah berulang, tapi berhubungan secara matematis satu sama lain.
   - Ketua pemuda: fungsi `k_ketua` membuat `k` dari 244 bit acak digeser 12 bit, lalu 12 bit terbawahnya selalu pola tetap `0x7d3`.

   Penyimpanannya memakai AES-GCM dengan kunci turunan HKDF dari kunci privat `x`, label `arsip-ketua` untuk arsip dan `brankas-pos` untuk brankas.
4. Periksa struktur `buku_jaga.json` tanpa mencetak angka raksasanya semua:

   ```bash
   python3 - <<'PY'
   import json, hashlib
   d = json.load(open('buku_jaga.json'))
   print(type(d))
   if isinstance(d, dict):
       for k, v in d.items():
           print(k, type(v), len(v) if hasattr(v, '__len__') else v)
           if isinstance(v, list) and v:
               print('  contoh item:', v[0] if not isinstance(v[0], dict) else list(v[0].keys()))
           elif isinstance(v, dict):
               print('  keys:', list(v.keys()))
   PY
   ```

   Dari output yang muncul dapat diketahui bahwa `P` berisi parameter DSA `p`, `q`, `g`, `y` adalah kunci publiknya, dan `entri` berisi 9 tanda tangan yang masing-masing berisi `no`, `teks`, `r`, dan `s`.
5. Periksa ukuran parameter dan isi entrinya:

   ```bash
   python3 - <<'PY'
   import json, hashlib
   d = json.load(open('buku_jaga.json'))
   P = d['P']
   for nama in ('p', 'q', 'g'):
       v = P[nama]
       print(nama, type(v).__name__, len(str(v)), str(v)[:20])
   print('y', d['y'][:20], '...')
   for e in d['entri']:
       print(e['no'], repr(e['teks'][:40]), 'r', len(str(e['r'])), 's', len(str(e['s'])))
   PY
   ```

   Dari output yang muncul dapat diketahui bahwa `p` 1024-bit, `q` 256-bit, semuanya hex dengan awalan `0x`, dan 9 entri tanda tangan berurutan Senin sampai Jumat dengan `r` dan `s` masing-masing 256-bit.
6. Verifikasi kesembilan tanda tangan itu sah, sekaligus hitung `a_i` dan `b_i` untuk tiap nonce:

   ```bash
   python3 - <<'PY'
   import json, hashlib
   d = json.load(open('buku_jaga.json'))
   p, q, g = (int(d['P'][n], 16) for n in ('p', 'q', 'g'))
   y = int(d['y'], 16)
   print('p bit', p.bit_length(), 'q bit', q.bit_length())

   def hs(teks):
       return int.from_bytes(hashlib.sha256(teks.encode()).digest(), 'big')

   for e in d['entri']:
       r, s = int(e['r'], 16), int(e['s'], 16)
       w = pow(s, -1, q)
       u1 = hs(e['teks']) % q * w % q
       u2 = r * w % q
       ok = pow(g, u1, p) * pow(y, u2, p) % p % q == r
       a = hs(e['teks']) % q * pow(s, -1, q) % q
       b = r * pow(s, -1, q) % q
       print(e['no'], 'sah' if ok else 'TIDAK SAH', 'a', hex(a)[:18], 'b', hex(b)[:18])
   PY
   ```

   Kesembilan tanda tangan sah. Dari persamaan tanda tangan `s*k = h + x*r (mod q)`, setiap nonce bisa ditulis sebagai fungsi linear dari kunci privat yang belum diketahui:

   ```text
   k_i = a_i + b_i*x   (mod q)
   a_i = h_i / s_i
   b_i = r_i / s_i
   ```

   Jadi sembilan nonce itu semuanya ditentukan oleh satu angka `x`. Hubungan polinomial antar-nonce berurutan memberi 8 persamaan:

   ```text
   k_{i+1} = c0*k_i^5 + c1*k_i^4 + c2*k_i^3 + c3*k_i^2 + c4*k_i + c5   (mod q)
   ```

7. Enam koefisien `c0..c5` dieliminasi dengan trik determinan. Ambil 7 dari 8 persamaan, susun jadi matriks 7x7 berisi `[k_i^5, k_i^4, k_i^3, k_i^2, k_i, 1, -k_{i+1}]`, maka determinannya harus nol pada nilai `x` yang benar karena persamaan-persamaan itu punya penyelesaian koefisien yang nyata. Determinan itu sebagai fungsi dari `x` adalah polinomial derajat 16. Koefisien polinomialnya didapat dengan mengevaluasi determinan di 17 titik `x = 0..16` lalu interpolasi, karena 17 titik menentukan polinomial derajat 16 secara unik. Ada 8 cara memilih 7 dari 8 persamaan, jadi didapat 8 polinomial derajat 16 yang semuanya punya akar bersama yaitu `x`. GCD kedelapan polinomial itu menyisakan faktor linear `(x - kunci privat)`. Buat `solve.py`:

   ```python
   import json, hashlib

   d = json.load(open('buku_jaga.json'))
   p, q, g = (int(d['P'][n], 16) for n in ('p', 'q', 'g'))
   y = int(d['y'], 16)

   def hs(teks):
       return int.from_bytes(hashlib.sha256(teks.encode()).digest(), 'big')

   a, b = [], []
   for e in d['entri']:
       r, s = int(e['r'], 16), int(e['s'], 16)
       sinv = pow(s, -1, q)
       a.append(hs(e['teks']) % q * sinv % q)
       b.append(r * sinv % q)

   def det_mod(m):
       m = [row[:] for row in m]
       n = len(m)
       det = 1
       for col in range(n):
           piv = next((r for r in range(col, n) if m[r][col] % q), None)
           if piv is None:
               return 0
           if piv != col:
               m[col], m[piv] = m[piv], m[col]
               det = -det
           det = det * m[col][col] % q
           inv = pow(m[col][col], -1, q)
           for r in range(col + 1, n):
               f = m[r][col] * inv % q
               if f:
                   for c in range(col, n):
                       m[r][c] = (m[r][c] - f * m[col][c]) % q
       return det % q

   def solve_lin(A, yv):
       n = len(yv)
       m = [A[i][:] + [yv[i]] for i in range(n)]
       for col in range(n):
           piv = next(r for r in range(col, n) if m[r][col] % q)
           m[col], m[piv] = m[piv], m[col]
           inv = pow(m[col][col], -1, q)
           m[col] = [v * inv % q for v in m[col]]
           for r in range(n):
               if r != col and m[r][col]:
                   f = m[r][col]
                   m[r] = [(m[r][c] - f * m[col][c]) % q for c in range(n + 1)]
       return [m[i][n] % q for i in range(n)]

   def poly_det(rows):
       vals = []
       for xv in range(17):
           kk = [(a[i] + b[i] * xv) % q for i in range(9)]
           mat = [[pow(kk[i], 5, q), pow(kk[i], 4, q), pow(kk[i], 3, q),
                   pow(kk[i], 2, q), kk[i], 1, (-kk[i + 1]) % q] for i in rows]
           vals.append(det_mod(mat))
       A = [[pow(xv, e, q) for e in range(17)] for xv in range(17)]
       return solve_lin(A, vals)

   def trim(poly):
       poly = [c % q for c in poly]
       while len(poly) > 1 and poly[-1] == 0:
           poly.pop()
       return poly

   def pmod(poly, div):
       poly, div = trim(poly[:]), trim(div)
       inv = pow(div[-1], -1, q)
       while len(poly) >= len(div) and any(poly):
           f = poly[-1] * inv % q
           shift = len(poly) - len(div)
           for i in range(len(div)):
               poly[shift + i] = (poly[shift + i] - f * div[i]) % q
           poly = trim(poly)
       return poly

   def pgcd(poly, div):
       while any(trim(div)):
           poly, div = div, pmod(poly, div)
       return trim(poly)

   g_poly = None
   for omit in range(8):
       rows = [i for i in range(8) if i != omit]
       poly = poly_det(rows)
       g_poly = poly if g_poly is None else pgcd(g_poly, poly)
       print('buang baris', omit, 'derajat gcd sekarang', len(g_poly) - 1)

   x = (-g_poly[0] * pow(g_poly[1], -1, q)) % q
   print('kunci privat ketemu, verifikasi y:', pow(g, x, p) == y)
   open('x_pos.txt', 'w').write(hex(x))
   ```

   Jalankan `python3 solve.py`. Derajat GCD langsung turun sampai 1 dan verifikasi `y` bernilai `True`, jadi kunci privat pos berhasil dipulihkan dan tersimpan di `x_pos.txt`.
8. Buka berkas tergembok memakai fungsi `buka` dari `kentongan.py` sendiri. Library `cryptography` yang dipakai kode alatnya belum terpasang di Kali, jadi pasang dulu paket resminya:

   ```bash
   sudo apt install -y python3-cryptography
   ```

   Lalu coba buka brankasnya dengan kunci pos:

   ```bash
   python3 - <<'PY'
   import kentongan
   x = int(open('x_pos.txt').read(), 16)
   blob = open('brankas.bin', 'rb').read()
   data = kentongan.buka(x, kentongan.L_BRANKAS, blob)
   open('brankas.txt', 'wb').write(data)
   print('panjang isi', len(data))
   print(data[:200])
   PY
   ```

   Hasilnya `InvalidTag`, artinya kunci AES-nya salah, jadi `brankas.bin` bukan digembok kunci pos meski labelnya `brankas-pos`. Urutan rantainya terbalik: kunci pos membuka arsip, dan brankasnya milik ketua pemuda.
9. Buka arsipnya dengan kunci pos dan label arsip:

   ```bash
   python3 - <<'PY'
   import kentongan
   x = int(open('x_pos.txt').read(), 16)
   blob = open('arsip.enc', 'rb').read()
   data = kentongan.buka(x, kentongan.L_ARSIP, blob)
   open('arsip.txt', 'wb').write(data)
   print('panjang isi', len(data))
   print(data[:500])
   PY
   ```

   Arsipnya terbuka, isinya JSON berisi kunci publik ketua pemuda dan daftar tanda tangannya.
10. Periksa jumlah dan keabsahan tanda tangan ketua:

    ```bash
    python3 - <<'PY'
    import json, hashlib
    pos = json.load(open('buku_jaga.json'))
    p, q, g = (int(pos['P'][n], 16) for n in ('p', 'q', 'g'))
    arsip = json.load(open('arsip.txt'))
    print('keys arsip', list(arsip.keys()))
    print('jumlah entri ketua', len(arsip['entri']))
    y = int(arsip['y'], 16)
    def hs(teks):
        return int.from_bytes(hashlib.sha256(teks.encode()).digest(), 'big')
    sah = 0
    for e in arsip['entri']:
        r, s = int(e['r'], 16), int(e['s'], 16)
        w = pow(s, -1, q)
        u1 = hs(e['teks']) % q * w % q
        u2 = r * w % q
        if pow(g, u1, p) * pow(y, u2, p) % p % q == r:
            sah += 1
    print('tanda tangan sah', sah)
    print('q / 2^244 =', q / 2**244)
    PY
    ```

    Ada 26 tanda tangan ketua dan semuanya sah. Setiap tanda tangan membocorkan 12 bit terbawah nonce-nya, jadi total informasi bocornya jauh melebihi 256 bit kunci privatnya.
11. Serang tanda tangan ketua dengan Hidden Number Problem. Dari tiap tanda tangan:

    ```text
    k_i = a_i + b_i*x (mod q),  dengan k_i = 4096*t_i + pola, t_i < 2^244
    t_i = A_i + B_i*x (mod q),  A_i = (a_i - pola)/4096, B_i = b_i/4096
    ```

    `t_i` kecil, hanya sekitar `q/3715`. Digeser ke tengah menjadi `u_i = t_i - 2^243` supaya `|u_i| < 2^243`. Mencari `x` yang membuat 26 hasil itu semuanya kecil sekaligus adalah masalah vektor terpendek di lattice berdimensi 28, dan alat standarnya adalah reduksi lattice LLL. Pasang library-nya dari repo Kali:

    ```bash
    sudo apt install -y python3-fpylll
    python3 -c "import fpylll; print('fpylll siap')"
    ```

12. Bangun lattice-nya di `solve2.py`. Lattice disusun supaya vektor targetnya adalah `(u_1, ..., u_26, x*T, q*T)` dengan `T = 2^244`, jauh lebih pendek dari vektor lattice biasa sehingga ditemukan oleh LLL. Koordinat kedua terakhir menyimpan `x*T`, dari situ `x` dibaca kembali:

    ```python
    import json, hashlib
    from fpylll import IntegerMatrix, LLL

    pos = json.load(open('buku_jaga.json'))
    p, q, g = (int(pos['P'][n], 16) for n in ('p', 'q', 'g'))
    arsip = json.load(open('arsip.txt'))
    y_ketua = int(arsip['y'], 16)
    POLA = 0x7d3
    T = 2**244

    def hs(teks):
        return int.from_bytes(hashlib.sha256(teks.encode()).digest(), 'big')

    A, B = [], []
    inv4096 = pow(4096, -1, q)
    for e in arsip['entri']:
        r, s = int(e['r'], 16), int(e['s'], 16)
        sinv = pow(s, -1, q)
        a = hs(e['teks']) % q * sinv % q
        b = r * sinv % q
        A.append((a - POLA) * inv4096 % q)
        B.append(b * inv4096 % q)

    n = len(A)
    basis = []
    for i in range(n):
        row = [0] * (n + 2)
        row[i] = q * q
        basis.append(row)
    basis.append([q * B[i] for i in range(n)] + [T, 0])
    basis.append([q * (A[i] - T // 2) for i in range(n)] + [0, q * T])

    M = IntegerMatrix.from_matrix(basis)
    LLL.reduction(M)

    for i in range(n + 2):
        row = [M[i, j] for j in range(n + 2)]
        if abs(row[-1]) == q * T:
            x = abs(row[-2]) // T
            print('kandidat dari baris', i, 'verifikasi y ketua:', pow(g, x, p) == y_ketua)
            if pow(g, x, p) == y_ketua:
                open('x_ketua.txt', 'w').write(hex(x))
                print('kunci ketua tersimpan')
    ```

    Jalankan `python3 solve2.py`. Baris-baris kandidat lain adalah kelipatan vektor target sehingga verifikasinya `False`, dan yang benar hanya satu baris dengan verifikasi `True`. Kunci privat ketua berhasil dipulihkan dan tersimpan di `x_ketua.txt`.
13. Terakhir buka brankasnya dengan kunci ketua:

    ```bash
    python3 - <<'PY'
    import kentongan
    x = int(open('x_ketua.txt').read(), 16)
    blob = open('brankas.bin', 'rb').read()
    data = kentongan.buka(x, kentongan.L_BRANKAS, blob)
    print(data.decode())
    PY
    ```

14. Flag berhasil ditemukan.

## Yang kupelajari

1. Nonce DSA yang tidak pernah berulang belum tentu aman. Kalau nonce berikutnya berhubungan secara matematis dengan nonce sebelumnya, misalnya lewat polinomial, kunci privat tetap bisa dipulihkan dari beberapa tanda tangan berurutan.
2. Setiap nonce bisa ditulis sebagai fungsi linear dari kunci privat, `k_i = a_i + b_i*x`, sehingga banyak nonce yang tidak diketahui sebenarnya hanya ditentukan oleh satu angka `x`.
3. Koefisien polinomial yang tidak diketahui bisa dieliminasi memakai determinan: determinan matriks persamaannya harus nol pada `x` yang benar, dan GCD dari polinomial-polinomial determinan itu menyisakan faktor linear berisi kunci privat.
4. Koefisien polinomial bisa didapat tanpa aljabar simbolik dengan mengevaluasi di cukup banyak titik lalu interpolasi, 17 titik untuk polinomial derajat 16.
5. Kebocoran sebagian bit nonce di setiap tanda tangan, di sini 12 bit terbawah yang selalu sama, adalah Hidden Number Problem yang bisa diserang dengan reduksi lattice LLL memakai fpylll, dengan fungsi yang benar `LLL.reduction(M)`.
6. Hasil serangan selalu diverifikasi dengan kunci publik `y = g^x mod p` untuk menyaring kandidat yang benar dari kelipatan vektor target.
7. Label penyimpanan bisa menyesatkan urutan rantai: `brankas.bin` berlabel `brankas-pos` ternyata digembok kunci ketua, dan `arsip.enc` berlabel `arsip-ketua` dibuka kunci pos. `InvalidTag` dari AES-GCM adalah petunjuk bahwa kuncinya salah, bukan datanya rusak.
