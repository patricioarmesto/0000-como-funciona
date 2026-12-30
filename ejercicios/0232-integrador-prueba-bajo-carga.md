# Integrador: Prueba de usuario bajo carga

> Ejercicio 0232 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0232-integrador-prueba-bajo-carga`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une k6 Load Testing, Locust y Playwright E2E en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un banco de pruebas que recorre la aplicación como un usuario mientras otros miles la cargan.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **k6 Load Testing** (`0229-k6`) — carga con umbrales que aprueban o rechazan
- **Locust** (`0230-locust`) — usuarios simulados con comportamiento propio
- **Playwright E2E** (`0231-playwright`) — recorridos en el navegador

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

Las tres herramientas comparten un id de corrida, para cruzar lo que vio el usuario con la carga de ese momento.

## El caso difícil

La carga da bien en promedio, pero el recorrido real falla porque un paso solo usado por el navegador se satura.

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

- **Repo:** `patricioarmesto/0232-integrador-prueba-bajo-carga`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
