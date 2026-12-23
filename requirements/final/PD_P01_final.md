# PD: Final requirements (REQ11–REQ20)

**Module:** Product Details · **Owner:** Zeel · **Date:** 2026-12-23
**Raw AI output:** `requirements/raw/PD_P01_raw.md`
**Review status:** Zeel asked Claude to choose the best option for each open question. The decisions below are Claude's; Zeel still has to read and confirm them.

| Req ID | Module | Requirement | Priority | Expected application behaviour | Source of evidence or assumption |
|---|---|---|---|---|---|
| REQ11 | Product Details | Clicking a product card shall open the details page of that product. | High | The details page shows the same name and price as the card. | Observed: Combination Pliers. |
| REQ12 | Product Details | The page shall show the product's image, name, category, brand, CO₂ rating, price and description. | High | All seven items are visible and not empty. | Observed on two products. |
| REQ13 | Product Details | The "+" button shall increase the quantity by 1. | High | 1 becomes 2 after one click. | Assumption from the button's purpose. |
| REQ14 | Product Details | The "−" button shall decrease the quantity by 1, but not below 1. | High | 2 becomes 1; another click leaves it at 1. | Assumption from the button's purpose. |
| REQ15 | Product Details | Quantities below 1 shall not be accepted. | Medium | For 0 and −1, the value is corrected to 1 or a message explains the problem. The cart never shows 0 or a negative number. | Partly observed (0). −1 is an assumption. |
| REQ16 | Product Details | "Add to cart" shall add the selected quantity without an error. | High | The cart badge shows the selected quantity and no error message appears. | Badge observed. "No error" is an assumption. |
| REQ17 | Product Details | An out-of-stock product shall be marked and shall not be orderable. | High | "Out of stock" is shown; quantity controls and "Add to cart" are disabled. | Observed: Long Nose Pliers. |
| REQ18 | Product Details | A signed-out user who clicks "Add to favourites" shall be told that this is not allowed. | Low | A message explains that the product cannot be added. | Observed. |
| REQ19 | Product Details | The page shall list related products from the same category, and each shall open its own details page. | Medium | The current product is not listed; every listed product has the same category and opens correctly. | Observed for pliers only. Other categories are an assumption. |
| REQ20 | Product Details | Labels shall be spelled correctly and controls shall not cover each other. | Low | Headings and button labels are correct and fully readable. | Assumption from general usability. |

## Changes after review

| Req ID | Problem in the AI version | Change | Reason |
|---|---|---|---|
| REQ16 | Required a success message that was never observed. | Now requires the right quantity and no error. | An unsupported assumption could cause a false failure. |
| REQ15 | Mixed valid and invalid input; "not accept" was unclear. | Limited to values below 1, with −1 added and the accepted reactions defined. | The result can now be judged clearly. Valid input is covered by REQ16. |
| REQ19 | Based only on pliers. | The test must use another category and check every listed product. | One category is not enough evidence. |
| REQ14 | Splitting it into two tests was considered. | Kept as one sequence: 2 → 1 → 1. | A test of "1 stays 1" alone would pass even if the button did nothing. |
