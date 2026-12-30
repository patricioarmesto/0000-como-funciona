# Integrador: Ofertas que llegan a tiempo

> Ejercicio 0256 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0256-integrador-ofertas-en-el-borde`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Edge Workers, Cache Móvil y Push Notifications en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, una tienda que personaliza en el borde, guarda en el teléfono y avisa por push.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Edge Workers** (`0253-edge-workers`) — lógica cerca del usuario
- **Cache Móvil** (`0254-edge-cache-mobile`) — cache en el dispositivo con vencimiento
- **Push Notifications** (`0255-push-notifications`) — envío y apertura de notificaciones

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

La notificación lleva la versión del contenido, para que ni el borde ni el teléfono muestren una anterior.

## El caso difícil

Un push manda a todos a la misma oferta en el momento en que se vence la cache del borde.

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

- **Repo:** `patricioarmesto/0256-integrador-ofertas-en-el-borde`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
