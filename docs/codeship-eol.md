# Codeship y la guía académica

La guía del curso menciona Codeship como plataforma de integración continua en la nube. **No se configuró un proyecto en Codeship** porque el producto ya no está en servicio.

## Fuente oficial

CloudBees declara el fin de soporte de CloudBees CodeShip a partir de enero de 2026:

- https://docs.cloudbees.com/docs/cloudbees-common/latest/cloudbees-codeship-eol

La pantalla de acceso de CodeShip indica fin de vida el 31 de enero de 2026 y sugiere migrar a CloudBees Unify (plataforma comercial, no usada en este proyecto académico).

## Qué no se hizo

No se creó cuenta, pipeline ni captura de un build de Codeship. Inventar esa integración sería una evidencia falsa.

## Alternativa ya existente

El repositorio usa **GitHub Actions** (`.github/workflows/ci.yml`), con ejecuciones reales en entregas anteriores. Ese flujo cubre el papel de CI alojada que Codeship ocupaba en la guía, sujeto a la aceptación del profesor.
