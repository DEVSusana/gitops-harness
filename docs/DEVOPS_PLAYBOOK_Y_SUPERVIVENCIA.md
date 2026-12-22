# Manual Didáctico de DevOps y Guía de Supervivencia (Sin IA)

> **Para quién es esta guía:** para entender **desde cero** cada pieza que tienes montada en `/Users/susanacordobaserrano/devops-lab/` y poder **diagnosticar y arreglar cualquier fallo por tu cuenta**, sin internet ni asistencia de IA.

---

## Capítulo 1 — Fundamentos Desde Cero (Con Analogías de Desarrollo)

Si vienes de desarrollo (Android/Kotlin), ya conoces la mayoría de estos conceptos con otro nombre:

### 1.1. Docker (Contenedores)
| Concepto | Qué es en palabras llanas | Analogía de desarrollo |
| :--- | :--- | :--- |
| **`Dockerfile`** | Receta paso a paso para empaquetar tu código + Python + librerías. | Como tu `build.gradle.kts`. |
| **Imagen Docker** (`diet-tracker-api:dev`) | El paquete inmutable generado por `docker build`. No corre todavía, solo es la "plantilla". | Como un **`.apk` / `.aab`** compilado (o una **clase**). |
| **Contenedor** | Una imagen **en ejecución** (un proceso Linux aislado con su propio sistema de archivos y red). | Como una **instancia** de esa app corriendo en un móvil. |
| **Multi-stage build** | Un `Dockerfile` con varias fases (`builder`, `test`, `runtime`). Las herramientas pesadas de compilar/testear se quedan atrás y **no entran** en la imagen final. | Como separar `testImplementation` de la APK de *release* minificada con R8. |
| **Registry** (GHCR, Docker Hub, Artifactory) | Almacén remoto donde subes y descargas imágenes Docker versionadas. | Como Maven Central / Google Play para artefactos. |
| **OrbStack** | La máquina virtual Linux ultraligera en tu Mac que ejecuta el motor de Docker (macOS no es Linux, así que Docker necesita un kernel Linux dentro de una VM). | Como el emulador Android, pero para contenedores Linux. |

### 1.2. Kubernetes (`kind` + `kubectl`)
Kubernetes es un **orquestador**: tú le dices *qué estado deseas* (ej: *"quiero 1 réplica de `diet-tracker-api` corriendo en el nodo `apps` con máximo 256 MB de RAM"*) y él vigila constantemente para mantenerlo así. Si el proceso muere, lo revive solo.

| Objeto K8s | Qué hace exactamente | Dónde lo tienes hoy |
| :--- | :--- | :--- |
| **Cluster** | El conjunto completo de máquinas (nodos) gobernadas por Kubernetes. | `devops-lab` (creado con `kind`). |
| **Node (Nodo)** | Cada máquina (física, VM o contenedor `kind`) donde corren cargas. | 2 nodos: `devops-lab-control-plane` (`infra`) y `devops-lab-worker` (`apps`). |
| **Namespace** | Carpeta lógica para aislar recursos dentro del mismo clúster. | `argocd` (ArgoCD) y `apps` (`diet-tracker-api`). |
| **Pod** | La unidad mínima ejecutable en K8s. Envuelve uno o más contenedores y les da una IP interna. **Los pods son efímeros**: pueden morir y recrearse con otro nombre/IP. | `diet-tracker-api-xxxx` en namespace `apps`. |
| **Deployment** | El "jefe" que vigila los Pods. Asegura que siempre haya `replicas: 1`, gestiona actualizaciones sin caída (*rolling update*) y permite volver atrás (*rollback*). | `deployment/diet-tracker-api`. |
| **Service** | Una IP y puerto **fijos** delante de los Pods. Aunque el Pod muera y nazca con otra IP, el Service siempre redirige el tráfico al Pod sano. | `service/diet-tracker-api` (`NodePort 30081 -> 80 -> 8000`). |
| **ConfigMap** | Diccionario clave-valor para configuración **NO sensible** (límites de carbohidratos, nombre de la app). | `diet-tracker-api-config`. |
| **Secret** | Igual que un ConfigMap, pero pensado para datos **sensibles** (API keys, contraseñas). Nunca se sube a Git en texto plano. | `diet-tracker-secrets` (`GEMINI_API_KEY`). |
| **Label** | Etiqueta libre `clave=valor` pegada a nodos o pods para agruparlos y filtrarlos. | `workload=infra` y `workload=apps`. |
| **nodeSelector** | Regla en un Pod: *"solo quiero ejecutarse en nodos que tengan esta Label"*. | `nodeSelector: { workload: apps }`. |
| **Taint y Toleration** | **Taint** (en el nodo): *"repelo todos los pods salvo que tengan permiso"*. **Toleration** (en el pod): *"tengo permiso para entrar en nodos con ese taint"*. | El nodo `infra` tiene taint `NoSchedule`; solo ArgoCD tiene toleration para entrar. |
| **Probes (Liveness / Readiness)** | Chequeos HTTP periódicos a `/health`. **Readiness**: ¿ya puede recibir tráfico? **Liveness**: ¿sigue vivo o debo reiniciarlo? | Configuradas en `deployment.yaml` contra `/health`. |

