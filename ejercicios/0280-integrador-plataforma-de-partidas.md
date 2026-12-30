# Integrador: Plataforma de partidas entre usuarios

> Ejercicio 0280 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0280-integrador-plataforma-de-partidas`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Epic Games, Roblox y Lichess en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, una plataforma donde los usuarios crean juegos, juntan jugadores y compiten con ranking.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Epic Games** (`0277-epic-games`) — cuentas, amigos y lanzador
- **Roblox** (`0278-roblox`) — mundos creados por usuarios y moneda propia
- **Lichess** (`0279-lichess`) — partidas por turnos con reloj y rating

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

El servidor valida cada jugada con las reglas del juego creado, sin confiar en su código.

## El caso difícil

El juego de un usuario declara ganador a su propio autor para subirle el rating.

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

- **Repo:** `patricioarmesto/0280-integrador-plataforma-de-partidas`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
