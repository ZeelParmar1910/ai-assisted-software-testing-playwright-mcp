# AI-Assisted Testing Strategy (Task 3A)

**Owner:** Zeel · **Status:** draft for team review, 2026-12-23

## 1. Approach

Claude proposes, the Playwright MCP server acts, and the tester decides.

| Phase | Claude | Playwright MCP | Tester |
|---|---|---|---|
| Requirements (P01) | Drafts requirements | Opens and explores the real page | Corrects unsupported assumptions |
| Test design (P02) | Drafts test cases | Not needed | Reviews, corrects and approves them |
| Execution (P03) | Follows the approved steps | Clicks, types, reads the page, takes screenshots | Watches the run and checks each verdict |
| Bug reports (P04) | Describes failures | Reproduces them | Confirms them and groups shared causes |
| Verification | None | None | Repeats selected tests by hand |

## 2. Test types and techniques

| Technique | How we use it | Example |
|---|---|---|
| Functional testing | Every requirement has at least one test | Open a product and compare name and price with its card |
| Positive testing | Valid input gives the expected result | Add quantity 3 to the cart |
| Negative testing | Invalid input is handled safely | Order quantity 0, or an out-of-stock product |
| Equivalence Partitioning | One value stands for each group of similar inputs | Quantity: below 1 (invalid), 1 or more (valid), not a number (invalid) |
| Boundary Value Analysis | Values at and next to a limit | Quantity 0, 1 and 2; price range 10 to 20 |
| Decision Table Testing | Combinations of conditions | See section 3 |
| Regression testing | Failed tests and their neighbours are repeated after a change | See section 5 |

The upper limit for quantity is not stated on the page. We therefore do not claim an upper boundary; a large value is an exploratory test.

## 3. Decision table: "Add to cart"

| | Rule 1 | Rule 2 | Rule 3 |
|---|---|---|---|
| Product in stock? | Yes | Yes | No |
| Quantity 1 or more? | Yes | No | Not relevant |
| **Selected quantity is added** | ✓ | | |
| **Invalid quantity is not added** | | ✓ | |
| **Button is disabled** | | | ✓ |

Each rule needs at least one test case.

## 4. Risk assessment

Likelihood (L) and impact (I) run from 1 (low) to 5 (high). Score = L × I. High: 15 or more. Medium: 8 to 14. Low: below 8. The ratings are the team's judgement.

| ID | Risk | L | I | Score | Level | Mitigation |
|---|---|---|---|---|---|---|
| R1 | The cart receives a wrong quantity or shows a wrong result | 4 | 5 | 20 | High | Test first; check both the message and the cart badge |
| R2 | Sorting or filtering shows wrong products | 5 | 4 | 20 | High | Compare every visible name or price, not only the first |
| R3 | Claude marks a test as passed without real proof | 3 | 5 | 15 | High | Check evidence for each verdict; repeat tests with weak baselines |
| R4 | Claude reports something it did not observe | 2 | 5 | 10 | Medium | Keep tool calls and screenshots; verify four tests by hand |
| R5 | Product details do not match the product that was clicked | 2 | 4 | 8 | Medium | Compare the card with the details page |
| R6 | The site changes or is unavailable during testing | 2 | 4 | 8 | Medium | Finish early; record dates; mark tests Blocked with a reason |
| R7 | A session stops because of a usage limit or lost connection | 3 | 3 | 9 | Medium | Run one test at a time; resume from the last finished test |
| R8 | A page is judged before it has finished loading | 3 | 3 | 9 | Medium | Wait for the page; repeat a failed check before recording it |

**Why R2 and R3 are rated high:** in the Filtering and Sorting run, all six sort options worked in reverse. In the same run, Claude first called TC27 "Pass (weak)" although the data could not show whether the filter worked. The tester rejected this, and the repeated test failed.

**Order of testing:** in each module, high-risk functions get test cases first. Execution still follows the ID order, as the assignment requires.

## 5. Regression testing

We cannot fix the demo site, so there is no corrected version to test. If the site or a test case changes, we repeat:

1. the affected test,
2. all tests that failed for the same reason,
3. one passed test from the same module.

Old results are kept and marked as superseded.

## 6. AI-assisted design and real browser execution

| | AI-assisted test design | Browser-based execution |
|---|---|---|
| Question | What should we test? | What does the site really do? |
| Input | Requirements and a prompt | Approved test cases |
| Output | Test cases | Observed results |
| Evidence | None: it is a proposal | Tool calls, page content, screenshots |
| Typical error | Invented feature, vague expected result | Wrong verdict, page not loaded yet |
| Control | Human review | Evidence check and manual verification |

A well-written test case proves nothing about the website. Only an executed test with evidence does.

## 7. Limits of this strategy

- Claude helps to write the tests and also runs them, so a misunderstanding can appear in both. Human review and manual verification reduce this risk.
- Only four test cases are repeated by hand.
- Expected results come from observation and common sense, because the site gives no official specification.
