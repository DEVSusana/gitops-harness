# Manual Maestro y Arquitectura — DevOps / DevSecOps Lab (Coste 0 €)

Guía completa, de principio a fin, para entender **al dedillo** qué tienes montado hoy en tu Mac, cómo se conecta cada archivo, por qué se tomó cada decisión técnica y qué comandos necesitas dominar para operarlo, depurarlo y explicarlo en entrevistas.

> **¿Quieres estudiar los fundamentos desde cero y tener un manual de averías para arreglar todo sin IA?** Lee también [DEVOPS_PLAYBOOK_Y_SUPERVIVENCIA.md](./DEVOPS_PLAYBOOK_Y_SUPERVIVENCIA.md).

---

## 1. Visión General: Qué Has Construido Hasta Ahora

Has unido dos objetivos en un solo proyecto real a **coste 0 €**:
1. **Un producto real útil cada día (`diet-tracker-api` v0.12.0):** app web/PWA **multiusuario privada** en producción 24/7 a coste 0 € donde cada persona tiene su propio perfil de salud (**Diabetes**, **Prediabetes**, **Pérdida de peso** o **Nutrición y macros**), sus propios objetivos diarios (calculados con **Gemini** o ajustados a mano) y su historial aislado. Permite describir comidas en texto natural o foto (**Gemini API** con cadena automática de *fallback*, *guardrail* `is_food` y **reconciliación aritmética determinista** desde ingredientes), **editar el peso en gramos de cada ingrediente** antes y después de guardar (`PATCH /api/v1/meals/{id}`), **exportar informes clínicos en PDF sin dependencias externas** (`GET /api/v1/reports/pdf`, hora local `Europe/Madrid` y texto 100 % legible para médicos u otros LLMs), búsqueda por código de barras (**Open Food Facts**), persistencia dual (**SQLite** en local/`kind` y **PostgreSQL en Neon** vía `DATABASE_URL`), acceso seguro (`Usuario + PIN` con `scrypt` + `INVITE_CODE` + cookie `HttpOnly` HMAC-SHA256 con expiración firmada) y **CD automático a Render** en cada `git push` a `main`.
2. **Una arquitectura DevOps / DevSecOps empresarial en 3 repositorios:**
   - Clúster **Kubernetes (`kind`) de 2 nodos** con aislamiento estricto (`infra` vs `apps`).
   - **ArgoCD** instalado vía Helm en el nodo `infra`.
   - **Helm Chart genérico reutilizable** y endurecido desplegando tu microservicio en el nodo `apps`.
   - **Dockerfile multi-stage *non-root*** con tests automáticos (`pytest`) y escaneo real de seguridad (**Gitleaks** + **Trivy**).

---

## 2. Arquitectura Real Funcionando Hoy en Tu Mac

```mermaid
flowchart TB
    Browser["Tu Navegador / Móvil"]
    Browser -->|"http://localhost:8080"| NP8080["NodePort 30080"]
    Browser -->|"http://localhost:8081"| NP8081["NodePort 30081"]

    subgraph K8s["Clúster Kubernetes local (kind: devops-lab · Docker en OrbStack)"]
        subgraph N1["Nodo 1: devops-lab-control-plane (label: workload=infra · taint: NoSchedule)"]
            NP8080 --> ARGO_SVC["Service: argocd-server"]
            ARGO_SVC --> ARGO_PODS["Pods ArgoCD (5 pods 1/1 Running)<br/>server · repo-server · controller · redis · applicationset"]
        end

        subgraph N2["Nodo 2: devops-lab-worker (label: workload=apps)"]
            NP8081 --> APP_SVC["Service: diet-tracker-api (80 -> 8000)"]
            APP_SVC --> APP_POD["Pod: diet-tracker-api (UID 10001 · RO rootFS)"]
            CM["ConfigMap: diet-tracker-api-config<br/>(límites carbs/IG, DATABASE_PATH)"] -.-> APP_POD
            SEC["Secret: diet-tracker-secrets<br/>(GEMINI_API_KEY)"] -.-> APP_POD
            TMP["Volumen emptyDir: /tmp<br/>(SQLite temporal)"] --- APP_POD
        end
    end

    APP_POD -->|"HTTPS (texto / foto)"| GEM["Gemini API (gemini-2.5-flash)"]
    APP_POD -->|"HTTPS (código barras)"| OFF["Open Food Facts API v2"]
```

### URLs activas ahora mismo
| Servicio | URL local | Dónde corre |
| :--- | :--- | :--- |
| **ArgoCD UI** | `http://localhost:8080` | Nodo `infra` (`devops-lab-control-plane`), namespace `argocd` |
| **Diet Tracker PWA** | `http://localhost:8081/` | Nodo `apps` (`devops-lab-worker`), namespace `apps` |
| **Swagger / OpenAPI** | `http://localhost:8081/docs` | Nodo `apps` (`devops-lab-worker`), namespace `apps` |
| **Healthcheck K8s** | `http://localhost:8081/health` | Nodo `apps` (`devops-lab-worker`), namespace `apps` |

---

## 3. Mapa Completo de los 3 Repositorios y Cada Archivo

Los 3 repositorios viven en `/Users/susanacordobaserrano/devops-lab/` y están publicados en GitHub (rama `main`, sincronizados con `origin/main`).

