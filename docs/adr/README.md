# Architecture Decision Records (ADR)

Cada decisión de arquitectura o tecnología relevante se registra en un ADR, según el método de trabajo de la [Constitución](../constitucion/PACTORA_CONSTITUCION_ARQUITECTONICA_V1_1.md) (§25.3).

## Cómo crear un ADR

1. Copia [0000-plantilla.md](0000-plantilla.md) como `NNNN-titulo-en-kebab-case.md`, con el siguiente número libre.
2. Presenta **una recomendación principal**, con ventajas, costes, límites y consecuencias.
3. Diferencia hechos, inferencias y preferencias.
4. Añade el ADR a la tabla de abajo y a [docs/decisiones.md](../decisiones.md); si cierra una cuestión de [docs/pendientes.md](../pendientes.md), márcala allí.
5. Si el ADR cambia el ADN del producto, actualiza también la Constitución y su historial de versiones.

## Estados

- **Propuesto:** pendiente de aprobación por el usuario.
- **Aprobado:** aceptado expresamente por el usuario.
- **Rechazado:** descartado; se conserva como registro.
- **Sustituido por NNNN:** reemplazado por otro ADR. No se borra.

Un ADR aprobado no se edita para cambiar su decisión: se crea uno nuevo que lo sustituye.

## Índice

| ADR | Título | Estado |
|---|---|---|
| [0001](0001-registrar-decisiones-con-adr.md) | Registrar las decisiones de arquitectura mediante ADRs | Aprobado |
| [0002](0002-constitucion-como-fuente-de-verdad.md) | Adoptar la Constitución V1.1 como fuente de verdad | Aprobado |
