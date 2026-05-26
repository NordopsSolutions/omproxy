# Open-Meteo cache

Serviciu intern Go pentru cache lazy-load peste Open-Meteo, cu persistenta in PostgreSQL.

## Configurare locala

```bash
createdb weather
cp deploy/config.example.toml config.toml
go run ./cmd/openmeteo-cache -config config.toml
```

Configurarea implicita foloseste:

```text
postgres://weather:weather_dev@127.0.0.1:5432/weather?sslmode=disable
```

La pornire, serviciul creeaza automat tabelele `weather_api_cache` si `weather_api_stats`.

## Endpointuri

### Health

```bash
curl 'http://localhost:8080/healthz'
```

### Forecast (Open-Meteo `/v1/forecast`)

```bash
# Orar (7 zile forecast + opțional past_days)
curl 'http://localhost:8080/api/v1/weather/hourly?lat=47.141&lon=23.878'
curl 'http://localhost:8080/api/v1/weather/hourly?lat=47.141&lon=23.878&metric=temperature_2m'
curl 'http://localhost:8080/api/v1/weather/hourly?lat=47.141&lon=23.878&past_days=7'

# Zilnic (7 zile forecast + opțional past_days, până la 92)
curl 'http://localhost:8080/api/v1/weather/daily?lat=47.141&lon=23.878'
curl 'http://localhost:8080/api/v1/weather/daily?lat=47.141&lon=23.878&metric=temperature_2m_max'
curl 'http://localhost:8080/api/v1/weather/daily?lat=47.141&lon=23.878&past_days=60'
```

Cache TTL implicit: `[cache] ttl` din `config.toml` (1h). Cheia este `openmeteo:<kind>:lat:lon:days:past:timezone:metrics_hash` cu `lat`/`lon` rotunjite la `coordinate_precision` (4 zecimale).

### Archive (Open-Meteo `/v1/archive` — ERA5 reanalysis)

```bash
# Date istorice zilnice pentru o fereastră fixă (max 11 ani).
# Primul apel pentru un (lat, lon, start, end) e lent (~3-8s pentru 10 ani),
# următoarele apeluri vin instantaneu din cache-ul Postgres.
curl 'http://localhost:8080/api/v1/weather/archive?lat=47.141&lon=23.878&start_date=2016-01-01&end_date=2025-12-31'
curl 'http://localhost:8080/api/v1/weather/archive?lat=47.141&lon=23.878&start_date=2026-01-01&end_date=2026-05-07&metric=precipitation_sum'
```

TTL adaptiv în funcție de cât de recentă e `end_date`:

| Condiție pe `end_date` | TTL |
| --- | --- |
| `end_date` mai veche de 7 zile (date ERA5 stabile) | **30 zile** |
| `end_date` în ultimele 7 zile (zonă în care ERA5 încă mai revizuiește) | **6 ore** |

Cheia de cache este `openmeteo:archive:lat:lon:start:DATE:end:DATE:timezone:TZ:metrics_hash:HASH`. Strategia folosită de manback pentru baseline-ul multianual (vezi `manback/app/services/rainman/climatology.py`) este să facă **două fetch-uri separate**:

1. Baseline `[an_curent-10-01-01 .. an_curent-1-12-31]` — fereastră fixă, prinde TTL-ul de 30 zile (refetch ~o dată pe lună per coordonate).
2. Anul curent `[an_curent-01-01 .. azi-7d]` — fereastră mică, prinde TTL-ul de 6h (refetch de câteva ori pe zi per coordonate).

Astfel, deși pagina `/rainman` reîncarcă la fiecare 60 secunde, fetch-ul greu de 10 ani de ERA5 are loc cel mult o dată pe lună per (lat, lon).

### Stats

```bash
curl 'http://localhost:8080/api/v1/stats'
curl 'http://localhost:8080/api/v1/stats?limit=7'
```

Returnează agregarea zilnică din `weather_api_stats` (cache_hit / cache_miss / open_meteo_fetch / open_meteo_error / bad_request).

## Persistență

Tabel `weather_api_cache` (Postgres, configurat în `[database]`):

| coloană | tip | notă |
| --- | --- | --- |
| `cache_key` | text PK | discriminează `kind`, coordonate rotunjite, fereastră temporală, metrics hash |
| `kind` | text | `hourly` / `daily` / `archive` |
| `lat`, `lon` | float8 | rotunjite la `coordinate_precision` |
| `response_json` | jsonb | payload-ul Open-Meteo brut |
| `fetched_at` | timestamptz | momentul ultimului refresh |
| `expires_at` | timestamptz | TTL aplicat (1h forecast, 6h / 30d archive) |
| `source_url` | text | URL-ul Open-Meteo de la care a venit răspunsul |

Indexări: pe `expires_at` (cleanup) și pe `(kind, lat, lon)`. Curățarea expirărilor se face în cod prin `CleanupExpired`.
