# Integrador: Bandeja multilingüe

> Ejercicio 0352 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0352-integrador-bandeja-multilingue`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Traducción Automática, Resumen Automático y Clasificación de Texto en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, una bandeja que traduce, resume y clasifica mensajes en cualquier idioma.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Traducción Automática** (`0349-patron-009-traducción-automática`) — traducción con idioma detectado
- **Resumen Automático** (`0350-patron-010-resumen-automático`) — resumen con largo acotado
- **Clasificación de Texto** (`0351-patron-011-clasificación-de-texto`) — etiquetas con nivel de confianza

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

Cada resultado guarda la versión del texto y del modelo que lo produjo.

## El caso difícil

La clasificación cambia según se use el texto original o el traducido.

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

- **Repo:** `patricioarmesto/0352-integrador-bandeja-multilingue`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
