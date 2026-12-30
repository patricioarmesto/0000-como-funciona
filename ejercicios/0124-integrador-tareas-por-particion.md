# Integrador: Tareas programadas por partición

> Ejercicio 0124 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0124-integrador-tareas-por-particion`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Leader Election, Cron Distribuido y Sharding en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un planificador que reparte tareas periódicas entre nodos y sigue andando si uno se cae.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Leader Election** (`0121-concurrency-leader-election`) — elección de un líder con mandato numerado
- **Cron Distribuido** (`0122-concurrency-cron`) — ejecución única por horario
- **Sharding** (`0123-concurrency-sharding`) — reparto de tareas por clave

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

El líder asigna particiones con su número de mandato, y cada ejecución se registra por tarea y horario.

## El caso difícil

El líder cambia justo en el minuto en que tocaba correr y las particiones se están moviendo.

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

- **Repo:** `patricioarmesto/0124-integrador-tareas-por-particion`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
