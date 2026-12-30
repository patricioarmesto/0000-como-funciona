# Integrador: Descanso con recomendaciones

> Ejercicio 0296 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0296-integrador-descanso-con-ia`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Calm, Whoop y OpenAI API Gateway en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, una aplicación que lee datos de sueño y propone una rutina con un modelo de lenguaje.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Calm** (`0293-calm`) — contenido de audio y rutinas
- **Whoop** (`0294-whoop`) — señales del cuerpo y puntaje de recuperación
- **OpenAI API Gateway** (`0295-openai-api`) — gateway con límites, costos y proveedor de respaldo

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

Al modelo le llegan resúmenes sin identidad, y cada recomendación guarda con qué datos se hizo.

## El caso difícil

El modelo no responde o sugiere algo fuera de los límites seguros, y la rutina igual tiene que salir.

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

- **Repo:** `patricioarmesto/0296-integrador-descanso-con-ia`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
