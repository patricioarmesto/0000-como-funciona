# Integrador: Calendario editorial

> Ejercicio 0156 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0156-integrador-calendario-editorial`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Buffer, Hootsuite y Notion en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un equipo que escribe en documentos y publica en varias redes desde un calendario.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Buffer** (`0153-buffer`) — cola de publicaciones por horario
- **Hootsuite** (`0154-hootsuite`) — varias cuentas, equipos y respuestas
- **Notion** (`0155-notion`) — documentos por bloques y bases con vistas

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

El documento es la fuente y cada publicación guarda la revisión que tomó.

## El caso difícil

El texto se corrige a la misma hora en que el scheduler lo está publicando.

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

- **Repo:** `patricioarmesto/0156-integrador-calendario-editorial`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
