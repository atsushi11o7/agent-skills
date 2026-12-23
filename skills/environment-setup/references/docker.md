# Dockerでの開発

ビルドコンテキストはプロジェクトルート。Python版は <python-version> に実行バージョン、CUDA版はさらに <cuda-tag> に確認済みのタグを指定する。どちらも <uv-version> をロック作成に使用したuvの公開済みバージョンに置き換える。既存の固定方法があれば尊重する。

| 方式 | ソースの配置 | 本体の同期 |
|---|---|---|
| Docker単体 | ルートのDockerfileで COPY . . | ビルド中にuv sync --locked |
| Dev Container | .devcontainer/Dockerfileでは依存のみ。起動時に /workspace へマウント | postCreateCommand |

- assets/docker/dockerignore.template をルートの .dockerignore に統合する。COPY前に秘密ファイル、認証情報、既存の除外例外を確認する。MLでは data/ と experiments/ も必要に応じて除外し、必要なデータは実行時にマウントする。Dockerfile別のignoreがある場合はそちらにも反映する。
- 依存定義を先にCOPYしてコード変更時にもキャッシュを活用する。ビルド時だけ必要な大きな依存がある場合はマルチステージ化を検討する。
- Docker単体での対話起動は `docker run --rm -it <image> bash`。データやツール設定をマウントする場合も /workspace 全体を隠さない。ソース変更後は再ビルドする。
- 雛形の実行ユーザーはroot。既存の非root方針やホストの所有権に合わせる場合は、UID/GID、HOME、PATH、/opt/venvと作業先の所有権を揃える。uv管理Pythonは共有可能な場所（例 UV_PYTHON_INSTALL_DIR=/opt/python）に導入し、ユーザー用CLIは対象ユーザーでインストールする。USER、remoteUser、マウント先を揃え、実行ユーザーで同期と書き込みを確認する。

## Gitの導入

- Git経由の依存取得など、ビルド中にGitが必要なら、ベースイメージにGitがあるか確認する。なければ依存の同期より前にDockerfileのapt-get installに `git` を追加する。後から適用されるDev Container Featureには依存しない。
- 開発時だけGitが必要なら、ベースイメージや選択済みのFeatureで導入されるか確認し、不足する場合のみ `git` を追加する。起動後に `git --version` で確認する。

## 既存のDockerfileと先頭部分を揃える

1. ユーザーが提供した内容か指定したファイルだけを参照する。参照元は変更しない。ビルド引数や対象ステージが不明で判断に影響するときだけ、秘密値を除いた設定を確認する。.envの共有は求めない。
2. 対象ステージのFROMから順に、ベース、プラットフォーム、ARG・ENV、OS依存、Python・uv、ツールの要件を照合する。今回も必要で安全な命令は記述・順序・RUNの分割・キャッシュマウントを維持する。未確認の外部スクリプト、認証情報、不要な個人設定は引き継がない。
3. 最初に変更が必要な命令から先は今回の要件に合わせる。例えばPythonの導入まで一致し、次の命令が不要なCLIの導入なら、その直前までを揃える。COPYはパスが同じでも入力が異なり得る。依存定義とソースは今回のプロジェクトのものを使い、同期方法は上表に合わせる。
4. 同じPCでもビルダーやキャッシュの状態が異なる場合がある。共通化した範囲と分岐理由を報告し、ビルドできた場合はBuildKitのログで実際に CACHED になった工程を区別して示す。確認のためにキャッシュを削除しない。
