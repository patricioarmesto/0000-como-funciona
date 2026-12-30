# Integrador: Ahorro que se ve en la factura interna

> Ejercicio 0248 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0248-integrador-ahorro-que-se-cobra`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Optimización de Costos Cloud, Kubecost y Billing Interno en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un sistema que recomienda ahorros, reparte el costo del cluster y lo factura a cada equipo.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Optimización de Costos Cloud** (`0245-finops-optimizacion`) — recomendaciones de tamaño y recursos ociosos
- **Kubecost** (`0246-finops-kubecost`) — costo por namespace y por servicio
- **Billing Interno** (`0247-finops-billing`) — factura interna con ajustes

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

Recomendación, costo repartido y factura usan el mismo período y la misma versión de precios.

## El caso difícil

Se aplica un ahorro a mitad de mes y la factura interna ya estaba emitida.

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

- **Repo:** `patricioarmesto/0248-integrador-ahorro-que-se-cobra`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
