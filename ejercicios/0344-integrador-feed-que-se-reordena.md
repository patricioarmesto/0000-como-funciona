# Integrador: Feed que se reordena

> Ejercicio 0344 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0344-integrador-feed-que-se-reordena`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Cola de Prioridad, Búsqueda con Filtros y Feed Personalizado en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un feed que combina filtros, relevancia y avisos urgentes.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Cola de Prioridad** (`0341-patron-003-cola-de-prioridad`) — orden de proceso según urgencia
- **Búsqueda con Filtros** (`0342-patron-004-búsqueda-con-filtros`) — filtros combinables
- **Feed Personalizado** (`0343-patron-005-feed-personalizado`) — orden según intereses

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

Cada ítem lleva prioridad, atributos y puntaje calculados por separado.

## El caso difícil

Una tanda de urgentes tapa el feed y deja sin proceso a todo lo demás.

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

- **Repo:** `patricioarmesto/0344-integrador-feed-que-se-reordena`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
