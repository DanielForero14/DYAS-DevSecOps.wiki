# Despliegue continuo

## Runner autohospedado

- Máquina: el portátil del integrante, con **WSL2 + Ubuntu** y Docker Desktop (integración WSL activa).
- Runner `PCbellakoso`, con las etiquetas `self-hosted`, `Linux`, `X64` y `dyas`. El workflow pide `[self-hosted, linux, dyas]`.
- Corre con un usuario de Linux sin privilegios de administrador, dentro del grupo `docker`.
- En *Settings → Actions → General* se exige aprobación para los workflows de colaboradores externos.

![Runner en Idle](https://raw.githubusercontent.com/wiki/DanielForero14/DYAS-DevSecOps/images/E03-runner-idle.png)

## Environment `produccion`

- **Secrets:** `POSTGRES_PASSWORD`, `GESTOR_CLAVE` y `CONSULTA_CLAVE`, generados con `openssl rand -base64 24` y distintos de los del `.env.example`. En la captura solo se ven los nombres.
- **Variables:** `POSTGRES_DB`, `POSTGRES_USER`, `GESTOR_USUARIO`, `CONSULTA_USUARIO` y `APP_URL=http://localhost:8090`.
- Variable de repositorio `DESPLIEGUE = activo`, que habilita los jobs del runner.
- **Diferencia con la guía:** las *deployment branches* quedaron en *No restriction*, porque la interfaz no mostró la opción de agregar reglas. El riesgo se mitiga porque `cd.yml` solo se dispara con push a `main`, con tags `v*.*.*` o con *Run workflow*, nunca con `pull_request`, y porque `main` está protegida por el ruleset.

![Environment produccion](https://raw.githubusercontent.com/wiki/DanielForero14/DYAS-DevSecOps/images/E04-environment.png)

## Ejecución de CD en verde

[Ejecución 41569819454](https://github.com/DanielForero14/DYAS-DevSecOps/actions/runs/41569819454), disparada al fusionar el PR #1:

```text
CI / Build, pruebas, cobertura y arquitectura   ✓
CI / SAST (CodeQL)                               ✓
CI / SCA (dependencias con Trivy)                ✓
CI / Secretos (Gitleaks)                         ✓
CI / Imagen Docker y escaneo (Trivy)             ✓
Publicar la imagen en GHCR                       ✓  (publicar, firmar con cosign, adjuntar SBOM)
Desplegar y verificar                            ✓  (firma ✓, despliegue ✓, humo ✓, SLO ✓, reversión automática: no necesaria)
```

![CD en verde](https://raw.githubusercontent.com/wiki/DanielForero14/DYAS-DevSecOps/images/E06-cd-verde.png)

![Pasos de Desplegar y verificar](https://raw.githubusercontent.com/wiki/DanielForero14/DYAS-DevSecOps/images/E07-desplegar-pasos.png)

Versión desplegada, consultada en la máquina del runner:

```text
$ curl -s http://localhost:8090/actuator/info
{"app":{"version":"1.0.0+sha.566f9d1"}}
$ curl -s http://localhost:8090/actuator/health
{"groups":["liveness","readiness"],"status":"UP"}
```

## Imagen en GHCR

`ghcr.io/danielforero14/dyas-devsecops`, con etiquetas de versión (`1.0.0`, `1.1.0`) y de commit (`sha-566f9d1`, `sha-3b027d2`). Nunca se usa `latest`. Se despliega por digest.

![Etiquetas en GHCR](https://raw.githubusercontent.com/wiki/DanielForero14/DYAS-DevSecOps/images/E08-ghcr-etiquetas.png)

## Versión publicada con tag `v1.1.0`

Se cambió la versión del `pom.xml` a `1.1.0` en el PR [#6](https://github.com/DanielForero14/DYAS-DevSecOps/pull/6), se fusionó, se creó el tag `v1.1.0` y se publicó el [Release v1.1.0](https://github.com/DanielForero14/DYAS-DevSecOps/releases/tag/v1.1.0). El pipeline del tag ([ejecución 41571990343](https://github.com/DanielForero14/DYAS-DevSecOps/actions/runs/41571990343)) publicó la imagen `1.1.0` y la desplegó:

```text
$ curl -s http://localhost:8090/actuator/info
{"app":{"version":"1.1.0+sha.3b027d2"}}
```

![CD del tag v1.1.0](https://raw.githubusercontent.com/wiki/DanielForero14/DYAS-DevSecOps/images/E13-tag-v110.png)
