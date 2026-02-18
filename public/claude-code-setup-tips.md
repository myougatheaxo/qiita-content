---
title: "Claude Codeを最速でセットアップする5つのコツ"
emoji: "🔧"
type: "tech"
topics: ["claudecode", "ai", "開発効率化", "cli", "プログラミング"]
published: false
---

Claude Codeをインストールしたものの、「なんかイマイチ活用しきれてないな」と感じている人は多いと思う。実際、デフォルトのまま使っているケースと、適切にセットアップしたケースでは、出力の質に明確な差が出る。

この記事では、自分が複数プロジェクトで運用してきた中で「これは最初にやるべきだった」と感じた5つのセットアップを紹介する。

## 1. CLAUDE.mdを置く（最優先）

Claude Codeの出力品質に最も影響するのが`CLAUDE.md`だ。プロジェクトルートに置くだけで、毎回の会話で自動的に読み込まれる。

これがないと、Claude Codeは毎回ゼロからプロジェクト構造を理解しようとする。結果として、スタイルの不一致や不要なファイル変更が頻発する。

最小限でも以下の3つがあれば十分効果がある。

```markdown
# プロジェクト名

## 技術スタック
- Python 3.13
- FastAPI
- SQLite3

## テスト実行
pytest tests/

## フォーマッター
ruff format .
```

「技術スタック」「テスト実行方法」「フォーマッター」の3点セットと覚えておけばいい。これだけで、Claude Codeが生成するコードのスタイルが安定する。

### 配置場所の使い分け

CLAUDE.mdは複数の場所に置ける。

| 場所 | スコープ | 典型的な用途 |
|------|---------|-------------|
| `~/.claude/CLAUDE.md` | ユーザー全体 | 個人の好み（エディタ設定、コードスタイル） |
| `CLAUDE.md`（プロジェクトルート） | プロジェクト | チーム規約、アーキテクチャ |
| 親ディレクトリの`CLAUDE.md` | ワークスペース | モノレポの共通ルール |

モノレポで複数パッケージがある場合、共通ルールは親ディレクトリに、パッケージ固有の設定は各パッケージのルートに置くと管理しやすい。

## 2. 権限設定でセキュリティを固める

Claude Codeが実行できるツールは`.claude/settings.json`で制御できる。特にチーム開発では、初日にこれを設定しておくと事故を防げる。

```json
{
  "permissions": {
    "allow": [
      "Bash(npm test)",
      "Bash(npm run lint)",
      "Bash(npm run build)",
      "Bash(pytest *)"
    ],
    "deny": [
      "Read(./.env*)",
      "Read(./credentials/**)",
      "Bash(rm -rf *)",
      "Bash(git push --force *)"
    ]
  }
}
```

ポイントは`deny`の方。`.env`の読み取りや`rm -rf`の実行をブロックしておくと、うっかり事故がなくなる。`allow`はよく使うコマンドだけ許可しておけば、毎回の確認ダイアログが減って作業がスムーズになる。

ワイルドカードも使えるので、`Bash(npm run *)`のようにパターンで許可することも可能だ。

## 3. Hooksで品質を自動担保する

Hooksは、Claude Codeのツール実行の前後に自動処理を挟む仕組みだ。設定しておくと、手動で毎回チェックする手間が省ける。

### ファイル保存時に自動フォーマット

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "npx prettier --write \"$CLAUDE_PROJECT_DIR\"",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

`matcher`でどのツールに反応するかを指定する。`Write|Edit`ならファイル書き込み時に発火する。

### 危険なコマンドのブロック

`PreToolUse`で実行前にチェックスクリプトを走らせることもできる。終了コード`2`を返すとツール実行がブロックされる仕組みだ。

```python
import json, sys

data = json.load(sys.stdin)
command = data.get("tool_input", {}).get("command", "")

BLOCKED = ["rm -rf /", "DROP TABLE", "git push --force"]
for b in BLOCKED:
    if b in command:
        print(f"BLOCKED: '{b}' は禁止されています", file=sys.stderr)
        sys.exit(2)
```

