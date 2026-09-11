# Workflow language

Definitions use Open Workflow Specification DSL 1.0. DWS accepts YAML and JSON and interprets a pinned definition for each orchestrator pod.

## Supported tasks

| Task | Current behavior |
|---|---|
| `call: http`, `call: grpc` | Remote `Run` activity on the task's Go runner |
| `call: openapi`, `call: asyncapi` | HTTP invocation of the task's Node runner; AsyncAPI supports outbound `send` |
| `run: shell`, `run: script` | Remote `Run` activity; scripts support JavaScript and Python |
| `set`, `switch` | jq evaluation; switch chooses the first truthy case or its default |
| `wait`, `listen`, `emit` | Durable timer, external workflow event, and Dapr pub/sub publication |
| `for` | Sequential iteration over an array |
| `try` / `catch` / retry | Nested execution, error filtering, durable retry delays, and recovery |
| `fork` | Child workflows with join or race behavior |
| `raise` | Author-defined error |

`run: container` and `run: workflow` are rejected at compile time. Tasks nested in `try`, `catch.do`, `for.do`, and fork branches are compiled recursively.

## Data and control flow

The data pipeline supports `input.from/schema`, `output.as/schema`, and `export.as/schema`. jq expressions can use DSL `${ ... }` wrappers. Flow targets resolve within the current task scope: `continue` advances, `exit` leaves that scope, and `end` terminates the instance.

A loop evaluates `for.in` once and requires an array. `each` and `at` bind scope-local item and index variables; the optional `while` condition is checked before each body. Body output becomes the next iteration's input; an empty array preserves input.

A fork with `compete: false` joins all branches and returns outputs in declaration order. `compete: true` returns the first branch to settle. Do not assume the losing work has been cancelled.

## Errors and timeouts

Errors carry `type`, `status`, `instance`, `title`, and `detail`. Catch filters support static fields, `when`, and `exceptWhen`; `catch.as` names a scope-local error binding. Retry reruns the entire try list from its original transformed input and supports backoff, jitter, attempt counts, and duration limits.

Task and workflow timeouts may be inline or named in `use.timeouts`. A task deadline produces a catchable timeout error; a workflow-wide deadline sits outside the top-level task scope.

## Authentication and secrets

HTTP/OpenAPI calls support declared basic, bearer, and OAuth2 client-credentials policies. DWS projects declared Kubernetes Secret references into workloads; it does not serialize plaintext into the deployment plan. `use.secrets` names a Secret whose `value` key is used. The `$secrets` jq extension is limited to orchestrator `set`/`switch`; keep its values out of workflow data, events, and logs.

Workflow OAuth path-isolation acceptance still has a deferred live-cluster check. See [Roadmap](Roadmap) for unsupported and incomplete features.

Sources: [runtime semantics](https://github.com/tonylibs/dapr-workflow-spec/blob/main/openwiki/architecture/deployed-workflow.md), [data-flow spec](https://github.com/tonylibs/dapr-workflow-spec/blob/main/openspec/specs/workflow-data-flow/spec.md), [feature roadmap](https://github.com/tonylibs/dapr-workflow-spec/blob/main/docs/roadmaps/openworkflow-features.md).
