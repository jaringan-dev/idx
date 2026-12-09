# Catatan progres Vektor Gauss v2

Per 9 Desember 2026, 21.20 WIB. Baca ini dulu saat melanjutkan.

## Posisi sekarang

| Bagian | Status |
|---|---|
| PRD v2 (M1) | **Disetujui** |
| Tahap 0a: baca PDF di Rust | Lulus pada 2 contoh |
| Tahap 0b: akses IDX dari Rust | **Gagal** (403 Cloudflare) |
| Tahap 0c: ukur kecepatan sekarang | Belum; perlu izin SSH baca-saja |
| Tahap 1: scoring broker di Rust | Selesai, setara dengan Python |
| Tahap 2: komponen dan tag di Rust | **Bagian murni selesai** (2.1); `vg-db` dan kesetaraan data asli belum |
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

Yang **belum** ada di Rust, karena membaca database: pemuat KSEI (`_ksei_metrics`, `ksei2_from_rows`), free float,
keterbukaan (`_disclosure_*`), `_broker_metrics`, `_apply_scoring`, dan `_bars`/kalender/IHSG. Nilainya sekarang diisi
pemanggil lewat `Components`.

Tahap 2.2:
1. `vg-db` baca-saja: pemuat di atas, termasuk `ksei2_from_rows` dan `direction2_from_rows` (fungsi murni di Python).
2. Kesetaraan pada >= 20 sesi asli (ekspor data produksi perlu izin lagi).

Sesudahnya tahap 3: `technical/` dan `setup/`, lalu hitung seberapa sering `PRIME` muncul.

## Status GitHub (dicek 9 Desember 2026 malam; ketiganya bersih dan sinkron dengan remote)

| Repo | Status |
|---|---|
| `idx` (publik) | sudah di-push sampai `428900f` |
| `vektor-gauss-idx` | sudah di-push sampai `426189d` (catatan deploy U1) |
| `vektor-gauss-rs` (privat) | punya commit lokal tahap 2.1 yang belum di-push; terakhir di-publish `7051ae4` |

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
