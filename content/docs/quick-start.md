---
title: "Quick Start"
weight: 1
description: "Install agentevals, score a recorded trace, watch a live agent, and send the results back into your OpenTelemetry pipeline."
---

agentevals scores AI agent behavior from the OpenTelemetry telemetry your agent already produces. It is an OTLP destination like any tracing backend: point an exporter or a Collector at it, and it turns GenAI spans and log events into turns, tool calls, tokens and answers, then scores them against a golden eval set.

There is no SDK to adopt, the agent is never rerun, and there is no platform to host.

## Install

```bash
pip install agentevals-cli                 # CLI, REST API, OTLP receivers, embedded web UI
pip install "agentevals-cli[live]"         # adds the MCP server
```

## Score recorded traces

The [`samples/`](https://github.com/agentevals-dev/agentevals/tree/main/samples) directory of the repository holds traces from a Kubernetes Helm agent and eval sets that describe the expected behavior.

```bash
agentevals run samples/helm.json \
  --eval-set samples/eval_set_helm.json \
  -m tool_trajectory_avg_score
```

The eval set expects a call to `helm_list_releases`, and the trace has one:

```
Trace: 3e289017fe03ffd7c4145316d2eb3d0d
Invocations: 1
        Metric                       Score  Status      Per-Invocation  Time    Error
------  -------------------------  -------  --------  ----------------  ------  -------
[PASS]  tool_trajectory_avg_score        1  PASSED                   1  5ms
```

A trace from a session that never called the tool fails, and the output says why:

```bash
agentevals run samples/k8s.json \
  --eval-set samples/eval_set_helm.json \
  -m tool_trajectory_avg_score
```

```
[FAIL]  tool_trajectory_avg_score        0  FAILED                   0  4ms
  Invocation 1 trajectory mismatch:
    Expected:
      - helm_list_releases({})
    Actual:
      (none)
```

Nothing ran except the scoring. No model was called and no agent tokens were spent, so you can repeat the evaluation on the same run as often as you like.

Add `-m response_match_score` to check the final answer as well, and `--output json` for machine readable results. Trace files can be OTLP JSON, Jaeger JSON or Collector `file` exporter output; the format is detected from the contents.

## Evaluate a live agent

Start the server, then point your agent's standard OTLP exporter at it:

```bash
# Terminal 1
agentevals serve --dev

# Terminal 2
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
export OTEL_RESOURCE_ATTRIBUTES="agentevals.session_name=my-agent,service.instance.id=$(uuidgen)"
python your_agent.py
```

Sessions appear in the UI at `http://localhost:8001` as the agent runs, with tool calls, inputs and outputs, and can be evaluated there. For gRPC exporters use port 4317 with `OTEL_EXPORTER_OTLP_PROTOCOL=grpc`.

Sessions are grouped by `agentevals.session_name`, then `gen_ai.conversation.id`, then `session.id`. `service.instance.id` tells a rerun from the next turn. Set `agentevals.eval.set.id` to associate a session with an eval set.

Per producer settings, such as turning on message content capture, are in [Sending Telemetry](/docs/otel-compatibility/). Working setups for each framework are in [Frameworks & Examples](/docs/integrations/).

## Send results back to your pipeline

```bash
agentevals run trace.json --eval-set eval_set.json -m tool_trajectory_avg_score --emit-otel
```

With `--emit-otel`, each result leaves agentevals as a `gen_ai.evaluation.result` log event, parented to the span it scores. The exporter is configured by the standard `OTEL_EXPORTER_OTLP_*` variables. `agentevals serve --emit-otel` does the same for evaluations started from the UI and the API.

Collector recipes for forwarding telemetry to agentevals and for routing the results are in [OpenTelemetry Pipelines](/docs/opentelemetry-pipelines/).

## Gate a deployment in CI

`agentevals run` works offline, with no server and no database. Pass trace files and an eval set, set a threshold, and let the exit code gate the deployment:

```bash
agentevals run traces/*.json \
  --eval-set eval_set.json \
  -m tool_trajectory_avg_score \
  --threshold 0.8 \
  --output json
```

## Where to go next

| If you want to | Read |
|---|---|
| Know exactly what to send | [Sending Telemetry](/docs/otel-compatibility/) |
| Put agentevals behind a Collector | [OpenTelemetry Pipelines](/docs/opentelemetry-pipelines/) |
| Pick metrics | [Built-in Metrics](/docs/metrics/) |
| Use LLM judges | [Judges & Credentials](/docs/judges/) |
| Describe expected behavior | [Eval Set Format](/docs/eval-set-format/) |
| Score with your own logic | [Custom Evaluators](/docs/custom-evaluators/) |
| Inspect sessions visually | [Web UI & Live Sessions](/docs/ui-walkthrough/) |
| Call agentevals from programs and assistants | [CLI, MCP & SDK](/docs/interfaces/), [REST API](/docs/rest-api/) and [gRPC API](/docs/grpc-api/) |
| Run it on a cluster | [Kubernetes & Helm](/docs/kubernetes-helm/) |
