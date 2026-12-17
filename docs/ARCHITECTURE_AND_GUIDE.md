# Arquitectura y Guía Completa — DevOps / DevSecOps Lab (Coste 0 €)

Documentación viva de principio a fin del proyecto de práctica **DevOps / DevSecOps estilo empresarial**, combinando una arquitectura GitOps multi-repositorio con una aplicación real (**App Personal de Dieta para Prediabetes en FastAPI + PWA**).

---

## 1. Visión General y Objetivos

- **Objetivo de negocio (producto real):** construir un microservicio en **FastAPI** + PWA para controlar una dieta para prediabetes (registro por foto/texto con Gemini API, escáner de código de barras con **Open Food Facts**, cálculo de carbohidratos/carga glucémica y alertas).
- **Objetivo técnico (arquitectura empresarial a coste 0 €):**
  - Separar responsabilidades en **3 repositorios** desacoplados y reutilizables.
  - Operar un clúster **Kubernetes (`kind`) de 2 nodos** con aislamiento estricto entre infraestructura (`infra`) y aplicaciones (`apps`).
  - Desacoplar **CI (GitHub Actions)** ejecutando *jobs* en el nodo `infra` y **CD (ArgoCD / GitOps)** desplegando con **Helm** en el nodo `apps`.
  - Incorporar **DevSecOps e IA** en el pipeline (**Trivy**, **Gitleaks**, **Sonar/Bandit** y **`ai-factory`**).
  - Mantener la misma imagen Docker portable para despliegue **24/7 a coste 0 €** en la nube (o en una Raspberry Pi 3 en el futuro).

---

## 2. Arquitectura de los 3 Repositorios

```mermaid
flowchart TB
    subgraph Repos["3 Repositorios Desacoplados"]
        R1["1. diet-tracker-api<br/>FastAPI + PWA + Dockerfile multi-stage"]
        R2["2. devops-platform-config<br/>kind (2 nodos) · ArgoCD · Helm genérico · CI reutilizable"]
        R3["3. gitops-harness<br/>ArgoCD Applications · Valores por entorno · Docs"]
    end

    R1 -->|"Usa workflows (workflow_call)"| R2
    R2 -->|"Build + Trivy + Gitleaks + AI Factory"| REG["Registry (GHCR / Local)"]
    R2 -->|"Actualiza tag de imagen"| R3

    subgraph K8s["Clúster Kubernetes local (kind: devops-lab)"]
        subgraph N1["Nodo 1: workload=infra (control-plane + taint NoSchedule)"]
            ARGO["ArgoCD (http://localhost:8080)"]
            RUNNER["GitHub Actions Runner (ARC)"]
        end
        subgraph N2["Nodo 2: workload=apps (worker)"]
            APP["Pod: diet-tracker-api (FastAPI)"]
        end
    end

    R3 -->|"GitOps Sync (pull)"| ARGO
    ARGO -->|"Despliega Helm Chart genérico"| APP
    REG -->|"Pull imagen Docker"| APP
    REG -.->|"Misma imagen 24/7 (0 €)"| CLOUD["Cloud Docker Free Tier + BD Cloud"]
```

| Repositorio | Carpeta local | Responsabilidad |
| :--- | :--- | :--- |
| **`devops-platform-config`** | `/Users/susanacordobaserrano/devops-lab/devops-platform-config` | Infraestructura de plataforma: clúster `kind`, instalación declarativa de ArgoCD, Helm Chart genérico y workflows reutilizables de GitHub Actions. |
| **`diet-tracker-api`** | `/Users/susanacordobaserrano/devops-lab/diet-tracker-api` | Código fuente del microservicio FastAPI + PWA, tests automatizados y `Dockerfile` multi-stage *non-root*. |
| **`gitops-harness`** | `/Users/susanacordobaserrano/devops-lab/gitops-harness` | Orquestación GitOps: estado deseado que vigila ArgoCD, configuración por entornos y documentación maestra. |

---

## 3. Fase 0 — Preparación del Entorno Local (Completada)

