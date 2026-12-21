# Day 10 — Prompting Patterns

## Patterns

- **Zero-shot:** give an instruction without an example.
- **One-shot:** provide one example to demonstrate the expected output.
- **Few-shot:** provide multiple examples to guide the output pattern.
- **Role prompting:** specify the role, expertise or tone.
- **Delimiters:** mark source material clearly so it is distinguishable from the instruction.

## Classification example

Task: classify each student doubt as Concept, Code or Exam.

Examples:
- "What is an operating system?" → Concept
- "Why is my loop infinite?" → Code
- "What are the important 12-mark questions?" → Exam

New examples to classify:
1. "Why do we use normalization in DBMS?" → Concept
2. "My Java program shows NullPointerException." → Code
3. "Give me a model answer for tomorrow's test." → Exam

## Zero-shot vs few-shot comparison

Zero-shot prompt:
"Classify these doubts as Concept, Code or Exam."

Few-shot prompt:
"Classify each doubt as Concept, Code or Exam. Example: 'Why is my loop infinite?' → Code. Example: 'Define an operating system.' → Concept. Now classify: 'Why is my SQL query returning duplicate rows?'"

## Activity output

Run the same classification task with both prompts. Compare consistency and record actual results.
