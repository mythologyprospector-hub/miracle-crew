# Ollama

**Status:** Verified service and model inventory  
**Environment:** Bucky, Debian 13.8  
**Verification date:** 2026-12-22  
**Version observed:** Ollama 0.30.6

## Service endpoint

The local API responded at:

`http://127.0.0.1:11434/api/tags`

This confirms local API availability at the time of inspection. It does not establish that every model can be loaded successfully or that GPU acceleration is functioning.

## Installed model inventory

| Model | Size on disk (approx.) | Parameters | Quantization | Advertised context |
|---|---:|---:|---|---:|
| qwen2.5-coder:7b | 4.7 GB | 7.6B | Q4_K_M | 32,768 |
| qwen3:14b | 9.3 GB | 14.8B | Q4_K_M | 40,960 |
| nomic-embed-text:latest | 274 MB | 137M | F16 | 2,048 |

Ollama reported capabilities:
- Qwen2.5-Coder 7B: completion, tools, insert.
- Qwen3 14B: completion, tools, thinking.
- Nomic Embed: embedding.

## Useful inspection commands

```bash
ollama --version
ollama list
ollama ps
ollama show qwen2.5-coder:7b
ollama show qwen3:14b
ollama show --help
```

For detailed model metadata, use `ollama show MODEL`. For current loaded-model state and runtime context, inspect `ollama ps` while the model is running.

## Hardware caution

Bucky was reported with 15 GiB RAM, approximately 11 GiB available at the time of inspection, and 15 GiB swap. These are a point-in-time readings, not fixed capacity guarantees. Model size, context allocation, concurrent processes, and GPU availability all affect runtime feasibility.

Do not infer GPU acceleration from model discovery or API availability. Verify actual runtime processor allocation with `ollama ps` and appropriate GPU diagnostics.

## Upstream documentation

- [Ollama documentation](https://docs.ollama.com/)
- [Ollama API](https://docs.ollama.com/api)
