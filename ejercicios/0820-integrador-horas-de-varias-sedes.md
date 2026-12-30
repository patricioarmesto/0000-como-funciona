# Integrador: Horas de varias sedes

> Ejercicio 0820 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0820-integrador-horas-de-varias-sedes`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Fichada de empleados, Hasura y Trino en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un reporte que cruza fichadas de bases distintas con permisos por jefe.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Fichada de empleados** (`0817-fichada-de-empleados`) — turnos y medianoche
- **Hasura** (`0818-hasura`) — permisos por fila
- **Trino** (`0819-trino`) — consulta entre bases

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

El permiso se aplica en cada base antes de cruzar los datos.

## El caso difícil

Una base no permite filtrar por jefe y trae todas las filas.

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

- **Repo:** `patricioarmesto/0820-integrador-horas-de-varias-sedes`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
