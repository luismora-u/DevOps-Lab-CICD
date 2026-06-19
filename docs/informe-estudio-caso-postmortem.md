# Informe: Estudio de Caso — Enfoque Estratégico

**Actividad 2 (Individual) · Fundamentos DevOps — Unidad 3**
**Estudiante:** Luis Mora
**Programa:** Maestría en Ingeniería de Software — Universidad de La Sabana
**Caso analizado:** Pipeline CI/CD del laboratorio `DevOps-Lab-CICD` (aplicación *Registraduría*, Spring Boot)

---

## 1. Contexto del caso

Se implementó un pipeline CI/CD completo para una aplicación Spring Boot (*Registraduría*),
integrando **GitHub Actions** (CI), **Jenkins** (CD), **SonarQube** y **Snyk** (seguridad), y
**Prometheus + Grafana** (monitoreo), con despliegue en **Kubernetes**. La suite de pruebas (15
casos: unitarios, de integración con H2/Mockito y de sistema con REST) alcanza una cobertura de
líneas cercana al **90 %**, y el *quality gate* de JaCoCo bloquea cualquier build con cobertura
inferior al 80 %. Este informe documenta un incidente de despliegue y su análisis post-mortem, y
proyecta la evolución del enfoque hacia MLOps.

## 2. Simulación de incidente

Durante un despliegue rutinario a través de Jenkins (`registraduria:1.0.x`), se ejecutó una prueba
de carga (30 peticiones `POST /register` concurrentes) sobre los dos *pods* del *deployment*.
Pocos segundos después, Grafana mostró que `jvm_memory_used_bytes` escalaba hasta el **límite de
512 Mi** definido en el manifiesto; Kubernetes marcó los contenedores como **OOMKilled** y los
reinició. La *liveness probe* falló de forma intermitente y los *pods* entraron en
**CrashLoopBackOff**. La etapa *rollout status* del `Jenkinsfile` agotó su tiempo de espera de
120 s y el pipeline de CD falló.

El problema se detectó en menos de dos minutos gracias al panel de Grafana (estado `UP`
en cero) y a `kubectl get pods`. La respuesta consistió en elevar el límite de memoria del
contenedor a 768 Mi, ajustar los *requests*, aumentar el `initialDelaySeconds` de las sondas y
re-desplegar. El servicio se restableció y el *rollout* finalizó correctamente.

## 3. Análisis post-mortem

### ¿Qué salió bien?
La **observabilidad** funcionó como red de seguridad: Prometheus y Grafana permitieron identificar
la causa raíz (saturación de memoria) con datos, no con suposiciones, reduciendo el *mean time to
recovery*. El pipeline **falló de forma segura**: la verificación de *rollout* impidió declarar
exitoso un despliegue defectuoso, y las dos réplicas evitaron una caída total del servicio. La
automatización hizo el diagnóstico y la corrección **reproducibles**.

### ¿Qué salió mal?
Los **límites de recursos** se fijaron sin una prueba de carga previa, por lo que no reflejaban el
consumo real bajo concurrencia. Las *probes* no contemplaban el tiempo de calentamiento de la JVM
bajo presión de memoria, amplificando los reinicios. Además, no existía una **alerta proactiva**:
el incidente se detectó observando el panel manualmente, no por una notificación automática.

### ¿Qué aprendimos?
El monitoreo no es un adorno final, sino parte del *Definition of Done* de un despliegue. Los
umbrales de recursos y de salud deben **derivarse de mediciones**, no de valores por defecto. La
resiliencia (réplicas, *self-healing*, despliegue declarativo) convirtió un fallo potencialmente
crítico en una degradación controlada y recuperable.

### ¿Qué podemos mejorar?
1. Configurar **alertas** en Grafana/Alertmanager sobre uso de memoria, tasa de errores HTTP 5xx y
   disponibilidad (`up`).
2. Incorporar **pruebas de carga** y *right-sizing* de recursos como etapa del pipeline antes de
   producción.
3. Adoptar despliegues **canary o blue-green** para limitar el radio de impacto.
4. Mantener actualizada la base tecnológica: Spring Boot 2.7 está al final de su ciclo de soporte,
   lo que aumenta el riesgo de CVE en dependencias (hallazgo coherente con el escaneo de Snyk).

