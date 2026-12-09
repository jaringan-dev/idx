# Catatan progres Vektor Gauss v2

Per 9 Desember 2026, 23.30 WIB. Baca ini dulu saat melanjutkan.

## Posisi sekarang

| Bagian | Status |
|---|---|
| PRD v2 (M1) | **Disetujui** |
| Tahap 0a: baca PDF di Rust | Lulus pada 2 contoh |
| Tahap 0b: akses IDX dari Rust | **Gagal** (403 Cloudflare) |
| Tahap 0c: ukur kecepatan sekarang | Belum; perlu izin SSH baca-saja |
| Tahap 1: scoring broker di Rust | Selesai, setara dengan Python |
| Tahap 2: komponen dan tag di Rust | **Selesai** (2.1, 2.2a, 2.2b, 2.2c); `PgSource` belum dijalankan pada database hidup |
| Tahap 3a: `technical/` dan `setup/` di Rust | **Selesai** (kode murni, parameter belum dibekukan) |
| Tahap 3b: hitungan frekuensi A/B/C | **Selesai**, hasil di `V2-FREKUENSI-ABC.md`: B 353 ticker-hari dalam 938 hari (retrospektif, cukup); laju forward 0,38/hari |
| Tahap 3c: pembekuan parameter | **Selesai**: versi 2.0.0 dibekukan (`V2-FREEZE-1.md`, tag `freeze-v2.0.0` di `vektor-gauss-rs`) |
| Tahap 3d: uji tersegel 2025-2026 (retrospektif) | **Selesai, sekali jalan**: `Inconclusive` (B 153 sinyal < 300); `V2-HASIL-UJI-TERSEGEL-1.md` |
| Tahap 4 dan seterusnya | Belum |

## Keputusan yang sudah diambil

- v2 = bandarmologi + analisis teknikal, dengan zona masuk dan trigger.
- Skema database sama; hasil v2 ke skema tambahan `v2`.
- Rilis Rust pertama mencakup semuanya; bagian yang gagal di Rust tetap Python.
- Susunan folder `vg-core` (`V2-RUST-DESIGN.md` bagian 3.1).
- Parameter teknikal sesuai usulan; **belum dibekukan** (dibekukan sesudah hitungan frekuensi A/B/C).
- Produksi Python, ruleset, dan tag tidak disentuh sampai evaluasi forward (15 Februari dan 1 Maret 2027).

## Menunggu jawaban pemilik

0a. **Sesudah uji tersegel:** daftarkan pertanyaan tambahan untuk forward (mis. A dibanding semesta) sebelum data forward masuk? Mulai tahap 4 (perekam harian v2)? Lihat `V2-HASIL-UJI-TERSEGEL-1.md`.

0. **Frekuensi B** (hitungan 938 hari, 10 Desember): retrospektif **cukup** dengan parameter usulan (353 sinyal pada 268 hari), tetapi laju forward hanya 0,38 per hari, jadi 300 sinyal butuh lebih dari 3 tahun. Putuskan: terima, longgarkan, atau syarat forward lain. [Catatan lama:] dalam 210 hari B hanya 66 dari 300. Pilih: perpanjang periode ke 2023 (asal data sudah dicek 10 Desember: backfill dari sumber yang sama, `bpi3` dihitung 21 November, jadi **retrospektif saja**) atau longgarkan parameter. Rincian di `V2-FREKUENSI-ABC.md`.

1. **"IDX tetap Python"?** Usul: ya. Percobaan lanjutan dengan profil browser lain ditolak pengaman Claude Code.

## Langkah berikutnya

**Tahap 2.1 selesai (9 Desember 2026, malam):** `params`, `anomaly` (wash), `components` (bagian turunan harga dari
`_components`) dan `tags` (`_classify`, 40 tag) ada di `vg-core`. Kesetaraan diuji diferensial: `parity/tags_gen.py`
menjalankan kode produksi Python pada 2.500 kasus acak (2.156 saham diperdagangkan), `tests/tags_parity.rs`
membandingkannya; semua tag pernah menyala dan dua mutasi ambang uji tertangkap. Fixture 6 MB tidak di-commit
(`.gitignore`); tanpa file itu test hanya mencetak SKIPPED.

