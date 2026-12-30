# Integrador: Exportación de datos protegida

> Ejercicio 0220 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0220-integrador-exportacion-protegida`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une WAF con ModSecurity, Rate Limit por Auth y Export GDPR en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un portal donde cada persona descarga sus datos sin que nadie abuse del servicio.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **WAF con ModSecurity** (`0217-waf`) — reglas que filtran pedidos maliciosos
- **Rate Limit por Auth** (`0218-rate-limit-auth`) — límites por usuario e intentos fallidos
- **Export GDPR** (`0219-gdpr-export`) — recopilación y entrega de datos personales

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

La exportación es un trabajo asincrónico con enlace de un solo uso, y los límites se aplican a la cuenta y no a la conexión.

## El caso difícil

Alguien con una sesión robada pide exportar todos los datos de la cuenta.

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

- **Repo:** `patricioarmesto/0220-integrador-exportacion-protegida`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