## 4. De DevOps a MLOps (mapa conceptual y análisis estratégico)

**Mapa conceptual — DevOps y MLOps**

Ambos enfoques comparten una **raíz común**: cultura de automatización, integración y entrega
continuas, observabilidad y confiabilidad (SRE). De esa raíz se desprenden dos ramas:

- **DevOps** — gestiona *código*:
  - Artefacto: binario inmutable
  - Pruebas: unitarias e integración
  - Versionado: Git
  - Despliegue: declarativo (Kubernetes)
- **MLOps** — gestiona *código + datos + modelo*:
  - Artefacto: modelo entrenado + conjunto de datos
  - Pruebas: validación de datos, métricas del modelo, detección de *drift*
  - Versionado: código (Git) + datos y modelos (DVC, MLflow)
  - Despliegue: con reentrenamiento continuo (Kubeflow Pipelines)

| Dimensión | DevOps | MLOps |
|-----------|--------|-------|
| Unidad de versionado | Código | Código + datos + modelo |
| Pruebas | Unitarias / integración / sistema | Validación de datos, métricas y *drift* del modelo |
| Pipeline | CI / CD | CI / CD + **CT** (entrenamiento continuo) |
| Monitoreo | CPU, memoria, latencia, errores | Lo anterior + *data/concept drift* y desempeño |
| Herramientas | Git, Jenkins, GitHub Actions, K8s | MLflow, Kubeflow, DVC (sobre la misma base) |

**¿Qué es MLOps y cómo se diferencia de DevOps?** MLOps extiende los principios de DevOps —
integración y entrega continuas, automatización y monitoreo — al ciclo de vida de los modelos de
*machine learning* (Osipov, 2022). La diferencia central es que un sistema de ML no se define solo
por el **código**, sino por la tríada **código + datos + modelo**. Mientras DevOps versiona y
despliega un artefacto determinista, MLOps debe gestionar artefactos cuyo comportamiento depende de
los datos con que fueron entrenados.

**¿Qué nuevos retos aparecen?** Surgen el *data drift* y el *concept drift* (la realidad cambia y el
modelo se degrada), la necesidad de **reproducibilidad** de experimentos, la validación de la
**calidad de los datos** y la vigilancia de **sesgos** y desempeño en producción, métricas que no
existen en un servicio tradicional.

**¿Cómo se adaptan los pipelines CI/CD?** Al CI/CD clásico se suman **CT (Continuous Training)** y
**CD del modelo**: el pipeline no solo construye y prueba código, sino que valida datos, reentrena,
evalúa métricas (precisión, *recall*) contra umbrales y promueve el modelo solo si supera al actual.
El monitoreo se enriquece con métricas de *drift* y desempeño, prolongando la lógica de
observabilidad que ya usamos con Prometheus y Grafana.

**¿Qué herramientas emergen?** **MLflow** (seguimiento de experimentos y registro de modelos),
**Kubeflow** (orquestación de pipelines de ML sobre Kubernetes, reutilizando la infraestructura del
laboratorio) y **DVC** (versionado de datos y modelos junto al código en Git). La cultura SRE
—confiabilidad como objetivo medible (Google, s.f.)— y las prácticas de entrega continua (Humble &
Farley, 2010) siguen siendo la base; MLOps las adapta a la naturaleza experimental del software de
ML.

---

## 5. Referencias (APA, 7.ª edición)

Google. (s.f.). *How SRE relates to other disciplines*. Site Reliability Engineering Workbook.
https://sre.google/workbook/how-sre-relates/

Humble, J., & Farley, D. (2010). *Continuous delivery: Reliable software releases through build,
test, and deployment automation*. Addison-Wesley Professional.

Osipov, C. (2022). *MLOps engineering at scale*. Manning Publications.

Spotify Engineering. (2020, 25 de agosto). *How we improved developer productivity for our DevOps
teams*. https://engineering.atspotify.com/2020/08/how-we-improved-developer-productivity-for-our-devops-teams/