**Tahap 2.2a selesai (9 Desember 2026, malam):** logika murni pemuat sudah di `vg-core`: `ownership/` (KSEI v1 dan
`ksei2_from_rows`), `disclosure/` (`non_market_reason`, arah v1 dan v2), `cohort/metrics.rs` (`_broker_metrics`) dan
`Components::apply_*` (menyalin hasil ke komponen, seperti `compute_day`). `parity/loaders_gen.py` menjalankan fungsi
produksi Python dengan kursor palsu (tanpa database) pada 3.000 kasus; `tests/loaders_parity.rs` membandingkan. Tiga
mutasi uji (ambang scripless, pola keterbukaan, urutan seri broker) tertangkap setelah generator diperbaiki; dua di
antaranya lolos pada percobaan pertama karena kasusnya belum menyentuh batas itu.

Yang **belum** ada di Rust: semua pembacaan database. Dua hal memang SQL, bukan logika murni, jadi ikut `vg-db` apa adanya:
free float (`_free_float`, termasuk cek reset harga referensi) dan hitungan keterbukaan 5/20 hari. Juga `_bars`, kalender,
IHSG, `_share_changes`, dan urutan `compute_day`.

**Tahap 2.2b, kesetaraan pada data asli (9 Desember 2026, malam):** ekspor baca-saja (`parity/export2.sql`, role `vg_ro`,
20 sesi 12 November sampai 9 Desember, 36 MB, disimpan di luar repo) dijalankan lewat jalur murni `vg-core`
(`tests/real_tags.rs`) dan dibandingkan dengan yang disimpan produksi (`signal_components`, `signal_log`).

| Hasil | Angka |
|---|---|
| Saham-sesi dibandingkan | 16.636 (tidak ada selisih keberadaan baris) |
| Sesi 18 November sampai 9 Desember (16 sesi, 13.306 saham-sesi) | **nol selisih** pada 47 kolom dan pada semua tag |
| Sesi 12 sampai 17 November (4 sesi, 3.330 saham-sesi) | selisih di batas pasti broker (`bkr_foreign_net_lo/hi`, `finst_*`, `retail_div_state`), satu `rs_ihsg_20d` (BUVA), dan 88 tag `BROKER2-*` / `FOREIGN-INST2` yang hanya menyala di Rust |

Sebab 4 sesi awal: nilai tersimpan dihitung sebelum ruleset 2026-11-21.1 (commit produksi `d5f0bcd`: broker asing dorman
keluar dari batas pasti; retur memakai reset harga referensi IDX) dan tidak dihitung ulang. Bukti: fungsi produksi
Python pada masukan yang sama menghasilkan angka yang sama dengan Rust pada seluruh 3.330 kasus itu (batas). Yang
belum dibuktikan langsung: bahwa nilai tersimpan memang berasal dari kode sebelum `d5f0bcd`; itu penjelasan yang paling
cocok dengan riwayat commit, bukan hasil uji. `data_flags` tersimpan sebagai `sorted(set(...))`; test menyesuaikan.

Batas uji ini: sebagian logika pemilihan baris (ketersediaan baris KSEI, aturan free float, hitungan keterbukaan)
dikerjakan skrip Python `parity/tags_real.py`, bukan Rust, dan itu belum diuji terpisah; jendela harga mulai 8 Oktober,
jadi cek reset harga referensi untuk free float bulan September tidak lengkap. `aggr_*` tidak dibandingkan (butuh
`done_by_price`, tidak diekspor). Kriteria M2 ("sama pada >= 20 sesi asli") terpenuhi untuk 16 sesi secara persis dan 4
sesi dengan penjelasan di atas.

