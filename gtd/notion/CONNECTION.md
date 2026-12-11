# Notion connection

How Peter's Notion is connected. Verified against
[Notion's API docs](https://developers.notion.com) and live-tested 2026-09-11.

## Two integrations (do not confuse them)
- **"Notion Custom" (this file)** — the hand-built internal integration
  token + the legacy-notion connector's `notion-api` CLI
  (`~/workspace/custom-connectors/custom.legacy-notion/bin/notion-api`).
  The only uncapped path; the GTD crons depend on it. Keep.
- **"Notion" (official Meta connector)** — connected in Peter's Muse app,
  usable from the runtime via `notion-cli` (MCP). Good for interactive
  search/fetch, but its query operation draws on a shared workspace
  allowance (exhausted after 11 queries on 2026-12-10, resets in about
  an hour) — it cannot run the cron query workloads. Notion's paid MCP
  tier is what lifts the cap.

## Credential

- The stored credential (`custom.notion`) is an internal integration
  secret created at https://www.notion.com/myintegrations (Configuration
  tab → "Internal Integration Secret").
