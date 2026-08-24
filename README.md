# TIO Technical Assessment Problem Bank

Public problem bank for TIO testing.

- `problems.json` is the problem index used for dropdowns and candidate-skill matching.
- `problems/` contains one candidate-facing DOCX per problem.
- All problems are beginner-level.
- P0 requirements are the basic expected functionality; P1/P2 are not intended to turn the assessment into a production-level challenge.

TIO flow:
1. Read `problems.json`.
2. Match candidate skills and recommend two problems.
3. HR may replace either problem.
4. On Send Assessment, fetch only the selected DOCX files.
5. Attach those DOCX files to the candidate email.
