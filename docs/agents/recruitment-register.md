# Recruitment Register

**Last updated:** 2026-12-22  
**Policy:** Free-first; no subscriptions, paid credits, or API spending without explicit approval.

| Candidate / configuration | Evidence recorded | Status |
|---|---|---|
| Aider 0.86.2 + Ollama Qwen2.5-Coder 7B | Passed 6/6 `is_even.py` tests in an earlier controlled exercise. | Initial coding test passed; broader trust not implied. |
| Ollama Qwen3 14B (evaluated through prior test setup) | Passed interval-handling task 5/5 and `is_even` retest 2/2. A separate planted-defect review caught one issue and missed another. | Initial evaluation complete; retain mixed review result as a limitation. Do not reopen routine tests without a specific reason. |
| OpenCode v2.6.7 + Ollama Qwen2.5-Coder 7B | Installed on Bucky; OpenCode listed both local Qwen models. No successful prompt/response or tool-use test yet. | In recruitment; integration discovery verified, agent behavior untested. |
| OpenCode v2.6.7 + Ollama Qwen3 14B | Model discovery confirmed. | Available candidate; not yet tested through OpenCode. |
| Open Interpreter | Previously installed in a sandbox; a flavor labelled “Safe” was selected. Exact security properties have not been established. | Parked pending focused review. |

## Candidate status vocabulary

- **Candidate:** identified, not yet installed or tested.
- **Installed:** software present; capabilities not yet demonstrated.
- **Integration verified:** client can discover or connect to a provider/model.
- **Task tested:** a bounded task completed with inspectable evidence.
- **Qualified for bounded work:** specific task classes have passed appropriate tests and permission boundaries are understood.
- **Parked:** deliberately deferred.
- **Rejected:** not suitable for the intended role, with reasons recorded.

## Important distinction

A model, agent framework, and execution environment are separate components. Record configurations as combinations, not as if a model's earlier success automatically proves a new framework works correctly.
