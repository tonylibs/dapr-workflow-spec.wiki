# Admin API and read model

`dws-admin` consumes [lifecycle events](Lifecycle-Events) and projects definitions, deployments, instances, and task history into PostgreSQL. It also relays definition submissions to the controller and provides local schema validation. It is a derived operational view, not the controller's cluster-state authority.

## Routes

These are application-relative paths; browsers use the authenticated `/dws-admin` gateway prefix.

| Route | Purpose |
|---|---|
| `GET /workflows` | Workflow list |
| `GET /workflows/{name}` | Workflow detail |
| `GET /workflows/{name}/deployments` | Deployment history |
| `GET /instances` | Filtered instance list |
| `GET /instances/{id}` | Instance detail |
| `GET /instances/{id}/tasks` | Task history |
| `GET /instances/events` | Live instance changes over SSE |
| `GET /instances/{id}/events` | Live changes for one instance |
| `POST /definitions/validate` | Local DSL conformance check |
| `POST /workflows?dryRun=true` | Relay a compile-only preview to the controller |
| `POST /workflows` | Relay deployment to the controller |
| `GET /health` | Database health |

## Two-layer preview

Local validation accepts raw YAML/JSON, checks parseability, the vendored DSL schema, and globally unique task names. A well-formed request returns `200` with `{ "valid": true }` or `{ "valid": false, "errors": [...], "truncated": false }`. Invalid documents are not HTTP errors. Empty/unsupported requests return `400`; bodies over 1 MiB return `413`. Reports contain at most 50 errors.

The controller dry run then checks deployability: supported task images, script languages, secret names, and OAuth wiring. The schema is vendored from the controller's pinned SDK; run `pnpm vendor:schema` after an SDK bump.

## Storage and live delivery

Drizzle tables are `workflow_definitions`, `deployments`, `workflow_instances`, `task_events`, and `processed_events` for idempotency. Generate migrations with `pnpm db:generate`, apply with `pnpm db:migrate`; do not hand-edit generated SQL.

SSE notifications are published after the ingestion transaction commits. Fan-out is in-process: **run one admin replica** until a cross-replica event bus exists. Dapr subscription discovery (`GET /dapr/subscribe`), event delivery (`POST /dapr/events/dws`), queries, and SSE share the same `PORT` listener.

Sources: [admin guide](https://github.com/tonylibs/dapr-workflow-spec/blob/main/dws-admin/README.md), [API source](https://github.com/tonylibs/dapr-workflow-spec/tree/main/dws-admin/src), [read-model architecture](https://github.com/tonylibs/dapr-workflow-spec/blob/main/openwiki/integrations/admin-read-model.md).
