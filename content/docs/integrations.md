---
title: "Frameworks & Examples"
weight: 4
description: "Working setups for Google ADK, LangChain, Strands, OpenAI Agents SDK, Pydantic AI, Ollama and kagent, all over standard OTLP."
---

agentevals has no framework integrations to install. It reads the [OpenTelemetry GenAI semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/), so any agent whose instrumentation follows them works by pointing its OTLP exporter at agentevals.

## Zero-code OTLP (recommended)

No agentevals dependency in your agent code. Set the standard exporter variables and run the agent:

```bash
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
export OTEL_RESOURCE_ATTRIBUTES="agentevals.session_name=my-agent,agentevals.eval.set.id=my-eval"
python your_agent.py
```

For OTLP/gRPC exporters:

```bash
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
export OTEL_EXPORTER_OTLP_PROTOCOL=grpc
```

Each example below is a working agent you can run and modify:

| Example | Framework | LLM provider |
|---|---|---|
| [adk](https://github.com/agentevals-dev/agentevals/tree/main/examples/zero-code-examples/adk) | Google ADK | Gemini |
| [langchain](https://github.com/agentevals-dev/agentevals/tree/main/examples/zero-code-examples/langchain) | LangChain | OpenAI |
| [strands](https://github.com/agentevals-dev/agentevals/tree/main/examples/zero-code-examples/strands) | Strands | OpenAI |
| [openai-agents](https://github.com/agentevals-dev/agentevals/tree/main/examples/zero-code-examples/openai-agents) | OpenAI Agents SDK | OpenAI |
| [pydantic-ai](https://github.com/agentevals-dev/agentevals/tree/main/examples/zero-code-examples/pydantic-ai) | Pydantic AI | OpenAI |
| [ollama](https://github.com/agentevals-dev/agentevals/tree/main/examples/zero-code-examples/ollama) | LangChain | Ollama (local model) |

If your framework already emits OTel spans, you only need an OTLP span exporter, and an OTLP log exporter if it delivers message content as GenAI log events. The settings each producer needs, such as turning on message content capture, are in [Sending Telemetry](/docs/otel-compatibility/#producer-setup).

### Resource attributes

| Attribute | Required | Description |
|---|---|---|
| `agentevals.session_name` | no | Groups spans into a named session. Without it, sessions fall back to `gen_ai.conversation.id`, then `session.id`. |
| `agentevals.eval.set.id` | no | Associates the session with an eval set for scoring. |
| `service.instance.id` | no | Set one per process so a rerun is told apart from the next turn. |

Set them with `OTEL_RESOURCE_ATTRIBUTES` or `Resource.create()` in code.

## kagent on Kubernetes

[kagent](https://github.com/kagent-dev/kagent) v1.x agents, including the Claude Code and Codex harnesses running on Substrate, are a first-class producer. See [kagent](/docs/kagent/) for the setup and a cross harness comparison.

## Python SDK (optional)

The SDK wraps the OTel boilerplate in a session when you want the session name, eval set and run id set from code. See [CLI, MCP & SDK](/docs/interfaces/#python-sdk).

## Other producers

* **OpenLLMetry attribute names** (`gen_ai.prompt.N.*`) are read as a legacy fallback.
* **OpenInference or OpenLLMetry producers** can be mapped to GenAI conventions with the Collector contrib `gen_ai_normalizer` processor (alpha), see [OpenTelemetry Pipelines](/docs/opentelemetry-pipelines/).
* **Google ADK vendor attributes** (`gcp.vertex.agent.*`) are read as a fallback, never required.
