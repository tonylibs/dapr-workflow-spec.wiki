# Repository purpose

DWS (`dapr-workflow-spec`) exists to turn declarative workflow definitions into executable workflows on Kubernetes. It combines the Open Workflow Specification DSL 1.0 with Dapr so teams can describe a process in YAML or JSON and run it through reusable platform components, without writing or generating a separate application for every workflow.

## The problem it addresses

Coordinating APIs, scripts, waiting, and event handling often spreads process logic across custom services. Each new process can require another application to build, deploy, and maintain. DWS moves that coordination into a workflow definition: the definition describes the steps and their order, while shared runtime components execute them.

For example, an order-processing workflow could check inventory through an API, choose a branch based on the response, call a payment service, and publish an event. The workflow definition describes that coordination; existing services retain their business logic.

## What this repository provides

- **Definition deployment:** a controller validates and compiles definitions into Kubernetes resources and immutable, content-addressed workflow versions.
- **Reusable execution:** a generic orchestrator interprets definitions using Dapr Workflow, and prebuilt runners execute supported API and script tasks.
- **Operational visibility:** lifecycle events, an administrative API, and a browser console help operators inspect workflow activity.
- **Deployment and development tooling:** Helm packaging, component tests, and development environments support running and extending the platform.

The components live together because the definition compiler, runtime, runners, and operator tools must agree on shared contracts. Each component still has its own build and tests.

## Who it is for

DWS is intended for teams that want to coordinate existing services and automation on Kubernetes through versioned workflow definitions. Platform engineers deploy and operate the shared infrastructure; workflow authors define processes; component developers extend the compiler, runtime, runners, and tooling.

The platform supplies execution and coordination. Workflow authors still supply the process definition, upstream services, credentials, and any business-specific scripts. Running it requires Kubernetes and its Dapr and Knative dependencies.

## Scope and current direction

The project uses Open Workflow Specification DSL 1.0 as its workflow language, with support bounded by the implemented features. Check [Workflow language](Workflow-Language) and [Roadmap](Roadmap) before relying on a particular DSL feature.

The Java orchestrator is the default runtime. The planned Flow/Step runtime and its scaffolds are described in [Runtime v2](Runtime-v2); they are not a completed replacement.

Continue with [Getting started](Getting-Started) to submit and run a workflow, or [Architecture](Architecture) to see how the components fit together.

Source: [repository README](https://github.com/tonylibs/dapr-workflow-spec/blob/main/README.md). See [Documentation sources](Documentation-Sources) for component and roadmap references.
