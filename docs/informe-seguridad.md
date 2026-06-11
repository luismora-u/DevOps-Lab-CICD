# Informe de Seguridad — SonarQube y Snyk

> Completa este informe con los resultados **reales** que obtengas al ejecutar los análisis
> (ver [`GUIA-EJECUCION.md`](GUIA-EJECUCION.md), secciones 3 y 4). Reemplaza los valores de
> ejemplo y adjunta las capturas en `capturas/`.

## 1. Resumen ejecutivo

| Herramienta | Tipo | Hallazgos | Severidad máxima | Estado |
|-------------|------|-----------|------------------|--------|
| SonarQube | SAST (código) | _(p. ej. 0 bugs, 0 vulnerabilidades, N hotspots)_ | _Low/Med/High_ | _Revisado_ |
| Snyk | SCA (dependencias) | _(p. ej. X issues)_ | _Low/Med/High_ | _Revisado_ |

Cobertura de pruebas reportada a Sonar: **~90% líneas** (JaCoCo).

---

## 2. SonarQube — Análisis estático

- **Quality Gate:** _Passed / Failed_
- **Bugs:** _N_
- **Vulnerabilidades:** _N_
- **Security Hotspots:** _N_ (revisados: _N_)
- **Code Smells / Deuda técnica:** _N / Xh_

**Hallazgos destacados:**

| ID | Tipo | Severidad | Archivo | Recomendación |
|----|------|-----------|---------|---------------|
| _ej._ | _Code Smell_ | _Minor_ | _RegistryController.java_ | _…_ |

📸 Captura: `capturas/04-sonarqube.png`

---

## 3. Snyk — Vulnerabilidades de dependencias

- **Dependencias analizadas:** _N_
- **Vulnerabilidades:** _Crit: N · High: N · Med: N · Low: N_

| Paquete | Versión | Vulnerabilidad (CVE) | Severidad | Versión corregida |
|---------|---------|----------------------|-----------|-------------------|
| _ej. spring-core_ | _5.3.x_ | _CVE-XXXX-XXXX_ | _High_ | _actualizar a 5.3.y_ |

📸 Captura: `capturas/05-snyk.png`

---

## 4. Recomendaciones de mejora

1. Actualizar las dependencias con vulnerabilidades de severidad alta/crítica.
2. Mantener el *Quality Gate* de Sonar como bloqueante en el pipeline.
3. Revisar y marcar los *security hotspots* como *safe* o corregirlos.
4. Programar escaneos periódicos (Snyk *monitor*) para nuevas CVE.
5. Mantener la imagen base actualizada y el contenedor con usuario no root (ya aplicado).

---

## 5. Conclusión

_(Breve párrafo: postura de seguridad del proyecto, riesgos residuales y próximos pasos.)_
