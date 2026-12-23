# FS: Final reviewed requirements (REQ21–REQ30)

**Module:** Product Filtering and Sorting (FS) · **Owner:** Siddhu · **Date:** 2026-12-21

Raw AI output: `requirements/raw/FS_P01_raw.md`

## Final reviewed requirements (REQ21–REQ30)

| Req ID | Requirement |
|---|---|
| REQ21 | Selecting "Name (A - Z)" shall show products in ascending alphabetical order by name. |
| REQ22 | Selecting "Name (Z - A)" shall show products in descending alphabetical order by name. |
| REQ23 | Selecting "Price (Low - High)" shall show products in ascending order of displayed price. |
| REQ24 | Selecting "Price (High - Low)" shall show products in descending order of displayed price. |
| REQ25 | Selecting "CO₂ Rating (Best First)" shall show products from best rating (A) to worst (E), and "CO₂ Rating (Worst First)" shall reverse that order. |
| REQ26 | Ticking a category checkbox shall show only products in that category; ticking several shall show products from any of them. |
| REQ27 | Ticking "Show only eco-friendly products" shall show only products marked as eco-friendly. |
| REQ28 | Moving a Price Range slider handle shall show only products priced within the selected range. |
| REQ29 | A category filter and a sort option applied together shall both take effect, and unticking the filter shall restore the full product list. |
| REQ30 | When no products match the selected filters, no product cards shall be shown and the user shall be informed that no products were found. |

**Review of the AI requirements (P01):** REQ21–REQ28 were kept from P01 with small wording changes. P01's REQ29 and REQ30 were about Search, which belongs to the Product Search module (REQ01–REQ10, Aashu), so they were removed as out of scope. They were replaced by a combination requirement (REQ29) and a negative "no results" requirement (REQ30).