### 1.3. Helm (Plantillas reutilizables)
Escribir YAML de Kubernetes a mano para cada microservicio duplica cientos de líneas. **Helm** es un gestor de plantillas:
- **Chart (`generic-microservice`):** la plantilla genérica reutilizable (`templates/deployment.yaml`, `service.yaml`, etc.).
- **Values (`diet-tracker-api-values.yaml`):** los parámetros concretos de una app (nombre de imagen, puerto, variables de entorno).
- **Release:** una instalación concreta del Chart + Values en el clúster (ej. `helm list -A` muestra `argocd` y `diet-tracker-api`).

### 1.4. GitOps y ArgoCD (CI vs CD desacoplados)
- **CI (Integración Continua — GitHub Actions):** se dispara cuando haces `git push` o PR. Pasa tests, escanea vulnerabilidades (Trivy/Gitleaks), revisa código con IA (`ai-factory`), construye la imagen Docker y la sube al Registry.
- **CD (Despliegue Continuo — ArgoCD):** en vez de que GitHub Actions se conecte a tu clúster a empujar cambios (*push*), **ArgoCD vive dentro del clúster** y vigila tu repo `gitops-harness` (*pull*). Cuando detecta que el tag de imagen cambió en Git, sincroniza el clúster automáticamente. Si alguien toca algo a mano en K8s, ArgoCD detecta el desvío (*OutOfSync*).

---

## Capítulo 2 — Anatomía Línea a Línea de TU Infraestructura

### 2.1. Cómo se aíslan tus 2 nodos (`devops-platform-config/kind/cluster-config.yaml`)
```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: devops-lab
nodes:
  - role: control-plane          # Nodo 1: cerebro de K8s + herramientas de infraestructura
    labels:
      workload: infra            # Etiqueta para dirigir ArgoCD/runners aquí
    extraPortMappings:
      - containerPort: 30080     # Puerto interno NodePort dentro del clúster
        hostPort: 8080           # Puerto que abres en tu Mac: http://localhost:8080
      - containerPort: 30081     # Puerto interno NodePort de diet-tracker-api
        hostPort: 8081           # Puerto que abres en tu Mac: http://localhost:8081

  - role: worker                 # Nodo 2: máquina dedicada solo a aplicaciones
    labels:
      workload: apps             # Etiqueta que exige el Helm Chart generic-microservice
```
**Por qué funciona el aislamiento:** cuando `kind` crea un `control-plane` + un `worker`, automáticamente pone el taint `node-role.kubernetes.io/control-plane:NoSchedule` al Nodo 1.
- Si despliegas una app normal → el taint la expulsa del Nodo 1, y además `nodeSelector: workload=apps` la obliga a ir al Nodo 2 (`devops-lab-worker`).
- Si despliegas ArgoCD → `argocd/values-infra.yaml` declara `nodeSelector: workload=infra` **y** `tolerations` para `control-plane:NoSchedule` → todos sus pods aterrizan en el Nodo 1 (`devops-lab-control-plane`).

### 2.2. Tu `Dockerfile` multi-stage (`diet-tracker-api/Dockerfile`)
1. **Etapa `builder`:** instala `requirements.txt` dentro de `/install`.
2. **Etapa `test`:** copia `/install`, añade `pytest` (`requirements-dev.txt`), copia `app/` y `tests/`, y ejecuta `python -m pytest -v`. Si falla 1 solo test, el build se detiene con error.
3. **Etapa `runtime` (imagen final):**
   - Empieza desde una imagen limpia `python:3.12-slim` (sin `pytest`, sin `tests/`, sin compiladores).
   - Crea un usuario sin privilegios `appuser` (`UID 10001`) y ejecuta `USER 10001:10001`.
   - Arranca `uvicorn app.main:app --host 0.0.0.0 --port 8000` (`0.0.0.0` es obligatorio en Docker; si usaras `127.0.0.1` nadie fuera del contenedor podría conectarse).

