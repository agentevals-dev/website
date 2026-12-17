---
title: "Judges & Credentials"
weight: 7
description: "Which API key an LLM judge needs, how to choose the judge model, and how to pass judge credentials per request from an environment variable or a Kubernetes Secret."
---

Deterministic metrics such as `tool_trajectory_avg_score` and `response_match_score` call no model and need no key. The LLM judge and rubric metrics call a judge model, and that call needs a credential. The judge is the only thing that runs: your agent is never called again.

## API keys for the CLI and a local server

`agentevals run` and `agentevals serve` read the judge key from the environment, like the provider SDKs do:

| Judge model | Variable |
|---|---|
| `gemini-*` (the default judge is `gemini-2.5-flash`) | `GOOGLE_API_KEY` or `GEMINI_API_KEY` |
| `gpt-*`, `openai/<model>` | `OPENAI_API_KEY` |
| `anthropic/<model>` | `ANTHROPIC_API_KEY` |

```bash
export GOOGLE_API_KEY=...
agentevals run trace.json -e eval_set.json -m final_response_match_v2
```

`agentevals evaluator config <name>` tells you what a metric needs before you run it:

```
# Notes:
#   - Requires --eval-set (golden eval set with expected responses)
#   - Requires GOOGLE_API_KEY (or GEMINI_API_KEY) for LLM judge

evaluators:
- name: final_response_match_v2
  type: builtin
  threshold: 0.5
  judge_model: gemini-2.5-flash
```

On a running server, `GET /api/config` reports which provider keys are set, without their values.

`response_evaluation_score` is the exception: it is scored by Vertex AI and needs Google Cloud credentials instead of an API key.

## Choosing the judge model

On the command line, `-j` / `--judge-model` sets the judge for every judge metric. In an eval config, set it per evaluator:

```yaml
evaluators:
  - name: hallucinations_v1
    type: builtin
    judge_model: gemini-2.5-flash
  - name: final_response_match_v2
    type: builtin
    judge_model: openai/gpt-4o-mini
```

The accepted forms (`gemini-*`, `gpt-*`, `claude-*` and `<provider>/<model>` through LiteLLM) are listed in [Judge model ids](/docs/custom-evaluators/#judge-model-ids).

## Credentials per request

A shared server should not have to hold one judge key in its environment for every caller. API callers can instead attach **credential references** to a request. A reference says where a secret lives; the server resolves it for that one evaluation, never writes it to the process environment and never returns it.

Give the reference a name in `credential_refs`, and point an evaluator at that name with `credential_ref`:

```json
{
  "config": {
    "evaluators": [
      {
        "name": "final_response_match_v2",
        "type": "builtin",
        "judge_model": "openai/gpt-4o-mini",
        "credential_ref": "judge"
      }
    ]
  },
  "credentialRefs": {
    "judge": {"kind": "env", "name": "TEAM_A_OPENAI_KEY"}
  }
}
```

With `credential_ref`, the judge calls the provider with that key and never with a key from the server environment.

| Kind | Fields | Reads |
|---|---|---|
| `env` | `name` | An environment variable of the server process |
| `kubernetes` | `namespace`, `name`, `key` | A key of a Kubernetes Secret, through the in-cluster API |

Credential references are accepted by every evaluation entry point of the API:

| Entry point | Where |
|---|---|
| `POST /api/evaluate`, `/api/evaluate/stream` | `credential_refs` form field, a JSON object |
| `POST /api/evaluate/json`, `/api/evaluate/json/stream` | `credentialRefs` in the body |
| `POST /api/runs` | `spec.credentialRefs`, see [Async Runs & Sinks](/docs/async-runs/) |
| gRPC `EvaluateTraces`, `SubmitRun` | `credential_refs`, see [gRPC API](/docs/grpc-api/) |

A reference that cannot be resolved fails the request with `400` before any judge is called.

### Kubernetes Secrets

The `kubernetes` resolver ships in the container image. With pip it is an extra:

```bash
pip install "agentevals-cli[kubernetes]"
```

The pod's ServiceAccount needs read access to the Secrets you reference. The Helm chart creates a namespaced Role and RoleBinding for that:

```yaml
serviceAccount:
  create: true
rbac:
  create: true
  secretNames:
    - judge-keys
```

List the Secret names. Any caller that can submit credential references can make the server read the Secrets it has access to, which is why `allowAllSecrets` is a separate, explicit opt in.

```json
{"judge": {"kind": "kubernetes", "namespace": "agentevals", "name": "judge-keys", "key": "openai"}}
```

### Your own resolver

A resolver is a small Python plugin. Declare an entry point in the group `agentevals.secret_resolvers`, with the `kind` as its name and a factory that returns an object with an async `resolve(ref) -> str` method, then install the package next to agentevals:

```toml
[project.entry-points."agentevals.secret_resolvers"]
vault = "your_package.module:create_vault_resolver"
```

## Gateways, Azure OpenAI and API versions

`judge_base_url` sends the judge to another address, such as a company gateway or an Azure OpenAI resource, and `judge_api_version` sets the API version the endpoint expects. Both apply only together with `credential_ref`.

```yaml
evaluators:
  - name: final_response_match_v2
    type: builtin
    judge_model: azure/my-deployment
    credential_ref: azure-judge
    judge_base_url: https://my-resource.openai.azure.com
    judge_api_version: "2024-10-21"
```

The rules for each provider, including how a Gemini base URL and version combine, are in [Judge endpoint](/docs/custom-evaluators/#judge-endpoint).

## Checking parameters before you run

The gRPC method `EvaluationService.ValidateEvalParams` checks evaluation parameters without evaluating anything, and `ListMetrics` publishes the rubric limits and marks which metrics are informational, need an eval set, call a judge or need rubrics. A caller can use both to build and validate a configuration up front.
