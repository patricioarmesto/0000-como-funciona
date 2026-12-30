# Integrador: Horas a factura

> Ejercicio 0876 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0876-integrador-horas-a-factura`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Toggl, Xero y Optimizador de consultas en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un estudio que pasa horas a facturas y las concilia rápido.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Toggl** (`0873-toggl`) — un temporizador activo
- **Xero** (`0874-xero`) — conciliación bancaria
- **Optimizador de consultas** (`0875-optimizador-de-consultas`) — plan de consulta

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

Cada hora se factura una vez, con el id de la línea.

## El caso difícil

Estadísticas viejas eligen un plan lento y el cierre se superpone con el siguiente.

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

- **Repo:** `patricioarmesto/0876-integrador-horas-a-factura`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
