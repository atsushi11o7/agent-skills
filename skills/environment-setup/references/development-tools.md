# 追加ツール

CPU・GPU共通。CLIとエディタ拡張は個別に選択する。コンテナ用CLIは assets/tools/ の該当断片だけをDockerfileのパッケージ導入後、WORKDIRの前に挿入する。導入元やバージョンは利用先の規約を優先し、既存のFeatureなどで導入済みなら重複させない。

| 選択 | CLI断片 | VS Code拡張 | 動作確認 |
|---|---|---|---|
| GitHub CLI | github-cli.Dockerfile | なし | gh --version |
| Claude Code | claude-code.Dockerfile | anthropic.claude-code | claude --version |
| Codex | codex.Dockerfile | openai.chatgpt | codex --version |
| Notebook | 下記のPython依存 | ms-toolsai.jupyter | python -c "import ipykernel" |

ローカルではDockerfile断片を実行せず、既存のCLIを確認し、希望されたものだけホストに合う導入方法を使う。

## Notebook

開発用なら `uv add --dev ipykernel` で依存とロックを更新する。JupyterLab本体は必要な場合だけ追加する。通常はエディタで仮想環境のPythonを選ぶ。名前付きカーネルを希望した場合のみ同期後に以下を実行する。

```bash
python -m ipykernel install --sys-prefix --name <kernel-name> --display-name "Python (<project-name>)"
```

カーネル名には英数字、ハイフン、ドット、アンダースコアを使う。Dev ContainerではpostCreateCommandの同期成功後に実行する。
