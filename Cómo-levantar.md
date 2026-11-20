# Cómo levantar el sistema

La guía completa, con las pruebas de cada entrega, está en [`reserva-cupos/README.md`](https://github.com/JoniMora/final-pdc/blob/main/reserva-cupos/README.md). Esta página es el resumen para arrancar.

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

Genera los certificados de una CA local y las credenciales en `seguridad/local/` (fuera de Git), levanta todo con TLS, configura la réplica y Grafana, crea un tenant para la demo y comprueba que la API, Aula, la replicación semisincrónica, las particiones y Prometheus respondan. Termina con "Listo para la demo". No borra volúmenes; si venís de la Entrega 4 o anterior, empezá con `docker compose down -v`.

## Accesos locales

Todo por HTTPS con la CA local: para que el navegador no advierta, confiar en `seguridad/local/ca.crt`. Las credenciales están en `seguridad/local/accesos-locales.txt`.

| Qué | Dónde |
|---|---|
| API v1 y administración (por Traefik) | https://localhost:3000 |
| Aula | https://localhost:3001 |
| Panel de Traefik | https://localhost:8080/dashboard/ |
| RabbitMQ (administración) | https://localhost:15672 |
| Prometheus | https://localhost:9090 |
| Grafana | https://localhost:3002 |

## La demo

```shell
node pruebas/final/escenario-mas-uno.js --pausas
```

El escenario +1: 500 alumnos sobre una materia de 10 cupos con la base de Aula caída. Ver [[Ensayos de la demo]].

## Pruebas

| Qué | Comando |
|---|---|
| Pruebas de cada componente | `npm test` en cada carpeta de `servicios/`, `clientes/aula` y `compartido` |
| Seguridad (API, Aula y cifrado) | `node scripts/sistema.js seguridad` |
| Matriz de fallos y failover | `node scripts/sistema.js fallos` |
| Carga (k6) y escalabilidad | `node scripts/verificar-e6.js carga` y las demás de la Entrega 6 |

El CI corre todo en cada PR, empezando por `sistema.js demo` desde volúmenes vacíos.
