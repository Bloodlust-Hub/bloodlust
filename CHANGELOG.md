# Changelog

Format mengikuti [Keep a Changelog](https://keepachangelog.com/). Versi
Hemorva dicatat bersama pasangan versi Blood yang teruji (Bab 37
dokumen arsitektur).

## [Unreleased]

## [0.0.4] - Konsolidasi fondasi

- Pola komposisi inti dibekukan di catatan internal: service derive,
  layer, `provide`, dan `DocsApp` adalah jalur resmi menuju `0.1.0`.
  Dua kemampuan kecil dibuktikan di package inti: `With<T>` untuk
  status/header dari return value, dan query params (`@http.query_params`)
  yang membedakan nilai hilang dari kosong.
- Hello-world dipindah dari package inti ke `examples/hello-world`;
  package `hemorva` kembali menjadi fasad tipis. Setiap contoh kini
  punya `.env.example` tanpa secret asli dan `README.md` cara jalan.
- Katalog template dan peta repo di dokumen arsitektur diselaraskan
  dengan isi nyata repo (org `Hemorva-HQ`, domain rencana `hemorva.com`).
- Logo B (Split Vessel) diformalkan sebagai aset repo di `docs/brand/`.

Pasangan teruji: Hemorva `0.0.4` <-> Blood `0.0.28`.

## [0.0.3] - Auth dasar

- Contoh `examples/authentication` dipromosikan menjadi rilis fondasi ketiga:
  register/login/me di SQLite, password sebagai hash Argon2id dengan salt
  acak, token JWT HS256 berumur satu jam.
- Perbaikan CI pewaris: job website menunjuk repo yang benar, dan tiga
  `catch` di `verify_password` ditulis ulang dengan error yang dinamai
  agar `blood lint` bersih. Perilaku login tidak berubah.
- Tabel `users` dibuat lewat `sql.migrate` versi 1; pool dinyatakan
  eksplisit (`readers: 2`, `busy_ms: 5_000`).
- Issuer/audience JWT diganti dari `simple-auth` menjadi `hemorva`.
  Token yang diterbitkan sebelum perubahan ini tidak lagi diterima;
  login ulang menerbitkan token baru.
- Hack offset waktu pada penandatanganan token dihapus. Waktu token
  sekarang mengikuti `wall_ns` apa adanya.

Pasangan teruji: Hemorva `0.0.3` <-> Blood `0.0.28`.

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
