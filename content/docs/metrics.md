---
title: "Built-in Metrics"
weight: 6
description: "The 17 built-in metrics: deterministic gates, LLM judges, rubrics and informational efficiency metrics."
---

agentevals ships 17 built-in metrics. They come from [Google's Agent Development Kit](https://github.com/google/adk-python), and agentevals feeds them from telemetry instead of from a live agent run. List them at any time:

```bash
agentevals evaluator list --source builtin
agentevals evaluator config <name>      # an eval config snippet, with notes on what the metric needs
```

Select metrics with `-m` on the command line, repeated for several, or in an eval config file:

```bash
agentevals run trace.json -e eval_set.json \
  -m tool_trajectory_avg_score \
  -m response_match_score
```

## Deterministic gates

Fast, free and repeatable. No model is called.

| Metric | What it checks | Needs eval set |
|---|---|---|
| `tool_trajectory_avg_score` | Expected versus actual tool calls, matching tool names and arguments at each step | yes |
| `response_match_score` | Final response against the golden response, by ROUGE-1 text similarity | yes |

`tool_trajectory_avg_score` has three match types, set with `--trajectory-match-type` or `trajectory_match_type` in the eval config:

| Match type | Passes when |
|---|---|
| `EXACT` (default) | The agent made exactly the expected calls, in order |
| `IN_ORDER` | The expected calls appear in order, other calls may sit between them |
| `ANY_ORDER` | The expected calls all appear, in any order |

When a trajectory fails, the output shows the expected and actual calls side by side.

## LLM judges

| Metric | What it judges | Needs eval set |
|---|---|---|
| `final_response_match_v2` | Whether the final response matches the golden response | yes |
| `response_evaluation_score` | How coherent the response is, on a 1 to 5 scale (Vertex AI) | yes |
| `hallucinations_v1` | Whether the response contains false, contradictory or unsupported claims | no |
| `safety_v1` | The safety (harmlessness) of the response | no |
| `multi_turn_task_success_v1` | Whether the agent achieved the goal of the conversation | no |
| `multi_turn_tool_use_quality_v1` | The function calls made across a multi turn conversation | no |
| `multi_turn_trajectory_quality_v1` | The path the agent took to the goal, not only whether it got there | no |
| `per_turn_user_simulator_quality_v1` | Whether simulated user messages follow the conversation scenario | no |

Pick the judge model with `-j` / `--judge-model` (default `gemini-2.5-flash`), or per evaluator with `judge_model` in the eval config. Which API key a judge needs, how to pass one per request, and how to point a judge at a gateway or at Azure OpenAI are covered in [Judges & Credentials](/docs/judges/).

## Rubrics

Rubric metrics judge against properties you write in plain language:

| Metric | Scope |
|---|---|
| `rubric_based_final_response_quality_v1` | The final response of each turn |
| `rubric_based_tool_use_quality_v1` | The tool use of each turn |
| `rubric_based_multi_turn_trajectory_quality_v1` | The whole conversation, judged once |

```yaml
evaluators:
  - name: rubric_based_final_response_quality_v1
    type: builtin
    rubrics:
      - id: latest_correction
        text: The response uses the user's latest correction.
```

A metric takes at most 20 rubrics, each with an id of at most 128 characters and at most 1000 characters of text. Each result carries one entry per rubric id with its text, its score and the judge's rationale. Rubrics can also live on an eval case or on a single invocation, see [Rubrics](/docs/eval-set-format/#rubrics).

## Informational metrics

These report a value to track and never pass or fail, so they take no threshold:

| Metric | Reports |
|---|---|
| `token_usage_v1` | Tokens across all model calls of a turn, with a breakdown by input, cached, output and reasoning |
| `tool_call_count_v1` | Tool calls per turn |
| `inference_call_count_v1` | Model calls per turn |
| `invocation_duration_v1` | Wall-clock seconds per turn |

In [evaluation result events](/docs/opentelemetry-pipelines/#send-evaluation-results-from-agentevals) they carry the label `informational`.

## Beyond the built-ins

Anything else is a [custom evaluator](/docs/custom-evaluators/): a program in any language that reads JSON from stdin and writes a score to stdout. Community evaluators are listed in the [evaluator registry](/evaluators/) and referenced with `type: remote`.
