# Prompt improvement experiment (Task 3C)

**Module:** Product Filtering and Sorting (FS) · **Owner:** Siddhu · **Date:** 2026-12-21

## Aim

To measure how the quality of a prompt affects the quality and reliability of AI-generated test cases.

## Method

- Same module (Product Filtering and Sorting), same website, same Claude Code version, Playwright MCP connected in both runs.
- **Version 0 (weak):** the original prompt below.
- **Version 1 (improved):** P02 with requirements REQ21–REQ30, the required 7-column format, scope limits and rules for expected results.
- Both prompts were run in a **fresh session in an empty folder** (`sqa-clean`), so Claude could not read any project files. Outputs were saved unedited.

## Original prompt

```
Write test cases for the filtering and sorting on https://with-bugs.practicesoftwaretesting.com/
```

## Initial Claude response

Saved unedited:

- `test-cases/raw/FS_P02-weak_raw.md`: Claude's chat response
- `test-cases/raw/FS_P02-weak_raw_testcases-file.md`: the separate file of 51 test cases that Claude created on its own

See the comparison table below (column "Version 0").

## Improved prompt

P02 as used, with `{MODULE}` = Product Filtering and Sorting, `{TC_RANGE}` = TC21–TC30 and the requirements REQ21–REQ30 (`requirements/final/FS_P01_final.md`) pasted in:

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

## Revised Claude response

Saved unedited: `test-cases/raw/FS_P02_raw.md`. The reviewed version is `test-cases/final/FS_P02_final.md`, and the review is in `test-cases/final/FS_test_case_evaluation.md`.

## Comparison

| Criterion | Version 0 (weak) | Version 1 (P02) |
|---|---|---|
| Number of test cases | 51 (in a separate file the AI created) | 10, exactly as requested |
| Required 7 fields present | ✗ Only ID, title, steps, expected, status. No requirement ID, preconditions or test data | ✓ All 7 |
| Test ID scheme | Own scheme (TC-SRT-01, TC-CAT-01 …), not the team's TC21–TC30 | ✓ TC21–TC30 |
| Steps repeatable by another person | ✗ Mostly one line ("Choose Name (A - Z)"), no start URL or starting state | ✓ Numbered steps, common precondition, exact values |
| Expected results observable | Mostly ✓ (often with concrete product names), some vague ("ideally", "in a documented way") | ✓ |
| Traceability to requirements | ✗ None | ✓ Full traceability list |
| Negative and edge cases | ✓ Many | ✓ 4 |
| Out of scope content | ✗ 9 Search test cases (another team member's module) | ✓ None |
| Stayed a design task | ✗ Also executed about half the tests unasked and recorded PASS/FAIL | ✓ Only designed tests |
| Verdicts based on the UI | ✗ Several verdicts ("PASS (API)", "FAIL (API)") were based on the site's API, not on the browser | n/a (no verdicts) |
| Accuracy of the AI's own summary | ✗ Summary claimed 46 test cases and 21 not run; the file contains 51 test cases and 16 marked NOT RUN | ✓ Summary matched the table |

## Extra finding: context leakage (first run, discarded)

In the first attempt both prompts were run inside the project folder. Before answering the weak prompt, Claude read the project files, including our work package containing P02 and example test cases, and said so itself. Its output was therefore shaped by the improved prompt and was not a fair baseline. We discarded the run (kept as `test-cases/raw/FS_P02-weak_raw_run1_CONTAMINATED.md` and `test-cases/raw/FS_P02_raw_run1_CONTAMINATED.md`) and repeated both runs in an empty folder. **Lesson:** an AI agent uses everything it can reach in its working environment, not only the prompt. A controlled experiment needs a controlled environment.

## Why the improved prompt is more effective

The weak prompt did **not** produce less work. It produced more test cases than the improved prompt and even found real defects. The difference was **control**. With the weak prompt, the AI decided the scope, the format and the task by itself: it used its own ID scheme, left out requirement IDs, preconditions and test data, added tests for another module, switched from designing tests to executing them, and based several verdicts on the website's API instead of the browser interface. Its own summary also misreported how many tests it wrote and how many it had not run.

For a QA process this output is unreliable, even though much of its content is good. It cannot be merged with the other modules, it cannot be traced to requirements, its steps are too short for another tester to repeat, and some of its results would break the project rule that tests must be executed through the real website. Every one of these problems would need manual rework.

The improved prompt removed these sources of uncertainty: it fixed the scope, the number of cases, the format and the evidence rules. The output was smaller but predictable, traceable and directly usable; the review (`test-cases/final/FS_test_case_evaluation.md`) needed only small corrections (mostly matching on-screen labels).

**Conclusion:** prompt quality affects reliability less through the *amount* of output and more through its *predictability and verifiability*. A vague prompt lets the AI make the decisions a test plan should make. A precise prompt keeps those decisions with the testers. Even with a good prompt, AI output still needs human review: the AI's own summaries can be wrong, as this experiment showed.
