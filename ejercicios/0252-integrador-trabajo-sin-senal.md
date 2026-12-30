# Integrador: Trabajo de campo sin señal

> Ejercicio 0252 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0252-integrador-trabajo-sin-senal`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Offline First con PWA, Sync con SQLite y Offline en React Native en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, una aplicación para relevar datos sin conexión desde el navegador y el teléfono.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Offline First con PWA** (`0249-offline-first`) — service worker y cola de cambios
- **Sync con SQLite** (`0250-sqlite-sync`) — cambios locales con SQLite
- **Offline en React Native** (`0251-react-native-offline`) — almacenamiento y cola en el teléfono

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

Cada cambio es una operación con id, autor y versión base, igual en los dos clientes.

## El caso difícil

La misma persona edita la misma ficha en el teléfono y en la notebook, las dos sin conexión.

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

- **Repo:** `patricioarmesto/0252-integrador-trabajo-sin-senal`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
