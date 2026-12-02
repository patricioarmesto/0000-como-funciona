# ¿Cómo funciona Three Buckets?

> Ejercicio 0004 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Comunidad** | Track: **Finanzas / Simulación** | Fecha: **26 Jan 2027 — 13:00 ART** | Repo: `como-funciona/0004-three-buckets`

## Aprende construyendo

En este ejercicio no leés sobre el modelo de tres buckets. Lo construís en chiquito, corriendo en `localhost:8080`, y lo probás con datos históricos para entender por qué está diseñado así.

Si terminás este ejercicio, entendés cómo funciona un simulador de retiro con reglas Guyton-Klinger por dentro, no solo cómo se usa.

## Qué vas a construir

Un prototipo funcional de Three Buckets, con frontend + API + persistencia, que puedas correr con un solo comando:

```bash
docker compose up --build
# Abrir http://localhost:8080
```

El prototipo incluye:

- **Frontend** en TypeScript + React + Vite + Tailwind + shadcn/ui, con configuración, simulación y plan próximo año
- **API** en Fastify, con endpoints de simulación, planificación y corridas guardadas
- **Persistencia** en SQLite para guardar corridas
- **Datos de mercado** incluidos para simular con series históricas SPY/QQQ, bonos e inflación

El caso que lo vende: podés comparar escenarios y ver cómo las reglas de retiro reaccionan año a año.

## Conceptos que ejercitás

- Modelo de 3 buckets (B1 cash, B2 bonos, B3 equity)
- Reglas de retiro Guyton-Klinger
- Guardrails de preservación y prosperidad
- Simulación histórica con datos de mercado
- Modelo de dinero en centavos enteros con redondeo half-up

Cada concepto tiene implementación explícita en el código para explicar **por qué** está hecho así, no solo **qué** hace.

## Qué resuelve Three Buckets

Three Buckets resuelve un problema de planificación de retiro: cómo retirar plata a lo largo del tiempo sin agotar la cartera demasiado rápido ni dejar de ajustar cuando el mercado cambia.

En este ejercicio, ese problema está aislado: un simulador con reglas claras, datos históricos y resultados visibles.

## Flujo

1. Usuario configura parámetros y escenario en el frontend
2. Frontend llama a la API de simulación o plan próximo año
3. API ejecuta el modelo con datos de mercado y reglas Guyton-Klinger
4. El resultado vuelve con métricas, series y estado de buckets
5. Usuario puede guardar, compartir o comparar corridas

> Flujo detallado, arquitectura y prompt completo para Claude en el repo `0004-three-buckets`.
> Este archivo es la definición del ejercicio en formato Portfolio. El código completo vive en su repo.

## Arquitectura

```
Frontend React
   |
API (Fastify)
   |
SQLite + datos de mercado incluidos
```

Ver `README.md` del repo `0004-three-buckets` para el detalle completo de este ejercicio.

## Stack

TypeScript + React + Vite + Tailwind + shadcn/ui + Fastify + SQLite + Docker Compose

Solo tecnologías que están en el repo. Sin tecnologías de más.

## Decisiones clave

- **Modelo en centavos** — el dinero se modela en enteros para evitar errores de punto flotante
- **Reglas Guyton-Klinger** — la lógica de retiro usa guardrails en lugar de un retiro fijo ingenuo
- **Persistencia simple** — SQLite alcanza para corridas guardadas en un prototipo local
- **Qué queda fuera** — auth, multi-tenant, Monte Carlo y jobs en background quedan fuera a propósito

## Alcance y decisiones de diseño

Alcance: Ejercicio de System Design. Decisiones intencionales. Los patrones avanzados de producción están fuera de alcance a propósito para mantener el ejercicio legible. No son omisiones por desconocimiento.

## Qué NO implementamos

- Cuentas de usuario, auth o aislamiento multi-tenant
- Monte Carlo o forecasting
- Runtime de Python
- Jobs en background o colas

Si el ejercicio es sobre uno de esos patrones, ahí sí se implementa y se explica.

## Cómo probar

1. Correr `docker compose up --build` y abrir `localhost:8080`
2. Ejecutar una simulación con la configuración por defecto
3. Probar el modo "Plan próximo año" y comparar el resultado con la simulación histórica
4. Guardar una corrida y verificar que persiste tras reiniciar el contenedor

## ADRs

El repo `0004-three-buckets` no incluye ADRs. Las decisiones de paridad están documentadas en `docs/parity-notes.md`.

## Repo

- **Repo:** `como-funciona/0004-three-buckets`
- **Índice general:** `../README.md`
- **Estado:** Terminado
