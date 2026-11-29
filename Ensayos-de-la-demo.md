# Ensayos de la demo

La demo de la defensa es el **escenario +1** que promete el plan de la Entrega 0: una materia de 10 cupos, 500 alumnos inscribiéndose a la vez por Aula y la base de Aula (`aula-db`) que se cae en plena ráfaga. Criterio: exactamente 10 confirmadas, 0 duplicadas, 0 cupos negativos, y al terminar la base de Aula coincide con el servicio.

El guion completo (orden, qué decir en cada paso, checklist y plan B) está en [`docs/final/demo.md`](https://github.com/JoniMora/final-pdc/blob/main/docs/final/demo.md).

```shell
cd reserva-cupos
node scripts/sistema.js demo                           # deja todo listo y comprobado
node pruebas/final/escenario-mas-uno.js --pausas       # la demo, paso a paso
```

Cada corrida del escenario deja su registro en [`docs/final/ensayos/`](https://github.com/JoniMora/final-pdc/tree/main/docs/final/ensayos).

## Registro

Un **ensayo completo** es la demo de punta a punta, con los dos integrantes, en el tiempo de la defensa (8 a 10 minutos), explicando cada paso como en vivo. Una **corrida técnica** es solo el script, para comprobar que el entorno anda. El issue [#53](https://github.com/JoniMora/final-pdc/issues/53) pide al menos dos ensayos completos.

| Fecha | Tipo | Quiénes | Equipo | Duración | Resultado | Registro | Qué ajustar |
|---|---|---|---|---|---|---|---|
| 20/11/2026 | Corrida técnica | Jonathan | macOS | 2 min | Aprobado: 500 admitidas, aula-db caída 12 s, 10/490/0, Aula igual al servicio 6,6 s después de volver | `docs/final/ensayos/2026-11-20T18-51-46.txt` | — |
| 25/11/2026 | Arranque en Windows (#52) | Constanza | Windows, PowerShell en IntelliJ | Una ejecución | Aprobado: `restaurar --particiones 4` desde volúmenes vacíos llegó a "Listo para la demo" sin reintentos y el recorrido funcional pasó completo | [`docs/final/ensayos/2026-11-25-windows-arranque.md`](https://github.com/JoniMora/final-pdc/blob/main/docs/final/ensayos/2026-11-25-windows-arranque.md) | Se conservó `seguridad/local/`: falta probar la generación de certificados desde cero |
| | Ensayo completo 1 | | | | | | |
| | Ensayo completo 2 | | | | | | |

## Video de respaldo

Grabar un ensayo completo que salga bien y dejar el link acá, por si en la defensa falla algo en vivo (ver el plan B del guion).

- Video: *pendiente*
