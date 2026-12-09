# Hitungan frekuensi lengan A, B, C (F.4 langkah 1)

Dihitung 10 Desember 2026 dari ekspor baca-saja 360 sesi (19 Juni 2025 sampai 9 Desember 2026): 210 hari sinyal
(27 Januari sampai 9 Desember 2026), tiap hari memakai riwayat sampai 250 sesi. Program:
`vektor-gauss-rs/crates/vg-core/examples/freq_count.rs`. **Hanya frekuensi, tanpa return**, supaya parameter masih boleh
diubah (V2-ALGORITHMS F.4). Parameter di sini adalah usulan bagian C dan belum dibekukan.

Arti kolom: A = flow `ACCUMULATING` dan likuid; B = status `PRIME` (flow akumulasi, `squeeze_recent`, `breakout`, tren bukan
turun, likuid); C = teknikal saja (`squeeze_recent`, `breakout`, tren bukan turun, likuid). Flow dibaca dari `bpi3` dan
`bpi_overlap3` yang **tersimpan** di `signal_components`.

## Hasil dengan parameter usulan

Saham diperdagangkan per hari: median 836; punya semua indikator wajib: 820; likuid (>= Rp5 miliar): 190; punya flow
tersimpan: 344.

| Lengan | Total ticker-hari | Rata-rata/hari | Median/hari | Maks/hari | Hari tanpa sinyal |
|---|---|---|---|---|---|
| A (flow saja) | 3.671 | 17,48 | 17 | 36 | 0 dari 210 |
| **B (PRIME)** | **66** | **0,31** | **0** | 4 | **164 dari 210** |
| C (teknikal saja) | 757 | 3,60 | 1 | 31 | 84 dari 210 |
| A dan C bersamaan | 77 | 0,37 | 0 | | 161 dari 210 |

Syarat minimal register (F.2): 300 sinyal dan 60 hari. **B hanya 66 ticker-hari, kurang dari seperlima**, dalam 210 hari ini.

Syarat per syarat, di antara saham likuid yang punya semua indikator (ticker-hari): `squeeze_recent` 8.723, `breakout` 2.241,
keduanya 757, tren bukan turun 22.315, flow akumulasi 3.553.

Status (ticker-hari): N/A 110.723, Wash 4.196, Distribution 8.561, LateMarkup 824, PRIME 66, Watch 6.187, None 46.669.
Rezim (hari): Bull 36, Neutral 33, Bear 141.

Per bulan (A / B / C): Jan 82/0/3 (4 hari), Feb 328/2/8, Mar 308/0/11, Apr 407/9/167, Mei 255/3/30, Jun 273/1/5,
Jul 342/9/156, Agu 364/21/188, Sep 397/15/142, Okt 419/3/20, Nov 372/2/11, Des 124/1/16 (7 hari).

**C bergerombol:** 167 sinyal di April, 156 di Juli, 188 di Agustus, hanya 5 di Juni; maksimum 31 saham dalam satu hari.
Sinyal teknikal muncul bersamaan di banyak saham pada hari-hari tertentu, jadi jumlah pengamatan yang bebas jauh lebih
kecil daripada 757. Selisih berpasangan per hari dengan block bootstrap (F.2) memang dirancang untuk ini, tetapi interval
akan lebar.

## B bila satu angka diubah (hanya hitungan)

| Varian | Ticker-hari B | Rata-rata/hari | Hari dengan >= 1 sinyal | Saham berbeda |
|---|---|---|---|---|
| usulan (persentil 10, 5 hari, breakout 20, likuid 5 M) | 66 | 0,31 | 46 dari 210 | 46 |
| persentil squeeze 20 | 91 | 0,43 | 61 | 58 |
| persentil squeeze 30 | 129 | 0,61 | 79 | 75 |
| `squeeze_recent` 10 hari | 86 | 0,41 | 57 | 57 |
| breakout 10 sesi | 95 | 0,45 | 61 | 58 |
| breakout 15 sesi | 85 | 0,40 | 55 | 51 |
| likuid dari Rp2 M atau Rp1 M | 66 | 0,31 | 46 | 46 |
| tanpa syarat squeeze | 242 | 1,15 | 116 | 108 |
| tanpa syarat breakout | 554 | 2,64 | 159 | 151 |
| persentil 20 + 10 hari | 115 | 0,55 | 72 | 71 |
| persentil 20 + breakout 10 | 133 | 0,63 | 81 | 76 |
| persentil 20 + 10 hari + breakout 10 | 161 | 0,77 | 92 | 86 |

Pelonggaran satu angka yang masuk akal (persentil, jendela) menambah B paling banyak sekitar dua kali lipat dan tidak ada yang
mencapai 300 dalam 210 hari. Hanya membuang satu syarat (squeeze atau breakout) yang mendekati atau melewatinya, tetapi
itu mengubah apa yang diuji (B menjadi mirip A). Syarat likuid tidak mengikat: semua saham dengan flow tersimpan sudah
likuid.

## Apa artinya, dan apa yang belum diketahui

- Dengan parameter usulan, **B terlalu jarang untuk diuji dalam 210 hari**. Aturan PRD (Q2) berkata: longgarkan hanya bila
  frekuensi menunjukkan terlalu jarang. Itu terpenuhi; pelonggaran mana yang dipilih adalah keputusan pemilik.
- Jalan lain selain melonggarkan: memperpanjang periode. `signal_components` menyimpan `bpi3` untuk **938 sesi sejak
  2 Januari 2023** dan `broker_levels` ada sejak tanggal yang sama. Dengan 4,5 kali lebih banyak hari, B usulan kira-kira
  300 ticker-hari (66 x 938/210 = sekitar 295; ekstrapolasi kasar, bukan hasil hitung). **Belum diperiksa:** dari mana
  `broker_levels` sebelum 2 November 2026 berasal. Catatan lama menyebut pengumpulan tangga broker baru mulai 2 November;
  data sebelumnya mungkin isi ulang (backfill) dari sumber lain, dan belum diketahui apakah itu point-in-time. Itu harus
  dicek (kolom `source`, `source_tier`, `fetched_at`) sebelum dipakai untuk uji retrospektif.
- Hitungan ini memakai flow tersimpan; hanya saham yang dikoleksi brokernya (sekitar 344 per hari) punya flow, jadi B hanya
  mungkin untuk saham itu.
- Koreksi catatan lama: `V2-PROGRESS.md` menulis bahwa flow hanya ada untuk "sekitar 25 sesi"; itu salah, lihat di atas.
- `HISTORY_CAP` = 250 sesi adalah pilihan saya: EMA diawali dari rata-rata N pertama jendela, jadi hasilnya bergantung pada
  awal jendela. Perlu ditetapkan di spesifikasi saat dibekukan.

## Keputusan yang dibutuhkan (F.4 langkah 1 sampai 2)

1. Tetap dengan parameter usulan lalu memperpanjang periode ke 2023 (setelah asal data flow dicek), atau melonggarkan satu atau lebih angka di atas?
2. Bila melonggarkan: angka mana? (Tabel di atas hanya hitungan; tidak ada return yang dilihat.)
3. Baru sesudah itu parameter dibekukan (nomor versi + hash) dan dicatat sebagai amandemen register.
