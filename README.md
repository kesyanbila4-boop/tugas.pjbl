# Aplikasi Pemesanan Makanan - Kasir

## Deskripsi
Aplikasi kasir sederhana untuk memesan makanan, menghitung total, dan diskon.

## Menu
1. Nasi Goreng Spesial - Rp 15000
2. Mie Goreng - Rp 12000
3. Soto Ayam - Rp 10000
4. Es Teh Manis - Rp 8000

## Rumus Perhitungan
Total = Harga x Jumlah Porsi
Jika kode HEMAT, Diskon = Total x 10 / 100
Total Bayar = Total - Diskon

## Cara Menjalankan
g++ kasir.cpp -o kasir.exe
kasir.exe

## Contoh Pengujian
- Pilih 1, Jumlah 2, Kode HEMAT
- Total: 15000 x 2 = 30000
- Diskon: 30000 x 10% = 3000
- Total Bayar: Rp 27000

- Pilih 2, Jumlah 1, Kode -
- Total Bayar: Rp 12000 (tanpa diskon)
