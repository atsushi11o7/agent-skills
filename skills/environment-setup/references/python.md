# Pythonとuv

新規の既定はuv。requires-pythonを満たし、既存の.python-versionやCIと整合する実行バージョンを選ぶ。固定が必要なら `uv python pin <python-version>` を使う。CPU版は公式PythonイメージのPython、CUDA版はuv管理のPythonを使う。PYTHONPATHの追加は不要。

## pyproject.tomlの初期作成

既存のpyproject.tomlや別のビルド設定があれば尊重し、雛形で置換しない。新規のuvプロジェクトではAGENTS.md、README.md、ソース、テストのimportを照合し、対象パッケージのルートに assets/python/pyproject.toml.template を展開する。

- 配布名 `<package-name>` とimport名 `<import-name>` は別々に確認する。例は my-project と my_project。スクリプトのみなら配布名欄にプロジェクト名を使う。
- `<description>` は概要、requires-pythonの `<python-version>` は最低対応バージョン。既存要件から決まらない場合だけ確認する。Dockerfile側の同名変数には実行バージョンを使う。文字列はTOML用にエスケープし、README.mdがなければreadme指定を省く。

| 配置 | 生成時の調整 |
|---|---|
| src配下のパッケージ | 雛形の where = ["src"] とincludeを使う |
| 直下のパッケージ | where = ["."] に変更し、includeは維持する |
| スクリプトのみ | [build-system] と [tool.setuptools.packages.find] を両方省く |

複数候補や独自構成では対象を確認する。新規の標準構成ではpytestとRuffを開発依存に含める。TOMLを解析し、ソース探索先、名前、テスト先が実際の配置と合うことを確認する。

## 依存関係とロック

- NotebookやGPU向けの依存・取得元を決めてから、既存のuv.lockを `uv lock --check` で確認する。欠落・依存変更時は `uv lock` で生成・更新し、再確認する。無関係な更新は避ける。
- ホストにuvがなければ、ルートをマウントした一時コンテナで同じ操作を行う。例は `docker run --rm -v "$PWD:/workspace" -w /workspace ghcr.io/astral-sh/uv:<uv-version>-python<python-version>-bookworm-slim uv lock`。利用可能なタグと生成物の所有者を確認する。

## uvでの追加

- 通常依存は `uv add <package>`、開発依存は `uv add --dev <package>`。既存のグループには `uv add --group <group> <package>` を使う。個人用CLIは利用する環境で `uv tool install <package>` を使い、プロジェクトの依存に含めない。
- ローカルまたは起動中のDev Containerでは対象プロジェクト内で実行する。通常のuv addは定義・ロック・環境を更新する。初回ビルド前やDocker単体では `uv add --no-sync <package>` で定義とロックを更新し、イメージをビルドし直す。破棄するコンテナ内だけに変更を残さない。
- `uv lock --check` 後、利用先で `python -c "import <import-name>"` を試す。配布名とimport名が異なる場合は実際のimport名を使う。既定外のグループは同期・検証時にも指定する。

## 実行先の設定

- ローカルでは `uv sync --locked` を使う。uv.lockの追跡は既存の方針に従い、新規アプリではGit管理を推奨する。
- Dockerfileは assets/docker/python/ または assets/docker/python-cuda/ から選ぶ。Docker単体の起動確認には `python --version` を使う。
- Dev Containerでは assets/python/devcontainer.json を共通設定に統合する。雛形のDockerfileから `# Docker standalone only` と直後のCOPY・RUNを除く。既存のpostCreateCommandがあればその処理も維持する。

## コンテナで同期を2段階に分ける理由

Dev Containerでは起動時にホストの作業ディレクトリを `/workspace` にマウントする。イメージ内の同じ場所に置いたファイルは隠れるため、仮想環境は `UV_PROJECT_ENVIRONMENT=/opt/venv` でマウント外に置く。

1. ビルド時の `uv sync --locked --no-install-project` は依存だけを同期する。ローカル依存やworkspaceがあれば必要なメタデータ・ソースのCOPYも調整する。
2. Docker単体ではソースのCOPY後に、Dev Containerではマウント後の `postCreateCommand` で `uv sync --locked` を実行する。パッケージ構成ではsrc・flatともにeditableでインストールされ、コンテナ内から見えるPythonソースの編集が再インストールなしで反映される。スクリプト構成では依存のみ同期する。

依存定義を先にCOPYすると、ソースだけを変更したときに依存の同期レイヤーを再利用できる。

## editableインストール

雛形のように `[build-system]` を定義したパッケージは、通常の `uv sync` でeditableになる。追加の `pip install -e .` は不要。ビルド設定を省いたスクリプト構成では自作コードのインストールは行わない。既存の明示的な非editable設定は維持する。

## 検証

パッケージは `python -I -c "import <import-name>"`、テストがあれば `python -m pytest` で確認する。ローカルでは先頭に `uv run --locked` を付ける。
新規の標準構成では `ruff check .` も実行し、テスト0件は失敗とする。セットアップ、テスト、静的解析のコマンドを実行場所とともに報告する。
