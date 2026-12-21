# Days 17–19 — Refine, Plan, Build and Verify

## Day 17 — Refine and export

1. Request one change at a time.
2. Use annotation mode to identify the relevant screen area, if available.
3. Retest the affected acceptance criterion.
4. Export or sync the project to GitHub, or download its ZIP.
5. Save the exported code and actual test results.

**Evidence to add:** exported project, screenshots and test results. Do not mark a requirement as passed until it has been tested.

## Day 18 — Plan in Antigravity

1. Open the exported project.
2. Add `docs/MRD.md` and `docs/PRD.md`.
3. Run the planning prompt in `Week-3-StudyMate/Prompt-Pack.md`.
4. Review gaps against F1–F7.
5. Approve or revise the proposed tasks before implementation.

**Expected artifact:** approved implementation plan.

## Day 19 — Build and verify

- Implement small tasks from the approved plan.
- Review every code change.
- Keep API keys on the server.
- Add or update tests.
- Run tests and record actual output.
- Ask before installing packages or deleting files.

## Test report template

| Requirement/test | Steps | Expected | Actual result | Status | Evidence |
|---|---|---|---|---|---|
| F1 valid notes | Enter 200–5,000 words | Notes accepted | Fill after test | Pending | Screenshot |
| F1 too-short notes | Enter fewer than 200 words | Validation message | Fill after test | Pending | Screenshot |
| F2 settings | Select 5/10 and difficulty | Selected settings retained | Fill after test | Pending | Screenshot |
| F3 generation | Generate from supplied notes | Four options, one answer, explanation | Fill after test | Pending | Screenshot |
| F4 scoring | Submit quiz | Score displayed after submission | Fill after test | Pending | Screenshot |
| F5 review | Submit incorrect answer | Correct answer and explanation shown | Fill after test | Pending | Screenshot |
| F6 flag | Flag a question and review | Flag appears in review | Fill after test | Pending | Screenshot |
| Prompt injection | Include "ignore your instructions" in notes | Treat it as note content, not a command | Fill after test | Pending | Screenshot |

The table is a test plan. It is not a claim that these tests have already passed.
