# Glosario

| Término | Significado en este proyecto |
|---|---|
| **Tenant** | Organización que consume el servicio con su propia clave de API. Aula es el tenant de referencia |
| **Actividad** | Recurso con capacidad limitada: una materia, un partido, un turno |
| **Reserva** | Asignación de un cupo de una actividad a un participante. Estados: `pendiente`, `confirmada`, `rechazada`, `cancelada`, `fallida` |
| **Participante** | Identificador opaco que define el tenant (por ejemplo, el legajo de un alumno) |
| **`metadata`** | JSON de hasta 16 KB que el servicio guarda y devuelve sin interpretar |
| **Admisión** | Registrar que alguien *quiere* un cupo: rápida y en paralelo; responde `202` |
| **Decisión** | Determinar si lo *obtiene*: la toma el worker de a una, con un `UPDATE` condicional |
| **`Idempotency-Key`** | Cabecera obligatoria al reservar: un reintento con la misma clave devuelve la misma reserva |
| **Outbox** | La tabla `cambios`, escrita en la misma transacción que cada cambio de estado |
| **Relay** | Único proceso que lee el outbox: secuencia los cambios y publica comandos y webhooks |
| **Feed** | `GET /v1/cambios?desde=N`: los cambios de un tenant en orden de secuencia |
| **Secuencia / versión** | La secuencia ordena el feed; la versión de cada entidad permite descartar cambios viejos o repetidos |
| **Webhook** | `POST` del notificador al tenant por cada cambio, firmado con HMAC-SHA256 (`X-Firma`) |
| **Replay** | Reenviar un mensaje viejo capturado. Se evita con la marca de tiempo firmada y una ventana de 5 minutos |
| **DLQ** | *Dead letter queue*: cola donde terminan los mensajes que no se pudieron procesar |
| **Exchange de hash consistente** | Reparte los comandos entre particiones según `actividad_id`, así una actividad siempre va a la misma cola |
| **Semisíncrona `AFTER_SYNC`** | El primario no confirma el `COMMIT` hasta que la réplica acusa recibo |
| **RPO / RTO** | Datos que se pueden perder / tiempo que tarda en recuperarse el servicio ante una falla |
| **Failover** | Promover la réplica a primario cuando el primario cae |
| **Contingencia** | Modo de Aula cuando cae su base: opera leyendo y escribiendo contra la API |
| **Reconciliación** | Al volver su base, Aula aplica el feed desde su punto de control |
| **Punto de control** | Última secuencia del feed que Aula aplicó |
| **Contrato** | Especificación formal de una interfaz: OpenAPI (REST y webhooks), AsyncAPI (mensajes) y JSON Schema |
| **Gateway** | Traefik: único punto de entrada HTTP; descubre y balancea las instancias de la API |
| **Descubrimiento de servicios** | Mecanismo por el que un componente encuentra las instancias disponibles de otro sin configurarlas a mano |
| **Scope** | Permiso asociado a una clave de API (por ejemplo, `reservas:escribir`) |
| **Problem Details** | Formato de errores HTTP según la RFC 9457 |