**Equipo utilizado:** iMac 27" 2013 (`Intel Core i5-4670`, Haswell 4.ª gen, 32 GB RAM, `macOS 14.4.1`, `x86_64`, `kern.hv_support: 1`).

### Decisiones clave de instalación (ADR-01)
1. **Binarios oficiales precompilados en `/usr/local/bin`:** Homebrew en `macOS 14 Intel` intentó compilar 15 fórmulas desde fuente (Go, OpenSSL, Lima, etc.), lo cual habría tardado horas. Se optó por instalar directamente los binarios oficiales `darwin/amd64`.
2. **OrbStack `v1.5.1` (`amd64`):** Las versiones `>= 1.6` de OrbStack dejaron de dar soporte a CPUs Intel anteriores a 6.ª generación (Skylake). La versión `v1.5.1` soporta Intel Haswell nativamente usando `Hypervisor.framework`, es ligera y gratuita para uso personal (sin necesidad de actualizar ni pagar al finalizar el trial de funciones Pro).

### Inventario de herramientas verificadas

| Herramienta | Versión | Ruta / Uso |
| :--- | :--- | :--- |
| `OrbStack` + `docker` | `1.5.1` / Docker `25.0.5` | Motor de contenedores (`4 CPUs`, `~8 GB RAM` asignados). |
| `kind` | `v0.33.0` | Clúster Kubernetes multi-nodo sobre Docker. |
| `kubectl` | `v1.38.0` | Cliente oficial de Kubernetes. |
| `helm` | `v4.3.3` | Gestor de paquetes y charts reutilizables. |
| `trivy` | `0.77.0` | Escaneo de vulnerabilidades en imágenes, dependencias y K8s. |
| `gitleaks` | `8.30.1` | Detección de secretos y credenciales en Git. |
| `gh` | `2.108.0` | GitHub CLI para gestionar repositorios y workflows. |
| `python3` | `3.14.7` | Desarrollo del microservicio FastAPI y tests. |

---

## 4. Fase 1 — Clúster Kubernetes de 2 Nodos + ArgoCD (Completada)

### 4.1. Diseño del aislamiento de nodos
Definido en `devops-platform-config/kind/cluster-config.yaml`:

- **Nodo 1 (`devops-lab-control-plane`):**
  - Etiquetas: `workload=infra`, `node-type=infra`.
  - Taint automático: `node-role.kubernetes.io/control-plane:NoSchedule`.
  - **Efecto:** ningún pod de aplicación puede caer aquí por accidente. Solo componentes de infraestructura (como ArgoCD o runners) que declaren explícitamente `nodeSelector: workload=infra` y la `toleration` correspondiente se ejecutan en este nodo.
  - Puertos mapeados al Mac: `30080 -> 8080` (ArgoCD UI) y `30081 -> 8081` (Apps/Ingress).
- **Nodo 2 (`devops-lab-worker`):**
  - Etiquetas: `workload=apps`, `node-type=apps`.
  - Dedicado exclusivamente a los pods de microservicios (`diet-tracker-api`).

### 4.2. Comandos de creación e instalación

```bash
# 1. Levantar el clúster kind de 2 nodos
cd /Users/susanacordobaserrano/devops-lab/devops-platform-config
./kind/create-cluster.sh

# 2. Instalar ArgoCD vía Helm fijado al nodo infra
./argocd/install-argocd.sh
```

### 4.3. Acceso y verificación de ArgoCD

- **URL del panel:** `http://localhost:8080`
- **Usuario:** `admin`
- **Obtener contraseña inicial (nunca guardar en Git):**
  ```bash
  kubectl -n argocd get secret argocd-initial-admin-secret \
    -o jsonpath="{.data.password}" | base64 -d && echo
  ```

### 4.4. Comandos útiles del día a día

```bash
# Ver nodos y sus etiquetas de workload
kubectl get nodes -L workload

# Comprobar que todos los pods de ArgoCD corren en el nodo infra
kubectl get pods -n argocd -o wide

# Ver recursos de todos los namespaces
kubectl get pods -A -o wide

# Destruir el clúster si quieres empezar limpio desde cero (reproducible en 2 min)
kind delete cluster --name devops-lab
```

