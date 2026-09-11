# Installation

`charts/dws` packages the controller, admin, optional console, and supporting Dapr/PostgreSQL/Redis/Dex/APISIX dependencies. Per-workflow orchestrators and I/O services are created later by the controller.

## Prepare a values file

Start from [values.yaml](https://github.com/tonylibs/dapr-workflow-spec/blob/main/charts/dws/values.yaml) and the [chart validation checks](https://github.com/tonylibs/dapr-workflow-spec/tree/main/charts/dws/tests). Review these choices before installation:

| Surface | Choice |
|---|---|
| Namespace and images | Set the release namespace and image references available to your cluster, including controller-created runner images |
| Dapr | Bundled by default; external mode requires preinstalled Dapr CRDs |
| Workflow execution | Supply Knative Serving and its networking; Knative packaging remains separate |
| Data services | Configure PostgreSQL persistence/credentials and the Redis-backed Dapr components |
| Console | Disabled by default; enable with a correctly built image and OIDC provider |
| Public access | Configure authentication, Gateway hostname/TLS, and bundled or external APISIX |

Keep admin at one replica because its SSE fan-out is local to the process. `pubsub` and its `dws.events` topic are required for lifecycle observation. Definition configuration and actor state components are also needed for runtime execution.

## Render and install

From the main repository root, after saving your reviewed values as `dws-values.yaml`:

```bash
helm dependency build charts/dws
helm lint charts/dws -f dws-values.yaml
helm template dws charts/dws --namespace dws -f dws-values.yaml
helm install dws charts/dws --namespace dws --create-namespace -f dws-values.yaml
```

Check pod readiness and sidecar injection before [submitting a workflow](Getting-Started). The chart includes a Dapr readiness hook to recover admin pods admitted before the injector became available.

Existing pre-Gateway installations must follow [Gateway migration](Gateway-Migration). In particular, bundled APISIX cannot safely be enabled for the first time by upgrading an existing release.

## Chart checks

Run from `charts/dws`:

```bash
helm lint .
helm template dws .
bash tests/values-schema-test.sh .
bash tests/api-gateway-render-test.sh .
```

These validate rendering. Live migration and pub/sub checks are separate; see the [chart README](https://github.com/tonylibs/dapr-workflow-spec/blob/main/charts/dws/README.md) and [packaging roadmap](https://github.com/tonylibs/dapr-workflow-spec/blob/main/docs/roadmaps/helm-packaging.md).
