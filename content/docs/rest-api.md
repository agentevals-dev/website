---
title: "REST API"
weight: 12
description: "The REST endpoints of agentevals serve: evaluate uploaded or inline traces, convert traces, list metrics, and work with live sessions."
---

`agentevals serve` serves a REST API on port 8001, the same one the web UI uses. Interactive docs are at `/docs` (Swagger) and `/redoc` on a running server. Programs that need streaming, typed clients or authentication should prefer the [gRPC API](/docs/grpc-api/).

Every JSON response has the same envelope:

```json
{"data": { }, "error": null}
```

The API has no authentication. See [Security](#security).

## Evaluate

| Method and path | Use |
|---|---|
| `POST /api/evaluate` | Evaluate uploaded trace files. Multipart form |
| `POST /api/evaluate/stream` | The same, with progress as server-sent events |
| `POST /api/evaluate/json` | Evaluate OTLP JSON passed in the body |
| `POST /api/evaluate/json/stream` | The same, with progress as server-sent events |

Upload trace files with an eval set. `config` is the evaluator configuration as a JSON string, with the same evaluator entries as an [eval config file](/docs/custom-evaluators/#eval-config-reference):

```bash
curl -X POST http://localhost:8001/api/evaluate \
  -F "trace_files=@samples/helm.json" \
  -F "eval_set_file=@samples/eval_set_helm.json" \
  -F 'config={"evaluators": [{"name": "tool_trajectory_avg_score", "type": "builtin"}]}'
```

```json
{
  "data": {
    "traceResults": [
      {
        "traceId": "3e289017fe03ffd7c4145316d2eb3d0d",
        "numInvocations": 1,
        "metricResults": [
          {
            "metricName": "tool_trajectory_avg_score",
            "score": 1.0,
            "evalStatus": "PASSED",
            "perInvocationScores": [1.0],
            "details": {
              "comparisons": [
                {
                  "expected": [{"name": "helm_list_releases", "args": {}}],
                  "actual": [{"name": "helm_list_releases", "args": {}}],
                  "matched": true
                }
              ]
            }
          }
        ]
      }
    ]
  },
  "error": null
}
```

`trace_files` can be repeated. Files can be OTLP JSON, Jaeger JSON or Collector `file` exporter output, up to 10 MiB each.

The JSON variant takes the traces in the body:

```json
{
  "traces": {"resourceSpans": []},
  "config": {"evaluators": [{"name": "tool_trajectory_avg_score", "type": "builtin"}]},
  "evalSet": {"eval_set_id": "my-eval", "eval_cases": []},
  "credentialRefs": {}
}
```

Both variants accept credential references for LLM judges, see [Judges & Credentials](/docs/judges/#credentials-per-request).

## Traces, eval sets and metrics

| Method and path | Use |
|---|---|
| `GET /api/metrics` | The metric catalog: name, category, description, and whether a metric needs an eval set, a judge, Google Cloud credentials or rubrics |
| `POST /api/convert` | Convert trace files to turns and metadata without evaluating. `group_by` is `trace` (default), `conversation` or `auto` |
| `POST /api/validate/eval-set` | Check an eval set file for syntax, required fields and structure |
| `GET /api/config` | Which judge provider keys are set, and the OTLP receiver ports |
| `GET /api/health` | Status and version |

```bash
curl -X POST http://localhost:8001/api/validate/eval-set \
  -F "eval_set_file=@eval_set.json"
```

## Live sessions

| Method and path | Use |
|---|---|
| `GET /api/streaming/sessions` | List sessions with their turns |
| `GET /api/streaming/sessions/{id}/otlp` | The session as one OTLP/JSON document, with spans and logs. `agentevals run` reads it back |
| `POST /api/streaming/create-eval-set` | Build an eval set from a session. Body: `session_id`, `eval_set_id` |
| `POST /api/streaming/evaluate-sessions` | Score every finished session against a golden session. Body: `golden_session_id`, `eval_set_id`, `evaluators` |

Download a session and score it offline, for example in CI:

```bash
curl -s http://localhost:8001/api/streaming/sessions/$SESSION_ID/otlp > session.json
agentevals run session.json -e eval_set.json -m tool_trajectory_avg_score
```

## Runs

`/api/runs` submits evaluations for asynchronous execution and lists recorded runs. It needs the Postgres backend and returns `503` without it. See [Async Runs & Sinks](/docs/async-runs/) and [Run History](/docs/run-history/).

## OTLP

The OTLP receivers are on their own ports, 4318 for HTTP (`/v1/traces`, `/v1/logs`) and 4317 for gRPC. See [Receiver](/docs/otel-compatibility/#receiver).

## Security

Any caller that can reach port 8001 can read sessions and run evaluations with the server's judge credentials. On shared machines bind the server to loopback with `agentevals serve --host 127.0.0.1`. In a cluster, expose only the gRPC API with [`--api-grpc-only`](/docs/grpc-api/#serving-only-the-grpc-api) and its ServiceAccount authentication.
