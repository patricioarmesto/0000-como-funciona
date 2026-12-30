# Integrador: Selección en dos regiones

> Ejercicio 0856 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0856-integrador-seleccion-en-dos-regiones`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Greenhouse, Amazon Route 53 y Join de streams en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un sistema de candidatos que sigue si cae una región y cruza evaluaciones.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Greenhouse** (`0853-greenhouse`) — etapas y evaluaciones
- **Amazon Route 53** (`0854-route-53`) — desvío por DNS
- **Join de streams** (`0855-join-de-streams`) — cruce de flujos desfasados

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

La evaluación espera a su entrevista un tiempo máximo.

## El caso difícil

El DNS desvía a la otra región y la entrevista llega después de cerrar la ventana.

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

- **Repo:** `patricioarmesto/0856-integrador-seleccion-en-dos-regiones`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