### 2.3. Tu Helm Chart endurecido (`devops-platform-config/charts/generic-microservice/templates/deployment.yaml`)
Cada bloque de seguridad tiene un motivo real (oro puro en entrevistas DevSecOps):
- `automountServiceAccountToken: false`: aunque alguien comprometiera la app, no podría robar el token de Kubernetes montado por defecto en `/var/run/secrets/...`.
- `runAsNonRoot: true` + `runAsUser: 10001`: Kubernetes rechaza arrancar la imagen si alguien la construyó como `root`.
- `readOnlyRootFilesystem: true`: todo el disco del contenedor es **solo lectura**. Si un atacante logra ejecutar código, no puede descargar un binario malicioso ni alterar el código Python.
- `volumeMounts: /tmp` (`emptyDir: {}`): como SQLite necesita escribir `diet_tracker.db`, abrimos **únicamente** `/tmp` como disco temporal en memoria/disco del pod.
- `allowPrivilegeEscalation: false` + `capabilities.drop: [ALL]`: elimina privilegios del kernel Linux que una API web jamás necesita.
- `resources.requests` / `limits`: reserva mínima garantizada (`50m` CPU, `64Mi` RAM) y techo máximo (`250m` CPU, `256Mi` RAM) para evitar que un fallo de memoria tumbe el nodo entero.

### 2.4. Tu Microservicio limpio (`diet-tracker-api/app/`)
```text
Petición HTTP -> main.py (middleware CSP/OWASP + validación)
                   ├── Depends(get_meal_repository) -> repositories.py (Protocol) -> database.py (SQLite)
                   ├── services/gemini_nutrition.py (texto/foto -> JSON estructurado)
                   ├── services/nutrition.py (reglas puras deterministas de pico de glucosa)
                   ├── services/openfoodfacts.py (código de barras -> nutrientes/100g)
                   └── static/ (index.html + styles.css + app.js + sw.js + manifest.json + icon.svg)
```

---

## Capítulo 3 — Viaje Completo de una Petición (End-to-End)

Cuando abres `http://localhost:8081/`, escribes *"me he comido un bocadillo de jamón con pan cristal"* y pulsas **Analizar comida**:

1. Tu navegador ejecuta `fetch('/api/v1/meals/analyze', { method: 'POST', ... })` desde `/static/app.js`.
2. El tráfico entra por **`localhost:8081`** en tu Mac → `kind` lo redirige al **`NodePort 30081`** del clúster.
3. El **Service `diet-tracker-api`** (namespace `apps`) reenvía el paquete al **Pod `diet-tracker-api-xxxx`** en el nodo **`devops-lab-worker`**, puerto **`8000`**.
4. **Uvicorn + FastAPI** (`main.py`) pasa la petición por:
   - Middleware de seguridad (`X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Content-Security-Policy`).
   - Validación Pydantic (`MealAnalyzeRequest`: longitud 2–400 caracteres).
   - `Depends(get_meal_repository)` consulta cuánto margen diario de carbohidratos te queda hoy en `/tmp/diet_tracker.db`.
5. `gemini_nutrition.py` lee `GEMINI_API_KEY` de las variables de entorno (inyectada desde el **Kubernetes Secret `diet-tracker-secrets`**) y llama por HTTPS a `gemini-2.5-flash` pidiendo JSON estructurado.
6. `nutrition.py` aplica tus **reglas deterministas** (carbs netos, carga glucémica, alerta roja si `IG >= 70` y `netos >= 20g`, o si `CG >= 20`, o si superas tu límite diario).
7. La respuesta JSON vuelve a `app.js`, que pinta el banner rojo de alerta, el desglose de ingredientes y el botón **Guardar esta comida**.

---

## Capítulo 4 — Guía de Supervivencia: "Algo Se Rompió y NO Tengo IA"

### El método de diagnóstico en 4 pasos (siempre en este orden)
No adivines nunca: sigue la cadena **de abajo hacia arriba**:

