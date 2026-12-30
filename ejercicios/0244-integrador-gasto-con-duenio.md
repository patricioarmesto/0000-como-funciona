# Integrador: Gasto con dueño

> Ejercicio 0244 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0244-integrador-gasto-con-duenio`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Dashboard FinOps, Alertas de Costo y Tagging de Costos en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un panel que asigna cada gasto a un equipo y avisa antes de pasarse.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Dashboard FinOps** (`0241-finops-dashboard`) — gasto por servicio y período
- **Alertas de Costo** (`0242-finops-alerts`) — presupuestos y anomalías
- **Tagging de Costos** (`0243-finops-tagging`) — etiquetas obligatorias y reglas de reparto

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

El costo se guarda crudo y la asignación se calcula aparte, para poder corregirla hacia atrás.

## El caso difícil

Una etiqueta mal puesta manda el gasto de un mes al equipo equivocado.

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

- **Repo:** `patricioarmesto/0244-integrador-gasto-con-duenio`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
