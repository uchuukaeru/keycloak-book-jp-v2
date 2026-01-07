# 書籍「認証と認可 Keycloak入門 OAuth/OpenID Connectに準拠したAPI認可とシングルサインオンの実現」第2版
中村 雄一, 和田 広之, 田村 広平, 田畑 義之, 青柳 隆, 奥浦 航 (著)

本リポジトリは https://github.com/keycloak-book-jp/keycloak-book-jp-v2 をDocker Composeで動作するように改変したリポジトリです

## 元リポジトリのREADME
https://github.com/keycloak-book-jp/keycloak-book-jp-v2/blob/main/README.md

## 改変点
`05/sample-client/src/main/resources/application.properties`\
`05/sample-resource-server/src/main/resources/application.properties`
- Docker Compose に対応するために環境変数を書き換え

`05/sample-client/Dockerfile`\
`05/sample-resource-server/Dockerfile`
- 追加

`docker-compose.yaml`
- 追加
- keycloak コンテナ、postgres コンテナ、05_client コンテナ、05_resource コンテナ
- コンテナの環境変数で `application.properties` を変更できるよう調整

## 動作のために必要な追加手順
P.166、5.1.2 検証環境の構成のセットアップ他\
メニュー画面には`http://localhost:5081`でアクセスする。

P.169、5.1.3 認可コードフローに必要な設定、表5.1.2\
設定項目 `Valid redirect URIs` で、 `http://localhost:5081`, `http://05_client:8081`, `http://client:5081` を追加する。

P.170、5.1.3 認可コードフローに必要な設定、(5)クライアントIDとクライアントシークレットの共有\
クライアントシークレットを `docker-compose.yaml` の `05_client` の環境変数 `KEYCLOAK_CLIENT_SECRET` に入れる。

P.172、5.1.4 トークンイントロスペクションに必要な設定作業、(3)クライアントIDとクライアントシークレットの共有\
クライアントシークレットを `docker-compose.yaml` の `05_resource` の環境変数 `KEYCLOAK_CLIENT_SECRET` に入れる。