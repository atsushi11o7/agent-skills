# Dev Container

共通の .devcontainer/devcontainer.json の <project-name> を置換する。build.context は ..、dockerfile は同じディレクトリの Dockerfile。開発中は /workspace にソースをマウントし、仮想環境は /opt/venv を使う。

## 選択した設定の追加先

- 自作Featureを希望する場合のみ assets/devcontainer/features/base-utils.json の内容を features オブジェクトに統合する。個人用の既定値は C.UTF-8 と Asia/Tokyo。別のFeatureは利用先が許可した提供元とバージョンを使う。
- GPU、共有メモリ、環境変数ファイルの引数は一つの runArgs 配列にまとめる。既存の引数を消さない。例は `["--gpus", "all", "--env-file", "${localWorkspaceFolder}/.env"]`。
- 拡張機能は customizations.vscode.extensions、永続化は mounts、非秘密の環境設定は containerEnv に統合する。
- 長時間の学習などで起動維持を希望した場合だけ shutdownAction を none にする。手動停止方法も案内する。

開発環境を再構築し、マウント、設定した初期化処理の完了、対象ランタイムの実行パスを確認する。Dev Container CLIがあればプロジェクトルートで `devcontainer up --workspace-folder .`、続けて `devcontainer exec --workspace-folder . <言語別の確認コマンド>` で確認できる。
