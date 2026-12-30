# Integrador: Un stream en dos plataformas

> Ejercicio 0108 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0108-integrador-streams-dos-plataformas`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Monitoreo de Kafka en Producción, Kafka Streams y Kinesis en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un cálculo en vivo que corre sobre Kafka y sobre un stream con shards, con el mismo tablero de salud.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Monitoreo de Kafka en Producción** (`0105-kafka-monitoring`) — atraso de consumidores y alertas
- **Kafka Streams** (`0106-kafka-streams`) — ventanas y estado local
- **Kinesis** (`0107-kinesis`) — shards, checkpoints y cambio de capacidad

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

Las dos plataformas informan el atraso en segundos y no en cantidad de mensajes, para poder compararlas.

## El caso difícil

Un shard se divide en dos mientras hay una ventana abierta.

No aparece en ninguno de los tres ejercicios por separado.

## Conceptos que ejercitás

- Contratos de eventos entre módulos
- Consistencia entre partes con datos propios
- Fallas parciales y compensación
- Idempotencia de punta a punta

## Stack

Go + React + Docker Compose, y del stack fijo solo lo que el problema pida.

## Alcance y decisiones de diseño

Se construye lo mínimo de cada parte para que la unión sea real. Quedan fuera de alcance a propósito: repetir lo que ya se vio en los tres ejercicios, integraciones con los productos originales, Schema Registry, Exactly-Once y la operación real de un cluster.

## Cómo probar

1. Correr `docker compose up` y completar el flujo principal de punta a punta
2. Apagar uno de los módulos, seguir usando el resto y volver a prenderlo
3. Provocar el caso difícil y verificar que los datos de las tres partes coinciden

## Cierre del ciclo

- Revisar los ADRs de los tres ejercicios y corregir los que quedaron ambiguos
- Anotar qué decisión cambió al integrar y por qué

## Repo

- **Repo:** `patricioarmesto/0108-integrador-streams-dos-plataformas`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
