# ¿Cómo funciona Calendly?

> Ejercicio 0008 de 1024 del curso ¿Cómo funciona...?
> Nivel: **Comunidad** | Track: **Agenda / Concurrencia** | Fecha: **23 Feb 2027 — 13:00 ART** | Repo: `como-funciona/0008-calendly`

## Aprende construyendo

En este ejercicio no leés sobre Calendly. Lo construís en chiquito, corriendo en `localhost:3000`, y lo rompés a propósito para entender por qué está diseñado así.

## Qué vas a construir

Un mini Calendly que corre con un solo comando:

```bash
docker compose up
# Abrir http://localhost:3000
```

- **Host** — disponibilidad de lunes a viernes, en su timezone
- **Reserva pública** — `/book/patricio`, con los horarios en el timezone del invitado
- **Dashboard** — cancelar, reprogramar y ver las reservas por día
- **Para romperlo** — diez reservas simultáneas del mismo horario: entra una sola

## Conceptos que ejercitás

- UTC y timezones
- Doble booking y condiciones de carrera
- Hold temporal con TTL
- Notificación asincrónica

## Decisiones clave

- **Guardar en UTC** y convertir solo al mostrar
- **Índice único parcial** en Postgres como garantía contra el doble booking
- **Hold en Redis** mientras el invitado completa el formulario
- **Kafka** para el email simulado y el reporte en ClickHouse

## Stack

Go + React + Postgres + Redis + Kafka + ClickHouse + Docker Compose

## Alcance y decisiones de diseño

Quedan fuera de alcance a propósito: login, Google Calendar, Zoom, pagos, equipos, round robin, Transactional Outbox, DLT, Exactly-Once, Schema Registry y monitoreo de producción.

## Cómo probar

1. Correr `docker compose up` y abrir `localhost:3000/book/patricio`
2. Reservar un horario y verlo en `/dashboard`
3. Correr `./scripts/smoke.sh` para ver la carrera de reservas simultáneas

## ADRs

En el repo `0008-calendly`:

- `docs/adr/ADR-001-utc.md`
- `docs/adr/ADR-002-indice-unico-parcial.md`
- `docs/adr/ADR-003-hold-redis.md`
- `docs/adr/ADR-004-kafka.md`

## Repo

- **Repo:** `como-funciona/0008-calendly`
- **Índice general:** `../README.md`
- **Estado:** Terminado
