# simi-file-claim

File Simi's staged Nationwide claims in the portal, in the
in-app browser on Peter's phone. One session can work through
many claims, but the mechanism is strictly one claim at a time —
each claim's full cycle finishes before the next starts —
repeated until the queue is drained. The state machine lives in
the simi-claims skill; folder ids and the spreadsheet id live in
its config.

## Why the phone browser

Nationwide's login is Akamai-blocked for the cloud browser — the
login form loads, but the submission returns Access Denied. The
in-app browser on Peter's phone signs in cleanly with the saved
login plus an emailed 6-digit code Peter reads in chat. As far as
we've seen, that browser is reachable only while the Muse app is
running on his phone — not confirmed — so a filing session is
interactive: it needs Peter, his phone, and his code.

## Trigger

Peter starts a filing session in chat, or says yes when Tony asks.
Tony asks proactively when fileable claims are staged and waiting.

A claim is fileable when all of these hold:

- its sheet row is status `todo`
- its invoice PDF is staged in `invoices/todo`
- its treatment date is inside the 12-month filing window
  (simi-claims, Plan knowledge)
- its notes do not say no valid claim exists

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
4. Sign in at https://my.petinsurance.com with the saved login;
   enter the emailed 6-digit code Peter reads in chat.
5. Per claim — the full cycle (set `doing`, file, log) finishes
   for a claim before the next claim starts, repeated until the
   batch is drained. Never file the next claim while one sits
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
- simi-log-filing — logs each filed claim
- google_drive (external hatch_gws_cli) — read the staged invoice PDFs
- google_sheets (external hatch_gws_cli) — read the staged queue, set `doing`

## Learning loop

Owned by the record-learning skill (see Dependencies). Record with
`~/workspace/custom-skills/record-learning/bin/record-learning simi-file-claim "<learning>"`.
