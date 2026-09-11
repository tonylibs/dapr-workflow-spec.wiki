# Architecture

The default deployment uses one Java orchestrator per workflow definition, plus a Knative service for each I/O task. The proposed per-node runtime is described separately in [Runtime v2](Runtime-v2).

```mermaid
flowchart LR
  Console[Operator console] --> Admin[dws-admin]
  Admin --> Controller[dws-controller]
  Controller -->|deploys| Runtime[Workflow orchestrator and I/O services]
  Runtime --> Upstream[APIs and brokers]
  Controller --> Events[dws.events]
  Runtime --> Events
  Events --> Admin
  Admin --> DB[(PostgreSQL read model)]
```

## Components

| Component | Responsibility |
|---|---|
| `dws-controller` — Java/Quarkus | Validate and compile definitions; apply, inspect, drain, and collect Kubernetes resources |
| `dws-orchestrator` — Java/Spring Boot | Load one immutable definition and interpret its tasks using Dapr Workflow |
| `dws-call-http`, `dws-call-grpc`, `dws-run` — Go | Execute HTTP, unary gRPC, shell, and JavaScript/Python tasks |
| `dws-call-openapi`, `dws-call-asyncapi` — TypeScript/Fastify | Execute document-driven API operations |
| `dws-admin` — TypeScript/NestJS | Project lifecycle events into PostgreSQL; serve queries, live updates, and definition submission/validation |
| `dws-console` — React/TanStack Start | Operator browser UI |
| `dws-flow`, `dws-step` | Future v2 Flow/Step runtime scaffolds |

## Definition lifecycle

1. The controller parses and compiles a definition before applying resources.
2. It materializes an immutable definition ConfigMap, Dapr configuration resources, I/O services, and a pinned orchestrator deployment.
3. The orchestrator reads its required `DEFINITION_KEY` from Dapr Configuration at startup. It never hot-reloads that definition.
4. New versions update stable I/O service names. Superseded orchestrators are marked for drain and collected only after their Deployment reports zero replicas.

Versions are `<workflow>@v<sha256-8>` of parsed, key-sorted, reserialized content. Original definition text is preserved. Equivalent content gives the same version.

Task names must be unique at every nesting depth. `checkInventory` becomes Dapr app ID `check-inventory`; the controller and orchestrator must agree on that transformation. A call's endpoint configures the upstream request, while the task name selects its Dapr runner.

## State and transport boundaries

The controller reads live cluster state through `dws.io/*` labels and has no application database. Dapr provides durable workflow execution state. The admin service has a separate PostgreSQL read model derived from best-effort events; it can lag or miss telemetry.

Current Go runners register the remote Dapr activity `Run`. OpenAPI and AsyncAPI runners expose `POST /run`, reached through a local orchestrator activity and Dapr service invocation. All expose health endpoints. See [Runner reference](Runner-Reference) before choosing an invocation path.

Sources: [deployed workflow guide](https://github.com/tonylibs/dapr-workflow-spec/blob/main/openwiki/architecture/deployed-workflow.md), [controller compiler](https://github.com/tonylibs/dapr-workflow-spec/tree/main/dws-controller/src/main/java/io/dws/controller/compile).
