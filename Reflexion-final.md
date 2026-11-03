# Reflexión final

### 1. ¿Qué diferencia hay entre un hallazgo de SAST, uno de SCA y uno del escaneo de la imagen?

- **SAST** analiza **el código que escribimos nosotros**, sin ejecutarlo. Ejemplo del taller: CodeQL detectó que la protección CSRF está desactivada en `SeguridadConfig` (H-01). En nuestro proyecto: una consulta SQL armada concatenando texto que envía el usuario.
- **SCA** analiza **las librerías de terceros** que declaramos (`pom.xml`, `package.json`). Ejemplo: `commons-text 1.9` con CVE-2022-42889 (ejercicio 1). En nuestro proyecto: una versión vieja de la librería de JSON o de autenticación.
- **El escaneo de la imagen** analiza **todo lo que termina dentro del contenedor**: paquetes del sistema operativo base (Ubuntu de `eclipse-temurin`), el JRE y el `.jar`. Ejemplo: vulnerabilidades de paquetes de Ubuntu en la imagen base (H-05). En nuestro proyecto: una imagen base desactualizada.

Son capas distintas: el código puede estar limpio y una dependencia o la imagen base no.

### 2. ¿Por qué Gitleaks revisa todo el historial y no solo los archivos actuales?

Porque Git lo guarda todo: si una llave estuvo en cualquier commit, cualquiera que clone el repositorio la recupera con `git log -p`, aunque ya no esté en la versión actual. Lo comprobamos en el ejercicio 2: borrar la línea no hizo pasar el control. Un secreto que llegó al historial se considera comprometido y hay que **rotarlo**; reescribir el historial es secundario.

### 3. ¿Por qué el umbral de la imagen es menos estricto que el de las dependencias? ¿Lo endurecerían?

Las dependencias las elegimos y actualizamos nosotros con un cambio en el `pom.xml`, así que es razonable exigir cero HIGH/CRITICAL con corrección. La imagen base trae cientos de paquetes del sistema operativo que no controlamos directamente, y muchos HIGH no son alcanzables desde la aplicación; un umbral HIGH bloquearía el pipeline seguido por cosas que no podemos corregir el mismo día. Por eso solo se bloquea CRITICAL con corrección y Dependabot propone actualizar la base. En nuestro proyecto lo endureceríamos a **HIGH con corrección** usando imágenes mínimas (distroless o JRE *slim*), que tienen muchos menos paquetes, fijadas por digest.

### 4. ¿Qué riesgo introduce el runner autohospedado y cómo lo mitigaron?

El runner ejecuta en nuestra máquina cualquier comando que diga un workflow: si alguien lograra correr un Pull Request ahí (por ejemplo desde un fork cambiando `runs-on`), tendría ejecución de código en la red del equipo, acceso a Docker y a los secretos. Mitigaciones: solo los jobs `desplegar` y `revertir` usan `self-hosted`, y `cd.yml` no se dispara con `pull_request`; esos jobs usan el environment `produccion`, limitado a `main` y tags `v*`; `main` está protegida con Pull Request y aprobación; se exige aprobación para workflows de colaboradores externos; el runner corre con un usuario sin privilegios de administrador; y el contenedor de la aplicación corre sin root, sin capacidades y con sistema de archivos de solo lectura.

### 5. ¿Qué tendrían que cambiar para pasar de despliegue continuo a entrega continua?

Agregar una aprobación humana antes de producción: en el environment `produccion` activar **Required reviewers**. El pipeline seguiría construyendo, firmando y publicando cada versión automáticamente (siempre lista para desplegar), pero el job `desplegar` esperaría a que un integrante apruebe. También se puede crear un environment `pruebas` con despliegue automático y dejar la aprobación solo para `produccion`.

### 6. ¿Qué ataque evita la verificación de la firma que no evita el escaneo de la imagen?

La **sustitución de la imagen**: alguien con acceso al registro (por ejemplo con una credencial filtrada) sube una imagen propia con una etiqueta que parece legítima, o mueve una etiqueta existente a otro digest. Esa imagen puede no tener ninguna CVE conocida —puede contener una puerta trasera escrita a mano— y Trivy la aprobaría. La firma comprueba **quién la construyó**: solo se despliega lo que firmó `cd.yml` de nuestro repositorio, y por digest, así que mover una etiqueta tampoco sirve.

### Aprendizajes y conexión con el Proyecto 3

Lo más valioso del taller fue ver que cada control es un **umbral versionado en el repositorio** y no una configuración escondida en GitHub: los mismos scripts (`sca.sh`, `secretos.sh`, `umbral-sast.sh`, `slo.sh`) dan el mismo resultado en mi máquina y en el pipeline. Para el Proyecto 3 voy a copiar la estructura de un job por control, de forma que cada uno aparezca como check obligatorio del ruleset, y los scripts de despliegue, prueba de humo y reversión, adaptando la prueba de humo al flujo principal del sistema.

También aprendí que el pipeline solo protege lo que está escrito como prueba. El ejercicio 5 pasó todas las pruebas del Pull Request y solo lo detuvo el SLO medido contra el entorno desplegado; y una regla de ArchUnit que nadie escribió (por ejemplo, prohibir `java.net..` en el dominio) no detiene nada. Por eso en el proyecto voy a traducir al menos dos decisiones del ADR a reglas automáticas y el SLO a `thresholds` de k6, y a registrar cada excepción de seguridad en `docs/seguridad.md` con su justificación, en lugar de bajar un umbral.

Por último, trabajando de forma individual comprobé el límite de la protección de `main`: sin una segunda persona, la aprobación del Pull Request se reemplazó por un *bypass* de administrador, de modo que la revisión humana depende de la disciplina de fusionar solo con los cinco checks en verde. En un equipo real esa aprobación es la última defensa frente a cambios que ninguna prueba cubre.
