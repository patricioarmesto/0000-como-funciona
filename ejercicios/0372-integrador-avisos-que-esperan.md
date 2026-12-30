# Integrador: Avisos que esperan

> Ejercicio 0372 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0372-integrador-avisos-que-esperan`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Presencia en Vivo, Notificaciones Inteligentes y Digest Diario en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un sistema que avisa al instante a quien está y resume a quien no.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Presencia en Vivo** (`0369-patron-024-presencia-en-vivo`) — quién está conectado
- **Notificaciones Inteligentes** (`0370-patron-025-notificaciones-inteligentes`) — canal y momento de cada aviso
- **Digest Diario** (`0371-patron-026-digest-diario`) — resumen de lo pendiente

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

Cada aviso tiene un único estado: visto, enviado o reservado para el resumen.

## El caso difícil

La persona se conecta mientras se arma su resumen y recibe todo dos veces.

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

- **Repo:** `patricioarmesto/0372-integrador-avisos-que-esperan`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