```bash
# PASO 1: ¿Está vivo Docker (OrbStack)?
docker info --format 'Server: {{.ServerVersion}}'

# PASO 2: ¿Están vivos y Ready los 2 nodos de Kubernetes?
kubectl get nodes -L workload

# PASO 3: ¿Cómo están los pods? (Busca STATUS distinto de Running o READY 0/1)
kubectl get pods -A -o wide

# PASO 4: Si un pod está mal, lee DOS cosas siempre:
# 4a) Eventos de Kubernetes (por qué no arranca o no se programa)
kubectl describe pod <NOMBRE_DEL_POD> -n <NAMESPACE>
# 4b) Logs de la aplicación dentro del contenedor (errores de Python/arranque)
kubectl logs <NOMBRE_DEL_POD> -n <NAMESPACE> --previous   # (--previous si acaba de crashear)
```

---

### Los 10 Fallos Más Comunes (Síntoma → Causa → Solución Exacta)

#### Fallo 1: `Cannot connect to the Docker daemon` o `command not found: docker`
- **Causa:** OrbStack está cerrado o tu terminal no tiene `~/.orbstack/bin` en el `PATH`.
- **Solución:**
  1. Abre **OrbStack.app** desde Aplicaciones / Spotlight y espera 5 segundos.
  2. Exporta el PATH: `export PATH="/usr/local/bin:$HOME/.orbstack/bin:$PATH"`.
  3. Verifica con `docker ps`.

#### Fallo 2: `http://localhost:8081` o `http://localhost:8080` da *"No se puede conectar"*
- **Diagnóstico:**
  ```bash
  kubectl get pods -n apps -o wide
  kubectl get svc -n apps
  ```
- **Causas posibles y solución:**
  - El pod no está `1/1 Running` → pasa a Fallo 3, 4 o 5.
  - El Service no es `NodePort` con puerto `30081` → vuelve a aplicar Helm con `-f .../diet-tracker-api-values.yaml`.
  - Si reiniciaste el Mac, espera ~20 s tras abrir OrbStack a que arranquen los contenedores `devops-lab-control-plane` y `devops-lab-worker` (`docker ps` te dirá si están `Up`).

#### Fallo 3: El Pod se queda atascado en `Pending`
- **Diagnóstico:** `kubectl describe pod <POD> -n apps` y mira la sección **`Events:`** al final.
- **Causas típicas:**
  - `0/2 nodes are available: 1 node(s) had untolerated taint, 1 node(s) didn't match Pod's node affinity/selector`: la etiqueta `workload=apps` no coincide o el nodo `devops-lab-worker` está `NotReady`.
  - `Insufficient cpu / memory`: bajaste la RAM de OrbStack o pusiste `requests` demasiado altos.

#### Fallo 4: El Pod falla con `ImagePullBackOff` o `ErrImagePull`
- **Causa:** Kubernetes intenta descargar `diet-tracker-api:dev` de internet (Docker Hub) porque esa imagen solo existe en tu Docker local y olvidaste cargarla en `kind`, o `imagePullPolicy` está en `Always`.
- **Solución:**
  ```bash
  kind load docker-image diet-tracker-api:dev --name devops-lab
  kubectl -n apps rollout restart deployment/diet-tracker-api
  ```
  *(Y verifica en `diet-tracker-api-values.yaml` que `pullPolicy: IfNotPresent`).*

#### Fallo 5: El Pod entra en `CrashLoopBackOff` o `Error`
- **Causa:** El proceso Python (`uvicorn`) arrancó y murió con excepción.
- **Diagnóstico:**
  ```bash
  kubectl logs -n apps -l app.kubernetes.io/instance=diet-tracker-api --tail=50
  ```
- **Errores frecuentes aquí:**
  - `Read-only file system`: intentaste escribir un archivo fuera de `/tmp` (recuerda que tenemos `readOnlyRootFilesystem: true`).
  - `ModuleNotFoundError`: añadiste una librería en Python y olvidaste meterla en `requirements.txt` y hacer `docker build`.
  - `SyntaxError` / error de configuración: corre `docker build --target test ...` antes de desplegar para cazarlo antes de que llegue a K8s.

#### Fallo 6: La web carga, pero al analizar comida dice `503: GEMINI_API_KEY no está configurada`
- **Causa:** Falta el Kubernetes Secret `diet-tracker-secrets` en el namespace `apps`, o lo creaste pero no reiniciaste el pod (las variables de entorno de un Secret solo se leen al arrancar el pod).
- **Solución:**
  ```bash
  kubectl -n apps get secret diet-tracker-secrets   # Comprueba si existe
  kubectl -n apps create secret generic diet-tracker-secrets \
    --from-literal=GEMINI_API_KEY="TU_CLAVE" \
    --dry-run=client -o yaml | kubectl apply -f -
  kubectl -n apps rollout restart deployment/diet-tracker-api
  ```

