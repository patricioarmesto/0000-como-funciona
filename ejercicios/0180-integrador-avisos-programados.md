# Integrador: Avisos que aparecen y vencen a horario

> Ejercicio 0180 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0180-integrador-avisos-programados`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Pastebin, Calendario con Timezones y Vercel en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, una cartelera donde cada aviso aparece y vence a una hora local, y cada cambio del sitio se prueba con vista previa.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Pastebin** (`0177-pastebin`) — textos con enlace corto y vencimiento
- **Calendario con Timezones** (`0178-zoom-scheduler`) — calendario recurrente con cambios de horario
- **Vercel** (`0179-vercel`) — despliegues inmutables, vistas previas y rollback

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

Cada versión de la aplicación declara con qué esquema de base funciona, y las vistas previas usan datos propios.

## El caso difícil

Se vuelve a la versión anterior cuando ya hay avisos guardados con el formato nuevo.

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

- **Repo:** `patricioarmesto/0180-integrador-avisos-programados`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
