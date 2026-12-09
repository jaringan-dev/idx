# Desain rombak ke Rust (Vektor Gauss v2)

Status: **tahap 1 selesai** (`vg-core` scoring, di folder lokal `vektor-gauss-rs`); tahap lain masih usulan. Ditulis
9 Desember 2026 dari kode `vektor-gauss-idx@1f8c4c8`. Tahap 1: 25 test lulus dan 40.000 kasus acak tanpa beda dengan
Python. Pada data asli 20 sesi (11 November s/d 8 Desember 2026, 18.894 saham-hari) juga tanpa beda. Pengukuran dasar kecepatan (tahap 0) belum dikerjakan.

Sumber kedua adalah catatan "Rancangan Awal Cargo Workspace & Kontrak Struct vg-core (Rust)" di notebook pemilik.
Yang saya terima hanya ringkasannya (nama crate, struct, dan fungsi). Semua yang berasal dari sana ditandai
**[ringkasan]** dan belum dicocokkan dengan dokumen aslinya.

## 1. Tujuan dan cara menilainya

| Alasan pemilik | Dianggap tercapai bila | Keadaan sekarang |
|---|---|---|
| Kode terlalu rumit | Engine, akses data, dan web terpisah per crate; `vg-core` tanpa akses DB dan jaringan | Hitungan dan SQL bercampur di `engine/__init__.py`; `collect.py` 1.772 baris, `__main__.py` 1.625 baris |
| Keandalan | Data kosong bertipe `Option` di `vg-core`; tidak ada pengganti diam-diam dengan 0 | Ada beberapa tempat yang memakai 0 (bagian 5) |
| Kecepatan | Durasi compute EOD dan waktu buka halaman turun terhadap ukuran dasar | **Belum diukur** |
| Memakai Rust | `vg-core` lulus uji kesetaraan | Scoring lulus pada data acak dan 20 sesi asli; tag belum |

**Soal kecepatan:** `compute_day` menjalankan beberapa query **per saham** (bar, perubahan saham, KSEI dua kali,
free float, broker, scoring). Dengan sekitar 960 saham, waktu bisa banyak habis di bolak-balik database, dan itu
tidak hilang hanya karena ganti bahasa. Ini dugaan dari membaca kode, bukan hasil ukur. Ukur dulu (durasi per
langkah dari log run, waktu muat halaman utama dan `/stock`) sebelum menetapkan target. Mengukur di produksi
perlu izin.

## 2. Batas

- Python tetap produksi sampai **paling cepat 1 Maret 2027**.
- Rust hanya **membaca** data. Tidak menulis ke tabel produksi dan tidak memanggil feed tanpa izin.
- Engine Python, ruleset, outcomes2, dan tag tidak diubah.
- Identitas aturan sinyal adalah sha256 atas konstanta dan **teks sumber Python** (`src/vg/ruleset.py`). Engine Rust
  tidak mungkin punya identitas yang sama. Penggantian engine harus dicatat sebagai amandemen di
  `FORWARD-REGISTER.md` dengan bukti kesetaraan, dan diputuskan pemilik.

## 3. Workspace

Lima crate **[ringkasan]**, dipetakan ke kode Python:

| Crate | Isi | Asal Python (`src/vg/`) |
|---|---|---|
| `vg-core` | Hitungan murni: scoring, batas pasti, komponen, klasifikasi tag | `engine/`, `broker_bounds.py`, `disclosure_rules.py` |
| `vg-db` | Query dan tipe baris | `db/`, query yang sekarang ada di `engine/`; skema `db/schema.sql` (45 tabel) |
| `vg-sources` | Pengambilan data | `sources/`, `collect.py`, `arjum_collect.py`, `brokerfull.py`, `tradeflow.py` |
| `vg-cli` | Perintah `vg`, EOD, notifikasi | `__main__.py`, `digest.py`, `telegram.py`, `status.py` |
| `vg-web` | Dashboard | `web/` (39 route) |

Arah ketergantungan: `vg-core` tidak bergantung pada crate lain; `vg-db` dan `vg-sources` bergantung pada `vg-core`;
`vg-cli` dan `vg-web` di atasnya.

**Tidak ikut dipindahkan pada tahap awal:** modul `*_research.py` (sekitar 3.300 baris), `outcomes2.py`,
`forward_eval.py`, dan `opsmcp.py`. Riset dan evaluasi tetap di Python, dan `vg-web` membaca hasil yang mereka simpan.
Evaluator tidak boleh berganti di tengah periode evaluasi.

## 4. Kontrak `vg-core`

### 4.1 Scoring: cocok dengan ringkasan

`score_ticker` (`engine/scoring.py`) memakai empat masukan:

| Masukan Python | Kolom | Struct **[ringkasan]** |
|---|---|---|
| `price_bars` | `value` | `SessionMarketContext` |
| `broker_flows` (`board = 'ALL'`) | `broker_code`, `buy_val`, `sell_val`, `net_val` | `BrokerFlowInput` |
| `broker_levels` | `side`, `broker_code`, `val` | belum jelas: struct tersendiri, misalnya `BrokerLevelInput` |
| `done_by_price` | `board`, `qty`, `buy_aggressor_qty`, `sell_aggressor_qty` | `DoneLevelInput` |

Tangga broker (`broker_levels`) wajib ada di kontrak: BPI dan batas ritel tidak bisa dihitung tanpanya. Keluarannya
empat hasil terpisah (`BandarPower`, `NetBuyerConcentration`, `AggressorRatio`, `RetailDivergence`), masing-masing
`Option`, ditambah alasan mengapa kosong.

