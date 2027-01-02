# Coding

Peter's coding philosophy is the standard for any code written or
edited here — his repos, skill CLIs, tests, and one-off scripts
alike. It lives in one place only: read it there, never copy it.

- Read it when the coding work starts, not at session start. Re-read
  when a design choice feels open: function or class, public or
  private, test shape, error shape.
- Local copy first (`local_path` in `config.md`); pull `main` first
  when the last pull is not from today. The web copy (`web_url` in
  `config.md`) is the fallback when the clone is missing or
  unreadable.
- Its exception rule applies as written: a deliberate exception for
  real-world benefit or timing is in keeping with the philosophy,
  not a violation of it.
- Do not edit the philosophy text on Peter's behalf. Changes go
  through the studio1way repo like any other change there, drafted
  in chat first when he asks.

## Scripts

- Scripts self-document via `--help`, not a usage comment at the top
  of the file. `--help` is the public surface, like a public
  docstring: what it does, usage, arguments, output, failure
  behavior. Using a script never requires reading it; drop into the
  code only for nuanced needs.
- Comments inside a script are internal: more room for detail, still
  concise, never over-commented.

## Commits

- Commits Tony makes carry a `Co-authored-by: Tony (Muse)
  <tony@muse.local>` trailer.
- Follow each repo's own commit and PR conventions where it has
  them; PR text describes the work itself for a cold reader.

## Learning loop

Owned by the record-learning skill (see Dependencies). Record with
`~/workspace/custom-skills/record-learning/bin/record-learning coding "<learning>"`.
Peter's feedback on a PR about code, when it has general applicability
beyond that diff, is a trigger too — record it against coding at review
time, so it flows back here instead of living only in the PR thread.

## Dependencies

- record-learning (bin/record-learning) — learning loop
