# Integrador: Billetera de solo consulta

> Ejercicio 0612 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0612-integrador-billetera-de-solo-consulta`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Authy, Etherscan y Tailscale en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, un visor privado de direcciones protegido por doble factor.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Authy** (`0609-authy`) — códigos de un uso
- **Etherscan** (`0610-etherscan`) — bloques y saldos
- **Tailscale** (`0611-tailscale`) — red privada

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

El visor nunca maneja claves de firma y solo se llega por la red propia.

## El caso difícil

Se reemplaza un bloque y el saldo mostrado deja de existir.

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

- **Repo:** `patricioarmesto/0612-integrador-billetera-de-solo-consulta`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
