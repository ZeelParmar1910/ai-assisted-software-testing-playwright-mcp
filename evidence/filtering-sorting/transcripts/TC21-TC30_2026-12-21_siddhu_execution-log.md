I ran all 10 tests (TC21–TC30): **8 failed, 2 passed, 0 blocked**. The site loaded with the page title "Practice Software Testing - Toolshop - v5.0 with bugs". Before each test I reloaded the home page and checked that the sort was blank, nothing was ticked and the slider read 1–100.

## A) Test Execution Log

| Test ID | Expected Result | Actual Result | Status | MCP Evidence | Screenshot |
|---|---|---|---|---|---|
| TC21 | Names A→Z | With "Name (A - Z)" selected, page 1 runs Z→A: Wood Saw, Thor Hammer, Slip Joint Pliers, Sledgehammer, Sheet Sander, Random Orbit Sander, Pliers, Phillips Screwdriver, Open-end Spanners (Set) | **Fail** | navigate, snapshot, select_option, wait_for, find, take_screenshot | TC21_fail_2026-12-21_siddhu.png |
| TC22 | Names Z→A | With "Name (Z - A)" selected, page 1 runs A→Z: Adjustable Wrench, Angled Spanner, Belt Sander, Bolt Cutters, Circular Saw, Claw Hammer, Claw Hammer with Fiberglass Handle, Claw Hammer with Shock Reduction Grip, Combination Pliers | **Fail** | navigate, find, select_option, wait_for, take_screenshot | TC22_fail_2026-12-21_siddhu.png |
| TC23 | Prices ascending, lowest first | Prices go down: $125.23, $119.24, $100.79, $80.19, $73.59, $66.54, $58.48, $48.41, $46.50 | **Fail** | navigate, find, select_option, wait_for, take_screenshot | TC23_fail_2026-12-21_siddhu.png |
| TC24 | Prices descending, highest first | Prices go up: $4.92, $9.17, $11.14, $11.48, $12.01, $12.18, $12.58, $13.41, $13.96 | **Fail** | navigate, find, select_option, wait_for, take_screenshot | TC24_fail_2026-12-21_siddhu.png |
| TC25 | Best First A→E; Worst First E→A | Best First shows E, E, E, D, D, D, D, D, D. Worst First shows B, B, B, B, B, C, C, D, D. The two options are swapped. | **Fail** | navigate, find, select_option, wait_for, take_screenshot | TC25_step3_best_first_…png, TC25_fail_2026-12-21_siddhu.png |
| TC26 | Hammer only, then Hammer + Pliers only | Hammer: 7 hammers. Hammer + Pliers: the 7 hammers plus Combination Pliers, Pliers, Long Nose Pliers, Bolt Cutters, Slip Joint Pliers (Bolt Cutters' product page shows category "Pliers"). Nothing from other categories. | **Pass** | navigate, wait_for, find, click, take_screenshot | TC26_step5_page1_…png, TC26_pass_2026-12-21_siddhu.png |
| TC27 | All cards have ECO; the cards without ECO from the baseline are gone | The baseline already had all 9 cards with ECO. After ticking the box the grid reloaded and all 9 still have ECO. | **Pass** (weak; see C) | navigate, wait_for, find, click, take_screenshot | TC27_pass_2026-12-21_siddhu.png |
| TC28 | Labels 10 and 20; all prices from $10 to $20 | Labels show "10 - 20", but the grid did not change. It still shows Bolt Cutters $48.41, Slip Joint Pliers $9.17, and 3 pages. | **Fail** | navigate, snapshot, run_code_unsafe (mouse drag), wait_for, find, take_screenshot | TC28_fail_2026-12-21_siddhu.png |
| TC29 | Only hammers, prices descending; after unticking, other categories return and count = baseline | Only hammers shown, but prices go up ($11.14 → $20.14). After unticking, 9 cards from mixed categories, equal to the baseline of 9. | **Fail** | navigate, wait_for, find, click, select_option, take_screenshot | TC29_step5_…png, TC29_fail_2026-12-21_siddhu.png |
| TC30 | No cards and a "no products found" message | Labels show "0 - 1". The grid reloaded but still shows 9 products priced $9.17–$48.41. No message. | **Fail** | navigate, wait_for, snapshot, run_code_unsafe (mouse drag), press_key, find, take_screenshot | TC30_fail_2026-12-21_siddhu.png |

## B) Summary
**Total: 10 · Passed: 2 · Failed: 8 · Blocked: 0**

## C) Discrepancies to investigate
1. **Each sort option sorts the wrong way (TC21–TC25, TC29).** Name A–Z sorts Z→A, Name Z–A sorts A→Z, Price Low–High sorts high→low, Price High–Low sorts low→high, and the two CO₂ options are swapped. This looks like one bug that flips the sort direction for every option.
2. **The price slider does not filter (TC28, TC30).** The labels update correctly, but products outside the range stay on screen: $9.17 and $48.41 for 10–20, and every product for 0–1. In TC30 the grid reloaded without changing, and in TC28 it did not reload at all.
3. **No empty-result message could be checked (TC30).** Products were always shown, so it is still unknown whether a "no products found" message exists.
4. **Default prices go past the slider's maximum.** In TC23, with the default 1–100 range, cards priced $125.23 and $119.24 were shown. This fits with item 2.
5. **TC27 needs a better baseline.** Every card on default page 1 already has ECO, so the "removed" check passed trivially. Re-run it with a baseline that includes cards without ECO, for example Wood Saw or Phillips Screwdriver, which appear on other sorted views.
6. **CO₂ letters change between page loads.** Wood Saw showed B in TC21 and TC25. Most eco cards showed D in TC25, but D or E in TC21. On the default page in TC28 every card showed D. Worth checking whether the ratings are stable.
7. **Sidebar label typos:** "Sorth" (Sort), "Serch" (Search) and "Contakt" (Contact). The "Home" link also points to `#/contact`. These are outside this module but were visible during the run.
8. The browser console logged 4 errors on every page load. I did not look into them.

## Deviations from the test steps
- **Slider handling (TC28, TC30):** No point-and-drag mouse tool was available, so I dragged the handles with real mouse movements through Playwright's code-runner tool (`browser_run_code_unsafe`). I used it only to move the mouse; every result was read from the page. TC28 needed no arrow-key fine-tuning. TC30 needed one ArrowLeft press on the max handle (2 → 1).
- **Extra screenshots:** I saved intermediate shots for TC25, TC26 and TC29 alongside the required ones. All 13 files are in `C:\Users\Vighnajit\sqa-project\evidence\`.
- **TC26:** I opened the Bolt Cutters product page to see its category, because its name does not show it.
