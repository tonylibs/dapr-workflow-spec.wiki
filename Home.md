# DWS documentation

DWS turns Open Workflow Specification DSL 1.0 YAML or JSON into a running workflow on Kubernetes. A controller deploys generic Dapr-backed services; an orchestrator interprets the definition. No per-workflow application code is generated.

## Start here

| I want to… | Read |
|---|---|
| Understand why this repository exists | [Repository purpose](Repository-Purpose) |
| Submit and run a workflow | [Getting started](Getting-Started) |
| Understand the deployed system | [Architecture](Architecture) |
| Write workflow definitions | [Workflow language](Workflow-Language) |
| Install or upgrade DWS | [Installation](Installation) · [Gateway migration](Gateway-Migration) |
| Use the APIs | [Controller and runtime APIs](Controller-API) · [Admin API](Admin-API) |
| Configure I/O tasks | [Runner reference](Runner-Reference) |
| Use the operator console | [Console and authentication](Console-and-Authentication) |
| Consume platform events | [Lifecycle events](Lifecycle-Events) |
| Develop and test components | [Development](Development) · [Agent sandbox](Agent-Sandbox) |
| Understand planned work | [Roadmap](Roadmap) · [Runtime v2](Runtime-v2) |

These pages condense the main repository's component guides, architecture notes, contracts, roadmaps, and decisions. The [source map](Documentation-Sources) links to detailed references and explains how to keep the wiki current.

**Runtime status:** the Java orchestrator is the default runtime. The .NET Flow and Java Step components are v2 scaffolds, not a completed replacement.
