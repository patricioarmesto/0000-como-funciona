# Integrador: Trabajos con precio sugerido

> Ejercicio 0984 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0984-integrador-trabajos-con-precio-sugerido`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Fiverr, Tráfico en sombra y Hopper en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un mercado de servicios que prueba en sombra un predictor de precios.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Fiverr** (`0981-fiverr`) — entrega y revisiones
- **Tráfico en sombra** (`0982-trafico-en-sombra`) — copia de pedidos
- **Hopper** (`0983-hopper`) — precio previsto

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

La sugerencia en sombra se guarda y nunca llega al comprador.

## El caso difícil

El pedido copiado crea un trabajo real.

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

- **Repo:** `patricioarmesto/0984-integrador-trabajos-con-precio-sugerido`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
