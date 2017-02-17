# Docker
## Docker構築デモ

### Dockerのインストール
https://www.docker.com/products/overview

### DockerHub
https://hub.docker.com

### nginxイメージをDockerHubから取得し起動する
１．Dockerを起動する

２．コンテナイメージの取得

　`$ docker pull nginx`

３．コンテナ起動(-p xxxx:yyyy ポートxxxxは、外部向け yyyyへフォワードする / --name コンテナ名)

　`$ docker run -p 8000:80 -d --name nginx nginx`

４．[http://127.0.0.1:8080](http://127.0.0.1:8080)　でブラウザよりアクセス

５．コンテナの状態とコンテナ停止

　`$ docker ps`

　`$ docker stop [コンテナID]`

6.ホストの状態

　`$ docker stats`

7．コンテナの中に入りbashで操作

　`$ docker run -i -t nginx /bin/bash`

8.実行中のコンテナに入りbashで操作

　`$ docker exec -t -i [コンテナID/コンテナ名] /bin/bash`

9.作業内容のコミット

　`$ docker commit [コンテナID/コンテナ名] [リポジトリ名]:[タグ]`

### DockerFileからDockerイメージをビルドし起動する

１．DockerFileを作成する(index.htmlを書き換える)

> FROM nginx　<br/>
> MAINTAINER XXXXX <[メアド]><br/>
> ADD index.html /usr/share/nginx/html/

２．ビルド

$ docker build -t イメージ名:[バージョン] [DockerFileのパス]

　`$ docker build -t nakazawa-demo/nginx:1.0 .`

3.コンテナ起動

　`$ docker run -p 8000:80 -d nakazawa-demo/nginx:1.0`