---

## 5. Fase 2 — Microservicio FastAPI + Docker + Helm Genérico (Completada)

### 5.1. Microservicio `diet-tracker-api`
Implementado en `/Users/susanacordobaserrano/devops-lab/diet-tracker-api` con arquitectura modular:

- `app/main.py` — Endpoints REST (`/health`, `POST/GET/DELETE /api/v1/meals`, `GET /api/v1/summary`, `GET /api/v1/barcode/{barcode}`) y entrega de la PWA ligera en `/`.
- `app/services/nutrition.py` — Cálculo puro de **carbohidratos netos**, **carga glucémica estimada** y **semáforo de prediabetes** (`green` / `yellow` / `red`).
- `app/services/openfoodfacts.py` — Cliente asíncrono contra **Open Food Facts v2** (sin API key).
- `app/database.py` — Persistencia SQLite (preparada para migrar a BD cloud en Fase 5).
- `app/static/index.html` + `manifest.json` — PWA móvil con panel diario, semáforo visual y buscador de códigos de barras.
- `tests/test_api.py` — Suite de tests automáticos con `pytest` y base de datos aislada por test.

### 5.2. `Dockerfile` multi-stage reutilizable y escaneo DevSecOps
- **3 etapas:** `builder` (dependencias de producción), `test` (ejecuta `python -m pytest -v`) y `runtime` (`python:3.12-slim` sin herramientas de test, usuario *non-root* `UID 10001` y `HEALTHCHECK`).
- **Remediación real con Trivy (ADR-02):** en el primer escaneo, `trivy image` detectó 3 CVEs `HIGH` en `starlette 0.41.3` (`CVE-2025-62727`, `CVE-2026-48818`, `CVE-2026-54283`). Al actualizar `requirements.txt` (`fastapi>=0.128.0`, `starlette>=1.3.1` → instalado `starlette 1.10.0`), el re-escaneo quedó en **0 vulnerabilidades `HIGH/CRITICAL`** en librerías Python y **0 secretos filtrados** en `gitleaks`.

### 5.3. Helm Chart genérico y despliegue en el nodo `apps`
- Chart reutilizable en `devops-platform-config/charts/generic-microservice/`:
  - `nodeSelector: { workload: apps }` (garantiza que las apps caen solo en `devops-lab-worker`).
  - Endurecimiento K8s: `runAsNonRoot: true`, `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, `capabilities.drop: [ALL]`, `automountServiceAccountToken: false` y volumen `emptyDir` en `/tmp`.
  - Probes `livenessProbe` y `readinessProbe` contra `/health`.
- Valores de entorno separados en `gitops-harness/environments/dev/diet-tracker-api-values.yaml`.

### 5.4. Comandos de build, escaneo y despliegue local

```bash
# 1. Ejecutar tests y construir imagen runtime
docker build --target test -t diet-tracker-api:test /Users/susanacordobaserrano/devops-lab/diet-tracker-api
docker build --target runtime -t diet-tracker-api:dev /Users/susanacordobaserrano/devops-lab/diet-tracker-api

# 2. Escaneos DevSecOps locales
gitleaks detect --source /Users/susanacordobaserrano/devops-lab/diet-tracker-api --no-git
trivy image --severity HIGH,CRITICAL --ignore-unfixed --pkg-types library diet-tracker-api:dev

# 3. Cargar imagen en kind y desplegar con el Helm Chart genérico en el nodo apps
kind load docker-image diet-tracker-api:dev --name devops-lab
helm upgrade --install diet-tracker-api /Users/susanacordobaserrano/devops-lab/devops-platform-config/charts/generic-microservice \
  --namespace apps --create-namespace \
  -f /Users/susanacordobaserrano/devops-lab/gitops-harness/environments/dev/diet-tracker-api-values.yaml \
  --wait

# 4. Verificar aislamiento de nodos y endpoints
kubectl get pods -n apps -o wide   # Debe correr en devops-lab-worker
curl http://localhost:8081/health  # {"status":"ok","service":"diet-tracker-api","version":"0.1.0"}
```

- **PWA local:** `http://localhost:8081/`
- **Swagger / OpenAPI:** `http://localhost:8081/docs`

