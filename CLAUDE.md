# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`omproxy` (module `nordops/omproxy`, binary `openmeteo-cache`) is an internal Go HTTP service that acts as a lazy-load, read-through cache in front of the Open-Meteo API, persisting responses in PostgreSQL. It exists so downstream consumers (e.g. `manback`'s rainman climatology) can hammer the same coordinates without re-fetching the expensive multi-year ERA5 archive on every request.

## Commands

```bash
# Run locally (needs a reachable Postgres; see config.toml [database])
go run ./cmd/openmeteo-cache -config config.toml   # or: ./start.sh

# Build
go build ./cmd/openmeteo-cache

# Test (CI runs this; note: no test files exist in the repo yet)
go test ./...
go test ./internal/service -run TestName   # single test once tests exist

go vet ./...
```

The `-config` flag is the only CLI argument; it defaults to `config.toml`.

## Architecture

Dependencies are wired top-down in `cmd/openmeteo-cache/main.go`: load config → open a `pgxpool` → run `cache.InitSchema` → construct `cache.Store`, `stats.Store`, `openmeteo.Client`, then `service.Weather`, then `httpapi.API`. Each `internal/` package is one layer:

- **`internal/config`** — TOML config with a custom `Duration` type, hard-coded `defaults()`, and `Validate()`. `DatabaseConfig.DSN()` builds the Postgres URL and honors `password_env` (env var overrides the inline `password`).
- **`internal/httpapi`** — `net/http` `ServeMux` (Go 1.22 method-prefixed routes). Thin handlers: parse query params, call the service, map errors to status codes (`ErrBadRequest`→400, `DeadlineExceeded`→504, else→502). All responses are JSON.
- **`internal/service`** — `Weather` is the core. This is where caching logic, validation, cache-key construction, and stats recording live. Read this first to understand behavior.
- **`internal/openmeteo`** — HTTP client that builds Open-Meteo URLs and returns raw response bytes + the source URL. Forecast and archive hit different base URLs.
- **`internal/cache`** & **`internal/stats`** — Postgres-backed stores (pgx). `cache` stores raw JSON payloads; `stats` records one row per request event.

### Caching model (the important part)

`service.Weather.Get` (forecast: `hourly`/`daily`) and `GetArchive` (historical ERA5) follow the same flow: validate → build cache key → look up in Postgres → on hit-and-not-expired return from cache, otherwise fetch from Open-Meteo, upsert, and return. Each step records a stats event (`cache_hit`, `cache_miss`, `open_meteo_fetch`, `open_meteo_error`, `bad_request`).

- **Cache key** composes: kind, lat/lon **rounded to `cache.coordinate_precision`** (4 decimals ≈ 11m), forecast/past days (forecast) or start/end dates (archive), timezone, and a hash of the metric list. Changing the configured metrics list therefore busts the cache.
- **The full configured metric set is always fetched and cached**, regardless of the request's optional `metric` param. `metric` only filters which field `extractData` returns from the already-cached payload — it does not change the cache key or what gets stored.
- **TTL** — forecast uses `cache.ttl` (default 1h). Archive uses `archiveTTL`: **30 days** if `end_date` is older than 7 days (stable ERA5), **6 hours** otherwise (ERA5 lags ~5 days and still revises recent data). This split is deliberate so a 10-year baseline fetch happens ~monthly per coordinate while recent-year data refreshes a few times a day.
- Metrics are **allowlisted per kind** in config (`[metrics] hourly` / `daily`); archive reuses the `daily` list. A `metric` param outside the configured list is a 400.

### Schema management

There is **no migration step**. `cache.InitSchema` runs the embedded `internal/cache/schema.sql` (via `go:embed`) idempotently at every startup — it uses `CREATE TABLE IF NOT EXISTS` and a drop/re-add for the `kind` check constraint. The `migrations/` directory is not used by the running service. If you change the schema, edit `internal/cache/schema.sql` and keep every statement idempotent.

## Deployment

Pushing to `main` triggers `.github/workflows/deploy.yml`: test → build & push image to `ghcr.io/nordopssolutions/omproxy` → SSH to a Hetzner host and `docker compose pull && up -d` from `deploy/`. The server keeps its own `config.toml` (copied from `config.example.toml` on first run, then filled in manually); the workflow never overwrites it. Container runs as non-root UID 65532 and self-heals via the `/healthz` healthcheck.

## Conventions

- Comments and the README are written in Romanian; match the existing language when editing those.
- Stats writes are best-effort: the code intentionally discards their errors (`_ = w.stats.Record(...)`) so logging failures never break a weather response. Keep that pattern.
- Open-Meteo response bodies are stored as raw `jsonb` and decoded with `json.Decoder` + `UseNumber()` to avoid lossy float conversion — preserve that when touching `extractData`.
