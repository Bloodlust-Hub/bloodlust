# Blood compatibility

Pasangan versi yang teruji dicatat di sini setiap rilis (Bab 37 dokumen
arsitektur). Baris baru hanya ditambah setelah `blood check`,
`blood test`, dan `blood lint` hijau pada toolchain tersebut.

| Bloodlust | Blood | Catatan |
|---|---|---|
| `0.0.1` | `0.0.28` | Fondasi: http derive, sqlite, jwt/crypto (unaudited) |

Yang belum terverifikasi pada pasangan ini: query params di fasad,
CORS wrapper, graceful shutdown via signals, fluent builder, schema
OpenAPI penuh (baru summary-level), transaksi di dalam handler,
streaming. Jangan klaim fitur ini selesai sebelum PoC-nya lolos.
