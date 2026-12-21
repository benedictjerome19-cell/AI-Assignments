# Day 11 — Reasoning and Refinement

## Three techniques

- **Step-by-step working:** request numbered steps that can be checked.
- **Prompt chaining:** split a large task into smaller prompts, such as outline → draft → review.
- **Iteration:** change one part of a prompt, test again and keep the better result.

## Three-prompt chain for a study plan

**Prompt 1 — Outline**
"Create a seven-day revision outline for [subject]. Divide the syllabus into manageable topics. Ask me for missing information before finalizing."

**Prompt 2 — Draft**
"Turn the approved outline into a daily timetable. Include study sessions, short breaks, practice questions and revision."

**Prompt 3 — Review**
"Review this timetable for unrealistic workload, missing topics and insufficient revision. Suggest specific improvements without changing the exam date."

## Version notes template

| Version | Change made | Result | Keep or reject? |
|---|---|---|---|
| V1 | Initial prompt |  |  |
| V2 | Added subject and syllabus |  |  |
| V3 | Added daily time limit |  |  |

Use actual results from your own prompt tests.
