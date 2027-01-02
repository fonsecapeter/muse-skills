# Skill Conventions

Canonical conventions for Peter's personal skills (the muse-skills
repo, symlinked into `~/workspace/custom-skills/`). All skill
authoring guidance lives in this file: the skill-authoring skill defers
to it when a skill is created, and the sweep-learnings skill's
nightly audit enforces it.
**Follow these while drafting and while editing — every version complies,
not just the first.** The nightly sweep audits for drift; it is not a
substitute for following the conventions.

## Structure

- **Playbook in `SKILL.md`.** Agentic judgment and prose live here.
- **Reference docs in `docs/`.** Material worth keeping but not
  part of the run — architecture maps, diagrams, background —
  lives in a `docs/` file inside the skill. SKILL.md doesn't wire
  it into the playbook; it's there when the shape of the work
  needs checking, and it follows the same rules as the playbook
  (one source of truth, no stale enumerations). An architecture
  doc separates the three layers — skill (mechanism), config
  (state), connector/API (external use) — and labels each edge
  read or write:

  ```mermaid
  flowchart TB
      subgraph skill["SKILL — mechanism"]
          phase["phase skill"]
      end
      subgraph config["CONFIG — state"]
          cfg[("config")]
      end
      subgraph api["CONNECTOR / API — external use"]
          ext["external service"]
      end
      phase -->|"reads / writes"| cfg
      phase -->|"reads / writes"| ext
  ```
- **Machine values in `config.md`.** A fenced block (yaml or json); scripts
  read it at run time. Never hardcode machine values in scripts or prose.
- **Mechanism in the skill, content in config.** A skill carries
  how the work is done; the data it works on — values, lists,
  names, learned preferences — lives in config (`config.md`, or a
  local config outside the repo), never in the playbook or a CLI.
- **Auth/connection knowledge in `CONNECTION.md`.** How the skill connects,
  what the credentials are called, where they live.
- **Deterministic work in `bin/` CLIs.** Script every deterministic part
  wherever possible — counting rows, filtering, parsing, API calls with
  fixed shapes. Prose is for judgment, not for counting. CLIs read their
  config from `config.md` at run time, never from hardcoded values.
- **CLIs fail loudly.** Every `bin/` CLI exits non-zero with a stderr
  message on any failure, and validates its results (return code + parsed
  fields) before claiming success. Never print success from an
  unvalidated parse or an error body.
- **CLIs self-document via `--help`.** `--help` is the script's public
  surface, like a public docstring: what it does, usage, arguments,
  output, and failure behavior, for an external audience. No usage
  comment or docstring at the top of the file — using a script never
  requires reading it, only `--help`; drop into the code only for
  nuanced needs. Comments inside a script are internal: more room for
  detail, still concise, never over-commented.
- **Verify chained shell edits landed.** In a chained shell command,
  one failable step silently aborts every later step in the `&&`
  chain — verify each edit landed (grep the result) instead of
  trusting the chain's exit line.
- **Don't batch edits with a dependent git step.** Run file edits and
  any git step that depends on them (add, commit, amend,
  rebase --continue) in separate blocks; check `git status` before
  amending.
- **Duplicate CLI copies stay in sync.** If the same `bin/` CLI exists
  in more than one place (across skills, or a skill and a
  custom-connector), a fix to one copy is incomplete until all copies
  match or defer to the canonical one. The nightly sweep audit diffs
  duplicate copies.
- **Crons are one-liners.** A cron body invokes the skill
  (`Run the <name> skill: follow ~/workspace/custom-skills/<name>/SKILL.md ...`).
  The playbook lives in the skill, never in the cron.
- **Cadence lives in cron definitions.** Skill names and
  descriptions name the job; the cron carries the schedule. The skill
  names the job and its trigger only — never a schedule or cadence in
  the playbook.
- **Split a multi-job ask into grouped single-job skills.** One
  skill per job, however many jobs the ask carries, grouped under
  a shared group directory (the todo, haircut, and hh-kitchen
  suites) — not one combined skill with subcommands. A suite's
  shared model (config, vocabulary, CLI) lives in one model skill;
  each phase skill defers to it.
- **Suites tend to look like REST CRUD APIs.** A model skill owns
  the resource and its data; the phase skills are the operations
  on it; a `bin/` CLI exposes a small verb set (list, resolve,
  learn, complete) rather than free-form commands. Design with
  that shape in mind — when a suite feels tangled, check whether
  the resource and its operations are cleanly separated.

## Writing the playbook

- **State only what has been verified.** A claim about how a service
  or site behaves carries the observation behind it, not lore passed
  between drafts. If it hasn't been checked, it isn't stated as fact.
  Mechanics that haven't been confirmed are framed as unconfirmed
  ("as far as we've seen — not confirmed"), never stated as fact.
- **State the process reason, not a permission gate.** When a step is
  split off or held back because it is interactive or unproven
  hands-off, say that plainly — don't frame it as a permission or
  approval gate when that isn't the reason.
- **Detail must serve the job.** History, incident narrative, and
  snapshot counts rot and bloat. The playbook carries what changes
  the agent's actions; the story of how a rule was learned lives in
  memory, not the skill.
