# Arquitectura verificada

## Reglas de ArchUnit (`ArquitecturaTest.java`)

| # | Regla | Por qué |
|---|---|---|
| 1 | `dominioNoDependeDeCapasExternas`: el dominio no depende de `aplicacion`, `adaptadores` ni `configuracion`. | El dominio es el centro del hexágono; no debe cambiar cuando cambian las capas externas. |
| 2 | `dominioNoDependeDeFrameworks`: el dominio no depende de Spring, JPA, Hibernate, Jakarta Validation ni Jackson. | Las reglas de negocio deben poder probarse y reutilizarse sin frameworks. |
| 3 | `aplicacionSoloDependeDelDominioYDeSusPuertos` | Los casos de uso solo hablan con el exterior por medio de puertos. |
| 4 | `adaptadoresAisladosEntreSi` (arquitectura *onion*) | Un adaptador (web) no puede usar directamente otro (persistencia). |

Corren en el paso **Reglas de arquitectura** del job `build-pruebas`, antes del resto de pruebas, para que una violación se vea de inmediato.

### Ejecución en rojo (ejercicio 3)

En la rama `ej3-arquitectura` se reemplazó la validación de `registradaPor` en `Reserva.java` por `org.springframework.util.StringUtils.hasText(...)`. El código compila y las pruebas de negocio pasan, pero la regla 2 falla:

```text
[ERROR] Tests run: 4, Failures: 1, Errors: 0, Skipped: 0 <<< FAILURE! -- in edu.unisabana.dyas.reservas.ArquitecturaTest
Architecture Violation [Priority: MEDIUM] - Rule 'no classes that reside in a package '..dominio..' should depend on classes
that reside in any package ['org.springframework..', 'jakarta.persistence..', ...], because las reglas de negocio deben poder
probarse y reutilizarse sin Spring ni JPA' was violated (1 times):
Method <edu.unisabana.dyas.reservas.dominio.Reserva.nueva(...)> calls method
<org.springframework.util.StringUtils.hasText(java.lang.String)> in (Reserva.java:62)
[INFO] BUILD FAILURE
```

Pull Request [#4](https://github.com/DanielForero14/DYAS-DevSecOps/pull/4) · [ejecución 41561498593](https://github.com/DanielForero14/DYAS-DevSecOps/actions/runs/41561498593). El job **Imagen** queda *skipped* porque depende del build.

![PR #4 bloqueado](https://raw.githubusercontent.com/wiki/DanielForero14/DYAS-DevSecOps/images/E11-ej3-arquitectura.png)

![Log de la violación de ArchUnit](https://raw.githubusercontent.com/wiki/DanielForero14/DYAS-DevSecOps/images/E11b-ej3-arquitectura-log.png)

### Recuperación (verde)

El Pull Request se cerró sin fusionar y `main` siguió en verde: el job `build-pruebas` pasó con las 4 reglas en el CD siguiente ([ejecución 41569819454](https://github.com/DanielForero14/DYAS-DevSecOps/actions/runs/41569819454)).

## SLO verificado con k6 (`perf/slo.js`)

- Carga: 20 iteraciones por segundo durante 30 s contra el entorno desplegado (consultar, crear y cancelar reservas).
- Umbrales: `p(95) < 500 ms`, `http_req_failed < 1 %`, `checks > 99 %`. Si se incumplen, k6 sale con código 99 y el job falla.

Se ejecuta en el paso **Prueba de carga del SLO (k6)** de `Desplegar y verificar` y publica el artefacto `reporte-slo`.

### En verde (primer despliegue)

```text
checks            ✓ 'rate>0.99' rate=100.00%
http_req_duration ✓ 'p(95)<500' p(95)=7.17ms
http_req_failed   ✓ 'rate<0.01' rate=0.00%
```

![SLO en verde](https://raw.githubusercontent.com/wiki/DanielForero14/DYAS-DevSecOps/images/E07-desplegar-pasos.png)

### En rojo (ejercicio 5)

Con `Thread.sleep(600)` en `listar`, el p95 sube a **605.35 ms**: el SLO se incumple, el job falla y se revierte solo. Detalle en [Reversión](Reversion).

```text
http_req_duration ✗ 'p(95)<500' p(95)=605.35ms
level=error msg="thresholds on metrics 'http_req_duration' have been crossed"
Error: Process completed with exit code 99.
```

## Trazabilidad

| Atributo | Decisión | Prueba | Etapa | Umbral |
|---|---|---|---|---|
| Rendimiento | Consulta por día con índice; servicio sin estado | `perf/slo.js` | desplegar → SLO | p95 ≥ 500 ms o errores ≥ 1 % |
| Modificabilidad | Hexagonal, puerto `RepositorioReservas` | `ArquitecturaTest` | build-pruebas | violación de una regla |
| Integridad | Regla `seCruzaCon` en el dominio | `ReservaTest`, `ReservasApiIT` | build-pruebas | falla una prueba o cobertura < 80 % |
| Seguridad | HTTP Basic + roles GESTOR y CONSULTA | `ReservaControllerTest`, `smoke-test.sh` | build y desplegar | sin credenciales no responde 401 |
