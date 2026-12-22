# Auditoría de Seguridad DevSecOps & OWASP API Top 10 (2023)

Informe práctico de seguridad aplicada sobre **`diet-tracker-api` (`v0.9.0`)**, el Helm Chart genérico (`v0.2.0`) de **`devops-platform-config`** y la arquitectura GitOps de **`gitops-harness`**.

---

## 1. Controles Automatizados en CI/CD y Supply Chain (Shift-Left Security)

| Capa | Herramienta | Dónde corre | Qué bloquea / genera |
| :--- | :--- | :--- | :--- |
| **Secretos en Git** | **Gitleaks** | `reusable-python-ci.yml` + `platform-ci.yml` + `gitops-ci.yml` | Cualquier API key, token o credencial en código o historial Git en los **3 repositorios**. |
| **SAST (Código Python)** | **Bandit** (`1.8.3`, `-ll -ii`) | `reusable-python-ci.yml` (`sast_bandit`) | Inyección SQL/comandos, `eval/exec`, criptografía débil, deserialización insegura. |
| **SCA & Contenedor** | **Trivy Image** (`0.77.0`) | `reusable-python-ci.yml` | Sube **SARIF** (`os,library`) a GitHub Code Scanning y bloquea CVEs `HIGH/CRITICAL` con parche en librerías Python (`--exit-code 1`). |
| **SBOM (Supply Chain)** | **Trivy CycloneDX** | `reusable-python-ci.yml` | Genera y publica el SBOM (`<service>-sbom.cdx.json`) como artefacto de CI en cada build. |
| **Firma de Imágenes** | **Cosign (Sigstore OIDC)** | `reusable-python-ci.yml` | Firma sin claves (*keyless OIDC*) el **digest SHA-256** publicado en GHCR. |
| **IaC / Kubernetes / GitOps** | **Helm Lint + Trivy Config (`0.77.0`)** | `platform-ci.yml` + `gitops-ci.yml` | Plantillas Helm rotas, misconfigurations `HIGH/CRITICAL` (con reporte SARIF) y **bloqueo de tags mutables `:latest`** en `gitops-harness/environments/`. |
| **Actualización de Dependencias** | **Dependabot** | `.github/dependabot.yml` (3 repos) | PRs semanales automáticos para `pip`, `docker` y `github-actions`. |
| **Revisión IA de PR** | **`ai-factory pr-review`** | `reusable-ai-review.yml` | Regresiones de arquitectura, seguridad y pruebas en Pull Requests (con `ai_factory_ref` parametrizable). |

---

## 2. Seguridad de Clúster Kubernetes y GitOps

