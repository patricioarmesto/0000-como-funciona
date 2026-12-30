# Integrador: Un trabajo, tres tableros

> Ejercicio 0164 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0164-integrador-un-trabajo-tres-tableros`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Trello, Asana y Jira en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, equipos que ven el mismo trabajo como tarjetas, tareas o incidencias.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Trello** (`0161-trello`) — tablero con tarjetas y orden manual
- **Asana** (`0162-asana`) — proyectos, responsables y dependencias
- **Jira** (`0163-jira`) — flujo de estados configurable

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

Hay un solo registro de trabajo, y cada tablero traduce su columna a un estado del flujo.

## El caso difícil

Se arrastra una tarjeta a una columna que el flujo del otro equipo no permite.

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

- **Repo:** `patricioarmesto/0164-integrador-un-trabajo-tres-tableros`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
