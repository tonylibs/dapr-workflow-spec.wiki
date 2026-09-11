# Getting started

Use an existing DWS installation or follow [Installation](Installation) first. These Bash examples use direct development endpoints: `localhost:8080` for the controller and `localhost:8081` for the workflow's orchestrator. Forward those ports to the corresponding applications before making requests. For a protected installation, submit through the authenticated [console/admin route](Console-and-Authentication).

## 1. Write a definition

Save this as `hello.yaml`. It needs no external step service:

```yaml
document:
  dsl: 1.0.0
  namespace: examples
  name: hello
  version: '1.0.0'
do:
  - greet:
      set:
        message: '${ "Hello, " + .name }'
      then: end
```

## 2. Preview, then deploy

```bash
curl -sS 'http://localhost:8080/workflows?dryRun=true' \
  -H 'Content-Type: application/yaml' --data-binary @hello.yaml

curl -sS 'http://localhost:8080/workflows' \
  -H 'Content-Type: application/yaml' --data-binary @hello.yaml
```

Dry run compiles a deployment plan without applying it. Deployment returns `201` for a new version or `200` for an already-deployed version. Wait for the resulting orchestrator and its Dapr sidecar to become ready, then forward its application port to `8081`.

## 3. Start an instance

```bash
curl -sS 'http://localhost:8081/workflows/hello/instances' \
  -H 'Content-Type: application/json' --data '{"name":"DWS"}'
```

The `202` response contains `instanceId`. Use it to inspect execution:

```bash
curl -sS 'http://localhost:8081/workflows/instances/<instanceId>'
```

Submitting a definition deploys its runtime; starting an instance is a separate request. Reposting equivalent content keeps the same content-addressed version. Changing the definition creates a new version.

Next: [workflow semantics](Workflow-Language), [API reference](Controller-API), and [runner configuration](Runner-Reference).
