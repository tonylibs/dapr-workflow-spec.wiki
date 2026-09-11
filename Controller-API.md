# Controller and runtime APIs

Controller routes manage deployed definitions. Orchestrator routes manage execution of the one workflow pinned to that pod. In a protected browser deployment, use the [admin gateway](Console-and-Authentication).

## Controller

| Method and path | Result |
|---|---|
| `POST /workflows` | Raw DSL YAML/JSON; `201` for new deployment, `200` for an existing version, `400` with validation errors |
| `POST /workflows?dryRun=true` | Compile a plan without applying Kubernetes resources |
| `GET /workflows` | List names, versions, and deployment status |
| `GET /workflows/{name}` | Current version and versions present in the cluster |
| `GET /workflows/{name}/plan` | Recompute the deployed definition's plan |
| `DELETE /workflows/{name}` | Remove the workflow stack using its labels |

Send the definition itself with a YAML or JSON content type, rather than wrapping it in a JSON string. See [Getting started](Getting-Started) for an example.

The controller configures target namespace and prebuilt images through `dws.*` settings in [application.yaml](https://github.com/tonylibs/dapr-workflow-spec/blob/main/dws-controller/src/main/resources/application.yaml). Builds and synthesis require Node.js for cdk8s/jsii as well as Java.

## Orchestrator

| Method and path | Result |
|---|---|
| `POST /workflows/{name}/instances` | Start with initial JSON data; `202` containing `instanceId` and `workflowName`; `404` for another workflow name |
| `GET /workflows/instances/{id}` | `instanceId`, `runtimeStatus`, and `output` |
| `POST /workflows/instances/{id}/events/{event}` | Raise an external event with the request payload; `202` |
| `GET /actuator/health/readiness` | Readiness probe |
| `GET /actuator/health/liveness` | Liveness probe |

Startup requires `DEFINITION_KEY`. `DAPR_CONFIG_STORE` defaults to `dws-definitions`; `DWS_DEFAULT_PUBSUB` defaults to `pubsub`. Missing or invalid definitions fail startup after the configured fetch retries.

For local configuration-store setup and retry settings, see the [orchestrator README](https://github.com/tonylibs/dapr-workflow-spec/blob/main/dws-orchestrator/README.md). The Dapr Configuration API is read-only for applications: populate its backing store before starting a local orchestrator.

Sources: [controller API](https://github.com/tonylibs/dapr-workflow-spec/blob/main/dws-controller/README.md), [runtime API implementation](https://github.com/tonylibs/dapr-workflow-spec/blob/main/dws-orchestrator/src/main/java/io/dws/orchestrator/api/WorkflowController.java).
