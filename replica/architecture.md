# Arsitektur KLM Desain (klon fitur Canva Pro)

## Stack (dipertahankan, sudah dipakai pengguna)
| lapisan | pilihan | alasan |
| --- | --- | --- |
| aplikasi | HTML/JS satu halaman + fabric.js 5.3 | sudah berjalan, jalan offline, mudah dibungkus exe/apk |
| simpan | IndexedDB di perangkat | gratis, offline, tanpa server |
| AI | Pollinations (kunci milik pengguna) | sudah terhubung |
| AI di perangkat | U2-Net (hapus latar), inpainting JS (hapus objek) | privasi, tanpa biaya |
| hosting | GitHub Pages + rilis exe/apk via Actions | sudah ada |
| sinkron awan (W3) | Supabase (Auth + Storage + Postgres) | pengguna sudah memakai Supabase |

## Skema
W1–W2: IndexedDB store `kv` (key → value): `designs` (index), `design:<id>`, `brand`, `versions:<id>`, `mytpl`, `fonts`.
W3 (opsional, awan):
```sql
create table designs (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  name text not null default 'Desain tanpa judul',
  width int not null check (width between 16 and 8000),
  height int not null check (height between 16 and 8000),
  doc jsonb not null,
  thumb_path text,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);
create index on designs (user_id, updated_at desc);
alter table designs enable row level security;
create policy own on designs using (auth.uid() = user_id) with check (auth.uid() = user_id);
```

## API
Tidak ada server sendiri. Panggilan luar: Pollinations (teks/gambar), Openverse API publik (foto stok berlisensi CC, tanpa kunci), Google Fonts.

## Bagian rawan
- Migrasi: desain lama (`doc`) harus otomatis jadi desain pertama di beranda.
- Kuota IndexedDB: gambar disimpan sekali (aset ber-id).
- Openverse: batas laju anonim; tampilkan atribusi & lisensi tiap foto.
- Magic Resize: skala proporsional + jepit ke dalam kanvas, bukan penataan ulang sempurna.

## Urutan
- W1 (rilis ini): S01 beranda, S06 Brand Kit, S05 Magic Resize multi-format, crop, efek & teks melengkung, grafik, tabel, QR, S10 buat massal, terjemahkan desain, S08 presentasi, S09 riwayat versi, penghapus objek, foto stok, template sendiri, penggaris/grid.
- W2: Magic Grab, Expand, Edit, Upscaler, mockup.
- W3: sinkron awan Supabase.
