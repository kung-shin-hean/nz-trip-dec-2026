# NZ Dec 2026 Trip Planner

Static HTML, no build step, no dependencies. Published via GitHub Pages from `main` at
https://kung-shin-hean.github.io/nz-trip-dec-2026/ — **pushing to main deploys immediately**,
and the trip group reads these pages to decide real bookings and payments. Verify
before pushing.

Files:
- `index.html`: entry point. Holds the money blocks and the progress overview (see below)
- `nz_accommodation_v3.html`: accommodation options and booking status
- `nz_itinerary_planner_zh.html`: day-by-day itinerary

## Two sources of truth: edit BOTH

`nz_itinerary_planner_zh.html` holds each day twice:

1. `.day-card` blocks (~line 310–870) are what the page renders
2. the `const days` array inside `getItineraryDays()` (~line 940+) is what the print/share
   modal (`buildPrintItinerary()`) and the 「📍 我们在哪」 lookup read

Changing a day means changing both. The array has silently drifted before: commit
`4e42f76` moved Day 4 to Wanaka in the day cards but left the array saying Queenstown,
and it went unnoticed for two commits. Nothing detects this. The page renders fine and
only the printed copy is wrong.

Open decisions live in the `decisions` object. Only `wanaka` (route to Queenstown) is
still open. `postgroup` is fixed to `auckland`. Hobbiton is no longer a decision: 12/20
is a split day (Hean family at Hobbiton, everyone else in Auckland city), shown in both
copies. Adding or removing a decision means updating `openKeys` in `updateProgress()`
and `openPrintModal()`, the pills, and the 「共N项」 counts.

## Booking a location touches 4 places

In `nz_accommodation_v3.html`, confirming a booking requires all of:

1. A card with `class="card booked"` plus `<span class="booked-badge">🔒 已预订</span>`
2. A `bookedSel` entry, currently
   `{akl1:1, chc:4, tko:2, mtc:3, wka:3, qtn:4, akl2:1, rot:3, ap3:1}` (all 9 stays
   booked). This is what locks `pick()` and auto-selects the booking on page load
3. `labels[loc][opt]` **and** `nums[loc][opt]`. Keys must match the card's `data-opt`.
   A card whose `data-opt` has no `nums` entry silently drops out of the budget total.
4. The location `.badge` in the header, and the alert text above that location's cards

Unknown price = `nums` value of `null`. The total then appends a note naming what is
missing rather than showing a wrong figure.

## Money on index.html: three blocks

- `#ledger` 「谁付了什么」 lists who advanced each booking, in the RM actually paid,
  with per-payer subtotals. Items paid in NZD with no RM figure (activity tickets) show
  「—（以 NZD 结算）」 and are noted outside the RM subtotal.
- `#settlement` 「分摊结算」 holds the group's official NZD bill (Kung Shin Zhou, 6 Dec
  2026: shared total NZ$26,433.26) with the split rules, each family's share, what they
  advanced and what they owe. It also has the latest payment progress. **The bill is the
  authority for who owes what.** Copy its figures and don't recompute them.
- `#budget-estimate` + the yellow headline at the top give the per-adult amount to save.
  The first row is the bill's per-adult share and the other rows are rough estimates.

A new bill or payment update usually touches all three, plus 「📋 进度速览」 (bump its
「更新至」 date).

## People

Use these names on the pages: Kung Shin Zhou, Kung Shin Hean / 「Hean 一家」 (Hean,
wife, 4-year-old 江愷恒), Ahreezia / 「Ahreezia 夫妻」, 爸妈. The chat uses nicknames
(Jou/Joy, Gege, Sis, Daddy mummy). The mapping is in the `sync-from-whatsapp` skill.
**Never put "Gege" or "Sis" on a page.** They are private-message terms.

## Conventions

- Content is Simplified Chinese. Prices in MYR. NZD shown with its conversion as
  `NZD 670.45（≈MYR 1,710）` so the original receipt stays auditable.
- Exchange rates: older estimates use ~2.55. The group's 6 Dec bill uses
  **NZ$1 = RM 2.277** and settles in NZD, so anything in `#settlement` /
  `#budget-estimate` uses 2.277. Say which rate a figure uses whenever it is derived.
- Source of trip facts is the WhatsApp group "NZ Dec Trip". Quote who confirmed and when
  (e.g. 「8月2日 WhatsApp 群内确认」) so members can trace any number back to a message.
  Facts the user states directly get 「12月10日 Kung Shin Hean 确认」. See the
  `sync-from-whatsapp` skill.
- **Never commit a price the group has not actually confirmed.** Use `null` in `nums` and
  「金额待补」 on the card, and say so explicitly when reporting.
- `.gitignore` ignores everything by default and allowlists published files. A new file
  will not be committed until it is added to the allowlist.
- Stage files by name when committing. Never stage `.claude/settings.local.json`.

## Before pushing

```
python check.py
```

Validates tag balance, embedded JS syntax, and that every card's `data-opt` has matching
`labels`/`nums` entries. It does not check that the two itinerary copies agree, or that
the money blocks add up. Check those by hand. There is no CI, so this script is the only
automated gate before the group sees the change. Chrome can't open `file://` pages. Use
`python -m http.server 8000` and `http://localhost:8000/` for a visual check.
