# Integrador: Competencia con foro

> Ejercicio 0964 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0964-integrador-competencia-con-foro`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Comentarios anidados, Kaggle y Google Zanzibar en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, una competencia de datos con discusión y permisos por equipo.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Comentarios anidados** (`0961-comentarios-anidados`) — árbol de respuestas
- **Kaggle** (`0962-kaggle`) — puntaje oculto
- **Google Zanzibar** (`0963-google-zanzibar`) — permisos por relaciones

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

Pertenecer al equipo define qué hilos y qué puntajes se ven.

## El caso difícil

Sacan a alguien del equipo y sigue viendo el hilo por una cache.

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

- **Repo:** `patricioarmesto/0964-integrador-competencia-con-foro`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
