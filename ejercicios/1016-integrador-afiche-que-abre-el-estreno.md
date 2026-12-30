# Integrador: Afiche que abre el estreno

> Ejercicio 1016 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/1016-integrador-afiche-que-abre-el-estreno`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Códigos QR dinámicos, Rundeck y Disney+ en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, una campaña con QR impreso que se activa por país a la hora del estreno.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Códigos QR dinámicos** (`1013-codigos-qr-dinamicos`) — destino que cambia
- **Rundeck** (`1014-rundeck`) — operación con aprobación
- **Disney+** (`1015-disney-plus`) — horarios por país

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

La activación es una operación aprobada que cambia destino y permiso juntos.

## El caso difícil

La activación queda a medias en la mitad de los países.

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

- **Repo:** `patricioarmesto/1016-integrador-afiche-que-abre-el-estreno`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
