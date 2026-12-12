# Kasira

Aplikasi Android pencatat keuangan dengan tampilan liquid glass hitam emas. Dibuat dengan Kotlin + WebView (UI di HTML, CSS, JavaScript), jalan tanpa internet, dan dibuild lewat GitHub Actions.

## Fitur

**Gratis**
- Catat pemasukan dan pengeluaran, dengan kategori, catatan, dan tanggal
- Saldo, ringkasan bulan ini, dan daftar transaksi terbaru
- Grafik pengeluaran 7 hari terakhir
- Sembunyikan saldo dengan satu ketukan
- Kunci PIN 4 angka (terkunci lagi kalau aplikasi ditinggal lebih dari 15 detik)
- Mode hemat (tanpa blur dan animasi), menyala otomatis di HP berRAM kecil
- Semua data tersimpan di HP dan bisa dipakai offline

**Premium**
- Rincian pengeluaran per kategori (grafik donat)
- Anggaran per kategori dengan peringatan saat pemakaian mencapai 80%
- Cadangan data: salin sebagai teks, pulihkan dengan menempel teks

Coba gratis semua fitur premium selama 7 hari sejak aplikasi pertama dibuka.

## Harga

| Paket | Harga |
|---|---|
| Bulanan | Rp9.000 |
| Tahunan | Rp79.000 (hemat 27%) |
| Seumur hidup | Rp149.000 |

Harga bisa diubah di `PRICE` pada `const CFG` di `index.html`.

## Cara build APK (dari HP)

1. Pastikan repo berisi `Kasira.zip` dan `.github/workflows/main.yml` (isi workflow ada di file `main.yml`).
2. Buka tab **Actions**, pilih **Build Kasira APK**, tekan **Run workflow**.
3. Tunggu sekitar 3 sampai 6 menit sampai centang hijau.
4. Buka run tersebut, turun ke bagian **Artifacts**, unduh **Kasira-APK**, ekstrak, lalu pasang file `.apk`.

Workflow mengekstrak ZIP sendiri, jadi ZIP tidak perlu diekstrak manual. File lain di repo (misalnya `MainActivity.kt` yang terpisah) tidak dipakai dan boleh dihapus.

## Pengaturan (opsional tapi perlu untuk premium)

Di repo: **Settings > Secrets and variables > Actions > New repository secret**. Buat tiga secret:

| Nama | Isi |
|---|---|
| `SUPABASE_URL` | URL project Supabase, contoh `https://xxxx.supabase.co` |
| `SUPABASE_KEY` | anon key project Supabase |
| `WA_NUMBER` | nomor WhatsApp admin, format `62812xxxxxxx` |

Workflow memasukkannya ke aplikasi saat build. Kalau kosong, aplikasi tetap jalan, tapi aktivasi kode premium belum bisa dipakai.

Opsional: taruh gambar QRIS di `app/src/main/assets/qris.png` di dalam ZIP supaya tampil di halaman pembayaran.

## Supabase

Jalankan di SQL Editor:

```sql
create table kasira_codes(
  code text primary key,
  days int not null,
  used_by text,
  used_at timestamptz
);
alter table kasira_codes enable row level security;

create or replace function kasira_redeem(p_code text, p_device text)
returns int language plpgsql security definer as $$
declare d int;
begin
  update kasira_codes set used_by = p_device, used_at = now()
  where code = p_code and used_by is null returning days into d;
  if d is null then raise exception 'invalid'; end if;
  return d;
end $$;
grant execute on function kasira_redeem(text, text) to anon;
```

## Alur jualan premium

1. Pembeli memilih paket di aplikasi, lalu transfer lewat QRIS sesuai nominal yang tampil (harga paket ditambah dua angka unik).
2. Pembeli menekan tombol kirim bukti, WhatsApp terbuka dengan pesan siap kirim.
3. Kamu cek nominal di mutasi rekening. Kalau cocok, buat kode:

```sql
insert into kasira_codes(code, days) values ('KSR-AB12-CD34', 30);
-- bulanan 30, tahunan 365, seumur hidup 36500
```

4. Kirim kodenya ke pembeli. Pembeli memasukkan kode di aplikasi. Kode hanya bisa dipakai sekali.

## Struktur proyek

```
app/src/main/assets/index.html     seluruh tampilan dan logika
app/src/main/java/.../MainActivity.kt   WebView, tombol kembali, salin, buka link
app/src/main/AndroidManifest.xml
app/build.gradle.kts, build.gradle.kts, settings.gradle.kts
.github/workflows/main.yml         build otomatis
```

Package: `com.kasira.app`. Android minimal 8.0 (API 26).

## Batasan versi 1

- Belum ada login akun, jadi premium menempel di HP, bukan di akun.
- Masa coba 7 hari dihitung di HP dan bisa diulang kalau data aplikasi dihapus.
- Cadangan berupa teks, belum sinkron otomatis antar HP.
- Export PDF/Excel dan halaman admin belum ada.
- PIN hanya kunci lokal di aplikasi, bukan enkripsi data.
- APK yang dihasilkan adalah debug. Untuk Play Store perlu build release yang ditandatangani.

## Rencana tahap 2

Login Supabase, sinkron antar HP, export PDF/Excel, halaman admin, pengingat tagihan rutin, dan widget catat cepat.
