# Peta fitur: Canva Pro → KLM Desain

Sumber publik saja (halaman harga & Help Center Canva, ulasan pihak ketiga). Tidak ada kode, aset, template, atau API privat Canva yang dipakai. Fitur ditiru, isi tidak.

## Lingkup
- Aplikasi: Canva Pro, versi web (editor desain).
- Irisan: alur inti "buat → sunting → merek → ubah ukuran → ekspor", plus alat AI.
- Untuk: produk yang dijual sendiri (lynk.id), jadi semua aset harus orisinal atau berlisensi terbuka.

## Sumber
| sumber | url |
| --- | --- |
| Harga & bandingkan fitur | https://www.canva.com/pricing/ |
| Halaman Pro | https://www.canva.com/pro/v1/ |
| Help: Pro Lite (CMYK, premium) | https://www.canva.com/help/pro-lite/ |
| Ulasan Pro vs Free | https://www.stylefactoryproductions.com/blog/canva-pro-vs-free |

## Layar
| ID | layar | tujuan | status KLM |
| --- | --- | --- | --- |
| S01 | Beranda (desain terbaru, folder, buat baru) | kelola banyak desain | belum → W1 |
| S02 | Editor | sunting | ada |
| S03 | Panel kiri: Template / Elemen / Teks / Merek / Unggahan / Gambar / Proyek / Aplikasi | sisipkan isi | sebagian |
| S04 | Bilah atas konteks elemen (efek, animasi, posisi) | ubah elemen | ada (panel kanan) |
| S05 | Dialog Ubah ukuran (Magic Resize, salin ke banyak format) | ubah format | sebagian |
| S06 | Brand Kit (logo, warna, font) | konsistensi merek | belum → W1 |
| S07 | Unduh / bagikan | ekspor | ada |
| S08 | Mode presentasi | tayang | belum → W1 |
| S09 | Riwayat versi | pulihkan | belum → W1 |
| S10 | Buat massal (data → banyak desain) | otomasi | belum → W1 |

## Alur
- F01 Buat desain baru dari preset → S01 → S02. Klik: 2.
- F02 Template → ganti teks/foto → unduh. Klik: ±6.
- F03 Terapkan Brand Kit: S06 isi → S02 klik warna/font merek. 
- F04 Magic Resize: S02 → S05 pilih beberapa format → salinan baru per format.
- F05 Buat massal: S10 tempel data → petakan kolom ke teks → N halaman.
- F06 Presentasi: S02 → S08 layar penuh, panah kiri/kanan.

## Model data (perangkat, IndexedDB)
- Design: id, name, W, H, dpi, pages[], anim, thumb, folder, updated_at — keyakinan tinggi.
- Page: json (fabric), dur, trans, thumb.
- BrandKit: colors[], fonts {heading, sub, body}, logos[] (asset id).
- Version: design_id, at, snapshot.
- Template (milik pengguna): name, W, H, pages.

## Tidak bisa ditiru (skip)
Pustaka 141 jt aset & 3,6 jt template (lisensi Canva), kolaborasi real-time (tidak diminta), penjadwal sosmed (butuh API tiap platform), Canva Print (kemitraan).

## Ukuran
10 layar, 6 alur, 5 entitas. Bagian tersulit: beranda multi-desain tanpa merusak data lama, penghapus objek di perangkat, Magic Resize yang menata ulang isi dengan wajar. Ukuran: M.
