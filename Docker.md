# Docker
Docker についてのメモ

## docker-compose.yml
[リファレンス](https://docs.docker.com/compose/compose-file)
```yaml
# Compose file verison を指定する(2019.4.22現在 1..3)
# 確認方法は `$ docker-compose --version`
# docker-compose version 1.6.0+ なら verison 2.0 対応
# docker-compose version 1.13.0+ なら verison 3.0 対応
version: "3"

# 使用する Docker Image たち
services:

  # 例えば DB に PostgreSQL を使いたい...
  # ここのキー名は任意でつけられるのでわかりやすい名前にすればOK
  # ここの名前はdockerのログに表示される
  postgresql:

    # 使用する Image を指定
    image: mdillon/postgis:11-alpine

    # DBについての環境変数を設定
    # database.yml などで使う
    environment:
      POSTGRES_USER: postgres
      POSTGRES_INITDB_ARGS: "--encoding=UTF8 --no-locale"
      LANG: ja_JP.UTF-8

    # DB の DockerImage を立ち上げる際のポート番号(xx:yy xx=ホスト側 yy=コンテナ側)
    # 常に全体を文字列として指定することが推奨される(右辺の数値が60以下の数値の場合、60進数と解釈されてしまうため)
    ports:
      - "5432:5432"

    # マウントする設定ファイルのパスを指定(ホスト:コンテナ)
    # 指定したホストのパスをコンテナ側で操作・利用可能にする
    # ホストを指定しない場合、コンテナ側にボリュームを作成させるだけ
    # ホスト側の .docker/postgresql11/data に コンテナ側の /var/lib/postgresql/data が存在するみたいな...
    volumes:
      - .docker/postgresql11/data:/var/lib/postgresql/data

    # 実行時に再起動するかどうか
    # restart: "no"
      #=> 再起動しない (デフォルト)
    # restart: always
      #=> 明示的に stop がされない限り、終了ステータスに関係なく常に再起動が行われる
    # restart: on-failure[:max_retries]
      #=> プロセスが 0 以外のステータスで終了した場合、 最大:max_retries の分だけ再起動を行う
    restart: unless-stopped
      #=>  最後に docker daemon が起動していた際に ステータスが終了状態だった場合は再起動しない。それ以外はalwaysと同じ。
```