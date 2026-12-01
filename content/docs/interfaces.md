---
title: "CLI, MCP & SDK"
weight: 10
description: "Every way to run agentevals: the CLI for CI, the server and its ports, the MCP server for assistants, Docker, and the optional Python SDK."
---

## CLI

`agentevals run` evaluates trace files offline. It needs no server and no database, and exits non-zero when a metric fails.

```bash
agentevals run traces/*.json \
  --eval-set eval_set.json \
  -m tool_trajectory_avg_score \
  -m response_match_score
```

| Option | Purpose |
|---|---|
| `-e`, `--eval-set` | Golden eval set (ADK EvalSet format) |
| `-m`, `--metric` | Metric to evaluate, repeatable. Default `tool_trajectory_avg_score` |
| `-c`, `--config` | Eval config YAML that defines evaluators, including custom ones |
| `-t`, `--threshold` | Score threshold for pass or fail |
| `--trajectory-match-type` | `exact` (default), `in_order` or `any_order` |
| `-j`, `--judge-model` | Model for judge based metrics (default `gemini-2.5-flash`) |
| `--group-by` | `auto` (default), `trace` or `conversation`, see [grouping](/docs/eval-set-format/#grouping-traces-into-conversations) |
| `-f`, `--format` | `jaeger-json` or `otlp-json`. Detected from the file when omitted |
| `-o`, `--output` | `table`, `json` or `summary` |
| `--emit-otel` | Send results as `gen_ai.evaluation.result` log events |

Other commands:

| Command | Purpose |
|---|---|
| `agentevals serve` | Web UI, REST and gRPC APIs, and the OTLP receivers |
| `agentevals evaluator list` | Built-in and community evaluators |
| `agentevals evaluator init <name>` | Scaffold a [custom evaluator](/docs/custom-evaluators/) |
| `agentevals mcp` | MCP server on stdio |
| `agentevals migrate up` | Apply Postgres schema migrations for [Run History](/docs/run-history/) |

## Server and ports

```bash
agentevals serve
```

| Port | Purpose |
|---|---|
| 8001 | Web UI and REST API |
| 8002 | [gRPC API](/docs/grpc-api/) |
| 4317 | OTLP gRPC receiver (traces and logs) |
| 4318 | OTLP HTTP receiver (traces and logs) |
| 8080 | MCP (Streamable HTTP), when `--mcp-port` is set |

Useful flags: `--host 127.0.0.1` to keep every port local, `--headless` to skip the web UI, `--emit-otel` to send results into your pipeline, and `--api-grpc-only` to expose nothing but the gRPC API.

## MCP server

```bash
pip install "agentevals-cli[live]"
agentevals mcp
```

`agentevals mcp` exposes these tools to MCP clients such as Claude Code:

| Tool | Does |
|---|---|
| `list_metrics` | Lists the available metrics |
| `evaluate_traces` | Scores trace files |
| `list_sessions` | Lists live sessions on a running server |
| `summarize_session` | Summarizes a session's turns and tool calls |
| `evaluate_sessions` | Scores live sessions against a golden session |

Add it to a client with a `.mcp.json`:

```json
{
  "mcpServers": {
    "agentevals": {
      "command": "agentevals",
      "args": ["mcp"]
    }
  }
}
```

The repository ships a `.mcp.json` and the `/eval` and `/inspect` skills for Claude Code that build on these tools. `agentevals serve --mcp-port 8080` serves the same interface over Streamable HTTP.

## Docker

```bash
docker build --build-arg VERSION=0.0.0 -t agentevals .  # any version string; the build has no git history
docker run -p 8001:8001 -p 8002:8002 -p 4317:4317 -p 4318:4318 agentevals
```

For clusters, see [Kubernetes & Helm](/docs/kubernetes-helm/).

## Python SDK

The SDK is optional. It wraps the OTel boilerplate in a session when you want the session name, eval set and run id set from code:

```python
from agentevals import AgentEvals

app = AgentEvals()

with app.session(eval_set_id="my-eval"):
    agent.invoke("Roll a 20-sided die for me")
```

Spans and GenAI log events produced inside the session go to agentevals over OTLP. Your own exporters are untouched, and the SDK never reads `OTEL_EXPORTER_OTLP_*`, so credentials for another backend are not sent to agentevals. Set the endpoint with `endpoint=` or `AGENTEVALS_OTLP_ENDPOINT`; the default is `http://localhost:4318`.

For frameworks that create their own `TracerProvider`, such as Strands, pass it explicitly:

```python
telemetry = StrandsTelemetry()

with app.session(eval_set_id="strands-eval", tracer_provider=telemetry.tracer_provider):
    agent("Roll a die")
```

For simple prompt to response agents there is a decorator shorthand:

```python
app = AgentEvals(eval_set_id="my-eval")


@app.agent
def my_agent(prompt):
    return llm.invoke(prompt).content


app.run(["Hello!", "Tell me a joke"])
```

See the [SDK example](https://github.com/agentevals-dev/agentevals/tree/main/examples/sdk_example).
