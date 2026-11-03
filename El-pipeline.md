# El pipeline

El pipeline tiene dos workflows principales. `ci.yml` es la **puerta de calidad**: corre en cada push a una rama que no sea `main` y en cada Pull Request hacia `main`. `cd.yml` es la **entrega**: corre cuando algo llega a `main` o cuando se crea un tag `vX.Y.Z`; primero vuelve a ejecutar todo `ci.yml` (con `workflow_call`) y solo si pasa publica y despliega. Un tercer workflow, `dora.yml`, solo lee el historial y calcula métricas.

```mermaid
flowchart LR
    pr["Push / Pull Request"] --> ci
    main["Push a main / tag v*"] --> ci
    subgraph ci["ci.yml"]
        build["build-pruebas"] --> img["imagen"]
        sast["sast"]
        sca["sca"]
        sec["secretos"]
    end
    ci -->|solo main o tag| pub["publicar en GHCR (SBOM + firma)"]
    pub --> dep["desplegar: firma + humo + SLO"]
    dep -->|falla| rb["reversión automática"]
```

## Jobs de `ci.yml`

| Job | Qué hace (en nuestras palabras) | Umbral que lo detiene |
|---|---|---|
| **Build, pruebas, cobertura y arquitectura** | Compila con Maven; ejecuta primero solo `ArquitecturaTest` para que una violación de la arquitectura se vea de inmediato; luego `mvn verify` corre las pruebas unitarias, las de integración (Testcontainers levanta un PostgreSQL real) y JaCoCo mide la cobertura del paquete `dominio`. Publica los reportes como artefacto `reportes-pruebas`. | No compila, falla una prueba, se viola una de las 4 reglas de ArchUnit o la cobertura del dominio es < 80 %. |
| **SAST (CodeQL)** | Analiza el código fuente buscando patrones inseguros (inyección, CSRF desactivado, etc.). `scripts/umbral-sast.sh` lee el SARIF y lo compara con las excepciones justificadas en `.github/codeql/excepciones-sast.txt` y `docs/seguridad.md`. | Un hallazgo con severidad ≥ 7.0 que no esté registrado. |
| **SCA (dependencias con Trivy)** | `scripts/sca.sh` revisa las librerías declaradas en el `pom.xml` contra bases de CVE conocidas. | Una vulnerabilidad HIGH o CRITICAL que ya tenga versión corregida. |
| **Secretos (Gitleaks)** | `scripts/secretos.sh` busca llaves, tokens y contraseñas en **todo el historial** (checkout con `fetch-depth: 0`). | Un solo secreto en cualquier commit. |
| **Imagen Docker y escaneo (Trivy)** | Valida el `docker-compose.yml`, construye la imagen, la escanea (sistema operativo base + `app.jar`) y genera el SBOM CycloneDX. | Una vulnerabilidad CRITICAL con corrección disponible. |

## Jobs de `cd.yml`

| Job | Qué hace | Cuándo corre |
|---|---|---|
| **CI** | Reutiliza `ci.yml` completo: nada se publica sin pasar los cinco controles. | push a `main`, tag `v*.*.*` |
| **Publicar la imagen en GHCR** | Calcula las etiquetas (versión del `pom.xml` y `sha-<commit>`), construye, vuelve a escanear, publica en `ghcr.io`, firma el **digest** con cosign (firma sin llaves, identidad OIDC del workflow) y adjunta el SBOM como atestación. Es el único job con `packages: write` e `id-token: write` (mínimo privilegio). | después de CI |
| **Desplegar y verificar** | En nuestro runner autohospedado (`self-hosted, linux, dyas`) y en el environment `produccion`: verifica la firma, despliega con Docker Compose **por digest** usando los secretos del environment, ejecuta la prueba de humo y la prueba de carga k6 (artefacto `reporte-slo`). Si algo falla, ejecuta `rollback.sh`. | solo si la variable `DESPLIEGUE = activo` |
| **Reversión manual** | Con *Run workflow* y un tag: verifica la firma de esa imagen, la despliega y corre la prueba de humo. | `workflow_dispatch` |

