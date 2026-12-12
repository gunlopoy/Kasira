# Kasira

Aplikasi pencatat keuangan (WebView). Build: upload semua isi folder ke GitHub, buka tab Actions, jalankan "Build APK", unduh artifact Kasira-APK.

## Yang perlu kamu isi
Di `app/src/main/assets/index.html`, cari `const CFG=`:
- `URL` dan `KEY`: URL project Supabase dan anon key
- `WA`: nomor WhatsApp admin format 62812xxxx
Opsional: taruh gambar QRIS di `app/src/main/assets/qris.png`.

## SQL Supabase (SQL Editor)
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

## Bikin kode untuk pembeli
```sql
insert into kasira_codes(code, days) values ('KSR-AB12-CD34', 30);   -- bulanan
-- tahunan: 365, seumur hidup: 36500
```
Kode sekali pakai. Kirim kodenya ke pembeli setelah pembayaran QRIS cocok.
