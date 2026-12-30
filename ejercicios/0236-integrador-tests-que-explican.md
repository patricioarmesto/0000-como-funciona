# Integrador: Tests que explican la falla

> Ejercicio 0236 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0236-integrador-tests-que-explican`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Cypress, Contract Testing con Pact y Tracing con OpenTelemetry en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, una suite que cuando falla dice qué servicio rompió qué acuerdo.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Cypress** (`0233-cypress`) — pruebas de interfaz
- **Contract Testing con Pact** (`0234-contract-testing`) — contratos entre consumidor y proveedor
- **Tracing con OpenTelemetry** (`0235-observability-tracing`) — trazas distribuidas

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

Cada test envía su id en la traza, y cada tramo se asocia al contrato que ejercita.

## El caso difícil

El test de interfaz falla a veces, el contrato pasa siempre y solo la traza muestra el orden que lo causa.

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

- **Repo:** `patricioarmesto/0236-integrador-tests-que-explican`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
