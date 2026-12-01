---
title: "kagent"
weight: 5
description: "Score kagent agents on Kubernetes, including the Claude Code and Codex harnesses running on Substrate, straight from the telemetry kagent already writes."
---

[kagent](https://github.com/kagent-dev/kagent) is a Kubernetes native framework for running AI agents. In kagent v1.x, [Substrate](https://github.com/kagent-dev/substrate) runs the agents and manages their lifecycle, and a Harness decides how each agent runs: kagent's own Go and Python ADKs, Claude Code, Codex or a custom runtime.

agentevals treats kagent as a first-class producer. Whatever the harness, the kagent runtime writes OpenTelemetry GenAI spans for the agent's turns, model calls and tool calls, and agentevals scores them like any other telemetry. There is nothing to install in the agent and nothing kagent specific to configure in agentevals.

```
kagent agents on Substrate --> OTel Collector --> agentevals (UI on :8001)
                                     ^                 |
                                     +---- scores -----+
```

## What you get

| | |
|---|---|
| **One trace shape for every harness** | A Go ADK agent and a Claude Code agent both arrive as `invoke_agent`, `chat` and `execute_tool` spans, with tool arguments, results and token usage. A subagent's calls show up under the `Agent` tool call that started it. |
| **Coding harnesses become evaluable** | On their own, Claude Code and Codex do not emit the GenAI agent and model spans agentevals builds turns from. Run as kagent harnesses, they do. |
| **Cross harness comparison** | Give two agents the same prompt and tools on different harnesses, mark one session as golden, and score the other against it turn by turn. |
| **One session per chat** | `gen_ai.conversation.id` is the kagent chat id, which is also the session id in agentevals. |
| **Scores on the exact turn** | Each `gen_ai.evaluation.result` event points at the turn's `invoke_agent` span, so your backend shows the score where it belongs. |
| **A checked contract** | The attributes agentevals needs from kagent spans are checked every day with [Weaver](https://github.com/open-telemetry/weaver) against kagent's telemetry registry, so a change on either side is caught before it reaches you. |

The Go ADK and Claude Code harnesses are tested end to end. The Codex harness works the same way.

## Set it up

You need a cluster with kagent v1.x. The files referenced below are in the [Kubernetes example](https://github.com/agentevals-dev/agentevals/tree/main/examples/kubernetes).

Install agentevals and a Collector:

```bash
kubectl create namespace agentevals
kubectl apply -f otel-collector.yaml
helm install agentevals oci://ghcr.io/agentevals-dev/agentevals/helm/agentevals \
  -n agentevals -f agentevals-values.yaml --wait
```

Point kagent at the Collector. `--version` keeps the kagent version you have:

```bash
export KAGENT_VERSION=$(helm get metadata kagent -n kagent -o json | jq -r .version)
helm upgrade kagent oci://ghcr.io/kagent-dev/kagent/helm/kagent -n kagent \
  --version "$KAGENT_VERSION" --reuse-values \
  --set-string config.telemetry.traces.endpoint=http://otel-collector.agentevals.svc.cluster.local:4317 \
  --set-string config.runtimeDefaults.telemetry.traces.endpoint=http://otel-collector.agentevals.svc.cluster.local:4317 \
  --set-string config.runtimeDefaults.telemetry.logs.endpoint=http://otel-collector.agentevals.svc.cluster.local:4317 \
  --set config.runtimeDefaults.telemetry.captureContent=true --wait
```

`config.telemetry` covers the kagent controller, `config.runtimeDefaults.telemetry` the agents.

> `captureContent` puts prompts, responses and tool arguments on spans. agentevals needs them for text based metrics, but they can be sensitive. The [production Collector layout](/docs/opentelemetry-pipelines/#production-backend-and-agentevals-side-by-side) keeps content on the branch to agentevals and strips it on the way to your backend.

kagent bakes the telemetry settings into each agent revision, so wait until the desired and latest revisions match, then start a new chat. Each chat shows up in agentevals as one session.

## Compare two harnesses

The example creates two agents with the same prompt and tools, one on the `kagent-default` Harness (Go ADK) and one on `claude-default` (Claude Code):

```yaml
apiVersion: api.kagent.dev/v1alpha3
kind: Agent
metadata:
  name: claude-test
  namespace: kagent
spec:
  template:
    inline:
      modelConfig:
        name: default-model-config
      systemPrompt: You are a helpful assistant running on kagent.
      tools:
        - mcp:
            server:
              kind: RemoteMCPServer
              name: kagent-tool-server
  harnessRef:
    name: claude-default
```

Send both the same prompts, then in the agentevals UI:

1. On the session you are happy with, click **Set as EvalSet**. Its turns become the expected tool calls and answers.
2. Click **Continue to Evaluation**.
3. Pick the metrics and run. `tool_trajectory_avg_score` checks that each turn called the same tools with the same arguments, `response_match_score` compares each answer with the golden one.

One run of the example gave:

| Session | Trajectory | Response match |
|---|---|---|
| Another Go ADK chat | 1.0 | 0.82 |
| Claude Code | 0.5 | 0.67 |

The second Go ADK chat made the same calls. Claude Code matched the second turn but not the first, because it looked the tool up and tried `kubectl` through `Bash` before calling the same tool. To track a Claude Code agent over time, use a Claude Code session as its golden run.

## Long turns

kagent writes a TaskStore gRPC span for every streamed chunk, so a long turn can have thousands of them. agentevals keeps the first 10,000 spans of a trace. Drop those RPC spans in the Collector before they reach agentevals:

```yaml
processors:
  filter/kagent_taskstore:
    error_mode: ignore
    traces:
      span:
        - IsMatch(span.attributes["rpc.method"], "^kagent\\.api\\.v1alpha1\\.TaskStoreService/")
```

Turns, tool calls and tokens come out the same.

## Paused and resumed turns

When a runtime pauses a turn, for an approval or a question, and runs the rest as a new `invoke_agent` span, agentevals joins both parts into one turn through the span link between them: the user input of the first, the final answer of the last, and the tools of both. See [Producer setup](/docs/otel-compatibility/#producer-setup).

## Run agentevals next to a controller

The Helm chart is built to be embedded. A parent chart can ship agentevals as a subchart, redirect its images with `global.imageRegistry`, expose only the gRPC API, and admit only its own ServiceAccount:

```yaml
agentevals:
  grpcApi:
    only: true
    auth:
      enabled: true
      allowedServiceAccounts:
        - "{{ .Release.Namespace }}/{{ .Release.Name }}-controller"
```

The caller then lists sessions, runs evaluations and watches runs over the [gRPC API](/docs/grpc-api/) with the generated Go client.

## Notes

* **kagent before v1** used OpenLLMetry attribute names. agentevals reads them as a legacy fallback.
* **Claude Code answers** contain everything the harness streamed in the turn, so an answer can start with a line of narration. This lowers `response_match_score` a little when the golden run is not a Claude Code session.
* **Scope.** agentevals is built for agents whose success is measurable through tool trajectories and responses, not for scoring long coding sessions end to end.
