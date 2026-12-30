# Integrador: Observabilidad propia sobre ClickHouse

> Ejercicio 0088 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0088-integrador-observabilidad-propia`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Logs con ClickHouse, Métricas con ClickHouse y Dashboard Realtime con ClickHouse en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, una plataforma que guarda logs y métricas y los muestra en vivo.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Logs con ClickHouse** (`0085-clickhouse-logs`) — ingesta y búsqueda de logs
- **Métricas con ClickHouse** (`0086-clickhouse-metrics`) — series de métricas con distintas resoluciones
- **Dashboard Realtime con ClickHouse** (`0087-clickhouse-realtime`) — dashboard que se actualiza solo

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

Logs y métricas comparten las mismas etiquetas, para pasar de un pico en el gráfico a los logs de ese minuto.

## El caso difícil

Un error en bucle genera un millón de logs y no debe frenar la llegada de métricas.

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

- **Repo:** `patricioarmesto/0088-integrador-observabilidad-propia`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
