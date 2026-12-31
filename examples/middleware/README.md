# Middleware

CORS, request IDs, and request logging around the hello-world notes service. The wrapper order is the order in `provide`.

```sh
cd examples/middleware
blood test
blood run
```

The server listens on `127.0.0.1:8080`. CORS allows `http://127.0.0.1:3000` by default in this example; change `cors_config()` for your own origin.
