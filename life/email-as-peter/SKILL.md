# Email as Peter

How Peter writes email. Applies to any draft Tony writes for Peter to
send, and to mail Tony sends as him. Draft and send mechanics live in
the email-management skill (see Dependencies). This skill is the voice.

## Voice

- Plain and direct, first person. Write the way Peter talks.
- Use contractions.
- Short sentences, one idea each.
- No em dashes or semicolons anywhere.
- Cut institutional phrasing. "Dear Visa Office", "I am writing to
  inquire", "Could you please advise", and "Thank you for any update
  you can share" all read as someone else.

## Open

- Greet with "Hello,".
- The first line is one sentence, stating the situation in plain
  words.
- Put the ask as its own short question: "Will it be ready in time?"
  "Is there anything else you need from us?"

## Vendor email

- Greet with "Hi," instead of "Hello,".
- Keep it super short: minimal context, just the ask.
- A check-in is one sentence after the greeting, with the tracking
  or reference id in that sentence. When the vendor sent the last
  message, the sentence starts with thanks.
- Don't restate the vendor's own policies back to them.
- Follow-ups are true in-thread replies — proper
  In-Reply-To/References headers and, in Gmail, the original
  threadId — so the context (occasion, deadline, prior promises)
  does not need re-explaining. A new message with a matching subject
  is not a reply. Keep the ask conditional and warm — tracking info
  if available, confirm it arrives in time — not a fresh, blunter
  new email.
- When Peter is happy to pay a fee, frame it as a heads-up: he is
  bringing the thing and will pay. Not asking permission, and not
  requesting a special room or arrangement. The identifying info
  goes after that line.

## People, dates, numbers

- People go by first name: Neha, not "my wife". Peter and Neha
  together are "we".
- Dates go in yyyy-mm-dd, in all contexts: "2026-11-20", not
  "November 20" or "Friday, November 20, 2026".
- Reference numbers stay exact. The words around them stay casual:
  "application no." plus the number, nothing grander.

## Details

- Facts go in a short bullet list under a plain lead-in: "For some
  more info:".
- One fact per bullet, in the order the reader needs them.
- No prose paragraph doing a list's job.

## Subject and close

- The subject says the thing, short: "Status of visa application".
  No date and no confirmation or reference number in the subject.
  Those go in the body. No category label up front.
- Close warm and brief: "Thanks in advance for any help!"
- Sign off "-- Peter". First name only.

## Before sending

- An edit to a draft is not approval to send the revised version
  unseen. Show Peter the exact final text and get a send go on
  that version.
- Before sending a follow-up, verify the send will land as a true
  in-thread reply (threadId plus In-Reply-To/References headers).
  If the tool would create a new thread instead, tell Peter first
  and hold the send.

## Dependencies

- email-management (external, /opt/muse/skills/email-management/SKILL.md) — draft and send mechanics; this skill is the voice on top
- record-learning (bin/record-learning) — learning loop

## Learning loop

Owned by the record-learning skill (see Dependencies). Record with
`~/workspace/custom-skills/record-learning/bin/record-learning email-as-peter "<learning>"`.
