# Test Cases — Product Filtering & Sorting

**Application:** Practice Software Testing – Toolshop v5.0 (with bugs)
**URL:** https://with-bugs.practicesoftwaretesting.com/
**API:** https://api-with-bugs.practicesoftwaretesting.com
**Area under test:** Home page product listing: Sort dropdown, Price Range slider, Search, Category / Brand / Sustainability filters, and how these work together.
**Explored on:** 2026-12-21 (Chrome via Playwright, logged out)

## Status legend

| Status | Meaning |
|---|---|
| **PASS** | Run in the UI; result matched the expected result |
| **FAIL** | Run in the UI; result did not match |
| **FAIL (API)** | Checked against the API the UI calls; result did not match |
| **PASS (API)** | Checked against the API only; still needs a UI run |
| **NOT RUN** | Written but not run yet |

## Reference test data (taken from the API)

- Default listing: **26 products**, 9 per page (3 pages). The 3 "Other" products (Excavator, Bulldozer, Crane) are not in the default listing.
- Categories: Hand Tools → Hammer(3), Hand Saw(4), Wrench(5), Screwdriver(6), Pliers(7); Power Tools → Grinder(8), Sander(9), Saw(10), Drill(11); Other(12)
- Brands: Brand name 1–10. Only brands 1 and 2 have products. Brand 2 = Bolt Cutters, Slip Joint Pliers.
- Hammer category (7): Claw Hammer, Claw Hammer with Fiberglass Handle, Claw Hammer with Shock Reduction Grip, Court Hammer, Hammer, Sledgehammer, Thor Hammer
- Cheapest product: Phillips Screwdriver $4.92. Most expensive in the listing: Cordless Drill 20V $125.23.
- Products over $100: Random Orbit Sander $100.79, Cordless Drill 18V $119.24, Cordless Drill 20V $125.23
- CO₂ ratings: B = Wood Saw and the 4 Cordless Drills; C = 2 Screwdrivers; E = 3 Sanders; D = all the rest

---

## 1. Sorting

| ID | Title | Steps | Expected result | Status / Observed |
|---|---|---|---|---|
| TC-SRT-01 | Default order and sort control | 1. Open the home page | The sort dropdown shows a blank or "default" option. The heading reads "Sort". The listing loads without errors. | **FAIL** (cosmetic): heading reads "Sorth" |
| TC-SRT-02 | Name (A - Z) | 1. Choose "Name (A - Z)" | Products are in ascending alphabetical order. Page 1 starts with Adjustable Wrench, Angled Spanner, Belt Sander… | **FAIL**: list is Z→A (Wood Saw, Thor Hammer, Slip Joint Pliers…). The option sends `sort=name,desc`. |
| TC-SRT-03 | Name (Z - A) | 1. Choose "Name (Z - A)" | Products are in descending alphabetical order, starting with Wood Saw. | **FAIL**: the option sends `sort=name,asc`, so the order is reversed. |
| TC-SRT-04 | Price (High - Low) | 1. Choose "Price (High - Low)" | Prices decrease. First product is Cordless Drill 20V $125.23. | **FAIL**: the option sends `sort=price,asc`, so the cheapest product ($4.92) comes first. |
| TC-SRT-05 | Price (Low - High) | 1. Choose "Price (Low - High)" | Prices increase. First product is Phillips Screwdriver $4.92. | **FAIL**: the option sends `sort=price,desc`. |
| TC-SRT-06 | CO₂ Rating (Best First) | 1. Choose "CO₂ Rating (Best First)" | Ratings run A→E. B-rated products (Wood Saw, Cordless Drills) come first. | **FAIL**: E-rated Sanders come first. The option sends `co2_rating,desc`. |
| TC-SRT-07 | CO₂ Rating (Worst First) | 1. Choose "CO₂ Rating (Worst First)" | Ratings run E→A. The Sanders come first. | **FAIL**: B-rated products come first. The option sends `co2_rating,asc`. |
| TC-SRT-08 | Sort order continues across pages | 1. Sort by Name (A - Z) 2. Go to page 2 and page 3 | Page 2 continues where page 1 ended (Cordless Drill 12V…). No product repeats and none is missing. | **BLOCKED**: the UI shows no pagination control (see TC-CMB-01). The API's page 2 and 3 are in the correct order. |
| TC-SRT-09 | Sort is kept when a filter changes | 1. Choose a sort 2. Tick the Hammer category | The dropdown keeps its value. The filtered results are sorted. | **PASS**: the request keeps `sort=` together with `by_category=3`. |
| TC-SRT-10 | Sort applies to search results | 1. Search "hammer" 2. Choose Price (Low - High) | The search results are re-sorted by price. | **FAIL**: the search request (`/products/search?q=`) carries no sort parameter. |
| TC-SRT-11 | Products with equal values | 1. Sort by CO₂ (many products share rating D) 2. Reload twice | Products with the same rating keep a stable order, ideally with a secondary sort by name. | NOT RUN. Observed: products with the same rating are not ordered by name. |
| TC-SRT-12 | Sort survives reload and Back | 1. Choose a sort 2. Open a product 3. Press Back 4. Reload | The sort selection and the order are kept, or reset in a documented way. | NOT RUN |
| TC-SRT-13 | Sort labels match the sort direction (regression check) | For each option, compare the label with the `sort=` parameter sent | Every label matches its field and direction. | **FAIL**: all 6 options are reversed (see TC-SRT-02 to 07). |

