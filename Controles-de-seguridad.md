# Controles de seguridad

Cada ejercicio se hizo en una rama propia, se abrió un Pull Request hacia `main`, el pipeline lo bloqueó y se **cerró sin fusionar**.

| Ejercicio | Rama | Control | Job que falla | Pull Request |
|---|---|---|---|---|
| 1 | `ej1-sca-vulnerable` | SCA | SCA + Imagen | [#2](https://github.com/DanielForero14/DYAS-DevSecOps/pull/2) |
| 2 | `ej2-secreto` | Secretos | Secretos (Gitleaks) | [#3](https://github.com/DanielForero14/DYAS-DevSecOps/pull/3) |
| 3 | `ej3-arquitectura` | ArchUnit | Build, pruebas, cobertura y arquitectura | [#4](https://github.com/DanielForero14/DYAS-DevSecOps/pull/4) |
| 4 | `ej4-sast` | SAST | SAST (CodeQL) | [#5](https://github.com/DanielForero14/DYAS-DevSecOps/pull/5) |

## Ejercicio 1 – Dependencia vulnerable (SCA)

**Cambio:** se agregó `org.apache.commons:commons-text:1.9` al `pom.xml`.

**Hallazgo:** CVE-2022-42889 (*Text4Shell*), CRITICAL: la interpolación de variables de `StringSubstitutor` permite ejecución remota de código. Existe corrección en 1.10.0, así que el umbral (HIGH/CRITICAL con corrección) se activa. También falla **Imagen**, porque la librería vulnerable queda dentro de `app.jar`; el sistema operativo base (Ubuntu 24.04) sale limpio.

```text
Report Summary
│ reservas:ci (ubuntu 24.04) │ ubuntu │ 0 │
│ app/app.jar                │ jar    │ 1 │

Total: 1 (CRITICAL: 1)
│ org.apache.commons:commons-text (app.jar) │ CVE-2022-42889 │ CRITICAL │ fixed │ 1.9 │ 1.10.0 │ apache-commons-text: variable interpolation RCE │
Error: Process completed with exit code 1.
```

[Ejecución 41561465909](https://github.com/DanielForero14/DYAS-DevSecOps/actions/runs/41561465909)

![PR #2 bloqueado por SCA e Imagen](https://raw.githubusercontent.com/wiki/DanielForero14/DYAS-DevSecOps/images/E09-ej1-sca.png)

![Log de Trivy con CVE-2022-42889](https://raw.githubusercontent.com/wiki/DanielForero14/DYAS-DevSecOps/images/E09b-ej1-sca-log.png)

## Ejercicio 2 – Secreto en un archivo de configuración

**Cambio:** se agregó `notificaciones.api-key=<32 caracteres hex>` en `application.properties`. La llave es inventada y se generó con `openssl rand -hex 16`.

**Hallazgo:** Gitleaks, regla `generic-api-key`:

```text
Finding:     notificaciones.api-key=REDACTED
Secret:      REDACTED
RuleID:      generic-api-key
File:        src/main/resources/application.properties
Line:        35
Commit:      1b8c91071ac160c4c1df196ac1284492ef5b3193
INF 11 commits scanned.
WRN leaks found: 1
```

[Ejecución 41561481857](https://github.com/DanielForero14/DYAS-DevSecOps/actions/runs/41561481857)

![Log de Gitleaks](https://raw.githubusercontent.com/wiki/DanielForero14/DYAS-DevSecOps/images/E10-ej2-secretos.png)

**Lo que aprendimos de más:** mientras la rama `ej2-secreto` existió en GitHub, el job **Secretos** falló también en **todos** los demás Pull Requests, incluido el #1, que solo agregaba `integrantes.txt`. El checkout con `fetch-depth: 0` descarga todas las ramas y Gitleaks revisa todos los commits que encuentra, así que un secreto en cualquier rama bloquea a todo el equipo. Se cerró el Pull Request, se borró la rama y se volvieron a ejecutar los demás checks: Secretos pasó en todos. Con un secreto real, además habría que **rotarlo**, porque borrar la rama no lo borra de los clones que ya existen.

## Ejercicio 3 – Regla de arquitectura rota

Ver el detalle en [Arquitectura verificada](Arquitectura-verificada).

## Ejercicio 4 – Hallazgo de SAST sin tratar

**Cambio:** se eliminó de `.github/codeql/excepciones-sast.txt` la excepción del hallazgo H-01 (CSRF desactivado, severidad 8.8).

**Resultado:** el hallazgo queda sin tratar y el umbral (≥ 7.0) bloquea:

```text
==> Hallazgos de SAST con severidad >= 7.0
  [PENDIENTE] 8.8 java/spring-disabled-csrf-protection src/main/java/edu/unisabana/dyas/reservas/configuracion/SeguridadConfig.java:47
  CSRF vulnerability due to protection being disabled.
QUALITY GATE DE SAST FALLIDO: corrija los hallazgos o regístrelos en docs/seguridad.md
==> 1 hallazgo(s) altos o críticos, 1 sin tratar
```

H-01 es un **riesgo aceptado** documentado en `docs/seguridad.md`: la API es *stateless*, no usa cookies y solo acepta `application/json`. Una excepción solo vale si está registrada con su justificación; quitarla sin corregir el código deja el pipeline en rojo.

[Ejecución 41561527562](https://github.com/DanielForero14/DYAS-DevSecOps/actions/runs/41561527562)

![PR #5 bloqueado por SAST](https://raw.githubusercontent.com/wiki/DanielForero14/DYAS-DevSecOps/images/E12-ej4-sast.png)

![Log del quality gate de SAST](https://raw.githubusercontent.com/wiki/DanielForero14/DYAS-DevSecOps/images/E12b-ej4-sast-log.png)

## Dependabot

Activadas *Dependabot alerts* y *Dependabot security updates*. Las actualizaciones de versión semanales (Maven, Docker, Docker Compose y GitHub Actions) están configuradas en `.github/dependabot.yml`.

![Dependabot activo](https://raw.githubusercontent.com/wiki/DanielForero14/DYAS-DevSecOps/images/E01-dependabot.png)
