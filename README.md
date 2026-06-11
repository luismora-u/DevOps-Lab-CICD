# Laboratorio DevOps — Pipeline CI/CD con Seguridad y Monitoreo

Implementación de un **pipeline CI/CD completo** que integra **seguridad** (SonarQube + Snyk)
y **monitoreo** (Prometheus + Grafana), desplegando una aplicación **Spring Boot** en
**Kubernetes**. Corresponde a la **Actividad 1 (Laboratorio técnico)** de la Unidad 3 de
*Fundamentos DevOps* — Maestría en Ingeniería de Software, Universidad de La Sabana.

> **Autor (individual):** ver [`integrantes.txt`](integrantes.txt).
> La aplicación reutiliza el servicio de **Registraduría** desarrollado en *Testing y
> Validación de Software* (app Spring Boot con arquitectura limpia).

---

## 1. Herramientas y justificación

| Categoría | Herramienta | Justificación |
|-----------|-------------|---------------|
| CI | **GitHub Actions** | Integración continua nativa del repositorio; corre build, pruebas y escaneos en cada push/PR. |
| CD | **Jenkins** | Orquesta el despliegue (build → análisis → imagen → Kubernetes) en un servidor controlado. |
| Seguridad (SAST) | **SonarQube** | Análisis estático de código: bugs, code smells, cobertura, *security hotspots*. |
| Seguridad (SCA) | **Snyk** | Detección de vulnerabilidades en dependencias (CVE) con severidad y remediación. |
| Contenedores | **Docker** | Empaqueta la app en una imagen reproducible (multi-stage). |
| Orquestación | **Kubernetes** | Despliegue declarativo, réplicas, probes de salud y escalado. |
| Métricas | **Prometheus** | Recolecta métricas vía `/actuator/prometheus` (Micrometer). |
| Visualización | **Grafana** | Dashboards de CPU, memoria, peticiones HTTP y estado de la app. |

---

## 2. Estructura del repositorio

```
DevOps-Lab-CICD/
├── app/                          # Aplicación Spring Boot (objeto del laboratorio)
│   ├── src/ ...                   # código + pruebas (15 tests, JaCoCo >= 80%)
│   ├── src/main/resources/application.properties   # Actuator + Prometheus
│   ├── Dockerfile                 # imagen multi-stage
│   └── pom.xml                    # + actuator, micrometer-prometheus, sonar
├── .github/workflows/ci.yml      # CI: build, test, cobertura, Snyk, SonarQube
├── Jenkinsfile                   # CD: build -> Sonar -> Snyk -> Docker -> K8s
├── docker-compose.yml            # Jenkins, SonarQube, Prometheus, Grafana, app
├── monitoring/
│   ├── prometheus/prometheus.yml
│   └── grafana/provisioning/      # datasource + dashboard auto-provisionados
├── k8s/
│   ├── namespace.yaml
│   ├── deployment.yaml            # réplicas, recursos, liveness/readiness
│   └── service.yaml               # NodePort 30080
└── docs/
    ├── documento-tecnico.md       # documento de entrega
    ├── GUIA-EJECUCION.md          # paso a paso + dónde tomar capturas
    └── informe-seguridad.md       # plantilla del informe (Sonar/Snyk)
```

---

## 3. Flujo CI/CD

```
                 push / PR
  Desarrollador ───────────►  GitHub Actions (CI)
                               ├─ mvn clean verify (build + 15 pruebas)
                               ├─ JaCoCo (cobertura ≥ 80%)
                               ├─ Snyk (vulnerabilidades de dependencias)
                               └─ SonarQube (análisis estático)

  Jenkins (CD)  ─────────────►  build & test ─► SonarQube ─► Snyk
                               ─► docker build ─► kubectl apply (Kubernetes)
                               ─► rollout status

  Kubernetes ──► Pods (app) ──/actuator/prometheus──► Prometheus ──► Grafana
```

- **CI (GitHub Actions):** verifica calidad y seguridad en cada cambio. Configurable como
  *required status check* para **bloquear merges**.
- **CD (Jenkins):** construye la imagen y despliega en el clúster.
- **Monitoreo:** Prometheus hace *scraping* de las métricas de la app y Grafana las visualiza.

---

## 4. Puesta en marcha rápida

Requisitos: **Docker Desktop** (con Kubernetes habilitado para la parte de K8s).

```bash
# 1) Monitoreo (app + Prometheus + Grafana)
docker compose up -d --build app prometheus grafana
#   App:        http://localhost:8080        (POST /register)
#   Métricas:   http://localhost:8080/actuator/prometheus
#   Prometheus: http://localhost:9090        (Status > Targets)
#   Grafana:    http://localhost:3000        (admin/admin) -> dashboard "Registraduria"

# 2) Seguridad (SonarQube)
docker compose up -d sonarqube
#   SonarQube:  http://localhost:9000        (admin/admin)

# 3) CD (Jenkins)
docker compose up -d jenkins
#   Jenkins:    http://localhost:8081
```

Despliegue en Kubernetes (Docker Desktop):

```bash
docker build -t registraduria-app:1.0.0 ./app
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl -n devops-lab get pods,svc
#   App vía NodePort: http://localhost:30080
```

> El paso a paso detallado (incluyendo **dónde tomar las capturas** que pide la rúbrica)
> está en [`docs/GUIA-EJECUCION.md`](docs/GUIA-EJECUCION.md).

---

## 5. Entregables y evidencias

| Entregable (rúbrica) | Ubicación |
|----------------------|-----------|
| Código fuente | `app/` |
| CI (`ci.yml`) | `.github/workflows/ci.yml` |
| CD (`Jenkinsfile`) | `Jenkinsfile` |
| Archivos de despliegue Kubernetes | `k8s/` |
| Configuración de seguridad | `pom.xml` (Sonar) + pipelines (Snyk) |
| Configuración de monitoreo | `monitoring/` + `application.properties` |
| Documento técnico | `docs/documento-tecnico.md` |
| Informe de seguridad | `docs/informe-seguridad.md` |
| Capturas (pipeline, Grafana, Sonar/Snyk) | `docs/capturas/` (las agregas tú) |

---

## 6. Notas

- Las credenciales (tokens de Snyk/Sonar) **no** se versionan: se configuran como *secrets*
  de GitHub (`SNYK_TOKEN`, `SONAR_TOKEN`, `SONAR_HOST_URL`) y como credenciales de Jenkins.
- La app expone métricas estándar de JVM/HTTP; el estado de *pods* se observa con
  `kubectl get pods` y, para dashboards de clúster, con `kube-state-metrics` (opcional).
