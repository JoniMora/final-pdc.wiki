# Cómo levantar el sistema

La guía completa está en [operación](https://github.com/JoniMora/final-pdc/blob/main/docs/operacion.md) (accesos, tenants, failover y problemas frecuentes) y las pruebas, en [pruebas](https://github.com/JoniMora/final-pdc/blob/main/docs/pruebas.md). Esta página es el resumen para arrancar.

## Requisitos

- Docker Desktop con Docker Compose 2.17 o superior.
- Node.js 22 o superior.
- OpenSSL (en Windows sirve el que trae Git).
- Git.

## Todo con un comando

```shell
git clone https://github.com/JoniMora/final-pdc.git
cd final-pdc/reserva-cupos
node scripts/sistema.js demo                    # una partición de comandos
node scripts/sistema.js demo --particiones 4    # cuatro, como las pruebas de la Entrega 6
```

Genera los certificados de una CA local y las credenciales en `seguridad/local/` (fuera de Git), levanta todo con TLS, configura la réplica y Grafana, crea un tenant para la demo y los de Canchas y Eventos, y comprueba que la API, Aula, Canchas, Eventos, la replicación semisincrónica, las particiones y Prometheus respondan. Termina con "Listo para la demo". No borra volúmenes; si venís de la Entrega 4 o anterior, empezá con `docker compose down -v`.

## Accesos locales

Todo por HTTPS con la CA local: para que el navegador no advierta, confiar en `seguridad/local/ca.crt`. Las credenciales están en `seguridad/local/accesos-locales.txt`.

| Qué | Dónde |
|---|---|
| API v1 y administración (por Traefik) | https://localhost:3000 |
| Aula | https://localhost:3001 |
| Canchas (turnos de fútbol 5) | https://localhost:3003 |
| Eventos (entradas) | https://localhost:3004 |
| Panel de Traefik | https://localhost:8080/dashboard/ |
| RabbitMQ (administración) | https://localhost:15672 |
| Prometheus | https://localhost:9090 |
| Grafana | https://localhost:3002 |

## La demo

```shell
node pruebas/final/escenario-mas-uno.js --pausas
```

El escenario +1: 500 alumnos sobre una materia de 10 cupos con la base de Aula caída. Ver [[Ensayos de la demo]].

A mano, con todo en pantalla: el [ensayo paso a paso](https://github.com/JoniMora/final-pdc/blob/main/docs/final/ensayo-paso-a-paso.md), en tres partes: se cae la base del cliente, tres clientes a la vez (Aula, Canchas y Eventos) y se cae nuestro servidor.

## Si se cae el primario

```shell
node scripts/sistema.js failover      # promueve la réplica y mide cuándo vuelve la escritura
node scripts/sistema.js restaurar     # vuelve a primario + réplica (borra los datos del entorno)
```

## Pruebas

| Qué | Comando |
|---|---|
| Pruebas de cada componente | `npm test` en cada carpeta de `servicios/`, `clientes/aula`, `clientes/vitrina` y `compartido` |
| Tres clientes a la vez (k6) | `docker compose run --rm k6 run -e CANCHAS=... -e EVENTOS=... -e AULA=... /pruebas/carga/tres-clientes.js` |
| Seguridad (API, Aula y cifrado) | `node scripts/sistema.js seguridad` |
| Matriz de fallos y failover | `node scripts/sistema.js fallos` |
| Carga (k6) y escalabilidad | `node scripts/verificar-e6.js carga` y las demás de la Entrega 6 |

El CI corre todo en cada PR, empezando por `sistema.js demo` desde volúmenes vacíos.
