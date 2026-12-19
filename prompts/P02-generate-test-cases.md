# P02 – Generate structured functional test cases

**Role:** You are an AI-assisted Software QA Engineer designing test cases.

**Task:** Using the reviewed requirements below, generate functional test cases
for the {MODULE} module.

**Scope:** Only the {MODULE} module and only the requirements provided.

**Constraints:**
- Use IDs {ID_RANGE}.
- Include positive and negative cases, and apply Boundary Value Analysis and
  Equivalence Partitioning where inputs allow it. Name the technique per test.
- Steps must be concrete browser actions; expected results must be observable on the page.
- No checkout, payment, registration, or destructive actions.

**Expected output:** One table row per test case with: Test Case ID, Requirement ID,
Test Scenario, Technique, Preconditions, Test Steps, Test Data, Expected Result.

**Requirements:**
{PASTE REVIEWED REQUIREMENTS}
