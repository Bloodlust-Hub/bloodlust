# Hello world

The smallest Hemorva app: a derived service, one layer, and `DocsApp`
serving `/openapi.json` and `/docs`. No database and no auth.

```sh
cd examples/hello-world
blood test
blood run
```

The server listens on `127.0.0.1:4004`. Open `http://127.0.0.1:4004/docs`
to try the endpoints.