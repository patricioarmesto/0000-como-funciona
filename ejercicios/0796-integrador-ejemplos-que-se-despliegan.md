# Integrador: Ejemplos que se despliegan

> Ejercicio 0796 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0796-integrador-ejemplos-que-se-despliegan`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une CodePen, Bloom filter y Spinnaker en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un editor de ejemplos que evita duplicados y publica por etapas.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **CodePen** (`0793-codepen`) — código aislado
- **Bloom filter** (`0794-bloom-filter`) — descarte rápido
- **Spinnaker** (`0795-spinnaker`) — publicación gradual

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

El filtro solo evita trabajo: la duda siempre se confirma contra la base.

## El caso difícil

Un falso positivo impide publicar un ejemplo nuevo.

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

- **Repo:** `patricioarmesto/0796-integrador-ejemplos-que-se-despliegan`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