**Tahap 2.2c, `vg-db` (9 Desember 2026, malam):** crate `vg-db` memuat satu sesi dengan 16 pernyataan SQL (tidak ada yang per
saham), memetakan sel teks ke tipe `vg-core`, dan `vg-core::evaluate_ticker` merakitnya seperti isi loop `compute_day`.
Pemilihan baris yang tadinya di skrip Python (KSEI tersedia, aturan free float, hitungan keterbukaan) kini SQL di
`vg-db`. Diuji pada database nyata, baca-saja: `tests/live_parity.rs` menjalankan SQL yang sama lewat `psql` dan
membandingkan dengan `signal_components` dan `signal_log`: **16 sesi (18 November sampai 9 Desember), 13.306 saham-sesi,
nol selisih** pada 42 kolom, `data_flags`, dan semua tag, termasuk `aggr_*` dan `FLOAT2`. Dua mutasi SQL diuji: umur free
float tertangkap (10 selisih); cabang `month_end + 7` pada KSEI v2 **tidak** tertangkap karena pada data terbaru cabang
`fetched_at` selalu menutupinya (hanya berlaku untuk bulan yang di-backfill).

Batas: jalur `psql` dipakai karena `sshd` VPS memakai `AllowTcpForwarding remote`, sehingga program di laptop tidak bisa
menyambung ke Postgres (saya tidak menyiasatinya). Karena itu `PgSource` (driver `postgres`, protokol simple-query)
lulus kompilasi dan clippy tetapi **belum pernah dijalankan pada database hidup**; itu terjadi saat kode berjalan di VPS
(tahap 6). Sesi 12 sampai 17 November tidak diulang di sini (lihat 2.2b).

**Tahap 3a selesai (9 Desember 2026, dini hari):** `vg-core::technical` (deret harga disesuaikan, EMA20/50, ATR14 teknikal,
lebar Bollinger, squeeze, squeeze_recent, r20/s20, breakout, extension, rasio volume naik/turun, rezim) dan
`vg-core::setup` (keadaan flow, urutan status D.2, zona masuk D.3 dengan fraksi harga, trigger D.4, lengan A/B/C F.1).
Diuji: 26 test dengan angka hitungan tangan dan 600 deret acak terhadap acuan Python polos yang independen
(`parity/ta_gen.py`). Keduanya saya tulis dari teks `V2-ALGORITHMS.md`, jadi menangkap salah-hitung tetapi **tidak** salah
baca spesifikasi.

Hal yang saya putuskan sendiri karena teksnya tidak menentukan (periksa, ubah bila tidak sesuai):
- Persentil ke-10 memakai interpolasi linear (default numpy), pada 60 nilai `bbw20` sesi sebelumnya.
- `squeeze` memakai `<=`; `breakout` memakai `>` (ketat); `trend` UP/DOWN memakai ketidaksamaan ketat.
- "Riwayat minimum 20" untuk `r20`, `s20`, `breakout` dan rasio volume saya baca 20 sesi **sebelum** hari t, jadi butuh
  21 sesi (rasio volume juga butuh close sebelum sesi pertama jendelanya).
- "Indikator wajib" untuk status `UNKNOWN` = `trend`, `atr14_ta`, `extension`, `squeeze_recent`, `breakout`. Akibatnya saham
  dengan riwayat < 150 sesi (EMA50 butuh 3 x 50) selalu `UNKNOWN`/N/A, termasuk untuk status Wash dan Distribution.
- Rezim `BEAR` = indeks di bawah EMA50 **dan** kurang dari separuh saham likuid di atas EMA50-nya; selain Bull dan Bear
  adalah `NEUTRAL` (termasuk tepat 50%).
- `cost3` kosong bila salah satu dari tiga pembeli teratas tidak punya `val` atau `avg_price` positif.
- Volume tidak disesuaikan terhadap aksi korporasi; harga ya.
- D.5 (keluar sesudah trigger) belum dibuat; itu bagian evaluasi (tahap 4).

**Tahap 3b selesai (9 Desember 2026):** ekspor baca-saja 360 sesi (`parity/export3.sql`, 26 MB, di luar repo) dan program
`examples/freq_count.rs`. Hasil lengkap di `V2-FREKUENSI-ABC.md`: A 3.671 ticker-hari, C 757 (bergerombol), **B 66 dalam 210
hari**, kurang dari seperlima syarat 300. Pelonggaran satu angka paling banyak menggandakan B. Koreksi: flow tersimpan ada
sejak 2 Januari 2023 (938 sesi), bukan hanya ~25 sesi; asal data sebelum 2 November 2026 sudah diperiksa: backfill (910 sesi, diambil 27 September sampai 13 November 2026), tidak point-in-time, cakupan 98 sampai 99% nilai transaksi. `TechParams`
(default = usulan) ditambahkan supaya parameter bisa diubah satu per satu dan nanti dibekukan.

