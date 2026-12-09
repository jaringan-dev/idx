# Catatan progres Vektor Gauss v2

Per 9 Desember 2026, 09.17 WIB. Baca ini dulu saat melanjutkan.

## Posisi sekarang

| Bagian | Status |
|---|---|
| PRD v2 (M1) | **Disetujui** |
| Tahap 0a: baca PDF di Rust | Lulus pada 2 contoh |
| Tahap 0b: akses IDX dari Rust | **Gagal** (403 Cloudflare) |
| Tahap 0c: ukur kecepatan sekarang | Belum; perlu izin SSH baca-saja |
| Tahap 1: scoring broker di Rust | Selesai, setara dengan Python |
| Tahap 2 dan seterusnya | Belum |

## Keputusan yang sudah diambil

- v2 = bandarmologi + analisis teknikal, dengan zona masuk dan trigger.
- Skema database sama; hasil v2 ke skema tambahan `v2`.
- Rilis Rust pertama mencakup semuanya; bagian yang gagal di Rust tetap Python.
- Susunan folder `vg-core` (`V2-RUST-DESIGN.md` bagian 3.1).
- Parameter teknikal sesuai usulan; **belum dibekukan** (dibekukan sesudah hitungan frekuensi A/B/C).
- Produksi Python, ruleset, dan tag tidak disentuh sampai evaluasi forward (15 Februari dan 1 Maret 2027).

## Menunggu jawaban pemilik

1. **"IDX tetap Python"?** Usul: ya. Percobaan lanjutan dengan profil browser lain ditolak pengaman Claude Code.
2. **Push** (daftar di bawah), lewat GitHub Desktop.

## Langkah berikutnya

**Tahap 2: komponen dan tag di Rust.** Urutannya:
1. `params.rs` dan kontrak masukan (riwayat 26 sesi, IHSG, KSEI, free float, keterbukaan).
2. `anomaly/`, `components/`, `tags/` disalin dari `engine._components` dan `engine._classify`, dengan test.
3. `vg-db` baca-saja, lalu kesetaraan pada >= 20 sesi asli (ekspor data produksi perlu izin lagi).

Sesudahnya tahap 3: `technical/` dan `setup/`, lalu hitung seberapa sering `PRIME` muncul.

## Belum di-push

Semua perubahan 9 Desember sudah di-commit di laptop.

| Repo | Isi yang belum ada di GitHub |
|---|---|
| `idx` | desain Rust, PRD, algoritma, catatan ini (di atas `8f6fcd5`) |
| `vektor-gauss-idx` | `edd0ba4` U1 (di atas `1f8c4c8`) |
| `vektor-gauss-rs` | seluruhnya; belum ada repo di GitHub |

- **U1** (tiga kolom di `/stock`) belum di-push dan belum di-deploy. Push lewat GitHub Desktop dulu.
- `idx` publik di GitHub. `vektor-gauss-rs` disarankan privat.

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