## 2. Category filter

| ID | Title | Steps | Expected result | Status / Observed |
|---|---|---|---|---|
| TC-CAT-01 | One subcategory | 1. Tick "Hammer" | Exactly the 7 hammer products are shown (see the reference list). | **PASS**: 7 hammers shown, request has `by_category=3` |
| TC-CAT-02 | Two subcategories combine with OR | 1. Tick "Hammer" and "Pliers" | Union of both: 12 products (7 + 5). | **PASS (API)**: total 12. Needs a UI run. |
| TC-CAT-03 | Untick restores the list | 1. Tick "Hammer" 2. Untick it | The full default listing returns. | **PASS** |
| TC-CAT-04 | Category with no products | 1. Tick "Grinder" | A clear "no products found" message, with no empty grid and no errors. | **PASS (API)**: 0 results. Needs a UI check of the message. |
| TC-CAT-05 | "Other" category | 1. Tick "Other" | Excavator, Bulldozer and Crane are shown. | **PASS (API)**: 3 results. Needs a UI run. |
| TC-CAT-06 | Products shown belong to the category | 1. Tick "Drill" 2. Open each product | Each product's detail page shows category = Drill. | NOT RUN |
| TC-CAT-07 | Parent group (Hand Tools / Power Tools) | 1. Look for a way to select a whole group | Either the parent can be selected and includes all its children, or it is clearly only a label. | Observed: the parent is a label only. The API returns 0 for `by_category=1`. |

## 3. Brand filter

| ID | Title | Steps | Expected result | Status / Observed |
|---|---|---|---|---|
| TC-BRD-01 | One brand | 1. Tick "Brand name 2" | Only Bolt Cutters and Slip Joint Pliers are shown. | **PASS** |
| TC-BRD-02 | Two brands combine with OR | 1. Tick Brand name 1 and Brand name 2 | Union of both brands' products. | **PASS (API)**. Note: the API total is 29, but the default listing has 26, because brand filters include the 3 "Other" products. Confirm this is intended. |
| TC-BRD-03 | Brand with no products | 1. Tick "Brand name 3" | "No products found" message | **PASS (API)**: 0 results |
| TC-BRD-04 | Category and brand combine with AND | 1. Tick "Hammer" 2. Tick "Brand name 2" | 0 results, because no hammer is Brand 2. | NOT RUN |
| TC-BRD-05 | Category and brand, positive case | 1. Tick "Pliers" 2. Tick "Brand name 2" | Bolt Cutters and Slip Joint Pliers | NOT RUN |

## 4. Sustainability (eco-friendly) filter

| ID | Title | Steps | Expected result | Status / Observed |
|---|---|---|---|---|
| TC-ECO-01 | Show only eco-friendly products | 1. Tick "Show only eco-friendly products" | Only products with an ECO badge are shown. | **FAIL**: the list does not change and still includes Wood Saw and Phillips Screwdriver, which have no ECO badge. The API ignores `eco_friendly=1` and returns all 26. |
| TC-ECO-02 | Untick restores the list | 1. Tick, then untick the eco filter | The full listing returns. | **PASS** (trivially, since the filter never changed the list) |
| TC-ECO-03 | ECO badge matches the CO₂ rating | 1. Compare each card's ECO badge with its CO₂ rating | ECO badge only on low-CO₂ products (A/B). | **FAIL**: D- and E-rated products (Sanders, Pliers) carry ECO. B-rated Cordless Drills and Wood Saw do not. |
| TC-ECO-04 | Eco filter combined with category | 1. Tick "Drill" 2. Tick eco | Follows the badge rule from TC-ECO-03 | NOT RUN |

## 5. Price range slider

| ID | Title | Steps | Expected result | Status / Observed |
|---|---|---|---|---|
| TC-PRC-01 | Default range | 1. Open the home page and look at the slider | The handles span the whole catalogue (for example 0 to max price), so no product is hidden by default. The labels match the handle values. | **FAIL**: the scale is 0–200 but the handles sit at 1 and 100. Products over $100 still appear, because the request sends only `between=price,1`. |
| TC-PRC-02 | Lower the maximum | 1. Drag the max handle to 80 | Only products ≤ $80 are shown. Random Orbit Sander and Cordless Drill 18V/20V are hidden. | **FAIL**: the request is still `between=price,1`, so the max is never sent. |
| TC-PRC-03 | Raise the minimum | 1. Drag the min handle to 50 | Only products ≥ $50 are shown. | NOT RUN in the UI. The API filters correctly with `between=price,50,100` (4 results). |
| TC-PRC-04 | Product priced exactly on a boundary | 1. Set the range to 0–10 | Slip Joint Pliers $9.17 and Phillips Screwdriver $4.92 are shown. A product priced exactly at a handle value is included. | **PASS (API)**: 2 results |
| TC-PRC-05 | Handles cannot cross | 1. Drag min past max | The handles stop at each other or swap cleanly. The request never has min > max. | NOT RUN |
| TC-PRC-06 | Keyboard access | 1. Focus a handle 2. Use the arrow keys and PageUp/PageDown | The value changes and the list refreshes. `aria-valuenow` updates. | Partial: PageDown moved max to 80 and `aria-valuenow` updated, but see TC-PRC-02. |
| TC-PRC-07 | Price combined with category and sort | 1. Tick "Drill" 2. Set max 100 3. Sort Price (Low - High) | Drills ≤ $100, cheapest first: Cordless Drill 12V, then Cordless Drill 24V | NOT RUN |

