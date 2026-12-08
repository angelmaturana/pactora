# 0002. Adoptar la Constitución V1.1 como fuente de verdad

- **Estado:** Aprobado
- **Fecha:** 2026-12-08
- **Categoría de autoridad:** APROBADO
- **Secciones de la Constitución afectadas:** documento completo

## Contexto

Las sesiones fundacionales del proyecto produjeron la *Constitución arquitectónica y documento de continuidad* V1.1, que consolida la identidad, los principios, el modelo de dominio, la arquitectura de referencia y el estado de cada decisión. PACTORA es un producto independiente; Legible fue solo un caso de estudio.

## Decisión

`docs/constitucion/PACTORA_CONSTITUCION_ARQUITECTONICA_V1_1.md` es la referencia fundacional y fuente de verdad del proyecto. Se versiona en este repositorio; las nuevas versiones sustituyen el archivo (o se añaden junto a él con su número de versión) y actualizan su historial de versiones.

Jerarquía ante conflictos:

1. Instrucción explícita y más reciente del usuario.
2. ADRs aprobados posteriores a la Constitución.
3. La Constitución vigente.
4. El resto de la documentación derivada (README, registro de decisiones, pendientes, hoja de ruta, glosario).

## Consecuencias

- Las decisiones aprobadas (§25.1) no se reabren sin una razón técnica importante, y cualquier cambio se registra.
- Las decisiones ADOPTADAS POR DELEGACIÓN son dirección de arquitectura que debe validarse en la Etapa 2 (prototipos de riesgo).
- Las cuestiones PENDIENTES (§21) no se dan por resueltas en ninguna especificación ni código.
- La documentación derivada debe mantenerse coherente con la Constitución; si difiere, prevalece la Constitución.
