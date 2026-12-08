# Glosario

Terminología del proyecto según la [Constitución V1.1](constitucion/PACTORA_CONSTITUCION_ARQUITECTONICA_V1_1.md) (§7.1, §24). Los términos técnicos se mantienen en inglés para coincidir con los nombres de los componentes.

| Término | Definición |
|---|---|
| Agent | Proceso lógico que utiliza modelo, contexto y herramientas para perseguir una tarea. |
| Artifact | Diff, patch, informe, archivo o resultado generado durante una ejecución. |
| BYOK | *Bring Your Own Key*: uso de credenciales de proveedor aportadas por el usuario. |
| Checkpoint | Estado persistente desde el que se puede evaluar una recuperación. |
| Context Builder | Componente que proporciona a cada agente solo el contexto relevante y permitido. |
| Control Plane | Capa que coordina tareas, políticas, autorizaciones y estado. |
| Decision Registry | Decisiones confirmadas por el desarrollador, con autoridad normativa. |
| Evidence | Registro verificable de una comprobación o acontecimiento. |
| Evidence Bundle | Expediente de evidencias de una ejecución (formato pendiente). |
| Execution | Intento concreto de realizar una Task. Una Task puede tener varias. |
| Execution Journal | Registro append-only y ordenado de los eventos de una ejecución. |
| Execution Plane | Infraestructura (workers y sandboxes) donde se ejecuta el trabajo. |
| Fencing token | Generación asociada a un lease que impide que un worker antiguo modifique el estado. |
| Lease | Asignación temporal de trabajo a un worker. |
| Operation | Acción concreta solicitada o ejecutada. |
| Policy Engine | Componente que decide si una operación está permitida. |
| Policy Enforcement Point | Componente que aplica la decisión del Policy Engine (ver Tool Broker). |
| Project | Unidad lógica de software, potencialmente multirrepositorio. |
| Project Intelligence / Project Knowledge | Conocimiento técnico persistente, versionado y con procedencia del proyecto. |
| Project Snapshot | Conjunto exacto de revisiones y estados de repositorios usados por una ejecución. |
| R0–R4 | Niveles de riesgo de una operación, de lectura sin efectos (R0) a riesgo crítico (R4). |
| Repository | Repositorio Git asociado a un proyecto. |
| Sandbox | Entorno aislado y efímero de ejecución. |
| Step | Fase o paso dentro de una ejecución. |
| Task | Unidad de trabajo de ingeniería solicitada por el usuario. No es una conversación. |
| Task Contract | Contrato estructurado y versionado de objetivo, alcance, permisos y criterios de aceptación. |
| Tool Broker | Intermediario que aplica políticas antes de ejecutar herramientas. |
| Transactional Outbox | Patrón que registra cambio de estado y evento pendiente en la misma transacción. |
| Verification Engine | Sistema independiente que comprueba resultados. |
| Worker / Runner | Componente que ejecuta operaciones dentro de un entorno controlado. |
| Workflow Runtime | Motor que gestiona el ciclo de vida y la recuperación de ejecuciones. |
| Workspace | Entorno personal del desarrollador: configuración y conexiones. |

## Estados de tarea (§9.4, conceptuales)

`DRAFT` · `DISCOVERY` · `PLANNING` · `AWAITING_APPROVAL` · `EXECUTING` · `VERIFYING` · `NEEDS_INPUT` · `BLOCKED` · `COMPLETED` · `COMPLETED_WITH_WARNINGS` · `FAILED` · `CANCELLED`

`COMPLETED` no implica que los cambios estén fusionados ni desplegados.

## Estados de verificación (§14.6)

`VERIFIED` · `VERIFIED_WITH_WARNINGS` · `FAILED` · `INCONCLUSIVE` · `BLOCKED` · `NOT_APPLICABLE`

Una prueba que no se pudo ejecutar nunca cuenta como superada.
