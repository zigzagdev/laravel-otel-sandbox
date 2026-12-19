# laravel-otel-sandbox

Laravel + OpenTelemetry (opentelemetry-php / contrib) を試すための sandbox。

## 構成

| サービス | 内容 | ポート |
|---|---|---|
| nginx | Web サーバー | http://localhost:8080 |
| php | PHP 8.4-fpm + Laravel 13 (`src/`) | - |
| mysql | MySQL 8.4 (db/user/pass: `laravel`/`laravel`/`secret`) | 3306 |
| otel-collector | OTLP 受信 → Jaeger へ転送 | 4317 (gRPC), 4318 (HTTP) |
| jaeger | トレース可視化 | http://localhost:16686 |

## 起動

```sh
docker compose up -d
docker compose exec php composer install   # 初回のみ（clone 直後）
docker compose exec php cp -n .env.example .env
docker compose exec php php artisan key:generate   # 初回のみ
docker compose exec php php artisan migrate
```

## 動作確認

```sh
curl -X POST localhost:8080/api/notes -H 'Content-Type: application/json' -H 'Accept: application/json' \
  -d '{"title":"hello","body":"otel"}'
curl localhost:8080/api/notes
```

PHP アプリからは `OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4318` で Collector に送信する。
