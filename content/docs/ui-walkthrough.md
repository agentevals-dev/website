---
title: "Web UI & Live Sessions"
weight: 10
description: "Watch agents run live over OTLP, inspect turns and tool calls, build eval sets from golden sessions and compare runs."
aliases: ["/docs/streaming/"]
---

`agentevals serve` starts the web UI on `http://localhost:8001`, next to the OTLP receivers on 4317 and 4318. The UI is bundled in the `pip install`; there is nothing else to deploy.

```bash
agentevals serve --dev
```

## Live sessions

Point an agent's OTLP exporter at the server and its session appears while it runs, with each turn's user input, tool calls with arguments and results, model calls, tokens and final answer.

```bash
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
export OTEL_RESOURCE_ATTRIBUTES="agentevals.session_name=my-agent,service.instance.id=$(uuidgen)"
python your_agent.py
```

Sessions are grouped by `agentevals.session_name`, then `gen_ai.conversation.id`, then `session.id`. Reruns with the same session name become `name-2`, `name-3`. The full rules, including when a trace and a session count as finished, are in [Sessions](/docs/otel-compatibility/#sessions).

Live sessions are kept in memory: up to 100 sessions, finished ones for 2 hours. See [Limits](/docs/otel-compatibility/#limits).

## Golden sessions

Most users never write an eval set by hand. Pick a session that shows the behavior you want, mark it as golden, and the server builds the eval set from it. Then evaluate the other sessions against it; each session is scored as one conversation.

This makes a simple loop for comparing prompts, models or frameworks: run the agent once the way you want it, then score every variation against that run.

The same operations are available to scripts:

| Endpoint | Use |
|---|---|
| `GET /api/streaming/sessions` | List sessions with their turns |
| `GET /api/streaming/sessions/{id}/otlp` | The session as an OTLP/JSON document; `agentevals run` reads it back |
| `POST /api/streaming/create-eval-set` | Build an eval set from a session |
| `POST /api/streaming/evaluate-sessions` | Score every finished session against a golden session |

## Annotation queues

When several people should look at sessions before one becomes the reference, collect them in a queue. Use **Add to Queue** on a live session, then open the queue to review each one: mark it as looking correct or not, and leave a comment. When you agree on the best run, click **Set as EvalSet** on it and continue to evaluation with the rest of the queue. Queues are kept in the browser tab and are lost on reload.

## Offline evaluations

Upload trace files (OTLP JSON, Jaeger JSON or Collector `file` exporter output) and an eval set, pick evaluators, and run. Results land on a dashboard with a score card per metric and latency and token charts per trace.

## Inspector

Open any trace to see its turns, tool calls and metric results. For trajectory metrics the inspector shows expected against actual tool calls for each turn, so you can see exactly where a run diverged from the reference.

## EvalSet Builder

Create and edit eval sets in the browser: upload a trace to start from, edit cases and invocations, and preview the JSON. The output is a standard [eval set](/docs/eval-set-format/) you can commit and use from the CLI and CI.

## Run History

With the Postgres backend, every evaluation is kept as a run, and the Run History view trends pass rates and scores by eval set or by agent. See [Run History](/docs/run-history/).

## API docs

Interactive REST API docs are served at `/docs` (Swagger) and `/redoc`. Programs should prefer the [gRPC API](/docs/grpc-api/) on port 8002.

## Bug reports

**Generate bug report** in the sidebar downloads a zip with what a maintainer needs to reproduce a problem: environment and package versions, recent backend logs, browser console logs, failed network requests and a snapshot of the app state. It can contain trace content, so look through it before attaching it to a public issue.

## Security

The server has no authentication, and anyone who can reach the receiver can add traces to a session by reusing its key. On shared machines bind it to loopback, and do not expose it to untrusted networks:

```bash
agentevals serve --host 127.0.0.1
```
