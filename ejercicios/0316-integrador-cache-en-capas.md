# Integrador: Cache en capas

> Ejercicio 0316 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0316-integrador-cache-en-capas`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Cache con Redis, Memcached y CDN de Imágenes en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, una galería que sirve imágenes y datos desde tres niveles de cache.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Cache con Redis** (`0313-redis-cache`) — estructuras, vencimiento e invalidación
- **Memcached** (`0314-memcached`) — cache simple repartida por hash
- **CDN de Imágenes** (`0315-cdn-images`) — variantes de imágenes en el borde

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

La clave incluye la versión del contenido, así que publicar algo nuevo no obliga a borrar nada.

## El caso difícil

Vence una clave muy pedida en los tres niveles a la vez y todo cae sobre la base.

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

- **Repo:** `patricioarmesto/0316-integrador-cache-en-capas`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
