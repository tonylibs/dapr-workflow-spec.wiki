# Lifecycle events

Controller and orchestrator publish to Dapr component **`pubsub`**, topic **`dws.events`**. Consumers route by event type. Publishing is best-effort: failure does not fail deployment or execution. Admin's PostgreSQL projection therefore remains a derived view.

## Envelope

| Field | Meaning |
|---|---|
| `id` | Unique event identifier |
| `source` | `dws-controller` or `dws-orchestrator/<appId>` |
| `type` | One of the `io.dws.*` event types below |
| `time` | RFC 3339 UTC timestamp |
| `datacontenttype` | `application/json` |
| `data` | Type-specific object |

Dapr's transport CloudEvent and this published envelope are distinct. Admin validates the event with the CloudEvents SDK, assuming spec version `1.0` when absent; malformed envelopes are dropped instead of retried. Keep extension names CloudEvents-valid.

## Event catalog

All names below include the `io.dws.` prefix.

| Types | Payload fields |
|---|---|
| `definition.created`, `definition.updated` | `workflow`, `version`, `createdAt` |
| `deployment.applied`, `deployment.failed` | `workflow`, `version`, `stepServices`, `orchestratorAppId`; failure adds `error` |
| `deployment.drained`, `deployment.collected` | `workflow`, `version`, `orchestratorAppId` |
| `instance.started`, `instance.completed`, `instance.failed` | `instanceId`, `workflow`, `version`, `appId`, `startedAt`; terminal events add `endedAt`; failure adds `error` |
| `task.started`, `task.completed`, `task.failed` | `instanceId`, `taskName`, `taskType`, `timestamp`; failure adds `error` |

`definition.updated` means reasserting an existing immutable version, not editing its contents. `deployment.drained` records marking a superseded orchestrator for drain; `collected` records garbage collection.

## Replay and delivery

The orchestrator publishes through `AdminEventActivity`. Timestamps and identifiers derive from replay-safe workflow context values; never use wall-clock/random generation inside the workflow method. Controller events are not replay-constrained.

Admin deduplicates through `processed_events`, commits projections, then pushes [SSE updates](Admin-API). Install the pub/sub component before expecting telemetry; absent pub/sub leaves execution working but observation incomplete.

The [full event contract](https://github.com/tonylibs/dapr-workflow-spec/blob/main/docs/events.md) contains payload examples and exact event timing. [Integration notes](https://github.com/tonylibs/dapr-workflow-spec/blob/main/openwiki/integrations/lifecycle-events.md) explain publisher boundaries.
