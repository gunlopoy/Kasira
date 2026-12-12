# Kasira

Aplikasi Android pencatat keuangan dengan tampilan liquid glass hitam emas. Kotlin + WebView (UI di HTML, CSS, JavaScript), jalan tanpa internet, akun dan premium lewat Supabase, build lewat GitHub Actions.

## Fitur

**Gratis**
- Catat pemasukan dan pengeluaran dengan kategori, catatan, dan tanggal
- Saldo, ringkasan bulan ini, daftar transaksi terbaru, grafik pengeluaran 7 hari
- Sembunyikan saldo, kunci PIN 4 angka, mode hemat (tanpa blur dan animasi)
- Data tersimpan di HP dan bisa dipakai offline

**Premium**
- Rincian pengeluaran per kategori
- Anggaran per kategori dengan peringatan saat pemakaian mencapai 80%
- Cadangan data berupa teks (salin dan pulihkan)

Coba gratis semua fitur premium selama 7 hari sejak akun dibuat (dihitung di server).

## Login akun

- Daftar dengan nama, username, password, dan konfirmasi password. Masuk dengan username dan password.
- Layar masuk muncul setelah animasi loading. Sekali masuk, aplikasi langsung terbuka di kemudian hari, bahkan tanpa internet, sampai pengguna menekan Keluar.
- Catatan disimpan per akun di HP.
- Di belakang layar, username diubah menjadi `username@kasira.app` untuk Supabase Auth. Tidak ada email yang dikirim.
- Karena emailnya tidak nyata, lupa password direset oleh admin (lihat bagian Supabase).

## Premium dan harga

Premium menempel di akun, jadi ganti HP tidak menghilangkan premium.

| Paket | Harga |
|---|---|
| Bulanan | Rp9.000 |
| Tahunan | Rp79.000 (hemat 27%) |
| Seumur hidup | Rp149.000 |

Alur jualan:
1. Pembeli memilih paket, lalu membayar lewat QRIS sesuai nominal yang tampil (harga paket ditambah dua angka unik).
2. Pembeli menekan tombol WhatsApp. Pesannya sudah berisi nama akun pembeli.
3. Admin mengecek nominal di mutasi, lalu aktifkan premium: tambah hari premium ke akun itu, atau buat kode aktivasi dan kirim ke pembeli.
4. Aplikasi pembeli memperbarui status premium saat dibuka atau lewat tombol Cek status premium.
