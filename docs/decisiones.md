# Registro de decisiones

Estado de las decisiones fundacionales según la [Constitución V1.1](constitucion/PACTORA_CONSTITUCION_ARQUITECTONICA_V1_1.md) (§20). Las decisiones nuevas o los cambios se registran como [ADR](adr/README.md) y se reflejan aquí; las decisiones anteriores no se borran, se marcan como sustituidas.

## Categorías de autoridad

- **APROBADO:** aceptado expresamente por el usuario.
- **ADOPTADO POR DELEGACIÓN:** decisión técnica encargada al asistente («decide tú»); es dirección de arquitectura y debe validarse.
- **PROPUESTO:** recomendación pendiente de ratificación.
- **PENDIENTE:** no decidido; no debe darse por resuelto.
- **FUERA DE ALCANCE INICIAL:** puede estudiarse en el futuro, no forma parte del primer producto.

Ante una contradicción prevalece la instrucción explícita y más reciente del usuario.

## Producto

| Área | Dirección actual | Estado | Referencia |
|---|---|---|---|
| Identidad | Infraestructura de ingeniería autónoma y verificable | APROBADO | §2.1 |
| Nombre | PACTORA (marca y dominios sin comprobar) | APROBADO | §2.1, §21.1 |
| Usuario inicial | Desarrolladores individuales | APROBADO | §3.1 |
| Prioridad inicial | Proyectos existentes | APROBADO | §3.2 |
| Interfaz | Desktop-first + CLI completa + API pública | APROBADO | §4.1 |
| Despliegue | Local y cloud | APROBADO | §5.1 |
| Privacidad | Local-first, Cloud-optional | APROBADO | §5.1 |
| Modelos | Locales + BYOK + gestionados | APROBADO | §10.3 |
| Autonomía | Agente supervisado, autonomía ampliable | APROBADO | §10.1 |

## Arquitectura

| Área | Dirección actual | Estado | Referencia |
|---|---|---|---|
| Proyecto | Uno o varios repositorios | APROBADO | §7.2 |
| Conocimiento | Persistente, versionado y con procedencia | APROBADO | §8.1 |
| Actualización de conocimiento | Automática para hechos derivados; supervisada para decisiones | APROBADO | §8.1 |
| Permisos | Basados en riesgos, R0–R4 | APROBADO | §11 |
| Verificación | Independiente y basada en evidencias | APROBADO | §14 |
| Ejecución | Sandbox propio por ejecución | APROBADO | §12.1 |
| Integración Git | Separada y autorizada | APROBADO | §12.6 |

## Tecnología

| Área | Dirección actual | Estado | Referencia |
|---|---|---|---|
| Runner local | OCI rootless reforzado sobre Linux | ADOPTADO POR DELEGACIÓN; validar | §12.3 |
| Runner cloud | gVisor | ADOPTADO POR DELEGACIÓN; validar | §12.3 |
| Evolución de aislamiento | Firecracker/microVM | DIRECCIÓN FUTURA | §12.3 |
| Persistencia local | SQLite (WAL, `synchronous=FULL` en transacciones críticas) | ADOPTADO POR DELEGACIÓN; validar configuración | §13.3 |
| Persistencia cloud | PostgreSQL | ADOPTADO POR DELEGACIÓN | §13.3 |
| Estado | Modelo relacional transaccional | ADOPTADO POR DELEGACIÓN | §13.2 |
| Journal | Append-only por ejecución | ADOPTADO POR DELEGACIÓN | §13.2 |
| Dispatch | Transactional Outbox y dispatcher | ADOPTADO POR DELEGACIÓN | §13.4 |
| Broker externo | No en MVP por defecto | ADOPTADO POR DELEGACIÓN | §13.4 |
| Durable workflows | Runtime propio inicial, intercambiable | ADOPTADO POR DELEGACIÓN | §13.7 |
| Temporal | Evaluar más adelante | NO ES DEPENDENCIA DEL MVP | §13.7 |
| Checkpoints | Selectivos y recuperables | ADOPTADO POR DELEGACIÓN | §13.6 |
| Idempotencia | Idempotency keys, leases, fencing tokens | ADOPTADO POR DELEGACIÓN | §13.5 |
| Artefactos | Local content-addressed / cloud object storage | DIRECCIÓN ADOPTADA | §13.3 |

## Fuera del alcance inicial

Modelo fundacional propio · IDE completo · mercado de agentes · plataforma empresarial de equipos · sistema universal no relacionado con ingeniería · multiagente obligatorio · microservicios sin necesidad demostrada · despliegues o migraciones destructivas autónomas · garantías absolutas de ausencia de errores (§3.4, §19.4).

## Decisiones registradas como ADR

| ADR | Título | Estado |
|---|---|---|
| [0001](adr/0001-registrar-decisiones-con-adr.md) | Registrar las decisiones de arquitectura mediante ADRs | Aprobado |
| [0002](adr/0002-constitucion-como-fuente-de-verdad.md) | Adoptar la Constitución V1.1 como fuente de verdad | Aprobado |
