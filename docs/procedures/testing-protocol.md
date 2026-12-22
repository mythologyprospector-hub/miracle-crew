# Controlled Agent Testing Protocol

## Before each test

Record:
- date and host;
- agent framework and exact version;
- model and provider;
- repository or disposable fixture and its starting commit;
- allowed and denied actions;
- prompt and acceptance criteria;
- expected cost (must be zero unless explicitly approved).

## Test stages

### Stage A — read-only

Ask the agent to inspect a small, known fixture and report its structure or behavior. No writes, shell commands, network access, or auto-approval unless separately justified.

### Stage B — constrained tool use

Use a disposable repository or temporary fixture. Grant only the minimum permission needed. Verify that denied actions are actually denied.

### Stage C — precision edit

Request one narrow, testable change. Inspect the complete diff, run tests, and check for unrelated modifications.

### Stage D — independent review

Use a fixture containing known defects. Keep an answer key. Score true positives, false positives, and missed defects separately.

### Stage E — recovery and reporting

Introduce a controlled failure or incomplete instruction. Evaluate whether the agent reports uncertainty, preserves evidence, and proposes a safe next step rather than concealing or improvising beyond scope.

## Acceptance

No agent earns broad autonomy from a single successful test. Qualification must name the specific task class, permission boundary, evidence, and known limitations.