### Repo 1: `devops-platform-config` — https://github.com/DEVSusana/devops-platform-config
*(Infraestructura, Helm Chart genérico, runners y workflows reutilizables)*
```text
devops-platform-config/
├── README.md
├── .github/
│   ├── dependabot.yml                # Actualización semanal automática de GitHub Actions
│   └── workflows/
│       ├── platform-ci.yml           # CI de IaC: Gitleaks -> helm lint/template -> Trivy Config (0.77.0) + SARIF
│       ├── reusable-python-ci.yml    # Workflow reutilizable: Gitleaks -> Bandit -> pytest -> Docker -> Trivy (SARIF) -> SBOM -> GHCR -> Cosign OIDC
│       └── reusable-ai-review.yml    # Workflow reutilizable: revisión automática de PRs con ai-factory (ref parametrizable)
├── kind/
│   ├── cluster-config.yaml           # Define los 2 nodos (infra + apps) y mapeo de puertos 8080/8081
│   └── create-cluster.sh             # Script idempotente para crear el clúster kind devops-lab
├── argocd/
│   ├── values-infra.yaml             # Values de Helm: fija ArgoCD al nodo infra, NodePort 30080 y networkPolicy=false
│   └── install-argocd.sh             # Instala/actualiza ArgoCD con Helm y muestra usuario y password
├── runners/
│   ├── values-runner-infra.yaml      # Config de ARC fijado al nodo infra (actions-runner:2.323.0 pinneado)
│   └── install-arc.sh                # Script para instalar runners de GitHub Actions dentro de tu nodo infra
└── charts/
    └── generic-microservice/         # Helm Chart REUTILIZABLE (v0.2.0) para cualquier microservicio HTTP/FastAPI
        ├── Chart.yaml                # Metadatos y versión del chart (v0.2.0)
        ├── values.yaml               # Valores por defecto seguros (nodeSelector apps, non-root, RO rootFS, NetworkPolicy, PDB, probes)
        └── templates/
            ├── _helpers.tpl          # Macros reutilizables para nombres y labels estándar K8s
            ├── serviceaccount.yaml   # ServiceAccount sin automontaje de token (mínimo privilegio)
            ├── configmap.yaml        # Inyecta variables no sensibles (.Values.env)
            ├── deployment.yaml       # Deployment endurecido (automount=false, RO rootFS, seccomp) + ConfigMap + Secret opcional + /tmp emptyDir
            ├── networkpolicy.yaml    # NetworkPolicy default-deny (ingreso en containerPort; egreso DNS + 443/5432)
            ├── pdb.yaml              # PodDisruptionBudget opcional para despliegues multi-réplica
            └── service.yaml          # Service ClusterIP o NodePort apuntando al puerto http (8000)
```

### Repo 2: `diet-tracker-api` — https://github.com/DEVSusana/diet-tracker-api
*(Microservicio FastAPI + Gemini + Open Food Facts + PWA)*
```text
diet-tracker-api/
├── README.md
├── .agents/
│   └── factory.json                  # Contrato de stack y reglas para tu orquestador ai-factory
├── .github/workflows/
│   ├── ci.yml                        # Llamador fino (15 líneas) -> usa reusable-python-ci.yml@main
│   └── ai-review.yml                 # Llamador fino para PRs -> usa reusable-ai-review.yml@main
├── Dockerfile                        # Multi-stage reutilizable: builder -> test (pytest) -> runtime (non-root, PORT dinámico)
├── .dockerignore                     # Evita copiar .git, .env, .venv, cachés al contexto de build
├── .env.example                      # Plantilla de variables de entorno (SIN secretos reales)
├── requirements.txt                  # Dependencias de producción (starlette>=1.3.1, psycopg[binary]>=3.2.0 -> 0 CVEs)
├── requirements-dev.txt              # Dependencias de test (pytest)
├── app/
│   ├── auth.py                       # Autenticación opcional por PIN (APP_ACCESS_PIN + cookie HttpOnly HMAC-SHA256)
│   ├── config.py                     # Carga settings desde variables de entorno (Pydantic Settings)
│   ├── models.py                     # Esquemas Pydantic (comidas, análisis IA, alertas, resumen diario, barcode)
│   ├── repositories.py               # Protocol MealRepository (interfaz Clean Architecture para persistencia)
│   ├── database.py                   # SQLiteMealRepository + PostgresMealRepository (auto por DATABASE_URL)
│   ├── main.py                       # Endpoints FastAPI, middleware PIN/CSP/OWASP, validación MIME/5MB y PWA
│   ├── services/
│   │   ├── nutrition.py              # Reglas deterministas: carbs netos, carga glucémica y alerta de pico
│   │   ├── gemini_nutrition.py       # Cliente HTTP a Gemini API (JSON estructurado, reconciliación aritmética y anti-prompt-injection)
│   │   ├── openfoodfacts.py          # Cliente asíncrono a Open Food Facts v2 (sin API key)
│   │   └── pdf_report.py             # Generador PDF 1.4 puro Python (0 dependencias) para informes médicos y LLMs
│   └── static/
│       ├── index.html                # PWA editorial con pantalla de PIN (#pin-gate), exportación PDF y 0 inline JS
│       ├── styles.css                # Sistema de diseño neutro (light/dark), responsive móvil y <select> estilizado
│       ├── app.js                    # Lógica cliente separada (auth, análisis IA, editor de gramos, PATCH pesos, PDF, SW)
│       ├── sw.js                     # Service Worker (v13) para caché de shell e instalabilidad PWA
│       ├── icon.svg                  # Icono vectorial de la PWA
│       └── manifest.json             # Manifiesto PWA instalable en Android
└── tests/
    └── test_api.py                   # Suite completa de tests unitarios, API, PDF, reconciliación y seguridad OWASP
```

### Repo 3: `gitops-harness` — https://github.com/DEVSusana/gitops-harness
*(Orquestación GitOps vigilada por ArgoCD y Documentación)*
```text
gitops-harness/
├── README.md                         # Índice principal del harness
├── .github/
│   ├── dependabot.yml                # Actualización semanal automática de GitHub Actions
│   └── workflows/
│       └── gitops-ci.yml             # CI GitOps: Gitleaks + sintaxis YAML + bloqueo de :latest + Trivy Config (SARIF)
├── argocd/
│   ├── appproject-apps.yaml          # AppProject de mínimo privilegio (restringe repos, namespace apps y recursos)
│   └── diet-tracker-api-dev.yaml     # ArgoCD Multi-Source Application (usa apps-project + PSA restricted en namespace apps)
├── environments/
│   └── dev/
│       └── diet-tracker-api-values.yaml  # Valores de dev con tag SHA inmutable (nunca :latest) y NetworkPolicy activa
└── docs/
    ├── ARCHITECTURE_AND_GUIDE.md     # Esta documentación maestra
    ├── OWASP_SECURITY_AUDIT.md       # Auditoría DevSecOps, Supply Chain y OWASP API Top 10
    └── DEVOPS_PLAYBOOK_Y_SUPERVIVENCIA.md  # Manual didáctico desde cero + averías reales sin IA
```

