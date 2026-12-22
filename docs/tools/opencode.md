# OpenCode

**Status:** Partially verified  
**Environment:** Bucky, Debian 13.8, Node.js v24.16.0 via nvm  
**Verification date:** 2026-12-22  
**Installed version:** OpenCode v2.6.7

## Purpose

OpenCode is a separate coding-agent interface. In this crew it is being evaluated as an additional agent framework, not assumed to be trusted or authorized for unrestricted project work.

## Installation observed on Bucky

Installed globally through npm:

```bash
npm install -g @opencode/cli
```

Observed executable:

`/home/jimmydev/.nvm/versions/node/v24.16.0/bin/opencode`

Observed version:

`opencode v2.6.7`

The installation completed successfully. This package installation does not itself install a model.

## Verified local model discovery

With the local Ollama service available at its default endpoint, the command:

```bash
opencode models
```

listed:

- `ollama/qwen2.5-coder:7b`
- `ollama/qwen3:14b`

It also listed several OpenCode-hosted model identifiers. Their presence in the model list is not evidence that they are free of charge, authorized, or suitable for use. Do not select hosted models without checking access, terms, and cost.

The local embedding model `nomic-embed-text:latest` did not appear in the coding-model list, consistent with it being an embedding-only model.

## Current model facts observed through Ollama

| Model | Parameters | Quantization | Advertised context | Capabilities |
|---|---:|---|---:|---|
| qwen2.5-coder:7b | 7.6B | Q4_K_M | 32,768 | completion, tools, insert |
| qwen3:14b | 14.8B | Q4_K_M | 40,960 | completion, tools, thinking |

These are model metadata values, not proof of the context actually allocated during a running session.

## Not yet verified

- A successful OpenCode prompt/response through local Ollama.
- Tool invocation by the model through OpenCode.
- File editing, shell execution, and permission behavior.
- Context allocation and memory use during a real session.
- A controlled coding or code-review evaluation.
- Whether the current integration imposes any context recommendations or constraints beyond the model metadata.

## Safety posture during recruitment

Do not use `--auto` for initial tests. Do not grant broad write or shell permissions. Begin with a read-only assignment in the Miracle Crew checkout and inspect the effective permissions before testing tool use. Use a disposable test fixture for later write tests.

## Useful commands observed

```bash
opencode --version
opencode --help
opencode run --help
opencode models
opencode auth list
```

The installed CLI rejected `opencode models ollama` with `Unexpected positional argument: "ollama"`; use `opencode models` with this version.

## Upstream documentation

- [OpenCode documentation](https://opencode.ai/docs/)
- [OpenCode models](https://opencode.ai/docs/models/)
- [OpenCode providers](https://opencode.ai/docs/providers/)

Re-check upstream documentation before changing installation or configuration instructions.
