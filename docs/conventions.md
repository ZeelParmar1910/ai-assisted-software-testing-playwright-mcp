# Conventions

## IDs

| Module | Code | Requirement IDs | Test case IDs |
|---|---|---|---|
| Product Search | PS | REQ01–REQ05 | TC01–TC10 |
| Product Details | PD | REQ06–REQ10 | TC11–TC20 |
| Product Filtering and Sorting | FS | REQ11–REQ15 | TC21–TC30 |
| Shopping Cart | SC | REQ16–REQ20 | TC31–TC40 |

Each member contributes at least 2 requirements. Unused IDs stay unused; do not
renumber after execution has started.

## File names

| What | Pattern | Example |
|---|---|---|
| Screenshot | `TCnn_<pass|fail|blocked>_<YYYY-MM-DD>_<name>.png` | `TC14_fail_2027-01-05_zeel.png` |
| Extra screenshot for the same test | add `_2`, `_3` | `TC14_fail_2027-01-05_zeel_2.png` |
| Session transcript | `TCnn-TCmm_<YYYY-MM-DD>_<name>.md` | `TC11-TC20_2027-01-05_zeel.md` |
| Manual verification | `TCnn_manual_<YYYY-MM-DD>_<name>.png` | `TC31_manual_2027-01-06_aashu.png` |
| Raw AI output | `<module-code>_<prompt>_raw.md` | `PD_P02_raw.md` |
| Reviewed version | `<module-code>_<prompt>_final.md` | `PD_P02_final.md` |

## Status values

- **Pass** – actual result matches the expected result, with evidence.
- **Fail** – actual result differs from the expected result, with a screenshot.
- **Blocked** – the test could not be executed; the reason is written down.

Never mark a test Pass without evidence.

## Commits

`<module-code>: <what changed>`, for example `SC: add raw P02 test cases`.
