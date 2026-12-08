# Guía de contribución

PACTORA está en fase de especificación. Las contribuciones son, por ahora, documentación y decisiones de arquitectura.

## Flujo de trabajo

1. **Consulta la fuente de verdad.** La [Constitución](docs/constitucion/PACTORA_CONSTITUCION_ARQUITECTONICA_V1_1.md), el [registro de decisiones](docs/decisiones.md) y las [decisiones pendientes](docs/pendientes.md).
2. **Propón decisiones como ADR.** Usa la [plantilla](docs/adr/0000-plantilla.md) con estado *Propuesto*. Solo el responsable del producto lo aprueba.
3. **Mantén la coherencia.** Al aprobar un ADR, actualiza `docs/decisiones.md`, marca la cuestión en `docs/pendientes.md` y, si cambia el ADN del producto, la Constitución y su historial de versiones.
4. **No borres historia.** Las decisiones sustituidas se marcan como tales; no se eliminan.

## Convenciones

- Documentación en español; nombres de componentes y términos técnicos en inglés (ver [glosario](docs/glosario.md)).
- Archivos de ADR: `docs/adr/NNNN-titulo-en-kebab-case.md`.
- Mensajes de commit breves e imperativos, en español, p. ej. `docs: añadir ADR 0003 sobre sistemas operativos del MVP`.

## Seguridad

No incluyas credenciales, tokens ni secretos en el repositorio, en issues ni en ejemplos.
