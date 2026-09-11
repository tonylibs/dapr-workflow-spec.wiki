# Roadmap

This is a navigation snapshot reviewed against source revision `93740df` on 2026-09-11. Historical roadmap tables sometimes lag implementation; use the linked code/specs and change records to establish acceptance.

| Surface | Implemented baseline | Remaining boundary |
|---|---|---|
| Workflow language | Data pipeline, nested control flow, retries/errors/timeouts, HTTP/OpenAPI/gRPC/AsyncAPI runners | Workflow auth live verification; scheduling, A2A, catalogs/extensions and external resources |
| Admin and console | PostgreSQL projection, live SSE, bearer transport, editor/import/drafts, two-layer preview | Further authoring/visual editing work; bundled-IdP session/logout interoperability |
| Helm | Control plane, data services, optional console, shared Gateway and auth wiring | Knative packaging is separate; choose deployment-specific values and complete live checks |
| Runtime v2 | Scaffolds, compiler strategy split, structural classification | ADR 0004 schema alignment, full Flow/Step semantics, synthesis, parity and cutover |

## Detailed plans

- [DSL features](https://github.com/tonylibs/dapr-workflow-spec/blob/main/docs/roadmaps/openworkflow-features.md)
- [Console](https://github.com/tonylibs/dapr-workflow-spec/blob/main/docs/roadmaps/dws-console.md) and [definition submission](https://github.com/tonylibs/dapr-workflow-spec/blob/main/docs/roadmaps/dws-console-submission.md)
- [Authentication](https://github.com/tonylibs/dapr-workflow-spec/blob/main/docs/roadmaps/dws-auth.md)
- [Helm packaging](https://github.com/tonylibs/dapr-workflow-spec/blob/main/docs/roadmaps/helm-packaging.md)
- [Runtime v2 sequence](https://github.com/tonylibs/dapr-workflow-spec/blob/main/docs/roadmaps/workflow-runtime-architecture-roadmap.md) and [wiki explanation](Runtime-v2)

The overlapping runtime architecture and visual-model documents are consolidated in [Runtime v2](Runtime-v2). Their worked examples remain source references; accepted ADR amendments can supersede older diagram shapes.

OpenSpec [specifications](https://github.com/tonylibs/dapr-workflow-spec/tree/main/openspec/specs) record contracts. [Changes](https://github.com/tonylibs/dapr-workflow-spec/tree/main/openspec/changes) retain proposals, tasks, verification, and history; an unarchived change alone does not mean implementation is absent.
