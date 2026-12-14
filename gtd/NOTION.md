# The GTD databases in Notion

Schema and mechanics for Peter's TODO and Projects databases. The
system-level picture (flow, lifecycle, status meanings) is in
`SYSTEM.md`; general Notion access — which path, which CLI — is the
notion skill (`utils/notion/`).

## Schema (as of 2026-09-29)
- TODO db id: `8ca2abf0828642019c4747d69eb65a71` — `Task` (title), `Status` (status: TODO / Parked / Doing / Done / Not Doing), `Project` (relation), `Priority` (select P0/P1/P2), `Due` (date), `Blocked by`/`Blocking` (self-relations). Button props `Park`, `Doing`, `Done`, `Revive` set Status in the UI — set `Status` directly via API instead.
- Projects db id: `db1d8746-4de1-4cd9-9cf6-9c44accbfa89` — title prop is `Project`; status options: To Do / Waiting / Doing / Done / Not Doing. Set a todo's project via `Project.relation: [{id: <project page id>}]`.

## Conventions
- Peter's convention: **title = the action to take**; details go in the page body (via `PATCH /blocks/<page_id>/children`) only if needed. Logistics stay out of titles.
- Priority: P0 = top, P1 = default, P2 = lower — leave unset on new todos; Peter triages himself. A due date is a real commitment.
- Umbrella and step todos cross-link both ways.
- Peter processes his own intake; items move between Google Tasks and Notion only when he asks.
- Chat report = completion signal: when Peter reports in chat that a todo is done, that report stands as the "asked for the change" case for that todo. The mechanics are owned by the **todo-update** skill; follow it.
