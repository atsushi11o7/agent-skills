---
name: environment-setup
description: 開発環境をローカル、Docker単体、Dev Containerで構築・変更する。既存プロジェクトへのライブラリ追加、Dockerfileの見直し、GPU/CUDA対応、開発ツールや環境変数の設定にも使う。
---

# environment-setup

## 1. 対象と変更範囲を決める

プロジェクトの規約、ソースとテストの配置、既存の環境設定と依存定義、ロックファイル、Gitの変更を調べる。秘密値は表示しない。追加依頼では指定された変更だけを行い、既存ファイルの変更は差分を提示して確認する。既存設定と依頼から分かることは再質問しない。

- project-setupが言語・用途に応じた構成、ソース、テスト、リポジトリ文書、.gitignore、Git操作・GitHub登録を担当する。
- このスキルは実行環境の選定、ビルド・依存定義の作成と更新、開発ツール、ロックファイル、Dockerfile、.dockerignore、devcontainer.json、必要な.env.exampleとローカルの.envを扱う。規約ファイルと実際の構成から言語、名前、パッケージ化の有無と配置を読み取り、曖昧な点だけ確認する。既存の構成や互換性要件を維持する。

## 2. 必要な設定だけ選ぶ

初期構築とライブラリ追加では `references/dependencies.md` を読み、依存の希望と追加先を確認する。既存環境への追加だけなら初回の質問を省き、言語別の手順と必要な互換性確認を行う。環境設定の変更が不要なら手順3の1から手順4へ進む。

`references/design-principles.md` に沿って推奨案と未確定事項をまとめる。構成の相談だけならここで終了する。

| 条件 | 読む資料 | 決めること |
|---|---|---|
| 対象言語 | `references/<language>.md` | ビルド・依存定義、実行バージョン、同期と検証 |
| Docker単体・Dev Container | references/docker.md | ベースイメージ、ユーザー、ビルド対象、参照元の有無 |
| Dev Container | references/devcontainer.md | Features、拡張機能、終了時の動作 |
| NVIDIA GPU | references/cuda.md | ドライバ、フレームワーク、Toolkit、実行引数 |
| 追加ツール | references/development-tools.md | CLI、Notebook、エディタ連携 |
| 認証・環境変数 | references/environment-variables.md | 渡す変数名、永続化の範囲 |

新規のDocker環境では次の質問を他の確認事項にまとめる。参照元が指定済みなら再質問せず、提供がなければ雛形で進める。

> 同じPCでビルドした、似た環境のDockerfileはありますか？ キャッシュを再利用したい場合は、秘密情報を除いた内容を貼るか、ファイルのパスを指定してください。先頭から共通化したい部分だけでも大丈夫です。

## 3. 構築する

1. 言語別資料に従って実行環境を決め、ビルド・依存定義がなければ生成する。必要な依存を追加し、ロックを同期する。ローカルのみならその環境にインストールし、コンテナ用ファイルは作らない。
2. コンテナ用にはプロジェクト直下に.dockerignoreを用意し、言語別資料で指定されたDockerfileを基本にする。参照元がある場合は `references/docker.md` に従い、共通化できる先頭部分を優先する。Docker単体はルート、Dev Containerは .devcontainer/ に配置する。両方必要なら別々に生成する。
3. Dev Containerでは共通のassets/devcontainer/devcontainer.jsonに言語別の設定を統合し、マウント後の同期方法を確認する。
4. 選択したツール・認証方法だけを反映する。プレースホルダーを置換し、既存の設定や配列と重複なく統合する。

## 4. 検証・報告する

- 未置換の変数、パス、JSON（既存のJSONCは対応パーサーを使う）、ロック、除外設定を確認する。秘密値を含む出力は共有しない。
- 新規構築や再ビルドが必要な場合、Docker単体はプロジェクト直下で `docker build -t <image> .`、続いて `docker run --rm <image> <言語別の確認コマンド>` を試す。Dev Containerは起動してpostCreateCommand完了後に確認する。GPUやツールは選択したものだけ個別に確認する。
- 実行先で言語別の動作確認と既存テストを確認する。失敗は原因を調べて修正・再検証する。
- 作成・変更ファイル、起動・再構築方法、確認結果、実行できなかった項目と理由、必要なログイン操作を伝える。
