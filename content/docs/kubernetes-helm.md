---
title: "Kubernetes & Helm"
weight: 13
description: "Install agentevals on Kubernetes with the Helm chart, wire it to an OpenTelemetry Collector, and lock down the gRPC API."
---

## Install

```bash
helm install agentevals oci://ghcr.io/agentevals-dev/agentevals/helm/agentevals
```

The chart runs one pod that serves everything, in memory, with no database:

| Service port | Purpose |
|---|---|
| 8001 | Web UI and REST API |
| 8002 | gRPC API (`grpc-api`) |
| 4317 | OTLP gRPC receiver |
| 4318 | OTLP HTTP receiver |
| 8080 | MCP (Streamable HTTP) |

Open the UI with a port-forward:

```bash
kubectl port-forward svc/agentevals 8001:8001
```

## Wire it to a Collector

Point your Collector's OTLP exporter at the agentevals Service, for traces and logs:

```yaml
exporters:
  otlp_http/agentevals:
    endpoint: http://agentevals:4318
```

To send evaluation results back to the Collector as `gen_ai.evaluation.result` events, set the standard exporter variables in the chart values:

```yaml
env:
  - name: AGENTEVALS_EVALUATION_EVENTS
    value: "true"
  - name: OTEL_EXPORTER_OTLP_ENDPOINT
    value: http://otel-collector.agentevals.svc.cluster.local:4318
  - name: OTEL_SERVICE_NAME
    value: agentevals
```

Complete Collector configs, including a production layout that strips prompt content on the way to your backend and derives a score histogram metric, are in [OpenTelemetry Pipelines](/docs/opentelemetry-pipelines/).

## One replica

Keep `replicaCount: 1`, the chart default. Live sessions are kept in the memory of the process that receives them, so behind a load balancer with several replicas a session is split between them.

## Images and subcharts

A parent chart can redirect every image with `global.imageRegistry` and add pull secrets with `global.imagePullSecrets`. `image.digest` pins the image by digest.

## gRPC only mode and authentication

When one program is the only caller, such as a controller, expose only the gRPC API and admit only the ServiceAccounts you name:

```yaml
serviceAccount:
  create: true
grpcApi:
  only: true
  auth:
    enabled: true
    audience: agentevals
    allowedServiceAccounts:
      - evals/controller
```

With `grpcApi.only=true` the Service exposes only `grpc-api`, and the probes use the gRPC health service. The web UI stays reachable through `kubectl port-forward`. Details are in [gRPC API](/docs/grpc-api/#security).

## Run history with Postgres

```bash
helm install agentevals oci://ghcr.io/agentevals-dev/agentevals/helm/agentevals \
  --set storage.backend=postgres \
  --set database.postgres.url=postgresql://user:pass@host:5432/agentevals
```

`database.postgres.urlFile` reads the connection string from a mounted file, and `database.postgres.bundled.enabled=true` deploys a chart-managed Postgres for development. This enables the async `/api/runs` pipeline and the Run History view. The storage layer is a preview and its schema may change between minor versions. See [Run History](/docs/run-history/).

## Full walkthrough

The [Kubernetes example](https://github.com/agentevals-dev/agentevals/tree/main/examples/kubernetes) sets up agentevals, an OpenTelemetry Collector and two [kagent](https://github.com/kagent-dev/kagent) agents, one on the Go ADK runtime and one on the Claude Code harness, and scores them against each other.

All chart values are documented in [`values.yaml`](https://github.com/agentevals-dev/agentevals/blob/main/charts/agentevals/values.yaml).
