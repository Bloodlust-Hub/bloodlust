# API freeze for 0.1.0

This note records the composition pattern that `0.1.0` will build on. It is
not a design for new features. It is the smallest pattern already proven by
the shipped examples, written down so `0.1.0` adds to it instead of
replacing it.

## The pattern

- Endpoints are declared on a `@derive(http.Api)` service. Path, query,
  header, and body bindings live on the attributes.
- Behavior lives in a `layer ... needs { ... }` that implements the service.
- Composition happens in `provide { ... }` blocks in `main`.
- `DocsApp` wraps the derived app and serves `/openapi.json` and `/docs`.
- The server starts with `http.serve(port)`. Route conflicts fail during
  compilation, before any traffic is served.
- Errors are declared with `fails { ApiErr }` and mapped by
  `impl http.Status`. Body values that do not decode are answered by the
  derive layer, not by hand-written parsing in handlers.

## Proven in 0.0.4

- `With<T>` return values carry status and headers without a context
  object (`Notes.create` in the core package).
- Query parameters use `@http.query_params`. A missing key is `None`; an
  empty value is `Some("")`. Handlers can tell the two apart.

## Not frozen

Middleware beyond the error boundary and `DocsApp`, graceful shutdown,
fluent builders, and deeper OpenAPI schemas stay out of this freeze. They
arrive with `0.1.0` or later, on top of this pattern.