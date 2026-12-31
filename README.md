# Hemorva

Hemorva is a minimalist HTTP framework for Blood. Endpoints are declared as
`@derive(http.Api)` services, behavior lives in layers, and composition
happens in `provide` blocks. The server runs through `http.serve` from the
upstream `http` package.

Status: `0.1.1`. Pinned Blood version: `0.0.28` (`toolchain`
in `workspace.blood`). Blood's crypto and TLS are still unaudited
pre-alpha; do not use them in production.

## Use it from your own project

Start from an empty Blood project and add Hemorva as a package. The
framework repo is the package source; do not clone it as the base of
your app.

```sh
blood new my-api --name my_api
cd my-api
blood pkg add github:Hemorva-HQ/hemorva@v0.1.1
```

Pin the exact release tag. On Blood `0.0.28`, `@latest` is not a
moving alias: it resolves as the literal tag `latest` and fails when
the repo has no such tag.

`blood pkg add` registers the framework in `package.blood`. Blood has no
per-file package import such as `import { Hono } from "hono"` or a Go-style
import block. The package name becomes its namespace, so service code calls
`hemorva.CorsApp`, `hemorva.server_config()`, and `http.serve(...)` directly.
Direct uses of `http.*` also need `http` declared as a direct dependency.

Copy the grants `pkg add` prints into your `package.blood`. Your app
also names `http.*` directly in its own code, so declare `http` as a
direct dependency too. The working shape is:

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

Do not add a grant for `hemorva -> http` itself: once `http` is a direct
dependency, its authority stays on the `Dep` edge.

Coding agents can install the Hemorva skill with
`npx skills add Hemorva-HQ/skills --skill hemorva`. There is no
installed `hemorva` CLI command yet; `tools/hemorva-create` in this
repo is an optional wrapper for use from a checkout.

## Run the repo examples

Clone this repo only to work on Hemorva itself or to run its
checked-in examples:

```sh
git clone https://github.com/Hemorva-HQ/hemorva.git
cd hemorva
blood test
blood run
```

The example server listens on `127.0.0.1:4004`. Open
`http://127.0.0.1:4004/docs` for the interactive docs (Scalar) and
`http://127.0.0.1:4004/openapi.json` for the spec.

## Repository layout

- `.` (root `package.blood`, `src: "."`) — the main framework package.
  It is flat on purpose so `blood pkg add` finds it without `--path`.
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