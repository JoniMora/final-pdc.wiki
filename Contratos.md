# Contratos

Los componentes se comunican solo a través de contratos formales, versionados en [`reserva-cupos/contrato/`](https://github.com/JoniMora/final-pdc/tree/main/reserva-cupos/contrato). Ninguno define a mano la forma de un mensaje o de una respuesta: la toma del contrato.

| Contrato | Qué define | Versión |
|---|---|---|
| [`openapi.yaml`](https://github.com/JoniMora/final-pdc/blob/main/reserva-cupos/contrato/openapi.yaml) | API pública REST v1 y webhooks (OpenAPI 3.1) | 1.1.0 |
| [`asyncapi.yaml`](https://github.com/JoniMora/final-pdc/blob/main/reserva-cupos/contrato/asyncapi.yaml) | Mensajes de RabbitMQ entre relay, worker y notificador (AsyncAPI 3.0) | 1.0.0 |
| [`CHANGELOG.md`](https://github.com/JoniMora/final-pdc/blob/main/reserva-cupos/contrato/CHANGELOG.md) | Qué cambió en cada versión y por qué es compatible | — |

Documentación navegable: **https://jonimora.github.io/final-pdc/** (se publica sola cuando el contrato cambia en `main`).

## Mapa de contratos

| Interfaz | Lado que produce | Lado que consume | Contrato | Cómo se verifica cada lado |
|---|---|---|---|---|
| Aula → API (REST) | API | Aula | `openapi.yaml` · `paths` | API: valida cada solicitud y respuesta (`express-openapi-validator`) y Schemathesis en CI. Aula: cliente derivado del contrato, probado contra un mock de Prism. |
| Notificador → tenant (webhook) | Notificador | Receptor de Aula | `openapi.yaml` · `webhooks` + firma `X-Firma` | Notificador: prueba contra un receptor que aplica las reglas del contrato. Aula: prueba con eventos firmados según el contrato. |
| Relay → worker (AMQP) | Relay | Worker | `asyncapi.yaml` · `ComandoReservar`, `ComandoCancelar` | Ajv en el productor y en el consumidor; un mensaje fuera de contrato va a la DLQ. |
| Relay → notificador (AMQP) | Relay | Notificador | `asyncapi.yaml` · `EntregaWebhook` (reutiliza `EventoReserva` de OpenAPI) | Ajv en el productor y en el consumidor. |
| API y worker → relay (outbox) | API, worker | Relay | Tabla `cambios` (`01-esquema.sql`) | Esquema SQL y permisos por columna de cada usuario MySQL. |
| Traefik → API (descubrimiento) | API | Traefik | Etiquetas de Docker y `/health` | Health check cada 5 s. |

## Cómo cambiar un contrato

1. Editar el contrato y el `CHANGELOG.md`. Un cambio compatible sube la versión menor; uno incompatible exige versión mayor (y `/v2` en la API).
2. Comprobar localmente: `pruebas/contrato/oasdiff.sh origin/main` desde `reserva-cupos`.
3. Abrir la PR. El CI la rechaza si el contrato es inválido, si hay un cambio incompatible o si la API o Aula dejan de cumplirlo. CODEOWNERS pide la aprobación del otro integrante.
4. Si oasdiff marca un cambio que en la práctica no rompe a nadie, se justifica en el CHANGELOG y se agrega a `oasdiff-excepciones.txt` en la misma PR.

## Herramientas

| Herramienta | Para qué |
|---|---|
| Redocly CLI | Lint de `openapi.yaml`. |
| AsyncAPI CLI | Validación de `asyncapi.yaml` y armado del documento publicado. |
| express-openapi-validator | La API valida solicitudes y respuestas en ejecución. |
| Ajv (en `compartido/`) | Validación de mensajes, respuestas y eventos en los demás componentes. |
| Schemathesis | Genera solicitudes desde el contrato y verifica que la API real lo cumpla. |
| Prism | Mock de la API generado del contrato, para probar Aula sin la API real. |
| oasdiff | Detecta cambios incompatibles entre dos versiones del contrato. |
