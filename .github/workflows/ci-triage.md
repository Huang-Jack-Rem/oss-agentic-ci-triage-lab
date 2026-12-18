---
on:
  workflow_run:
    workflows: ["CI"]
    types: [completed]
    branches: ["main"]
engine: gemini
permissions:
  contents: read
  actions: read
safe-outputs:
  threat-detection: false
  create-issue:
    title-prefix: "[ci-triage] "
    labels: ["ci-failure", "triage"]
  add-comment:
    max: 1
---

# CI Failure Triage Agent

When the latest `CI` workflow run fails (`conclusion == "failure"`):
1. Inspect the failed run logs and identify the failing step, error type, and file/line if present.
2. Classify the failure into one of: `import-path`, `test-assertion`, `dependency`, `syntax-lint`, or `environment`.
3. Create a clear GitHub Issue (or add a comment on an existing open issue for the same commit/cause) with a concise root-cause summary, reproduction command, and suggested fix.