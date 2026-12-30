# Integrador: Recomendaciones sin trampas

> Ejercicio 0348 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0348-integrador-recomendaciones-sin-trampas`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Recomendaciones Colaborativas, Detección de Spam y Moderación de Contenido en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, una comunidad que recomienda contenido y saca de circulación lo abusivo.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Recomendaciones Colaborativas** (`0345-patron-006-recomendaciones-colaborativas`) — recomendaciones por usuarios parecidos
- **Detección de Spam** (`0346-patron-007-detección-de-spam`) — puntaje de spam
- **Moderación de Contenido** (`0347-patron-008-moderación-de-contenido`) — cola de revisión humana

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

El veredicto de moderación se publica como evento y corrige las señales de recomendación.

## El caso difícil

Una red de cuentas falsas empuja un contenido que después se da de baja.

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

- **Repo:** `patricioarmesto/0348-integrador-recomendaciones-sin-trampas`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
