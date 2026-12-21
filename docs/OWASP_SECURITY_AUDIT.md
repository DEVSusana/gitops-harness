# Auditoría de Seguridad DevSecOps & OWASP API Top 10 (2023)

Informe práctico de seguridad aplicada sobre **`diet-tracker-api` (`v0.8.0`)**, el Helm Chart genérico de **`devops-platform-config`** y la arquitectura GitOps de **`gitops-harness`**.

---

## 1. Controles Automatizados en CI/CD (Shift-Left Security)

| Capa | Herramienta | Dónde corre | Qué bloquea |
| :--- | :--- | :--- | :--- |
| **Secretos en Git** | **Gitleaks** | `reusable-python-ci.yml` + `platform-ci.yml` | Cualquier API key, token o credencial en el código o historial Git. |
| **SAST (Código Python)** | **Bandit** (`-ll -ii`) | `reusable-python-ci.yml` (`sast_bandit`) | Inyección SQL/comandos, `eval/exec`, criptografía débil, deserialización insegura. |
| **SCA (Dependencias)** | **Trivy Image** | `reusable-python-ci.yml` | CVEs `HIGH` y `CRITICAL` con parche disponible en librerías Python. |
| **IaC / Kubernetes** | **Helm Lint + Trivy Config** | `platform-ci.yml` | Plantillas Helm rotas y misconfigurations `HIGH/CRITICAL` en K8s. |
| **Revisión IA de PR** | **`ai-factory pr-review`** | `reusable-ai-review.yml` | Regresiones de arquitectura, seguridad y pruebas en Pull Requests. |

---

## 2. Evaluación OWASP API Security Top 10 (2023)

| Código OWASP | Riesgo | Estado | Control / Evidencia en `diet-tracker-api` |
| :--- | :--- | :--- | :--- |
| **API1:2023** | Broken Object Level Authorization (BOLA) | **Mitigado y verificado (`v0.7.0`)** | Arquitectura multiusuario con aislamiento estricto por `user_id` en todas las consultas (`WHERE id = %s AND user_id = %s`), verificado con el test automático `test_multiuser_bola_isolation_and_personalized_goals`. |
| **API2:2023** | Broken Authentication | **Hallazgo remediado (`v0.4.0`–`v0.7.0`)** | PIN hasheado con **`scrypt` + salt aleatorio**, registro cerrado con `INVITE_CODE`, cookie `HttpOnly` + `SameSite=Lax` + `Secure` firmada con **HMAC-SHA256**, comparación constante (`hmac.compare_digest`) y **rate limiting** de 5 fallos / 5 min por IP (`429 Too Many Requests`) en login y registro. |
| **API3:2023** | Broken Object Property Level Authorization | Mitigado | Esquemas Pydantic estrictos (`MealCreate`, `MealAnalyzeRequest`, `PinLoginRequest`) con rangos numéricos y `Literal` cerrados. |
| **API4:2023** | Unrestricted Resource Consumption | **Hallazgo remediado (`v0.4.0`)** | Límite de subida de fotos `5 MB` (`413`), longitud máxima de texto `400` chars, validación MIME (`image/jpeg`, `image/png`, `image/webp`) y rate limiting en `/api/v1/auth/login`. |
| **API5:2023** | Broken Function Level Authorization | Mitigado | Middleware centralizado protege todo `/api/v1/*` excepto `/api/v1/auth/*`. |
| **API6:2023** | Unrestricted Access to Sensitive Business Flows | Mitigado | Endpoints costosos de IA (`/api/v1/meals/analyze*`) bloqueados tras PIN personal para evitar abuso de cuota de `GEMINI_API_KEY`. |
| **API7:2023** | Server-Side Request Forgery (SSRF) | Mitigado | Los únicos destinos salientes están fijados en código (`generativelanguage.googleapis.com` y `world.openfoodfacts.org`); el parámetro `barcode` valida estrictamente `^\d{8,14}$`. |
| **API8:2023** | Security Misconfiguration | Mitigado | Cabeceras `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, CSP estricta sin `unsafe-inline`, contenedor *non-root* (`UID 10001`), `readOnlyRootFilesystem: true`, `capabilities.drop: [ALL]`, `automountServiceAccountToken: false`. |
| **API9:2023** | Improper Inventory Management | **Hallazgo remediado (`v0.4.0`)** | `/docs`, `/redoc` y `/openapi.json` quedan protegidos con `401` cuando `APP_ACCESS_PIN` está activo en producción, evitando enumeración de endpoints por atacantes externos. |
| **API10:2023** | Unsafe Consumption of APIs | Mitigado | Respuestas de Gemini y Open Food Facts se parsean con validación estricta y *clamping* numérico; la decisión de alerta glucémica es 100 % determinista en backend (`nutrition.py`). |

---

## 3. Hallazgos Reales Detectados y Remediados

1. **3 CVEs `HIGH` en `starlette 0.41.3`** (`CVE-2025-62727`, `CVE-2026-48818`, `CVE-2026-54283`) detectados por `trivy image` en Fase 2 → remediados actualizando `requirements.txt` (`starlette>=1.3.1`), verificado con `0` hallazgos `HIGH/CRITICAL`.
2. **Fuerza bruta sobre `APP_ACCESS_PIN` (OWASP API2 / API4)** detectado en auditoría de Fase 4 → remediado con `LoginRateLimiter` en `app/auth.py` (máximo 5 fallos / 300 s por IP respetando `X-Forwarded-For`, respuesta `429` + cabecera `Retry-After`) y cubierto por `test_login_rate_limit_blocks_pin_brute_force`.
3. **Exposición pública de Swagger / OpenAPI en producción (OWASP API9)** detectado en auditoría de Fase 4 → remediado exigiendo sesión autenticada en `/docs`, `/redoc` y `/openapi.json` cuando `APP_ACCESS_PIN` está activo, y cubierto por `test_openapi_docs_protected_when_pin_enabled`.
4. **Uso inseguro de ruta temporal fija `/tmp` (`Bandit B108` / CWE-377)** detectado automáticamente al activar el job `sast_bandit` en el CI reutilizable (`app/config.py`) → remediado usando `tempfile.gettempdir()` sin supresiones `# nosec` (`e4cb11d`, 0 hallazgos en 948 líneas).
5. **Cero secretos filtrados en el historial Git** → verificado continuamente por `Gitleaks` en los 3 repositorios.
