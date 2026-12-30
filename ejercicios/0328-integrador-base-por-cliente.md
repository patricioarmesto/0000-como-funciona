# Integrador: Una base por cliente

> Ejercicio 0328 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0328-integrador-base-por-cliente`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une PlanetScale, Neon y Turso en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, una plataforma que le da a cada cliente su base y prueba los cambios de esquema en una rama.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **PlanetScale** (`0325-planetscale`) — cambios de esquema sin bloqueo
- **Neon** (`0326-neon`) — ramas y cómputo que se apaga
- **Turso** (`0327-turso`) — bases chicas y réplicas cercanas

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

Un catálogo guarda en qué versión de esquema está cada base, y la aplicación soporta la actual y la anterior.

## El caso difícil

La migración falla en el cliente ciento veinte de trescientos.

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

- **Repo:** `patricioarmesto/0328-integrador-base-por-cliente`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
