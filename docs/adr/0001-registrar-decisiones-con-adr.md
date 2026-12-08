# 0001. Registrar las decisiones de arquitectura mediante ADRs

- **Estado:** Aprobado
- **Fecha:** 2026-12-08
- **Categoría de autoridad:** APROBADO (método de trabajo definido en la Constitución)
- **Secciones de la Constitución afectadas:** §1 (Jerarquía de autoridad), §22 Etapa 1, §25.3

## Contexto

La Constitución establece que los cambios estructurales deben registrarse en un historial de decisiones sin borrar silenciosamente las anteriores, y que cada decisión futura se registre en un ADR con estado propuesto, aprobado, rechazado o sustituido.

## Decisión

Toda decisión de arquitectura o tecnología relevante se registra como ADR en `docs/adr/`, con numeración secuencial, a partir de la plantilla `0000-plantilla.md`. El resumen de estados se mantiene en `docs/decisiones.md`.

## Consecuencias

- **Ventajas:** historial trazable; ninguna sesión futura reabre decisiones sin dejar constancia; coherente con el principio *Evidence-native*.
- **Costes:** cada decisión requiere un documento breve.
- **Límites:** los ADRs no sustituyen a la Constitución; cuando una decisión cambia el ADN del producto, la Constitución también debe actualizarse.
