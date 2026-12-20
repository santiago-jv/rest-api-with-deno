# Deno users API

Oak REST service for managing user records in MySQL. The server starts in `src/index.ts` and registers the routes in `src/routes/user.router.ts`. The database schema is in `src/database/db_code.sql`.

## Development

Use a disposable MySQL database and review the schema script before applying it. Set `DATABASE_HOST`, `DATABASE_USER`, `DATABASE_PASSWORD`, `DATABASE` and optionally `PORT` in the local environment. The default HTTP port is 8080.

The source imports Oak, CORS, MySQL and dotenv directly from remote URLs without pinned versions. Review those imports with `deno info src/index.ts` and verify compatibility with your Deno runtime before running the server.

```sh
deno run --allow-net --allow-env --allow-read=.env src/index.ts
```

Use `GET /users` to list records and `POST /users` to create one. The `/users/:id` route supports GET, PUT and DELETE.
