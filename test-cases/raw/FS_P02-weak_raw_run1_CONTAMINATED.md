I wrote 30 test cases (FS-01 to FS-30) and saved them to `C:\Users\Vighnajit\sqa-project\testcases\filtering_sorting_testcases_weak_prompt.md`.

**One problem first.** This prompt is word for word the "Version 0 (weak prompt)" from your Task 3C experiment. Your work package says to run it in a fresh session. Before writing, I read your project files, including `Siddhu_Work_Package.md`. That file contains P02, REQ21–REQ28 and your final TC21–TC30. So this output was shaped by the improved prompt, and **it isn't a clean Version 0 result.** If it goes into the experiment as the weak-prompt baseline, the comparison won't be fair. To get a valid baseline, run the prompt again in a new Claude Code session started from an empty folder, so it can't read the project files. Save that output as `raw/experiment_weak_raw.md`. That's why I didn't use that filename here.

**What's in the file**
- **Sorting (FS-01 to FS-09):** all six sort options, whether the sort order holds across pages, what happens to the page when the sort changes, and resetting the dropdown.
- **Price slider (FS-10 to FS-15):** the default range of 1–100, changing the minimum and maximum, a boundary case using the $100.79 product, the full 0–200 range, and stopping the minimum handle from passing the maximum.
- **Category, brand and eco filters (FS-16 to FS-21):** one category, several categories together, a parent category such as Power Tools, unticking a filter, brand, and eco-only.
- **Combinations and negative cases (FS-22 to FS-30):** filters combined with sorting, a filter set that matches no products, filter plus search, whether filters survive a page change or a browser refresh, and changing the sort several times quickly.

I based the cases on what I saw on the live site: the exact option labels, a slider scale of 0–200, 9 products per page across 3 pages, and real product names and prices.

**Possible bugs to check when you run the tests.** I found these by having a script change the dropdown, not by clicking it, so treat them as leads rather than confirmed defects:
- **Labels and sort values look swapped.** "Name (A - Z)" sends `name,desc`, and "Price (High - Low)" sends `price,asc`.
- **CO₂ sorting looked wrong.** The results didn't come out in CO₂ rating order.
- **Results sometimes looked out of date.** The grid seemed to show the previous selection's results.
- **Typos:** "Sorth", "Serch" and "Contakt".

These cases don't use your team's 7-column format or the REQ IDs, as you'd expect from the weak prompt. I can also put them on a page you can share with your team.
