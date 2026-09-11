# Agent sandbox

The `agent-sandbox` directory provides a shared development image and two runtime options:

| Option | Use |
|---|---|
| Cluster-hosted Sandbox | Persistent agent sessions using Sandbox CRDs and cache PVCs |
| Local OpenSandbox Docker runtime | Containers created through Docker Desktop/Engine, without Sandbox CRDs |

The image includes Java, Go, Node/pnpm, and development tools. CI builds it and smoke-checks toolchains. Cluster manifests remain templates: confirm installed CRD version, RuntimeClass, storage class, and registry before applying them. Sandbox RBAC and in-image cluster/build tools still have deferred work.

## Local server

From the main repository root, with Docker running:

```powershell
$env:OPENSANDBOX_SERVER_API_KEY = "replace-with-a-local-secret"
uvx opensandbox-server --config agent-sandbox/opensandbox/docker.toml
```

The profile binds to `127.0.0.1:8080`, uses bridge networking, restricts capabilities/privilege escalation, and limits container processes. Keep the endpoint local unless an explicit exposure design is in place.

## SSH development

The image's `sshd-start` entry point clones DWS into an empty `/workspace`, reuses a matching checkout, and refuses to overwrite another nonempty workspace. It generates fresh host keys and runs key-only SSH. Supply `/root/.ssh/authorized_keys` and map port 22 through localhost, a VPN, or a mesh network.

`DWS_REPOSITORY_URL` and `DWS_REPOSITORY_DIR` override the clone source and location. Cache PVC templates cover Maven, Go modules, and pnpm for cluster sessions.

Sources: [sandbox README](https://github.com/tonylibs/dapr-workflow-spec/blob/main/agent-sandbox/README.md), [sandbox architecture](https://github.com/tonylibs/dapr-workflow-spec/blob/main/openwiki/architecture/agent-sandbox.md).
