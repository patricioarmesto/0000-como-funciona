# Integrador: Reunión masiva

> Ejercicio 0520 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0520-integrador-reunion-masiva`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une When2meet, NGINX y Autoscaling en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, una página de coordinación que escala cuando todos responden a la vez.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **When2meet** (`0517-when2meet`) — cruce de disponibilidades
- **NGINX** (`0518-nginx`) — conexiones con pocos procesos
- **Autoscaling** (`0519-autoscaling`) — más instancias según demanda

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

Las conexiones se drenan antes de quitar una instancia.

## El caso difícil

Baja la demanda y se apaga la instancia con respuestas sin guardar.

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

- **Repo:** `patricioarmesto/0520-integrador-reunion-masiva`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
