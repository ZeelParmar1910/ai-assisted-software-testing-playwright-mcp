# AI-Assisted Software Testing with Claude and Playwright MCP

Final exam project, Software Quality Assurance WS26 (Prof. Dr. Rand Kouatly).

We test the Practice Software Testing Toolshop using Claude Code connected to a
Playwright MCP server, and compare the results with our earlier manual testing.

- **Website under test:** https://with-bugs.practicesoftwaretesting.com/
- **Modules:** Product Search, Product Details, Product Filtering and Sorting, Shopping Cart
- **Out of scope:** checkout, payment, account registration, penetration testing, load testing, destructive operations

## Team

| Member | Module | Test IDs | Extra ownership |
|---|---|---|---|
| Aashu | Product Search | TC01–TC10 | Software Test Plan, presentation slides |
| Zeel | Product Details | TC11–TC20 | Testing strategy and risk table, execution protocol and evidence standard, AI vs. manual evaluation, demo |
| Siddhu | Product Filtering and Sorting | TC21–TC30 | Prompts P01–P04, prompt improvement experiment, test case evaluation table |
| Niraj | Shopping Cart | TC31–TC40 | Report integration, merged execution log, README, zip upload |

## Installation

Each member does this on their own laptop.

1. Install Node.js 20 or newer, then check it:
   ```
   node --version
   npx --version
   ```
2. Install Claude Code and a supported browser (Chrome or Edge), plus VS Code.
3. Add the Playwright MCP server to Claude Code:
   ```
   claude mcp add playwright npx @playwright/mcp@latest
   ```
4. Check that the server is connected:
   ```
   claude mcp list
   ```
   Inside a Claude Code session, `/mcp` shows the same thing.
5. Record your versions in `setup-evidence/versions.md` and add your screenshots
   to `setup-evidence/`.

## Verifying the connection (Task 1)

Start `claude` in this folder and enter:

> Open the website https://with-bugs.practicesoftwaretesting.com/ using the
> Playwright MCP server. Identify the main navigation elements and describe the
> available product-related functionalities. Use actual browser observations and
> report any navigation errors.

A browser window must open and the session must show Playwright tool calls
(for example `browser_navigate` and `browser_snapshot`). Screenshot both.

## Running the tests

1. Use the prompt templates in `prompts/`, replacing `{MODULE}` and the test ID
   range with your own.
2. P01 → save output to `requirements/raw/`, corrected version to `requirements/final/`.
3. P02 → save output to `test-cases/raw/`, reviewed version to `test-cases/final/`.
4. P03 → execute one test case at a time. Follow `docs/execution-protocol.md`.
5. P04 → bug reports for every failed test.
6. Fill in your rows in `logs/test-execution-log.md`.

Always commit Claude's raw output **before** editing it. Tasks 2–4 are graded on
the difference between the AI output and our reviewed version.

## Repository layout

```
docs/            conventions, execution protocol
prompts/         P01–P04 master templates and the refinement experiment
requirements/    raw (AI output) and final (reviewed)
test-cases/      raw (AI output) and final (reviewed)
evidence/        per module: screenshots, transcripts, manual verification
logs/            test execution log
setup-evidence/  Task 1 versions and connection screenshots
report/          final report
presentation/    slides
```

## Working together

- Pull before you start, commit small, push often.
- Only edit files in your own module folders, plus the shared files you own.
- Naming rules are in `docs/conventions.md`.
