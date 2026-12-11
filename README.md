[日本語](README.ja.md)

# DocBase Marketplace

A collection of plugins for using [DocBase](https://docbase.io) from AI agents.

## Overview

DocBase Marketplace provides plugins that let AI agents directly operate your DocBase knowledge base. With natural language instructions, you can search, create, and edit memos, post comments, manage users and groups, and more.

## Plugins

### docbase-cli

A skill that enables AI agents to operate DocBase through the [DocBase CLI](https://www.npmjs.com/package/@krayinc/docbase-cli).

#### Features

- **Memos** — Search, get, create, update, delete, archive
- **Comments** — List, create, delete
- **Users** — Search, get profile
- **Groups** — Search, get, create, add/remove members
- **Tags** — List all tags
- **Good Jobs** — Send a "Good Job" reaction
- **Attachments** — Upload, download

#### Usage Examples

```
"Search DocBase for meeting notes"
"Show me memo ID 1234567"
"Post today's work log as a draft to DocBase"
"Add a comment to memo 1234567"
"List all tags on DocBase"
```

## Prerequisites

- An AI tool that can use skills (SKILL.md), such as Claude Code, Gemini CLI, Codex CLI, Cursor, or Antigravity, installed
- [DocBase CLI](https://www.npmjs.com/package/@krayinc/docbase-cli) (`@krayinc/docbase-cli`) installed (requires Node.js 24 or later)
- Authenticated with DocBase CLI (`docbase auth login`)

### Install DocBase CLI

```bash
npm install --ignore-scripts -g @krayinc/docbase-cli
```

### Authentication

```bash
docbase auth login
```

A browser opens and starts the DocBase OAuth flow. The token is saved automatically after authentication.

To use an API token instead, set the following environment variables. You can generate an API token from your [DocBase settings](https://help.docbase.io/posts/45703#アクセストークン).

```bash
export DOCBASE_TEAM_DOMAIN=your-team-domain
export DOCBASE_TOKEN=your-api-token
```

## Installation

### Claude Code

```
/plugin marketplace add krayinc/docbase-marketplace
/plugin install docbase-cli@docbase-marketplace
```

### Codex CLI

Run the following in Codex CLI:

```
$skill-installer https://github.com/krayinc/docbase-marketplace
```

Or manually copy the skill to your project or user [skills directory](https://developers.openai.com/codex/skills#install-curated-skills-for-local-use):

```bash
git clone https://github.com/krayinc/docbase-marketplace.git

# Project-level
mkdir -p .agents/skills
cp -r docbase-marketplace/skills/use .agents/skills/

# Or user-level
cp -r docbase-marketplace/skills/use ~/.agents/skills/
```

Restart Codex after installation.

### Cursor

> The plugin is currently under review for publication on the official Cursor Marketplace.

#### Team Marketplace

Admins on Teams/Enterprise plans can import this repository as a [team marketplace](https://cursor.com/docs/plugins#add-a-team-marketplace):

1. Go to **[Plugins](https://cursor.com/dashboard/plugins) → Team Marketplaces**
2. Click **+ Import**
3. Enter the repository URL: `https://github.com/krayinc/docbase-marketplace`
4. Review parsed plugins, configure access groups, then save

Team members can search for `docbase` in Cursor Settings → Plugins to install the plugin.

#### Local Installation

```bash
git clone https://github.com/krayinc/docbase-marketplace.git
cp -r docbase-marketplace/plugins/docbase-cli ~/.cursor/plugins/local/docbase-cli
```

Restart Cursor after copying.

> **Note:** Symbolic links are not supported. You must copy the files.

### Gemini CLI

```bash
gemini extensions install https://github.com/krayinc/docbase-marketplace
```

### Antigravity

Copy the skill to your workspace or user [skills directory](https://antigravity.google/docs/skills):

```bash
git clone https://github.com/krayinc/docbase-marketplace.git

# Workspace-level
mkdir -p .agents/skills
cp -r docbase-marketplace/skills/use .agents/skills/

# Or user-level (available in all workspaces)
mkdir -p ~/.gemini/config/skills
cp -r docbase-marketplace/skills/use ~/.gemini/config/skills/
```

If you copy the skill while Antigravity CLI is running, run `/skills reload` or start a new conversation.

### Other tools

Any AI tool that loads skills (SKILL.md) can use this skill: copy the `skills/use` folder to that tool's skills directory. See the tool's documentation for the location.

## Allowing only draft creation without confirmation (Claude Code)

Add the following rule to your Claude Code permission settings, and the agent can create drafts without asking. A draft is visible only to its author. Creating a memo that is not a draft, and updating or deleting memos, still ask for confirmation as before.

```json
{
  "permissions": {
    "allow": [
      "Bash(docbase posts create --draft *)"
    ]
  }
}
```

Put it in `~/.claude/settings.json` for all projects, or in `.claude/settings.json` or `.claude/settings.local.json` for one project.

- The rule matches only commands that start with `docbase posts create --draft`. If the agent writes `-d`, puts `--draft` after other options, or adds something like `set -o pipefail;` in front, the rule does not match and Claude Code asks for confirmation (it fails safe). The official skill tells the agent to write the command in the matching form.
- `posts create` has no option that cancels `--draft`. Even with `--scope group` or similar, the memo stays a draft and nobody else can see it.
- Writing the body to a file and passing it with `--body-file` may ask for confirmation for the file write. The official skill tells the agent to pass the body with a heredoc (`--body-file -`) instead of creating a file.
- Codex CLI, Gemini CLI, and Cursor also have per-command permission settings, but we have not checked whether they work the same way.

## Author

[KRAY Inc.](https://kray.jp)

## License

MIT
