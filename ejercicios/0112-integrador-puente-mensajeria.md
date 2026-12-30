# Integrador: Puente entre tres mensajerías

> Ejercicio 0112 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0112-integrador-puente-mensajeria`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Pub/Sub, RabbitMQ y NATS en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un sistema de avisos que combina suscripciones, colas de trabajo y mensajes livianos.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Pub/Sub** (`0109-pubsub`) — suscripciones con confirmación y vencimiento
- **RabbitMQ** (`0110-rabbitmq`) — colas con ruteo y prioridades
- **NATS** (`0111-nats`) — publicación rápida y pedido con respuesta

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

Un sobre común lleva id, origen y vencimiento, y el puente confirma en el origen recién cuando el destino aceptó.

## El caso difícil

El puente se cae entre la entrega en el destino y la confirmación en el origen.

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

- **Repo:** `patricioarmesto/0112-integrador-puente-mensajeria`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
