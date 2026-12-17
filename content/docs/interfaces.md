---
title: "CLI, MCP & SDK"
weight: 11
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

After the metric table, `agentevals run` prints a performance summary read from the same telemetry: the model, the number of model and tool calls, latency percentiles and token usage per trace.

```
Overall Performance:
  Traces: 1, LLM Calls: 1, Tool Calls: 0
  Models: gpt-4.1-mini
  Latency per Trace: p50=2.1s, p95=2.1s, p99=2.1s
  Total Tokens: 2342 (2203 prompt + 139 output)
```

LLM judge metrics need a provider API key in the environment, see [Judges & Credentials](/docs/judges/).

Other commands:

| Command | Purpose |
|---|---|
| `agentevals serve` | Web UI, REST and gRPC APIs, and the OTLP receivers |
| `agentevals evaluator list` | Built-in and community evaluators |
| `agentevals evaluator init <name>` | Scaffold a [custom evaluator](/docs/custom-evaluators/) |
| `agentevals evaluator config <name>` | Print an eval config snippet for an evaluator, with notes on what it needs |
| `agentevals evaluator runtimes` | Show the language runtimes and executors available for custom evaluators |
| `agentevals mcp` | MCP server on stdio |
| `agentevals migrate up` | Apply Postgres schema migrations for [Run History](/docs/run-history/) |
| `agentevals migrate version` | Print the current schema version and the dirty flag |
| `agentevals migrate down` | Roll back the last migrations |
| `agentevals migrate force` | Set the schema version and clear the dirty flag, after a failed migration |

`-v` logs at INFO level and `-vv` at DEBUG, on every command.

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

The same server also has a [REST API](/docs/rest-api/) and accepts [asynchronous runs](/docs/async-runs/).

### Environment variables

Most settings have an `AGENTEVALS_*` variable, which is how the Helm chart and containers configure the server.

| Variable | Purpose | Details |
|---|---|---|
| `AGENTEVALS_LOG_LEVEL` | Server log level, default `INFO` | |
| `AGENTEVALS_HEADLESS` | Set to any value to not serve the web UI, like `--headless` | |
| `AGENTEVALS_EVALUATION_EVENTS` | `true` sends results as `gen_ai.evaluation.result` events, like `--emit-otel` | [OpenTelemetry Pipelines](/docs/opentelemetry-pipelines/#send-evaluation-results-from-agentevals) |
| `AGENTEVALS_EVALUATION_EVENTS_EXPLANATION` | `true` adds the evaluator's explanation to those events | [OpenTelemetry Pipelines](/docs/opentelemetry-pipelines/#send-evaluation-results-from-agentevals) |
| `AGENTEVALS_LIVE_MAX_BYTES` | Memory budget for live sessions, default 1 GiB | [Limits](/docs/otel-compatibility/#limits) |
| `AGENTEVALS_API_GRPC_*`, `AGENTEVALS_GRPC_REFLECTION`, `AGENTEVALS_API_TRACES` | gRPC API port, mode, authentication, reflection and self tracing | [gRPC API](/docs/grpc-api/#configuration) |
| `AGENTEVALS_STORAGE_BACKEND`, `AGENTEVALS_DATABASE_*` and the worker settings | Postgres storage and the run worker | [Run History](/docs/run-history/#configuration-reference) |
| `AGENTEVALS_EVALUATOR_REPO`, `AGENTEVALS_EVALUATOR_BRANCH`, `AGENTEVALS_GITHUB_TOKEN` | Where community evaluators are fetched from | [Custom Evaluators](/docs/custom-evaluators/#configuring-the-github-source) |
| `AGENTEVALS_SERVER_URL` | The server the MCP session tools talk to, default `http://localhost:8001` | [MCP server](#mcp-server) |
| `AGENTEVALS_OTLP_ENDPOINT` | Where the Python SDK sends telemetry, default `http://localhost:4318` | [Python SDK](#python-sdk) |

Result events and API self tracing are exported with the standard `OTEL_EXPORTER_OTLP_*` variables.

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

`evaluate_traces` works on files and needs no server. The session tools talk to a running `agentevals serve`, at `http://localhost:8001` or wherever `AGENTEVALS_SERVER_URL` points. `agentevals serve --mcp-port 8080` serves the same interface over Streamable HTTP.

### Claude Code skills

The repository ships a `.mcp.json` and two skills in `.claude/skills/` that build on these tools. Open the repository in Claude Code, or copy the skills into your own project, and ask in plain words:

| Skill | Ask | Does |
|---|---|---|
| `/inspect` | "show me what my agent did", "walk me through the last run" | Lists the live sessions, then narrates one turn by turn: what the user asked, which tools were called with which arguments, and what came back |
| `/eval` | "did my agent regress", "score session X against the golden" | Scores trace files or live sessions against a golden reference and explains what the scores mean |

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
