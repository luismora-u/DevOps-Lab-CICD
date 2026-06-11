# Documento Técnico — Laboratorio DevOps: CI/CD con Seguridad y Monitoreo

**Asignatura:** Fundamentos DevOps — Unidad 3
**Estudiante:** Luis Mora
**Programa:** Maestría en Ingeniería de Software — Universidad de La Sabana

---

## 1. Descripción del flujo CI/CD

El laboratorio implementa dos pipelines complementarios sobre una aplicación web
**Spring Boot** (servicio de Registraduría) cuyo código está alojado en GitHub.

### Integración Continua (CI) — GitHub Actions
En cada `push` o `pull_request`, el workflow `ci.yml`:
1. **Build & Test:** `mvn clean verify` compila y ejecuta 15 pruebas (unitarias, de
   integración con H2/Mockito y de sistema con REST).
2. **Cobertura:** JaCoCo genera el reporte y **falla el build si baja del 80%**
   (actualmente ~90%).
3. **Snyk:** escanea las dependencias en busca de vulnerabilidades conocidas (CVE).
4. **SonarQube:** análisis estático (bugs, *code smells*, *security hotspots*, cobertura).

Configurando el job como *required status check*, GitHub **bloquea los merges** a `main`
cuando el pipeline falla.

### Entrega Continua (CD) — Jenkins
El `Jenkinsfile` define las etapas: *Checkout → Build & Test → SonarQube → Snyk →
Docker Build → Deploy a Kubernetes → Rollout status*. Jenkins construye la imagen Docker
y aplica los manifiestos al clúster, verificando que el despliegue quede saludable.

---

## 2. Herramientas utilizadas y justificación

| Herramienta | Rol | Por qué |
|-------------|-----|---------|
| **GitHub Actions** | CI | Nativo del repo, sin servidores que mantener; *gating* de PRs. |
| **Jenkins** | CD | Control fino del despliegue y de credenciales; estándar de la industria. |
| **SonarQube** | SAST | Calidad y seguridad del código propio; mide deuda técnica y cobertura. |
| **Snyk** | SCA | Las dependencias son el mayor vector de riesgo; Snyk prioriza por severidad. |
| **Docker** | Empaquetado | Imagen reproducible e inmutable (multi-stage, usuario no root). |
| **Kubernetes** | Orquestación | Réplicas, *self-healing*, probes de salud y escalado declarativo. |
| **Prometheus** | Métricas | *Pull* sobre `/actuator/prometheus`; estándar *cloud-native* (CNCF). |
| **Grafana** | Dashboards | Visualización y alertas sobre las métricas recolectadas. |

---

## 3. Seguridad

- **SonarQube (SAST):** ejecutado con `mvn sonar:sonar`; consume el reporte JaCoCo XML
  para reportar cobertura. Revisa bugs, vulnerabilidades y *security hotspots*.
- **Snyk (SCA):** `snyk test` sobre `pom.xml`; identifica dependencias vulnerables y
  sugiere versiones de remediación.
- **Buenas prácticas aplicadas:** imagen con **usuario no root**, manejo de errores HTTP
  (400 en vez de 500 ante entradas inválidas), secretos fuera del control de versiones
  (*secrets* de GitHub / credenciales de Jenkins), *healthchecks* y límites de recursos.

> Los hallazgos concretos se documentan en [`informe-seguridad.md`](informe-seguridad.md).

---

## 4. Monitoreo

La aplicación expone métricas con **Spring Boot Actuator + Micrometer** en
`/actuator/prometheus`. **Prometheus** las recolecta cada 15 s y **Grafana** las visualiza
en un dashboard provisionado automáticamente con:

- **CPU** del proceso y del sistema (`process_cpu_usage`, `system_cpu_usage`).
- **Memoria JVM** por área (`jvm_memory_used_bytes`).
- **Peticiones HTTP/s** por URI y estado (`http_server_requests_seconds_count`).
- **Hilos vivos** y **estado UP** de la aplicación.

En Kubernetes, el estado de los *pods* se observa con `kubectl get pods`; las anotaciones
`prometheus.io/scrape` permiten el descubrimiento automático de los pods.

---

## 5. Evidencias

Ver carpeta [`capturas/`](capturas/) y la lista en
[`GUIA-EJECUCION.md`](GUIA-EJECUCION.md): pipeline CI en verde, *targets* de Prometheus,
dashboard de Grafana, panel de SonarQube, reporte de Snyk, pipeline de Jenkins y pods
en ejecución.

---

## 6. Reflexión sobre eficiencia operativa

La separación CI/CD reduce el ciclo de retroalimentación: el desarrollador detecta fallos
de calidad y seguridad **antes** de integrar, evitando que lleguen a producción. La
automatización elimina pasos manuales propensos a error (build, pruebas, escaneo, despliegue)
y los hace **reproducibles**. El monitoreo cierra el ciclo: permite observar el
comportamiento real (CPU, memoria, latencia, errores) y reaccionar con datos, no con
suposiciones. La contenerización y Kubernetes aportan **resiliencia** (auto-recuperación,
réplicas) y **escalabilidad** sin cambios de código. En conjunto, estas prácticas mejoran
la eficiencia operativa al acortar el *lead time*, reducir el *change failure rate* y
acelerar el *mean time to recovery* — métricas centrales del enfoque DevOps (DORA).
