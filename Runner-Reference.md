# Runner reference

One prebuilt image serves every task of its supported kind; the controller supplies environment configuration. The current transport differs by runtime:

| Task | Component / image | Entry point |
|---|---|---|
| HTTP | `dws-call-http` | Dapr Workflow activity `Run` |
| Unary gRPC | `dws-call-grpc` | Dapr Workflow activity `Run` |
| Shell | `dws-run-shell` | Dapr Workflow activity `Run` |
| JavaScript / Python | `dws-run-script-js` / `dws-run-script-python` | Dapr Workflow activity `Run` |
| OpenAPI | `dws-call-openapi` | `POST /run` via Dapr service invocation |
| AsyncAPI | `dws-call-asyncapi` | `POST /run` via Dapr service invocation |

Older HTTP/run READMEs describe a direct HTTP entry point for Go images. Their current main programs register activities and expose health HTTP routes; do not use those old `/run` curl examples against these images. A uniform HTTP function layer belongs to [Runtime v2](Runtime-v2).

## Shared behavior

Input is current workflow JSON. `OUTPUT=replace` returns the result; `OUTPUT=merge` shallow-merges an object result over input, with result keys winning. All runners expose `GET /healthz`.

Upstream and transport failures are retryable; invalid configuration and shaping failures are not. On HTTP runners this distinction is `502` versus `400`/`500`. Go activities convey it through activity failures. Required configuration is checked at startup.

## HTTP

`ENDPOINT` is required. `METHOD` defaults to `POST`; `BODY_MODE` is `passthrough`, `none`, or `template` (requires `BODY_TEMPLATE`). `HEADERS` and `QUERY` are JSON objects. `ENDPOINT`, query values, and body templates support top-level `{placeholder}` substitution; missing keys fail the call. `TIMEOUT` defaults to `30s`.

Full [HTTP configuration](https://github.com/tonylibs/dapr-workflow-spec/blob/main/dws-call-http/README.md#environment-variables).

## OpenAPI

Requires `DOCUMENT_URL`, `DOCUMENT_SHA256`, and `OPERATION_ID`. The document is loaded, hash-checked, and resolved at startup. `PARAMETERS` maps operation parameter names to jq expressions; `requestBody` supplies the body. Values are bound and schema-validated before the upstream request. `SERVER_VARIABLES` fills server URL templates.

Full [OpenAPI configuration and authentication](https://github.com/tonylibs/dapr-workflow-spec/blob/main/dws-call-openapi/README.md#configuration).

## gRPC

Requires `SERVICE_ADDR` (`host:port`) and `METHOD` (`package.Service/Method`). Supply a serialized, self-contained `FileDescriptorSet` through `PROTO_ENDPOINT`, optionally verified by `PROTO_SHA256`, or omit it to use server reflection. Raw `.proto` source and streaming methods are unsupported. Basic and bearer credentials use authorization metadata; OAuth2 is rejected.

Full [gRPC configuration](https://github.com/tonylibs/dapr-workflow-spec/blob/main/dws-call-grpc/README.md#configuration).

## AsyncAPI

Requires `DOC_ENDPOINT`, `DOC_SHA256`, `OPERATION_ID`, and `BINDING_NAME`. Only AsyncAPI 3.0 `send` operations are supported. `PAYLOAD` defaults to jq `.`; the runner validates the message payload and calls the local Dapr output binding. `OPERATION` defaults to `create`; `METADATA` is a JSON string map. Broker credentials belong to the binding component.

Full [AsyncAPI configuration and broker support](https://github.com/tonylibs/dapr-workflow-spec/blob/main/dws-call-asyncapi/README.md#configuration).

## Shell and scripts

The image selects `MODE`: `shell`, `script-js`, or `script-python`. Set `COMMAND` for shell or `SCRIPT` for scripts. Workflow JSON is written to stdin. `ARGUMENTS` is an ordered JSON object: shell renders flag/value pairs, while scripts receive typed variables through a generated prelude. `ENVIRONMENT` adds subprocess environment values.

`RETURN=stdout|stderr|code|all|none` selects the raw result before `OUTPUT` shaping. With `code` or `all`, a nonzero exit is returned as data; otherwise it fails the step. Script argument names must be valid, non-reserved identifiers. The prelude shifts script line numbers in stack traces.

Full [run configuration and output rules](https://github.com/tonylibs/dapr-workflow-spec/blob/main/dws-run/README.md#environment-variables).
