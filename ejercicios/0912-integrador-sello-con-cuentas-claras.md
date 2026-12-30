# Integrador: Sello con cuentas claras

> Ejercicio 0912 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0912-integrador-sello-con-cuentas-claras`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Bandcamp, SonarQube y Mercury en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un sello musical que reparte ingresos con doble firma y código auditado.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Bandcamp** (`0909-bandcamp`) — precio libre y reparto
- **SonarQube** (`0910-sonarqube`) — quality gate
- **Mercury** (`0911-mercury`) — aprobación múltiple

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

Cada reparto guarda la versión aprobada de la fórmula.

## El caso difícil

Se corrige la fórmula con un pago que tiene una sola firma.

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

- **Repo:** `patricioarmesto/0912-integrador-sello-con-cuentas-claras`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
