# QuizApp

## Prerequisites

- Elixir 1.17+ and Erlang/OTP 27+
- Docker with Compose

## Getting started

1. Start the database:

   ```bash
   docker compose up -d db
   ```

2. Install dependencies, create the database, run migrations and seeds, and build assets:

   ```bash
   mix setup
   ```

3. Start the server:

   ```bash
   mix phx.server
   ```

   Visit [`localhost:4000`](http://localhost:4000).

The database matches the defaults in `config/dev.exs`: user `postgres`, password `postgres`, database `quiz_app_dev`, on `localhost:5432`. Data is persisted in the `postgres_data` volume.

Stop the database with `docker compose down`.

## Quality checks

```bash
mix format           # format code
mix format --check-formatted
mix credo --strict   # static analysis
mix dialyzer         # type analysis (first run builds the PLT)
mix precommit        # compile, format, credo, and test
mix check            # format check, credo, and dialyzer
```

## Learn more

- Official website: https://www.phoenixframework.org/
- Guides: https://hexdocs.pm/phoenix/overview.html
- Docs: https://hexdocs.pm/phoenix
- Forum: https://elixirforum.com/c/phoenix-forum
- Source: https://github.com/phoenixframework/phoenix
