# laravel-otel-sandbox

A sandbox for trying out OpenTelemetry (opentelemetry-php / opentelemetry-php-contrib) with Laravel.

## Stack

| Service | Description | Port |
|---|---|---|
| nginx | Web server | <http://localhost:8080> |
| php | PHP 8.4-fpm + Laravel 13 (`src/`) | - |
| mysql | MySQL 8.4 (db/user/password: `laravel`/`laravel`/`secret`) | 3306 |
| otel-collector | Receives OTLP and forwards to Jaeger | 4317 (gRPC), 4318 (HTTP) |
| jaeger | Trace visualization | <http://localhost:16686> |

## Getting started

```sh
docker compose up -d
docker compose exec php composer install            # first time only (after cloning)
docker compose exec php cp -n .env.example .env
docker compose exec php php artisan key:generate    # first time only
docker compose exec php php artisan migrate
```

## Smoke test

```sh
curl -X POST localhost:8080/api/notes -H 'Content-Type: application/json' -H 'Accept: application/json' \
  -d '{"title":"hello","body":"otel"}'
curl localhost:8080/api/notes
```

The PHP app sends telemetry to the Collector at `OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4318`.

## Docs

- [Schedule](docs/schedule.md)
