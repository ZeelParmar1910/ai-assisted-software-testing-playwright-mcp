# AI-Assisted Testing Compared with Manual Testing

**Owner:** Zeel · **Status:** draft, 2026-12-23. Written by Claude from the project files; Zeel still has to review it.
**Covered so far:** Product Details and Filtering and Sorting. Search and Shopping Cart follow when their AI runs are finished.

## 1. What is compared

| | Manual homework | AI-assisted project |
|---|---|---|
| Date | 21 November 2026 | 21, 23 and 26 December 2026 |
| Tester | One student, without AI tools | Claude with Playwright MCP, checked by students |
| Website | Toolshop v5.0 "with bugs" | The same |
| Browser | Chrome 158 | Playwright browser window |
| Product Details | 4 tests: 2 passed, 2 failed | 10 tests: 6 passed, 4 failed |
| Filtering and Sorting | 5 tests: 1 passed, 4 failed | 10 tests: 1 passed, 9 failed |

The pass rates should not be compared directly, because the two test suites contain different tests.

## 2. Defects in Product Details

| Defect | Manual | AI-assisted |
|---|---|---|
| "+" button does nothing | Found (TC07) | Found (TC13) |
| "−" button does nothing | Not tested | **Found (TC14)** |
| "Add to favourites" covers "Add to cart" | Found (TC09) | Found (TC20) |
| "Reltded products" | Found (TC09) | Found (TC20) |
| Error message although the product is added | Seen once, not reproducible (AN-01) | **Found (TC16), seen in 9 of 9 attempts** |
| Quantity carried over to the next product | **Found (BUG-14)** | Missed; confirmed only after reading the homework |

Neither method found everything. Together they found six problems.

### Why the AI run missed the carried-over quantity

Every AI test started in a new browser session. This keeps tests independent, but it also hides defects that appear only when a customer moves from one product to another. The manual tester noticed it by chance while running another test and then investigated it.

**Lesson:** a suite needs independent tests and at least one longer test that follows a real customer journey.

### Why the results differ for the error message

The manual add-to-cart test passed because the message could not be reproduced. One month later it appeared every time. We do not know whether the website changed or whether the message was overlooked, as it disappears after a few seconds.

**Lesson:** a result is valid only for its date, so dates and screenshots matter.

## 3. Defects in Filtering and Sorting

| Defect | Manual | AI-assisted |
|---|---|---|
| Name sorting reversed, both directions | Found (TC12, TC13) | Found (TC21, TC22) |
| Price Low–High reversed | Found (TC11) | Found (TC23) |
| Price High–Low reversed | Not tested | **Found (TC24)** |
| CO₂ rating sorting reversed | Not tested | **Found (TC25)** |
| Price slider does not filter | Found (TC14) | Found (TC28, TC30) |
| Eco-friendly filter does nothing | Not tested | **Found (TC27, after correction)** |

Both methods agree that the category filter works. They agree in every case that both of them tested.

## 4. Time

| | Tests | Time | Per test |
|---|---|---|---|
| Manual, all modules | 25 | 103 min | about 4 min |
| Manual, Product Details | 4 | 16 min | 4 min |
| AI, Product Details, run 1 | 10 | about 4 min | under 30 s |
| AI, Product Details, run 2 | 10 | 4 min 32 s | under 30 s |
| AI, Filtering and Sorting | 10 | about 9 min | under 1 min |

These numbers cover execution only. The manual times come from the test log and include writing down results. The AI times leave out setup, writing prompts, reviewing test cases, checking evidence and repeating TC27. The total saving is therefore smaller than the table suggests, and we did not measure it.

## 5. Quality

| Criterion | Manual | AI-assisted |
|---|---|---|
| Speed of execution | Slow | Fast |
| Repeating the same steps | Tiring, small differences possible | Easy and consistent |
| Coverage in the same time | Lower | Higher |
| Noticing unexpected behaviour | Strong: BUG-14 was found this way | Mostly limited to the planned checks |
| Judging the result | Human understands the context | Can be wrong and still sound certain |
| Evidence | Screenshots | Screenshots and recorded tool calls |
| Effort before the start | Low | High: installation, prompts, review |

## 6. Where the AI was not reliable

| Example | What happened | What we did |
|---|---|---|
| TC27 | Claude reported "Pass (weak)" although the data could not prove anything | Tester rejected it; the corrected test failed |
| Vague prompt | Claude used the website's API for some verdicts instead of the page | Rule added: judge only what the page shows |
| Vague prompt | Claude's summary said 46 test cases; the file had 51 | Counted by hand |
| First prompt experiment | Claude read project files and was influenced by them | Repeated in an empty folder |
| BUG-14 | The test design hid a real defect | Compared with the manual results; bug report added |

The AI usually read the page correctly. Its main weaknesses were **test design and judgement**.

## 7. Limits of this comparison

- The runs were about a month apart, and the site may have changed.
- The test suites are not identical.
- Claude explored Product Details, wrote the tests and ran them in one conversation. It had also seen the Filtering and Sorting results. A second run in a fresh Claude Code session gave the same 10 results.
- The Filtering and Sorting tests were run once, except TC27.
- The website contains planted bugs. Results on a normal website may differ.

## 8. Conclusion

AI-assisted testing was faster and covered more functions. Manual testing found a defect that the AI missed, and human review corrected a wrong AI verdict. We recommend a combination: AI for many repeatable checks, and people for reviewing test cases, exploring freely and deciding whether a result is really proven.
