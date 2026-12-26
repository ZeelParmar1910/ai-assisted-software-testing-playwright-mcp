# PD: Final bug reports (Product Details)

**Raw version:** `bug-reports/PD_P04_raw.md`. **Change:** BUG-PD-05 added after the comparison with the manual homework.

**Prompt:** `prompts/P04-bug-reports.md`, followed as a guideline and not sent as a separate message · **Written by:** Claude, 2026-12-23 · **Review:** Zeel still has to confirm.
**Reproduction:** each defect was seen on Claw Hammer in the test run and on Combination Pliers in the earlier exploration.

The four failed tests come from four defects. TC13 and TC14 share one; TC20 revealed two. BUG-PD-05 was not found by TC11–TC20.

## BUG-PD-01: The quantity buttons "+" and "−" do nothing

- **Linked tests:** TC13, TC14 · **Severity:** High · **Priority:** High
- **Steps:** 1. Open the home page. 2. Open "Claw Hammer". 3. Click "+". 4. Type 2 and click "−".
- **Expected:** The quantity goes from 1 to 2, and from 2 to 1.
- **Actual:** The quantity does not change.
- **Workaround:** Type the quantity.
- **Evidence:** TC13_fail_2026-12-23_zeel.png, TC14_fail_2026-12-23_zeel.png
- **Possible cause:** The buttons are not connected to the quantity field.

## BUG-PD-02: An error appears although the product is added to the cart

- **Linked test:** TC16 (also seen in TC15) · **Severity:** High · **Priority:** High
- **Steps:** 1. Open "Claw Hammer". 2. Type 2. 3. Click "Add to cart".
- **Expected:** The cart badge shows 2 and no error appears.
- **Actual:** The badge shows 2, but "Oeps, something went wrong." appears. A customer may think the order failed and try again.
- **Evidence:** TC16_fail_2026-12-23_zeel.png
- **Possible cause:** The wrong message is shown after a successful action.

## BUG-PD-03: "Add to favourites" covers part of "Add to cart"

- **Linked test:** TC20 · **Severity:** Medium · **Priority:** Medium
- **Steps:** 1. Open "Claw Hammer" in a window 1400 px wide. 2. Look at the two buttons.
- **Expected:** Both labels are fully readable.
- **Actual:** The right 50 px of "Add to cart" are covered, so its label is cut off. A click there may hit the wrong button (not tested).
- **Evidence:** TC20_fail_2026-12-23_zeel.png
- **Possible cause:** Wrong position or spacing in the page style.

## BUG-PD-04: The heading reads "Reltded products"

- **Linked test:** TC20 · **Severity:** Low · **Priority:** Low
- **Steps:** 1. Open "Claw Hammer". 2. Read the heading above the other products.
- **Expected:** "Related products"
- **Actual:** "Reltded products"
- **Evidence:** TC20_fail_2026-12-23_zeel.png
- **Possible cause:** Typing error in the page text.

## BUG-PD-05: The quantity is carried over to the next product

- **Linked test:** none. Found in the manual homework (BUG-14) and confirmed with Playwright MCP on 2026-12-23.
- **Severity:** High · **Priority:** Medium
- **Steps:** 1. Open "Combination Pliers". 2. Type 3 and click "Add to cart". 3. Click the related product "Pliers". 4. Read the quantity.
- **Expected:** The new product page starts with quantity 1.
- **Actual:** The quantity is 3. A customer could order too many by mistake.
- **Evidence:** PD_followup_quantity-carried-over_2026-12-23_zeel.png
- **Possible cause:** The quantity is not reset when another product opens.

## Note for the Shopping Cart module (Niraj)

During exploration, quantity 3 of Combination Pliers was added and the badge showed 3. A second add with quantity 1 changed the badge to 1, not 4. This was seen once and is outside this module. It should be tested in TC31–TC40.
