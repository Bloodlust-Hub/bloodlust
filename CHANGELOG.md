# Changelog

Format mengikuti [Keep a Changelog](https://keepachangelog.com/). Versi
Hemorva dicatat bersama pasangan versi Blood yang teruji (Bab 37
dokumen arsitektur).

## [Unreleased]

## [0.0.2] - REST CRUD + SQLite

- Contoh `examples/rest-api` dipromosikan menjadi rilis fondasi kedua:
  tabel `products` dibuat lewat migrasi versioned `sql.migrate` (versi 1),
  bukan DDL lepas. Jalankan ulang tidak mengulang migrasi.
- Pool SQLite dinyatakan eksplisit di `main` (`readers: 2`,
  `busy_ms: 5_000`). Kontensi muncul sebagai `sql.Error.Busy` setelah
  batas waktu itu, bukan hang.
- Test rest-api dipindah ke `main_tests.blood` dan diperluas: lifecycle
  CRUD penuh, pemetaan error `404`/`422`, dan idempotensi migrasi.

Pasangan teruji: Hemorva `0.0.2` <-> Blood `0.0.28`.

## [0.0.1] - fondasi

- Workspace satu package (`packages/hemorva`) dengan toolchain terpin.
- Contoh hello-world: service derive, layer, `DocsApp`, `http.serve`.
- Contoh rest-api (CRUD + SQLite) dan authentication (JWT + Argon2id)
  dipindahkan dari eksperimen Phase 0.
- Website kerangka di repo `website` (Cloudflare Pages).

Pasangan teruji: Hemorva `0.0.1` <-> Blood `0.0.28`.
