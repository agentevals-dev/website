---
title: "FAQ"
weight: 17
faq: true
description: "Frequently asked questions about agentevals."
---

## Does agentevals rerun my agent?

No. Scoring reads recorded telemetry, so an evaluation costs no agent tokens and can be repeated on the same run. Only LLM judge metrics call a model, and they call the judge, not your agent.

## Do I need an API key?

Not for the deterministic metrics such as `tool_trajectory_avg_score` and `response_match_score`. LLM judge and rubric metrics need a key for the judge model, by default `GOOGLE_API_KEY` for Gemini. See [Judges & Credentials](/docs/judges/).

## Do I need a database or any infrastructure?

No. The CLI evaluates trace files from disk. The server keeps live sessions in memory. Postgres is optional and only backs [Run History](/docs/run-history/).

## Does the CLI need a running server?

No. `agentevals run` works offline. The server is for the web UI, live OTLP sessions and the MCP tools that read sessions.

## Can I use it in CI?

Yes. Pass trace files and an eval set, set a threshold, and let the exit code gate the deployment. `--output json` gives machine readable results.

## Can I plug it into an existing OpenTelemetry pipeline?

Yes. agentevals accepts OTLP over HTTP (`http/protobuf` and `http/json`, gzip included) and gRPC, so a default Collector exporter works. With `--emit-otel` it sends evaluation results back as `gen_ai.evaluation.result` events. See [OpenTelemetry Pipelines](/docs/opentelemetry-pipelines/).

## Do I need the agentevals SDK?

No. Any producer that follows the OpenTelemetry GenAI semantic conventions works with a standard OTLP exporter. The [Python SDK](/docs/interfaces/#python-sdk) is a convenience for setting the session name, eval set and run id from code.

## Which frameworks work?

Google ADK, Strands, LangChain, OpenAI Agents SDK, Pydantic AI and the official OpenTelemetry GenAI instrumentations, among others. See [Frameworks & Examples](/docs/integrations/) and the per producer settings in [Sending Telemetry](/docs/otel-compatibility/#producer-setup).

## Can I evaluate Claude Code, Codex or OpenCode?

Partly. On their own they do not emit the GenAI agent and model spans agentevals builds turns from. kagent v1.x runs Claude Code and Codex as harnesses and writes those spans for them, with tool arguments and token usage, see [kagent](/docs/kagent/). agentevals is built for instrumented agents whose success is measurable through tool trajectories and responses, not for scoring long coding sessions end to end.

## How is this different from LangSmith, Langfuse, Opik or Bedrock AgentCore evaluation?

Those run your agent again against a dataset, or need their own SDK and storage before anything can be scored. agentevals scores the OpenTelemetry telemetry you already have, from any instrumentation, without rerunning the agent and without a platform to host.

## How does this compare to ADK's evaluations?

ADK eval runs the agent and scores it in one step. agentevals only scores, from telemetry, and uses ADK's metrics and eval set format to do it. Point an ADK agent at agentevals and you get live inspection and scoring without changing the agent.

## Can I write my own evaluators?

Yes, in any language. An evaluator is a program that reads JSON from stdin and writes a score to stdout. See [Custom Evaluators](/docs/custom-evaluators/).

## What happened to the OpenAI Evals API backend?

It was removed, because the OpenAI Evals API it delegated to has been retired. Use `response_match_score` for text similarity, `final_response_match_v2` for judged pass or fail, or a custom evaluator.

## Is it stable?

The project is under active development, so expect breaking changes. The gRPC contract is `v1alpha1`, and the Postgres storage layer is a preview.
