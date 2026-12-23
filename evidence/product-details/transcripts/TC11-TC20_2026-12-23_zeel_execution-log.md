# PD: Test execution log (TC11–TC20)

- **Date and time:** 2026-12-23, 19:10 to 19:14 (Berlin)
- **Setup:** Claude Opus 5.6 in the Claude app, using the Playwright MCP tools on Zeel's laptop through the Claude desktop app
- **Page title:** Practice Software Testing - Toolshop - v5.0 with bugs
- **New session:** the browser was closed before every test, and between the two values of TC15
- **About this file:** it is a condensed record written by Claude from the tool results in the chat, not a word-for-word transcript. The original Playwright files (page snapshots, console logs, screenshots) were saved on Zeel's laptop in `%TEMP%\.playwright-mcp`.

**Result: 10 executed · 6 passed · 4 failed · 0 blocked**

## Rows for `logs/test-execution-log.md`

| Test ID | Module | Expected Result | Actual Result | Status (Pass / Fail / Blocked) | MCP Evidence (tool calls, transcript file) | Screenshot | Executed by | Date |
|---|---|---|---|---|---|---|---|---|
| TC11 | Product Details | Same name and price on card and details page | Both show "Claw Hammer" and $11.48 | Pass | browser_navigate, browser_wait_for, browser_snapshot, browser_find, browser_click, browser_take_screenshot; TC11-TC20_2026-12-23_zeel_execution-log.md | TC11_pass_2026-12-23_zeel.png | Zeel | 2026-12-23 |
| TC12 | Product Details | All seven product details visible | Image, "Claw Hammer", Hammer, Brand name 1, CO₂ rating D, $11.48 and description are shown | Pass | browser_navigate, browser_click, browser_wait_for, browser_find, browser_take_screenshot; TC11-TC20_2026-12-23_zeel_execution-log.md | TC12_pass_2026-12-23_zeel.png | Zeel | 2026-12-23 |
| TC13 | Product Details | Quantity is 2 after one click on "+" | Quantity stays at 1 | Fail | browser_navigate, browser_click, browser_wait_for, browser_find, browser_take_screenshot; TC11-TC20_2026-12-23_zeel_execution-log.md | TC13_fail_2026-12-23_zeel.png | Zeel | 2026-12-23 |
| TC14 | Product Details | 2 becomes 1, then stays 1 | Quantity stays at 2 after the first and second click on "−" | Fail | browser_navigate, browser_click, browser_wait_for, browser_type, browser_find, browser_take_screenshot; TC11-TC20_2026-12-23_zeel_execution-log.md | TC14_fail_2026-12-23_zeel.png | Zeel | 2026-12-23 |
| TC15 | Product Details | 0 and −1 are corrected to 1 or explained; badge never 0 or negative | Both times the field changes to 1 and the badge shows 1. The general error from TC16 also appears. | Pass | browser_navigate, browser_click, browser_wait_for, browser_type, browser_find, browser_take_screenshot; TC11-TC20_2026-12-23_zeel_execution-log.md | TC15_pass_2026-12-23_zeel.png (0), TC15_pass_2026-12-23_zeel_2.png (−1) | Zeel | 2026-12-23 |
| TC16 | Product Details | Badge shows 2 and no error appears | Badge shows 2, but the message "Oeps, something went wrong." appears | Fail | browser_navigate, browser_click, browser_wait_for, browser_type, browser_take_screenshot; TC11-TC20_2026-12-23_zeel_execution-log.md | TC16_fail_2026-12-23_zeel.png | Zeel | 2026-12-23 |
| TC17 | Product Details | "Out of stock" shown, four controls disabled | "Out of stock" is shown; "+", "−", quantity field and "Add to cart" are disabled | Pass | browser_navigate, browser_click, browser_wait_for, browser_find, browser_take_screenshot; TC11-TC20_2026-12-23_zeel_execution-log.md | TC17_pass_2026-12-23_zeel.png | Zeel | 2026-12-23 |
| TC18 | Product Details | A message says the product cannot be added | "Unauthorized, can not add product to your favorite list." | Pass | browser_navigate, browser_click, browser_wait_for, browser_take_screenshot; TC11-TC20_2026-12-23_zeel_execution-log.md | TC18_pass_2026-12-23_zeel.png | Zeel | 2026-12-23 |
| TC19 | Product Details | Own product not listed; all related products have the same category and open correctly | Six products listed, "Claw Hammer" not among them. All six open under their own name with category Hammer. | Pass | browser_navigate, browser_click, browser_wait_for, browser_find, browser_take_screenshot; TC11-TC20_2026-12-23_zeel_execution-log.md | TC19_pass_2026-12-23_zeel.png | Zeel | 2026-12-23 |
| TC20 | Product Details | Labels correct, no control covers another | Heading reads "Reltded products". "Add to favourites" covers the right 50 px of "Add to cart". | Fail | browser_navigate, browser_resize, browser_click, browser_wait_for, browser_snapshot, browser_take_screenshot; TC11-TC20_2026-12-23_zeel_execution-log.md | TC20_fail_2026-12-23_zeel.png | Zeel | 2026-12-23 |

## Key tool calls and results

| Test ID | Action sent by Playwright | Result read from the page |
|---|---|---|
| TC11 | `page.locator('[data-test="product-8"]').click()` | URL `#/product/8`, heading "Claw Hammer", $11.48 |
| TC12 | Same click, then page search | Category Hammer, Brand name 1, $11.48, description. CO₂ letter read from the screenshot. |
| TC13 | `page.locator('[data-test="increase-quantity"]').click()` | `spinbutton: "1"`, unchanged after 2 seconds |
| TC14 | `page.locator('[data-test="quantity"]').fill('2')`, then `[data-test="decrease-quantity"]` clicked twice | `spinbutton: "2"` after each click |
| TC15 | `fill('0')` and later `fill('-1')`, each followed by a click on `[data-test="add-to-cart"]` | Field 1, badge "1", alert "Oeps, something went wrong." |
| TC16 | `fill('2')`, then a click on `[data-test="add-to-cart"]` | Field 2, badge "2", alert "Oeps, something went wrong." |
| TC17 | `page.locator('[data-test="product-4"]').click()` | "−", "+", quantity field and "Add to cart" marked `[disabled]`, text "Out of stock" |
| TC18 | `page.locator('[data-test="add-to-favorites"]').click()` | Alert "Unauthorized, can not add product to your favorite list." |
| TC19 | `a[href="#/product/6"]`, then 7, 9, 10, 11 and 12 | Each page has the listed name and category Hammer |
| TC20 | Window set to 1400 × 900 | "Add to cart": x 704 to 835. "Add to favourites": starts at x 785. |

## Deviations and difficulties

- **TC19:** Claude returned to the Claw Hammer page by opening its address, not with the browser's Back button.
- **TC15 and TC16:** some screenshots do not show the cart badge because the page was scrolled. The badge value comes from the page snapshot; the TC16 screenshot shows it.
- **No interruptions** occurred during the run.
- **Independence:** Claude explored the module, wrote the test cases and ran them in the same conversation. Several defects were already known before the test cases were written.
