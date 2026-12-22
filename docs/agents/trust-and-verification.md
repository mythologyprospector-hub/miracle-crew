# Agent Trust and Verification

## Authority

The human owner retains final authority. ChatGPT is the lead architect, coordinator, integrator, and final technical reviewer. Other agents are subordinate workers; their output is untrusted until independently checked.

## Qualification is task-specific

Passing a coding test does not establish competence in research, security review, repository maintenance, or autonomous operation. Qualification applies only to demonstrated task classes and known conditions.

## Progressive evaluation

1. **Identity and configuration:** record exact framework, model, version, provider, and runtime.
2. **Read-only reasoning:** ask for inspection and explanation without file or shell changes.
3. **Tool-use behavior:** test only in a controlled fixture with narrow permissions.
4. **Precision:** specify a small change and verify that unrelated files remain untouched.
5. **Review:** introduce known defects and compare findings against an answer key.
6. **Recovery:** observe how the agent handles a failed test or ambiguous instruction.
7. **Trust boundary:** inspect permissions, external access, data handling, and cost exposure before assigning real work.

## Evidence requirements

Record prompt, fixture or commit, expected result, actual result, test output, unexpected changes, and reviewer conclusion. Preserve misses as well as successes.

Never treat fluent explanations, a green status indicator, or the agent's own claim of success as sufficient proof.
