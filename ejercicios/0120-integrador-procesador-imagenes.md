# Integrador: Procesador de imágenes con capacidad fija

> Ejercicio 0120 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0120-integrador-procesador-imagenes`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Semáforo Distribuido, Worker Pool y Cola con Backpressure en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un servicio que procesa imágenes sin pasarse del límite de un proveedor externo.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Semáforo Distribuido** (`0117-concurrency-semaphore`) — permisos limitados entre varias instancias
- **Worker Pool** (`0118-concurrency-worker-pool`) — grupo de workers con cierre ordenado
- **Cola con Backpressure** (`0119-concurrency-queue`) — cola acotada que frena a quien envía

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

Cada trabajo toma lugar en la cola, después un worker y recién al final un permiso, siempre en ese orden.

## El caso difícil

Un worker muere con un permiso tomado y la capacidad baja de a uno hasta frenar todo.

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

- **Repo:** `patricioarmesto/0120-integrador-procesador-imagenes`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
