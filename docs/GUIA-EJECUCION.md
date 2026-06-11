# Guía de ejecución y captura de evidencias

Esta guía te lleva paso a paso para levantar todo el laboratorio y **tomar las capturas**
que exige la rúbrica. Guarda cada captura en `docs/capturas/` con el nombre sugerido.

> Requisito: **Docker Desktop** corriendo. Para Kubernetes, actívalo en
> *Docker Desktop → Settings → Kubernetes → Enable Kubernetes*.

---

## 0. Probar la app localmente (opcional)

```bash
cd app
mvn clean verify          # 15 pruebas + cobertura JaCoCo
mvn spring-boot:run       # arranca en http://localhost:8080
```

Prueba el endpoint:

```bash
curl -X POST http://localhost:8080/register -H "Content-Type: application/json" \
  -d "{\"name\":\"Ana\",\"id\":100,\"age\":30,\"gender\":\"FEMALE\",\"alive\":true}"
# -> VALID
curl http://localhost:8080/actuator/prometheus   # métricas
```

---

## 1. CI — GitHub Actions  📸 `capturas/01-ci-github-actions.png`

1. Sube el repo a GitHub (ver sección final).
2. Entra a la pestaña **Actions** del repo.
3. Abre la ejecución del workflow **CI - Build, Test, Security** y espera el ✅.
4. **Captura:** el pipeline en verde con los jobs *Build/Test*, *Snyk* y *SonarQube*.

> Para que Snyk y Sonar no fallen, agrega los *secrets* en
> *Settings → Secrets and variables → Actions*: `SNYK_TOKEN`, `SONAR_TOKEN`,
> `SONAR_HOST_URL`. Si no los pones, esos jobs quedan en `continue-on-error` (no rompen el CI).

---

## 2. Monitoreo — Prometheus + Grafana

```bash
docker compose up -d --build app prometheus grafana
```

1. **Prometheus targets**  📸 `capturas/02-prometheus-targets.png`
   - Abre http://localhost:9090 → *Status → Targets*.
   - El target `registraduria-app` debe estar **UP**.

2. **Genera tráfico** (para que haya métricas que mostrar):
   ```bash
   for /L %i in (1,1,30) do curl -s -X POST http://localhost:8080/register -H "Content-Type: application/json" -d "{\"name\":\"A\",\"id\":%i,\"age\":30,\"gender\":\"FEMALE\",\"alive\":true}"
   ```
   (En PowerShell: `1..30 | % { Invoke-RestMethod -Method Post -Uri http://localhost:8080/register -ContentType 'application/json' -Body (@{name='A';id=$_;age=30;gender='FEMALE';alive=$true}|ConvertTo-Json) }`)

3. **Dashboard de Grafana**  📸 `capturas/03-grafana-dashboard.png`
   - Abre http://localhost:3000 (admin/admin).
   - Menú → *Dashboards* → **Registraduria - Monitoreo (Spring Boot)**.
   - Verás CPU, memoria JVM, peticiones HTTP/s, hilos y estado UP.
   - **Captura** el dashboard con datos.

---

## 3. Seguridad — SonarQube  📸 `capturas/04-sonarqube.png`

```bash
docker compose up -d sonarqube       # espera ~1-2 min a que inicie
```

1. Abre http://localhost:9000 (admin/admin; te pedirá cambiar la clave).
2. Crea un token: *My Account → Security → Generate Token*.
3. Lanza el análisis:
   ```bash
   cd app
   mvn clean verify sonar:sonar -Dsonar.host.url=http://localhost:9000 -Dsonar.token=TU_TOKEN -Dsonar.projectKey=registraduria
   ```
4. **Captura** el panel del proyecto en Sonar (bugs, vulnerabilidades, *hotspots*, cobertura).

---

## 4. Seguridad — Snyk  📸 `capturas/05-snyk.png`

Opción CLI (rápida):
```bash
npm install -g snyk
snyk auth                       # abre el navegador para autenticarte
cd app
snyk test --all-projects        # vulnerabilidades de dependencias
```
**Captura** el resumen de vulnerabilidades (con severidad y remediación).
Lleva los hallazgos a [`informe-seguridad.md`](informe-seguridad.md).

---

## 5. CD — Jenkins  📸 `capturas/06-jenkins-pipeline.png`

```bash
docker compose up -d jenkins
```
1. Abre http://localhost:8081. Obtén la clave inicial:
   ```bash
   docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
   ```
2. Instala plugins sugeridos + **Docker Pipeline** y **Kubernetes CLI**.
3. Agrega credenciales *Secret text*: `sonar-token`, `snyk-token`.
4. Crea un *Pipeline* → *Pipeline script from SCM* → apunta a tu repo (usa el `Jenkinsfile`).
5. Ejecuta **Build Now** y **captura** el pipeline con sus etapas (Stage View).

---

## 6. Kubernetes  📸 `capturas/07-kubernetes-pods.png`

```bash
docker build -t registraduria-app:1.0.0 ./app
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl -n devops-lab get pods,svc
```
**Captura** los pods en estado `Running` (`2/2`) y el service.
App disponible en http://localhost:30080.

---

## 7. Subir el repositorio a GitHub

```bash
git init -b main
git add .
git commit -m "feat: laboratorio DevOps CI/CD con seguridad y monitoreo"
git remote add origin https://github.com/TU_USUARIO/DevOps-Lab-CICD.git
git push -u origin main
```

---

## Checklist de evidencias para la entrega

- [ ] `capturas/01-ci-github-actions.png` — pipeline CI en verde
- [ ] `capturas/02-prometheus-targets.png` — target UP
- [ ] `capturas/03-grafana-dashboard.png` — dashboard con métricas
- [ ] `capturas/04-sonarqube.png` — análisis estático
- [ ] `capturas/05-snyk.png` — vulnerabilidades de dependencias
- [ ] `capturas/06-jenkins-pipeline.png` — pipeline CD
- [ ] `capturas/07-kubernetes-pods.png` — pods Running
- [ ] `documento-tecnico.md` completado
- [ ] `informe-seguridad.md` con hallazgos reales
