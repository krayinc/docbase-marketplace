[English](README.md)

# DocBase Marketplace

[DocBase](https://docbase.io)をAIエージェントから活用するためのプラグイン集です。

## 概要

DocBase Marketplaceは、AIエージェントからDocBaseのナレッジベースを直接操作できるプラグインを提供します。自然言語での指示だけで、メモの検索・作成・編集、コメント、ユーザー・グループ管理などが行えます。

## 含まれるプラグイン

### docbase-cli

[DocBase CLI](https://www.npmjs.com/package/@krayinc/docbase-cli)を活用し、AIエージェントからDocBaseを操作するスキルです。

#### 主な機能

- **メモ操作** — 検索、取得、作成、更新、削除、アーカイブ
- **コメント** — 一覧取得、投稿、削除
- **ユーザー管理** — 検索、プロフィール取得
- **グループ管理** — 検索、取得、作成、メンバー追加・削除
- **タグ** — 一覧取得
- **グッジョブ** — 送信
- **添付ファイル** — アップロード、ダウンロード

#### 使用例

```
「DocBaseで"議事録"を検索して」
「メモID 1234567 の内容を見せて」
「今日の作業ログをDocBaseに下書きで投稿して」
「メモ 1234567 にコメントして」
「DocBaseのタグ一覧を見せて」
```

## 前提条件

- Claude Code、Gemini CLI、Codex CLI、Cursor、Antigravity など、スキル（SKILL.md）を使える AI ツールがインストール済みであること
- [DocBase CLI](https://www.npmjs.com/package/@krayinc/docbase-cli) (`@krayinc/docbase-cli`) がインストール済みであること（Node.js 24 以上が必要）
- DocBase CLIで認証済みであること（`docbase auth login`）

### DocBase CLI のインストール

```bash
npm install --ignore-scripts -g @krayinc/docbase-cli
```

### 認証

```bash
docbase auth login
```

ブラウザが開き、DocBase の OAuth 認証が始まります。認証後、トークンは自動的に保存されます。

APIトークンを使う場合は、代わりに以下の環境変数を設定します。APIトークンは [DocBaseの設定画面](https://help.docbase.io/posts/45703#アクセストークン) から取得できます。

```bash
export DOCBASE_TEAM_DOMAIN=your-team-domain
export DOCBASE_TOKEN=your-api-token
```

## インストール

### Claude Code

```
/plugin marketplace add krayinc/docbase-marketplace
/plugin install docbase-cli@docbase-marketplace
```

### Codex CLI

Codex CLI上で以下を実行します。

```
$skill-installer https://github.com/krayinc/docbase-marketplace
```

または、スキルをプロジェクトまたはユーザーの[スキルディレクトリ](https://developers.openai.com/codex/skills#install-curated-skills-for-local-use)に手動コピーします。

```bash
git clone https://github.com/krayinc/docbase-marketplace.git

# プロジェクトレベル
mkdir -p .agents/skills
cp -r docbase-marketplace/skills/use .agents/skills/

# ユーザーレベル
cp -r docbase-marketplace/skills/use ~/.agents/skills/
```

それぞれCodexを再起動してください。

### Cursor

> 現在、公式Cursorマーケットプレイスに公開のため申請中です。

#### チームマーケットプレイス

Teams/Enterpriseプランの管理者は、このリポジトリを[チームマーケットプレイス](https://cursor.com/ja/docs/plugins#-4)としてインポートできます。

1. **[プラグイン](https://cursor.com/dashboard/plugins) → チームマーケットプレイス** にアクセス
2. **+ import** をクリック
3. リポジトリURL `https://github.com/krayinc/docbase-marketplace` を入力
4. 解析されたプラグインを確認し、アクセスグループを設定して保存

チームメンバーは Cursor Settings → Plugins から `docbase` で検索してプラグインをインストールできます。

#### ローカルインストール

```bash
git clone https://github.com/krayinc/docbase-marketplace.git
cp -r docbase-marketplace/plugins/docbase-cli ~/.cursor/plugins/local/docbase-cli
```

コピー後、Cursorを再起動してください。

> **注意:** シンボリックリンクには対応していません。ファイルをコピーしてください。

### Gemini CLI

```bash
gemini extensions install https://github.com/krayinc/docbase-marketplace
```

### Antigravity

スキルをワークスペースまたはユーザーの[スキルディレクトリ](https://antigravity.google/docs/skills)にコピーします。

```bash
git clone https://github.com/krayinc/docbase-marketplace.git

# ワークスペースレベル
mkdir -p .agents/skills
cp -r docbase-marketplace/skills/use .agents/skills/

# ユーザーレベル（すべてのワークスペースで使う）
mkdir -p ~/.gemini/config/skills
cp -r docbase-marketplace/skills/use ~/.gemini/config/skills/
```

Antigravity CLI の実行中にコピーした場合は、`/skills reload` を実行するか、新しい会話を始めてください。

### そのほかのツール

スキル（SKILL.md）を読み込める AI ツールなら、`skills/use` フォルダをそのツールのスキルの置き場所にコピーすれば使えます。置き場所は各ツールのドキュメントを確認してください。

## 下書きの作成だけを確認なしで任せる（Claude Code）

Claude Code の許可設定に次の 1 行を足すと、AI は下書きの作成だけを確認なしで実行します。下書きは書いた本人にしか見えません。下書きにしない作成や、更新・削除は、これまでどおり実行の前に確認されます。

```json
{
  "permissions": {
    "allow": [
      "Bash(docbase posts create --draft *)"
    ]
  }
}
```

ユーザー全体なら `~/.claude/settings.json`、プロジェクトごとなら `.claude/settings.json` か `.claude/settings.local.json` に書きます。

- コマンドが `docbase posts create --draft` で始まるときだけ一致します。`-d` と書いたとき、`--draft` がほかのオプションより後ろにあるとき、`set -o pipefail;` などを前に付けたときは一致せず、確認されます（安全な側に倒れます）。公式スキルは、この形で書くよう AI に案内しています。
- `posts create` には `--draft` を打ち消すオプションがありません。`--scope group` などを一緒に付けても下書きのままで、ほかの人には見えません。
- 本文をファイルに書いてから `--body-file` で渡すと、ファイルの書き込みで確認されることがあります。公式スキルは、ファイルを作らずにヒアドキュメントで渡す（`--body-file -`）よう案内しています。
- Codex CLI・Gemini CLI・Cursor にもコマンドごとに許可を決める設定がありますが、同じように使えるかは確かめていません。

## 作者

[KRAY Inc.](https://kray.jp)

## ライセンス

MIT
