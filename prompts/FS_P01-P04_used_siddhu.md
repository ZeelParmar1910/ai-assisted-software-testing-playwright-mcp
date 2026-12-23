# SQA Final Project: Shared Prompt Templates (P01–P04)

**Owner:** Siddhu
**Target website:** https://with-bugs.practicesoftwaretesting.com/ (Toolshop v5.0, "with bugs" version)
**Tool:** Claude Code + Playwright MCP

## How to use these templates

1. Replace every placeholder in `{CURLY_BRACES}` with your own values:

| Placeholder | Aashu | Zeel | Siddhu | Niraj |
|---|---|---|---|---|
| `{MODULE}` | Product Search | Product Details | Product Filtering and Sorting | Shopping Cart |
| `{TC_RANGE}` | TC01–TC10 | TC11–TC20 | TC21–TC30 | TC31–TC40 |
| `{REQ_RANGE}` | REQ01–REQ10 | REQ11–REQ20 | REQ21–REQ30 | REQ31–REQ40 |
| `{NAME}` | aashu | zeel | siddhu | niraj |

2. Run them in order: P01, then P02, then P03, and P04 only when needed.
3. **Save Claude's raw output to the repo before you edit anything** (`raw/P0X_{NAME}_raw.md`).
4. Do not change the wording of the prompts. If you must, write down what you changed and why, because the prompts are part of our report.

---

## P01: Explore the module and draft requirements

```
You are a software QA engineer. Use the Playwright MCP browser tools to open
https://with-bugs.practicesoftwaretesting.com/ and confirm the page has loaded
by reporting the page title.

Your scope is ONLY this functional module: {MODULE}.

1. Explore the website and identify every UI element that belongs to {MODULE}
   (for example dropdowns, checkboxes, sliders, buttons, input fields, product
   lists). For each element, report its visible label and what it appears to do.
2. Based ONLY on what you actually observe in the browser, propose 6 to 10
   testable functional requirements for {MODULE}. Number them {REQ_RANGE}.
   Each requirement must be one sentence, describe observable behaviour, and be
   verifiable through the browser.
3. List anything that looks wrong or unclear (typos, unexpected behaviour) as
   "Observations", separately from the requirements. Do not turn bugs into
   requirements.

Rules:
- Do not invent elements or behaviour you did not see. If you are unsure, say so.
- Do not register an account, sign in, perform checkout, or submit any form.
- Output as Markdown with three sections: UI Elements, Requirements, Observations.
```

---

## P02: Generate test cases

```
You are a software QA engineer writing manual test cases for a web shop:
https://with-bugs.practicesoftwaretesting.com/

Module: {MODULE}
Requirements (from our test plan):
{PASTE YOUR REQUIREMENTS HERE}

Write exactly 10 test cases numbered {TC_RANGE}. Cover:
- the normal (positive) behaviour of each requirement,
- at least 3 negative or edge cases (boundaries, empty results, combinations),
- every requirement at least once.

Use this exact table format, one row per test case:
| Test Case ID | Requirement ID | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result |

Rules for each field:
- Test Steps: numbered, concrete browser actions (open URL, click, select,
  type, scroll), detailed enough that someone else can repeat them exactly.
- Test Data: the exact input values (for example the option text selected,
  the price range set). Write "None" if not applicable.
- Expected Result: one observable, checkable outcome (what is visible on the
  page). Never write "works correctly" or "as expected".
- Preconditions: the starting state (page, filters cleared, etc.).

Do not include tests for account registration, sign in, checkout, or anything
destructive. Do not include tests outside {MODULE}.
After the table, list which requirement each test covers as a traceability list.
```

---

## P03: Execute the test cases with Playwright MCP

```
You are executing manual test cases on a real website using the Playwright MCP
browser tools. Website: https://with-bugs.practicesoftwaretesting.com/

Test cases to execute ({TC_RANGE}, module {MODULE}):
{PASTE YOUR FINAL REVIEWED TEST CASES HERE}

Strict rules:
1. Use the Playwright MCP tools for every interaction. Do NOT simulate browser
   interactions, guess page content, or invent observations. If you did not see
   it in a tool result, it did not happen.
2. First open the website and confirm it has loaded (report the page title).
3. Execute the tests sequentially, starting with the first ID, ONE test at a time.
4. Before each test, state: Test Case ID, preconditions, steps, expected result.
5. Establish the preconditions before the steps (for example reload the home
   page so no filter or sort is active from the previous test).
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
   - Screenshot: take a screenshot for EVERY failed test and for passed tests
     where the result is visible. Name it
     {TEST_ID}_{status}_{YYYY-MM-DD}_{NAME}.png (for example
     TC23_fail_2027-01-05_siddhu.png).
8. Do not skip any test. Do not register accounts, sign in, perform checkout,
   or execute destructive operations. Stay inside {MODULE}.
9. If you hit an error or limit, stop and tell me the last completed test ID.

After all tests, produce:
A) Test Execution Log as a table:
| Test ID | Expected Result | Actual Result | Status | MCP Evidence | Screenshot |
B) Summary: total, passed, failed, blocked.
C) Discrepancies that need further investigation.
```

---

## P04: Resume after an interruption / finalise the report

Use this if Claude stopped (error, interaction limit, crash) or to clean up the final log.

```
The previous test execution was interrupted. The last fully completed test was
{LAST_COMPLETED_TC}. Results so far:
{PASTE THE LOG ROWS COMPLETED SO FAR}

Using the Playwright MCP tools, re-open https://with-bugs.practicesoftwaretesting.com/,
confirm the page has loaded, and continue with the next test case,
{NEXT_TC}, following exactly the same rules as before:
one test at a time, real browser interactions only, no invented observations,
screenshots for every failed test, Pass only with evidence, Blocked with a reason.

Remaining test cases:
{PASTE REMAINING TEST CASES}

When finished, output the COMPLETE Test Execution Log for {TC_RANGE}
(previous rows plus new rows) in the same table format, followed by the
summary and discrepancies. Mark clearly in a note which tests were run in the
resumed session.
```

Record every use of P04 in `logs/interruptions_{NAME}.md`: when it stopped, why, and which test it resumed from. The professor asks for this.

---

## Prompt improvement experiment (Task 3C)

We compare a **weak prompt** with our improved **P02** on the same module (Siddhu runs this on Product Filtering and Sorting).

### Weak prompt (version 0)

```
Write test cases for the filtering and sorting on https://with-bugs.practicesoftwaretesting.com/
```

### Improved prompt

P02 above, with the Filtering and Sorting requirements pasted in.

### How we compare them

Run both in a **fresh Claude session** each, save both raw outputs, then score:

| Criterion | Weak prompt | Improved P02 |
|---|---|---|
| Number of test cases produced | | |
| All required fields present (ID, Req ID, Scenario, Preconditions, Steps, Data, Expected) | | |
| Test steps detailed enough to repeat | | |
| Expected results observable (no "works correctly") | | |
| Linked to requirements (traceability) | | |
| Negative / edge cases included | | |
| Invented features that do not exist on the site | | |
| Out of scope tests (login, checkout, other modules) | | |

The conclusion explains **how prompt quality affects testing reliability**: vague prompts give vague, untraceable, sometimes invented tests, which make execution results unreliable.
