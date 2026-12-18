# Bandit Level 6

## Tujuan

Mencari kata sandi untuk level 7 yang tersimpan di suatu tempat di server dan memiliki semua ciri berikut:

- Dimiliki oleh pengguna `bandit7`
- Dimiliki oleh grup `bandit6`
- Berukuran 33 byte

## Langkah

1. Salin password yang sudah didapatkan di level 5.
2. Jalankan perintah berikut dan masukkan passwordnya:

   ```bash
   ssh bandit6@bandit.labs.overthewire.org -p 2220
   ```

3. Karena filenya tersebar di suatu tempat di dalam server, kita cari file dari folder root (`/`) menggunakan perintah `find` sesuai ketiga kriteria pada soal:
   - `-type f`
   - `-user bandit7` → dimiliki oleh pengguna `bandit7`
   - `-group bandit6` → dimiliki oleh grup `bandit6`
   - `-size 33c`
   - `2>/dev/null` → menyembunyikan pesan error Permission denied
4. Masukkan perintahnya:

   ```bash
   find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
   ```

5. Terminal akan menampilkan satu baris path file yang cocok, yaitu `/var/lib/dpkg/info/bandit7.password`. Lanjutkan dengan memasukkan perintah `cat /var/lib/dpkg/info/bandit7.password`.
6. Password berhasil ditemukan.

## Yang kupelajari

1. Menambahkan `/` di perintah `find` untuk mencari dari direktori paling atas (seluruh server).
2. Penggunaan opsi `-user` untuk pengguna, `-group` untuk grup, dan `2>/dev/null` di akhir untuk menyembunyikan pesan error Permission denied agar hasil yang benar langsung terlihat jelas.
