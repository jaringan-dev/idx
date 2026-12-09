# Catatan progres Vektor Gauss v2

Per 9 Desember 2026, 21.50 WIB. Baca ini dulu saat melanjutkan.

## Posisi sekarang

| Bagian | Status |
|---|---|
| PRD v2 (M1) | **Disetujui** |
| Tahap 0a: baca PDF di Rust | Lulus pada 2 contoh |
| Tahap 0b: akses IDX dari Rust | **Gagal** (403 Cloudflare) |
| Tahap 0c: ukur kecepatan sekarang | Belum; perlu izin SSH baca-saja |
| Tahap 1: scoring broker di Rust | Selesai, setara dengan Python |
| Tahap 2: komponen dan tag di Rust | 2.1 dan logika murni pemuat (2.2a) selesai; `vg-db` dan kesetaraan data asli belum |
| Tahap 3 dan seterusnya | Belum |

## Keputusan yang sudah diambil

- v2 = bandarmologi + analisis teknikal, dengan zona masuk dan trigger.
- Skema database sama; hasil v2 ke skema tambahan `v2`.
- Rilis Rust pertama mencakup semuanya; bagian yang gagal di Rust tetap Python.
- Susunan folder `vg-core` (`V2-RUST-DESIGN.md` bagian 3.1).
- Parameter teknikal sesuai usulan; **belum dibekukan** (dibekukan sesudah hitungan frekuensi A/B/C).
- Produksi Python, ruleset, dan tag tidak disentuh sampai evaluasi forward (15 Februari dan 1 Maret 2027).

## Menunggu jawaban pemilik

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

Tahap 2.2b:
1. `vg-db` baca-saja (driver Postgres, pemuat di atas). Menulis dan menguji ini butuh database; tanpa ekspor produksi
   tidak ada yang bisa dijalankan.
2. Kesetaraan pada >= 20 sesi asli (ekspor data produksi baca-saja **perlu izin pemilik lagi**).

Sesudahnya tahap 3: `technical/` dan `setup/`, lalu hitung seberapa sering `PRIME` muncul.

## Status GitHub (dicek 9 Desember 2026 malam, setelah push tahap 2.1; ketiganya sinkron dengan remote)

| Repo | Status |
|---|---|
| `idx` (publik) | sinkron dengan remote |
| `vektor-gauss-idx` | sudah di-push sampai `426189d` (catatan deploy U1) |
| `vektor-gauss-rs` (privat) | sudah di-push sampai `f8f627c` (tahap 2.1); commit lokal `deeb2d0` (tahap 2.2a) belum di-push |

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

- Keputusan kuota feed arjum: **10 Desember 2026**; paket berakhir sekitar 17 Desember.

## Dokumen

`V2-PRD.md` (produk) · `V2-ALGORITHMS.md` (rumus) · `V2-RUST-DESIGN.md` (arsitektur, hasil tahap 0) ·
`V2-SPECIFICATION.md` (produksi Python) · `V2-GAP-MATRIX.md` (draf lama vs kode)
