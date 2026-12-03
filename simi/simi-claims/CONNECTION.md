# simi-claims — CONNECTION

How this skill connects to Peter's systems.

## Gmail, Google Drive, Google Sheets

All three go through the vendored Google Workspace CLI (`hatch_gws_cli`),
same as the other skills. No separate credentials to manage. Each of
`hatch_gws_cli gmail|drive|sheets status` must read `connected`.

If any comes back not connected, follow that skill's SKILL.md connect flow
(post the connect link, wait for Peter).

## Nationwide (my.petinsurance.com)

Tony files in the portal (simi-file-claim) through the in-app
browser on Peter's phone: the cloud browser is Akamai-blocked at
the login submission, while the phone browser signs in cleanly.
As far as we've seen, that browser is reachable only while the
Muse app is running on his phone — not confirmed. Sign-in reuses
Peter's saved login from secure storage (Secure Vault /
1Password), plus an emailed 6-digit code Peter reads in chat.

## Learning loop

Owned by the record-learning skill (see Dependencies). Record with
`~/workspace/custom-skills/record-learning/bin/record-learning simi-claims "<learning>"`.