| Control | Implementación | Archivo |
| :--- | :--- | :--- |
| **Pod Security Standards (`Restricted`)** | Namespace `apps` etiquetado con `pod-security.kubernetes.io/enforce: restricted`, `audit: restricted` y `warn: restricted` vía ArgoCD `managedNamespaceMetadata`. | `gitops-harness/argocd/diet-tracker-api-dev.yaml` |
| **Aislamiento de Red (`NetworkPolicy`)** | `NetworkPolicy` *default-deny* activada por defecto en el Helm Chart: solo permite ingreso en `containerPort` y egreso a DNS (`53`), HTTPS (`443`) y PostgreSQL (`5432`). | `devops-platform-config/charts/generic-microservice/templates/networkpolicy.yaml` |
| **Mínimo Privilegio en ArgoCD** | `AppProject` dedicado (`apps-project`) restringido a los 2 repositorios autorizados, al namespace `apps` y a la lista blanca de recursos permitidos (abandona `project: default`). | `gitops-harness/argocd/appproject-apps.yaml` |
| **Inmutabilidad GitOps** | Despliegue fijado a tag SHA inmutable (`pullPolicy: IfNotPresent`) y gate en `gitops-ci.yml` que rechaza `tag: latest`. | `gitops-harness/environments/dev/diet-tracker-api-values.yaml` |
| **Hardening de Pod / Contenedor** | `runAsNonRoot: true` (`UID 10001`), `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, `capabilities.drop: [ALL]`, `seccompProfile: RuntimeDefault`, `automountServiceAccountToken: false` (en ServiceAccount y Pod) y `PodDisruptionBudget` opcional. | `devops-platform-config/charts/generic-microservice/templates/deployment.yaml` |

---

## 3. Evaluación OWASP API Security Top 10 (2023)

| Código OWASP | Riesgo | Estado | Control / Evidencia en `diet-tracker-api` |
| :--- | :--- | :--- | :--- |
| **API1:2023** | Broken Object Level Authorization (BOLA) | **Mitigado y verificado (`v0.7.0`)** | Arquitectura multiusuario con aislamiento estricto por `user_id` en todas las consultas (`WHERE id = %s AND user_id = %s`), verificado con `test_multiuser_bola_isolation_and_personalized_goals`. |
| **API2:2023** | Broken Authentication | **Endurecido (`v0.9.0`)** | PIN hasheado con **`scrypt` + salt aleatorio**, registro cerrado con `INVITE_CODE`, cookie `HttpOnly` + `SameSite=Lax` + `Secure` firmada con **HMAC-SHA256 incluyendo expiración `exp` validada en servidor** (`user_id:username:exp:sig`), comparación constante (`hmac.compare_digest`), extracción anti-spoofing de `X-Forwarded-For` (último *hop* del proxy) y **rate limiting dual por IP y por usuario** (`429 Too Many Requests`). |
| **API3:2023** | Broken Object Property Level Authorization | Mitigado | Esquemas Pydantic estrictos (`MealCreate`, `MealAnalyzeRequest`, `UserRegisterRequest`, `UserLoginRequest`) con rangos numéricos y `Literal` cerrados. |
| **API4:2023** | Unrestricted Resource Consumption | **Endurecido (`v0.9.0`)** | Límite de subida de fotos `5 MB` (`413`), longitud máxima de texto `400` chars, validación combinada de **MIME + *magic bytes* binarios** (JPEG/PNG/WebP) y rate limiting dual en login/registro. |
| **API5:2023** | Broken Function Level Authorization | Mitigado | Middleware centralizado protege todo `/api/v1/*` excepto `/api/v1/auth/*`. |
| **API6:2023** | Unrestricted Access to Sensitive Business Flows | Mitigado | Endpoints costosos de IA (`/api/v1/meals/analyze*`, `/api/v1/profile/suggest-goals`) bloqueados tras sesión autenticada para evitar abuso de cuota de `GEMINI_API_KEY`. |
| **API7:2023** | Server-Side Request Forgery (SSRF) | Mitigado | Destinos salientes fijados en código (`generativelanguage.googleapis.com` y `world.openfoodfacts.org`); `barcode` valida estrictamente `^\d{8,14}$`. |
| **API8:2023** | Security Misconfiguration | **Endurecido (`v0.9.0`)** | Cabeceras `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, CSP estricta sin `unsafe-inline`, respuestas `502` saneadas sin fuga de trazas/excepciones internas, contenedor *non-root* + `readOnlyRootFilesystem` + `NetworkPolicy` + PSA `restricted`. |
| **API9:2023** | Improper Inventory Management | **Mitigado (`v0.4.0`)** | `/docs`, `/redoc` y `/openapi.json` quedan protegidos con `401` cuando la autenticación está activa en producción. |
| **API10:2023** | Unsafe Consumption of APIs | Mitigado | Respuestas de Gemini y Open Food Facts se parsean con validación estricta, guardrail `is_food` y *clamping* numérico; la decisión de alerta glucémica es 100 % determinista en backend (`nutrition.py`). |

---

## 4. Hallazgos Reales Detectados y Remediados

1. **3 CVEs `HIGH` en `starlette 0.41.3`** (`CVE-2025-62727`, `CVE-2026-48818`, `CVE-2026-54283`) detectados por `trivy image` → remediados actualizando `requirements.txt` (`starlette>=1.3.1`), verificado con `0` hallazgos `HIGH/CRITICAL`.
2. **Fuerza bruta sobre login y bypass por `X-Forwarded-For` (OWASP API2 / API4)** → remediado en `v0.4.0` y endurecido en `v0.9.0` en `app/auth.py` y `app/main.py`: `get_client_ip()` usa el último *hop* de `X-Forwarded-For` (añadido por el proxy) y `auth_login` aplica rate limiting dual por `ip` y por `username`, cubierto por `test_login_rate_limit_blocks_xff_spoofing_and_distributed_ip_brute_force`.
3. **Cookie de sesión sin expiración firmada en servidor (OWASP API2)** → remediado en `v0.9.0`: el token HMAC incluye timestamp `exp` validado en `parse_user_session_cookie()`, cubierto por `test_expired_session_cookie_is_rejected`.
4. **Validación de foto solo por `Content-Type` y fuga de `{exc}` en errores `502` (OWASP API4 / API8)** → remediados en `v0.9.0`: verificación de *magic bytes* binarios (JPEG/PNG/WebP) y saneamiento de respuestas `502` (logging interno + mensaje genérico), cubiertos por `test_analyze_photo_rejects_spoofed_content_type_invalid_magic_bytes` y `test_gemini_502_does_not_leak_internal_exception_details`.
5. **Exposición pública de Swagger / OpenAPI en producción (OWASP API9)** → remediado exigiendo sesión autenticada en `/docs`, `/redoc` y `/openapi.json`.
6. **Uso inseguro de ruta temporal fija `/tmp` (`Bandit B108` / CWE-377)** → remediado usando `tempfile.gettempdir()` sin supresiones `# nosec`.
7. **Brechas de Supply Chain y Kubernetes (`:latest`, sin SARIF/SBOM/Cosign, sin `NetworkPolicy`, `project: default` en ArgoCD, `gitops-harness` sin CI)** → remediadas en `2026-12-22`: Trivy `0.77.0` + SARIF + CycloneDX SBOM + Cosign OIDC, `gitops-ci.yml` con bloqueo de `:latest`, `NetworkPolicy` + `PodDisruptionBudget` en `generic-microservice v0.2.0`, `AppProject` dedicado (`apps-project`), PSA `restricted` en namespace `apps` y Dependabot en los 3 repositorios.
8. **Cero secretos filtrados en el historial Git** → verificado continuamente por `Gitleaks` en los 3 repositorios.
