# Problem B - The Verifier

This workspace contains the completed verification submission for Problem B, **The Verifier**.

## Task

Each claim is a geopolitical statement judged against the official primary document available as of the claim's \`as_of\` date.

Allowed verdicts:

- \`supported\` - the official primary document states the claim.
- \`contradicted\` - the official primary document conflicts with the claim.
- \`unverifiable\` - no public primary document settles the claim.

Supported and contradicted judgments use official documents such as treaty records, depositary notifications, WTO records, NATO records, and UN documents. Secondary reporting was used only to locate primary material.

## Submission files

- [claims.json](claims.json) - the 30 claims to verify.
- [answers.json](answers.json) - verdict, confidence, primary-source record, and one-line reasoning for each claim.
- [claims_check.json](claims_check.json) - expected correct count, expected Brier score, and calibration method.
- [output/pdf/problem_b_scores_c01-c30.pdf](output/pdf/problem_b_scores_c01-c30.pdf) - formatted report containing all 30 results and validation notes.

## Results

- Claims evaluated: 30
- Supported: 13
- Contradicted: 11
- Unverifiable: 6
- Expected correct: 26.5
- Expected Brier score: 0.1975833333

Confidence distribution:

- 16 claims at 0.95
- 12 claims at 0.85
- 2 claims at 0.55

The highest-risk entries are the unverifiable claims involving private, confidential, internal, or incompletely documented facts.

## Scoring

For a selected verdict with confidence \`c\`, the submission assigns:

- \`c\` to the selected verdict
- \`(1-c)/2\` to each alternative verdict

The Brier score is averaged across all 30 claims. Lower is better. The expected score in \`claims_check.json\` assumes the confidence values are calibrated self-estimates.

## Validation

The final files were checked for:

- Valid JSON syntax
- Exactly 30 unique claim IDs, \`c-01\` through \`c-30\`
- Allowed verdict words only
- Confidence values between \`0.34\` and \`1.0\`
- Matching expected-correct and expected-Brier calculations

