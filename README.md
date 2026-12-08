<div align="center">

<img src="readme-logo.svg" alt="pactora" width="560">

**Infraestructura de ingeniería de software autónoma y verificable: agentes de IA que trabajan sobre repositorios existentes dentro de un contrato, con permisos controlados, ejecución aislada, verificación independiente y evidencias.**

[![Status: specification](https://img.shields.io/badge/status-specification-8957e5)](#estado)
[![Constitution v1.1](https://img.shields.io/badge/constitution-v1.1-blue)](docs/constitucion/PACTORA_CONSTITUCION_ARQUITECTONICA_V1_1.md)
[![Local-first](https://img.shields.io/badge/local--first-cloud--optional-2ea44f)](#despliegue-y-modelos)
[![Models: local, BYOK, managed](https://img.shields.io/badge/models-local%20%7C%20BYOK%20%7C%20managed-00b8d9)](#despliegue-y-modelos)
[![Interfaces: desktop, CLI, API](https://img.shields.io/badge/interfaces-desktop%20%7C%20CLI%20%7C%20API-ff9e22)](#interfaces)
[![License: pending](https://img.shields.io/badge/license-pending-lightgrey)](#licencia)

</div>

## Visión general

`pactora` permite a un desarrollador delegar trabajo real de ingeniería (analizar un repositorio, corregir un fallo, refactorizar un módulo, actualizar dependencias, añadir una funcionalidad) sin perder el control de lo que cambia.

No es un chatbot, ni un generador de código, ni un IDE con chat, ni un envoltorio sobre un proveedor de modelos. Es la capa que gobierna el trabajo: convierte una solicitud en una tarea con contrato, decide qué operaciones están permitidas, ejecuta en un sandbox, verifica el resultado con mecanismos que no dependen del agente y conserva un expediente de evidencias.

> El desarrollador decide qué necesita. La plataforma organiza el trabajo. Los agentes lo ejecutan. Los verificadores comprueban los resultados. El desarrollador conserva el control.

La fuente de verdad del proyecto es la [Constitución arquitectónica](docs/constitucion/PACTORA_CONSTITUCION_ARQUITECTONICA_V1_1.md). Este README es un resumen.

## Estado

Fase de especificación. Todavía no hay código: el repositorio contiene la documentación fundacional y las decisiones registradas. El siguiente paso es fijar los sistemas operativos del MVP y los requisitos de ejecución local y cloud, y después elegir el stack, cada decisión en un [ADR](docs/adr/README.md).

## Cómo funciona

Cada solicitud se convierte en una tarea que recorre el mismo flujo. Ningún paso sensible ocurre sin autorización, y la integración en el repositorio de destino es siempre una operación aparte.

```mermaid
flowchart LR
    A[Proyecto] --> B[Solicitud]
    B --> C[Task Contract]
    C --> D[Plan y criterios]
    D --> E{Autorización}
    E -->|aprobado| F[Sandbox]
    F --> G[Verificación]
    G -->|falla| F
    G --> H[Evidencias]
    H --> I{Revisión}
    I -->|acepta| J[Integración]
    I -->|cambios| C

    classDef default fill:#ffffff,stroke:#8c959f,color:#1f2328
    classDef gate fill:#fff4e5,stroke:#ff9e22,color:#1f2328
    classDef run fill:#ffeef0,stroke:#ff6b6b,color:#1f2328
    classDef ok fill:#e6ffed,stroke:#2ea44f,color:#1f2328
    class E,I gate
    class F run
    class G,H ok
```

El agente puede decidir cómo resolver la tarea dentro de los límites concedidos, pero no puede ampliar su alcance ni sus permisos, aprobar sus propias operaciones sensibles, retirar criterios de verificación ni integrar cambios por su cuenta.

## Arquitectura

Tres interfaces sobre un único núcleo. Los planos son una separación lógica, no microservicios.

```mermaid
flowchart TB
    subgraph EXP[Experience Layer]
        direction LR
        DESK[Desktop] ~~~ CLI[CLI] ~~~ API[Public API]
    end
    subgraph CP[Control Plane]
        direction LR
        TASK[Tasks y contratos] ~~~ PI[Project Intelligence] ~~~ POL[Policy Engine] ~~~ WF[Workflow Runtime]
    end
    subgraph AI[AI Runtime]
        direction LR
        LOC[Modelos locales] ~~~ BYOK[BYOK] ~~~ MGD[Gestionados] ~~~ RT[Model routing]
    end
    subgraph EP[Execution Plane]
        direction LR
        RUN[Runners] ~~~ SBX[Sandbox] ~~~ TB[Tool Broker] ~~~ CHK[Checkpoints]
    end
    subgraph VP[Verification Plane]
        direction LR
        ST[Análisis estático] ~~~ TS[Pruebas] ~~~ SEC[Seguridad] ~~~ PRF[Perfiles]
    end
    subgraph DP[Data & Evidence Plane]
        direction LR
        SS[(State Store)] ~~~ JR[(Journal)] ~~~ OB[(Outbox)] ~~~ AS[(Artifacts)]
    end

    EXP --> CP
    CP <--> AI
    CP -->|operaciones autorizadas| EP
    EP -->|resultados| VP
    CP -.-> DP
    EP -.-> DP
    VP -.-> DP

    classDef default fill:#ffffff,stroke:#8c959f,color:#1f2328
    style EXP fill:#f6f8fa,stroke:#00b8d9,color:#1f2328
    style CP fill:#f6f8fa,stroke:#8957e5,color:#1f2328
    style AI fill:#f6f8fa,stroke:#ff9e22,color:#1f2328
    style EP fill:#f6f8fa,stroke:#ff6b6b,color:#1f2328
    style VP fill:#f6f8fa,stroke:#2ea44f,color:#1f2328
    style DP fill:#f6f8fa,stroke:#57606a,color:#1f2328
```

El Control Plane coordina. El Execution Plane ejecuta. El Policy Engine autoriza. El Verification Engine comprueba. Evidence & Audit conserva la trazabilidad. El agente no puede saltarse esas fronteras invocando directamente el host o una herramienta no intermediada.

### Separación de confianza

Ningún componente controla por sí solo la propuesta, la autorización, la ejecución y la certificación de una acción.

```mermaid
sequenceDiagram
    actor Dev as Desarrollador
    participant Ag as Agente
    participant Pol as Policy Engine
    participant TB as Tool Broker
    participant Sbx as Sandbox
    participant Ver as Verificador

    Dev->>Ag: Task Contract aprobado
    loop cada operación
        Ag->>TB: solicita operación
        TB->>Pol: ¿permitida?
        alt R0-R1
            Pol-->>TB: autorizada
            TB->>Sbx: ejecuta
        else R2-R3
            Pol-->>Dev: pide aprobación
        else R4
            Pol-->>TB: denegada
        end
    end
    Ag->>Ver: implementación terminada
    Ver-->>Dev: informe de verificación y evidencias
```

## Conceptos clave

| Concepto | Qué es |
|---|---|
| **Task** | Unidad de trabajo de ingeniería con un resultado esperado. No es una conversación. |
| **Task Contract** | Objetivo, alcance, archivos modificables, permisos, herramientas, red, criterios de aceptación y límites. Versionado y procesable por software. |
| **Execution** | Un intento concreto de realizar una tarea, con su snapshot, sandbox, eventos y artefactos. Los intentos anteriores no se sobrescriben. |
| **Project Snapshot** | Revisión exacta de cada repositorio usado, incluido el estado no confirmado cuando se incluye. |
| **Project Intelligence** | Conocimiento técnico persistente del proyecto, con procedencia y vinculado a commits. Distingue hechos, inferencias, decisiones y verificaciones. |
| **Evidence** | Registro verificable de lo que se comprobó, con qué herramienta y sobre qué versión. |

El resto de términos está en el [glosario](docs/glosario.md).

## Permisos por riesgo

Mínimo privilegio, denegación por defecto y permisos temporales. El riesgo se evalúa por impacto, reversibilidad, alcance, privilegios, exposición de datos y efectos externos, no por el nombre del comando. Una operación que no se puede clasificar se detiene.

| Nivel | Significado | Tratamiento |
|---|---|---|
| `R0` | Lectura y análisis sin efectos | Automático dentro del alcance |
| `R1` | Cambio aislado y reversible en el workspace | Automático dentro del contrato |
| `R2` | Riesgo moderado o exposición adicional | Según política |
| `R3` | Efectos externos o difícil reversión | Aprobación explícita |
| `R4` | Riesgo crítico para datos, infraestructura o seguridad | Bloqueado para el agente |

## Verificación

El agente que implementa no certifica su propio trabajo. Los criterios de aceptación se fijan antes de ejecutar, las comprobaciones corren en un entorno separado y los resultados los recoge la plataforma.

| Capa | Tipo | Ejemplos |
|---|---|---|
| `V1` | Integridad | Estado Git, archivos esperados, nada fuera del alcance |
| `V2` | Análisis estático | Sintaxis, tipos, linting, formato |
| `V3` | Pruebas | Unitarias, regresión, integración |
| `V4` | Funcional | API, navegador, contratos, flujos reales |
| `V5` | Seguridad | Vulnerabilidades, secretos, dependencias |
| `V6` | Rendimiento | Latencia, consumo, regresiones |
| `V7` | Aceptación | Criterios funcionales del contrato |

Una prueba que no se pudo ejecutar nunca cuenta como superada. La plataforma informa de lo que comprobó y de lo que no; no promete código libre de errores.

## Interfaces

- **Desktop**: experiencia principal para gestionar proyectos, revisar contratos y planes, autorizar operaciones, inspeccionar diffs y consultar evidencias.
- **CLI**: interfaz de primer nivel para scripting y automatización, sin depender de la aplicación gráfica.
- **API pública**: estable y documentada para IDEs, CI/CD y herramientas, sujeta a identidad, políticas y auditoría.

Las tres comparten el mismo modelo de tareas, permisos y resultados. Los comandos de la CLI aún no están especificados.

## Despliegue y modelos

Local-first, cloud-optional. La ubicación de la interfaz, el Control Plane, la ejecución, los repositorios y la inferencia son dimensiones independientes:

- **Full local**: todo en infraestructura propia; con modelos locales, el código no sale de la máquina.
- **Hybrid**: por ejemplo, control en cloud con worker local, o repositorio local con un modelo BYOK autorizado.
- **Full cloud**: Control Plane y workers gestionados, con transferencia de datos sujeta a políticas.

Admite modelos locales, credenciales propias (BYOK) y modelos gestionados. El núcleo no depende de ningún proveedor. Usar un modelo externo implica enviarle contexto del código; la plataforma lo informa y lo controla.

## Dirección técnica

| Área | Dirección | Estado |
|---|---|---|
| Runner local | Contenedores OCI rootless sobre Linux | Adoptado; validar |
| Runner cloud | gVisor | Adoptado; validar |
| Aislamiento futuro | Firecracker / microVM | Dirección futura |
| Estado | SQLite en local, PostgreSQL en cloud | Adoptado |
| Journal | Append-only por ejecución | Adoptado |
| Dispatch | Transactional Outbox, sin broker externo en el MVP | Adoptado |
| Workflows | Runtime propio e intercambiable; Temporal se evaluará más adelante | Adoptado |
| Lenguaje, frameworks, CLI, API | Sin decidir | Pendiente |

El estado de cada decisión está en el [registro de decisiones](docs/decisiones.md) y lo que falta por decidir, en [pendientes](docs/pendientes.md).

## Hoja de ruta

| Etapa | Objetivo |
|---|---|
| 0 | Cerrar la definición del producto |
| 1 | Especificación arquitectónica: C4, Task Contract, políticas R0-R4, Evidence Bundle, amenazas, ADRs |
| 2 | Prototipos de riesgo: runner rootless, gVisor, snapshots, recuperación, Tool Broker |
| 3 | Núcleo mínimo con CLI funcional |
| 4 | Primera tarea end-to-end sobre una API existente |
| 5 | Desktop y API pública |
| 6 | Durabilidad avanzada, workers cloud y modo híbrido |
| 7 | Extensibilidad: lenguajes, dominios, proveedores e integraciones |

El MVP no se considera válido solo porque genere código; debe cumplir los [18 criterios de aceptación](docs/hoja-de-ruta.md#criterios-de-aceptación-de-la-primera-versión-funcional-23).

## Documentación

- [`docs/constitucion/`](docs/constitucion/PACTORA_CONSTITUCION_ARQUITECTONICA_V1_1.md): Constitución arquitectónica V1.1, la fuente de verdad.
- [`docs/decisiones.md`](docs/decisiones.md): estado de cada decisión fundacional y técnica.
- [`docs/pendientes.md`](docs/pendientes.md): cuestiones abiertas, por prioridad.
- [`docs/hoja-de-ruta.md`](docs/hoja-de-ruta.md): etapas y criterios de aceptación del MVP.
- [`docs/glosario.md`](docs/glosario.md): terminología y estados.
- [`docs/adr/`](docs/adr/README.md): registros de decisiones de arquitectura.
- [`AGENTS.md`](AGENTS.md): reglas para asistentes de IA que trabajen en el repositorio.

## Contribuir

Por ahora las contribuciones son documentación y decisiones de arquitectura. Cada decisión se propone como ADR y solo pasa a aprobada con el visto bueno del responsable del producto. El proceso está en [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Licencia

Pendiente de decisión. Hasta entonces, todos los derechos reservados. `PACTORA` es el nombre adoptado para el producto; su disponibilidad como marca y dominio aún no se ha comprobado.

## Autor

**Angel Maturana Clavero**: arquitecto de software con una larga trayectoria en core banking, ahora dedicado a construir agentes de IA generativa.
