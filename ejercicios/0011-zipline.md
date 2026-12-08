# ¿Cómo funciona Zipline?

> Ejercicio 0011 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Logística / Drones** | Fecha: **16 Mar 2027 — 13:00 ART** | Repo: `como-funciona/0011-zipline`

## Aprende construyendo

En este ejercicio no leés sobre Zipline. Lo construís en chiquito, corriendo en `localhost:3000`, y lo rompés a propósito para entender por qué está diseñado así.

Si terminás este ejercicio, entendés cómo funciona Zipline por dentro, no solo cómo se usa.

## Qué vas a construir

Un prototipo funcional de Zipline, con backend + frontend + infra, que puedas correr con un solo comando:

```bash
docker compose up
# Abrir http://localhost:3000
```

El prototipo incluye:

- **Frontend** en TypeScript + React + Vite + Tailwind, con la pantalla principal del producto
- **Backend** en Go, con la API y el flujo completo
- **Botón para romperlo** — simulación de tráfico, doble click, fallo o conflicto, para ver el caso difícil
- **Panel en vivo** — estado, métricas y resultado, para ver qué pasó

El caso que lo vende: el ejercicio está diseñado para que el caso difícil ocurra en tu máquina, no en teoría.

## Conceptos que ejercitás

- Asignación del dron más cercano con batería suficiente
- Ruta y geofencing
- Telemetría en vivo con Kafka + WebSocket
- Máquina de estados de la entrega
- Fuente de verdad y reportes

Cada concepto tiene un comentario didáctico en el código que explica **por qué** está hecho así, no solo **qué** hace.

## Qué resuelve Zipline

Zipline resuelve un problema de escala, de concurrencia o de datos que no se ve en un tutorial simple.

En este ejercicio, ese problema está aislado: un solo flujo, una sola decisión difícil, un prototipo que lo muestra.

## Flujo

1. Usuario hace la acción principal en el frontend
2. Frontend llama a la API en Go
3. API valida, aplica la decisión clave del ejercicio (idempotencia, cache, batch, dedup, etc.)
4. Se guarda en la base correcta para ese caso
5. Se publica evento si el track lo usa
6. Frontend muestra el resultado en vivo

> Flujo detallado, arquitectura y prompt completo para Claude en el repo `0011-zipline`.
> Este archivo es la definición del ejercicio en formato Portfolio. El código completo vive en su repo.

## Arquitectura

```
Frontend React
   |
API (Go)
   |
Postgres + Redis + Kafka + ClickHouse / Qdrant según track
```

Ver `README.md` del repo `0011-zipline` para el diagrama en texto completo de este ejercicio.

## Stack

Go + React + Postgres + Redis + Kafka + ClickHouse + Docker Compose

Solo tecnologías que están en `docker-compose.yml`. Sin tecnologías de más.

## Decisiones clave

- **Una decisión central** — la que hace que este ejercicio valga la pena
- **Fuente de verdad** — dónde vive el dato que no se puede perder
- **Cache vs base** — qué va en Redis y qué va en Postgres / ClickHouse
- **Qué queda fuera** — a propósito, para mantener el ejercicio legible

## Alcance y decisiones de diseño

Alcance: Ejercicio de System Design. Decisiones intencionales. Los patrones avanzados de producción están fuera de alcance a propósito para mantener el ejercicio legible. No son omisiones por desconocimiento.

## Qué NO implementamos

- Integración real con el producto original
- Transactional Outbox, DLT, Exactly-Once, monitoreo de producción, salvo que el ejercicio sea específicamente sobre ese patrón
- Escalado real multi-región

Si el ejercicio es sobre uno de esos patrones, ahí sí se implementa y se explica.

## Cómo probar

1. Correr `docker compose up` y abrir `localhost:3000`
2. Hacer la acción principal una vez, ver que funciona
3. Hacer la acción difícil: doble click, 100 requests en paralelo, o simular fallo, y ver que el sistema se comporta como se explica en el README
4. Revisar los comentarios didácticos en el código para entender el por qué

## ADRs

En el repo `0011-zipline`:

- `docs/adr/ADR-001-asignacion-por-bateria.md`
- `docs/adr/ADR-002-telemetria-con-kafka.md`
- `docs/adr/ADR-003-geofencing-simple.md`
- `docs/adr/ADR-004-fuera-de-alcance.md`

Formato estándar de ADR en todos los ejercicios.

## Repo

- **Repo:** `como-funciona/0011-zipline`
- **Índice general:** `../README.md`
- **Estado:** Terminado
