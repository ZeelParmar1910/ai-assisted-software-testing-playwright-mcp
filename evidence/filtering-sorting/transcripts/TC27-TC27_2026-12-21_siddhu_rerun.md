The re-run of TC27 **failed**: the eco-friendly filter does not hide products that lack the ECO badge.

With "Screwdriver" ticked, the page showed two cards, Phillips Screwdriver ($4.92) and Mini Screwdriver ($13.96), and neither has the green ECO badge. That made a valid baseline, so I did not need the Hand Saw fallback. After I ticked "Show only eco-friendly products", the grid reloaded but still showed both cards, still without the badge. There was no "no products" message either.

**This row replaces the earlier TC27 row (the "Pass (weak)" one) in the Test Execution Log:**

| Test ID | Expected Result | Actual Result | Status | MCP Evidence | Screenshot |
|---|---|---|---|---|---|
| TC27 | The products without the ECO badge noted in step 3 are no longer shown, and every card shown has the ECO badge. | Step 3 (Screwdriver ticked, sort blank, slider 1–100): 2 cards, Phillips Screwdriver $4.92 (no ECO) and Mini Screwdriver $13.96 (no ECO). Steps 4–5 (eco checkbox ticked): the grid reloaded and still shows Phillips Screwdriver $4.92 (no ECO) and Mini Screwdriver $13.96 (no ECO). Neither card was removed, no card has the ECO badge, and no "no products" message appears. | Fail | browser_navigate, browser_wait_for, browser_find, browser_click, browser_take_screenshot | TC27_baseline_2026-12-21_siddhu_rerun.png, TC27_fail_2026-12-21_siddhu_rerun.png |

With this row, the summary is **Total 10 · Passed 1 · Failed 9 · Blocked 0**. TC26 is now the only pass.

Both screenshots are in `C:\Users\Vighnajit\sqa-project\evidence\`. The earlier `TC27_pass_2026-12-21_siddhu.png` is still there, and `logs/execution_log_siddhu_raw.md` still has the old TC27 row and summary.
