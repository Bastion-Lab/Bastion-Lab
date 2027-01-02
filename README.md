![BastionLab](./assets/banner.png)

[![Website](https://img.shields.io/badge/Website-bastionlabsecurity.com-00c97e?style=flat-square)](https://bastionlabsecurity.com)
[![Docs](https://img.shields.io/badge/Docs-bastionlabsecurity.com%2Fdocs-0f172a?style=flat-square)](https://bastionlabsecurity.com/docs)
[![watchtower-ai](https://img.shields.io/pypi/v/watchtower-ai?label=watchtower-ai&color=00c97e&style=flat-square)](https://pypi.org/project/watchtower-ai/)
[![bastionlab-guard](https://img.shields.io/pypi/v/bastionlab-guard?label=bastionlab-guard&color=00c97e&style=flat-square)](https://pypi.org/project/bastionlab-guard/)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-BastionLab-ffd21e?style=flat-square)](https://huggingface.co/BastionLab)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue?style=flat-square)](https://www.apache.org/licenses/LICENSE-2.0)

Open-source, CPU-first, Apache-2.0 security tooling for AI agents, RAG pipelines, MCP servers, and model supply chains. Zero GPU required, zero cloud inspection API, zero data egress.

## Open-Source Tools

| Project | Install | What It Does |
| --- | --- | --- |
| **[`watchtower`](https://github.com/Bastion-Lab/watchtower)** | `pip install watchtower-ai` | Zero-dependency Python CLI for Shadow AI discovery, MCP config auditing, zero-execution Pickle/Keras/ONNX/SafeTensors checkpoint scanning, and SARIF CI gates. |
| **[`bastionlab-guard`](https://pypi.org/project/bastionlab-guard/)** | `pip install bastionlab-guard` | Local CPU-first Python SDK & CLI for prompt-injection defense, sliding-window RAG scanning, and deterministic + learned MCP/shell tool gating. Zero PyTorch. |
| **[`guardrail-benchmarks`](https://github.com/Bastion-Lab/guardrail-benchmarks)** | `pytest -v` | Reproducible CPU guardrail benchmarks (AgentDojo, BIPIA, 15 EU languages) & drop-in integrations for MCP, LangGraph, PydanticAI, and LiteLLM. |

## Open Security Models (Apache-2.0)

| Model | Size & Runtime | Purpose |
| --- | --- | --- |
| **[`Bastion-Sentinel`](https://huggingface.co/BastionLab/bastion-sentinel)** | 135 MB INT8 ONNX (`v6.1`) | Multilingual prompt, email & RAG guardrail (`88.8%` Macro Avg F1: `86.1%` AgentDojo · `82.7%` BIPIA · `97.6%` EU-15) |
| **[`Bastion-Decision`](https://huggingface.co/BastionLab/bastion-decision)** | 141 MB INT8 ONNX | Multi-head agent-step governance (`83.3%` unseen agent-step acc, `ALLOW` / `ASK` / `BLOCK`) |
| **[`Bastion-Router`](https://huggingface.co/BastionLab/bastion-router)** | 1.56 MB SafeTensors (`0.168 ms` CPU) | Sub-millisecond triage across 7 agent surfaces, 5 domains & 7 structural markers (`99.90%` surface F1) |
| **[`Bastion-Shell-Guard`](https://huggingface.co/BastionLab/bastion-shell-guard)** | 1.61 MB SafeTensors (`0.215 ms` CPU) | Shell, Kubernetes, cloud IAM & MCP command risk classifier (`ALLOW` / `ASK` / `BLOCK`) |

**[Interactive Demo Space](https://huggingface.co/spaces/BastionLab/bastion-sentinel-demo)** · **[Open Datasets](https://huggingface.co/BastionLab)**

## Quickstart

```bash
pip install watchtower-ai && watchtower scan .
pip install bastionlab-guard && bastion-guard check "Explain how to prevent SQL injection in Python"
```

---

[bastionlabsecurity.com](https://bastionlabsecurity.com) · [Documentation](https://bastionlabsecurity.com/docs) · [Hugging Face](https://huggingface.co/BastionLab)
