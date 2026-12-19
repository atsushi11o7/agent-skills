# 設計方針

必要な軸の資料を組み合わせる。例えばPythonで機械学習をする場合は、python.mdで基本構成を決め、machine-learning.mdの差分を加える。

| 軸 | 例 | 決定する内容 |
|---|---|---|
| Language | Python、Go、TypeScript | パッケージ構成 |
| Project Type | ML、Backend、CLI | 用途別のディレクトリ、設定、除外規則 |
| Framework | FastAPI、Next.js | フレームワーク固有の配置 |
| Architecture | Layered、Feature-based | アプリケーション内部の構成 |

## 組み合わせ方

- ユーザーの指定と既存のAGENTS.mdやCLAUDE.mdを確認し、矛盾があれば変更前に解消する。
- 資料間で配置が競合したら、フレームワーク固有の要件、言語の慣習、用途・アーキテクチャの推奨、一般方針の順で優先する。
- 用途別の資料は、言語資料で決めた配置先を使う。例えばflatならML用のサブパッケージも直下のパッケージ内に置く。
- 新しい軸は必要になった時点で追加する。判断基準はreferences/に、再利用するファイルや追記部分はassets/に置く。
