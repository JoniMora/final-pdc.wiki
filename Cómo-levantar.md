# Cómo levantar el sistema

La guía completa, con las pruebas de cada canal, está en [`reserva-cupos/README.md`](https://github.com/JoniMora/final-pdc/blob/main/reserva-cupos/README.md). Esta página es el resumen para arrancar.

## Requisitos

- Docker Desktop con Docker Compose v2.
- Git.

## Arranque

```shell
git clone https://github.com/JoniMora/final-pdc.git
cd final-pdc/reserva-cupos

# Desde volúmenes vacíos (necesario si venís de una entrega anterior)
docker compose down -v

docker compose up --build -d
docker compose ps -a

# Configurar la réplica (paso manual hasta que se resuelva B5)
docker compose exec -T mysql-replica sh -c "mysql -uroot -proot_local_2026 < /configurar-replica.sql"
```

Verificación de la replicación semisíncrona:

```shell
docker compose exec mysql-primary mysql -uroot -proot_local_2026 \
  -e "SHOW GLOBAL STATUS LIKE 'Rpl_semi_sync_source_status'"
```

## Accesos locales

| Qué | Dónde |
|---|---|
| API v1 (a través de Traefik) | http://localhost:3000 |
| Panel de Traefik: servicios descubiertos | http://localhost:8080 |
| Aula | http://localhost:3001 |
| RabbitMQ (administración) | http://localhost:15672 |

## Pruebas de carga

```shell
docker compose run --rm k6 run -e API_KEY=$CLAVE /pruebas/carga/rafaga.js
```

Cómo crear un tenant y obtener su clave: sección *Tenants y claves de API* del README de `reserva-cupos`.

Pruebas de los contratos (Schemathesis, Prism y oasdiff): sección *Pruebas* del README de `reserva-cupos`.

> Esta página se actualiza cuando cambian los pasos: secretos en `.env` (B6), réplica automática (B5) y arranque con un comando (F1).
