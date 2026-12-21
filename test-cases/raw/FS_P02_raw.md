# Test cases TC21–TC30: Product Filtering and Sorting

I checked the live page first, so the option labels, category names and slider values below match what the site shows. Starting state when the page loads: the sort dropdown is blank, the Price Range slider runs from 0 to 200 with handles at **1** and **100**, and 9 product cards are shown.

**Common precondition (CP):** Open https://with-bugs.practicesoftwaretesting.com/ in a fresh browser tab. The home page product list has loaded, no checkboxes are ticked, the sort dropdown is blank, the Search box is empty and the Price Range handles are at their defaults (1 and 100).

**How to set a slider handle exactly:** click the handle to focus it, then press Left Arrow or Right Arrow (1 unit per press) until the number label above it shows the target value.

| Test Case ID | Requirement ID | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result |
|---|---|---|---|---|---|---|
| TC21 | REQ21 | Sort products by name, ascending | CP | 1. Open the URL.<br>2. In the left sidebar, click the sort dropdown under the sort heading.<br>3. Select "Name (A - Z)".<br>4. Wait for the product grid to reload.<br>5. Write down the product names of all cards, top-left to bottom-right. | Sort option: "Name (A - Z)" | Every product name comes alphabetically at or after the one before it (A→Z, ignoring case). For example, a name starting with "B" appears before one starting with "C". |
| TC22 | REQ22 | Sort products by name, descending | CP | 1. Open the URL.<br>2. Click the sort dropdown.<br>3. Select "Name (Z - A)".<br>4. Wait for the grid to reload.<br>5. Write down the product names of all cards in display order. | Sort option: "Name (Z - A)" | Every product name comes alphabetically at or before the one before it (Z→A). The first card's name is alphabetically the last among the cards shown. |
| TC23 | REQ23 | Sort products by price, ascending | CP | 1. Open the URL.<br>2. Click the sort dropdown.<br>3. Select "Price (Low - High)".<br>4. Wait for the grid to reload.<br>5. Write down the price shown at the bottom of each card, in display order. | Sort option: "Price (Low - High)" | Each displayed price is greater than or equal to the one before it. The first card shows the lowest price on the page. |
| TC24 | REQ24 | Sort products by price, descending | CP | 1. Open the URL.<br>2. Click the sort dropdown.<br>3. Select "Price (High - Low)".<br>4. Wait for the grid to reload.<br>5. Write down the displayed prices in order. | Sort option: "Price (High - Low)" | Each displayed price is less than or equal to the one before it. The first card shows the highest price on the page. |
| TC25 | REQ25 | Sort by CO₂ rating, best first and then worst first | CP | 1. Open the URL.<br>2. Click the sort dropdown and select "CO₂ Rating (Best First)".<br>3. Wait for the reload and write down the highlighted letter (A–E) on each card's CO₂ scale, in order.<br>4. Click the sort dropdown again and select "CO₂ Rating (Worst First)".<br>5. Wait for the reload and write down the highlighted letters again. | Sort options: "CO₂ Rating (Best First)", then "CO₂ Rating (Worst First)" | After step 3 the highlighted ratings never get better from one card to the next (A, A, B, …, E). After step 5 the ratings never get worse from one card to the next (E, …, B, A). |
| TC26 | REQ26 | Filter by one category, then by two categories (OR combination) | CP | 1. Open the URL.<br>2. Under "Filters → By category:", tick "Hammer".<br>3. Wait for the reload and write down all product names.<br>4. Also tick "Pliers" (leave "Hammer" ticked).<br>5. Wait for the reload and write down all product names. | Categories: "Hammer", then "Hammer" + "Pliers" | After step 3 only hammer products are shown (e.g. "Claw Hammer", "Thor Hammer") and no pliers, saws or power tools. After step 5 the grid shows the hammer products **plus** pliers products (e.g. "Combination Pliers", "Slip Joint Pliers"), and nothing from any other category. |
| TC27 | REQ27 | Show only eco-friendly products | CP | 1. Open the URL.<br>2. Scroll the sidebar to "Sustainability:".<br>3. Tick "Show only eco-friendly products".<br>4. Wait for the reload.<br>5. Look at the top-left corner of every product card. | Checkbox: "Show only eco-friendly products" = ticked | Every card shown has the green "ECO" badge, and no card without it is shown. |
| TC28 | REQ28 | Price range filter: inclusive boundaries (edge) | CP | 1. Open the URL.<br>2. Under "Price Range", click the left handle and press Right Arrow until its label reads 10.<br>3. Click the right handle and press Left Arrow until its label reads 20.<br>4. Wait for the grid to reload.<br>5. Write down the price of every card. | Price range: min = 10, max = 20 | Every card shows a price from $10.00 to $20.00 inclusive. No card is below $10.00 or above $20.00. For example, "Slip Joint Pliers" ($9.17) is no longer shown, while "Thor Hammer" ($11.14) is. |
| TC29 | REQ29 | Category filter and sort combined, then filter removed (combination) | CP | 1. Open the URL.<br>2. Write down the number of product cards shown (baseline).<br>3. Tick the "Hammer" category.<br>4. Select "Price (High - Low)" in the sort dropdown.<br>5. Write down the names and prices shown.<br>6. Untick "Hammer".<br>7. Count the product cards shown. | Category: "Hammer"; sort: "Price (High - Low)" | After step 5 only hammer products are shown, with prices in descending order. After step 6 products from all categories are shown again (not only hammers), and the card count equals the baseline from step 2. |
| TC30 | REQ30 | No products match the filters: empty result (negative) | CP. The catalogue has no product priced at or below $1. The cheapest product found was "Phillips Screwdriver" at $4.92. | 1. Open the URL.<br>2. Click the left Price Range handle and press Left Arrow until its label reads 0.<br>3. Click the right handle and press Left Arrow until its label reads 1.<br>4. Wait for the grid to reload. | Price range: min = 0, max = 1 | No product cards are shown in the grid, and a message saying no products were found (e.g. "There are no products found.") is shown where the products would be. |

**Negative and edge cases:** TC26 (several categories combined), TC28 (inclusive price boundaries), TC29 (filter plus sort, then the filter removed) and TC30 (empty result).

### Traceability

- **REQ21:** TC21
- **REQ22:** TC22
- **REQ23:** TC23
- **REQ24:** TC24, TC29
- **REQ25:** TC25
- **REQ26:** TC26, TC29
- **REQ27:** TC27
- **REQ28:** TC28, TC30
- **REQ29:** TC29
- **REQ30:** TC30

All 10 requirements are covered at least once.

### Things I noticed while checking the page (these are not test cases)

- **Sort options look swapped:** each option's value is the opposite of its label. For example, "Name (A - Z)" sends `name,desc` and "Price (Low - High)" sends `price,desc`. TC21–TC24 will probably fail because of this.
- **Typos in the sidebar:** the sort heading reads "Sorth" and the search box placeholder reads "Serch".
- **Products may be missing:** the site's API reports 26 products across 3 pages, but the home page showed 9 cards and no page links. This affects the baseline count in TC29.
- **Default price range hides products:** the slider starts at 1–100, so any product over $100 is hidden even when no filter is ticked.
- **Price in TC30 not checked in the UI:** I got the $4.92 cheapest price from the site's API. Before running TC30, sort by "Price (Low - High)" once to confirm nothing costs $1 or less.
