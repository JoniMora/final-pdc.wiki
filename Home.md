# Servicio multi-tenant de reserva de cupos

**Programación Distribuida y Componentes · Proyecto Final · Grupo 15**
Jonathan Mora Colodrero y María Constanza Gigli

Una API pública multi-tenant que asigna cupos limitados bajo alta concurrencia (una materia, un partido de fútbol 5, un turno) sin asignar más lugares de los que existen ni duplicar reservas. Además es la fuente de verdad de cada sistema consumidor: si su base de datos cae, sigue operando contra la API y se reconcilia al volver.

## Dónde está cada cosa

| Qué | Dónde |
|---|---|
| Propuesta, arquitectura e instrucciones | [README del repositorio](https://github.com/JoniMora/final-pdc#readme) · [[Arquitectura]] · [[Cómo levantar]] |
| Documentación del sistema | [Índice](https://github.com/JoniMora/final-pdc/blob/main/docs/README.md): [arquitectura](https://github.com/JoniMora/final-pdc/blob/main/docs/arquitectura.md), [operación](https://github.com/JoniMora/final-pdc/blob/main/docs/operacion.md) y [pruebas](https://github.com/JoniMora/final-pdc/blob/main/docs/pruebas.md) |
| Patrones de diseño distribuido | [Documento de patrones](https://github.com/JoniMora/final-pdc/blob/main/docs/entrega-6/patrones.md) (Entrega 6) |
| Documento de cada módulo | [`/docs`](https://github.com/JoniMora/final-pdc/tree/main/docs): una carpeta por entrega, versionada con su tag |
| Requerimientos | [Issues](https://github.com/JoniMora/final-pdc/issues) agrupados por [milestone](https://github.com/JoniMora/final-pdc/milestones) (uno por entrega) |
| Tablero Scrum | [Reserva de cupos · Grupo 15](https://github.com/users/JoniMora/projects/1) · [[Tablero y sprints]] |
| Orden de trabajo y dependencias | [[Plan de trabajo]] |
| Contratos de interfaz | [[Contratos]] · documentación publicada en https://jonimora.github.io/final-pdc/ |
| Decisiones tomadas | [[Decisiones]] |

## Estado de las entregas

| Entrega | Módulo | Tag | Estado |
|---|---|---|---|
| 0 · Plan del proyecto | Definición | `v0.2-plan-del-proyecto` | Aprobada |
| 1 · Propuesta de arquitectura | 1 · Introducción | `v1.2-propuesta-arquitectura` | Aprobada |
| 2 · Infraestructura | 2 · Infraestructura | `v2.1-infraestructura` | Aprobada |
| 3 · Comunicación | 3 · Comunicación y sincronización | `v3-comunicacion` | Aprobada |
| 4 · Contratos y descubrimiento | 4 · Middleware y componentes | `v4-middleware` | Entregada (release) |
| 5 · Seguridad y confiabilidad | 5 · Seguridad y confiabilidad | `v5-seguridad` | Entregada (release) |
| 6 · Patrones y escalabilidad | 6 · Patrones y escalabilidad | `v6-escalabilidad` | Entregada (release) |
| Final · Integración y defensa | Las seis capas | `v7-final` | En curso: demo, ensayos y defensa |

Cada entrega tiene su [release](https://github.com/JoniMora/final-pdc/releases) con el resumen y links a sus documentos en el tag.

## Integración final

- [[Cómo levantar]]: todo con un comando (`node scripts/sistema.js demo`).
- [[Ensayos de la demo]]: el escenario +1 y el registro de cada ensayo.
- [[Guía de defensa]]: qué decir, qué código abrir, preguntas probables y el ensayo cruzado.

## Cómo trabajamos

- [[Flujo de trabajo]]: de un issue a una PR mergeada.
- [[Definición de Hecho]]: cuándo un requerimiento está terminado.
- [[Tablero y sprints]]: cómo se usa el tablero y registro de cada sprint.
- [[Glosario]]: los términos del dominio y de la arquitectura.
