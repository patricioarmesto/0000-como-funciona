# Integrador: Infraestructura declarada de punta a punta

> Ejercicio 0200 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0200-integrador-infraestructura-declarada`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Kubernetes, Docker Hub y Terraform Cloud en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un entorno donde infraestructura, imágenes y aplicaciones se describen y se aplican en orden.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Kubernetes** (`0197-kubernetes`) — programación de contenedores y reconciliación
- **Docker Hub** (`0198-docker-hub`) — registro de imágenes por capas
- **Terraform Cloud** (`0199-terraform-cloud`) — plan, estado remoto y aprobación

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

La infraestructura publica sus salidas, la imagen se fija por digest y el cluster consume las dos cosas.

## El caso difícil

Se borra una imagen vieja que una vuelta atrás todavía necesita.

No aparece en ninguno de los tres ejercicios por separado.

## Conceptos que ejercitás

- Contratos de eventos entre módulos
- Consistencia entre partes con datos propios
- Fallas parciales y compensación
- Idempotencia de punta a punta

## Stack

Go + React + Docker Compose, y del stack fijo solo lo que el problema pida.

## Alcance y decisiones de diseño

Se construye lo mínimo de cada parte para que la unión sea real. Quedan fuera de alcance a propósito: repetir lo que ya se vio en los tres ejercicios, integraciones con los productos originales, Schema Registry, Exactly-Once y monitoreo de producción.

## Cómo probar

1. Correr `docker compose up` y completar el flujo principal de punta a punta
2. Apagar uno de los módulos, seguir usando el resto y volver a prenderlo
3. Provocar el caso difícil y verificar que los datos de las tres partes coinciden

## Cierre del ciclo

- Revisar los ADRs de los tres ejercicios y corregir los que quedaron ambiguos
- Anotar qué decisión cambió al integrar y por qué

## Repo

- **Repo:** `patricioarmesto/0200-integrador-infraestructura-declarada`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
