Interruption 1 – 2026-12-21, P03 run, during TC21

Claude Code showed "API Error: Connection lost mid-response" and "1 action not run". Claude Code recovered automatically and continued TC21; no resume prompt (P04) was needed. TC21 was completed and verified with a screenshot.



Correction 1 – 2026-12-21, TC27

Claude classified TC27 as "Pass (weak)" because the baseline page had no cards without the ECO badge, so the test could not show whether the filter works. This is not an allowed status and is a Pass without evidence. We ran a corrective prompt with a new baseline (category Screwdriver). The rerun failed: the eco filter did not remove Phillips Screwdriver and Mini Screwdriver, which have no ECO badge. Result: see logs/execution\_log\_siddhu\_TC27\_rerun.md.

