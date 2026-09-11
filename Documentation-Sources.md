# Documentation sources and maintenance

The wiki is a concise reading layer over the main repository, reviewed against revision `93740df` on 2026-09-11. Source files are retained beside the code for development, detailed contracts, and history. Links use `main` so readers can reach current references.

## Source map

| Main repository material | Wiki destination |
|---|---|
| [Root README](https://github.com/tonylibs/dapr-workflow-spec/blob/main/README.md) | [Home](Home), [Repository purpose](Repository-Purpose), [Getting started](Getting-Started), [Architecture](Architecture), [Development](Development) |
| [Controller README](https://github.com/tonylibs/dapr-workflow-spec/blob/main/dws-controller/README.md), [orchestrator README](https://github.com/tonylibs/dapr-workflow-spec/blob/main/dws-orchestrator/README.md) | [Controller API](Controller-API), [Workflow language](Workflow-Language) |
| [HTTP](https://github.com/tonylibs/dapr-workflow-spec/blob/main/dws-call-http/README.md), [OpenAPI](https://github.com/tonylibs/dapr-workflow-spec/blob/main/dws-call-openapi/README.md), [gRPC](https://github.com/tonylibs/dapr-workflow-spec/blob/main/dws-call-grpc/README.md), [AsyncAPI](https://github.com/tonylibs/dapr-workflow-spec/blob/main/dws-call-asyncapi/README.md), [run](https://github.com/tonylibs/dapr-workflow-spec/blob/main/dws-run/README.md) | [Runner reference](Runner-Reference) |
| [Admin README](https://github.com/tonylibs/dapr-workflow-spec/blob/main/dws-admin/README.md) | [Admin API](Admin-API) |
| [Console README](https://github.com/tonylibs/dapr-workflow-spec/blob/main/dws-console/README.md) | [Console and authentication](Console-and-Authentication); generic framework tutorial boilerplate omitted |
| [Chart README](https://github.com/tonylibs/dapr-workflow-spec/blob/main/charts/dws/README.md) | [Installation](Installation), [Gateway migration](Gateway-Migration) |
| [Event contract](https://github.com/tonylibs/dapr-workflow-spec/blob/main/docs/events.md) | [Lifecycle events](Lifecycle-Events) |
| [Refactoring guide](https://github.com/tonylibs/dapr-workflow-spec/blob/main/docs/refactoring.md) | [Development](Development) |
| [Sandbox README](https://github.com/tonylibs/dapr-workflow-spec/blob/main/agent-sandbox/README.md) | [Agent sandbox](Agent-Sandbox) |
| [Roadmap index](https://github.com/tonylibs/dapr-workflow-spec/blob/main/docs/roadmaps/README.md), [feature](https://github.com/tonylibs/dapr-workflow-spec/blob/main/docs/roadmaps/openworkflow-features.md), [console](https://github.com/tonylibs/dapr-workflow-spec/blob/main/docs/roadmaps/dws-console.md), [submission](https://github.com/tonylibs/dapr-workflow-spec/blob/main/docs/roadmaps/dws-console-submission.md), [auth](https://github.com/tonylibs/dapr-workflow-spec/blob/main/docs/roadmaps/dws-auth.md), [Helm](https://github.com/tonylibs/dapr-workflow-spec/blob/main/docs/roadmaps/helm-packaging.md) plans | [Roadmap](Roadmap) and the relevant operational pages |
| [Runtime architecture](https://github.com/tonylibs/dapr-workflow-spec/blob/main/docs/roadmaps/workflow-runtime-architecture.md), [visual model](https://github.com/tonylibs/dapr-workflow-spec/blob/main/docs/roadmaps/workflow-visual-model.md), [runtime roadmap](https://github.com/tonylibs/dapr-workflow-spec/blob/main/docs/roadmaps/workflow-runtime-architecture-roadmap.md), [ADRs](https://github.com/tonylibs/dapr-workflow-spec/tree/main/docs/adr), [Flow](https://github.com/tonylibs/dapr-workflow-spec/blob/main/dws-flow/README.md), [Step](https://github.com/tonylibs/dapr-workflow-spec/blob/main/dws-step/README.md) | [Runtime v2](Runtime-v2) |
| [Generated OpenWiki](https://github.com/tonylibs/dapr-workflow-spec/tree/main/openwiki) architecture and integrations | [Architecture](Architecture), [Workflow language](Workflow-Language), [Lifecycle events](Lifecycle-Events), [Admin API](Admin-API), [Console](Console-and-Authentication), [Installation](Installation), [Agent sandbox](Agent-Sandbox) |

## Keeping pages current

Use short, task-oriented wiki pages with links to exact schemas, settings, or full examples. Keep current behavior separate from accepted-but-unimplemented decisions. Preserve contract details and operational caveats when shortening prose.

When sources conflict, verify the relevant code and tests rather than copying an old status table. This migration corrects outdated component counts, Go transport descriptions, missing data-flow/control-flow claims, and old CORS guidance. It also distinguishes accepted ADR 0004 from the current single-node schema.

The main repository's [OpenWiki workflow](https://github.com/tonylibs/dapr-workflow-spec/blob/main/.github/workflows/openwiki-update.yml) updates `openwiki/` through a main-repository PR. It does **not** publish this separate wiki repository. Update these curated pages when behavior changes; no automatic synchronization is configured by this migration.

OpenSpec change histories, agent instruction files, generated schemas, and implementation fixtures stay in the main repository. The wiki links to them instead of duplicating their working copies. Use extensionless page links and keep the [sidebar](_Sidebar) synchronized when adding or renaming a page.
