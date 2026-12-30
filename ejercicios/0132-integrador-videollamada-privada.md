# Integrador: Videollamadas con chat cifrado

> Ejercicio 0132 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Avanzado** | Track: **Integrador** | Repo: `patricioarmesto/0132-integrador-videollamada-privada`

## Aprende integrando

Este ejercicio no presenta una marca nueva. Une Signal, Zoom y Google Meet en un solo producto, para trabajar lo que ninguno muestra por separado: qué pasa en las uniones.

## Qué vas a construir

En `localhost:3000`, una sala de reuniones con chat que el servidor no puede leer.

```bash
docker compose up
# Abrir http://localhost:3000
```

## Qué aporta cada ejercicio

- **Signal** (`0129-signal`) — mensajes cifrados de extremo a extremo
- **Zoom** (`0130-zoom`) — sala de video con anfitrión y sala de espera
- **Google Meet** (`0131-google-meet`) — ingreso por enlace desde el navegador

El repo es autocontenido: incluye una versión mínima de cada parte y no depende de los otros tres.

## Dónde se unen

La lista de participantes de la sala decide quién recibe la clave del chat, y la clave cambia cuando esa lista cambia.

## El caso difícil

Sacan a un participante y no debe poder leer lo que se escribe después, aunque siga conectado al video.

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

- **Repo:** `patricioarmesto/0132-integrador-videollamada-privada`
- **Índice general:** `../README.md`
- **Estado:** Por hacer
