# Bloodlust (Bahasa Indonesia)

Versi bahasa Inggris ada di [`README.md`](README.md). File ini dipertahankan sebagai terjemahan.

Framework HTTP minimalist untuk Blood. Endpoint ditulis sebagai service
`@derive(http.Api)`, perilakunya sebagai `layer`, dan komposisinya lewat
blok `provide`. Server dijalankan dengan `http.serve` dari package `http`
upstream.

Status: `0.0.1` (fondasi). Blood yang dipin: `0.0.28` (`toolchain` di
`workspace.blood`). Crypto dan TLS di Blood masih unaudited pre-alpha;
jangan pakai untuk produksi.

## Quickstart

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version
cd bloodlust
blood test
blood run
```

Server contoh mendengarkan di `127.0.0.1:8080`. Buka
`http://127.0.0.1:8080/docs` untuk docs interaktif (Scalar), dan
`http://127.0.0.1:8080/openapi.json` untuk spesifikasinya.

## Struktur repo

- `packages/bloodlust` — package utama framework.
- `examples/` — contoh yang ikut ter-check di CI.
- `docs/architecture/` — dokumen arsitektur (`technical-architecture.md`).
- `docs/internals/` — catatan kompatibilitas.

## Dokumentasi

Rancangan lengkap, milestone versi, dan kebijakan kompatibilitas ada di
[`docs/architecture/technical-architecture.md`](docs/architecture/technical-architecture.md).
Versi `1.0.0` hanya akan dirilis setelah Blood sendiri mencapai v1 stabil.

## Lisensi

MIT. Lihat [`LICENSE`](LICENSE).