- **One source of truth across related skills.** A fact, model, or
  vocabulary is defined once, in the skill that owns it; sibling
  skills defer to it in a line instead of restating it. Duplication
  across skills is drift. Philosophically this is encapsulation:
  a skill owns its internals, and siblings work across the
  boundary — defer to the owner instead of copying what it owns.
  Apply this at authoring time, not in a
  cleanup diff: in a suite, the model skill's suite list is
  one-line roles only, each operative rule lives in the one skill
  that acts on it, deferral is stated once (in Dependencies, not
  again in the intro), and current bindings — store, platform, CLI
  paths — are never spelled out in prose when the config already
  names them.
- **Descriptions are short usage matchers.** The `skill.yaml` and
  SKILL.md frontmatter descriptions name the job in a few words —
  they are the trigger text a run matches on.
- **Plain statements, positive framing.** Steps and rules read as
  plain statements of what to do and what happens.
- **No generic boilerplate.** A caution that applies to every skill
  belongs to the platform rules, not repeated in each playbook.
- **Say what the skill does, not how it is built.** Intros don't
  narrate the architecture ("deterministic CLIs", "judgment calls") —
  the skill.yaml description is the trigger, the body is the work.

## One skill tree — the repo (moved 2026-11-06, Peter's call)

- The source of truth is the **muse-skills repo**
  (`~/projects/muse-skills`, github.com/fonsecapeter/muse-skills):
  skills live in bucket folders there, under bare names (the
  `local-` prefix was dropped in the move). `manifest.json` is the
  roster of what exists.
- The live tree `~/workspace/custom-skills/` holds **symlinks** into
  the repo, made by the repo's `bin/link-skills` — exactly the
  roster, flat. Edit a skill in the repo checkout (editing through
  the symlink is the same file), never in a separate copy.
- New skills are created in the repo: draft in a bucket, add the
  roster entry, run `bin/link-skills` (see the skill-authoring skill).
- Never recreate a second tree or a mirrored copy. If a skill
  moves, move it — and update every cron body, config pointer, and
  dependency line in the same change (skill-deps `bin/map` verifies
  the graph).
- **One unit of work per diff.** A bucket migration, a conventions
  change, or a single new skill lands in its own diff — never bundled
  together.

## Public repo — nothing sensitive in a skill (Peter's call, 2026-11-05)

- The skills live in a public git repo (fonsecapeter/muse-skills).
  Anything written into a skill — playbook, config, test fixture,
  learning — is public.
- Credentials belong in the credential store; personal data and
  private identifiers belong in the systems a skill points at, not
  in the skill itself.
- Use judgment about what counts as sensitive. When in doubt, leave it
  out or ask Peter.

## The coding philosophy

- The coding philosophy (carried by the **coding** skill) is the
  default standard here, for authoring as for code: its principles
  apply to skills unless this file says otherwise. This file adds
  skill-specific rules on top of it, and where the two differ, this
  file takes precedence.
- Any code written for a skill — `bin/` CLIs, tests, helper
  scripts — follows the coding skill directly.

## Durable rules — placement + trigger

- **A rule fails when it is passive background knowledge in the wrong
  place.** Every durable rule must (a) live in the skill named for the
  task it governs — not as fine print in an adjacent skill — and
  (b) bind to an automatic, recognizable trigger or a deterministic
  check, not to recall. If there is no trigger, give it one (a CLI
  check, a named chat signal, a sweep audit) or expect it to miss.

## Declarations

- **Dependencies are declared, not discovered.** Every skill has a
  `## Dependencies` section in SKILL.md, one line per dep:
  `- <skill> (<cli-path>) — <why>`. External things (built-in skills,
  wallet, browser) marked `(external ...)`. If a skill calls another
  skill's CLI, it must be declared here. The `skill-deps` skill maps them
  (`bin/map` → tree + mermaid, verifies targets exist, flags undeclared
  cross-refs).
- **Skills defer to each other through their CLIs.** If a skill needs
  another service, it calls that skill's CLI instead of reimplementing
  auth or requests (e.g. gtd-review → the legacy-notion connector's
  `notion-api`).

## Learning loop

- A `## Learning loop` section deferring to the record-learning skill,
  exactly like the existing custom skills. Record learnings the moment they
  surface: `~/workspace/custom-skills/record-learning/bin/record-learning
  <skill-name> "<learning>"`. A correction from Peter is an automatic
  trigger — record it in the same turn, unprompted. So is his feedback
  on a PR when it has general applicability beyond that diff: record it
  at review time, against skill-authoring when it is about skill
  authoring, against coding when it is about code — so it flows back
  into the authoring skills and conventions instead of living only in
  the PR thread. Learnings that span
  skills are tagged `cross-skill` in the same central log.
- All pending learnings live in one central log
  (`~/workspace/learning-log/learnings.md`, outside source control),
  each line tagged with its skill. Before editing a skill, check the
  log for its entries; whoever implements an entry removes its line.
  The nightly sweep works the whole log, opens a diff of its changes,
  and audits every skill against this file — the diff and the repo's
  history are the record of what changed, so no learned log is kept.

## Standing rules

- **Read-only by default.** Counting and reading are fine; writing to
  Peter's systems needs his explicit ask.
- **Custom skills only.** Never edit bundled skills under
  `/opt/muse/skills/`.
- **Small, composable, reusable, short, focused.** One skill, one job.
