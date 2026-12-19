# Python

## 名前と配置

- プロジェクト名をREADMEの見出しに使う。配布名（`<package-name>`）は小文字のハイフン区切り、import名（`<import-name>`）はアンダースコア区切りを推奨する。例は my-project と my_project。先頭が数字、予約語、既存モジュールとの衝突などがあれば別名を提案する。

## 基本構成

まず自作コードをパッケージとしてインストールするか決め、次に配置を選ぶ。再利用・配布・MLではsrcを推奨する。srcではプロジェクト直下から実行してもソースが直接importされにくく、インストール設定の不備に気づきやすい。flatでは直下のコードを直接読み込めるため、パッケージ化した場合は環境構築後に隔離モードでも確認する。小さなパッケージを直下に置きたい場合はflat、単発の処理だけなら未パッケージのスクリプト構成を提案する。

```text
<project-name>/
├── src/<import-name>/__init__.py
├── tests/test_smoke.py
├── .gitignore
├── AGENTS.md
└── README.md
```

全構成でassets/AGENTS.md.templateとassets/python/配下のREADME、テストの雛形を使う。README.mdとAGENTS.mdの `<source-path>` は下表のコードの配置先（パッケージならディレクトリ）で置換する。tests/は必ず作る。AGENTS.mdには言語をPython、テスト先をtests/と記載し、`<package-structure>` に配布名・import名・配置方式、またはスクリプトのみであることを書く。

| 構成 | コードの配置 |
|---|---|
| src・パッケージあり | 上図の通り |
| flat・パッケージあり | `<import-name>`/__init__.py |
| flat・スクリプトのみ | 直下の main.py |

パッケージでは空の __init__.py を作り、配下のサブパッケージにも置く。スクリプトのみの場合は main.py.template を使い、テストを以下に差し替える。

```python
from main import main


def test_main():
    assert main() == 0
```

## 検証と引き継ぎ

新規の.gitignoreには https://raw.githubusercontent.com/github/gitignore/main/Python.gitignore を使う。ソースとテストの配置、import名、パッケージ境界が一致することを確認する。Pythonがあれば生成した各ファイルをast.parseで構文確認する。配布名、import名、配置方式をenvironment-setupに引き継ぐ。
