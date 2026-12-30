# Integrador: Datos que vencen aunque algo falle

> Ejercicio 0228 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0228-integrador-datos-que-vencen`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Retención de Datos, Enmascaramiento de PII y Chaos Monkey en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un sistema que enmascara y elimina datos a tiempo, probado con fallas provocadas.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Retención de Datos** (`0225-data-retention`) — políticas de retención por tipo de dato
- **Enmascaramiento de PII** (`0226-pii-masking`) — enmascarado y tokens reversibles
- **Chaos Monkey** (`0227-chaos-monkey`) — fallas provocadas de forma controlada

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

Cada dato lleva clasificación y fecha de vencimiento desde que entra.

## El caso difícil

Se apaga el proceso de borrado a la mitad y hay que probar que no quedaron datos vencidos a la vista.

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

- **Repo:** `patricioarmesto/0228-integrador-datos-que-vencen`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
