# FS: Test case evaluation (TC21–TC30)

**Module:** Product Filtering and Sorting (FS) · **Owner:** Siddhu · **Date:** 2026-12-21

## Test case evaluation table (rows TC21–TC30)

Comparison of the original AI output (`test-cases/raw/FS_P02_raw.md`) with the final suite in `test-cases/final/FS_P02_final.md`. ✓ = criterion met in the AI original, ✗ = not met.

| TC ID | Module | Correct | Complete | Clear steps | Observable result | Traceable | No duplicate | Problem found in AI original | Change made in final version | Reviewer |
|---|---|---|---|---|---|---|---|---|---|---|
| TC21 | Filtering/Sorting | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ | Step said "sort heading"; the visible label is "Sorth". | Named the exact visible heading "Sorth" and limited the check to page 1. | Siddhu |
| TC22 | Filtering/Sorting | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ | Dropdown location not named. | Added "dropdown under Sorth"; limited to page 1. | Siddhu |
| TC23 | Filtering/Sorting | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ | Dropdown location not named. | Same as TC22. | Siddhu |
| TC24 | Filtering/Sorting | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ | Dropdown location not named. | Same as TC22. | Siddhu |
| TC25 | Filtering/Sorting | ✓ | ✓ | ✓ | ✗ | ✓ | ✓ | Expected result ("never get better from one card to the next") was ambiguous. | Rewrote as alphabetical letter order A→E, then E→A. | Siddhu |
| TC26 | Filtering/Sorting | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | None. | Accepted unchanged. | Siddhu |
| TC27 | Filtering/Sorting | ✗ | ✓ | ✓ | ✓ | ✓ | ✓ | Could pass falsely: if every card already shows an ECO badge, a filter that does nothing still "passes". | Added a baseline step and an expected result that products without the badge disappear. | Siddhu |
| TC28 | Filtering/Sorting | ✗ | ✓ | ✗ | ✓ | ✓ | ✓ | Set the slider with arrow keys only; exploration (P01, O10) suggested the filter might only trigger on a mouse drag, so the test could fail for the wrong reason. | Drag the handle first, then fine-tune with arrow keys. | Siddhu |
| TC29 | Filtering/Sorting | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | Baseline count was ambiguous (all products vs. page 1). | Specified "cards on page 1" for both counts. | Siddhu |
| TC30 | Filtering/Sorting | ✗ | ✓ | ✗ | ✓ | ✓ | ✓ | Precondition relied on a price the AI read from the site's API, not from the UI; slider set with arrow keys only. | Precondition now cites the UI observation from P01; slider set by drag + arrow keys. | Siddhu |

**Summary (TC21–TC30):** accepted unchanged 1 (TC26); modified 9; replaced 0. Most common problems: labels not matching the screen (4), slider interaction (2), possible false pass / ambiguous expected result (2).
