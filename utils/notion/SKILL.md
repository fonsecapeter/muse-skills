---
name: "notion"
description: "Access Peter's Notion through its API"
---

# Notion

## Purpose
Peter's Notion workspace. Two access paths exist — use the right one
(see "Which path" below). This skill is the access layer only; domain
schemas live with their domains (the GTD databases' schema is in
`gtd/NOTION.md`).

## Which path to use
The CLIs live in the legacy-notion connector
(`~/workspace/custom-connectors/custom.legacy-notion/bin/`), next to the
credential they use; this skill is the model and the two-path rule.

- **Cron scripts** (gtd-counts, due-todos, todo-summary):
  `notion-api` — the custom REST integration. It has no usage caps and
  is what the morning crons depend on. These stay on it unless Peter
  says otherwise.
- **Interactive / agentic work** (searching, reading pages, one-off lookups):
  `notion-query` — the official Notion connector (MCP). Better for
  exploration, but its query operation draws on a shared workspace
  allowance that is easy to exhaust (11 queries on 2026-12-10, then
  capped for about an hour; rows mode shares the allowance, view mode
  is exempt). Search and fetch are not capped.

## Tooling
`notion-api` (custom REST; other skills' CLIs call this, never reimplement):
`notion-query` (official MCP; SQL over collection URLs):

```sh
~/workspace/custom-connectors/custom.legacy-notion/bin/notion-api GET /users/me                      # auth check
~/workspace/custom-connectors/custom.legacy-notion/bin/notion-api GET /databases/<database_id>       # schema
~/workspace/custom-connectors/custom.legacy-notion/bin/notion-api POST /databases/<database_id>/query \
  --data '{"filter":{"property":"Status","status":{"does_not_equal":"Done"}},"page_size":100}'
```

```sh
~/workspace/custom-connectors/custom.legacy-notion/bin/notion-query <database-id | collection-url> "<sql>"
# e.g. notion-query 8ca2abf0828642019c4747d69eb65a71 \
#   'SELECT Task, Status FROM "{collection}" WHERE Status = '"'"'TODO'"'"' LIMIT 10'
# {collection} is replaced with the resolved collection URL. Database UUIDs
# are resolved via notion-fetch and cached beside the CLI.
# For search/fetch/one-off reads, `notion-cli` (see /opt/hatch/skills/notion/SKILL.md)
# can also be used directly.
```

## Operating Rules
1. Read-only by default — only write when Peter explicitly asks.
2. Requests go to api.notion.com only.
3. Workspace membership does not prove page-level access. Before
   saying sharing is set right, verify recipient-side visibility of
   the specific page or database; when the API does not expose page
   permissions, say page permissions are unverified. Share the
   narrowest page or database, not a parent that may contain pages
   not meant for the recipient.

## Dependencies
- record-learning (bin/record-learning) — learning loop

## Learning loop

Owned by the record-learning skill (see Dependencies). Record with
`~/workspace/custom-skills/record-learning/bin/record-learning notion "<learning>"`.
