# Integrador: Marketplace con subastas

> Ejercicio 0016 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0016-integrador-marketplace-subastas`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Mercado Libre, Amazon y eBay en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, una tienda donde el mismo producto se puede vender a precio fijo o por subasta.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Mercado Libre** (`0013-mercadolibre`) — publicaciones y compra a precio fijo
- **Amazon** (`0014-amazon`) — carrito y reserva de stock durante el pago
- **eBay** (`0015-ebay`) — subasta con ofertas y cierre por horario

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

`stock.reserved` y `stock.released` son el único camino para tocar el stock, venga de donde venga la venta.

## El caso difícil

La última unidad se compra a precio fijo en el mismo segundo en que cierra la subasta.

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

- **Repo:** `patricioarmesto/0016-integrador-marketplace-subastas`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
