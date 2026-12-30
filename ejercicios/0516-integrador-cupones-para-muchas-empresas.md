# Integrador: Cupones para muchas empresas

> Ejercicio 0516 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0516-integrador-cupones-para-muchas-empresas`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Cupones de descuento, ngrok y Salesforce en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, una plataforma de cupones que prueba integraciones desde el equipo local.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Cupones de descuento** (`0513-cupones-de-descuento`) — tope de usos
- **ngrok** (`0514-ngrok`) — túnel a un puerto local
- **Salesforce** (`0515-salesforce`) — datos por empresa

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

El túnel queda atado a una sola empresa y a un entorno de prueba.

## El caso difícil

Un webhook de prueba consume un cupón real de otra empresa.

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

- **Repo:** `patricioarmesto/0516-integrador-cupones-para-muchas-empresas`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
