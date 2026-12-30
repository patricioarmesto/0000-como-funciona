# Integrador: Editor asistido de punta a punta

> Ejercicio 0064 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0064-integrador-editor-asistido`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une GitHub Copilot, Windsurf y v0 en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un editor que completa mientras se escribe, aplica cambios en varios archivos y genera componentes con vista previa.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **GitHub Copilot** (`0061-copilot`) — autocompletado con latencia baja
- **Windsurf** (`0062-windsurf`) — cambios coordinados en varios archivos
- **v0** (`0063-v0`) — generación de interfaz con vista previa

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

Toda sugerencia es un diff calculado sobre una versión del archivo, y solo se aplica si esa versión sigue vigente.

## El caso difícil

El usuario edita un archivo mientras un cambio de cinco archivos se está aplicando.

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

- **Repo:** `patricioarmesto/0064-integrador-editor-asistido`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
