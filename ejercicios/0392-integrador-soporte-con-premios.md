# Integrador: Soporte con premios

> Ejercicio 0392 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0392-integrador-soporte-con-premios`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Programa de puntos, Stack Overflow y Work stealing en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, una comunidad de ayuda que paga puntos por respuestas útiles.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Programa de puntos** (`0389-programa-de-puntos`) — ledger de puntos
- **Stack Overflow** (`0390-stack-overflow`) — preguntas, votos y respuesta aceptada
- **Work stealing** (`0391-work-stealing`) — reparto de preguntas entre expertos

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

Los puntos salen de un evento de aceptación y se revierten con otro.

## El caso difícil

Se cambia la respuesta aceptada cuando los puntos ya se canjearon.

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

- **Repo:** `patricioarmesto/0392-integrador-soporte-con-premios`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
