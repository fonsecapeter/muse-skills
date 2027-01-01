---
name: "studio-log"
description: "Log a paper studio log page"
---

# Studio Log

Peter keeps a paper studio log and sends a photo of a page;
this logs it into the flat Studio Log Notion page (config.md),
days newest first, entries within a day oldest first.
Trial system — keep it simple, solve for the current need.

## Logging a page

1. Read the page photo. The entry date is the date written on
   the page, not the day it was sent.
2. Store the original:
   `bin/studio-log store <photo> <yyyy-mm-dd>` — copies it to
   `pages/<date>_NN` (NN increments, so multiple pages a day
   just work).
3. Crop each drawing out of the stored page:
   `bin/studio-log crop <stored-page> <x0,y0,x1,y1>` (pixels).
   Open the crop and check it holds the drawing and no stray
   text lines before using it.
4. Transcribe the text as written — his words, his shorthand,
   typos fixed only where the meaning is unambiguous. Zoom
   into any word that is not clear rather than guessing.
5. Write the blocks JSON and append (inserts by date: days
   newest first, within a day oldest first):
   `bin/studio-log append <blocks.json>`. Format, in page
   order:
   - `heading_2` — the entry date (`yyyy-mm-dd`)
   - `heading_3` — each titled section on the page
   - `image` — each drawing crop, where it sits on the page
   - `to_do` — a checked box on the page, `checked: true`
   - `paragraph` — plain lines
   - `bulleted_list_item` — bulleted lines, wrapped lines
     joined into one item
6. Report what was logged, with the Notion link. Flag any
   word that stayed ambiguous instead of silently picking one.

## Dependencies
- notion (~/workspace/custom-connectors/custom.legacy-notion/bin/notion-api) — the Studio Log page is appended through it; never reimplement auth
- record-learning (bin/record-learning) — learning loop

## Learning loop

Owned by the record-learning skill (see Dependencies). Record with
`~/workspace/custom-skills/record-learning/bin/record-learning studio-log "<learning>"`.
