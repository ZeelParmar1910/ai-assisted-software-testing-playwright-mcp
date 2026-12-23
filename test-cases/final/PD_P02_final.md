# PD: Final test cases (TC11–TC20)

**Module:** Product Details · **Owner:** Zeel · **Date:** 2026-12-23
**Raw AI output:** `test-cases/raw/PD_P02_raw.md` · **Requirements:** `requirements/final/PD_P01_final.md`
**Review status:** corrected by Claude on Zeel's request before execution. Zeel still has to read and confirm.

**Common precondition (CP):** New browser session, home page https://with-bugs.practicesoftwaretesting.com/ fully loaded, signed out, no cart icon visible in the menu.

| Test Case ID | Req ID | Test Scenario | Technique | Preconditions | Test Steps | Test Data | Expected Result |
|---|---|---|---|---|---|---|---|
| TC11 | REQ11 | Open details from a card | Positive | CP | 1. Note name and price on the "Claw Hammer" card.<br>2. Click the card.<br>3. Read name and price on the details page. | Claw Hammer | Name and price are the same on card and details page. |
| TC12 | REQ12 | Product information is complete | Positive | CP | 1. Click the "Claw Hammer" card.<br>2. Wait for the page.<br>3. Check each item in the expected result. | Claw Hammer | Image, name, category, brand, highlighted CO₂ letter, price and description are visible and not empty. |
| TC13 | REQ13 | Increase quantity | Positive, state transition | CP, then open "Claw Hammer"; quantity is 1 | 1. Click "+" once.<br>2. Read the quantity. | One click | Quantity is 2. |
| TC14 | REQ14 | Decrease quantity to the minimum | Boundary Value Analysis, state transition | CP, then open "Claw Hammer" | 1. Type 2 in the quantity field.<br>2. Click "−" and read the quantity.<br>3. Click "−" again and read the quantity. | Start value 2 | After step 2 the quantity is 1. After step 3 it is still 1. |
| TC15 | REQ15 | Quantity below the minimum | Boundary Value Analysis, negative | CP, then open "Claw Hammer" | 1. Type 0 and click "Add to cart".<br>2. Read field, message and cart badge.<br>3. Start again from the preconditions.<br>4. Type −1 and click "Add to cart".<br>5. Read field, message and cart badge. | 0, then −1 | Each time the field is corrected to 1, or a message explains the allowed quantity. The badge never shows 0 or a negative number. |
| TC16 | REQ16 | Add a quantity to the cart | Positive, decision table rule 1 | CP, then open "Claw Hammer" | 1. Type 2 in the quantity field.<br>2. Click "Add to cart".<br>3. Read the message and the cart badge. | 2 | The cart badge shows 2 and no error message appears. |
| TC17 | REQ17 | Out-of-stock product | Equivalence Partitioning, negative, decision table rule 3 | CP | 1. Click the "Long Nose Pliers" card.<br>2. Check the stock text, "+", "−", the quantity field and "Add to cart". | Long Nose Pliers | "Out of stock" is shown and all four controls are disabled. |
| TC18 | REQ18 | Favourites while signed out | Negative | CP, then open "Claw Hammer" | 1. Click "Add to favourites".<br>2. Read the message. | None | A message says that the product cannot be added to the favourites. |
| TC19 | REQ19 | Related products in another category | Equivalence Partitioning | CP, then open "Claw Hammer" | 1. Note its category and all related products.<br>2. Open each related product from the "Claw Hammer" page and note name and category. | Claw Hammer | "Claw Hammer" is not in its own list. Every related product opens under its own name and has the same category. |
| TC20 | REQ20 | Labels and layout | Usability | CP, then open "Claw Hammer" in a window at least 1200 px wide | 1. Read the headings and button labels in the product area.<br>2. Check whether any control covers another. | Claw Hammer | All headings and labels are spelled correctly and fully readable. No control covers another. |

**Decision table coverage:** rule 1 = TC16, rule 2 = TC15, rule 3 = TC17.
