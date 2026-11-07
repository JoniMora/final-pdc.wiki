# Flujo de trabajo

Cada funcionalidad recorre el mismo camino. Así queda trazable quién hizo cada parte y nada llega a `main` sin que lo haya revisado el otro integrante.

## Paso a paso

1. **Issue.** Todo trabajo nace de un issue del [tablero](https://github.com/users/JoniMora/projects/1). Si no existe, se crea con la plantilla antes de empezar. Al empezar, pasa a **En curso**.
2. **Rama.** Desde `main` actualizado: `feature/entrega-N-<tema>`, por ejemplo `feature/entrega-4-contrato-openapi`. Las bases de la Fase 0 usan `entrega-4`, porque preparan esa entrega.
3. **Commits.** Mensajes con el estilo del repositorio: `Entrega N: <qué cambia>` y, si hace falta, viñetas con el detalle. Cada integrante commitea con su propia cuenta. Sin coautorías ni firmas de herramientas.
4. **Pull request a `main`.** Con la plantilla: issue que cierra (`Closes #N`), requisito de la cátedra que cubre, cómo probarlo, si cambia el contrato y evidencia. El issue pasa a **En revisión**.
5. **Revisión.** La hace el otro integrante: aprueba o pide cambios. Un cambio en `reserva-cupos/contrato/` necesita la aprobación de ambos (CODEOWNERS).
6. **Merge.** Lo hace **el autor de la PR**, después de la aprobación y con el CI en verde, con *merge commit*. La rama se borra al mergear y el issue pasa a **Hecho**.
7. **Cierre de entrega.** Una PR de cierre actualiza `docs/entrega-N/` y el README raíz; después se crea el tag `vN-tema` y su release.

## Reglas

- Nada se pushea directo a `main` ni se hace force-push.
- El README raíz se modifica solo en la PR de cierre de cada entrega, para evitar conflictos.
- Un cambio incompatible del contrato requiere subir la versión mayor y lo frena el CI.
- No se versionan las certificaciones PDF, la consigna ni las plantillas de la cátedra, ni el material interno de las presentaciones.
- Si una tarea queda bloqueada, se marca en el issue qué la bloquea (sección *Dependencias*) y se avisa al otro integrante.
