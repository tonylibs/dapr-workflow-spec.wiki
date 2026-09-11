# Development

Each component builds independently. Run commands inside its directory; there is no root build. Use Java 25 for Java components, Go 1.26 for Go runners, and Node 24 with pnpm for TypeScript components. Controller synthesis also requires Node.js. Use the SDK declared by the Flow project for .NET work.

| Component | Verification |
|---|---|
| `dws-controller` | `./mvnw test`; `./mvnw verify` for packaging/integration checks |
| `dws-orchestrator`, `dws-step` | `./mvnw verify` |
| `dws-call-http`, `dws-call-grpc`, `dws-run` | `go vet ./...` and `go test ./...`; `make test` includes race detection |
| `dws-call-openapi`, `dws-call-asyncapi` | `pnpm lint`, `pnpm test`, `pnpm build` |
| `dws-admin` | Start PostgreSQL, apply migrations, then `pnpm lint`, `pnpm test`, `pnpm build` |
| `dws-console` | `pnpm lint`, `pnpm typecheck`, `pnpm test`, `pnpm build` |
| `dws-flow` | `dotnet test test/dws-flow.Tests.csproj` |
| `charts/dws` | [Chart checks](Installation) |

On Windows use `mvnw.cmd`. Install package dependencies before running Node checks. Admin ingestion tests require a real migrated PostgreSQL database and run serially because they share and truncate tables.

## Local services

Controller: `./mvnw quarkus:dev`. Admin: start its compose database, copy `.env.example`, run `pnpm install`, `pnpm db:migrate`, and `pnpm start:dev`. Set admin `PORT=3001` when using the console on `3000`; the Vite proxy targets `3001` by default.

Run workflow components under Dapr with the required configuration, pub/sub, and state-store components. Choose distinct sidecar HTTP/gRPC ports when running multiple apps. See the component READMEs in the [source map](Documentation-Sources) for complete launch commands.

## Windows-mounted containers

For Linux containers mounting a Windows checkout, the repository recommends local Git settings to avoid mount metadata noise:

```bash
git config --local core.filemode false
git config --local core.autocrlf false
git config --local core.trustctime false
git config --local core.checkStat minimal
```

If controller build output appears stale, keep it on the container filesystem with `./mvnw clean package -Dmaven.build.directory=/tmp/dws-controller-target`.

## Changes and refactoring

Follow root and component agent guidance. New capabilities, architectural changes, and contract changes use OpenSpec; bug fixes, tests, configuration tweaks, and docs take the direct PR path.

For refactoring, establish the intended behavior and characterization coverage first. Enforce invariants at construction, derive redundant state, translate errors once at a layer boundary, preserve user-facing strings, and account for widened visibility. Compare failure identities before and after; report verification limits honestly. The [full refactoring guide](https://github.com/tonylibs/dapr-workflow-spec/blob/main/docs/refactoring.md) includes the design-approval workflow and checklist.

Component CI workflows are path-filtered; normal component image publication happens on main, while PR builds validate changes. Consult [workflow definitions](https://github.com/tonylibs/dapr-workflow-spec/tree/main/.github/workflows) for exact gates and component coverage.
