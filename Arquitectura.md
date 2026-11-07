# Arquitectura

Resumen para orientarse. El detalle completo (modelo 4+1, contrato v1 y matriz de fallos) está en el [informe de la Entrega 1](https://github.com/JoniMora/final-pdc/blob/main/docs/entrega-1/informe.md) y en el [README](https://github.com/JoniMora/final-pdc#readme).

## La idea en cinco puntos

1. **Admisión rápida, decisión de a una.** La API registra la reserva como `pendiente` y responde `202`. La decisión la toma un worker que consume comandos de RabbitMQ de a uno y descuenta el cupo con un `UPDATE` condicional atómico (Queue-Based Load Leveling).
2. **Sin doble escritura.** Ni la API ni el worker publican en el broker: escriben cada cambio en la tabla `cambios` dentro de su transacción (Transactional Outbox). El relay es el único que la lee, la secuencia y publica.
3. **Un único registro de cambios.** La tabla `cambios` es a la vez outbox, feed de reconciliación (`GET /v1/cambios`) y auditoría.
4. **Continuidad del tenant.** Si la base de un consumidor cae, sigue operando contra la API (contingencia) y al volver se reconcilia desde el feed.
5. **Sin punto único de falla en los datos.** MySQL primario con réplica semisíncrona `AFTER_SYNC`: todo lo confirmado existe en dos nodos (RPO = 0).

## Componentes

![Diagrama de despliegue](https://github.com/JoniMora/final-pdc/blob/main/docs/entrega-1/arquitectura.png?raw=true)

| Contenedor | Rol |
|---|---|
| `api` | API pública v1: autenticación por tenant, admisión, consultas, listado y feed |
| `relay` | Outbox: secuenciador del feed, publicador y barredor |
| `worker` | Comandos `reservar` (y `cancelar` desde la E4): asignación atómica e idempotente |
| `notificador` | Webhooks firmados con reintentos escalonados (desde la E4) |
| `rabbitmq` | Comandos, entregas de webhooks, colas de espera y DLQ |
| `mysql-primary` / `mysql-replica` | Persistencia del servicio, réplica semisíncrona en solo lectura |
| `aula` / `aula-db` | Cliente de referencia (e-learning) con su propia base PostgreSQL |

Tres redes: `publica` (simula internet), `interna` (broker y bases del servicio) y `tenant` (privada del cliente). La única interfaz entre el servicio y sus consumidores es HTTP, en ambos sentidos.

## Lo que se suma en las próximas entregas

| Entrega | Se agrega |
|---|---|
| E4 | Contratos formales (OpenAPI + AsyncAPI) verificados en CI, y **Traefik** como gateway con descubrimiento de servicios |
| E5 | Usuarios con JWT en Aula, permisos por clave, TLS en todos los saltos y failover del primario probado |
| E6 | Particionado por actividad, Redis, Circuit Breaker, Prometheus y Grafana, y escalado horizontal |

Las razones de cada elección están en [[Decisiones]].
