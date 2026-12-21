I wrote 46 test cases for sorting and filtering on the site. I also ran about half of them, either in the browser or against the API calls the page makes, and found 10 defects.

The file is `C:\Users\Vighnajit\sqa-clean\filter-sort-test-cases.md`. Each case has an ID, steps, an expected result and an observed result, grouped by area: sorting, category, brand, eco-friendly, price slider, search, and pagination with combined filters.

**Main defects found:**
- **Sorting is reversed:** all six sort options sort the opposite way to their label. For example, "Name (A - Z)" lists Z to A, and "CO₂ Best First" puts the worst-rated products first.
- **Eco-friendly filter does nothing:** ticking it leaves the list unchanged, because the server ignores that setting.
- **Price slider maximum is ignored:** the upper value is never sent, so products over $100 still show even with the maximum set to $80.
- **No page controls:** only 9 of the 26 products can be reached.
- **Search ignores everything else:** it drops the active filters, price range and sort. Searching "hammer" also misses Sledgehammer.
- **ECO badge doesn't match the CO₂ rating:** products rated D and E carry the badge, while B-rated ones don't.
- **Smaller issues:** the default price range doesn't match what's displayed, requests ask for "page 0", and there are typos ("Sorth", "Serch").

**Still to do:**
- Cases marked **PASS (API)** were only checked against the server's responses and still need a run in the browser, mainly to confirm the "no products found" messages.
- 21 cases are marked **NOT RUN**. These cover things like the slider handles crossing each other, the Back button, and several filters applied at once.
- Checking that sort order carries across pages is blocked until there are page controls.

I can also turn these into automated Playwright tests, or publish them as a shareable page.
