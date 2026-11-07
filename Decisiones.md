# Decisiones

Decisiones de organización y de arquitectura para las Entregas 4 a la final, confirmadas el 07/11/2026. Las decisiones de las entregas anteriores están en el [informe de la Entrega 1](https://github.com/JoniMora/final-pdc/blob/main/docs/entrega-1/informe.md) y en cada `docs/entrega-N/README.md`.

## Organización

| # | Decisión | Por qué |
|---|---|---|
| D1 | Tags `v4-middleware`, `v5-seguridad`, `v6-escalabilidad` y `v7-final` | La consigna pide un tag o release por entrega. El Módulo 6 no tiene plantilla pero se congela en su propio tag; la final usa la plantilla "Entrega 6 · Integración final" |
| D2 | `/docs` tiene el documento de cada módulo; la Wiki es el portal y el proceso | `/docs` queda versionado con cada tag y las certificaciones ya lo enlazan; la Wiki no duplica contenido |
| D3 | GitHub Projects con milestones por entrega y sprints de una semana | Uso real del tablero ágil (15% de la nota junto con la documentación) |
| D4 | Issue → rama → PR a `main` → aprobación del otro integrante → **merge del autor** | Trazabilidad de quién hizo cada parte; cada uno es responsable de integrar lo suyo |
| D5 | Reparto cruzado: cada contrato tiene un responsable distinto de cada lado, y los dos tocan infraestructura en todas las entregas | Demuestra el desacople por contrato (E4) y prepara a ambos para la defensa individual |
| D6 | La consigna, las plantillas y las certificaciones no se versionan | Son material de contexto de la cátedra |
| D7 | Las Entregas 0 a 3 no tuvieron devoluciones | La cátedra confirmó que lo trabajado estaba bien; las de E4 a E6 se cargan como issues `devolucion` |

## Arquitectura

| # | Decisión | Por qué | Alternativas descartadas |
|---|---|---|---|
| A1 | Primero el contrato: OpenAPI 3.1 (REST y webhooks), AsyncAPI 3.0 (RabbitMQ) y JSON Schema compartido, verificados en CI | Es lo que evalúa la E4: desacople por contrato explícito, no por acuerdos informales | Documentar después de implementar |
| A2 | **Traefik** (proveedor Docker) como gateway y mecanismo de descubrimiento | Una sola herramienta resuelve el descubrimiento (E4), la terminación TLS (E5) y el balanceo con escalado horizontal (E6) | Consul + HAProxy (dos herramientas nuevas en vez de una); registro propio en Node |
| A3 | Failover del primario redirigiendo el alias de red `mysql-primary` al nodo promovido | Los clientes no cambian su configuración y no se agrega otro componente | Enrutar MySQL a través del gateway (suma un punto único de falla) |
| A4 | Autenticación en dos niveles: el servicio autentica tenants (claves con scopes y rol administrador) y Aula autentica personas (JWT, roles docente y alumno) | Cumple autenticación y autorización sin que el servicio conozca a los usuarios finales, que es la premisa de la arquitectura | OAuth2 completo en el servicio (expansión de alcance) |
| A5 | TLS en todos los saltos, también los internos (MySQL, replicación y AMQP), con una CA local | La plantilla E5 pide cifrado "entre componentes" | Cifrar solo el tráfico HTTP |
| A6 | Patrones de E6: se documentan los cinco existentes y se agregan Circuit Breaker y Cache-aside con Redis | Son los que se pueden medir con evidencia | — |
| A7 | Evidencia de E6 con Prometheus, Grafana y el reporte HTML de k6 | La consigna pide métricas y gráficos | Solo la salida de texto de k6 |
| A8 | El límite de tasa entra en la E5 (mitigación de DoS) y el particionado en la E6 (donde se mide) | Cada uno se presenta en la entrega donde se evalúa | Mantener el orden del plan de la Entrega 0 |
