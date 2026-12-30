# Integrador: Medidores que facturan

> Ejercicio 0096 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0096-integrador-medidores-facturados`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une IoT con ClickHouse, Billing con ClickHouse y CDC con Kafka en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un sistema que recibe lecturas de medidores, calcula el consumo y emite la factura.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **IoT con ClickHouse** (`0093-clickhouse-iot`) — lecturas de miles de dispositivos
- **Billing con ClickHouse** (`0094-clickhouse-billing`) — consumo agregado y tarifas
- **CDC con Kafka** (`0095-kafka-cdc`) — cambios de la base publicados en Kafka

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

Los cambios de tarifa y de cliente viajan como eventos con fecha de vigencia, y la factura guarda qué versión usó.

## El caso difícil

Un medidor sin conexión manda lecturas de un mes que ya se facturó.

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

- **Repo:** `patricioarmesto/0096-integrador-medidores-facturados`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