#### Fallo 7: Cambié código o diseño en `diet-tracker-api`, pero en `http://localhost:8081` sale lo viejo
- **Causa (dos posibles):**
  1. Faltó uno de los 3 pasos: `docker build` → `kind load docker-image` → `kubectl rollout restart`.
  2. Caché del **Service Worker (`sw.js`)** o del navegador: recarga forzada (`Cmd + Shift + R`) o en DevTools → *Application → Service Workers → Unregister*.

#### Fallo 8: `helm upgrade` falla con error de plantilla YAML
- **Diagnóstico:** renderiza el YAML localmente sin tocar el clúster para ver la línea exacta que falla:
  ```bash
  helm lint /Users/susanacordobaserrano/devops-lab/devops-platform-config/charts/generic-microservice \
    -f /Users/susanacordobaserrano/devops-lab/gitops-harness/environments/dev/diet-tracker-api-values.yaml
  helm template diet-tracker-api /Users/susanacordobaserrano/devops-lab/devops-platform-config/charts/generic-microservice \
    -f /Users/susanacordobaserrano/devops-lab/gitops-harness/environments/dev/diet-tracker-api-values.yaml --debug
  ```

#### Fallo 9: `trivy` detecta un CVE `HIGH` o `CRITICAL`
- **Cómo leer la tabla de Trivy:**
  - Columna `Library`: qué paquete está afectado (ej. `starlette`).
  - Columna `Installed Version`: versión actual.
  - Columna `Fixed Version`: versión mínima donde está corregido (ej. `1.3.1`).
- **Solución:** sube la versión en `requirements.txt` a `>= Fixed Version`, reconstruye con `docker build --target test` + `runtime` y vuelve a ejecutar `trivy image`.

#### Fallo 10: "He tocado demasiadas cosas y quiero empezar limpio de cero"
Como **todo está definido como código (IaC)** en tus repos, reconstruir el clúster entero te lleva ~2 minutos:
```bash
kind delete cluster --name devops-lab
/Users/susanacordobaserrano/devops-lab/devops-platform-config/kind/create-cluster.sh
/Users/susanacordobaserrano/devops-lab/devops-platform-config/argocd/install-argocd.sh
kind load docker-image diet-tracker-api:dev --name devops-lab
helm upgrade --install diet-tracker-api /Users/susanacordobaserrano/devops-lab/devops-platform-config/charts/generic-microservice \
  --namespace apps --create-namespace \
  -f /Users/susanacordobaserrano/devops-lab/gitops-harness/environments/dev/diet-tracker-api-values.yaml --wait
# Y volver a crear tu Secret de GEMINI_API_KEY (Fallo 6)
```

#### Fallo 11: ArgoCD se queda en `Sync=Unknown` con `lookup argocd-repo-server / argocd-redis: i/o timeout`
- **Causa real que vivimos en Fase 3:** las versiones recientes del chart `argo/argo-cd` crean por defecto `NetworkPolicy` restrictivas (`global.networkPolicy.create: true`), y `kindnet` las aplica bloqueando el tráfico DNS UDP 53 de los pods de ArgoCD hacia CoreDNS.
- **Diagnóstico:**
  ```bash
  kubectl get networkpolicies -A
  kubectl -n argocd logs argocd-application-controller-0 --tail=20
  ```
- **Solución:** mantener `global.networkPolicy.create: false` en `devops-platform-config/argocd/values-infra.yaml`, re-ejecutar `./argocd/install-argocd.sh` y forzar refresco:
  ```bash
  kubectl -n argocd annotate application diet-tracker-api-dev argocd.argoproj.io/refresh=hard --overwrite
  ```

#### Fallo 12: GitHub Actions falla en `0s` con *"This run likely failed because of a workflow file issue"*
- **Causa real que vivimos en `reusable-ai-review.yml`:** GitHub Actions prohíbe leer el contexto `secrets` dentro de una condición `if:` a nivel de paso (`if: secrets.GEMINI_API_KEY != ''`).
- **Solución:** pasar el secreto por `env:` y comprobarlo en shell dentro de `run:`:
  ```yaml
  env:
    GEMINI_API_KEY: ${{ secrets.GEMINI_API_KEY }}
  run: |
    if [ -z "${GEMINI_API_KEY:-}" ]; then exit 0; fi
  ```

