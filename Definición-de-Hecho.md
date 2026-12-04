# Definición de Hecho

Un requerimiento está **Hecho** cuando se cumple todo esto:

- [ ] Los criterios de aceptación del issue están cumplidos.
- [ ] `npm test` pasa en los servicios tocados y el CI está en verde.
- [ ] Si cambió un contrato (OpenAPI, AsyncAPI o JSON Schema): está actualizado, con su versión y su CHANGELOG, y lo aprobaron ambos integrantes.
- [ ] Si cambió cómo se levanta o se usa el sistema: `docs/operacion.md` (y `docs/pruebas.md`, si cambió una prueba) está actualizado.
- [ ] Si el issue cubre un requisito de la plantilla de la cátedra: la evidencia está en `docs/entrega-N/evidencias/` y se puede reproducir con un comando.
- [ ] La PR la aprobó el otro integrante y la mergeó su autor.
- [ ] El issue está cerrado y en **Hecho** en el tablero.

Una entrega está terminada cuando, además, todos sus issues están cerrados, `docs/entrega-N/README.md` cubre cada requisito de la plantilla con su evidencia y existen el tag y la release.
