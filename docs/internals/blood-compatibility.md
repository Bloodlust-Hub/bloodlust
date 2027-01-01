# Blood compatibility

Pasangan versi yang teruji dicatat di sini setiap rilis (Bab 37 dokumen
arsitektur). Baris baru hanya ditambah setelah `blood check`,
`blood test`, dan `blood lint` hijau pada toolchain tersebut.

| Hemorva | Blood | Catatan |
|---|---|---|
| `0.0.1` | `0.0.28` | Fondasi: http derive, sqlite, jwt/crypto (unaudited) |
| `0.0.2` | `0.0.28` | REST CRUD + SQLite: `sql.migrate`, pool eksplisit, test lifecycle |
| `0.0.3` | `0.0.28` | Auth dasar: JWT HS256 (`iss`/`aud` = hemorva), Argon2id, migrasi users |
| `0.0.4` | `0.0.28` | Konsolidasi: pola inti dibekukan, hello-world jadi contoh, logo B resmi |
| `0.1.0` | `0.0.28` | Rilis pertama terpakai: middleware CORS/request-id/logger, config tervalidasi, graceful serve, konsumsi `pkg add` terbukti dari proyek kosong |
| `0.1.1` | `0.0.28` | Patch dokumentasi: penjelasan namespace/package dan contoh konsumsi memakai tag `v0.1.1`; tidak ada perubahan API publik |
| `0.1.2` | `0.0.28` | Default `PORT` berubah ke `4004` (migration note); contoh diselaraskan |
| `0.2.0` | `0.0.29` | Toolchain naik ke Blood `0.0.29`; contoh route-groups dan validation; OpenAPI tetap summary-level |

Yang belum terverifikasi pada pasangan ini: query params di fasad,
CORS wrapper, graceful shutdown via signals, fluent builder, schema
OpenAPI penuh (baru summary-level), transaksi di dalam handler,
streaming. Jangan klaim fitur ini selesai sebelum PoC-nya lolos.