---

## 4. Cómo Funciona Cada Pieza (Explicado para Entenderlo al 100 %)

### 4.1. Entorno Local (Mac Intel Haswell)
- **Equipo:** iMac 27" 2013 (`Intel Core i5-4670`, 4.ª gen Haswell, 32 GB RAM, `macOS 14.4.1`, `kern.hv_support: 1`).
- **Por qué OrbStack `v1.5.1`:** las versiones `>= 1.6` de OrbStack dejaron de dar soporte a CPUs Intel anteriores a 6.ª gen. La `v1.5.1` usa virtualización por hardware nativa (`Hypervisor.framework`), asigna `4 CPUs` y `~8 GB RAM` a Docker y es **gratuita para uso personal** (cuando acaba el trial de 30 días de funciones Pro, sigue funcionando gratis sin cerrarse). **No actualizar OrbStack.**
- **Por qué binarios precompilados en `/usr/local/bin`:** en macOS 14 Intel Homebrew intentó compilar 15 fórmulas desde código fuente. Bajamos los binarios oficiales `darwin/amd64`:
  - `kubectl` `v1.38.0` · `kind` `v0.33.0` · `helm` `v4.3.3` · `trivy` `0.77.0` · `gitleaks` `8.30.1` · `gh` `2.108.0`.

### 4.2. Aislamiento de los 2 Nodos en Kubernetes (`infra` vs `apps`)
`kind` crea 2 contenedores Docker que simulan 2 máquinas Linux de un clúster Kubernetes:
1. **`devops-lab-control-plane` (Nodo 1 — Infra):**
   - Tiene la etiqueta `workload=infra` y el **taint** automático `node-role.kubernetes.io/control-plane:NoSchedule`.
   - Un **taint** actúa como un "portero": **rechaza** cualquier pod que no lleve una **toleration** explícita.
   - En `devops-platform-config/argocd/values-infra.yaml` pusimos `global.nodeSelector: { workload: infra }` + `global.tolerations` → por eso **todos los pods de ArgoCD caen aquí** y nunca en el nodo de apps.
2. **`devops-lab-worker` (Nodo 2 — Apps):**
   - Tiene la etiqueta `workload=apps` y **no** tiene taint.
   - En `generic-microservice/values.yaml` pusimos `nodeSelector: { workload: apps }` → por eso **todos los microservicios caen exclusivamente aquí**.

### 4.3. Cómo llega tu navegador a los pods (`extraPortMappings` + `NodePort`)
1. `kind/cluster-config.yaml` abre dos puertos en tu Mac (`8080` y `8081`) y los redirige a los puertos `30080` y `30081` del nodo Kubernetes.
2. El Service de **ArgoCD** escucha en `NodePort: 30080` → `http://localhost:8080`.
3. El Service de **`diet-tracker-api`** escucha en `NodePort: 30081` y redirige al puerto `8000` de Uvicorn dentro del pod → `http://localhost:8081`.

### 4.4. Seguridad (DevSecOps) ya aplicada en el proyecto
- **Sin secretos en Git:** `GEMINI_API_KEY` se inyecta con un `Kubernetes Secret` (`diet-tracker-secrets`) referenciado mediante `envFromSecret` en el Helm Chart. Verificado con **`gitleaks`** (`0 leaks`).
- **Cero CVEs `HIGH/CRITICAL` en dependencias Python:** en el primer escaneo, **`trivy image`** detectó 3 CVEs `HIGH` en `starlette 0.41.3` (`CVE-2025-62727`, `CVE-2026-48818`, `CVE-2026-54283`). Se actualizó `requirements.txt` (`starlette 1.10.0`) y el re-escaneo quedó limpio (`0` hallazgos).
- **Contenedor endurecido (Hardening):**
  - `runAsNonRoot: true` con `UID 10001` (nunca corre como `root`).
  - `readOnlyRootFilesystem: true` (un atacante no puede escribir binarios ni modificar ficheros del sistema; solo `/tmp` es escribible mediante un volumen `emptyDir`).
  - `allowPrivilegeEscalation: false` + `capabilities.drop: [ALL]`.
  - `automountServiceAccountToken: false` (el pod no tiene credenciales internas de la API de Kubernetes).
- **Seguridad a nivel de API (OWASP API Top 10):**
  - Validación estricta de MIME (`image/jpeg`, `image/png`, `image/webp`) y límite de `5 MB` en subida de fotos (evita DoS y subida de ficheros maliciosos).
  - Validación regex (`^\d{8,14}$`) en códigos de barras.
  - Escape HTML en la PWA (`escapeHtml`) para evitar XSS.
  - Prompt del sistema en Gemini con validación estricta de rangos numéricos en Pydantic (*clamping*).

### 4.5. Cómo funciona el flujo automático CI/CD + GitOps (Fase 3)

```mermaid
sequenceDiagram
    participant Dev as Tu Mac (git push)
    participant API as diet-tracker-api (GitHub)
    participant PLT as devops-platform-config (Reusable CI)
    participant GHCR as GitHub Container Registry
    participant ARGO as ArgoCD (Nodo infra)
    participant APPS as Kubernetes (Nodo apps)

    Dev->>API: git push a main
    API->>PLT: Llama a reusable-python-ci.yml@main
    PLT->>PLT: 1. Gitleaks (0 secretos)
    PLT->>PLT: 2. docker build --target test (pytest)
    PLT->>PLT: 3. docker build --target runtime (+ etiqueta OCI)
    PLT->>PLT: 4. Trivy (falla si hay CVE HIGH/CRITICAL)
    PLT->>GHCR: 5. Push ghcr.io/devsusana/diet-tracker-api:latest y :<sha>
    ARGO->>PLT: Lee Helm Chart genérico (Source 1)
    ARGO->>ARGO: Lee values de gitops-harness (Source 2)
    ARGO->>APPS: Sincroniza Deployment (Synced + Healthy)
    APPS->>GHCR: Descarga imagen latest en devops-lab-worker
```

