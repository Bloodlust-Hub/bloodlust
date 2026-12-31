# Authentication

Register, login, and `/auth/me` on SQLite. Passwords are Argon2id hashes;
login returns a one-hour HS256 JWT (`iss`/`aud` = `hemorva`).

```sh
cd examples/authentication
blood test
JWT_SECRET=replace-with-32-random-bytes DB_PATH=./auth.db blood run
```

The server listens on `127.0.0.1:8081`. Open `http://127.0.0.1:8081/docs`
to try the endpoints. See `.env.example` for the variables it reads.