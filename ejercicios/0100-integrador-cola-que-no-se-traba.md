# Integrador: Procesador que no se traba

> Ejercicio 0100 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0100-integrador-cola-que-no-se-traba`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Orden y Duplicados con Kafka, Retry con Kafka y Dead Letter Topic con Kafka en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un procesador de pedidos que respeta el orden, reintenta lo que falla y aparta lo que no tiene arreglo.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Orden y Duplicados con Kafka** (`0097-kafka-order`) — orden por clave y detección de duplicados
- **Retry con Kafka** (`0098-kafka-retry`) — reintentos con espera creciente
- **Dead Letter Topic con Kafka** (`0099-kafka-dlt`) — mensajes apartados para revisar y reenviar

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

Cada mensaje lleva su clave, número de secuencia y cantidad de intentos cuando pasa entre topics.

## El caso difícil

Falla el segundo de cinco eventos del mismo pedido y los otros tres no pueden adelantarse.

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

- **Repo:** `patricioarmesto/0100-integrador-cola-que-no-se-traba`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