#### Fallo 13: Tras desplegar cambios en la PWA se ven elementos `hidden` o datos `undefined` en el móvil
- **Causas reales que vivimos en Fase 5:**
  1. En CSS, una regla de clase con `display: flex` (como `.container`) tiene más especificidad que el atributo HTML `hidden`, impidiendo que el elemento se oculte.
  2. Chrome móvil y el Service Worker pueden mezclar un `index.html` nuevo con `styles.css` / `app.js` antiguos cacheados.
- **Solución aplicada:**
  1. Añadir la regla global `[hidden] { display: none !important; }` en `styles.css`.
  2. Versionar los assets estáticos en `index.html` (`/static/styles.css?v=0.8.0`, `/static/app.js?v=0.8.0`), subir `CACHE_NAME` en `sw.js` y servir `/` y `/sw.js` con `Cache-Control: no-cache`.

#### Fallo 14: El icono nativo de `<input type="date">` se queda negro en modo oscuro
- **Causa real que vivimos en `v0.6.0`:** poner `color-scheme: dark` ya hace que Chrome pinte el icono del calendario en blanco; añadir además `filter: invert(0.85)` produce una **doble inversión** y lo vuelve a poner negro.
- **Solución:** usar únicamente `color-scheme: dark;` en `[data-theme="dark"] .date-input` sin `filter: invert`.

#### Fallo 15: La API externa de IA (Gemini) devuelve `503 Service Unavailable` puntual
- **Causa real que vivimos en `v0.5.2`:** saturación temporal en un modelo concreto (`gemini-2.5-flash`) en los servidores de Google.
- **Solución (patrón de resiliencia):** implementar una **cadena automática de *fallback* entre modelos** (`gemini-3.1-flash-lite` → `gemini-2.5-flash` → `gemini-2.5-flash-lite` → `gemini-2.0-flash`) que reintenta con el siguiente modelo ante `503`, `429` o `404`.

#### Fallo 16: El LLM alucina un plato inventado cuando el usuario escribe algo que no es comida
- **Causa real que vivimos en `v0.8.0`:** forzar `responseMimeType: "application/json"` con un esquema obligatorio de comida (sin vía de escape) y con un ejemplo concreto dentro del *system prompt* provoca que el modelo invente una comida ante entradas como *"he dado 10.000 pasos"*.
- **Solución (guardrail de IA en `v0.8.1`):** añadir el campo `"is_food": true | false` al contrato JSON y usar *placeholders* neutros en el *system prompt*; si `is_food` es `false`, el backend lanza `NotFoodInputError` (`400`) y muestra un aviso limpio sin crear ningún plato.

---

## Capítulo 5 — Cómo Defender Esto en una Entrevista DevOps / DevSecOps

Si te preguntan *"¿qué experiencia práctica tienes en DevOps/DevSecOps?"*, puedes explicar este proyecto con total seguridad:

1. **Arquitectura multi-repo empresarial:** *"Separé el proyecto en 3 repositorios: código del microservicio (`diet-tracker-api`), plataforma reutilizable (`devops-platform-config` con clúster `kind`, Helm Chart genérico y workflows reutilizables) y orquestación GitOps (`gitops-harness`)."*
2. **Aislamiento de cargas en Kubernetes:** *"Monté un clúster de 2 nodos separando `infra` y `apps` mediante labels, taints (`NoSchedule`), tolerations y `nodeSelector`, asegurando que ArgoCD y los runners no compitan con las apps."*
3. **Shift-Left Security real:** *"Construí un `Dockerfile` multi-stage con tests integrados y usuario *non-root* (`UID 10001`), endurecí el Helm Chart con `readOnlyRootFilesystem: true`, `capabilities.drop: [ALL]` y Secrets inyectados por `envFromSecret`, escaneé con Gitleaks y Trivy —donde detecté y remedié 3 CVEs `HIGH` en `starlette`— y añadí cabeceras OWASP con CSP estricta sin `unsafe-inline`."*
4. **Resolución real de problemas de infraestructura:** *"Documenté cada decisión (como incompatibilidades de virtualización en CPUs Intel Haswell o configuración de almacenamiento `/tmp` efímero con rootFS de solo lectura) para garantizar reproducibilidad total en 2 minutos."*
