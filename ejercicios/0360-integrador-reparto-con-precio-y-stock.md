# Integrador: Reparto con precio y stock

> Ejercicio 0360 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0360-integrador-reparto-con-precio-y-stock`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Pricing Dinámico, Inventario Predictivo y Optimización de Rutas en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, una distribuidora que ajusta precio, repone y planifica entregas.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Pricing Dinámico** (`0357-patron-015-pricing-dinámico`) — precio según demanda
- **Inventario Predictivo** (`0358-patron-016-inventario-predictivo`) — demanda futura por producto
- **Optimización de Rutas** (`0359-patron-017-optimización-de-rutas`) — orden de visitas

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

El plan del día fija una versión de precio, stock y ruta.

## El caso difícil

El precio baja, la demanda sube y la ruta ya salió con poco stock.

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

- **Repo:** `patricioarmesto/0360-integrador-reparto-con-precio-y-stock`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
