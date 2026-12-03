---
name: "shoe-care"
description: "Track which pair takes which care products"
---

# Shoe Care

The shared model for the shoe-care suite. Pairs live in the
local registry named in `config.json` (outside this repo); the
care products themselves are items in the inventory skill's
unified catalog (type `care`, safe materials in the item's
`care` block), read through its CLI. `bin/shoes` joins the
two; it never orders anything.

## The registry

Pairs only — a composite over catalog items, many-to-many
with purpose on the join: a pair takes one or more care
items, and a care item can serve several pairs.

- A **pair**: id, name ("Red Wing Iron Ranger 8085"),
  aliases ("8085"), size ({us_mens, fit_note} — the fit note
  records how the pair actually fits, e.g. "way too big"),
  acquired (the date Peter got them, or null when unknown),
  material, product_code, construction, and care — a list of
  {care_id, purpose}, where care_id is a catalog item id.
  Purpose lives on the slot: the Iron Rangers take the
  conditioner to condition, the vinegar for the reset wipe,
  the brush to buff.

Every id is assigned once and never changes; size, fit note,
and acquired are editable attributes. A pair with no care
products on record yet carries an empty care list — that
means unknown, never a guess: resolve reports it as "no care
products on record yet" and never invents a product. Shoe
trees are not care items — they are a separate purchase,
tracked elsewhere.

## Resolving

`bin/shoes resolve "<text>"` matches the pairs a text names
— an Inventory item like "red wing conditioner", or Peter
asking directly — and returns each pair with its care slots
resolved to full care specs: what to use, and for what. The
pair decides the care products, never the text: an item that
names the wrong product for a pair resolves to the products
the registry says the pair takes.

A care item's `care.materials` lists the materials it is safe
on. When a product is proposed for a pair whose material is
not in that list, say so instead of applying it — the wrong
product on the wrong leather is the trap this block exists
to catch.

## Dependencies
- inventory (bin/inventory) — the shared Inventory list this suite feeds off
- record-learning (bin/record-learning) — learning loop

## Learning loop

Owned by the record-learning skill (see Dependencies). Record with
`~/workspace/custom-skills/record-learning/bin/record-learning shoe-care "<learning>"`.
