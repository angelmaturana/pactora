# Instrucciones para agentes de IA

Este archivo orienta a cualquier agente de IA (Claude, Codex u otros) que trabaje en este repositorio.

## Fuente de verdad

Lee primero la [Constitución arquitectónica V1.1](docs/constitucion/PACTORA_CONSTITUCION_ARQUITECTONICA_V1_1.md). PACTORA es un producto independiente; Legible fue solo un caso de estudio y no es su base.

Jerarquía: instrucción explícita y más reciente del usuario > ADRs aprobados > Constitución > documentación derivada ([ADR 0002](docs/adr/0002-constitucion-como-fuente-de-verdad.md)).

## Estado actual

Fase de especificación (Etapa 0–1 de la [hoja de ruta](docs/hoja-de-ruta.md)). **No escribas código del producto** hasta que el usuario lo pida expresamente y la especificación técnica correspondiente exista.

## Reglas

- **No reabras decisiones aprobadas** (Constitución §25.1, [docs/decisiones.md](docs/decisiones.md)) salvo por una razón técnica importante, y regístrala.
- **No des por resuelto nada PENDIENTE** ([docs/pendientes.md](docs/pendientes.md)). No elijas lenguaje, frameworks ni herramientas sin un ADR aprobado.
- Las decisiones **ADOPTADAS POR DELEGACIÓN** son dirección, no certificación: deben validarse.
- Registra cada decisión en un [ADR](docs/adr/README.md) con estado *Propuesto*; solo el usuario lo pasa a *Aprobado*.
- Presenta una recomendación principal, no una lista interminable de alternativas. Explica ventajas, costes, límites y consecuencias.
- Diferencia hechos, inferencias y preferencias.
- No elijas tecnología por moda. No añadas microservicios, colas ni agentes especializados sin necesidad demostrada.
- Prioriza seguridad, integridad, verificabilidad y portabilidad.
- No hagas promesas de garantías absolutas (*No false guarantees*).
- Mantén la Constitución actualizada cuando cambie el ADN del producto y registra el cambio en su historial de versiones.

## Idioma

La documentación del proyecto está en español. Los nombres de componentes y términos técnicos se mantienen en inglés, como en el [glosario](docs/glosario.md).

## Próximo paso recomendado

Definir los sistemas operativos objetivo y los requisitos de ejecución local/cloud; después comparar el stack tecnológico y registrar cada decisión mediante ADRs (Constitución §25.2 y §25.4).
