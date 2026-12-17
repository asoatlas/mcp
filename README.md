<p align="center"><img src="assets/icon.png" width="96" alt="ASO Atlas"></p>

# ASO Atlas MCP server

[ASO Atlas](https://asoatlas.com) is an App Store Optimization tool for App Store and Google Play apps: keyword research with Apple-reported search popularity and a difficulty score, daily rank tracking in 59 storefronts, competitor keyword gaps, a metadata optimizer and your own App Store Connect performance.

This repository holds the public manifests for its hosted MCP server, so any MCP client can research keywords and act on your ASO Atlas account mid-conversation.

- **Server URL:** `https://asoatlas.com/mcp` (Streamable HTTP)
- **Auth:** OAuth 2.1 with PKCE and dynamic client registration, or a personal access token for headless agents
- **Docs:** https://asoatlas.com/docs/connect-your-ai
- **Listed in:** the [Claude connector directory](https://claude.ai/directory/aso-atlas), the [ChatGPT plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6acfae72f790819188c13c078f5c0323), the [official MCP Registry](https://registry.modelcontextprotocol.io), the [GitHub MCP Registry](https://github.com/mcp/com.asoatlas/mcp) and [Glama](https://glama.ai/mcp/connectors/com.asoatlas/mcp)
- **Skills:** ten ASO skills built on this server (keyword research, metadata, audits, competitor gaps, weekly reviews and more) at [asoatlas/aso-skills](https://github.com/asoatlas/aso-skills): `npx skills add asoatlas/aso-skills`
- **Requires:** an ASO Atlas account with an active subscription ($9/month, unlimited apps and keywords)

## Install

### Claude

Claude.ai (web or desktop): [open ASO Atlas in the Claude connector directory](https://claude.ai/directory/aso-atlas), click Connect and approve the consent screen. Or Settings → Connectors → Add custom connector → paste the server URL.

Claude Code:

```bash
claude mcp add --transport http asoatlas https://asoatlas.com/mcp
```

Or install this repository as a plugin, which adds the server together with a skill that teaches Claude how to read popularity and difficulty:

```bash
claude plugin marketplace add asoatlas/mcp
claude plugin install aso-atlas@asoatlas-mcp
```

### Cursor

[Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=asoatlas&config=eyJ1cmwiOiJodHRwczovL2Fzb2F0bGFzLmNvbS9tY3AifQ==), or in `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "asoatlas": { "url": "https://asoatlas.com/mcp" } } }
```

### VS Code

```bash
code --add-mcp '{"name":"asoatlas","type":"http","url":"https://asoatlas.com/mcp"}'
```

### Gemini CLI

```bash
gemini extensions install https://github.com/asoatlas/mcp
```

The extension adds the server and the same skill. Sign in with `/mcp auth asoatlas`.

### Google Antigravity

In `mcp_config.json` (Agent panel → MCP Servers → Manage → View raw config):

```json
{ "mcpServers": { "asoatlas": { "serverUrl": "https://asoatlas.com/mcp" } } }
```

Or install this repository as an Antigravity plugin, which adds the server together with the skill:

```bash
agy plugin install https://github.com/asoatlas/mcp
```

### Kiro

[Add to Kiro](https://kiro.dev/launch/mcp/add?name=asoatlas&config=%7B%22url%22%3A%22https%3A%2F%2Fasoatlas.com%2Fmcp%22%7D), or in `.kiro/settings/mcp.json`:

```json
{ "mcpServers": { "asoatlas": { "url": "https://asoatlas.com/mcp" } } }
```

### Windsurf

In `~/.codeium/windsurf/mcp_config.json`:

```json
{ "mcpServers": { "asoatlas": { "serverUrl": "https://asoatlas.com/mcp" } } }
```

### Cline, Kilo Code and Roo Code

MCP Servers → Remote Servers → name `asoatlas`, URL `https://asoatlas.com/mcp`, transport Streamable HTTP.

### Goose

`goose configure` → Add Extension → Remote Extension (Streamable HTTP) → `https://asoatlas.com/mcp`.

### LM Studio

[Add to LM Studio](lmstudio://add_mcp?name=asoatlas&config=eyJ1cmwiOiJodHRwczovL2Fzb2F0bGFzLmNvbS9tY3AifQ==)

### Codex

Install this repository as a plugin, which adds the server together with the same skill:

```bash
codex plugin marketplace add asoatlas/mcp
codex plugin add aso-atlas@asoatlas
codex mcp login asoatlas
```

Or only the server, in `~/.codex/config.toml`:

```toml
[mcp_servers.asoatlas]
url = "https://asoatlas.com/mcp"
```

then `codex mcp login asoatlas` to approve the consent screen.

### ChatGPT

[Open ASO Atlas in the ChatGPT plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6acfae72f790819188c13c078f5c0323), connect it and approve the ASO Atlas consent screen. Then type `@ASO Atlas` in a chat or pick it from the plus menu.

### Hermes Agent, containers and other headless clients

The OAuth callback cannot reach a client that runs on a server, so create a personal access token under **Settings → Connect your AI** on asoatlas.com and send it as a header:

```yaml
mcp_servers:
  asoatlas:
    url: https://asoatlas.com/mcp
    headers:
      Authorization: Bearer YOUR_TOKEN
```

Any other client that speaks MCP over HTTP works the same way: give it the URL, then either complete the OAuth prompt or configure the bearer header.

## Tools

Everything is scoped to the signed-in user's own account. Read tools never change anything; write tools change the ASO Atlas account only, never the App Store listing itself.

| Tool | Kind | What it does |
|---|---|---|
| `list_tracked_apps` | read | The apps you track, with the ids the other tools take |
| `get_dashboard` | read | Per-app top 10 / top 50 counts, visibility trend, biggest moves |
| `get_app` | read | One app in depth: keywords with rank, popularity, difficulty; competitors; keyword gap |
| `get_app_optimizer` | read | Metadata analysis for one storefront: coverage, missing terms, character budgets |
| `get_app_performance` | read | App Store Connect digest: funnel, monetization, health, territories |
| `get_performance_series` | read | Daily history of one App Store Connect metric, optionally split by dimension |
| `research_keywords` | read | Popularity, difficulty and result count for up to 50 terms in a storefront |
| `app_ranking_keywords` | read | Reverse lookup: what any App Store app ranks for |
| `keyword_suggestions` | read | Autocomplete ideas for a seed term |
| `list_keyword_lists` / `get_keyword_list` | read | Saved research collections |
| `track_app` / `untrack_app` | write | Start or stop tracking an app |
| `add_keywords` / `remove_keyword` | write | Track or drop keywords per storefront |
| `add_competitor` / `remove_competitor` | write | Manage the competitors behind the keyword gap |
| `change_app_market` | write | Move an app to another storefront |
| `refresh_app` | write | Queue a fresh rank, rating and review check |
| `save_metadata_draft` | write | Save a title / subtitle / keyword-field draft for the optimizer |
| `create_keyword_list` / `add_keyword_to_list` / `remove_keyword_from_list` | write | Manage keyword lists |

Every tool carries `readOnlyHint`, `destructiveHint` and `openWorldHint` annotations; destructive tools delete ranking history and say so in their description.

## What is in this repository

- `server.json`: the entry published to the [official MCP Registry](https://registry.modelcontextprotocol.io) as `com.asoatlas/mcp`
- `.claude-plugin/plugin.json` + `.claude-plugin/marketplace.json` + `.mcp.json` + `skills/aso-atlas/SKILL.md`: a Claude Code plugin bundling the server with a skill
- `.cursor-plugin/plugin.json` + `.cursor-plugin/mcp.json`: the Cursor (Grok Build) plugin manifest, with the skill and the hosted server
- `plugin.json` + `mcp.json`: the same as an [Agent Plugin](https://agent-plugins.org) for Codex (OpenAI settings under `extensions.com.openai`) and compatible clients; `.agents/plugins/marketplace.json` makes the repository a Codex marketplace
- `gemini-extension.json`: a Gemini CLI extension (server + the skill)
- `.antigravity-plugin/plugin.json` + `mcp_config.json`: an Antigravity plugin (server + the skill); `plugins/aso-atlas/` holds the same without the skill
- `SETUP.md`: the connection walkthrough a client can follow after install

The server itself is part of the ASO Atlas web application and is not open source. The manifests and skill here are MIT licensed.

## Privacy Policy

The server only ever reads and writes the signed-in user's own ASO Atlas data. Privacy policy: https://asoatlas.com/privacy. Terms: https://asoatlas.com/terms. Support: support@asoatlas.com.
