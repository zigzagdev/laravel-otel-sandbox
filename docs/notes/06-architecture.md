# opentelemetry-php の全体構成

#6 の学習メモ。

## span とトレース

span は、トレースという議事録の中に書かれた議題一つ一つ。
トレースは、1回の会議（1回のリクエスト）の議事録全体を表す。

## attribute

attribute は、その span の中での各種 Property。
何人参加したのか、議題は何なのかなど。

## API と SDK はなぜ分かれているのか

API は呼べるメソッドの形だけを決めたもの。PHP で言うと PSR-3 の LoggerInterface。
SDK は呼ばれたときに実際に span を作って送る中身。PHP で言うと Monolog。

分かれている理由:

- auto-laravel などのライブラリは API だけを使うので、どこへ送るかを知らなくてよい。
- SDK が入っていないとき、API を呼んでも何も起きない。エラーにもならない。
  → SDK を外しても Laravel はエラーにならないが、トレースは出ない。

## Context / Propagator / Exporter

- Context は中で記憶をしておくもの。Session と違い、1回のリクエストの中で「今どの span の中にいるか」だけを覚える。
- Propagator は外部サービスに trace ID と span ID を渡す（リクエストのヘッダーに付ける）。
- Exporter は span の記録を OTel の Collector に送る。Propagator とは送る相手も中身も異なる。

## TracerProvider はどう作られるのか

TracerProvider は、span（議題）をどう作り、どこへ送るかを司る場所。
今の sandbox では、`OTEL_PHP_AUTOLOAD_ENABLED=true` にしているので、
SDK が起動時に `OTEL_*` の環境変数を読んで自動で作っている。
（コードで自分で作る方法は #8 で試す）

## OTEL_* 環境変数

TODO
