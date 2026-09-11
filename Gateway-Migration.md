# Gateway migration

For releases that previously exposed the console using `console.ingress.enabled=true`, the chart now requires migration to a shared Gateway API front door. Keeping the legacy flag enabled fails rendering explicitly.

## Migration sequence

1. Provision APISIX separately for an existing DWS release and create a `GatewayProxy` connected to its admin API. Use external mode in DWS. Bundled APISIX is suitable for a fresh installation; enabling it for the first time during an upgrade can deadlock on the etcd pre-upgrade hook, and Helm upgrades do not install chart CRDs.
2. Enable authentication and the shared Gateway. Set hostname, TLS certificate, and external proxy name. Disable the old console ingress.
3. Register the new console root origin as the OIDC redirect URI.
4. Upgrade with your reviewed values and verify both console and `/dws-admin` routes.

Example values for an external provider/proxy (replace the illustrative names):

```yaml
auth:
  enabled: true
  issuer: https://your-idp.example.com
  audience: dws-admin
apiGateway:
  enabled: true
  hostname: dws.example.com
  tls:
    enabled: true
    certificateName: dws-tls
  external:
    gatewayProxyName: my-platform-apisix-proxy
apisix:
  enabled: false
console:
  ingress:
    enabled: false
```

Drop old ingress class/annotation values; Gateway controller/class settings replace that routing choice. After migration, Gateway/HTTPRoute resources replace the legacy Ingress and nginx admin-gateway resources.

## Rollback and verification

`helm rollback <release> <pre-migration-revision>` reapplies Helm's stored old manifest. If application listener contracts also changed, restore the matching application images along with the chart revision.

The repository's [migration rehearsal script](https://github.com/tonylibs/dapr-workflow-spec/blob/main/scripts/verify-console-ingress-migration.sh) exercises migration and rollback in a disposable namespace. Read its prerequisites before running it against a cluster.

Source: [complete chart migration guide](https://github.com/tonylibs/dapr-workflow-spec/blob/main/charts/dws/README.md).
