# gitops-harness

GitOps orchestrator repository watched by **ArgoCD**.

> **Documentación completa paso a paso (arquitectura, decisiones, comandos y progreso):** [docs/ARCHITECTURE_AND_GUIDE.md](docs/ARCHITECTURE_AND_GUIDE.md)

## Role in the 3-Repo Architecture

- Declares ArgoCD `Application` resources and environment-specific Helm values (`environments/dev/`, `environments/prod/`).
- Keeps desired state (container image tags, replicas, resource limits, node placement) decoupled from application source code.
- Coordinates the 3 repositories (`devops-platform-config`, `diet-tracker-api`, `gitops-harness`).
