# Integrador: Analítica y rendimiento en un tablero

> Ejercicio 0084 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0084-integrador-analitica-y-rendimiento`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une New Relic, Mini Google Analytics con ClickHouse y CDC con ClickHouse en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un tablero que cruza visitas, velocidad del sitio y ventas tomadas de la base.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **New Relic** (`0081-new-relic`) — tiempos de respuesta y errores por transacción
- **Mini Google Analytics con ClickHouse** (`0082-clickhouse-mini-analytics`) — visitas, páginas y eventos
- **CDC con ClickHouse** (`0083-clickhouse-cdc`) — cambios de Postgres replicados en ClickHouse

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

Las tres fuentes se cruzan por hora y por página, y cada una informa hasta qué momento está completa.

## El caso difícil

La réplica de ventas viene diez minutos atrasada y el tablero muestra una caída que no existe.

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

- **Repo:** `patricioarmesto/0084-integrador-analitica-y-rendimiento`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
