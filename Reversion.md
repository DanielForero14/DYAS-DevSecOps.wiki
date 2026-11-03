# Reversión

Se probaron las dos formas de reversión que tiene el pipeline: la **automática**, cuando una versión falla la verificación después de desplegarse, y la **manual**, con *Run workflow* y la etiqueta de una imagen anterior.

## Línea de tiempo

| # | Evento | Ejecución | Versión en producción |
|---|---|---|---|
| 1 | PR #1 fusionado | [41569819454](https://github.com/DanielForero14/DYAS-DevSecOps/actions/runs/41569819454) ✅ | `1.0.0+sha.566f9d1` |
| 2 | Tag `v1.1.0` | [41571990343](https://github.com/DanielForero14/DYAS-DevSecOps/actions/runs/41571990343) ✅ | `1.1.0+sha.3b027d2` |
| 3 | PR #7 (ejercicio 5, versión lenta) | [41573879242](https://github.com/DanielForero14/DYAS-DevSecOps/actions/runs/41573879242) ❌ SLO → reversión automática ✅ | vuelve a `1.1.0+sha.3b027d2` |
| 4 | PR #8 (revert del ejercicio 5) | [41575008720](https://github.com/DanielForero14/DYAS-DevSecOps/actions/runs/41575008720) ✅ | `1.1.0+sha.039a506` |
| 5 | Reversión manual a `sha-566f9d1` | [41575895165](https://github.com/DanielForero14/DYAS-DevSecOps/actions/runs/41575895165) ✅ | `1.0.0+sha.566f9d1` |

## Reversión automática (ejercicio 5)

1. En el PR [#7](https://github.com/DanielForero14/DYAS-DevSecOps/pull/7) se agregó `Thread.sleep(600)` en `ReservaController.listar`. Los cinco checks del Pull Request pasaron: ninguna prueba mide la latencia, así que el problema no se ve antes de desplegar.
2. Se fusionó a propósito. En **Desplegar y verificar** pasaron la firma, el despliegue y la prueba de humo, pero la **Prueba de carga del SLO (k6)** falló:

   ```text
   http_req_duration ✗ 'p(95)<500' p(95)=605.35ms
   http_req_failed   ✓ 'rate<0.01' rate=0.00%
   level=error msg="thresholds on metrics 'http_req_duration' have been crossed"
   Error: Process completed with exit code 99.
   ```

3. El paso **Reversión automática** (`scripts/rollback.sh`) volvió a desplegar la imagen anterior y ejecutó su prueba de humo, que pasó:

   ```text
   $ curl -s http://localhost:8090/actuator/info
   {"app":{"version":"1.1.0+sha.3b027d2"}}
   ```

4. Para dejar `main` sana se revirtió el commit con `git revert -m 1` en el PR [#8](https://github.com/DanielForero14/DYAS-DevSecOps/pull/8), que se desplegó en verde.

![SLO en rojo y reversión automática](https://raw.githubusercontent.com/wiki/DanielForero14/DYAS-DevSecOps/images/E14-ej5-slo-rojo.png)

Como la prueba de humo sola no detectaba el problema (la API respondía bien, solo que lenta), sin el SLO esta versión habría quedado en producción.

## Reversión manual

*Actions → CD → Run workflow* con el tag `sha-566f9d1` (la primera versión). Solo corrió el job **Reversión manual**: validó el tag, **verificó la firma** de esa imagen, la volvió a desplegar por digest y ejecutó la **prueba de humo**. Los jobs de CI, publicación y despliegue quedaron *skipped*.

```text
$ curl -s http://localhost:8090/actuator/info
{"app":{"version":"1.0.0+sha.566f9d1"}}
```

![Reversión manual en verde](https://raw.githubusercontent.com/wiki/DanielForero14/DYAS-DevSecOps/images/E15-reversion-manual.png)

La reversión manual no reconstruye nada: vuelve a una imagen que ya existe en GHCR y que ya fue verificada. Por eso tarda unos 20 segundos, mientras que un despliegue completo tarda entre 6 y 12 minutos.
