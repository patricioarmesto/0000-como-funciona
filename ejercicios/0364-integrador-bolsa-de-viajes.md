# Integrador: Bolsa de viajes

> Ejercicio 0364 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0364-integrador-bolsa-de-viajes`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Asignación de Drivers, Matching de Marketplace y Subastas en Tiempo Real en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un mercado donde choferes ofertan por viajes publicados.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Asignación de Drivers** (`0361-patron-018-asignación-de-drivers`) — chofer más conveniente
- **Matching de Marketplace** (`0362-patron-019-matching-de-marketplace`) — cruce de oferta y demanda
- **Subastas en Tiempo Real** (`0363-patron-020-subastas-en-tiempo-real`) — ofertas con cierre

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

La oferta ganadora reserva al chofer antes de confirmar el viaje.

## El caso difícil

Un chofer gana dos subastas que cierran en el mismo segundo.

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

- **Repo:** `patricioarmesto/0364-integrador-bolsa-de-viajes`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
