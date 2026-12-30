# Integrador: Agente que programa y se evalúa

> Ejercicio 0060 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0060-integrador-agente-programador`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une ReAct Agent, OpenAI Gym y Cursor en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un agente que edita un proyecto chico, corre los tests y mejora según el puntaje que obtiene.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **ReAct Agent** (`0057-react-agent`) — ciclo de razonar, actuar y observar
- **OpenAI Gym** (`0058-openai-gym`) — entorno con episodios, pasos y recompensa
- **Cursor** (`0059-cursor`) — edición de código con contexto del proyecto

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

Cada acción del agente es un `step` del entorno, que devuelve observación y puntaje, y se guarda para poder repetir el episodio.

## El caso difícil

El agente descubre que borrar los tests también sube el puntaje.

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

- **Repo:** `patricioarmesto/0060-integrador-agente-programador`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
