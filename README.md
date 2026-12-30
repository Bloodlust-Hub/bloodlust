# Hemorva

Hemorva is a minimalist HTTP framework for Blood. Endpoints are declared as
`@derive(http.Api)` services, behavior lives in layers, and composition
happens in `provide` blocks. The server runs through `http.serve` from the
upstream `http` package.

Status: `0.0.1` (foundation). Pinned Blood version: `0.0.28` (`toolchain`
in `workspace.blood`). Blood's crypto and TLS are still unaudited
pre-alpha; do not use them in production.

## Quickstart

```sh
blood --version
git clone https://github.com/Hemorva-HQ/hemorva.git
cd hemorva
blood test
blood run
```

The example server listens on `127.0.0.1:8080`. Open
`http://127.0.0.1:8080/docs` for the interactive docs (Scalar) and
`http://127.0.0.1:8080/openapi.json` for the spec.

## Repository layout

- `packages/hemorva` — the main framework package.
- `examples/` — examples checked in CI.
- `docs/architecture/` — architecture document (`technical-architecture.md`).
- `docs/internals/` — compatibility notes.

## Documentation

The full design, version milestones, and compatibility policy live in
[`docs/architecture/technical-architecture.md`](docs/architecture/technical-architecture.md).
Version `1.0.0` will only be released after Blood itself reaches a stable
v1.

Indonesian version: [`README.id.md`](README.id.md).

## License

MIT. See [`LICENSE`](LICENSE).