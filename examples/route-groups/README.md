# Route groups

Notes under the `/api/v1` service prefix. The prefix is declared with `@http.Api(prefix: "/api/v1")` and applied by the derive to every route on the service.

```sh
blood test
blood run
```

Open `http://127.0.0.1:4004/docs`. The routes live at `/api/v1/health` and `/api/v1/notes`.
