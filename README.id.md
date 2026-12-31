# Hemorva (Bahasa Indonesia)

Versi bahasa Inggris ada di [`README.md`](README.md). File ini dipertahankan sebagai terjemahan.

Framework HTTP minimalist untuk Blood. Endpoint ditulis sebagai service
`@derive(http.Api)`, perilakunya sebagai `layer`, dan komposisinya lewat
blok `provide`. Server dijalankan dengan `http.serve` dari package `http`
upstream.

Status: `0.1.1`. Blood yang dipin: `0.0.28` (`toolchain` di
`workspace.blood`). Crypto dan TLS di Blood masih unaudited pre-alpha;
jangan pakai untuk produksi.

## Pakai dari proyekmu sendiri

Mulai dari proyek Blood kosong, lalu tambahkan Hemorva sebagai package.
Repo framework adalah sumber package-nya; jangan clone repo ini sebagai
basis aplikasimu.

```sh
blood new my-api --name my_api
cd my-api
blood pkg add github:Hemorva-HQ/hemorva@v0.1.1
```

Pakai tag rilis yang persis. Di Blood `0.0.28`, `@latest` bukan alias
yang bergerak: ia dicari sebagai tag literal `latest` dan gagal kalau
repo tidak punya tag itu.

`blood pkg add` mendaftarkan framework di `package.blood`. Blood tidak
punya import package per file seperti `import { Hono } from "hono"` atau
blok import ala Go. Nama package menjadi namespace-nya, jadi kode langsung
memakai `hemorva.CorsApp`, `hemorva.server_config()`, dan `http.serve(...)`.
Penggunaan `http.*` langsung juga perlu `http` dideklarasikan sebagai
direct dependency.

Salin grants yang dicetak `pkg add` ke `package.blood`-mu. Aplikasi
juga menyebut `http.*` langsung di kodenya sendiri, jadi deklarasikan
`http` sebagai direct dependency juga:

```blood
Package {
    name: "shop"
    version: "0.1.1"
    entry: "shop.main"
    deps: [
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
        Dep { name: "hemorva", source: .Git { url: "https://github.com/Hemorva-HQ/hemorva.git", tag: "v0.1.1" }, caps: [.Clock, .Db, .Env, .Fs, .Net, .Process, .Random, .Scheduler, .Stdio] }
    ]
    grants: [
        Grant { via: ["hemorva", "http", "schedule"], source: .Blood, caps: [.Clock] }
        Grant { via: ["hemorva", "http", "tls"], source: .Blood, caps: [.Fs] }
        Grant { via: ["hemorva", "http", "tls.io"], source: .Blood, caps: [.Fs, .Net] }
    ]
}
```

Jangan tambahkan grant untuk `hemorva -> http` itu sendiri: setelah
`http` jadi direct dependency, authority-nya tetap di edge `Dep`.

Agent coding bisa memasang skill Hemorva dengan
`npx skills add Hemorva-HQ/skills --skill hemorva`. Belum ada perintah
CLI `hemorva` yang terpasang; `tools/hemorva-create` di repo ini
adalah wrapper opsional untuk dipakai dari checkout.

## Jalankan contoh di repo

Clone repo ini hanya untuk mengerjakan Hemorva itu sendiri atau
menjalankan contoh yang ter-check-in:

```sh
git clone https://github.com/Hemorva-HQ/hemorva.git
cd hemorva
blood test
blood run
```

Server contoh mendengarkan di `127.0.0.1:8080`. Buka
`http://127.0.0.1:8080/docs` untuk docs interaktif (Scalar), dan
`http://127.0.0.1:8080/openapi.json` untuk spesifikasinya.

## Struktur repo

- `.` (root `package.blood`, `src: "."`) — package utama framework.
  Flat dengan sengaja supaya `blood pkg add` menemukannya tanpa `--path`.
- `examples/` — contoh yang ikut ter-check di CI.
- `docs/architecture/` — dokumen arsitektur (`technical-architecture.md`).
- `docs/internals/` — catatan kompatibilitas.

## Dokumentasi

Rancangan lengkap, milestone versi, dan kebijakan kompatibilitas ada di
[`docs/architecture/technical-architecture.md`](docs/architecture/technical-architecture.md).
Versi `1.0.0` hanya akan dirilis setelah Blood sendiri mencapai v1 stabil.

## Lisensi

MIT. Lihat [`LICENSE`](LICENSE).