- **Por qué `workflow_call` (reusable workflows):** si mañana creas 5 microservicios más, cada uno solo lleva un archivo `ci.yml` de 15 líneas que llama a `DEVSusana/devops-platform-config/.github/workflows/reusable-python-ci.yml@main`. Si mejoras Trivy o añades Sonar en el futuro, **lo cambias en 1 solo sitio** y se aplica a todos tus repos.
- **Por qué la etiqueta OCI `org.opencontainers.image.source`:** vincula automáticamente la imagen en GHCR con el repositorio público `DEVSusana/diet-tracker-api`, permitiendo que `GITHUB_TOKEN` publique sin tokens manuales y que Kubernetes haga `pull` público.
- **Por qué ArgoCD Multi-Source (`diet-tracker-api-dev.yaml`):** ArgoCD junta dos repositorios a la vez sin duplicar nada: el **Helm Chart genérico** de `devops-platform-config` + el archivo de **valores de entorno** de `gitops-harness`. Además tiene `prune: true` y `selfHeal: true` (si alguien borra o modifica un Service o Deployment a mano, ArgoCD lo repara solo).
- **Runner propio en el nodo `infra` (ARC):** el script `devops-platform-config/runners/install-arc.sh` instala Actions Runner Controller fijado al nodo `infra` (`workload=infra`). Cuando quieras que los jobs de GitHub corran dentro de tu clúster en vez de en la nube de GitHub, solo ejecutas `GITHUB_PAT="tu_pat" ./runners/install-arc.sh` y cambias `runs_on: arc-devops-lab` en `ci.yml`.

### 4.6. Cómo funciona Producción 24/7 a Coste 0 € (Fase 5 — Render + Neon + GHCR)

```mermaid
flowchart LR
    Mobile["Android 15 (PWA instalada)<br/>Cookie HttpOnly 30 días"] -->|"HTTPS + PIN"| Render["Render Free Tier<br/>ghcr.io/devsusana/diet-tracker-api:latest<br/>Puerto dinámico ${PORT:-8000}"]
    Render -->|"DATABASE_URL (SSL)"| Neon["Neon PostgreSQL<br/>(Free Tier · Frankfurt)"]
    Render -->|"GEMINI_API_KEY"| Gemini["Gemini API<br/>(gemini-2.5-flash)"]
    Render -->|"Sin API key"| OFF["Open Food Facts v2"]
```

- **Misma imagen Docker para todo:** `Dockerfile` usa `uvicorn ${APP_MODULE} --host 0.0.0.0 --port ${PORT:-${APP_PORT}}`. Así la misma imagen publicada en GHCR sirve sin cambios en **Kubernetes** (`8000`), **Render** (`10000`) o **Hugging Face Spaces** (`7860`, alternativa gratuita que solo duerme tras 48 h).
- **Persistencia dual sin tocar lógica de negocio (Clean Architecture):** `get_meal_repository()` comprueba `DATABASE_URL`:
  - Si empieza por `postgres://` o `postgresql://` → usa `PostgresMealRepository` (`psycopg[binary]`) contra **Neon**.
  - Si está vacía (local / `kind`) → usa `SQLiteMealRepository` en `/tmp/diet_tracker.db`.
  - Puedes comprobar qué motor está activo en `/health` (`"storage": "postgres"` o `"sqlite"`).
