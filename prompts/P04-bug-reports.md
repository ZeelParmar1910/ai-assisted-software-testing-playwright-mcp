# P04 – Analyze failures and generate bug reports

**Role:** You are an AI-assisted Software QA Engineer analyzing defects.

**Task:** For each failed test below, re-open the page with Playwright MCP,
reproduce the failure once, and write a bug report.

**Scope:** Only the failed tests listed, in the {MODULE} module.

**Constraints:**
- Report only what you can reproduce in the browser. If it does not reproduce,
  say so instead of writing a report.
- Separate expected and actual results clearly.
- State facts first; mark any guess about the cause as "Possible cause".
- No checkout, payment, registration, or destructive actions.

**Expected output:** Per bug: Bug ID, Linked Test Case ID, Title, Module, Severity,
Priority, Steps to Reproduce, Expected Result, Actual Result, Evidence (screenshot,
tool calls), Possible cause.

**Failed tests:**
{PASTE FAILED ROWS FROM THE EXECUTION LOG}
