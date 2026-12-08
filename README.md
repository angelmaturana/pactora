# PACTORA

**Infraestructura de ingeniería de software autónoma y verificable.**

PACTORA permite a desarrolladores delegar trabajos reales de ingeniería a agentes de IA sobre proyectos existentes, manteniendo el control sobre las decisiones, los permisos, las modificaciones y la calidad de los resultados.

> El desarrollador decide qué necesita. La plataforma organiza el trabajo. Los agentes lo ejecutan. Los verificadores comprueban los resultados. El desarrollador conserva el control.

## Estado del proyecto

**Fase de especificación.** Todavía no hay código. El repositorio contiene la documentación fundacional y es el punto de partida para la especificación de arquitectura técnica (Etapa 1 del [plan de trabajo](docs/hoja-de-ruta.md)).

La fuente de verdad es la **[Constitución arquitectónica V1.1](docs/constitucion/PACTORA_CONSTITUCION_ARQUITECTONICA_V1_1.md)**.

## Qué es (y qué no es)

PACTORA gobierna el ciclo completo de un trabajo de ingeniería:

1. Comprender el proyecto.
2. Interpretar la solicitud del desarrollador.
3. Formular una tarea estructurada y un contrato de ejecución (*Task Contract*).
4. Planificar los cambios y los criterios de aceptación.
5. Evaluar y conceder permisos limitados.
6. Ejecutar el trabajo en un sandbox aislado.
7. Verificar los resultados de forma independiente.
8. Generar un expediente de evidencias.
9. Presentar los cambios para su aceptación e integración.
10. Conservar un historial recuperable y auditable.

No es un chatbot, un generador de código, un IDE con chat ni un envoltorio de un proveedor de modelos.

## Decisiones fundacionales aprobadas

| Área | Decisión |
|---|---|
| Usuario inicial | Desarrolladores individuales |
| Primer dominio | Ingeniería sobre repositorios existentes |
| Interfaces | Desktop-first + CLI completa + API pública, sobre un único núcleo |
| Despliegue | Local y cloud — *Local-first, Cloud-optional* |
| Modelos | Locales, BYOK y gestionados; núcleo independiente de proveedores |
| Autonomía | Agente supervisado; no puede ampliar su autoridad |
| Proyecto | Uno o varios repositorios Git |
| Conocimiento | Persistente, versionado y con procedencia |
| Permisos | Basados en riesgo (R0–R4), denegación por defecto |
| Ejecución | Sandbox propio y efímero por ejecución |
| Verificación | Independiente del ejecutor y basada en evidencias |
| Integración Git | Operación separada y autorizada |

El registro completo, con el estado de cada decisión técnica, está en [docs/decisiones.md](docs/decisiones.md).

## Principios no negociables

Task-centric · Contract-first · Policy-enforced · Bounded autonomy · Provider-independent · Domain-extensible · Secure by design · Independently verified · Evidence-native · Failure-resilient · Human authority · Local-first, Cloud-optional · Project knowledge with provenance · Composable simplicity · No false guarantees.

Detalle en la [sección 6 de la Constitución](docs/constitucion/PACTORA_CONSTITUCION_ARQUITECTONICA_V1_1.md#6-principios-arquitectónicos-no-negociables).

## Arquitectura lógica de referencia

```
Experience Layer      Desktop · CLI · Public API
        │
Control Plane         Tareas · Contratos · Project Intelligence · Context Builder
                      Policy Engine · Autorizaciones · Workflow Runtime · Scheduler
        │
AI Runtime            Adaptadores (local / BYOK / gestionado) · Model Routing
        │
Execution Plane       Runners · Sandbox · Snapshots · Tool Broker · Checkpoints
        │
Verification Plane    Análisis estático · Pruebas · Seguridad · Perfiles de dominio
        │
Data & Evidence       State Store · Execution Journal · Outbox · Artifact/Evidence Store
```

El Control Plane coordina. El Execution Plane ejecuta. El Policy Engine autoriza. El Verification Engine comprueba. Evidence & Audit conserva la trazabilidad. La separación lógica no implica microservicios.

## Documentación

| Documento | Contenido |
|---|---|
| [Constitución arquitectónica V1.1](docs/constitucion/PACTORA_CONSTITUCION_ARQUITECTONICA_V1_1.md) | Fuente de verdad: visión, principios, modelo de dominio y arquitectura |
| [Registro de decisiones](docs/decisiones.md) | Estado de cada decisión (aprobada, adoptada por delegación, pendiente) |
| [Decisiones pendientes](docs/pendientes.md) | Cuestiones abiertas que no deben darse por resueltas |
| [Hoja de ruta](docs/hoja-de-ruta.md) | Etapas de trabajo y criterios de aceptación del MVP |
| [Glosario](docs/glosario.md) | Terminología del proyecto |
| [ADRs](docs/adr/README.md) | Registros de decisiones de arquitectura |
| [Guía de contribución](CONTRIBUTING.md) | Cómo proponer y registrar cambios |
| [AGENTS.md](AGENTS.md) | Instrucciones para agentes de IA que trabajen en este repositorio |

## Licencia

Pendiente de decisión (Constitución, §21.1). Hasta entonces, todos los derechos reservados.

## Nombre

PACTORA es el nombre adoptado para el producto y el proyecto. Su disponibilidad como marca, dominio y nombres de usuario **no se ha comprobado todavía**; no debe interpretarse como marca registrada.