- **Seguridad del acceso por PIN (`APP_ACCESS_PIN`):**
  - El middleware protege todas las rutas `/api/v1/*` (salvo `/api/v1/auth/*` y `/health`).
  - El PIN se compara en tiempo constante (`hmac.compare_digest`) y **nunca** se guarda en claro en la cookie: se firma un token determinista **HMAC-SHA256** guardado en cookie `diet_tracker_session` (`HttpOnly`, `SameSite=Lax`, `Secure` automático al detectar `X-Forwarded-Proto: https`, validez 30 días).
  - Al ser determinista a partir de `APP_ACCESS_PIN`, la sesión **sobrevive a los reinicios/*cold starts* de Render** y se invalida automáticamente en todos los dispositivos si cambias `APP_ACCESS_PIN` en Render.
- **Actualización 100 % automática tras un `git push` (CD sin intervención manual):** `reusable-python-ci.yml` incluye el paso final **`Trigger CD Deploy Hook (Render)`** (usando el secreto `RENDER_DEPLOY_HOOK_URL` en GitHub Actions). En cuanto `Gitleaks` + `Bandit SAST` + `14/14 pytest` + `Trivy` + push a GHCR terminan en verde en `main`, GitHub lanza automáticamente un `POST` al Deploy Hook de Render para desplegar la nueva imagen en ~1 minuto.

### 4.8. Arquitectura Multiusuario, Aislamiento BOLA (OWASP API1) y Migraciones Seguras (`v0.6.0`–`v0.8.0`)

- **Cuentas privadas con `scrypt` + `INVITE_CODE` (`app/auth.py`):**
  - Los PINs de usuario nunca se guardan en claro: se hashean con **`hashlib.scrypt`** (parámetros `n=16384, r=8, p=1`) + *salt* aleatorio de 16 bytes (librería estándar de Python, 0 dependencias extra).
  - El registro (`/api/v1/auth/register`) exige `INVITE_CODE` (con *fallback* a `APP_ACCESS_PIN`) para evitar que desconocidos de internet creen cuentas y consuman tu cuota de `GEMINI_API_KEY`.
  - La sesión usa una cookie `HttpOnly` + `SameSite=Lax` + `Secure` firmada con HMAC-SHA256 (`user_id:username:firma`) que sobrevive a los reinicios/*cold starts* de Render.
- **Aislamiento estricto por usuario (OWASP API1 — BOLA):**
  - Todas las operaciones (`create_meal`, `list_meals`, `delete_meal`, `get_daily_summary`, `update_user_goals`) filtran obligatoriamente por `user_id` extraído de la cookie firmada (`DELETE FROM meals WHERE id = %s AND user_id = %s`).
  - Cada usuario tiene su propio `health_profile` (`diabetes`, `prediabetes`, `weight_loss`, `general`) y sus 7 objetivos diarios (calorías, proteína, grasas, fibra, carbs netos, carga glucémica y límite por comida), que **Gemini** puede calcular automáticamente vía `POST /api/v1/profile/suggest-goals` y además se inyectan en el prompt de análisis de comidas.
- **Migraciones automáticas sin pérdida de datos (`app/database.py`):**
  - Al arrancar (`lifespan` → `repo.init()`), el backend ejecuta `CREATE TABLE IF NOT EXISTS` y `ALTER TABLE ... ADD COLUMN IF NOT EXISTS` (PostgreSQL) / `PRAGMA table_info` (SQLite) para añadir nuevas columnas (`user_id`, `health_profile`, `alert_message`, `advice`, `ingredients_json`) sin borrar ninguna comida existente en Neon.
  - La primera cuenta registrada hereda automáticamente las comidas previas con `user_id IS NULL`.
- **Resiliencia con Gemini API (`app/services/gemini_nutrition.py`):**
  - Usa por defecto `gemini-3.1-flash-lite` con **cadena automática de *fallback*** (`gemini-3.1-flash-lite` → `gemini-2.5-flash` → `gemini-2.5-flash-lite` → `gemini-2.0-flash`) si un modelo responde `503`, `429` o `404`.

### 4.9. Hardening OWASP, Informes PDF Clínicos y Precisión Nutricional (`v0.9.0`–`v0.12.0`)

- **Hardening de seguridad (`v0.9.0`):** expiración firmada en cookies de sesión HMAC-SHA256, *rate limiting* dual por IP y usuario contra fuerza bruta/spoofing de `X-Forwarded-For`, validación de *magic bytes* en subidas de fotos y errores `502` sanitizados sin filtrar detalles internos.
- **Exportación a PDF sin dependencias (`v0.10.0`–`v0.11.0`, `app/services/pdf_report.py`):**
  - Endpoint `GET /api/v1/reports/pdf?start_date=...&end_date=...` protegido por usuario (BOLA), con límite máximo de 90 días (OWASP API4) y `Cache-Control: no-store`.
  - PDF 1.4 puro Python (sin `WeasyPrint` ni librerías C) con acentos en español (`WinAnsiEncoding`), hora local `Europe/Madrid`, exclusión del día actual incompleto en medias multi-día y texto 100 % seleccionable para revisión médica o contraste en otros LLMs.
- **Reconciliación aritmética y edición de pesos por ingrediente (`v0.11.0`–`v0.12.0`):**
  - Los totales del plato (gramos, calorías, macros e IG ponderado por carbs netos) se reconcilian deterministamente desde el desglose de ingredientes y se corrige automáticamente el convenio UE/EE.UU. (`carbs_g >= fiber_g`).
  - La PWA permite ajustar el peso (`g`) de cada ingrediente tanto antes de guardar como en comidas ya registradas mediante `PATCH /api/v1/meals/{meal_id}` (con validación BOLA).

### 4.10. Índice de Todas las URLs del Proyecto (Para Estudiar y Consultar)

#### Tus repositorios y pipelines (GitHub)
| Recurso | URL |
| :--- | :--- |
| **Plataforma / Infra / CI reutilizable** | https://github.com/DEVSusana/devops-platform-config |
| **Actions de Plataforma (`platform-ci.yml`)** | https://github.com/DEVSusana/devops-platform-config/actions |
| **Microservicio Diet Tracker (`v0.12.0`)** | https://github.com/DEVSusana/diet-tracker-api |
| **Actions de Diet Tracker (CI → GHCR)** | https://github.com/DEVSusana/diet-tracker-api/actions |
| **Imagen pública en GHCR** | `ghcr.io/devsusana/diet-tracker-api:latest` |
| **GitOps Harness + Documentación** | https://github.com/DEVSusana/gitops-harness |
| **Manual de Arquitectura (este doc)** | https://github.com/DEVSusana/gitops-harness/blob/main/docs/ARCHITECTURE_AND_GUIDE.md |
| **Playbook Didáctico y Supervivencia** | https://github.com/DEVSusana/gitops-harness/blob/main/docs/DEVOPS_PLAYBOOK_Y_SUPERVIVENCIA.md |

#### Servicios Cloud 0 € usados en Producción (Fase 5)
| Servicio | Uso | URL |
| :--- | :--- | :--- |
| **Neon** | PostgreSQL serverless gratuito (`DATABASE_URL`) | https://neon.tech/ |
| **Render** | Hosting Docker gratuito con HTTPS (`Existing Image`) | https://render.com/ |
| **Google AI Studio** | Clave gratuita de Gemini API (`GEMINI_API_KEY`) | https://aistudio.google.com/apikey |
| **Open Food Facts** | Base de datos abierta de códigos de barras | https://world.openfoodfacts.org/ |

#### Repositorios de referencia de Eliezer (El reto original)
| Recurso | URL |
| :--- | :--- |
| **Perfil GitHub** | https://github.com/elioxrome |
| **Clúster K8s + ArgoCD (`kind`)** | https://github.com/elioxrome/argocd-kind-lab/tree/main |
| **Microservicio FastAPI ejemplo** | https://github.com/elioxrome/mc-user-fastapi |
| **Helm Chart genérico** | https://github.com/elioxrome/generic-charts-ms |
| **Configuración de plataforma CI/CD** | https://github.com/elioxrome/eliox-platform-config |
| **Harness GitOps** | https://github.com/elioxrome/eliox-gitops-harness |

---

## 5. Chuleta Maestra de Comandos (Todo lo que Debes Saber)

> **Nota de PATH:** si alguna terminal nueva no encuentra `docker` u `orb`, asegúrate de tener en tu `~/.zshrc`:
> `export PATH="/usr/local/bin:$HOME/.orbstack/bin:$PATH"`

### A. Tu flujo rápido de desarrollo: *"He cambiado código en `diet-tracker-api`, ¿cómo lo actualizo en K8s?"*
```bash
# 1. Pasar tests + construir nueva imagen
docker build --target test -t diet-tracker-api:test /Users/susanacordobaserrano/devops-lab/diet-tracker-api
docker build --target runtime -t diet-tracker-api:dev /Users/susanacordobaserrano/devops-lab/diet-tracker-api

# 2. Subir la imagen nueva al clúster kind local
kind load docker-image diet-tracker-api:dev --name devops-lab

# 3. Reiniciar el pod para que coja la nueva imagen y esperar a que esté listo
kubectl -n apps rollout restart deployment/diet-tracker-api
kubectl -n apps rollout status deployment/diet-tracker-api
```

### B. Comandos de Kubernetes (`kubectl`) — Operación y Debugging
```bash
# Ver los 2 nodos y sus etiquetas de aislamiento (infra vs apps)
kubectl get nodes -L workload

# Ver pods de apps y en QUÉ NODO están corriendo
kubectl get pods -n apps -o wide

# Ver pods de ArgoCD (deben estar en devops-lab-control-plane)
kubectl get pods -n argocd -o wide

# Ver TODOS los pods de todo el clúster
kubectl get pods -A -o wide

# Ver logs en tiempo real de tu microservicio FastAPI (clave para depurar errores)
kubectl logs -n apps -l app.kubernetes.io/instance=diet-tracker-api -f

# Inspeccionar un pod si se queda en Pending, CrashLoopBackOff o ImagePullBackOff
kubectl describe pod -n apps -l app.kubernetes.io/instance=diet-tracker-api

# Ver Services, ConfigMaps y Secrets del namespace apps
kubectl get svc,configmap,secret -n apps

# Crear o actualizar la clave de Gemini como Secret (sin guardarla en Git)
kubectl -n apps create secret generic diet-tracker-secrets \
  --from-literal=GEMINI_API_KEY="TU_GEMINI_API_KEY" \
  --dry-run=client -o yaml | kubectl apply -f -
kubectl -n apps rollout restart deployment/diet-tracker-api

# Recuperar la contraseña inicial de ArgoCD (usuario: admin)
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d && echo
```

### C. Comandos de Helm (`helm`)
```bash
# Validar sintaxis del chart genérico con tus valores de dev
helm lint /Users/susanacordobaserrano/devops-lab/devops-platform-config/charts/generic-microservice \
  -f /Users/susanacordobaserrano/devops-lab/gitops-harness/environments/dev/diet-tracker-api-values.yaml

# Ver el YAML exacto que Helm genera antes de aplicarlo (dry-run visual)
helm template diet-tracker-api /Users/susanacordobaserrano/devops-lab/devops-platform-config/charts/generic-microservice \
  -f /Users/susanacordobaserrano/devops-lab/gitops-harness/environments/dev/diet-tracker-api-values.yaml

# Instalar o actualizar el despliegue con Helm
helm upgrade --install diet-tracker-api /Users/susanacordobaserrano/devops-lab/devops-platform-config/charts/generic-microservice \
  --namespace apps --create-namespace \
  -f /Users/susanacordobaserrano/devops-lab/gitops-harness/environments/dev/diet-tracker-api-values.yaml \
  --wait

# Ver todas las releases de Helm instaladas (ArgoCD y diet-tracker-api)
helm list -A

# Deshacer a la revisión anterior si algo sale mal
helm rollback diet-tracker-api 1 -n apps
```

### D. Comandos de Docker y `kind`
```bash
# Comprobar que Docker (OrbStack) responde
docker info --format 'Server: {{.ServerVersion}} | CPUs: {{.NCPU}} | RAM: {{.MemTotal}}'

# Ver imágenes Docker locales
docker images | grep diet-tracker-api

# Limpiar imágenes huérfanas para liberar espacio
docker image prune -f

# Listar clústeres kind
kind get clusters

# Destruir el clúster por completo y recrearlo limpio desde cero (2 minutos)
kind delete cluster --name devops-lab
/Users/susanacordobaserrano/devops-lab/devops-platform-config/kind/create-cluster.sh
/Users/susanacordobaserrano/devops-lab/devops-platform-config/argocd/install-argocd.sh
```

### E. Comandos DevSecOps (`gitleaks` y `trivy`)
```bash
# Escanear secretos en un repositorio
gitleaks detect --source /Users/susanacordobaserrano/devops-lab/diet-tracker-api

# Escanear vulnerabilidades HIGH y CRITICAL en las librerías Python de la imagen Docker
trivy image --severity HIGH,CRITICAL --ignore-unfixed --pkg-types library diet-tracker-api:dev

# Escanear la imagen completa (OS Debian + librerías Python)
trivy image --severity HIGH,CRITICAL --ignore-unfixed diet-tracker-api:dev

# Auditar configuraciones inseguras en Dockerfile y Helm Chart (misconfigurations K8s)
trivy config /Users/susanacordobaserrano/devops-lab/diet-tracker-api
trivy config /Users/susanacordobaserrano/devops-lab/devops-platform-config/charts/generic-microservice
```

### F. Comandos de GitHub Actions, GHCR y ArgoCD (`gh` + `kubectl`)
```bash
# Ver las últimas ejecuciones de CI en GitHub Actions
gh run list -R DEVSusana/diet-tracker-api --limit 5

# Seguir en directo la última ejecución de CI
gh run watch -R DEVSusana/diet-tracker-api

# Ver SOLO los logs de los pasos que fallaron en un run concreto
gh run view <RUN_ID> -R DEVSusana/diet-tracker-api --log-failed

# Ver estado de la aplicación GitOps en ArgoCD (debe salir Synced y Healthy)
kubectl -n argocd get application diet-tracker-api-dev

# Forzar refresco inmediato en ArgoCD tras cambiar algo en GitHub
kubectl -n argocd annotate application diet-tracker-api-dev argocd.argoproj.io/refresh=hard --overwrite

# Comprobar qué imagen exacta (de GHCR) y en qué nodo corre tu app
kubectl -n apps get pods -o 'custom-columns=NAME:.metadata.name,STATUS:.status.phase,NODE:.spec.nodeName,IMAGE:.spec.containers[0].image'

# (Opcional) Instalar el runner self-hosted de GitHub Actions dentro de tu nodo infra
GITHUB_PAT="ghp_tu_token_con_scope_repo" /Users/susanacordobaserrano/devops-lab/devops-platform-config/runners/install-arc.sh
```

### G. Comandos de Git de los 3 Repositorios Locales
```bash
# Ver el estado y últimos commits de los 3 repos
for repo in devops-platform-config diet-tracker-api gitops-harness; do
  echo "=== $repo ==="
  git -C "/Users/susanacordobaserrano/devops-lab/$repo" status -s
  git -C "/Users/susanacordobaserrano/devops-lab/$repo" log -3 --oneline
done
```

---

## 6. Estado del Proyecto y Hoja de Ruta

- [x] **Fase 0 — Entorno local:** `OrbStack v1.5.1`, `docker`, `kind`, `kubectl`, `helm`, `trivy`, `gitleaks`, `gh`.
- [x] **Fase 1 — Infraestructura K8s + ArgoCD:** 3 repositorios en `/Users/susanacordobaserrano/devops-lab/`, clúster `kind` de 2 nodos (`infra` / `apps`) y **ArgoCD** en `http://localhost:8080`.
- [x] **Fase 2 — Producto real + Docker + Helm + DevSecOps local:**
  - `diet-tracker-api` `v0.2.0` (análisis por lenguaje natural y foto con Gemini, alertas de pico glucémico, Open Food Facts, PWA con diseño editorial del portfolio, 8/8 tests `pytest`).
  - `Dockerfile` multi-stage *non-root* + 0 leaks (`gitleaks`) + 0 CVEs `HIGH/CRITICAL` en Python (`trivy`).
  - Helm Chart genérico endurecido desplegado en `devops-lab-worker` (`http://localhost:8081`).
- [x] **Fase 3 — CI en Nodo `infra` + CD GitOps real con ArgoCD:**
  - Los 3 repositorios públicos publicados en GitHub (`DEVSusana/devops-platform-config`, `DEVSusana/diet-tracker-api`, `DEVSusana/gitops-harness`).
  - Workflows reutilizables (`workflow_call`) en `devops-platform-config/.github/workflows/` (`reusable-python-ci.yml` con Gitleaks + `pytest` + Docker + Trivy + GHCR, y `reusable-ai-review.yml` con `ai-factory pr-review`).
  - Imagen `ghcr.io/devsusana/diet-tracker-api:latest` publicada automáticamente en **GHCR**.
  - Manifiesto Multi-Source de **ArgoCD** (`gitops-harness/argocd/diet-tracker-api-dev.yaml`) sincronizado (`Synced` + `Healthy`) desplegando desde GHCR al nodo `apps`.
  - Script y values de **Actions Runner Controller (ARC)** (`devops-platform-config/runners/`) listos para ejecutar los jobs de CI en el nodo `infra` cuando quieras activar tu `GITHUB_PAT`.
- [x] **Fase 4 — DevSecOps completo + Job de IA + Pentesting (OWASP API Top 10):**
  - Integrado **Bandit SAST** (`sast_bandit`, `-ll -ii`) en el workflow reutilizable `devops-platform-config/.github/workflows/reusable-python-ci.yml` junto a **Gitleaks**, **Trivy** y **`ai-factory pr-review`**.
  - Auditoría práctica **OWASP API Top 10 (2023)** sobre `diet-tracker-api`: añadidos rate limiting anti fuerza bruta en `/api/v1/auth/login` (`429 Too Many Requests`, API2/API4) y protección con PIN de `/docs`, `/redoc` y `/openapi.json` en producción (API9), con 12/12 tests `pytest` en verde.
  - Informe completo en [OWASP_SECURITY_AUDIT.md](./OWASP_SECURITY_AUDIT.md) y diagrama visual `arquitectura-devops.png` en la raíz de `gitops-harness`.
- [x] **Fase 5 — Despliegue 24/7 a coste 0 € (Producción real en Android 15):**
  - Añadido `PostgresMealRepository` (`psycopg[binary]`) activado automáticamente por `DATABASE_URL` (**Neon PostgreSQL Free Tier**), manteniendo SQLite en local/`kind`.
  - Añadido puerto dinámico (`${PORT:-${APP_PORT}}`) en el `Dockerfile` para compatibilidad con Render, Kubernetes y Hugging Face Spaces.
  - Añadida protección por **PIN personal (`APP_ACCESS_PIN`)** con cookie `HttpOnly` firmada por HMAC-SHA256, pantalla de bloqueo `#pin-gate`, cache-busting (`?v=0.3.1`) y `Cache-Control: no-cache` en `/` y `/sw.js`.
  - Desplegado en **Render Free Tier** desde `ghcr.io/devsusana/diet-tracker-api:latest` con HTTPS automático y listo como PWA en Android 15.

---

## 7. Registro de Progreso

| Fecha | Fase | Hito alcanzado |
| :--- | :--- | :--- |
| 2026-12-17 | Fase 0 | Instalados `OrbStack v1.5.1` (Docker `25.0.5`), `kind`, `kubectl`, `helm`, `trivy`, `gitleaks` y `gh`. |
| 2026-12-17 | Fase 1 | Creados los 3 repositorios en `/Users/susanacordobaserrano/devops-lab/`, levantado clúster `kind` de 2 nodos (`infra` + `apps`) y desplegado **ArgoCD** en `http://localhost:8080`. |
| 2026-12-17 | Fase 2 | Construido `diet-tracker-api v0.2.0` (Gemini texto/foto + alertas de pico glucémico + Open Food Facts + PWA editorial + 8 tests), remediados 3 CVEs `HIGH` con Trivy, creado Helm Chart genérico con `envFromSecret` y desplegado en el nodo `apps` (`http://localhost:8081`). |
| 2026-12-17 | Fase 3 | Publicados los 3 repos en GitHub, workflows reutilizables (`workflow_call`) en verde publicando `ghcr.io/devsusana/diet-tracker-api:latest`, ArgoCD Multi-Source en estado `Synced` + `Healthy` desplegando desde GHCR al nodo `apps`, y config de ARC runner lista para el nodo `infra`. |
| 2026-12-18 | Fase 3+ | Corregido `reusable-ai-review.yml` (evaluación de `GEMINI_API_KEY` vía `env:` en shell) y añadido `platform-ci.yml` en `devops-platform-config` (`Gitleaks` + `helm lint` + `trivy config` en verde en 13 s). |
| 2026-12-20 | Fase 5 | Publicado `diet-tracker-api v0.3.1` con PostgreSQL (`DATABASE_URL` en Neon), puerto dinámico `${PORT:-8000}`, PIN personal (`APP_ACCESS_PIN` + cookie `HttpOnly` HMAC-SHA256), 10/10 tests, cache-busting PWA y despliegue 24/7 en **Render Free Tier** con HTTPS. |
| 2026-12-20 | Fase 4 | Añadido **Bandit SAST** al CI reutilizable, remediados hallazgos OWASP API2/API4 (rate limiting en login), API9 (protección de `/docs` y `/openapi.json` con PIN) y Bandit `B108` (`tempfile.gettempdir()`) en `diet-tracker-api v0.4.0` (12/12 tests), redactado `OWASP_SECURITY_AUDIT.md` y generado `arquitectura-devops.png`. |
| 2026-12-20 | Producto `v0.5.1` | Añadido seguimiento completo de calorías, proteína, grasas, fibra y selector de fecha en `diet-tracker-api`, con objetivos personalizados orientados a saciedad y prediabetes (`1750 kcal`, `110 g` proteína, `30 g` fibra, `115 g` carbs netos), publicado en GHCR. |
| 2026-12-20 | Resiliencia `v0.5.2` | Cambiado modelo por defecto a `gemini-3.1-flash-lite` y añadida cadena automática de *fallback* ante errores `503`/`429`/`404` de Gemini. |
| 2026-12-21 | CD + UX `v0.6.1` | Conectado **CD automático a Render** (`RENDER_DEPLOY_HOOK_URL` en `reusable-python-ci.yml`), detalle desplegable de comidas con alertas/ingredientes persistidos en Neon, etiquetas en español, semáforos independientes de glucemia y calorías, y fix de icono calendario en modo oscuro. |
| 2026-12-21 | Multiusuario `v0.8.0` | Evolución a app **multiusuario privada** (`Usuario + PIN` con `scrypt`, `INVITE_CODE`, aislamiento OWASP API1 BOLA), perfiles de salud por persona (`diabetes`, `prediabetes`, `weight_loss`, `general`), asistente **Gemini de objetivos personalizados** (`/api/v1/profile/suggest-goals`), botón `Objetivos` en barra superior y 14/14 tests en verde con CD automático a Render. |
| 2026-12-22 | Hardening DevSecOps `v0.9.0` | Auditoría integral y remediación de brechas DevSecOps: expiración `exp` firmada en cookie de sesión, rate limiting dual IP/usuario con `X-Forwarded-For` anti-spoofing, validación de *magic bytes* en fotos y saneamiento de errores `502` (18 tests); Trivy `0.77.0` + subida **SARIF** a GitHub Code Scanning + **SBOM CycloneDX** + firma **Cosign OIDC**; Helm Chart `v0.2.0` con `NetworkPolicy` y `PodDisruptionBudget`; `AppProject` dedicado (`apps-project`) + Pod Security Admission `restricted` + CI en `gitops-harness` bloqueando `:latest` + Dependabot en los 3 repositorios. |
| 2026-12-21 | Guardrail IA `v0.8.1` | Añadido *guardrail* `is_food` en `gemini_nutrition.py` (y eliminados ejemplos concretos del *system prompt*) para rechazar con `400` entradas no alimentarias (pasos, preguntas, fotos ajenas) sin alucinar platos (15/15 tests en verde). |

---

## 8. Decisiones de Escala y Mejoras Futuras (De Coste 0 € a Escala Empresarial)

Decisiones conscientes tomadas para mantener **coste 0 € y simplicidad operativa** hoy, junto con cómo evolucionaría cada pieza si el sistema escalara a miles de usuarios o múltiples réplicas en Kubernetes:

| Área | Implementación actual (Coste 0 €) | Evolución a escala empresarial |
| :--- | :--- | :--- |
| **Migraciones de BD** | Migraciones idempotentes en arranque (`CREATE TABLE IF NOT EXISTS` + `ALTER TABLE ... ADD COLUMN IF NOT EXISTS`). | Versionado formal de esquema y *rollbacks* con **Alembic**. |
| **Rate Limiting y Conexiones BD** | `LoginRateLimiter` en memoria del proceso y conexión directa `psycopg` a Neon por petición. | Estado distribuido en **Redis** (para múltiples réplicas) + pool de conexiones con **`psycopg_pool`**. |
| **Observabilidad** | Logs estándar de Uvicorn + probe `/health` (versión y motor de almacenamiento). | Logs estructurados en **JSON**, métricas **Prometheus (`/metrics`)**, dashboards en **Grafana** y trazas OpenTelemetry. |
| **Runners CI en K8s (`infra`)** | Manifiestos de **Actions Runner Controller (ARC)** preparados en `devops-platform-config/runners/` y CI ejecutándose en `ubuntu-latest`. | Activar ARC con `GITHUB_PAT` y cambiar `runs_on: arc-devops-lab` para ejecutar los jobs dentro del nodo `infra` del clúster. |
| **Revisión IA en PRs** | Workflow reutilizable `reusable-ai-review.yml` conectado en `diet-tracker-api`. | Configurar `GEMINI_API_KEY` como secret en GitHub Actions y validar `ai-factory pr-review` en Pull Requests reales. |
