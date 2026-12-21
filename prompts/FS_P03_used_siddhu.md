You are executing manual test cases on a real website using the Playwright MCP
browser tools. Website: https://with-bugs.practicesoftwaretesting.com/

Test cases to execute (TC21–TC30, module Product Filtering and Sorting):

Common precondition (CP): Open https://with-bugs.practicesoftwaretesting.com/ in a fresh tab (full page load). The product list has loaded, no checkbox is ticked, the sort dropdown (under the heading "Sorth") is blank, the search box is empty, and the Price Range handles are at their defaults (1 and 100).

Setting a slider handle: drag the handle with the mouse towards the target value and release it, then fine-tune with the Left/Right Arrow keys (1 unit per press) until the number label above the handle shows the target value.

| Test Case ID | Requirement ID | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result |
|---|---|---|---|---|---|---|
| TC21 | REQ21 | Sort products by name, ascending | CP | 1. Open the URL. 2. In the left sidebar, click the dropdown under the heading "Sorth". 3. Select "Name (A - Z)". 4. Wait for the product grid to reload. 5. Write down the names of all cards on page 1, top-left to bottom-right. | Sort option: "Name (A - Z)" | Every product name comes alphabetically at or after the one before it (A→Z, ignoring case). |
| TC22 | REQ22 | Sort products by name, descending | CP | 1. Open the URL. 2. Click the dropdown under "Sorth". 3. Select "Name (Z - A)". 4. Wait for the grid to reload. 5. Write down the names of all cards on page 1 in display order. | Sort option: "Name (Z - A)" | Every product name comes alphabetically at or before the one before it (Z→A). |
| TC23 | REQ23 | Sort products by price, ascending | CP | 1. Open the URL. 2. Click the dropdown under "Sorth". 3. Select "Price (Low - High)". 4. Wait for the grid to reload. 5. Write down the price on each card on page 1 in display order. | Sort option: "Price (Low - High)" | Each price is greater than or equal to the one before it; the first card shows the lowest price on the page. |
| TC24 | REQ24 | Sort products by price, descending | CP | 1. Open the URL. 2. Click the dropdown under "Sorth". 3. Select "Price (High - Low)". 4. Wait for the grid to reload. 5. Write down the price on each card on page 1 in display order. | Sort option: "Price (High - Low)" | Each price is less than or equal to the one before it; the first card shows the highest price on the page. |
| TC25 | REQ25 | Sort by CO₂ rating, best first and then worst first | CP | 1. Open the URL. 2. Select "CO₂ Rating (Best First)" in the dropdown under "Sorth". 3. Wait for the reload and write down the highlighted letter (A–E) on each card's CO₂ scale, in order. 4. Select "CO₂ Rating (Worst First)". 5. Wait for the reload and write down the highlighted letters again. | Sort options: "CO₂ Rating (Best First)", then "CO₂ Rating (Worst First)" | After step 3 the letters are in alphabetical order (A before B before … E). After step 5 they are in reverse order (E before D before … A). |
| TC26 | REQ26 | Filter by one category, then by two categories (OR) | CP | 1. Open the URL. 2. Under "Filters → By category:", tick "Hammer". 3. Wait for the reload and write down all product names. 4. Also tick "Pliers" (leave "Hammer" ticked). 5. Wait for the reload and write down all product names. | Categories: "Hammer", then "Hammer" + "Pliers" | After step 3 only hammer products are shown. After step 5 hammer products plus pliers products are shown and nothing from any other category. |
| TC27 | REQ27 | Show only eco-friendly products | CP | 1. Open the URL. 2. Write down the names of the cards on page 1 and note which cards have NO green "ECO" badge (baseline). 3. Scroll the sidebar to "Sustainability:" and tick "Show only eco-friendly products". 4. Wait for the reload. 5. Check every card shown for the "ECO" badge and compare the list with the baseline. | Checkbox: "Show only eco-friendly products" = ticked | Every card shown has the green "ECO" badge, and the products without the badge noted in step 2 are no longer shown. |
| TC28 | REQ28 | Price range filter with inclusive boundaries (edge) | CP | 1. Open the URL. 2. Under "Price Range", set the left (min) handle to 10. 3. Set the right (max) handle to 20. 4. Wait for the grid to reload. 5. Write down the price of every card. | Price range: min = 10, max = 20 | The labels show 10 and 20. Every card shows a price from $10.00 to $20.00 inclusive; no card is below $10.00 or above $20.00. |
| TC29 | REQ29 | Category filter and sort combined, then filter removed | CP | 1. Open the URL. 2. Count the product cards on page 1 (baseline). 3. Tick the "Hammer" category. 4. Select "Price (High - Low)" in the dropdown under "Sorth". 5. Write down the names and prices shown. 6. Untick "Hammer". 7. Wait for the reload and count the cards on page 1. | Category: "Hammer"; sort: "Price (High - Low)" | After step 5 only hammer products are shown, with prices in descending order. After step 7 products from other categories are shown again and the card count on page 1 equals the baseline from step 2. |
| TC30 | REQ30 | Filters that match no product (negative) | CP | 1. Open the URL. 2. Set the left (min) handle of "Price Range" to 0. 3. Set the right (max) handle to 1. 4. Wait for the grid to reload. 5. Observe the product area. | Price range: min = 0, max = 1 | No product cards are shown, and a message telling the user that no products were found is shown in the product area. |

Strict rules:
1. Use the Playwright MCP tools for every interaction. Do NOT simulate browser
   interactions, guess page content, or invent observations. If you did not see
   it in a tool result, it did not happen. Do not use the site's API or any
   script to decide a result; judge only what the browser page shows.
2. First open the website and confirm it has loaded (report the page title).
3. Execute the tests sequentially, starting with TC21, ONE test at a time.
4. Before each test, state: Test Case ID, preconditions, steps, expected result.
5. Establish the preconditions before the steps (reload the home page so no
   filter or sort is active from the previous test).
6. Perform each step exactly as written. If a step cannot be done as written,
   stop that test and explain why.
7. After each test, record:
   - Actual Result: what you actually observed (quote visible text, product
     names, prices, counts).
   - Status: Pass, Fail, or Blocked.
     Pass = actual matches expected, with evidence.
     Fail = actual differs from expected.
     Blocked = the test could not be executed (explain why).
     Never mark Pass without evidence.
   - MCP Evidence: the names of the Playwright tools you called.
   - Screenshot: take a screenshot for EVERY test showing the result, and save
     it in the folder "evidence" with the name
     {TEST_ID}_{status}_2026-12-21_siddhu.png (for example
     TC23_fail_2026-12-21_siddhu.png).
8. Do not skip any test. Do not register accounts, sign in, perform checkout,
   or execute destructive operations. Stay inside Product Filtering and Sorting.
9. If you hit an error or limit, stop and tell me the last completed test ID.

After all tests, produce:
A) Test Execution Log as a table:
| Test ID | Expected Result | Actual Result | Status | MCP Evidence | Screenshot |
B) Summary: total, passed, failed, blocked.
C) Discrepancies that need further investigation.
