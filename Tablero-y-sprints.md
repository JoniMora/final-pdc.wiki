# Tablero y sprints

Trabajamos con Scrum simplificado: sprints de una semana y un tablero visible en [GitHub Projects](https://github.com/users/JoniMora/projects/1).

## El tablero

| Status | Significa |
|---|---|
| Backlog | Definido, sin sprint asignado |
| Sprint | Comprometido para el sprint actual |
| En curso | Alguien lo está haciendo (tiene responsable y rama) |
| En revisión | PR abierta, esperando la aprobación del otro integrante |
| Hecho | PR mergeada o tarea terminada (ver [[Definición de Hecho]]) |

Además de Status, cada issue tiene:

- **Milestone**: la entrega a la que pertenece.
- **Sprint**: iteración semanal.
- **Estimación**: puntos relativos (1, 2, 3, 5 u 8).
- **Assignees**: quién lo hace. En las tareas compartidas figuran los dos.
- **Dependencias**: qué lo bloquea y a qué bloquea (ver [[Plan de trabajo]]).

## Ceremonias

- **Planificación** (inicio del sprint): se eligen issues del Backlog respetando las dependencias, se confirma el responsable y pasan a **Sprint**.
- **Seguimiento**: cada uno mueve sus issues al empezar (En curso) y al abrir la PR (En revisión).
- **Revisión y retrospectiva** (fin del sprint): qué se cerró, qué se demostró y qué cambiamos. Se registra abajo.

## Registro de sprints

### Sprints 0 a 3 (antes del tablero)

Las Entregas 0 a 3 se organizaron con las épicas y sprints del [plan de la Entrega 0](https://github.com/JoniMora/final-pdc/blob/main/docs/entrega-0/Entrega0-Plan-del-proyecto.pdf). Quedaron registradas en los milestones *E2 · Infraestructura* y *E3 · Comunicación* (PR #1 y #2, aprobadas por la cátedra y sin devoluciones pendientes).

### Sprint 4 · Bases

**Objetivo:** dejar `main` protegido, los contratos v1.1 aprobados y las bases técnicas listas para que E4 se pueda trabajar en paralelo.

**Comprometido:**

| Issue | Responsable |
|---|---|
| [G2 · Proteger la rama main](https://github.com/JoniMora/final-pdc/issues/3) | Jonathan |
| [G9 · Ignorar el material de contexto de la cátedra](https://github.com/JoniMora/final-pdc/issues/4) | Jonathan |
| [G6 · Plantillas de issue y PR, y CODEOWNERS](https://github.com/JoniMora/final-pdc/issues/5) | Jonathan |
| [G4 · Vistas y automatizaciones del tablero](https://github.com/JoniMora/final-pdc/issues/6) | Jonathan |
| [G8 · Releases de las entregas ya etiquetadas](https://github.com/JoniMora/final-pdc/issues/7) | Constanza |
| [B7 · Dividir docker-compose.yml con include](https://github.com/JoniMora/final-pdc/issues/8) | Jonathan |
| [B1 · Módulo compartido para los servicios](https://github.com/JoniMora/final-pdc/issues/9) | Jonathan |
| [B3 · Arnés de pruebas en todos los servicios](https://github.com/JoniMora/final-pdc/issues/11) | Jonathan |
| [B8a · Contrato REST v1.1.0 (OpenAPI)](https://github.com/JoniMora/final-pdc/issues/15) | Jonathan |
| [B8b · Contrato de mensajería (AsyncAPI y JSON Schema)](https://github.com/JoniMora/final-pdc/issues/16) | Jonathan |

**Avance al 07/11/2026:**

- Hecho: G2 (protección de `main` con aprobación del otro integrante, CODEOWNERS y checks del CI).
- En revisión en la [PR #57](https://github.com/JoniMora/final-pdc/pull/57): G9, G6, B3, B4, B8a y B8b, junto con toda la Entrega 4 (E4-1 a E4-13). Se adelantaron al sprint porque la entrega se resolvió completa en una sola rama.
- En curso: B1. El módulo `compartido/` ya tiene la validación contra los contratos; falta unificar las conexiones a MySQL y RabbitMQ.
- Pendientes: G4 (vistas del tablero), G8 (releases de las entregas anteriores) y B7 (partir el compose, que requiere Docker Compose 2.20).

**Revisión y retrospectiva:** pendiente.

### Sprint 5 · Entrega 5 (08/11 a 14/11)

**Objetivo:** seguridad y confiabilidad. [PR #58](https://github.com/JoniMora/final-pdc/pull/58), mergeada el 20/11 con el tag y la release `v5-seguridad`; issues E5-1 a E5-15 cerrados.

### Sprint 6 · Entrega 6 (15/11 a 20/11)

**Objetivo:** patrones y escalabilidad. [PR #59](https://github.com/JoniMora/final-pdc/pull/59), mergeada el 20/11 con el tag y la release `v6-escalabilidad`; issues E6-1 a E6-7 cerrados. En el mismo sprint se publicaron las releases de las entregas anteriores (G8) y se cerraron B5 y B7.

### Sprint 7 · Integración final (20/11 a 29/11)

**Objetivo:** demo ensayada, defensa y cierre (`v7-final`).

| Issue | Responsable | Estado |
|---|---|---|
| [F1 · Levantar todo con un comando](https://github.com/JoniMora/final-pdc/issues/52) | Jonathan | `sistema.js demo`; falta probarlo en la máquina de Constanza |
| [F2 · Demo del escenario +1 ensayada](https://github.com/JoniMora/final-pdc/issues/53) | Ambos | Script y guion listos; faltan los dos ensayos completos y el video |
| [F3 · Devoluciones](https://github.com/JoniMora/final-pdc/issues/54) | Ambos | Cerrado: no hay devoluciones pendientes |
| [F4 · Guía de defensa y ensayo cruzado](https://github.com/JoniMora/final-pdc/issues/55) | Ambos | Guía lista; falta el ensayo cruzado |
| [F5 · Cierre del proyecto](https://github.com/JoniMora/final-pdc/issues/56) | Ambos | Pendiente |