`BrokerCategory` **[ringkasan]** perlu membedakan dua klasifikasi yang sekarang hidup berdampingan:

- tanda `side_flag` (`F`/`D`) dari feed, dipakai `_broker_metrics`;
- daftar kode `FOREIGN_BROKERS` / `RETAIL_BROKERS`, dipakai scoring dan batas pasti. Kelompok asing untuk batas
  pasti juga bergantung pada tanggal (`FOREIGN_DORMANT_FROM`).

### 4.2 Tag: butuh jauh lebih banyak

Kalau `evaluate_session` **[ringkasan]** dimaksudkan menghasilkan tag, tiga struct tadi tidak cukup. `_components`
dan `compute_day` juga memakai:

- riwayat 26 hari bursa per saham (harga, volume, arus asing, nilai nego, frekuensi);
- IHSG;
- KSEI bulanan (termasuk aturan jeda publikasi) dan free float;
- keterbukaan informasi (jumlah dan arah);
- perubahan jumlah saham dan `broker_inventory`.

**Keputusan pemilik (9 Desember 2026): `evaluate_session` mencakup scoring saja dulu** (setara `score_ticker`).
Tag (`_components` + `_classify`) menyusul pada tahap 2 sebagai fungsi tersendiri dengan konteks lengkap. Keduanya
murni; semua pembacaan data terjadi di `vg-db`.

## 5. Kesetaraan

Rust dan Python diberi baris masukan yang sama, lalu hasilnya dibandingkan per kolom.

| Jenis | Syarat |
|---|---|
| Bilangan bulat, teks, status, daftar tag | Sama persis |
| Pecahan | Selisih relatif paling besar 1e-9 |
| Kosong | `None` harus berpasangan dengan `None`; 0 tidak dianggap sama |

Dua hal yang harus diputuskan **sebelum** pengujian:

1. **0 pengganti data kosong.** `_Bar.nff_idr` dan `_Bar.foreign_net_shares` mengembalikan 0 bila data hilang;
   `aggressor_ratio` memakai `or 0`; `_broker_metrics` menganggap `net_val` kosong sebagai 0. Kesetaraan menuntut Rust
   menirunya, sedangkan tujuan keandalan menuntut sebaliknya. Usul: tiru dulu, tandai di kode, lalu perbaiki sebagai
   versi aturan baru setelah evaluasi.
2. **Urutan saat nilai seri.** `_ranked` mengurutkan menurut nilai saja, dan query-nya tanpa `ORDER BY`. Bila dua broker
   bernilai sama di batas top-3, `top_buyer` dan `overlap3` bergantung pada urutan baris dari database. Laporan uji
   harus memisahkan kasus seri dari selisih sungguhan.

Kasus uji awal diambil dari `tests/test_scoring.py` (19 test), lalu data asli yang diekspor baca-saja.

## 6. Urutan kerja

| Tahap | Isi | Lulus bila |
|---|---|---|
| 0 | Pasang toolchain, ukur dasar kecepatan | Angka dasar tercatat |
| 1 | `vg-core`: `evaluate_session` (scoring) dan batas pasti | Kasus uji Python lulus di Rust |
| 2 | `vg-core`: komponen dan tag; `vg-db` baca | Kesetaraan pada minimal 20 sesi nyata |
| 3 | `vg-web`, dimulai dari `/stock` | Halaman memuat angka yang sama dengan versi Python |
| 4 | `vg-sources` | Pengambilan IDX dan feed terbukti berjalan (bagian 7) |
| 5 | `vg-cli` dan EOD, berjalan bayangan | Hasil sama dengan produksi selama minimal 20 hari bursa |
| 6 | Penggantian | Keputusan pemilik dan amandemen register, setelah 1 Maret 2027 |

Untuk tahap 5, `scripts/compare_shadow.sh` sudah punya pola membandingkan database utama dengan database bayangan.

## 7. Risiko

| Risiko | Yang harus dibuktikan dulu |
|---|---|
| IDX diblok Cloudflare. Sekarang lolos karena `curl_cffi` meniru TLS Chrome (`sources/idx.py`) | Pustaka Rust pengganti diuji ke IDX dari jaringan yang sama |
| PDF KSEI dan free float dibaca `pdfplumber` (`sources/disclosure_pdf.py`, `freefloat.py`) | Hasil pustaka pengganti sama pada arsip PDF; bila tidak, bagian ini tetap Python |
| Dua basis kode selama berbulan-bulan | Fitur baru dibatasi di Python selama porting |
| ±29.600 baris test Python tidak berpindah otomatis | Tiap crate membawa test sendiri sebelum dinyatakan lulus |
| Kesetaraan hanya pada data contoh | Selalu diulang dengan data asli |

## 8. Keputusan yang masih terbuka

1. **Repo Rust di GitHub.** `vektor-gauss-rs` sudah menjadi repo git lokal (`c8458fb`); belum ada di GitHub.
2. **Pustaka database dan web.** Ringkasan tidak menyebutnya.
3. **Nol pengganti data kosong:** tiru dulu atau langsung diperbaiki (bagian 5).
4. **Perubahan U1** (tiga kolom di `/stock`) belum di-commit: dipakai di Python atau dibatalkan.
5. **Dokumen asli dari notebook:** simpan ke `idx/draft/` supaya bagian bertanda **[ringkasan]** bisa dicocokkan.
