# Runtime v2

**Target architecture, not the default deployed runtime.** The compiler strategy split and structural classification exist. `dws-flow` and `dws-step` currently validate/load single-node definitions and log scaffold execution; full semantics, deployment synthesis, and parity cutover remain later work.

## Target execution model

```mermaid
flowchart LR
  Parent[.NET Flow] -->|Child workflow| Child[.NET Flow]
  Parent -->|Activity| Step[Java Step]
  Step -->|Dapr HTTP invocation| Function[Knative I/O function]
```

Each Flow or Step node has its own Dapr app ID and immutable node definition. A Step retains the task-derived name; its I/O function receives a `-fn` suffix to avoid a collision. Structural scopes own sequencing/branching; Steps own individual task behavior.

## Decisions and implementation boundary

| Decision | Consequence |
|---|---|
| [ADR 0001](https://github.com/tonylibs/dapr-workflow-spec/blob/main/docs/adr/0001-workflow-runtime-v2-decisions.md) | One app per node; uniform Java Step layer in front of HTTP functions |
| [ADR 0002](https://github.com/tonylibs/dapr-workflow-spec/blob/main/docs/adr/0002-workflow-compiler-strategy-split.md) | v1/v2 compiler strategies share an additive `DeploymentPlan` |
| [ADR 0003](https://github.com/tonylibs/dapr-workflow-spec/blob/main/docs/adr/0003-fork-as-a-flow-node.md) | Fork is its own Flow node with `forkMode` set to `all` or `any` |
| [ADR 0004](https://github.com/tonylibs/dapr-workflow-spec/blob/main/docs/adr/0004-scope-nodes-carry-their-own-configuration.md) | Accepted next contract: controller scopes carry their own loop/error/retry configuration; sequencer children hold task lists |

ADR 0004 is accepted but not reflected in the checked-in schema at the reviewed revision. That schema still lists `try`, `catch`, and `forkBranch`; the decision calls for `try-catch`, body sequencers, and direct branch roots. Treat those shapes as a pending contract migration, not interchangeable examples.

`CompilerProducer` reads `compiler.version` once from Dapr Configuration store `dws-controller-config`. Only `v2` opts in; missing configuration or fetch errors fall back to v1. Selecting the compiler does not make the remaining runtime/deployment work complete.

## Build order

Scaffolds and contract → structural compiler → Step and Flow semantics → v2 deployment synthesis → live cross-app parity → cutover. Preserve Go activity registrations while adding future HTTP handlers so v1 can keep running during parity tests. Retire those registrations only after retiring the old orchestrator.

Keep structural topology, execution flow, data flow, and deployment views distinct in visualizations. The runtime migration does not require a console redesign.

Sources: [implementation roadmap](https://github.com/tonylibs/dapr-workflow-spec/blob/main/docs/roadmaps/workflow-runtime-architecture-roadmap.md), [single-node schema](https://github.com/tonylibs/dapr-workflow-spec/blob/main/openspec/schemas/single-node-definition.schema.json), [compiler selector](https://github.com/tonylibs/dapr-workflow-spec/blob/main/dws-controller/src/main/java/io/dws/controller/compile/CompilerProducer.java), [Flow scaffold](https://github.com/tonylibs/dapr-workflow-spec/blob/main/dws-flow/README.md), [Step scaffold](https://github.com/tonylibs/dapr-workflow-spec/blob/main/dws-step/README.md).
