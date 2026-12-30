# Integrador: Maratón de series en viaje

> Ejercicio 0732 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0732-integrador-maraton-de-series-en-viaje`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une TV Time, KAYAK y Apache Druid en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un buscador de vuelos que sugiere qué ver según la duración.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **TV Time** (`0729-tv-time`) — progreso por episodio
- **KAYAK** (`0730-kayak`) — proveedores lentos
- **Apache Druid** (`0731-druid`) — eventos atrasados

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

La sugerencia usa vuelos parciales y se corrige cuando llega el resto.

## El caso difícil

El vuelo elegido cambia de duración después de armada la lista.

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

- **Repo:** `patricioarmesto/0732-integrador-maraton-de-series-en-viaje`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
