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

Harga diubah di `PRICE` pada `const CFG` di `app/src/main/assets/index.html`.

## Pengaturan

Semua pengaturan ada di `const CFG` pada `index.html`: URL Supabase, kunci publishable, domain email akun (`MAIL`), nomor WhatsApp admin (`WA`), dan harga. Gambar QRIS ada di `app/src/main/assets/qris.jpg`.

Kunci `sb_publishable_...` memang dirancang untuk ada di aplikasi, jadi aman. Semua tabel dikunci dengan RLS dan hanya bisa diakses lewat fungsi di `supabase.sql`. **Jangan pernah** menaruh kunci secret atau service_role di aplikasi atau di repo.

## Supabase

1. Authentication, Providers, Email: aktifkan, dan matikan Confirm email.
2. SQL Editor: jalankan seluruh isi `supabase.sql`.
3. Authentication, Users, Add user: buat akun admin `username@kasira.app` dengan auto confirm.
4. Jalankan bagian nomor 5 di `supabase.sql` untuk menjadikan akun itu admin.

Reset password pengguna (sementara, sebelum dashboard admin ada):

```sql
update auth.users
set encrypted_password = extensions.crypt('PasswordBaru123', extensions.gen_salt('bf'))
where email = 'username@kasira.app';
```

Buat kode aktivasi:

```sql
insert into kasira_codes(code, days, note) values ('KSR-AB12-CD34-EF56', 30, 'nama pembeli');
-- bulanan 30, tahunan 365, seumur hidup 36500
```

Beri premium langsung ke akun:

```sql
insert into kasira_profiles(user_id, premium_until)
select id, now() + interval '30 days' from auth.users where email = 'username@kasira.app'
on conflict (user_id) do update
set premium_until = greatest(now(), coalesce(kasira_profiles.premium_until, now())) + interval '30 days';
```

## Cara build APK (dari HP)

1. Repo berisi `Kasira.zip` dan `.github/workflows/main.yml`.
2. Tab Actions, pilih Build Kasira APK, Run workflow.
3. Tunggu 3 sampai 6 menit sampai centang hijau.
4. Buka run-nya, unduh artifact Kasira-APK, ekstrak, pasang file `.apk`.

Workflow mengekstrak ZIP sendiri. Secret GitHub tidak lagi diperlukan.

## Struktur proyek

```
app/src/main/assets/index.html    tampilan dan logika
app/src/main/assets/qris.jpg      gambar QRIS
app/src/main/java/.../MainActivity.kt
supabase.sql                      tabel dan fungsi Supabase
.github/workflows/main.yml        build otomatis
```

Package: `com.kasira.app`. Android minimal 8.0 (API 26).

## Batasan

- Cadangan data berupa teks, belum sinkron otomatis antar HP.
- Satu orang bisa membuat banyak akun untuk mengulang masa coba.
- Export PDF/Excel belum ada.
- PIN hanya kunci lokal di aplikasi, bukan enkripsi data.
- APK yang dihasilkan adalah debug. Untuk Play Store perlu build release yang ditandatangani.

## Rencana berikutnya

Dashboard admin pribadi, perbaikan animasi dan tampilan, export PDF/Excel, pengingat tagihan rutin, dan widget catat cepat.
