# Integrador: Moda con factura segura

> Ejercicio 0620 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0620-integrador-moda-con-factura-segura`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une FreshBooks, Zara y WAL y recuperación en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, una cadena que factura y repone aun con cortes de luz.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **FreshBooks** (`0617-freshbooks`) — numeración sin saltos
- **Zara** (`0618-zara`) — reposición por variante
- **WAL y recuperación** (`0619-wal-y-recuperacion`) — recuperación tras un corte

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

Venta, factura y reposición entran como un solo registro del log.

## El caso difícil

Se corta la luz con el número tomado y la factura sin emitir.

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

- **Repo:** `patricioarmesto/0620-integrador-moda-con-factura-segura`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
