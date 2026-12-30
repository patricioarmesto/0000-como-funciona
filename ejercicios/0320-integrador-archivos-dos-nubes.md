# Integrador: Archivos en dos nubes

> Ejercicio 0320 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0320-integrador-archivos-dos-nubes`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Cloudflare R2, Mini S3 y MinIO en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un almacenamiento que copia cada objeto en dos destinos y puede seguir con uno solo.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Cloudflare R2** (`0317-cloudflare-r2`) — objetos servidos desde el borde
- **Mini S3** (`0318-s3-mini`) — subida por partes y URLs firmadas
- **MinIO** (`0319-minio`) — almacenamiento propio con redundancia

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

El catálogo en Postgres guarda hash y estado de cada copia, y un objeto existe cuando al menos una está verificada.

## El caso difícil

La subida termina en un destino y falla en el otro, y alguien borra el archivo en ese momento.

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

- **Repo:** `patricioarmesto/0320-integrador-archivos-dos-nubes`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
