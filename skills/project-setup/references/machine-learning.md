# 機械学習

言語資料の基本構成に以下を追加する。再利用するロジックはパッケージに置き、notebooks/は探索用、scripts/は単発の実行用に使う。

```text
<project-name>/
├── configs/config.yaml
├── data/
│   ├── raw/          # 元データは加工しない
│   └── processed/
├── experiments/      # 実験結果・ログ
├── notebooks/
└── scripts/
```

- パッケージがある場合、選択済みのパッケージ内に datasets/、models/、training/、evaluation/ を追加する。スクリプトのみの場合は省略する。
- assets/machine-learning/config.yaml.template を configs/config.yaml に配置し、データのパスがプロジェクトルートからの相対パスと一致することを確認する。
- assets/machine-learning/gitignore.template をプロジェクト直下の .gitignore に重複なく追記する。data/raw/、data/processed/、experiments/ では各 .gitkeep だけを追跡し、仮のファイル名（例 data/raw/sample.csv）が除外されることを確認する。
