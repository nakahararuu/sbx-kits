# docker-amd64

arm64 サンドボックス上で `--platform linux/amd64` の Docker コンテナを QEMU エミュレーションで実行できるようにする kit。

## インストール内容

### install（作成時に一度だけ）

- `mount` コマンドが無ければ `apt-get install mount`。`sbx-kit-claude` 2.1.273 以降の DHI（Debian trixie）ベースには `mount` が入っておらず、`startup` の `binfmt_misc` マウントが失敗するため。mixin の overlay では apt パッケージを運べないので install hook で入れている（旧 Ubuntu ベースでは既に入っているので何もしない）

### startup（毎起動時）

- `binfmt_misc` ファイルシステムのマウント（`/proc/sys/fs/binfmt_misc`。このサンドボックスではデフォルト未マウント）
- `docker run --privileged tonistiigi/binfmt --install amd64` で `qemu-x86_64` を `binfmt_misc` に登録（`tonistiigi/binfmt` は `docker buildx` が内部で emulator セットアップに使っているのと同じイメージ）

マウントと登録はカーネル/ランタイムの状態であり、サンドボックス再起動で失われるため、`install`（一度きり）ではなく `startup`（毎起動・冪等）コマンドとして実装しています。

`tonistiigi/binfmt` の実行を `install` hook に置かなかったのは、`install` フェーズは実際のサンドボックス起動前の一時的なプロビジョニング用コンテナ内で動いており、`/var/run/docker.sock` がまだマウントされていないためです（`docker pull`/`docker run` は `dial unix /var/run/docker.sock: ... no such file or directory` で失敗します）。`docker run` はイメージが無ければ自動 pull してくれるので、上記の `startup` コマンドが初回起動時に `tonistiigi/binfmt` を pull（数秒程度）し、以降の起動ではキャッシュを使い回します。

`binfmt_misc` のマウント済み判定は `mountpoint` コマンドではなく `/proc/sys/fs/binfmt_misc/register` の有無で行っている（最小構成のベースで `mountpoint` が無くても動くように）。

## ネットワーク

| フェーズ | 用途 | ドメイン |
|------|------|----------|
| install | `mount` が無い場合の apt-get install（DHI ベースの Debian / DHI リポジトリ、旧 Ubuntu ベースのミラー、*-docker テンプレートが追加済みの Docker の apt リポジトリ） | `deb.debian.org`, `dhi.io`, `archive.ubuntu.com`, `security.ubuntu.com`, `ports.ubuntu.com`, `download.docker.com` |

## 使い方

```bash
sbx run docker.io/docker/sbx-kit-claude:2.1.311 --kit ghcr.io/nakahararuu/sbx-kits/docker-amd64:latest .
```

kit 適用後:

```bash
docker run --rm --platform linux/amd64 alpine uname -m
# → x86_64 と表示されれば成功
```

## 既知の落とし穴

`docker run --privileged tonistiigi/binfmt --install ...` を `binfmt_misc` が未マウントの状態でいきなり単体実行すると、全アーキテクチャ分 "OK" と出るのに実際には何も残らない。`--pid=host` を付けない限り、コンテナは自分専用の使い捨てマウント名前空間内に独自の `binfmt_misc` インスタンスを作って register してしまい、コンテナ終了と同時にその登録が消えるため。本 kit は必ず先にホスト側で `binfmt_misc` をマウントしてから `tonistiigi/binfmt` を呼ぶことで、この問題を回避している。

## 動作確認済み環境

- アーキテクチャ: aarch64 (arm64)
- Docker Engine: 29.6.1
- OS: Ubuntu 24.x 系（`ports.ubuntu.com` ミラー）
