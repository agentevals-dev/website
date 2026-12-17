---
title: "Async Runs & Sinks"
weight: 15
description: "Submit evaluations for asynchronous execution, fetch traces from a backend by id, and deliver results to files, webhooks or your own sink."
---

A **run** is an evaluation submitted to the server and executed in the background by a worker. Runs are durable: they survive restarts, are retried, can be cancelled, and are picked up by another replica when one dies. They need the Postgres backend, see [Run History](/docs/run-history/) for how to turn it on. This layer is a preview and may change between minor versions.

Use a run when the caller should not hold a connection open for the evaluation, or when results should be delivered somewhere other than the response.

## Submit a run

```bash
curl -X POST http://localhost:8001/api/runs \
  -H 'Content-Type: application/json' \
  -d @run.json
```

```json
{
  "runId": "11111111-1111-1111-1111-111111111111",
  "spec": {
    "approach": "trace_replay",
    "target": {
      "kind": "inline",
      "traceFormat": "otlp-json",
      "inline": {"resourceSpans": []}
    },
    "evalSet": {"eval_set_id": "my-eval", "eval_cases": []},
    "evalConfig": {
      "evaluators": [{"name": "tool_trajectory_avg_score", "type": "builtin"}]
    },
    "sinks": [{"kind": "file", "path": "/var/lib/agentevals/results.ndjson"}]
  }
}
```

The server answers `202` with the run in status `queued`.

| Field | Meaning |
|---|---|
| `runId` | Optional UUID. Submission is idempotent on it: posting the same id with the same spec returns the existing run, and with a different spec returns `409` |
| `spec.approach` | `trace_replay`: evaluate recorded traces. The only approach today |
| `spec.target` | Where the traces come from, see below |
| `spec.evalSet` | The golden, an ADK [eval set](/docs/eval-set-format/) as JSON |
| `spec.evalConfig` | Evaluators, as in an [eval config file](/docs/custom-evaluators/#eval-config-reference) |
| `spec.sinks` | Where results are delivered in addition to the database |
| `spec.context.headers` | Headers for fetching an `http` target. Returned redacted |
| `spec.credentialRefs` | Judge credentials, see [Judges & Credentials](/docs/judges/#credentials-per-request) |

## Trace targets

| Kind | Fields | The traces are |
|---|---|---|
| `inline` | `inline`, `traceFormat` (`otlp-json` or `jaeger-json`) | Embedded in the spec |
| `http` | `baseUrl`, `traceId`, `traceFormat` | Fetched with `GET <baseUrl>/<traceId>` and the run's `context.headers` |

The `http` target lets a run name a trace that already sits in your tracing backend, so nothing has to be exported and uploaded first. The gRPC API also accepts OTLP protobuf directly.

Evaluations started from the UI or from `/api/evaluate` are recorded as runs of kind `uploaded`. Their traces are not kept, so they cannot be executed again.

## Follow a run

| Method and path | Use |
|---|---|
| `GET /api/runs` | List runs, newest first. Filter with `status`, `limit` and `before` |
| `GET /api/runs/{run_id}` | One run: spec, status and summary |
| `GET /api/runs/{run_id}/results` | One result per eval case and evaluator |
| `POST /api/runs/{run_id}/cancel` | Request cancellation of a queued or running run |

The gRPC `RunService` offers the same operations plus `WatchRun`, which streams a run's progress. See [gRPC API](/docs/grpc-api/).

A run attempt has a time limit and is retried when it fails or its worker disappears. The limits are set with the `AGENTEVALS_*` variables in [Run History](/docs/run-history/#configuration-reference).

## Result sinks

Results are always written to the database. Sinks are an additional, best effort delivery channel: a sink that fails is logged and does not fail the run. Several sinks run in parallel.

Each sink receives three kinds of events as JSON: `partial` with a result as it is produced, `final` with the run summary, and `error`.

| Kind | Fields | Delivers to |
|---|---|---|
| `stdout` | | The server's standard output, one JSON object per line |
| `file` | `path` | A file, appended as newline delimited JSON |
| `http_webhook` | `url`, `headers`, `headers_from_env`, `timeout_s` (default 10), `max_attempts` (default 5) | An HTTP endpoint, as a `POST` with retries |

```json
{
  "kind": "http_webhook",
  "url": "https://ci.example.com/hooks/evals",
  "headers_from_env": {"Authorization": "EVALS_WEBHOOK_TOKEN"}
}
```

`headers_from_env` maps a header name to an environment variable of the server, read at delivery time, so a token can be rotated without a restart and never appears in the run spec. Literal `headers` values are returned redacted.

To get scores into your observability backend, you usually do not need a sink: run the server with `--emit-otel` and every result is sent as a `gen_ai.evaluation.result` event that carries the run id as `agentevals.eval.run.id`. See [OpenTelemetry Pipelines](/docs/opentelemetry-pipelines/#send-evaluation-results-from-agentevals).

### Your own sink

A sink is a small Python plugin. Implement three async methods and expose a factory:

```python
from uuid import UUID


class MySink:
    def __init__(self, spec: dict) -> None:
        self._topic = spec["topic"]

    async def emit_partial(self, run_id: UUID, results: list, attempt: int) -> None: ...
    async def emit_final(self, run_id: UUID, summary: dict, attempt: int) -> None: ...
    async def emit_error(self, run_id: UUID, error: str, attempt: int) -> None: ...


def create_my_sink(spec: dict) -> MySink:
    return MySink(spec)
```

Register it under the entry point group `agentevals.sinks`. The entry point name is the `kind` clients put in `spec.sinks`:

```toml
[project.entry-points."agentevals.sinks"]
my_sink = "your_package.module:create_my_sink"
```

Install the package into the same environment as `agentevals serve` and restart. Entry points cannot replace the built-in kinds. A complete, installable example is in [examples/custom_sink](https://github.com/agentevals-dev/agentevals/tree/main/examples/custom_sink).
