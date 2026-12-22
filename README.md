# gitops-harness

GitOps orchestrator repository watched by **ArgoCD**.

> **Documentación completa:**
> - **Arquitectura y Chuleta de Comandos:** [docs/ARCHITECTURE_AND_GUIDE.md](docs/ARCHITECTURE_AND_GUIDE.md)
> - **Manual Didáctico y Guía de Supervivencia (Sin IA):** [docs/DEVOPS_PLAYBOOK_Y_SUPERVIVENCIA.md](docs/DEVOPS_PLAYBOOK_Y_SUPERVIVENCIA.md)
> - **Auditoría de Seguridad OWASP API Top 10:** [docs/OWASP_SECURITY_AUDIT.md](docs/OWASP_SECURITY_AUDIT.md)

![Arquitectura DevOps / DevSecOps](./arquitectura-devops.png)

## Role in the 3-Repo Architecture

- Declares the least-privilege ArgoCD `AppProject` (`argocd/appproject-apps.yaml`), `Application` resources with Pod Security Admission `restricted`, and environment-specific Helm values (`environments/dev/`) pinned to immutable SHA image tags.
- Runs its own DevSecOps CI (`.github/workflows/gitops-ci.yml`: Gitleaks, YAML validation, `:latest` tag blocker, and Trivy Config SARIF).
- Coordinates the 3 repositories (`devops-platform-config`, `diet-tracker-api`, `gitops-harness`).
