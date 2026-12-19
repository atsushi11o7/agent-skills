# 認証と環境変数

CLI導入と認証は別に決める。対話ログインや既存の認証方法で足りる場合はトークンを追加しない。個人用と業務用の認証を意図せず共有しない。

- 必要な変数名だけを確認し、値をチャットに求めない。例はghのトークン認証なら GH_TOKEN（assets/tools/github.env.example）、API利用なら OPENAI_API_KEY または ANTHROPIC_API_KEY。実際の値はログ、イメージ、ビルド引数、リポジトリに残さない。
- プロジェクトルートの .env.example に空値で追記する。既存の .env は保持し、必要な場合だけ新規作成する。Gitでは .env を除外し、.env.example が追跡できることを確認する。両方をDockerのビルド対象から除外する。
- Docker単体は実行時の --env-file、Dev ContainerはrunArgsの `["--env-file", "${localWorkspaceFolder}/.env"]` を使える。ファイルが存在し、全項目が必要な場合に限る。不要な変数があれば必要な名前だけを渡す。ワークスペース全体のマウントでは .env 自体も読めるため、コンテナに渡せない秘密はマウント外で管理する。

## CLI設定の永続化

既定は追加マウントなし。希望時はプロジェクト・アカウントごとに一意のvolume名を使う。複数プロジェクトでの共有は明示的な希望がある場合のみ。設定には認証情報が含まれ得る。

| CLI | rootでのマウント先 | 必要な場合の設定 |
|---|---|---|
| Claude Code | /root/.claude | CLAUDE_CONFIG_DIR=/root/.claude |
| Codex | /root/.codex | CODEX_HOME=/root/.codex |

例えばDev Containerの mounts に `source=<project>-<account>-codex,target=/root/.codex,type=volume` を追加する。Docker単体では同じ指定を --mount に渡す。非rootでは対象ユーザーのホームに合わせる。
