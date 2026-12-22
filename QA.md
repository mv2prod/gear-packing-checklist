# QA script — Gear Packing Checklist

Hand this to another AI (or a person) to click through the live tool and hunt for small errors before launch. Report every mismatch as: **input → expected → actual**, most important first.

**Tool:** the `index.html` (live at the GitHub Pages URL). Single offline page, no sign-up. It turns a plain-language gear dump into a bag-by-bag checklist with "Out" (pack) and "Back" (return) tracking.

## How to test
Open the page. For each case: type the input, click **Build my checklist**, and check the result. Then test the checkboxes, persistence, and reset. Use **Edit list** to go back and try the next case.

## 1. Parsing cases (type each, build, verify)

**A. Bag header with colon**
`Camera bag: Komodo, 24-70, 3 batteries`
Expect: bag **Camera bag**; items **Komodo**, **24-70**, **batteries ×3** (quantity pulled off, shown as ×3).

**B. "in the ___" trailing bag**
`C-stands and sandbags in the grip cart`
Expect: bag **grip cart**; items **C-stands**, **sandbags** (the word "and" splits items, not kept as an item).

**C. One line, multiple bags with semicolons**
`Komodo and 3 batteries in the camera bag; C-stands in the grip cart`
Expect: two bags, items under each.

**D. Quantities, several forms**
`2x V-mounts, C-stand x2, SSD (x4), 3 batteries`
Expect: each shows the right count (×2, ×2, ×4, ×3). Note any it misreads.

**E. No bag named**
`gaff tape, sharpies` (no bag)
Expect: an **Unsorted** bag (or similar), items listed, nothing lost.

**F. Bag-name variants** — try `pelican case`, `backpack`, `lens pouch`, `hard case`. Each should be recognized as a bag.

## 2. Edge cases to try and report
- The same bag named twice in the input (should merge, not duplicate).
- A huge list (40+ items across 6 bags): stays fast and readable?
- An item that contains the word "and" or "in" (e.g., "lens cleaning kit", "built-in ND"): not split or mis-bagged.
- Empty input, then Build (should gently refuse, not crash).
- Emoji or quotes in an item name.
- A trailing comma or blank line.

## 3. Checkboxes and counters (core function)
- Check an item's **Out** box: the per-bag counter ("x/y out") and the top progress bar update.
- Check its **Back** box too: the item greys out / strikes through.
- The footer **grand total** matches the sum across bags.
- Uncheck: everything reverts correctly.

## 4. Persistence
- Check several items, then **refresh** the page: the checks and the list are still there.
- **Edit list**, change the text, rebuild: the new list replaces the old; stale checks don't linger on the wrong items.

## 5. Reset, print, layout
- **Reset** needs two taps ("tap again to clear") and then clears all checks.
- **Print / Save PDF**: the input box and buttons disappear; the checklist prints cleanly with both checkbox columns.
- **Phone width (390 and 320px):** nothing overflows horizontally; the Out/Back columns stay aligned.
- No console errors.

## 6. What "correct" looks like (checklist)
- [ ] Every bag and item is captured; nothing dropped or mis-bagged.
- [ ] Quantities parse correctly and don't leave a stray number in the name.
- [ ] Out/Back checks, per-bag counters, progress bar and grand total all agree.
- [ ] Checks and the list persist across a refresh.
- [ ] Rebuilding doesn't leave checks on the wrong items.
- [ ] Reset is two-tap; print is clean; nothing overflows on mobile.

Report findings as: **input → expected → actual**, most important first.
