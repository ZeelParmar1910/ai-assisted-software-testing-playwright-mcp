# Execution protocol (Task 5)

Owner: Zeel. Everyone follows this for their own module.

## Before a session

1. `git pull`.
2. Confirm the Playwright MCP server is connected (`/mcp`).
3. Note the date, browser, and your Node / Claude Code / Playwright MCP versions.

## During a session

1. Run P03 from `prompts/`, one test case at a time, in ID order.
2. Before each test, Claude states the test ID, preconditions, steps and expected result.
3. Watch the browser. Check that Claude:
   - really calls Playwright MCP tools,
   - follows the documented steps,
   - reports what the page shows, not what it expects,
   - does not skip a test.
4. After each test: actual result, status, screenshot (always for a fail).
5. If Claude stops (error, limit), write it down and resume with:
   > Resume execution from TCnn. Do not repeat completed tests. Follow the same rules as before.

## After a session

1. Save the full transcript to `evidence/<module>/transcripts/`.
2. Save screenshots to `evidence/<module>/screenshots/` using the naming rules.
3. Fill in your rows in `logs/test-execution-log.md`.
4. Record any interruption and the corrective prompt in the "Execution difficulties" table of the log.
5. Commit and push.

## Manual verification

Each member reproduces one test case from **another** member's module in a normal
browser. At least one of the four must be a failed or blocked test. Record whether
the manual result confirms or contradicts Claude's result.

| Verifier | Verifies a test from |
|---|---|
| Aashu | Shopping Cart |
| Zeel | Product Search |
| Siddhu | Product Details |
| Niraj | Product Filtering and Sorting |