## Umbrales y dónde viven

| Etapa | Archivo | Umbral |
|---|---|---|
| Cobertura del dominio | `pom.xml` (`jacoco.cobertura.dominio`) | ≥ 80 % de líneas |
| Arquitectura | `src/test/java/.../ArquitecturaTest.java` | 4 reglas |
| SAST | `scripts/umbral-sast.sh` | severidad ≥ 7.0 sin tratar |
| SCA | `scripts/sca.sh` | HIGH/CRITICAL con corrección |
| Secretos | `scripts/secretos.sh` | 0 secretos |
| Imagen | `scripts/escaneo-imagen.sh` | CRITICAL con corrección |
| SLO | `perf/slo.js` | p95 < 500 ms, errores < 1 % |

Los umbrales están versionados en el repositorio, por eso el resultado es el mismo en la máquina de cualquier integrante y en GitHub.

## Protección de `main`

Ruleset `proteger-main`: Pull Request obligatorio con 1 aprobación, los cinco checks obligatorios, bloqueo de borrado y de *force push*. Como el taller es individual, el rol *Repository admin* está en la lista de *bypass* **solo para Pull Requests**: los cambios siguen entrando por Pull Request y se fusionaron solo con los cinco checks en verde.

![Ruleset proteger-main (1)](https://raw.githubusercontent.com/wiki/DanielForero14/DYAS-DevSecOps/images/E02a-ruleset.png)

![Ruleset proteger-main (2): Pull Request y los 5 checks](https://raw.githubusercontent.com/wiki/DanielForero14/DYAS-DevSecOps/images/E02b-ruleset.png)

## Evidencia: pipeline en verde

- CI del Pull Request [#1](https://github.com/DanielForero14/DYAS-DevSecOps/pull/1): [ejecución 41561433390](https://github.com/DanielForero14/DYAS-DevSecOps/actions/runs/41561433390), los cinco jobs en verde, con los artefactos `reportes-pruebas`, `reporte-sast`, `reporte-sca`, `reporte-secretos` y `reporte-imagen`.
- CD en `main`: [ejecución 41569819454](https://github.com/DanielForero14/DYAS-DevSecOps/actions/runs/41569819454).

![PR #1 con los cinco checks en verde](https://raw.githubusercontent.com/wiki/DanielForero14/DYAS-DevSecOps/images/E05-pr-integrantes-checks.png)

![Ejecución de CD en verde](https://raw.githubusercontent.com/wiki/DanielForero14/DYAS-DevSecOps/images/E06-cd-verde.png)

## Historial de Pull Requests

| PR | Contenido | Resultado |
|---|---|---|
| [#1](https://github.com/DanielForero14/DYAS-DevSecOps/pull/1) | Integrante y badge | Fusionado, desplegado `1.0.0+sha.566f9d1` |
| [#2](https://github.com/DanielForero14/DYAS-DevSecOps/pull/2) | Ejercicio 1 (SCA) | Bloqueado, cerrado |
| [#3](https://github.com/DanielForero14/DYAS-DevSecOps/pull/3) | Ejercicio 2 (secretos) | Bloqueado, cerrado y rama borrada |
| [#4](https://github.com/DanielForero14/DYAS-DevSecOps/pull/4) | Ejercicio 3 (arquitectura) | Bloqueado, cerrado |
| [#5](https://github.com/DanielForero14/DYAS-DevSecOps/pull/5) | Ejercicio 4 (SAST) | Bloqueado, cerrado |
| [#6](https://github.com/DanielForero14/DYAS-DevSecOps/pull/6) | Versión 1.1.0 | Fusionado; tag `v1.1.0` desplegado |
| [#7](https://github.com/DanielForero14/DYAS-DevSecOps/pull/7) | Ejercicio 5 (consulta lenta) | Fusionado a propósito; SLO incumplido y reversión automática |
| [#8](https://github.com/DanielForero14/DYAS-DevSecOps/pull/8) | Revierte el ejercicio 5 | Fusionado |