## 6. Search

| ID | Title | Steps | Expected result | Status / Observed |
|---|---|---|---|---|
| TC-SRC-01 | Basic search | 1. Type "saw" 2. Press Enter or click Search | "Searched for: saw" caption. Wood Saw and Circular Saw are shown. | **PASS** |
| TC-SRC-02 | Case is ignored | 1. Search "HAMMER", then "hammer" | Same results for both | **PASS (API)** |
| TC-SRC-03 | Partial word matches | 1. Search "hammer" | All 7 hammers, including **Sledgehammer** | **FAIL (API)**: 6 results, Sledgehammer missing |
| TC-SRC-04 | No matches | 1. Search "zzzz" | A friendly "no products found" message | **PASS (API)**: 0 results. Needs a UI check of the message. |
| TC-SRC-05 | Clear search | 1. Search "saw" 2. Click X | The caption disappears and the full listing returns. | NOT RUN |
| TC-SRC-06 | Search combined with filters | 1. Tick "Brand name 2" 2. Search "pliers" | Only Slip Joint Pliers (Brand 2 and matches "pliers") | **FAIL**: the search request sends only `q`. Filters, price range and sort are dropped. |
| TC-SRC-07 | Empty or whitespace query | 1. Submit an empty search, then "   " | Either nothing happens or the full listing shows. No error. | NOT RUN |
| TC-SRC-08 | Special characters | 1. Search `%`, `'`, `<script>`, `Open-end` | No error. Input is escaped. "Open-end" finds Open-end Spanners (Set). | NOT RUN |
| TC-SRC-09 | Search UI text | 1. Inspect the search button | The button reads "Search". | **FAIL** (cosmetic): reads "Serch" |

## 7. Pagination and combined behaviour

| ID | Title | Steps | Expected result | Status / Observed |
|---|---|---|---|---|
| TC-CMB-01 | Pagination is available | 1. Open the home page (26 products, 9 per page) | A pager with pages 1–3 is shown, and all 26 products can be reached. | **FAIL**: no pager is rendered, so only 9 of 26 products can be reached. |
| TC-CMB-02 | A filter change resets to page 1 | 1. Go to page 2 2. Tick a category | Results start from page 1. | Observed: filter and sort requests send `page=0`. The API treats it as page 1, but this is still worth reporting. Blocked in the UI by TC-CMB-01. |
| TC-CMB-03 | Several filters at once | 1. Tick Hammer and Pliers 2. Tick Brand 1 3. Set max $15 4. Sort Price (High - Low) | Only Brand 1 hammers/pliers ≤ $15, most expensive first | NOT RUN (expected to fail because of TC-PRC-02 and TC-SRT-04) |
| TC-CMB-04 | Clear all filters | 1. Apply several filters 2. Untick everything | The default listing is fully restored. | NOT RUN |
| TC-CMB-05 | Filters survive Back navigation | 1. Apply filters 2. Open a product 3. Press Back | The filters, sort and results are kept. | NOT RUN |
| TC-CMB-06 | Loading state and errors | 1. Throttle the network 2. Change filters quickly | The latest selection wins. No stale results and no console errors. | NOT RUN |

---

## Defects found while writing these cases

| # | Severity | Summary | Test case |
|---|---|---|---|
| 1 | High | All 6 sort options send the opposite direction to their label (name, price, CO₂) | TC-SRT-02 to 07 |
| 2 | High | The eco-friendly filter has no effect, because the API ignores `eco_friendly` | TC-ECO-01 |
| 3 | High | The price slider's max value is never sent, so the upper bound is ignored | TC-PRC-01, 02 |
| 4 | High | No pagination control, so 17 of 26 products cannot be reached | TC-CMB-01 |
| 5 | Medium | Search drops the active filters, price range and sort | TC-SRT-10, TC-SRC-06 |
| 6 | Medium | Search "hammer" misses Sledgehammer | TC-SRC-03 |
| 7 | Medium | The ECO badge does not match the CO₂ rating (D/E marked eco, B not) | TC-ECO-03 |
| 8 | Low | The default slider range (1–100 on a 0–200 scale) does not match what is shown | TC-PRC-01 |
| 9 | Low | Filter and sort requests send `page=0` | TC-CMB-02 |
| 10 | Low | Typos: "Sorth", "Serch" | TC-SRT-01, TC-SRC-09 |
