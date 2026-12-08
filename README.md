<div align="center">

# ⬡ PACTORA

### Infraestructura de ingeniería de software autónoma y verificable

*Delega trabajo real de ingeniería a la IA. Conserva el control de cada permiso, cada cambio y cada resultado.*

<br/>

![Estado](https://img.shields.io/badge/estado-especificación-8B5CF6?style=for-the-badge)
![Constitución](https://img.shields.io/badge/constitución-v1.1-0EA5E9?style=for-the-badge)
![Enfoque](https://img.shields.io/badge/local--first-cloud--optional-10B981?style=for-the-badge)
![Licencia](https://img.shields.io/badge/licencia-pendiente-64748B?style=for-the-badge)

![Desktop](https://img.shields.io/badge/Desktop-first-1E293B?style=flat-square)
![CLI](https://img.shields.io/badge/CLI-completa-1E293B?style=flat-square)
![API](https://img.shields.io/badge/API-pública-1E293B?style=flat-square)
![Modelos](https://img.shields.io/badge/modelos-local%20·%20BYOK%20·%20gestionados-1E293B?style=flat-square)
![Docs](https://img.shields.io/badge/docs-español-1E293B?style=flat-square)

<br/>

[**Constitución**](docs/constitucion/PACTORA_CONSTITUCION_ARQUITECTONICA_V1_1.md) ·
[**Decisiones**](docs/decisiones.md) ·
[**Pendientes**](docs/pendientes.md) ·
[**Hoja de ruta**](docs/hoja-de-ruta.md) ·
[**Glosario**](docs/glosario.md) ·
[**ADRs**](docs/adr/README.md)

</div>

---

> [!IMPORTANT]
> **El desarrollador decide qué necesita. La plataforma organiza el trabajo. Los agentes lo ejecutan. Los verificadores comprueban los resultados. El desarrollador conserva el control.**

## 📌 Índice

- [Qué es PACTORA](#-qué-es-pactora)
- [El ciclo de un trabajo](#-el-ciclo-de-un-trabajo)
- [Arquitectura de referencia](#-arquitectura-de-referencia)
- [Separación de confianza](#-separación-de-confianza)
- [Ciclo de vida de una tarea](#-ciclo-de-vida-de-una-tarea)
- [Permisos por riesgo R0–R4](#-permisos-por-riesgo-r0r4)
- [Verificación independiente](#-verificación-independiente)
- [Modalidades de despliegue](#-modalidades-de-despliegue)
- [Modelo de dominio](#-modelo-de-dominio)
- [Principios no negociables](#-principios-no-negociables)
- [Hoja de ruta](#-hoja-de-ruta)
- [Estado del proyecto](#-estado-del-proyecto)

---

## 🎯 Qué es PACTORA

PACTORA es una plataforma para que **desarrolladores individuales** deleguen en agentes de IA el trabajo de **comprender, modificar, mejorar y mantener proyectos de software existentes**, con límites explícitos, ejecución aislada, verificación independiente y evidencias trazables.

<table>
<tr>
<td width="50%" valign="top">

### ✅ Es

- Un **sistema que gobierna** el ciclo completo de un trabajo de ingeniería
- **Contratos de tarea** con alcance, permisos y criterios de aceptación
- **Sandbox aislado** en cada ejecución
- **Verificación independiente** del agente que implementa
- **Expediente de evidencias** de cada resultado
- **Independiente de proveedores** de IA

</td>
<td width="50%" valign="top">

### ❌ No es

- Otro chatbot
- Un generador de código desde un prompt
- Un IDE con chat
- Un envoltorio de un proveedor de modelos
- Un sistema que promete código sin errores
- Un mercado de agentes

</td>
</tr>
</table>

---

## 🔄 El ciclo de un trabajo

Cada solicitud recorre un flujo gobernado en el que **ningún paso sensible ocurre sin control**.

```mermaid
flowchart LR
    A(["🧠 Comprender<br/>el proyecto"]) --> B(["💬 Interpretar<br/>la solicitud"])
    B --> C(["📜 Task<br/>Contract"])
    C --> D(["🗺️ Plan y<br/>criterios"])
    D --> E{"🛡️ Permisos<br/>y aprobación"}
    E -->|autorizado| F(["📦 Ejecución<br/>en sandbox"])
    E -.->|rechazado| D
    F --> G(["🔬 Verificación<br/>independiente"])
    G -.->|falla| F
    G --> H(["🧾 Evidencias"])
    H --> I{"👤 Revisión<br/>humana"}
    I -->|acepta| J(["🔀 Integración<br/>autorizada"])
    I -.->|pide cambios| C

    classDef understand fill:#0EA5E9,stroke:#0369A1,color:#fff,stroke-width:2px
    classDef contract fill:#8B5CF6,stroke:#5B21B6,color:#fff,stroke-width:2px
    classDef gate fill:#F59E0B,stroke:#B45309,color:#fff,stroke-width:2px
    classDef exec fill:#EF4444,stroke:#B91C1C,color:#fff,stroke-width:2px
    classDef verify fill:#10B981,stroke:#047857,color:#fff,stroke-width:2px
    classDef done fill:#1E293B,stroke:#0F172A,color:#fff,stroke-width:2px

    class A,B understand
    class C,D contract
    class E,I gate
    class F exec
    class G,H verify
    class J done
```

---

## 🔷 Arquitectura de referencia

Tres interfaces sobre **un único núcleo**. La separación es lógica: no implica microservicios.

```mermaid
flowchart TB
    subgraph EXP["🖥️ Experience Layer"]
        direction LR
        DESK["Desktop App"]
        CLI["CLI"]
        API["Public API"]
        DESK ~~~ CLI ~~~ API
    end

    subgraph CP["🎛️ Control Plane"]
        direction LR
        TASK["Task & Contract<br/>Manager"]
        PI["Project<br/>Intelligence"]
        CTX["Context<br/>Builder"]
        POL["Policy Engine<br/>& Authorization"]
        WF["Workflow Runtime<br/>& Scheduler"]
        TASK ~~~ PI ~~~ CTX ~~~ POL ~~~ WF
    end

    subgraph AI["🤖 AI Runtime"]
        direction LR
        LOCAL["Local Models"]
        BYOK["BYOK Adapters"]
        MGD["Managed Models"]
        ROUTE["Model Routing"]
        LOCAL ~~~ BYOK ~~~ MGD ~~~ ROUTE
    end

    subgraph EP["📦 Execution Plane"]
        direction LR
        RUN["Local / Cloud<br/>Runners"]
        SBX["Sandbox &<br/>Snapshots"]
        TB["Tool Broker<br/>(PEP)"]
        CHK["Checkpoints &<br/>Artifacts"]
        RUN ~~~ SBX ~~~ TB ~~~ CHK
    end

    subgraph VP["🔬 Verification Plane"]
        direction LR
        STAT["Static Analysis"]
        TEST["Test Runner"]
        SEC["Security Scanner"]
        PROF["Domain Profiles"]
        STAT ~~~ TEST ~~~ SEC ~~~ PROF
    end

    subgraph DP["🗄️ Data & Evidence Plane"]
        direction LR
        STATE[("State Store")]
        JRN[("Execution<br/>Journal")]
        OUT[("Outbox")]
        ART[("Artifact &<br/>Evidence Store")]
        STATE ~~~ JRN ~~~ OUT ~~~ ART
    end

    EXP ==> CP
    CP <==> AI
    CP ==>|operaciones autorizadas| EP
    EP ==>|resultados| VP
    CP -.-> DP
    EP -.-> DP
    VP -.-> DP

    classDef exp fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E
    classDef cp fill:#EDE9FE,stroke:#7C3AED,color:#3B0764
    classDef ai fill:#FCE7F3,stroke:#DB2777,color:#500724
    classDef ep fill:#FEE2E2,stroke:#DC2626,color:#450A0A
    classDef vp fill:#D1FAE5,stroke:#059669,color:#022C22
    classDef dp fill:#F1F5F9,stroke:#475569,color:#0F172A

    class DESK,CLI,API exp
    class TASK,PI,CTX,POL,WF cp
    class LOCAL,BYOK,MGD,ROUTE ai
    class RUN,SBX,TB,CHK ep
    class STAT,TEST,SEC,PROF vp
    class STATE,JRN,OUT,ART dp

    style EXP fill:#F0F9FF,stroke:#0284C7,stroke-width:2px
    style CP fill:#F5F3FF,stroke:#7C3AED,stroke-width:2px
    style AI fill:#FDF2F8,stroke:#DB2777,stroke-width:2px
    style EP fill:#FEF2F2,stroke:#DC2626,stroke-width:2px
    style VP fill:#ECFDF5,stroke:#059669,stroke-width:2px
    style DP fill:#F8FAFC,stroke:#475569,stroke-width:2px
```

> **Regla arquitectónica.** El Control Plane coordina. El Execution Plane ejecuta. El Policy Engine autoriza. El Verification Engine comprueba. Evidence & Audit conserva la trazabilidad. El agente no puede saltarse esas fronteras.

---

## 🔐 Separación de confianza

Ningún componente controla por sí solo **la propuesta, la autorización, la ejecución y la certificación** de una acción.

```mermaid
sequenceDiagram
    autonumber
    actor Dev as 👤 Desarrollador
    participant Orc as 🎛️ Orchestrator
    participant Ag as 🤖 Agente
    participant Pol as 🛡️ Policy Engine
    participant TB as 🔧 Tool Broker
    participant Sbx as 📦 Sandbox
    participant Ver as 🔬 Verificador
    participant Ev as 🧾 Evidencias

    Dev->>Orc: Solicitud de cambio
    Orc->>Ag: Contexto permitido + Task Contract
    Ag-->>Orc: Plan, riesgos y criterios
    Orc->>Dev: ¿Autorizas el plan?
    Dev->>Orc: ✅ Aprobado

    loop Cada operación
        Ag->>TB: Solicita operación
        TB->>Pol: ¿Está permitida?
        alt Permitida (R0–R1)
            Pol-->>TB: ✅ Autorizada
            TB->>Sbx: Ejecuta
            Sbx-->>Ag: Resultado
        else Requiere aprobación (R2–R3)
            Pol-->>Dev: Solicitud de autorización
        else Bloqueada (R4)
            Pol-->>TB: ⛔ Denegada
        end
        TB->>Ev: Registra operación
    end

    Orc->>Ver: Verifica con criterios fijados de antemano
    Ver-->>Ev: Resultados recogidos por la plataforma
    Ev-->>Dev: Verification Report + expediente
    Dev->>Orc: Acepta y autoriza la integración
```

---

## 🧭 Ciclo de vida de una tarea

Una **tarea no es una conversación**: es una unidad de trabajo con un resultado esperado. Puede tener varias ejecuciones, y los intentos anteriores nunca se sobrescriben.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> DRAFT
    DRAFT --> DISCOVERY
    DISCOVERY --> PLANNING
    PLANNING --> AWAITING_APPROVAL
    AWAITING_APPROVAL --> EXECUTING: aprobado
    AWAITING_APPROVAL --> PLANNING: cambios
    EXECUTING --> VERIFYING
    VERIFYING --> EXECUTING: corrección
    VERIFYING --> COMPLETED
    VERIFYING --> COMPLETED_WITH_WARNINGS
    VERIFYING --> FAILED
    EXECUTING --> NEEDS_INPUT
    NEEDS_INPUT --> EXECUTING
    EXECUTING --> BLOCKED
    BLOCKED --> EXECUTING
    DRAFT --> CANCELLED
    EXECUTING --> CANCELLED
    COMPLETED --> [*]
    COMPLETED_WITH_WARNINGS --> [*]
    FAILED --> [*]
    CANCELLED --> [*]
```

<sub>Estados conceptuales (Constitución §9.4). Las transiciones exactas se formalizarán en la especificación de workflow. `COMPLETED` no implica que los cambios estén fusionados ni desplegados.</sub>

---

## 🚦 Permisos por riesgo R0–R4

Mínimo privilegio, **denegación por defecto**, permisos temporales y específicos. El agente **nunca** eleva su propia autoridad.

```mermaid
flowchart LR
    OP["⚙️ Operación<br/>solicitada"] --> EVAL{"Policy Engine<br/>evalúa riesgo"}
    EVAL --> R0["🟢 R0<br/>Lectura y análisis"]
    EVAL --> R1["🟢 R1<br/>Cambio reversible<br/>en workspace"]
    EVAL --> R2["🟡 R2<br/>Riesgo moderado"]
    EVAL --> R3["🟠 R3<br/>Efectos externos o<br/>difícil reversión"]
    EVAL --> R4["🔴 R4<br/>Riesgo crítico"]
    EVAL --> UNK["❔ No clasificable"]

    R0 --> AUTO["✅ Automático<br/>dentro del contrato"]
    R1 --> AUTO
    R2 --> POLICY["📋 Según política"]
    R3 --> HUMAN["👤 Aprobación<br/>explícita"]
    R4 --> BLOCK["⛔ Bloqueado para<br/>el agente"]
    UNK --> STOP["⏸️ Se detiene"]

    style R0 fill:#10B981,color:#fff,stroke:#047857
    style R1 fill:#34D399,color:#064E3B,stroke:#047857
    style R2 fill:#FBBF24,color:#78350F,stroke:#B45309
    style R3 fill:#F97316,color:#fff,stroke:#C2410C
    style R4 fill:#DC2626,color:#fff,stroke:#991B1B
    style UNK fill:#64748B,color:#fff,stroke:#334155
    style EVAL fill:#7C3AED,color:#fff,stroke:#5B21B6
```

El riesgo no depende solo del nombre del comando: se evalúan impacto, reversibilidad, alcance, privilegios, exposición de datos, efectos externos e incertidumbre. **Una dimensión crítica eleva el riesgo** aunque las demás sean favorables.

---

## 🔬 Verificación independiente

> **El agente implementador no certifica su propio trabajo.** Los criterios se fijan antes de ejecutar y los resultados los recoge la plataforma, no los redacta el agente.

| Capa | Tipo | Ejemplos |
|:---:|---|---|
| **V1** | 🧩 Integridad | Estado Git, archivos esperados, nada fuera del alcance |
| **V2** | 📐 Análisis estático | Sintaxis, tipos, linting, formato |
| **V3** | 🧪 Pruebas | Unitarias, regresión, integración |
| **V4** | 🌐 Funcional | API, navegador, contratos, flujos reales |
| **V5** | 🔒 Seguridad | Vulnerabilidades, secretos, dependencias |
| **V6** | ⚡ Rendimiento | Latencia, consumo, regresiones |
| **V7** | 🎯 Aceptación | Criterios funcionales del contrato |

```mermaid
flowchart LR
    I["🛠️ Implementación<br/>terminada"] --> V["✅ Verificación<br/>superada"] --> A["🤝 Trabajo<br/>aceptado"] --> G["🔀 Integración<br/>autorizada"]
    style I fill:#E0E7FF,stroke:#4F46E5,color:#1E1B4B
    style V fill:#D1FAE5,stroke:#059669,color:#022C22
    style A fill:#FEF3C7,stroke:#D97706,color:#451A03
    style G fill:#1E293B,stroke:#0F172A,color:#fff
```

<sub>Cuatro acontecimientos distintos que nunca deben confundirse. Una prueba que no se pudo ejecutar **nunca** cuenta como superada.</sub>

---

## 🌍 Modalidades de despliegue

**Local-first, Cloud-optional.** Interfaz, Control Plane, ejecución, repositorios e inferencia son **dimensiones independientes**.

```mermaid
flowchart TB
    subgraph FL["🏠 Full Local"]
        direction LR
        L1["Control Plane"] --- L2["Runner local"] --- L3["Repositorio"] --- L4["Modelo local"]
    end
    subgraph HY["🔀 Hybrid"]
        direction LR
        H1["Control cloud"] --- H2["Worker local"] --- H3["Repo privado"] --- H4["Modelo BYOK"]
    end
    subgraph FC["☁️ Full Cloud"]
        direction LR
        C1["Control Plane"] --- C2["Workers gestionados"] --- C3["Repositorio"] --- C4["Modelo gestionado"]
    end
    FL ~~~ HY ~~~ FC

    style FL fill:#ECFDF5,stroke:#059669,stroke-width:2px
    style HY fill:#FFFBEB,stroke:#D97706,stroke-width:2px
    style FC fill:#EFF6FF,stroke:#2563EB,stroke-width:2px
```

> [!NOTE]
> Usar un modelo externo, incluso con BYOK, implica enviar al proveedor el contexto necesario. PACTORA **informa y controla** esa transferencia y nunca afirma que el código permanece local si su contexto sale.

---

## 🧱 Modelo de dominio

```mermaid
erDiagram
    WORKSPACE ||--o{ PROJECT : contiene
    PROJECT ||--|{ REPOSITORY : agrupa
    PROJECT ||--|| PROJECT_KNOWLEDGE : mantiene
    PROJECT ||--o{ DECISION : registra
    PROJECT ||--o{ TASK : recibe
    TASK ||--|{ TASK_CONTRACT : "versiona"
    TASK ||--o{ EXECUTION : intenta
    EXECUTION ||--|| SNAPSHOT : "parte de"
    EXECUTION ||--o{ STEP : contiene
    STEP ||--o{ OPERATION : ejecuta
    EXECUTION ||--o{ ARTIFACT : produce
    EXECUTION ||--o{ EVIDENCE : genera
    SNAPSHOT }o--|{ REPOSITORY : "fija revisión de"
```

<sub>Un proyecto puede contener **uno o varios repositorios Git**. El snapshot fija la revisión exacta de cada uno, incluido el estado no confirmado cuando se incluye.</sub>

---

## 💎 Principios no negociables

<table>
<tr>
<td align="center" width="20%">📋<br/><b>Task-centric</b></td>
<td align="center" width="20%">📜<br/><b>Contract-first</b></td>
<td align="center" width="20%">🛡️<br/><b>Policy-enforced</b></td>
<td align="center" width="20%">🎚️<br/><b>Bounded autonomy</b></td>
<td align="center" width="20%">🔌<br/><b>Provider-independent</b></td>
</tr>
<tr>
<td align="center">🧩<br/><b>Domain-extensible</b></td>
<td align="center">🔒<br/><b>Secure by design</b></td>
<td align="center">🔬<br/><b>Independently verified</b></td>
<td align="center">🧾<br/><b>Evidence-native</b></td>
<td align="center">♻️<br/><b>Failure-resilient</b></td>
</tr>
<tr>
<td align="center">👤<br/><b>Human authority</b></td>
<td align="center">🏠<br/><b>Local-first</b></td>
<td align="center">🧠<br/><b>Knowledge with provenance</b></td>
<td align="center">🪶<br/><b>Composable simplicity</b></td>
<td align="center">⚖️<br/><b>No false guarantees</b></td>
</tr>
</table>

<sub>Detalle en la [sección 6 de la Constitución](docs/constitucion/PACTORA_CONSTITUCION_ARQUITECTONICA_V1_1.md#6-principios-arquitectónicos-no-negociables).</sub>

---

## 🚀 Hoja de ruta

```mermaid
timeline
    title Etapas de PACTORA
    Etapa 0 : Definición del producto
            : ✔ Nombre adoptado
    Etapa 1 : Especificación arquitectónica
            : C4 · Task Contract · R0–R4 · ADRs
    Etapa 2 : Prototipos de riesgo
            : Runner rootless · gVisor · recuperación
    Etapa 3 : Núcleo mínimo
            : Policy Engine · Tool Broker · CLI
    Etapa 4 : Primera tarea end-to-end
            : Demo sobre una API existente
    Etapa 5 : Desktop y API pública
    Etapa 6 : Durabilidad y cloud
            : Workers cloud · modo híbrido
    Etapa 7 : Extensibilidad
            : Dominios · proveedores · integraciones
```

**Primer MVP:** añadir una funcionalidad a una API existente, con pruebas antes y después, cancelación controlada y recuperación de una ejecución interrumpida. Primero en local; después en cloud. Los [18 criterios de aceptación](docs/hoja-de-ruta.md#criterios-de-aceptación-de-la-primera-versión-funcional-23) definen cuándo es válido.

---

## 📊 Estado del proyecto

> [!WARNING]
> **Fase de especificación.** Todavía no hay código. El siguiente paso es decidir los sistemas operativos del MVP y los requisitos de ejecución local/cloud, y después el stack tecnológico, cada uno registrado como [ADR](docs/adr/README.md).

| Categoría | Qué significa |
|---|---|
| 🟢 **APROBADO** | Aceptado expresamente por el usuario |
| 🔵 **ADOPTADO POR DELEGACIÓN** | Dirección técnica que debe validarse |
| 🟡 **PROPUESTO** | Pendiente de ratificación |
| ⚪ **PENDIENTE** | No decidido; no debe darse por resuelto |

### 📚 Documentación

| Documento | Contenido |
|---|---|
| 📘 [Constitución arquitectónica V1.1](docs/constitucion/PACTORA_CONSTITUCION_ARQUITECTONICA_V1_1.md) | Fuente de verdad: visión, principios, dominio y arquitectura |
| 🗂️ [Registro de decisiones](docs/decisiones.md) | Estado de cada decisión fundacional y técnica |
| ❓ [Decisiones pendientes](docs/pendientes.md) | Cuestiones abiertas, en orden de prioridad |
| 🗺️ [Hoja de ruta](docs/hoja-de-ruta.md) | Etapas y criterios de aceptación del MVP |
| 📖 [Glosario](docs/glosario.md) | Terminología y estados |
| 🏷️ [ADRs](docs/adr/README.md) | Registros de decisiones de arquitectura |
| 🤝 [Guía de contribución](CONTRIBUTING.md) | Cómo proponer y registrar cambios |
| 🤖 [AGENTS.md](AGENTS.md) | Reglas para agentes de IA que trabajen aquí |

---

<div align="center">

**La inteligencia genera propuestas. La arquitectura limita lo que puede hacer. La verificación comprueba el resultado. El desarrollador conserva la autoridad final.**

<sub>PACTORA es el nombre adoptado para el producto; su disponibilidad como marca y dominio aún no se ha comprobado. Licencia pendiente de decisión (Constitución §21.1): hasta entonces, todos los derechos reservados.</sub>

</div>
