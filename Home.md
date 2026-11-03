# Taller DevSecOps y Despliegue Continuo

[![CD](https://github.com/DanielForero14/DYAS-DevSecOps/actions/workflows/cd.yml/badge.svg)](https://github.com/DanielForero14/DYAS-DevSecOps/actions/workflows/cd.yml)

## Integrante

| Nombre | Correo institucional |
|---|---|
| Daniel Felipe Forero Sánchez | danielforsa@unisabana.edu.co |

> El taller se desarrolló de forma **individual**. Como GitHub no permite aprobar un Pull Request propio, el ruleset `proteger-main` exige 1 aprobación y los cinco checks, y el rol *Repository admin* está en la lista de *bypass* solo para Pull Requests. Cada Pull Request se fusionó únicamente después de ver los cinco checks en verde; los Pull Requests de los ejercicios 1 a 4 se cerraron sin fusionar.

## Propósito

Construir, sobre un servicio de reservas de salas (Java 21 + Spring Boot, arquitectura hexagonal y PostgreSQL), un pipeline de entrega continua y segura: cada cambio se compila, se prueba, se verifica contra las reglas de arquitectura, pasa cuatro controles de seguridad (CodeQL, Trivy para dependencias, Gitleaks y Trivy para la imagen), se publica como imagen versionada y firmada en GHCR y se despliega automáticamente en un runner autohospedado, donde se valida con una prueba de humo y con el SLO. Si algo falla, el sistema vuelve solo a la versión anterior.

## Contenido

1. [El pipeline](El-pipeline)
2. [Arquitectura verificada](Arquitectura-verificada)
3. [Controles de seguridad](Controles-de-seguridad)
4. [Despliegue](Despliegue)
5. [Reversión](Reversion)
6. [Cadena de suministro (opcional)](Cadena-de-suministro)
7. [Reflexión final](Reflexion-final)

- Repositorio: https://github.com/DanielForero14/DYAS-DevSecOps
- Historial de Actions: https://github.com/DanielForero14/DYAS-DevSecOps/actions
