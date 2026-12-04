# Arquitectura

Resumen para orientarse. El detalle completo (modelo 4+1, contrato v1 y matriz de fallos) está en el [informe de la Entrega 1](https://github.com/JoniMora/final-pdc/blob/main/docs/entrega-1/informe.md) y en el [documento de arquitectura](https://github.com/JoniMora/final-pdc/blob/main/docs/arquitectura.md).

## La idea en cinco puntos

1. **Admisión rápida, decisión de a una.** La API registra la reserva como `pendiente` y responde `202`. La decisión la toma un worker que consume comandos de RabbitMQ de a uno y descuenta el cupo con un `UPDATE` condicional atómico (Queue-Based Load Leveling).
2. **Sin doble escritura.** Ni la API ni el worker publican en el broker: escriben cada cambio en la tabla `cambios` dentro de su transacción (Transactional Outbox). El relay es el único que la lee, la secuencia y publica.
3. **Un único registro de cambios.** La tabla `cambios` es a la vez outbox, feed de reconciliación (`GET /v1/cambios`) y auditoría.
4. **Continuidad del tenant.** Si la base de un consumidor cae, sigue operando contra la API (contingencia) y al volver se reconcilia desde el feed.
5. **Sin punto único de falla en los datos.** MySQL primario con réplica semisíncrona `AFTER_SYNC`: todo lo confirmado existe en dos nodos (RPO = 0).

## Componentes

![Diagrama de despliegue](https://github.com/JoniMora/final-pdc/blob/main/docs/entrega-1/arquitectura.png?raw=true)

El diagrama es el de la Entrega 1; los componentes marcados se agregaron después.

| Contenedor | Rol |
|---|---|
| `traefik` | Gateway y descubrimiento de servicios: encuentra las instancias de la API y balancea (E4). Única entrada, por HTTPS |
| `socket-proxy` | Solo lecturas de la API de Docker para Traefik (E5) |
| `api` | API pública v1 y administración de tenants. Sin estado propio: escala horizontalmente (E6) |
| `relay` | Outbox: secuenciador del feed, publicador y barredor |
| `worker` | Comandos `reservar` y `cancelar`: asignación atómica e idempotente. Uno por partición de comandos (E6) |
| `notificador` | Webhooks firmados con reintentos escalonados y circuit breaker por tenant (E6) |
| `rabbitmq` | Comandos particionados por actividad, entregas de webhooks, colas de espera y DLQ |
| `mysql-primary` / `mysql-replica` | Persistencia del servicio, réplica semisíncrona en solo lectura |
| `redis` | Límite de tasa global y caché de autenticación de la API (E6) |
| `prometheus` / `grafana` | Métricas de todos los componentes y dashboard (E6) |
| `aula` / `aula-db` | Cliente de referencia (e-learning) con su propia base PostgreSQL |
| `canchas` / `eventos` | Dos clientes de referencia livianos (final): turnos de fútbol 5 y entradas a eventos. Un mismo código con dos perfiles, un tenant cada uno, sin base propia: arman su vista con el feed y los webhooks |

Cuatro redes: `publica` (simula internet), `interna` (broker y bases del servicio), `tenant` (privada del cliente) y `docker` (solo Traefik y el proxy del socket). La única interfaz entre el servicio y sus consumidores es HTTP, en ambos sentidos, y desde la Entrega 5 todo enlace va cifrado con TLS.

## Qué agregó cada entrega

| Entrega | Se agregó |
|---|---|
| E4 | Contratos formales (OpenAPI y AsyncAPI) verificados en CI, Traefik con descubrimiento de servicios, cancelación y webhooks firmados |
| E5 | Login de personas y roles en Aula, permisos por clave, administración de tenants, límite de tasa, TLS en todos los saltos, matriz de fallos y failover medido |
| E6 | Redis (límite global y caché), particiones por actividad, circuit breaker por tenant, admisión por lotes, Prometheus y Grafana, carga y fallos medidos con k6 |
| Final | Todo con un comando (`sistema.js demo`), failover del primario con un comando, Canchas y Eventos: tres clientes a la vez, con métricas por tenant en Grafana |

Las razones de cada elección están en [[Decisiones]]; los patrones, con su evidencia, en el [documento de patrones](https://github.com/JoniMora/final-pdc/blob/main/docs/entrega-6/patrones.md).
