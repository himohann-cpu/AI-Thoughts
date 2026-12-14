# Fix-Bug-AI

A design for an agent workflow that takes a bug report, with its logs,
screenshots and API traces, through reproduction, diagnosis, fix and
verification to a pull request that a human reviews and merges. It is built on
the Claude Agent SDK, and section 9 of the design covers the equivalent Gemini
implementation.

**Full design:** [`BugFixAI.docx`](BugFixAI.docx) · **Status:** design for discussion

## The workflow

```mermaid
flowchart LR
    A[Bug ticket + attachments] --> B[Intake: structured bug brief]
    B --> C[Orchestrator picks agents and skills]
    C --> D[Reproduce in sandbox]
    D --> E[Diagnose root cause]
    E --> F[Generate fix]
    F --> G[Verify: tests, regression test, lint]
    G -->|fails, within retry budget| E
    G -->|passes| H[Open PR with evidence]
    H --> I{Human review}
    I -->|approve| J[Merge]
    I -->|request changes| F
```

1. **Intake.** Every attachment type (logs, screenshots, recordings, HAR files,
   crash dumps, environment details) is turned into one structured bug brief.
   Large logs are filtered before they reach the model, and secrets and PII are
   redacted.
2. **Orchestration.** The orchestrator decides which subagents to run and which
   developer-written skills apply to this bug.
3. **Reproduction, diagnosis, fix.** Each stage returns a confidence score
   against a fixed rubric. Confidence only degrades forward: a fix can never be
   more certain than the diagnosis it rests on.
4. **Verification.** The existing tests run, a regression test is added where
   practical, and failures loop back to diagnosis a bounded number of times
   before a human takes over.
5. **Human review.** A PR carries the change, the root cause, the reproduction
   evidence and the test results. **No path in the design merges code without
   a human.**

## Confidence thresholds, as configuration

Teams tune how cautious the workflow is in one file, without touching prompts:

```yaml
# .claude/bugfix-workflow.yml
reproduction:
  max_attempts: 5
  min_confidence: medium
  below_threshold: escalate_to_reporter   # or: proceed_with_warning
diagnosis:
  min_confidence: medium
  min_independent_signals: 2
  below_threshold: escalate_to_human      # or: proceed_with_warning
fix:
  min_confidence: medium
  max_diff_lines_for_auto_pr: 150
  verification_retry_budget: 3
  below_threshold: draft_only
```

A low-confidence fix always stops as a draft. Shipping an unverified code
change is riskier than shipping an unverified diagnosis.

## Developer-authored skills

Debugging know-how lives in reusable skills (`SKILL.md` files under
`.claude/skills/`), not in the orchestration code. A skill for race
conditions, memory leaks or flaky tests is picked up automatically when its
description matches the bug, and skill authors can tighten the confidence
policy for the bug classes they cover. After a merge, the fix pattern can be
captured as a new skill, so the registry becomes the system's long-term memory.

## What's in the design document

| Section | Topic |
|---|---|
| 3 | Workflow stages, from intake to the optional learning loop |
| 4 | Confidence rubrics, thresholds and calibration before going live |
| 5 | Which tools each agent may use |
| 6 | Writing, sharing and reviewing skills |
| 7 | Safety guardrails |
| 8 | Open questions for implementation |
| 9 | Model choice per agent role, and a Gemini equivalent |

Related: [The Agent Autonomy Ladder](../Agent-Autonomy-Ladder/README.md) covers
when an agent like this should earn more autonomy, and
[failure-agent evals](https://github.com/himohann-cpu/outerloop-pipeline/tree/main/evals)
show how to measure it.
