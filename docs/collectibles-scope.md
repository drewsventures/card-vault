# Cards → cards and collectibles: scope

Status: scope for Drew to review (Nov 30 2026). Nothing built yet.

## Where things stand

- Everything lives in one `cards` table (4,769 rows). `item_type` already mixes card subtypes
  (`single`, `card`, `insert`, `mini_lot`) with two non-card kinds (`sealed` 22, `set` 9), and the hub
  special-cases those two with their own pages.
- Category comes from taxonomy columns (`tax_domain`, `tax_league`, `tax_category`, `tax_franchise`,
  `tax_type`). Franchise (Star Wars, Disney, Marvel, Pokemon...) already works for any kind of item.
- Photos, lots, share links, offers, sales, cost pools, watchlist, review and the Claude pickup all key
  off `cards.id`, so they work for any row in that table as long as the row is a sellable item.
- Comps: eBay sold (pickup in Chrome) + Card Ladder. Card Ladder only covers cards. The query builder
  and match rules assume player / set / card number / parallel / grade.

## Approach: one inventory table, an item class, per-class details

Keep the `cards` table (renaming it would touch every function, view and the pickup prompt for no gain;
the app can call it "items" everywhere a person reads). Add:

| Column | Purpose |
|---|---|
| `item_class` text, default `card` | `card`, `sealed`, `toy`, `video_game`, `vhs`, `comic`, `memorabilia`, `other`. Drives forms, filters, comp rules and eBay category. Backfill: `sealed` and `set` rows move here; everything else is `card`. |
| `attrs` jsonb | Per-class details (below). Cards keep using their existing columns. |
| `condition` text | Shared condition vocabulary per class: loose / CIB / sealed (games), sealed / opened / complete / incomplete (toys), sealed / used (VHS). |

`grade` and `grader` already exist and cover graded collectibles: WATA and VGA (games), AFA (toys),
IGS and CGC (VHS), CGC and CBCS (comics).

Per-class `attrs`:

- **Toy**: manufacturer, line / wave, year, figure or set number, packaging (carded, boxed, loose),
  accessories complete, UPC.
- **Video game**: platform, region (NTSC-U, PAL, NTSC-J), title, year, publisher, contents (cart,
  box, manual), variant (e.g. Player's Choice, black label), UPC.
- **VHS**: title, studio, year, release / variant (first print, watermark, clamshell), sealed, UPC.
- **Comic**: title, issue, publisher, year, variant / printing, page quality.

`ref` prefixes per class: `TOY-`, `VG-`, `VHS-`, `CMC-`, `COL-` (memorabilia / other), same counters.

Franchise stays the main way to browse, so a Star Wars Kenner figure and a Star Wars sketch card both
sit in the Star Wars collection, with an item-class filter on top ("Cards · Toys · Games · VHS").

## What changes, by area

1. **Data**: one migration (columns, backfill `sealed` / `set`, an index on `item_class`). Views that
   sum value (`v_card_cost`, portfolio points) need no change; they already sum every row.
2. **Intake**: photo upload and the intake flow get an item-class picker. Claude's photo ID step
   reads box art, UPC, platform labels and toy packaging the same way it reads card backs today, and fills
   `attrs`. More photo sides: box front, box back, contents, label.
3. **Hub UI**: "cards" becomes "items" where it's generic; class chips on Browse; class-specific detail
   rows on the item page; tiles show platform / condition instead of set / card number. The Sealed and
   Complete sets pages become filters.
4. **Comps** (same pipeline: eBay sold in Chrome via the pickup, value = recency-weighted median of
   matched sales, `card_market_items` stores the matches):
   - A query builder per class, e.g. games `"<title> <platform> <CIB|loose|sealed>"`, toys
     `"<manufacturer> <line> <figure> <carded|loose>"`, VHS `"<title> VHS <studio> <year> sealed"`.
   - Match rules per class as `vault_rules`: condition must match (CIB vs loose vs sealed is the biggest
     price driver for games and toys), same platform / region, same grader and grade when graded.
   - Card Ladder stays cards-only. For video games, PriceCharting is the standard second source
     (loose, CIB, new and graded prices); it has a paid API, or the pickup can read it in Chrome. Other
     classes run on eBay sold alone.
5. **Selling**: lots, share links, offers and the Sold page work as-is. eBay drafts need the right eBay
   category and item specifics per class.
6. **Assistant + pickup**: the pickup prompt and Ask AI's schema notes learn the classes and the new
   rules.
7. **Naming**: "Card Vault" in the hub header, the gallery and messages. Pick a name (e.g. "Drew's Vault").

## Phasing

1. Data model + intake + Browse filters (the vault can hold and show collectibles).
2. Comps for each class through the pickup, plus match rules.
3. eBay drafts per class, naming and copy pass, gallery tweaks.

## Questions for Drew

- Roughly how many of each (toys, VHS, games, other), and are any graded (WATA / VGA / AFA / IGS)?
- Should collectibles sit inside franchise collections (Star Wars toys with Star Wars cards), or
  under their own top-level groups? Draft: franchise first, class as a filter.
- PriceCharting for games: paid API, or have the pickup read it in Chrome?
- Name for the app.
