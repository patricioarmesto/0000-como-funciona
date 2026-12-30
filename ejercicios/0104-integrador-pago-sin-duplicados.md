# Integrador: Pago sin pérdidas ni duplicados

> Ejercicio 0104 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0104-integrador-pago-sin-duplicados`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Idempotent Processing con Kafka, Exactly-Once con Kafka y Transactional Outbox con Kafka en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un flujo de cobro donde ningún evento se pierde ni se aplica dos veces.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Idempotent Processing con Kafka** (`0101-kafka-idempotent`) — consumidor que registra lo ya procesado
- **Exactly-Once con Kafka** (`0102-kafka-exactly-once`) — transacciones de Kafka entre topics
- **Transactional Outbox con Kafka** (`0103-kafka-outbox`) — evento guardado en la misma transacción que el dato

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

El outbox garantiza que el evento sale, la transacción de Kafka cubre topic a topic y la tabla de procesados protege la escritura final en Postgres.

## El caso difícil

El proceso muere después de escribir en Postgres y antes de confirmar el offset.

No aparece en ninguno de los tres ejercicios por separado.

## Conceptos que ejercitás

- Contratos de eventos entre módulos
- Consistencia entre partes con datos propios
- Fallas parciales y compensación
- Idempotencia de punta a punta

## Stack

Go + React + Docker Compose, y del stack fijo solo lo que el problema pida.

## Alcance y decisiones de diseño

Se construye lo mínimo de cada parte para que la unión sea real. Quedan fuera de alcance a propósito: repetir lo que ya se vio en los tres ejercicios, integraciones con los productos originales, Schema Registry y monitoreo de producción.

## Cómo probar

1. Correr `docker compose up` y completar el flujo principal de punta a punta
2. Apagar uno de los módulos, seguir usando el resto y volver a prenderlo
3. Provocar el caso difícil y verificar que los datos de las tres partes coinciden

## Cierre del ciclo

- Revisar los ADRs de los tres ejercicios y corregir los que quedaron ambiguos
- Anotar qué decisión cambió al integrar y por qué

## Repo

- **Repo:** `patricioarmesto/0104-integrador-pago-sin-duplicados`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
