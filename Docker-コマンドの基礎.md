コマンド | 概要・役割
-- | --
docker create nginx | nginx イメージから新しいコンテナを作成します（起動はしません）
docker run nginx | コンテナの作成から起動までをまとめて実行します（内部で create と start を実行）
docker start nginx | すでに作成済みのコンテナを起動します
docker exec nginx | 起動中のコンテナ内でコマンドを実行します（別の新しいプロセスを起動） [[Docker exec]]
docker attach nginx | 起動中のコンテナ内でコマンドを実行します（メインプロセス（PID 1）の標準入出力に直接接続） [[Docker attach]]
docker ps -a | 停止中・作成済みを含むすべてのコンテナ一覧を表示します

#### `run` と `start` の違い
- `start`: 既存のコンテナを起動
- `run`: コンテナの作成から起動までを行う

#### `exec` と `attach` の違い
- `attach`: コンテナのメインプロセス（PID 1）の入出力画面をそのまま手元に映し出します。新しいプログラムは起動しません。
- `exec`: 稼働中のコンテナの中に、/bin/bash などの新しいプロセスを追加で起動して操作します。