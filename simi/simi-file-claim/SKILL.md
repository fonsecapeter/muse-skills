# simi-file-claim

File Simi's staged Nationwide claims in the portal, in the
in-app browser on Peter's phone. One fresh phone-browser session
per claim — each claim's full cycle finishes before the next
claim's session starts. The state machine lives in
the simi-claims skill; folder ids and the spreadsheet id live in
its config.

## Why the phone browser

Nationwide's login is Akamai-blocked for the cloud browser — the
login form loads, but the submission returns Access Denied. Never
fall back to the cloud browser for filing: a fallback can only
fail. The in-app browser on Peter's phone signs in cleanly with
the saved login plus an emailed 6-digit code Peter reads in chat.

The session keeps working with the Muse app backgrounded —
foreground is not necessary; Peter can watch the live-activity
chip progress from another app. What kills it is the phone
falling asleep or locking while unattended, so Peter keeps the
phone awake for the session. A filing session is interactive: it
needs Peter, his phone, and his code.

Expect the session to drop mid-batch. When it does — or when the
work lands on the cloud browser and hits the Akamai block: stop,
leave the claim at `doing` (the resume point), and ping Peter to
pick up his phone / reopen the app; then start a fresh phone
session for that claim. One fresh session per claim keeps the
blast radius at one claim. No repeated login attempts against
the wall.

## Trigger

Peter starts a filing session in chat, or says yes when Tony asks.
Tony asks proactively when fileable claims are staged and waiting.

A claim is fileable when all of these hold:

- its sheet row is status `todo`
- its invoice PDF is staged in `invoices/todo`
- its treatment date is inside the 12-month filing window
  (simi-claims, Plan knowledge)
- its notes do not say no valid claim exists

## Filing-queue ask

The scheduled check that asks Peter whether to start a filing
session. The ask is the whole job — never start a browser session
or file anything in it; Peter's yes in chat is what starts a
session.

1. Read the claims sheet (spreadsheet id, tab, and columns in the
   simi-claims config). Collect the `todo` rows, and separately
   note any `doing` rows.
2. List `invoices/todo` (folder id in the simi-claims config) and
   keep the `todo` rows that are fileable (Trigger, above) — the
   invoice PDF name follows the config `filename_pattern`.
3. If no `todo` rows qualify and no rows are in `doing`, end
   silently — no message to Peter.
4. Otherwise message Peter: how many claims are staged and ready
   to file, each listed briefly (invoice #, treatment date,
   amount), any `doing` rows named as an interrupted filing the
   session will resume first, and what a session needs from him —
   the Muse app open (at least backgrounded) on his phone for the
   whole session, plus one emailed sign-in code read in chat. Ask
   whether to start filing now, with tappable options "Yes, start
   filing" and "Not now".

## Steps

1. Gather the batch: the fileable `todo` rows, plus any rows left
   in `doing` by an interrupted session (sheet + `invoices/todo`
   listing).
2. Read each invoice PDF's text and prepare, per claim: clinic,
   treatment date, total amount, and Diagnosis Details written
   from the invoice's line items (med refills name the med and say
   it is a refill of her heart medication). When a classification
   is genuinely ambiguous, ask Peter in chat first (simi-claims,
   Judgment calls).
3. Download the invoice PDFs to the workspace and hand them to
   the phone-browser session as file grants.
4. Sign in at https://my.petinsurance.com with the saved login, in a
   fresh session for this claim; enter the emailed 6-digit code Peter
   reads in chat.
5. Per claim — the full cycle (set `doing`, file, log) finishes
   for a claim before the next claim's session starts, repeated until
   the batch is drained. Never file the next claim while one sits
   filed but unlogged; an interruption then leaves at most one
   claim to resolve, never a batch of them.
   - A row already in `doing` may have been submitted before the
     earlier session ended — check the portal's claims first; if
     the claim is there, skip to logging it.
   - Set the row to `doing` before filing it, so a session that
     ends mid-file leaves a visible resume point.
   - File it — My Claims → "Start a new claim" → the single-page
     form at `/file-new-claim`:
     - Select Pet: Simi's entry (the policy in simi-claims config)
     - Clinic/Pharmacy: free text (e.g. `MPH`)
     - Reason for Visit: `Wellness` or `Injury or Illness`
       checkbox (medication refills and office visits are
       Injury or Illness)
     - Diagnosis Details: the prepared text (required for
       Injury or Illness)
     - Treatment Date from / to: the treatment date, both fields
     - Total Amount: the invoice total
     - Upload the invoice PDF via the "Take Photo" control
       (accepts pdf) and confirm it appears under Uploaded Files
     - Terms and Conditions dialog → Accept → Submit claim
   - Note the "successfully submitted" confirmation. If the claim
     fails, note why and continue with the next.
   - Run simi-log-filing for the claim — row to `submitted`, PDF
     moved to `invoices/processed`. A claim counts as filed only
     once that finishes.
6. Report the batch to Peter in one message.

## Limits

- File only the claims the session was started for. Never change
  account details, payment or coverage in the portal.
- If the flow demands something outside filing (bank details, a
  coverage change), stop and report what it asked for.

## Dependencies

- record-learning (bin/record-learning) — learning loop
- simi-claims (config.md) — folder ids, spreadsheet id, state machine
- simi-log-filing (SKILL.md) — logs each filed claim
- google_drive (external hatch_gws_cli) — read the staged invoice PDFs
- google_sheets (external hatch_gws_cli) — read the staged queue, set `doing`

## Learning loop

Owned by the record-learning skill (see Dependencies). Record with
`~/workspace/custom-skills/record-learning/bin/record-learning simi-file-claim "<learning>"`.
