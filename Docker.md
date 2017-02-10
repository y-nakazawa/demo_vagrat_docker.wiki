# Docker
## Docker構築デモ

### Dockerのインストール
https://www.docker.com/products/overview

### DockerHub
https://hub.docker.com

### nginxイメージをDockerHubから取得し起動する
1. Dockerを起動する
2. イメージの取得

`$ docker pull nginx`

3. イメージの起動(-p xxxx:yyyy ポートxxxxは、外部向け yyyyへフォワードする)

`$ docker run -p 8000:80 -d nginx`

4. [http://127.0.0.1:8080](http://127.0.0.1:8080)　でブラウザよりアクセス