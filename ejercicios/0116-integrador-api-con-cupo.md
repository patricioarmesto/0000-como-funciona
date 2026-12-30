# Integrador: API con cupo compartido

> Ejercicio 0116 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0116-integrador-api-con-cupo`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Redpanda, Rate Limiter y Distributed Lock en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, una API pública que limita por cliente, encola pedidos y ejecuta cada trabajo en una sola instancia.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Redpanda** (`0113-redpanda`) — log de eventos compatible con Kafka
- **Rate Limiter** (`0114-concurrency-rate-limiter`) — límite de pedidos por cliente
- **Distributed Lock** (`0115-concurrency-lock`) — lock con vencimiento entre instancias

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

El pedido aceptado consume cupo una sola vez y lleva el fencing token de quien lo ejecuta.

## El caso difícil

Una instancia se pausa, pierde el lock y vuelve creyendo que todavía lo tiene.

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

- **Repo:** `patricioarmesto/0116-integrador-api-con-cupo`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
