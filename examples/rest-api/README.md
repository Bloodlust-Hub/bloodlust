# REST API with SQLite

Product CRUD on SQLite. The `products` table is created by a versioned
migration, and the pool is pinned in `main`.

```sh
cd examples/rest-api
blood test
DB_PATH=./data.db blood run
```

The server listens on `127.0.0.1:4004`. Open `http://127.0.0.1:4004/docs`
to try the endpoints. See `.env.example` for the variables it reads.