---

## 6. Publicación de los 3 Repositorios en GitHub

Los 3 repositorios ya están inicializados en local en la rama `main`. Para subirlos a GitHub cuando estés lista:

```bash
gh auth login

for repo in devops-platform-config diet-tracker-api gitops-harness; do
  cd "/Users/susanacordobaserrano/devops-lab/$repo"
  gh repo create "$repo" --public --source=. --remote=origin --push
done
```

---

## 7. Hoja de Ruta (Próximas Fases)

- [x] **Fase 0:** Instalación y verificación del entorno DevOps/DevSecOps local (coste 0 €).
- [x] **Fase 1:** Estructura de los 3 repos, clúster `kind` de 2 nodos (`infra` / `apps`) y **ArgoCD** corriendo en `infra`.
- [x] **Fase 2 — Microservicio + Docker + Helm Genérico:**
  - MVP de `diet-tracker-api` en **FastAPI** + Open Food Facts + PWA + tests `pytest`.
  - `Dockerfile` multi-stage *non-root* verificado con **Gitleaks** (0 leaks) y **Trivy** (0 CVEs `HIGH/CRITICAL` en dependencias Python tras parchear `starlette`).
  - **Helm Chart genérico** (`generic-microservice`) desplegado y verificado en el nodo `apps` (`http://localhost:8081`).
- [ ] **Fase 3 — CI en Nodo `infra` + CD GitOps con ArgoCD:**
  - Crear workflows reutilizables (`workflow_call`) en `devops-platform-config/.github/workflows/`.
  - Desplegar **GitHub Actions Self-Hosted Runner (ARC)** en el nodo `infra` para que los *jobs* de CI corran en el propio clúster.
  - Configurar publicación de artefactos/imágenes en **GHCR (`ghcr.io`)** (y opcionalmente registry/Nexus local en el nodo `infra`).
  - Declarar la `Application` de ArgoCD en `gitops-harness` para sincronizar automáticamente `diet-tracker-api` en el nodo `apps`.
- [ ] **Fase 4 — Capa DevSecOps, IA y Pentesting:**
  - Integrar **Trivy** (escaneo de imagen Docker y dependencias), **Gitleaks** (secretos), **Bandit** (SAST Python) y **`ai-factory pr-review`** (job de IA) en el pipeline reutilizable.
  - Realizar auditoría **OWASP API Top 10** sobre `diet-tracker-api` (validación de uploads, tamaño máximo, *rate limiting*, protección frente a *prompt injection* y cabeceras HTTP) y documentar hallazgos y correcciones.
- [ ] **Fase 5 — Despliegue 24/7 en la Nube (0 €):**
  - Conectar base de datos gratuita externa (Turso / Neon / Supabase) vía `DATABASE_URL` para mantener el contenedor *stateless*.
  - Desplegar la misma imagen Docker en un servicio gratuito con HTTPS automático (Render / Hugging Face Spaces) para usar la PWA desde Android 15 las 24 h.

---

## 8. Registro de Progreso

| Fecha | Fase | Hito alcanzado |
| :--- | :--- | :--- |
| 2026-12-17 | Fase 0 | Instalados `OrbStack v1.5.1` (Docker `25.0.5`), `kind`, `kubectl`, `helm`, `trivy`, `gitleaks` y `gh`. |
| 2026-12-17 | Fase 1 | Creados los 3 repositorios en `/Users/susanacordobaserrano/devops-lab/`, levantado clúster `kind` de 2 nodos (`infra` + `apps`) y desplegado **ArgoCD** en `http://localhost:8080`. |
| 2026-12-17 | Fase 2 | Construido MVP `diet-tracker-api` (FastAPI + Open Food Facts + PWA + `pytest`), `Dockerfile` multi-stage *non-root*, remediados 3 CVEs `HIGH` con Trivy, creado Helm Chart genérico y desplegado en el nodo `apps` (`http://localhost:8081`). |
