# 構築手順書

画像投稿対応の掲示板サービスを、まっさらなEC2インスタンス上に構築する手順です。

## 前提

- Amazon Linux がインストールされた EC2 インスタンス（初期状態）
- セキュリティグループで TCP 22 番（SSH）と TCP 80 番（HTTP）が開いていること
- `ec2-user` で SSH ログイン済みであること

以降のコマンドはすべて EC2 インスタンス上で実行します。

## 1. Docker のインストール

```sh
sudo yum install -y docker
sudo systemctl start docker
sudo systemctl enable docker
```

sudo なしで docker コマンドを叩けるように、`ec2-user` を docker グループに追加します。

```sh
sudo usermod -a -G docker ec2-user
```

グループの変更を反映させるため、**ここで一度ログアウトし、SSH で入り直してください。**

## 2. Docker Compose のインストール

Docker Compose は CLI プラグインとして入れます。

```sh
DOCKER_CONFIG=${DOCKER_CONFIG:-$HOME/.docker}
mkdir -p $DOCKER_CONFIG/cli-plugins
curl -SL https://github.com/docker/compose/releases/download/v5.1.2/docker-compose-linux-x86_64 -o $DOCKER_CONFIG/cli-plugins/docker-compose
chmod +x $DOCKER_CONFIG/cli-plugins/docker-compose
```

確認します。バージョンが表示されれば OK です。

```sh
docker compose version
```

## 3. buildx のインストール

Amazon Linux 標準の docker に同梱されている buildx はバージョンが古く、`docker compose build` が失敗することがあります。最新版を入れておきます。

```sh
mkdir -p ~/.docker/cli-plugins
ARCH=$(uname -m | sed 's/x86_64/amd64/;s/aarch64/arm64/')
BUILDX_URL=$(curl -s https://api.github.com/repos/docker/buildx/releases/latest | grep "browser_download_url.*linux-$ARCH" | cut -d '"' -f 4)
curl -L $BUILDX_URL -o ~/.docker/cli-plugins/docker-buildx
chmod +x ~/.docker/cli-plugins/docker-buildx
```

`docker buildx version` で `v0.34.1` 以上が表示されることを確認します。

## 4. ソースコードの取得

git を入れて、リポジトリをクローンします。

```sh
sudo yum install -y git
git clone https://github.com/nishikunjp1/Final-Assignment-for-the-First-Term.git
cd Final-Assignment-for-the-First-Term
```

クローン後のディレクトリ構成は以下の通りです。

```
Final-Assignment-for-the-First-Term/
├── Dockerfile                 PHP コンテナのイメージ定義（pdo_mysql、アップロード用ディレクトリ、php.ini）
├── compose.yml                web / php / mysql の3コンテナの定義
├── nginx/
│   └── conf.d/
│       └── default.conf       nginx の設定
└── public/
    └── bbsimagetest.php       掲示板本体
```

git を使わずに構築する場合は、上記と同じ構成になるように `mkdir` と `vim` でディレクトリとファイルを作成し、リポジトリ上の各ファイルの内容をそのまま書き写してください。設定ファイルのパスがずれると動かないので注意してください。

## 5. コンテナの起動

イメージをビルドしてから起動します。

```sh
docker compose build
docker compose up -d
```

`docker compose ps` で web / php / mysql の3つが起動していることを確認します。

初回起動時は MySQL の初期化に十数秒かかります。次の手順でエラーが出る場合は、少し待ってからやり直してください。

## 6. テーブルの作成

MySQL のデータは volume に永続化されますが、テーブル自体は初回に一度だけ手動で作成する必要があります。

mysql コンテナ内のクライアントで接続します。

```sh
docker compose exec mysql mysql example_db
```

接続できたら、以下の SQL を実行します。

```sql
CREATE TABLE `bbs_entries` (
    `id` INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    `body` TEXT NOT NULL,
    `created_at` DATETIME DEFAULT CURRENT_TIMESTAMP,
    `image_filename` TEXT DEFAULT NULL
);
```

- `id` … 投稿ごとの連番（AUTO_INCREMENT）
- `created_at` … 投稿日時（自動付与）
- `image_filename` … アップロードされた画像のファイル名。画像なしの投稿では NULL

`exit` で MySQL クライアントを終了します。

## 7. 動作確認

ブラウザで以下にアクセスします。

```
http://<EC2インスタンスのパブリックIPアドレス>/bbsimagetest.php
```

- テキストだけの投稿ができること
- 5MB 以下の画像を添付した投稿ができ、一覧に画像が表示されること
- 5MB を超えるファイルを選択するとアラートが出て選択が解除されること

以上が確認できれば構築完了です。

## 補足

### 停止と再開

```sh
docker compose down     # 停止
docker compose up -d    # 再開
```

投稿データ（MySQL）とアップロードされた画像は named volume に保存されているため、`down` しても消えません。テーブルの再作成も不要です。

ただし `docker compose down -v` を実行すると volume ごと削除され、投稿も画像も消えます。その場合は手順6からやり直してください。

### ログの確認

うまく動かないときは、以下でコンテナのログを確認します。

```sh
docker compose logs -f
```

### ファイルサイズ上限について

5MB の画像を通すために、以下の3箇所で上限を設定しています。1箇所でも設定が漏れると大きい画像が弾かれます。

- `nginx/conf.d/default.conf` の `client_max_body_size 5m;`
- `Dockerfile` 内で生成している `uploads.ini`（`upload_max_filesize` と `post_max_size`）
- `public/bbsimagetest.php` の JavaScript（ブラウザ側のチェック）