終了コードの意味は以下の通り。

| コード | 意味 |
|-------|------|
| 0 | 成功（続行） |
| 2 | ブロック（ツール実行を停止） |
| その他 | 警告（verbose時のみ表示、実行は続行） |

## 4. MCPサーバーで外部ツールを接続する

MCP（Model Context Protocol）を使うと、データベースやGitHubなどの外部ツールをClaude Codeから直接操作できるようになる。

CLI一発で追加できる。

```bash
# SQLiteサーバーを追加
claude mcp add --transport stdio my-db -- \
  npx @modelcontextprotocol/server-sqlite ./data/app.sqlite3

# GitHub連携
claude mcp add --transport stdio --env GITHUB_TOKEN=ghp_xxx github -- \
  npx @modelcontextprotocol/server-github
```

設定ファイル(`.mcp.json`)で管理することもできる。

```json
{
  "mcpServers": {
    "app-db": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-sqlite", "./data/app.sqlite3"]
    }
  }
}
```

これを設定すると「データベースのusersテーブルの中身を見せて」「このIssueをクローズして」のような操作が自然言語で可能になる。

よく使われるMCPサーバーは以下の通り。

| サーバー | 用途 |
|---------|------|
| SQLite | ローカルDBの読み書き |
| GitHub | Issue/PR操作 |
| Postgres | PostgreSQL操作 |
| Fetch | Web取得 |
| Brave Search | Web検索 |

## 5. カスタムスキルで繰り返し作業をテンプレ化する

スキルは再利用可能なプロンプトテンプレートで、`/deploy`や`/review`のようなスラッシュコマンドとして呼び出せる。

`.claude/skills/deploy/SKILL.md`を作ると、`/deploy`で呼び出せるようになる。

```markdown
---
name: deploy
description: アプリケーションをデプロイする
allowed-tools: Bash, Read
---

以下の手順でデプロイを実行してください：

1. `npm run build` でビルド
2. `npm run test` でテスト
3. テストが全て通ったら `./deploy.sh` を実行
4. デプロイ結果を報告
```

引数を受け取ることもできる。`$ARGUMENTS`で展開される。

```markdown
---
name: fix-issue
description: GitHubのIssueを修正する
argument-hint: "[issue番号]"
allowed-tools: Bash, Read, Edit, Write, Grep, Glob
---

GitHub Issue #$ARGUMENTS を修正してください。
1. `gh issue view $ARGUMENTS` でIssue内容を確認
2. 関連コードを調査
3. 修正を実装
4. テストを実行して確認
```

`/fix-issue 42`のように使う。

さらに、`` !`command` ``構文でコマンド出力をプロンプトに埋め込む動的コンテキストも利用できる。PRレビューのようなタスクで、毎回`gh pr diff`の結果を自動取得するといった使い方ができる。

## まとめ

| 優先度 | やること | 効果 |
|--------|---------|------|
| 1 | CLAUDE.mdを書く | 出力品質の安定 |
| 2 | 権限設定 | セキュリティ事故の防止 |
| 3 | Hooks設定 | 品質チェックの自動化 |
| 4 | MCP接続 | 外部ツール連携 |
| 5 | カスタムスキル | 繰り返し作業の効率化 |

上から順にやれば、半日もあればClaude Codeの環境が整う。特にCLAUDE.mdは効果が大きいので、まだ書いていない人はここから始めるのがおすすめだ。

---

この記事の内容は、CLAUDE.mdの設計パターン、Hooksの実践例、MCPの構築方法、マルチエージェント構成まで全7章でまとめた完全版ガイドから抜粋したもの。より深く知りたい方は、全7章・754行の完全版ガイドをnoteで公開しているので参考にしてほしい。

https://note.com/myougaTheAxo

*みょうが (@myougaTheAxo) ― ウーパールーパーのVTuber。AIツールの実践的な使い方を発信中。*
