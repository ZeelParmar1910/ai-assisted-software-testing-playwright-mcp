Page title: **"Practice Software Testing - Toolshop - v5.0 with bugs"**, so the page loaded.

I tested the sorting and filtering controls directly in the browser. All six sort options returned the wrong order. The price slider test is inconclusive (see O10).

## UI Elements

| # | Visible label | Type | What it appears to do (observed) |
|---|---|---|---|
| 1 | **"Sorth"** (section heading) + unlabelled dropdown | Select | Starts with a blank option selected. Options: Name (A - Z), Name (Z - A), Price (High - Low), Price (Low - High), CO₂ Rating (Best First), CO₂ Rating (Worst First). Choosing one reorders the product grid without reloading the page. |
| 2 | "Price Range" | Slider with two handles (`ngx-slider`, `ngx-slider-max`) | Shows 0 and 200 at the ends of the scale; the default range is 1 to 100. The max handle moved with the keyboard (PageDown took it to 20). |
| 3 | "Search" | Text box | Takes a keyword. |
| 4 | "X" | Button | Clears the search text and brings back the full product list. |
| 5 | **"Serch"** | Button | Runs the search. Searching "saw" showed "Searched for: saw" and listed Wood Saw and Circular Saw. |
| 6 | "Filters" → "By category:" | Checkboxes in groups | **Hand Tools:** Hammer, Hand Saw, Wrench, Screwdriver, Pliers. **Power Tools:** Grinder, Sander, Saw, Drill. **Other** stands alone. Ticking one narrows the grid to that category. |
| 7 | "By brand:" | Checkboxes | Brand name 1 to Brand name 10. Ticking one changes the product list. |
| 8 | "Sustainability:" | Checkbox | "Show only eco-friendly products". |
| 9 | Product grid | Product cards (links) | Each card has an "ECO" badge, the product name, a CO₂ rating scale A–E with one letter highlighted, the price and sometimes "Out of stock". 9 cards per page. The scale's tooltip reads "Environmental impact rating (A=lowest, E=highest)". |
| 10 | Pagination | Navigation | « Previous, 1, 2, 3, Next ». Shown for the full list; it was gone when only the Hammer filter was on (7 results). |

## Requirements

- **REQ21** – When the user selects "Name (A - Z)" in the sort dropdown, the product grid shall show products in ascending alphabetical order by name.
- **REQ22** – When the user selects "Name (Z - A)", the product grid shall show products in descending alphabetical order by name.
- **REQ23** – When the user selects "Price (Low - High)", the product grid shall show products in ascending order of displayed price.
- **REQ24** – When the user selects "Price (High - Low)", the product grid shall show products in descending order of displayed price.
- **REQ25** – When the user selects "CO₂ Rating (Best First)", products with the best highlighted CO₂ rating (A, then B, and so on) shall appear first, and "CO₂ Rating (Worst First)" shall reverse that order.
- **REQ26** – When the user ticks a category checkbox (for example "Hammer"), the grid shall show only products in that category; when several are ticked, it shall show products from any of them.
- **REQ27** – When the user ticks "Show only eco-friendly products", the grid shall show only products marked as eco-friendly.
- **REQ28** – When the user moves a Price Range slider handle, the grid shall show only products priced within the selected range.
- **REQ29** – When the user enters a keyword and clicks the search button, the grid shall show only products whose names contain that keyword, along with a "Searched for: <keyword>" caption.
- **REQ30** – When the user clicks "X" next to the search box, the search text and caption shall be cleared and the unfiltered product list shall appear again.

## Observations

**Sorting**
- **O1 – Name sort is reversed.** "Name (A - Z)" listed Wood Saw, Thor Hammer, Slip Joint Pliers… (Z→A). "Name (Z - A)" listed Adjustable Wrench, Angled Spanner, Belt Sander… (A→Z). The option values in the page are also swapped: "Name (A - Z)" has the value `name,desc`.
- **O2 – Price sort is reversed.** "Price (High - Low)" started at $4.92, $9.17, $11.14 (lowest first). "Price (Low - High)" started at $125.23, $119.24, $100.79 (highest first).
- **O3 – CO₂ sort is reversed.** "Best First" listed E-rated products first (Random Orbit Sander, Belt Sander, Sheet Sander), then D. "Worst First" started with B-rated products, then C, then D. I saw no A-rated product in the first page of either sort.
- **O4** – The dropdown starts on a blank, unlabelled option.

**Filtering**
- **O5 – The eco filter did nothing visible.** After ticking "Show only eco-friendly products", the first page was the same as the unfiltered list, with the same 3 pages.
- **O6 – ECO badges look wrong.** Every card I checked had an "ECO" badge, even though those products have a CO₂ rating of D. Whether a D-rated product should count as eco-friendly isn't stated anywhere, so this is unclear.
- **O7 – Brand filter is unclear.** Ticking "Brand name 1" changed the list: Bolt Cutters and Slip Joint Pliers disappeared. The page doesn't show each product's brand, so I couldn't check whether the result is right. The placeholder brand names ("Brand name 1"…"10") are also odd.
- **O8 – Filters stay on after navigation.** Going back to the home URL inside the app kept the Hammer and Wrench boxes ticked. Only a full page reload cleared them. This may be intended.
- **O9** – There is a "Hand Saw" category, but searching "saw" found only Wood Saw and Circular Saw. I didn't check which category those products belong to.

**Price slider**
- **O10 – The slider doesn't seem to filter.** With the default 1–100 range, products costing $125.23 and $119.24 still appeared. After I moved the max handle to 20 with the keyboard, Bolt Cutters ($48.41) still appeared. I only moved it with the keyboard, not by dragging, so the filter may run only after a mouse drag. Treat this as unconfirmed.
- **O11** – The scale shows 0–200 but the default range is 1–100. It's unclear whether this is meant to be the full price range.

**Labels and other**
- **O12 – Typos:** the sort heading says "Sorth" (should be "Sort"), the search button says "Serch" (should be "Search"), and the nav menu says "Contakt" (should be "Contact", outside this module).
- **O13 – Outside this module:** the "Home" nav link points to `#/contact`.
- **O14** – The browser console showed 4 errors when the page loaded. I didn't look into them.

I didn't sign in, register, check out or submit any form. I didn't test pagination together with filters, combined category + brand + price filters, or searches that return no results.
