# gitops-harness

GitOps orchestrator repository watched by **ArgoCD**.

> **Documentación completa:**
> - **Arquitectura y Chuleta de Comandos:** [docs/ARCHITECTURE_AND_GUIDE.md](docs/ARCHITECTURE_AND_GUIDE.md)
> - **Manual Didáctico y Guía de Supervivencia (Sin IA):** [docs/DEVOPS_PLAYBOOK_Y_SUPERVIVENCIA.md](docs/DEVOPS_PLAYBOOK_Y_SUPERVIVENCIA.md)
> - **Auditoría de Seguridad OWASP API Top 10:** [docs/OWASP_SECURITY_AUDIT.md](docs/OWASP_SECURITY_AUDIT.md)

![Arquitectura DevOps / DevSecOps](./arquitectura-devops.png)

## Role in the 3-Repo Architecture

- Declares ArgoCD `Application` resources and environment-specific Helm values (`environments/dev/`, `environments/prod/`).
- Keeps desired state (container image tags, replicas, resource limits, node placement) decoupled from application source code.
- Coordinates the 3 repositories (`devops-platform-config`, `diet-tracker-api`, `gitops-harness`).