**Ditambah 9 Desember 2026:** ekspor 1.100 sesi (`parity/export4.sql`, 73 MB) dan hitungan 938 hari (2023 sampai 2026,
retrospektif): B 353 ticker-hari pada 268 hari dari 149 saham, tersebar antar tahun. Syarat F.2 retrospektif terpenuhi
tanpa melonggarkan. Masalahnya laju forward (0,38/hari): 300 sinyal butuh sekitar 790 hari bursa.

**Studi 2023-2024 (9 Desember 2026):** `broker_levels` diekspor (14,1 juta baris, `~/vg-data/`, di luar repo); 2025+ tersegel. Hasil ukuran di `V2-STUDI-BROKER-2023-2024.md` (tangga top-25 menutup 99,7% nilai, `bpi3` tersimpan = hitungan ulang 100%, `bpi3` adalah indeks harian).

**Studi return 2023-2024 (9 Desember 2026):** `V2-STUDI-RETURN-2023-2024.md`. 7 varian, 14 uji, semua selang memuat 0, p Holm = 1,0; baseline B - C = +0,19% (p 0,55), B - A = 0,00% (p 0,94); semua lengan rugi setelah biaya. Tidak ada alasan mengubah parameter usulan. 2025+ tetap tersegel. Keputusan: bekukan usulan lalu buka 2025-2026 satu kali (disarankan), atau berhenti.

**Opsi A dijalankan (9 Desember 2026, malam):** parameter usulan dibekukan sebagai 2.0.0 (hash manifest `4b5c1a7a...`), aturan keputusan didaftarkan, lalu periode tersegel dibuka satu kali: `Inconclusive` (B 153 sinyal, B-C -0,10% p 0,99; B-A -0,64% p 0,34; semua lengan rugi setelah biaya). Forward dimulai sesudah 9 Desember 2026; perekam harian v2 (tahap 4) belum ada.

Berikutnya: tahap 4 (skema v2 dan perekam harian), D.5, dan keputusan atas pertanyaan tambahan forward.

## Status GitHub (dicek 9 Desember 2026 malam, setelah push tahap 2.1; ketiganya sinkron dengan remote)

| Repo | Status |
|---|---|
| `idx` (publik) | sinkron dengan remote |
| `vektor-gauss-idx` | sudah di-push sampai `426189d` (catatan deploy U1) |
| `vektor-gauss-rs` (privat) | sudah di-push sampai `f8f627c` (tahap 2.1); tahap 2.2a dan 2.2b juga; commit tahap 2.2c baru dibuat |

**U1** (tiga kolom di `/stock`) sudah di-deploy ke VPS 9 Desember pagi.

## Menjalankan ulang

```bash
export PATH="$HOME/.cargo/bin:$PATH"
cd ~/Documents/GitHub/vektor-gauss-rs
cargo test && cargo clippy --all-targets -- -D warnings
```

- Perbandingan dengan Python: `parity/compare.py` dan `spikes/pdf/compare.py` (perlu venv berisi `psycopg` dan
  `pdfplumber`; venv sesi ini ada di folder sementara dan akan hilang, buat baru di luar repo).
- `spikes/idx` butuh `cmake`, `ninja`, `libclang` (bisa dari `pip` di venv), `CMAKE_GENERATOR=Ninja`, `LIBCLANG_PATH`,
  dan `BINDGEN_EXTRA_CLANG_ARGS="-I$(gcc -print-file-name=include)"`.

## Pengingat di luar v2

- Keputusan kuota feed arjum: **9 Desember 2026**; paket berakhir sekitar 17 Desember.

## Dokumen

`V2-PRD.md` (produk) · `V2-ALGORITHMS.md` (rumus) · `V2-RUST-DESIGN.md` (arsitektur, hasil tahap 0) ·
`V2-FREEZE-1.md` (pembekuan 2.0.0) · `V2-HASIL-UJI-TERSEGEL-1.md` · `V2-FREKUENSI-ABC.md` (hitungan frekuensi) · `V2-SPECIFICATION.md` (produksi Python) · `V2-GAP-MATRIX.md` (draf lama vs kode)
