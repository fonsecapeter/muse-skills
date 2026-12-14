---
name: "migraine-log"
description: "Log a migraine episode and review migraine trends"
---

# Migraine Log

Peter's migraine journal, kept as rows in the "Migraine Log"
database in Notion. The point is long-term data: what his triggers
are, how to know one is coming (prodrome early warnings), and what
to do when it happens — plus, over time, a clearer picture of what
kind of migraines he has. Machine values live in `config.json`,
which the CLIs parse directly: the database id, the path to the
legacy-notion connector's `notion-api` CLI (all Notion access
defers to it), the severity scale, and the controlled vocabularies for the
multi-select fields, and the path to Peter's baseline profile
(his known patterns and family history — read it before a
debrief or trends review; it lives outside this public repo).
Keep the vocabularies tight — free-form tags make trends
unreadable; detail that doesn't fit goes in Notes.

## When Peter reports one

Ask in stages. Mid-attack he is not up for a questionnaire, and
the details that matter most (prodrome, triggers) are easier to
recall once it has passed.

**In the moment** — keep it to three things, and only what he
hasn't already volunteered:

- Severity now, on his check-in scale (1 great … 5 awful, halves ok)
- Meds taken, what, dose, and when relative to onset (the
  treatment window matters: early beats late)
- Anything unusual in the last 24 hours (sleep, illness, alcohol,
  skipped meals)

Then get out of the way. Log what he gave you with
`bin/log-episode` the same turn; fields he hasn't answered stay
empty rather than guessed — unknown is not "none".

**Post-attack debrief** — once he's feeling better (later that
day or the next check-in), fill in the rest, updating the same
row's story through a fresh log entry only if the first one was
never written; otherwise ask and amend Notes via the notion CLI:

- Prodrome: anything in the hours before — thirst, yawning, neck
  stiffness, mood change, cravings, fatigue, brain fog — and
  roughly how many hours before the pain it started. This is
  the early-warning data; it is the highest-value field. Note
  that some apparent "triggers" (craving chocolate, light
  bothering him) are really prodrome symptoms of an attack
  already underway.
- Aura: none, visual, sensory, speech, other — and how many
  minutes it lasted.
- Onset and pain: when it started (woke with it, morning,
  afternoon, evening, overnight), where, what it felt like
  (throbbing, pressure, sharp, worse with movement), peak
  severity, roughly how long it lasted.
- Associated symptoms: nausea/vomiting, light/sound/smell
  sensitivity, brain fog, dizziness.
- The day before: sleep hours, alcohol or caffeine change,
  skipped meals, stress or stress let-down, illness, weather.
  Suspected triggers, his read first — triggers usually stack
  (threshold effect), so record the combination, not a culprit.
- Treatment response: what and dose, how long after onset, and
  where the pain was 2 hours after taking it (gone, mild,
  partial, no relief, or gone then back within 24 hours).
  2-hour pain freedom and no recurrence is the standard yardstick.
- Functional impact: functioned, reduced activity, missed
  work/plans, or in bed / dark room.
- Postdrome: fatigue, brain fog, mood, neck stiffness, light
  sensitivity after the pain — or none.
- What helped, and what didn't.

Also log mild headache days that might be migraine-spectrum, not
just full attacks — frequency counts (headache days per month)
are what separate episodic from chronic patterns, and mild days
are the ones memory drops. Don't chase a daily diary on
headache-free days; that burden kills the habit, and it means
trigger counts show what precedes attacks, not base rates.

## Logging

Run `bin/log-episode` from this skill's directory. Only `--date`
defaults (to today); pass what Peter actually reported:

```sh
bin/log-episode --date 2026-12-10 --peak 4.5 \
  --prodrome thirst --triggers "sleep change,illness,stress" \
  --onset "woke with it" --pain frontal \
  --pain-quality pressure/vice-grip \
  --symptoms "nausea,light sensitivity" \
  --treatment "Advil in the morning" \
  --helped "Advil; cappuccino walk" --notes "<the story>"
```

Multi-select flags take comma-separated values from the
`config.json` vocabulary; the CLI refuses values outside it.
It also refuses a second row with the same title (default title
is the date; pass `--title` for a second episode the same day)
and re-reads the created row to verify before printing success.
Report back one line: date logged, peak severity.

## Trends review

When Peter asks how the migraines are looking, run `bin/trends`
— it counts deterministically (frequency by month, trigger and
prodrome counts with lead times, aura split and minutes, pain
location/quality, onset timing, 2-hour response, functional
impact, postdrome, average severity/duration/sleep,
acute-treatment days per month, treatment notes) and prints
JSON. Interpret from that output plus the baseline profile,
never from memory of past entries:

- **Triggers:** which suspected triggers recur, and which only
  appear stacked with others (triggers compound; a lone repeat
  offender is a stronger signal than a one-off).
- **Prodrome reliability:** which early warnings show up before
  most episodes — those are his cue to treat early, while the
  window works.
- **Treatment:** what he took, dose, how early, 2-hour response
  and recurrence. Late treatment failing is expected, not
  evidence the med is useless. Watch acute-treatment days per
  month against the medication-overuse thresholds in the trends
  output (simple analgesics including NSAIDs vs
  triptans/combination products) — approaching them is worth
  flagging for a clinician conversation, not diagnosing.
- **Frequency, severity, and impact** over time, plainly
  stated. Headache days per month is the number that matters
  for episodic vs chronic (chronic is 15+ headache days a
  month for over 3 months, at least 8 with migraine features).
  With few episodes, say so — small samples don't support
  strong claims.
- **Classification signals:** aura presence/type/minutes
  (typical aura builds gradually, each symptom 5–60 minutes,
  headache follows within the hour), typical duration (4–72
  hours untreated is the classic range), one-sided/pulsating/
  worse-with-movement pain, nausea and light+sound sensitivity
  pattern, family history. Name what the pattern resembles and
  what would sharpen the picture; never diagnose. If the data
  ever suggests something worth a clinician's eyes (new or
  changed aura, big frequency jump, worst-ever headache), say
  so plainly.

## Dependencies
- notion (~/workspace/custom-connectors/custom.legacy-notion/bin/notion-api) — all Notion reads/writes go through it; never reimplement auth
- record-learning (bin/record-learning) — learning loop

## Learning loop

Owned by the record-learning skill (see Dependencies). Record with
`~/workspace/custom-skills/record-learning/bin/record-learning migraine-log "<learning>"`.
