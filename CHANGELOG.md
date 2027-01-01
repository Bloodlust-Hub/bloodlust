# Changelog

Format mengikuti [Keep a Changelog](https://keepachangelog.com/). Versi
Hemorva dicatat bersama pasangan versi Blood yang teruji (Bab 37
dokumen arsitektur).

## [Unreleased]

## [0.2.0] - Blood 0.0.29 dan developer experience

- Toolchain terpin ke Blood `0.0.29`. Lockfile diperbarui ke tag `v0.0.29` upstream.
- Contoh authentication disesuaikan dengan `crypto.Error.InvalidKey` dan `jwt.Validation.AudiencePolicy.Contains` dari Blood `0.0.29`.
- Contoh baru `route-groups` membuktikan prefix service `@http.Api(prefix: "/api/v1")` pada Blood `0.0.29`.
- Contoh baru `validation` menunjukkan pola validasi manual terstruktur dengan `422` sebelum state berubah.
- OpenAPI dari derive masih summary-level untuk request dan response schema, sesuai output aktual Blood `0.0.29`.

Pasangan teruji: Hemorva `0.2.0` <-> Blood `0.0.29`.

## [0.1.2] - Default port 4004

- `hemorva.server_config()` sekarang memakai `4004` saat `PORT` tidak disetel, bukan `8080`.
  Migration: aplikasi yang selama ini mengandalkan default lama perlu memasang `PORT` secara eksplisit.
- Contoh hello-world, rest-api, dan middleware sekarang memakai `4004`.
  Contoh authentication tetap memakai port contohnya sendiri (`8081`).
- Tidak ada perubahan API lain dari `0.1.1`.

Pasangan teruji: Hemorva `0.1.2` <-> Blood `0.0.28`.

## [0.1.1] - Dokumentasi dan rilis patch

- Menjelaskan cara kerja package Blood: `blood pkg add` mendaftarkan
  package di `package.blood`, lalu nama package menjadi namespace yang
  dipakai langsung di kode, misalnya `hemorva.CorsApp`. Tidak ada import
  package per file.
- Memperbaiki contoh konsumsi publik agar memakai tag `v0.1.1` pada
  README, website, skill, dan daftar awesome-hemorva.
- Tidak ada perubahan API publik atau perilaku runtime dari `0.1.0`.

Pasangan teruji: Hemorva `0.1.1` <-> Blood `0.0.28`.

## [0.1.0] - Rilis pertama terpakai

- Fondasi HTTP selesai: komposisi `provide`, derived service, layer,
  `DocsApp`, error boundary, `With<T>`, dan query params adalah jalur resmi.
- Middleware bawaan di package inti: CORS (`hemorva.CorsApp`, fail-closed),
  request ID (`hemorva.RequestIdApp`), dan logger per request lewat
  `std.Log` (`hemorva.LoggerApp`); sink dipilih pemakai.
- `hemorva.server_config()` memvalidasi `PORT` dan `DB_PATH` sebelum serve;
  `hemorva.serve_graceful(port)` mendrain request yang sedang jalan saat
  SIGINT/SIGTERM dalam `drain_ms` (default 5000).
- Konsumsi publik diperbaiki: package flat di root repo sehingga
  `blood pkg add github:Hemorva-HQ/hemorva@v0.1.0` jalan tanpa `--path`.
  Konsumen perlu caps `.Env` dan `.Random` untuk helper di atas.
- Contoh middleware ditambahkan; scaffold Tahap 1 `tools/hemorva-create`
  membuat proyek hello-world/rest-api/auth yang langsung bisa di-lock.
- Repo baru `skills` dan `awesome-hemorva` menemani rilis ini.

Pasangan teruji: Hemorva `0.1.0` <-> Blood `0.0.28`.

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
