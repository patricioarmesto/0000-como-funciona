# Integrador: Canales con proveedor de respaldo

> Ejercicio 0332 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0332-integrador-canales-intercambiables`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Realtime con Supabase, Ably y Pusher en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un servicio de mensajes en vivo que puede cambiar de proveedor sin perder mensajes.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Realtime con Supabase** (`0329-supabase-realtime`) — cambios de la base enviados en vivo
- **Ably** (`0330-ably`) — historial y recuperación al reconectar
- **Pusher** (`0331-pusher`) — canales, presencia y eventos de cliente

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

Cada mensaje lleva número de secuencia por canal, asignado por el servidor propio y no por el proveedor.

## El caso difícil

Un proveedor se cae y medio canal se muda antes que la otra mitad.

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

- **Repo:** `patricioarmesto/0332-integrador-canales-intercambiables`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
