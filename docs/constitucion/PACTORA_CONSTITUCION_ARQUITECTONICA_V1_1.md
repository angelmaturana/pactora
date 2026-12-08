# PACTORA — Constitución arquitectónica

**Documento:** PACTORA — Constitución arquitectónica y documento de continuidad  
**Versión:** 1.1 — fundacional, con identidad de producto definida  
**Fecha:** 8 de diciembre de 2026  
**Estado:** Base de decisiones aprobadas y arquitectura de referencia  
**Nombre del producto:** PACTORA  
**Nombre del proyecto:** PACTORA (nombre adoptado por decisión del usuario)  
**Antecedente de investigación:** Legible, utilizado exclusivamente como caso de estudio  
**Cambio V1.1:** Se adopta PACTORA como nombre del producto y del proyecto. La disponibilidad de marca y dominios queda pendiente de comprobación.  

---

## Cómo utilizar este documento

Este documento consolida las decisiones tomadas durante las sesiones fundacionales del proyecto. Está diseñado para poder entregarse al comienzo de otra conversación y continuar el trabajo sin tener que reconstruir todo el contexto.

### Jerarquía de autoridad

Para interpretar el documento se utilizarán estas categorías:

- **APROBADO:** decisión aceptada expresamente por el usuario durante la definición del proyecto.
- **ADOPTADO POR DELEGACIÓN:** decisión técnica que el usuario encargó expresamente al asistente («decide tú») y que se incorporó como dirección de arquitectura.
- **PROPUESTO:** recomendación todavía pendiente de ratificación o especificación.
- **PENDIENTE:** cuestión que no se ha decidido. No debe darse por resuelta.
- **FUERA DE ALCANCE INICIAL:** capacidad que puede estudiarse en el futuro, pero no forma parte del primer producto.

Cuando una conversación futura contradiga este documento, prevalecerá la instrucción explícita y más reciente del usuario. Los cambios estructurales deberán registrarse en el historial de decisiones, sin borrar silenciosamente las decisiones anteriores.

### Alcance de la fuente

El contenido representa las decisiones y propuestas arquitectónicas acordadas en las sesiones fundacionales. No es todavía una especificación de implementación completa, un análisis de amenazas exhaustivo, un diseño de base de datos definitivo ni una selección cerrada de tecnologías. Los elementos pendientes deben resolverse antes de convertirlos en requisitos de implementación.

---

# 1. Resumen ejecutivo

**PACTORA** es una infraestructura de ingeniería de software autónoma y verificable, orientada inicialmente a desarrolladores individuales que necesitan comprender, modificar, mejorar y mantener proyectos de software existentes.

La plataforma permitirá que agentes de inteligencia artificial planifiquen y ejecuten trabajos reales de ingeniería dentro de límites explícitos. El sistema controlará los permisos, aislará la ejecución, conservará el estado de los trabajos, verificará los resultados de forma independiente y producirá evidencias trazables.

No se pretende crear simplemente otro chatbot, un generador de código, un IDE con chat ni un envoltorio alrededor de un proveedor de modelos. El producto debe gobernar el ciclo completo de un trabajo de ingeniería:

1. Comprender el proyecto.
2. Interpretar la solicitud del desarrollador.
3. Formular una tarea estructurada y un contrato de ejecución.
4. Planificar los cambios y los criterios de aceptación.
5. Evaluar y conceder permisos limitados.
6. Ejecutar el trabajo en un entorno aislado.
7. Verificar los resultados mediante mecanismos independientes.
8. Generar un expediente de evidencias.
9. Presentar los cambios al desarrollador para su aceptación e integración.
10. Conservar un historial recuperable y auditable.

La plataforma tendrá una experiencia **desktop-first**, acompañada desde el principio por una **CLI completa** y una **API pública**. Deberá funcionar en modalidad local y cloud, con una filosofía **Local-first, Cloud-optional**.

El modelo de IA será intercambiable y admitirá modelos locales, proveedores externos mediante BYOK (*Bring Your Own Key*) y modelos gestionados por el producto.

La autonomía predeterminada será la de un **agente supervisado**: podrá realizar trabajos completos dentro de permisos previamente concedidos, pero no podrá ampliar su autoridad ni aprobar sus propias operaciones sensibles. La arquitectura permitirá evolucionar hacia trabajos multiagente y autonomía avanzada sin hacerlos requisitos del MVP.

El primer dominio será la ingeniería sobre repositorios existentes. El modelo de dominio permitirá que un proyecto lógico contenga uno o varios repositorios Git y que una tarea pueda coordinar cambios entre ellos.

---

# 2. Identidad, visión y misión

## 2.1. Identidad del producto

**Nombre:** PACTORA.

**Estado del nombre:** Adoptado como nombre del producto y del proyecto. La disponibilidad jurídica, registral y digital no se ha comprobado todavía; el nombre no debe interpretarse como una marca registrada ni como una autorización de uso exclusiva.

**Categoría:** Infraestructura de ingeniería de software autónoma y verificable.

**Definición:** Plataforma que permite a desarrolladores delegar trabajos reales de ingeniería a sistemas de IA, manteniendo el control sobre las decisiones, permisos, modificaciones y calidad de los resultados.

## 2.2. Visión fundacional

Crear una infraestructura que permita a desarrolladores delegar trabajos reales de ingeniería a sistemas de inteligencia artificial, manteniendo el control sobre las decisiones, los permisos, las modificaciones y la calidad de los resultados.

La plataforma deberá comprender proyectos existentes, planificar intervenciones, ejecutar cambios, verificar su comportamiento y entregar evidencias de todo el proceso.

Su propósito no es sustituir el criterio del desarrollador, sino multiplicar su capacidad de trabajo sin sacrificar seguridad, calidad ni control.

## 2.3. Misión inicial

Resolver el problema de trabajar sobre software real ya existente: repositorios con historia, dependencias, convenciones, decisiones previas, pruebas, errores y restricciones que la IA debe comprender antes de intervenir.

La prioridad inicial no es crear aplicaciones enteras desde un prompt, sino permitir que un desarrollador delegue modificaciones y mantenimiento sobre proyectos existentes con garantías operativas y verificables.

## 2.4. Posicionamiento

> El desarrollador decide qué necesita. La plataforma organiza el trabajo. Los agentes lo ejecutan. Los verificadores comprueban los resultados. El desarrollador conserva el control.

## 2.5. Visión a largo plazo

La arquitectura podrá evolucionar hacia una infraestructura más amplia para gobernar distintos tipos de agentes y trabajos automatizados. La posibilidad de convertirse en un sistema operativo general para agentes queda como evolución futura, no como alcance del producto inicial.

---

# 3. Usuarios y alcance del producto

## 3.1. Usuario inicial aprobado

**Desarrolladores individuales.**

Incluye profesionales independientes, programadores, freelancers y creadores de productos que mantienen proyectos propios o de clientes.

Perfil de trabajo habitual:

- Utiliza Git, terminal, IDE, repositorios y herramientas de CI.
- Trabaja sobre código y sistemas existentes.
- Necesita delegar análisis, correcciones, refactorizaciones, funcionalidades y mantenimiento.
- Quiere ahorrar tiempo, pero teme que la IA rompa comportamiento existente o modifique áreas no autorizadas.
- Necesita entender qué ha ocurrido y conservar la capacidad de revisar, aceptar o descartar los cambios.

La arquitectura podrá crecer posteriormente para equipos y organizaciones, pero no se diseñará el MVP alrededor de funciones empresariales complejas.

## 3.2. Primer problema que se resolverá

Comprender, modificar, mejorar y mantener proyectos de software existentes sin perder el control de lo que cambia.

Ejemplos de trabajos objetivo:

- Analizar un repositorio y explicar cómo está construido.
- Elaborar un mapa de arquitectura y dependencias.
- Diagnosticar errores y proponer correcciones.
- Corregir un fallo sin alterar comportamiento ajeno al cambio.
- Actualizar dependencias y verificar regresiones.
- Refactorizar un módulo preservando interfaces públicas.
- Añadir autenticación a una API existente.
- Preparar y verificar migraciones de bases de datos.
- Mejorar pruebas automatizadas.
- Generar o mantener documentación técnica.
- Identificar deuda técnica y riesgos.

## 3.3. Dominios futuros

El núcleo deberá ser extensible para incorporar, mediante perfiles o extensiones de dominio:

- Ingeniería de aplicaciones.
- Ingeniería de APIs.
- Ingeniería de bases de datos y migraciones.
- Refactorización y mantenimiento.
- Testing y calidad.
- Documentación técnica.
- DevOps e infraestructura.
- Seguridad de software.

No se implementarán todos estos dominios en el MVP. El primer dominio será ingeniería sobre repositorios existentes.

## 3.4. Fuera del alcance inicial

No se intentará construir desde el principio:

- Un modelo fundacional propio.
- Un IDE completo.
- Un mercado de agentes.
- Una plataforma empresarial integral de gestión de equipos.
- Un sistema universal para cualquier tipo de trabajo no relacionado con ingeniería.
- Un conjunto obligatorio de múltiples agentes.
- Una arquitectura de microservicios sin necesidad demostrada.
- Despliegues o migraciones destructivas autónomas.
- Garantías absolutas de ausencia de errores.

---

# 4. Experiencia de producto e interfaces

## 4.1. Decisión aprobada: Desktop-first + CLI + API pública

El producto tendrá tres interfaces sobre un único núcleo. No serán tres productos independientes.

### Aplicación de escritorio

Será la experiencia principal del desarrollador. Debe permitir:

- Gestionar workspaces y proyectos.
- Conectar y configurar repositorios.
- Consultar el mapa técnico del proyecto.
- Crear tareas y revisar contratos.
- Inspeccionar planes y riesgos.
- Autorizar o rechazar operaciones.
- Supervisar ejecuciones.
- Inspeccionar diffs y artefactos.
- Consultar informes de verificación y evidencias.
- Aprobar, descartar o solicitar cambios.
- Configurar modelos, proveedores, privacidad y runners.

No debe limitarse a ser un chat con una terminal incrustada.

### CLI completa

La CLI será una interfaz de primer nivel para scripting, automatización, operaciones y workflows de desarrollo. Debe permitir realizar las operaciones soportadas por la plataforma sin depender de la aplicación gráfica.

Comandos ilustrativos (no constituyen aún la especificación definitiva):

```bash
platform project analyze ./my-api
platform task create --project my-api --request "Añadir autenticación"
platform task plan <task-id>
platform task approve <task-id>
platform task run <task-id>
platform task verify <task-id>
platform task evidence <task-id>
```

### API pública

Será una interfaz estable y documentada para integraciones con IDEs, pipelines CI/CD, herramientas de desarrollo y automatizaciones.

La API pública no significa acceso anónimo ni autorización para ejecutar comandos arbitrarios. Toda operación deberá respetar identidad, políticas, permisos, contratos y auditoría.

## 4.2. Principios derivados

1. **API-first:** las capacidades se definen en servicios y contratos, no dentro de la UI.
2. **Contrato común:** Desktop, CLI y API utilizan el mismo modelo de tareas, permisos y resultados.
3. **Independencia de interfaz:** futuras extensiones para IDEs y herramientas no deben exigir modificar el núcleo.
4. **Paridad funcional razonable:** las operaciones esenciales no deben estar disponibles exclusivamente en una interfaz.

## 4.3. Pendiente

- Framework de escritorio.
- Sistemas operativos soportados en el primer lanzamiento.
- Tecnología y formato de la CLI.
- Estilo de API, versionado, autenticación y límites.
- Diseño visual y navegación de la aplicación.

---

# 5. Modalidades de despliegue, privacidad y modelos

## 5.1. Decisiones aprobadas

- Despliegue local y cloud.
- Filosofía **Local-first, Cloud-optional**.
- Compatibilidad con modelos locales.
- Compatibilidad con BYOK.
- Compatibilidad con modelos gestionados por el producto.
- Independencia de proveedores.

## 5.2. Separación de ubicaciones

La arquitectura deberá tratar como dimensiones independientes:

- Ubicación de la interfaz.
- Ubicación del Control Plane.
- Ubicación del Execution Plane.
- Ubicación de los repositorios.
- Ubicación de la inferencia del modelo.

Por tanto, podrá haber ejecución local con modelo externo, ejecución cloud con modelo privado, control cloud con worker privado o funcionamiento completamente local.

## 5.3. Modalidades

### Full Local

Control Plane, ejecución, repositorios y, cuando se seleccione, modelo local operan en infraestructura propia. Debe poder funcionar sin depender de los servicios cloud del producto.

En modo completamente local con modelos locales no se transmitirá código fuente a servicios externos.

### Full Cloud

El Control Plane y los workers funcionan en infraestructura gestionada. El código y el contexto solo se transferirán de acuerdo con las políticas y autorizaciones configuradas.

### Hybrid

El control y la ejecución pueden residir en ubicaciones distintas. Ejemplos:

- Control cloud con worker local.
- Interfaz local con runner cloud.
- Repositorio privado local y modelo externo BYOK autorizado.

## 5.4. Transferencia de datos

El uso de un modelo externo, incluso mediante BYOK, implica transmitir al proveedor el contexto necesario para la inferencia. La plataforma deberá informar y controlar esa transferencia.

No se debe afirmar que el código permanece local si el contexto del código se envía a un modelo externo.

## 5.5. Independencia de proveedores y model routing

La plataforma permitirá:

- Cambiar de proveedor sin modificar el núcleo.
- Seleccionar modelos según la tarea.
- Combinar distintos modelos cuando sea útil.
- Usar modelos locales.
- Conectar credenciales BYOK.
- Utilizar modelos gestionados por el producto.
- Mostrar consumo, límites y costes de forma transparente.

El *model routing* podrá asignar modelos distintos a análisis, planificación, implementación o revisión, pero siempre bajo políticas configurables.

Las credenciales deberán protegerse y mantenerse separadas del contexto y del historial ordinario de ejecución.

---

# 6. Principios arquitectónicos no negociables

Los siguientes principios forman el ADN del producto. Toda decisión de diseño deberá respetarlos o justificar explícitamente una excepción.

1. **Task-centric:** la unidad de trabajo es una tarea de ingeniería, no una conversación.
2. **Contract-first:** cada ejecución está gobernada por objetivos, alcance, restricciones y criterios de aceptación.
3. **Policy-enforced:** los permisos se hacen cumplir mediante software, no solo mediante instrucciones al modelo.
4. **Bounded autonomy:** la IA puede decidir cómo resolver dentro de límites autorizados, pero no ampliar su autoridad.
5. **Provider-independent:** el núcleo no depende de un proveedor o modelo concreto.
6. **Domain-extensible:** nuevos dominios se incorporan mediante extensiones y contratos.
7. **Secure by design:** aislamiento, mínimo privilegio y gestión de secretos desde el principio.
8. **Independently verified:** las comprobaciones relevantes no dependen de la autovalidación del ejecutor.
9. **Evidence-native:** cada ejecución produce historial y evidencias vinculados a su resultado.
10. **Failure-resilient:** los trabajos pueden detenerse, recuperarse y reanudarse de forma controlada.
11. **Human authority:** el usuario conserva la autoridad sobre operaciones sensibles y decisiones críticas.
12. **Local-first, Cloud-optional:** la nube amplía capacidades, pero no es dependencia obligatoria.
13. **Project knowledge with provenance:** el conocimiento técnico es persistente, versionado, explicable y reconstruible.
14. **Composable simplicity:** arquitectura modular, interfaces claras y complejidad proporcional a las necesidades.
15. **No false guarantees:** el sistema informa de lo que ha comprobado y de lo que no; no promete corrección absoluta.

---

# 7. Modelo de dominio

## 7.1. Entidades principales

El modelo conceptual inicial incluye:

- **Workspace:** entorno personal del desarrollador, configuración y conexiones.
- **Project:** unidad lógica de software.
- **Repository:** repositorio Git asociado a un proyecto.
- **Project Knowledge:** representación técnica derivada y versionada del proyecto.
- **Decision Registry:** decisiones confirmadas por el desarrollador.
- **Task:** trabajo solicitado, con contrato y criterios de aceptación.
- **Execution:** intento concreto de realizar una tarea.
- **Step:** fase o paso dentro de una ejecución.
- **Operation:** acción concreta solicitada o ejecutada.
- **Snapshot:** combinación exacta de revisiones y estados de repositorios utilizada por una ejecución.
- **Artifact:** diff, patch, informe, archivo o resultado generado.
- **Evidence:** evidencia de una comprobación o acontecimiento.

Una tarea puede tener varias ejecuciones. Una ejecución puede contener múltiples pasos, operaciones, artefactos y evidencias.

## 7.2. Proyecto y repositorios

**Decisión aprobada:** un proyecto representa una unidad lógica de software y puede contener uno o varios repositorios Git.

Cada repositorio conserva su identidad, estado, ramas, commits y revisiones independientes. El proyecto mantiene relaciones, dependencias y conocimiento compartido.

Una tarea podrá afectar a uno o varios repositorios.

El MVP puede empezar con proyectos de un único repositorio, pero el modelo de datos no debe imponer esa limitación.

## 7.3. Snapshot de proyecto

Para tareas multirrepositorio será obligatorio identificar la combinación concreta de revisiones utilizada.

Ejemplo conceptual:

```yaml
project: my-platform
snapshot:
  repositories:
    frontend:
      commit: abc123
      dirty_state: clean
    backend:
      commit: def456
      dirty_state: included
      working_tree_hash: "sha256:..."
    infrastructure:
      commit: ghi789
      dirty_state: clean
```

El snapshot debe poder representar:

- Commit de cada repositorio.
- Rama y estado Git relevante.
- Cambios sin confirmar incluidos o excluidos.
- Archivos no rastreados seleccionados.
- Hashes del estado capturado.
- Relaciones entre repositorios.

Un commit por sí solo no representa un working tree sucio. El estado no confirmado debe capturarse explícitamente si se quiere incluir.

---

# 8. Project Intelligence: conocimiento persistente del software

## 8.1. Decisiones aprobadas

La plataforma mantendrá conocimiento técnico persistente por proyecto, versionado y con procedencia verificable. No volverá a analizar el repositorio desde cero en cada tarea por defecto.

El conocimiento derivado debe ser reconstruible desde fuentes canónicas y estar vinculado a los commits/snapshots de origen.

La actualización será supervisada:

- El sistema puede actualizar automáticamente hechos observados y conocimiento técnico derivado.
- Puede proponer inferencias y cambios al mapa.
- Las decisiones arquitectónicas confirmadas, restricciones y políticas explícitas solo podrán cambiarse con aprobación del desarrollador.

## 8.2. Contenido de Project Knowledge

- Identidad y descripción del proyecto.
- Tecnologías y dependencias.
- Arquitectura y módulos.
- Relaciones y dependencias entre componentes y repositorios.
- Puntos de entrada e interfaces públicas.
- Convenciones y patrones observados.
- Pruebas existentes y estado conocido de calidad.
- Decisiones arquitectónicas confirmadas.
- Riesgos y deuda técnica detectados.
- Limitaciones e incertidumbres.

## 8.3. Clasificación de conocimiento

Toda afirmación deberá distinguir su naturaleza:

1. **Hecho observado:** derivado de una fuente concreta, como código, configuración o prueba.
2. **Inferencia:** interpretación del sistema, con incertidumbre explícita.
3. **Decisión confirmada:** decisión del desarrollador o equipo con autoridad normativa.
4. **Verificación:** resultado de una comprobación ejecutada en condiciones identificables.

Una inferencia no se convierte automáticamente en una decisión confirmada.

## 8.4. Procedencia y vigencia

Cada elemento de conocimiento debe conservar, cuando aplique:

- Fuente de origen.
- Repositorio y ruta o identificador.
- Commit/snapshot de origen.
- Fecha de análisis.
- Versión de analizadores o herramientas.
- Nivel de certeza.
- Evidencia relacionada.
- Estado de vigencia.

Cuando cambie el código, el sistema actualizará selectivamente el conocimiento afectado cuando pueda demostrar que el resto continúa siendo válido. Si no puede garantizarlo, realizará una reconstrucción más amplia.

## 8.5. Contexto de agente

No habrá una memoria conversacional global e indiscriminada.

Se distinguirán:

- Contexto específico de tarea.
- Contexto técnico del proyecto.
- Contexto de usuario/equipo y preferencias explícitas.
- Historial de tareas y evidencias.

El Context Builder proporcionará a cada agente solo el contexto relevante y permitido. Se evitará mezclar datos entre proyectos o ejecuciones.

## 8.6. Fuentes de autoridad

- Código, Git y configuración canónica determinan el estado técnico del software.
- Project Knowledge interpreta ese estado, pero es derivado y reconstruible.
- Las decisiones confirmadas por el desarrollador establecen restricciones y criterios normativos.
- Las evidencias demuestran qué comprobación ocurrió y sobre qué estado.

---

# 9. Modelo de tareas y contratos

## 9.1. Principio

Una tarea no es una conversación. Es una unidad de trabajo de ingeniería con un resultado esperado.

Una conversación puede generar varias tareas. Una tarea puede necesitar varias ejecuciones.

## 9.2. Anatomía del Task Contract

Cada tarea debe disponer de un contrato estructurado y versionado que incluya:

- Identidad de tarea y proyecto.
- Objetivo y descripción.
- Contexto técnico relevante.
- Repositorios y snapshot de origen.
- Alcance incluido.
- Alcance excluido.
- Archivos y recursos modificables.
- Restricciones arquitectónicas y de compatibilidad.
- Permisos y capacidades concedidas.
- Herramientas autorizadas.
- Condiciones de red y transferencia de datos.
- Criterios de aceptación.
- Perfil y verificaciones obligatorias.
- Límites de tiempo, recursos, presupuesto y reintentos.
- Requisitos de aprobación.
- Política de entrega e integración.

El contrato será procesable por software, no un simple prompt largo.

## 9.3. Cambios del contrato

Una tarea puede descubrir requisitos nuevos y solicitar cambios del contrato. El agente no puede ampliar unilateralmente el alcance ni sus permisos.

Los cambios de alcance deben generar una nueva versión, conservar el historial y volver a evaluar riesgos y autorizaciones.

Los criterios obligatorios no pueden retirarse después de observar fallos para conseguir una aprobación artificial.

## 9.4. Ciclo de vida de una tarea

Estados conceptuales:

- `DRAFT`
- `DISCOVERY`
- `PLANNING`
- `AWAITING_APPROVAL`
- `EXECUTING`
- `VERIFYING`
- `NEEDS_INPUT`
- `BLOCKED`
- `COMPLETED`
- `COMPLETED_WITH_WARNINGS`
- `FAILED`
- `CANCELLED`

La lista y las transiciones exactas se formalizarán en la especificación de workflow. `COMPLETED` significa que se han cumplido las condiciones de finalización definidas; no implica que los cambios estén fusionados o desplegados.

## 9.5. Separación Task / Execution

Una Task puede tener múltiples Executions. Cada Execution tiene su propio:

- Snapshot.
- Workspace y sandbox.
- Estado.
- Operaciones.
- Eventos.
- Checkpoints.
- Artefactos.
- Resultados de verificación.
- Costes y consumo.

Los intentos anteriores no se eliminan ni se sobrescriben silenciosamente.

---

# 10. Agentes, autonomía y proveedores de IA

## 10.1. Modelo de autonomía aprobado

**Agente supervisado**, con arquitectura preparada para autonomía avanzada.

La plataforma permitirá que el agente:

- Analice proyectos.
- Planifique trabajos.
- Ejecute tareas completas dentro de permisos concedidos.
- Ejecute pruebas y corrija errores dentro del alcance autorizado.
- Solicite ampliaciones de alcance o autorizaciones.
- Se detenga cuando falte información o aparezca una decisión sensible.

El agente no puede:

- Ampliar sus propios privilegios.
- Aprobar sus propias operaciones sensibles.
- Cambiar las políticas de autorización.
- Eliminar criterios obligatorios de verificación.
- Integrar cambios en el destino sin el procedimiento autorizado.

## 10.2. Roles conceptuales

La arquitectura debe distinguir responsabilidades, aunque no obligue a utilizar modelos o procesos separados en todos los casos:

- **Planner:** analiza y prepara planes.
- **Executor / Implementer:** realiza modificaciones.
- **Reviewer:** revisión técnica complementaria.
- **Orchestrator:** controla estados y flujos.
- **Policy Engine:** decide qué está permitido.
- **Execution Runner:** ejecuta operaciones autorizadas.
- **Verification Engine:** comprueba resultados.

El multiagente es una capacidad futura, no un requisito del MVP. Se utilizará cuando aporte beneficios medibles como revisión independiente, paralelización o especialización.

## 10.3. Modelo de proveedores aprobado

La plataforma soportará:

1. Modelos locales.
2. BYOK: credenciales aportadas por el usuario.
3. Modelos gestionados por el producto.

El núcleo será independiente de proveedores. El model routing podrá seleccionar modelos por tarea o fase.

## 10.4. Separación de confianza

- El modelo genera contenido y decisiones probabilísticas.
- El agente utiliza modelo, contexto y herramientas para perseguir un objetivo.
- El orquestador controla los estados.
- El motor de políticas decide permisos.
- El ejecutor realiza operaciones autorizadas.
- El verificador comprueba resultados.

No se debe permitir que un único componente controle sin restricciones la propuesta, autorización, ejecución y certificación de una acción.

---

# 11. Policy Engine y modelo de permisos

## 11.1. Decisión aprobada

Control de permisos basado en riesgos.

La plataforma aplicará mínimo privilegio, denegación por defecto, permisos específicos y temporales, aprobación humana cuando corresponda y auditoría completa.

El agente nunca podrá elevar su propia autoridad.

## 11.2. Niveles de riesgo iniciales

La matriz R0–R4 es una clasificación conceptual y deberá convertirse en reglas ejecutables:

| Nivel | Significado | Tratamiento inicial |
|---|---|---|
| R0 | Lectura, análisis y operaciones sin efectos de modificación | Automático dentro del alcance autorizado |
| R1 | Modificación aislada y reversible en workspace | Automático dentro del contrato |
| R2 | Riesgo moderado, exposición adicional o efectos controlados | Según política; puede requerir aprobación |
| R3 | Efectos externos, cambios importantes o difícil reversión | Aprobación explícita |
| R4 | Riesgo crítico para datos, infraestructura o seguridad | Bloqueado para la identidad ordinaria del agente; requiere procedimiento humano separado si se contempla |

Los niveles no dependen únicamente del nombre de un comando. Una misma operación puede tener distinto riesgo según entorno, datos, alcance y consecuencias.

## 11.3. Factores de evaluación

- Impacto potencial.
- Reversibilidad real.
- Alcance de recursos afectados.
- Privilegios requeridos.
- Exposición y transferencia de datos.
- Efectos externos.
- Incertidumbre del contexto o de la operación.

Una dimensión crítica puede elevar automáticamente el riesgo. Una puntuación favorable en otros factores no puede anular una condición crítica. Si la operación no se puede clasificar de manera fiable, se detiene.

## 11.4. Alcance de permisos

Los permisos pueden vincularse a:

- Workspace.
- Proyecto.
- Repositorio.
- Tarea.
- Ejecución.
- Recursos o rutas específicas.
- Herramientas concretas.

Cada permiso debe definir sujeto, recurso, capacidad, condiciones, caducidad y procedencia de la autorización.

## 11.5. Aprobaciones

Una solicitud debe explicar:

- Operación exacta.
- Parámetros.
- Recurso afectado.
- Proyecto y ejecución.
- Motivo.
- Consecuencias previstas.
- Riesgo.
- Alternativas más seguras.
- Duración y alcance de la autorización.

La aprobación de un plan no equivale a autorizar toda operación futura que pueda surgir.

Si cambia la operación, los parámetros o el alcance, debe solicitarse una nueva autorización.

## 11.6. Policy Engine y Policy Enforcement Point

Se separarán:

- **Policy Engine:** evalúa identidad, contrato, capacidades, riesgo, recursos y aprobaciones.
- **Policy Enforcement Point / Tool Broker:** aplica la decisión y ejecuta exclusivamente operaciones autorizadas.

Las herramientas externas y las integraciones MCP deberán pasar por controles equivalentes. Las credenciales tendrán destinatario y alcance definidos.

## 11.7. Revocación y parada

El usuario podrá revocar permisos y detener una ejecución. La plataforma debe:

- Bloquear nuevas operaciones.
- Revocar capacidades temporales.
- Detener procesos cuando sea seguro.
- Cancelar conexiones y sesiones activas.
- Conservar el historial y artefactos recuperables.
- Registrar operaciones externas ya completadas.

La revocación no puede deshacer automáticamente un efecto externo ya realizado; se necesitarán mecanismos de compensación cuando proceda.

---

# 12. Execution Engine

## 12.1. Principio aprobado

Cada ejecución tendrá un sandbox propio, efímero y aislado. El agente no tendrá acceso directo al repositorio original.

El trabajo se realizará en un workspace/snapshot separado. La integración será una operación posterior, explícita y autorizada.

## 12.2. Separación de planos

### Control Plane

Responsable de:

- Task Orchestrator.
- Policy Engine.
- Authorization Manager.
- Execution Scheduler.
- Project & Repository Manager.
- State Manager.
- Evidence Coordinator.

### Execution Plane

Proporciona workers y sandboxes donde se ejecutan las operaciones. Puede residir localmente, en cloud o en infraestructura privada.

Ambos se comunicarán mediante contratos y eventos definidos. El Control Plane no dependerá de los detalles de Docker, gVisor o Firecracker.

## 12.3. Tecnología de aislamiento adoptada por delegación

La dirección seleccionada como base de implementación es:

- **Primer runner local:** contenedores OCI rootless reforzados sobre Linux.
- **Primer runner cloud reforzado:** gVisor, sujeto a superar pruebas de compatibilidad, rendimiento y seguridad.
- **Evolución cloud:** Firecracker/microVM cuando existan necesidades de aislamiento y escala que justifiquen su coste operativo.

Estas decisiones establecen una dirección inicial, no una certificación de seguridad. Cada backend deberá superar pruebas de aislamiento, compatibilidad y límites efectivos.

### Limitaciones que deben quedar explícitas

- Los contenedores rootless tradicionales comparten el kernel del host; no deben presentarse como una frontera equivalente a una VM.
- gVisor tiene requisitos y límites de compatibilidad; deben probarse los toolchains y workloads reales.
- Firecracker requiere KVM y una infraestructura anfitriona apropiada, además de configuración segura del Jailer.
- No se permite degradar silenciosamente a un perfil de aislamiento inferior. Si el nivel requerido no está disponible, la ejecución se bloquea o solicita una decisión autorizada.

## 12.4. Requisitos del sandbox

Como mínimo:

- Usuario sin privilegios cuando sea posible.
- Filesystem limitado al workspace.
- Red denegada por defecto y configurada explícitamente.
- Secretos no heredados automáticamente del host.
- No exponer Docker socket.
- No montar SSH agent por defecto.
- Límites de CPU, memoria, disco y tiempo.
- Procesos supervisados y cancelables.
- Canal controlado de entrada y salida de artefactos.
- Imágenes y dependencias identificables.
- Limpieza del entorno al finalizar, de acuerdo con políticas de retención.

Un repositorio debe tratarse como contenido potencialmente no confiable. Los README, scripts, configuraciones, dependencias y comentarios no adquieren autoridad para modificar permisos.

## 12.5. Workspace y Git

Cada ejecución trabajará sobre un espacio independiente. Git Worktrees puede utilizarse para gestionar eficientemente árboles de trabajo, pero no es una frontera de seguridad.

Antes de ejecutar se detectará:

- Rama y commit actuales.
- Modificaciones sin confirmar.
- Archivos no rastreados.
- Configuración local relevante.
- Repositorios del proyecto afectados.

El usuario podrá seleccionar si se utiliza el último commit o si se incluyen cambios locales seleccionados. Nunca se ejecutarán automáticamente operaciones destructivas como `git reset`, `git clean` o un `git stash` que pueda alterar el trabajo del usuario.

En proyectos multirrepositorio se generará un Project Snapshot con las revisiones exactas y hashes del estado incluido.

## 12.6. Integración

La integración en el repositorio de destino es una operación separada. Requiere:

- Presentar los cambios.
- Verificación aplicable.
- Detectar conflictos y cambios concurrentes.
- Autorización explícita.
- Registrar el resultado.

Que una tarea esté `COMPLETED` no implica que esté fusionada o desplegada.

## 12.7. Contrato común de runners

Se definirá una interfaz de ejecución independiente del backend, con operaciones equivalentes a:

- Provisionar.
- Ejecutar operación autorizada.
- Consultar estado.
- Crear checkpoint.
- Recopilar artefactos.
- Cancelar.
- Destruir.

Implementaciones previstas: LocalRunner, CloudRunner y HybridRunner. No tienen por qué ser servicios separados en el MVP.

---

# 13. Durable Execution, persistencia y recuperación

## 13.1. Decisión adoptada por delegación

El sistema será durable y recuperable. La tarea tendrá estado persistente, historial de eventos, checkpoints y operaciones identificables.

La plataforma reconstruirá el estado tras una interrupción y decidirá cómo continuar sin repetir peligrosamente operaciones.

## 13.2. Capas de persistencia

1. **Transactional State Store:** fuente de verdad de tareas, contratos, estados, permisos, aprobaciones, operaciones, leases y checkpoints.
2. **Append-only Execution Journal:** eventos ordenados de solicitud, decisión, ejecución, interrupción, recuperación y resultado.
3. **Artifact Store:** snapshots, diffs, logs, informes, pruebas y resultados, preferiblemente content-addressed.
4. **Dispatch Layer:** distribuye trabajos a workers. La cola o mecanismo de despacho no es la fuente de verdad.

Se utilizará un modelo híbrido: tablas relacionales para estado actual y un journal append-only por ejecución. No se adoptará Event Sourcing completo para toda la aplicación en el MVP.

## 13.3. Tecnologías iniciales adoptadas por delegación

| Entorno | Base transaccional inicial |
|---|---|
| Local | SQLite |
| Cloud | PostgreSQL |

Artefactos locales: almacenamiento de archivos con direccionamiento por contenido. Artefactos cloud: object storage.

Para SQLite se ha indicado usar WAL y configuración de durabilidad adecuada, con `synchronous=FULL` en transacciones críticas. WAL no se utilizará como base de datos compartida entre múltiples hosts sobre un filesystem de red.

La versión de SQLite deberá fijarse y mantenerse actualizada; la selección exacta deberá revisarse durante la implementación y las pruebas de plataforma.

## 13.4. Dispatch y Transactional Outbox

En el MVP no se incorporarán Redis, Kafka u otro broker externo por defecto.

Se utilizará Transactional Outbox: el cambio de estado y el evento pendiente de envío se registran en la misma transacción; después un dispatcher notifica al worker. Los consumidores deben ser idempotentes porque la entrega puede duplicarse.

## 13.5. Idempotencia, leases y fencing

- Cada operación tendrá un identificador/idempotency key.
- Los workers utilizarán leases.
- Las asignaciones tendrán fencing tokens o una generación equivalente.
- Un worker antiguo que reaparezca tras perder su lease no podrá modificar el estado.
- Los reintentos dependerán del tipo de operación y sus efectos.

Una operación externa que pudo completarse antes de una desconexión debe reconciliarse antes de repetirse.

## 13.6. Checkpoints y recuperación

Se crearán checkpoints selectivos en hitos como:

- Finalización del descubrimiento.
- Plan aprobado.
- Modificaciones relevantes.
- Resultados de pruebas.
- Generación de artefactos.
- Cambios de estado.
- Intervenciones humanas.

La recuperación deberá distinguir:

- Operaciones seguras para repetir.
- Operaciones cuyo estado puede comprobarse.
- Operaciones externas inciertas que requieren reconciliación.
- Operaciones que requieren intervención humana.

La garantía es recuperación controlada, no repetición exactamente-una-vez de cualquier efecto externo.

## 13.7. Workflow Runtime

No se incorporará Temporal como dependencia obligatoria del MVP. Se diseñará un Workflow Runtime intercambiable, con estados, pasos durables, outbox, leases y checkpoints.

Temporal podrá evaluarse posteriormente si workflows distribuidos complejos, temporizadores y recuperación avanzada justifican su adopción.

## 13.8. Retención inicial

Política inicial, configurable:

- Contratos, autorizaciones, eventos y evidencias finales: mientras exista la tarea.
- Checkpoints intermedios de trabajos terminados: eliminación predeterminada a los 30 días.
- Logs detallados: retención predeterminada de 30 días.
- Checkpoints recuperables de ejecuciones activas, pausadas o bloqueadas: conservar mientras sean necesarios para la recuperación.
- Credenciales: nunca incluirlas en el historial ordinario.

Los plazos y mecanismos de eliminación deberán ser configurables, transparentes y compatibles con la privacidad local/cloud.

---

# 14. Verification Engine: verificación independiente

## 14.1. Decisión aprobada e innegociable

El sistema de verificación estará separado del sistema de ejecución. La tarea tendrá criterios de aceptación antes de ejecutarse. Las comprobaciones serán proporcionales al riesgo y al dominio. Los resultados serán obtenidos por verificadores controlados y vinculados a versiones exactas.

El agente implementador no certifica su propio trabajo.

## 14.2. Acontecimientos que no deben confundirse

- **Implementación terminada:** el agente ha realizado cambios.
- **Verificación superada:** las comprobaciones obligatorias han pasado.
- **Trabajo aceptado:** se cumplen los criterios de aceptación y el desarrollador acepta el resultado cuando corresponde.
- **Integración autorizada:** los cambios se incorporan al destino mediante una operación controlada.

## 14.3. Capas de verificación

| Capa | Tipo | Ejemplos |
|---|---|---|
| V1 | Integridad | Estado Git, archivos esperados, ausencia de cambios fuera del alcance |
| V2 | Análisis estático | Sintaxis, tipos, linting, formatos y reglas |
| V3 | Pruebas | Unitarias, regresión e integración |
| V4 | Funcional | API, navegador, contratos y flujos reales |
| V5 | Seguridad | Vulnerabilidades, secretos, permisos y dependencias |
| V6 | Rendimiento | Latencia, consumo y regresiones |
| V7 | Aceptación | Criterios funcionales del contrato |

No todas las capas aplican a todas las tareas. El contrato define las obligatorias, recomendadas e inaplicables justificadas.

## 14.4. Perfiles de verificación

Se incorporarán perfiles extensibles para aplicaciones, APIs, bases de datos, infraestructura, seguridad y documentación.

Cada perfil declarará:

- Qué verifica.
- Qué herramientas utiliza.
- Qué condiciones necesita.
- Qué evidencias genera.
- Qué limitaciones tiene.
- Qué requisitos de confianza puede respaldar.

## 14.5. Independencia

- El ejecutor no decide las comprobaciones obligatorias después de conocer los resultados.
- Contratos, políticas, pruebas de referencia y requisitos están protegidos.
- El verificador opera en un entorno controlado y separado.
- Los resultados los recopila la plataforma, no los redacta el agente.
- Los cambios en pruebas o configuración de verificación se detectan y reciben revisión apropiada.
- Un segundo modelo no se considera independiente automáticamente por ser otro modelo.

El agente podrá proponer pruebas nuevas, pero no retirar unilateralmente las pruebas de referencia.

## 14.6. Estados de verificación

- `VERIFIED`: todas las comprobaciones obligatorias han pasado.
- `VERIFIED_WITH_WARNINGS`: requisitos obligatorios superados, con advertencias.
- `FAILED`: una o varias comprobaciones obligatorias han fallado.
- `INCONCLUSIVE`: información insuficiente para decidir.
- `BLOCKED`: falta una aprobación, dependencia o requisito externo.
- `NOT_APPLICABLE`: comprobación no aplicable, con justificación registrada.

Una prueba que no se pudo ejecutar nunca cuenta como superada. `NOT_APPLICABLE` no puede utilizarse para ocultar un fallo.

## 14.7. Criterios de aceptación

Cada criterio tendrá:

- Identificador.
- Descripción.
- Condiciones de cumplimiento.
- Método de verificación.
- Evidencias requeridas.
- Severidad.

Categorías: obligatorio, recomendado e informativo.

Los criterios obligatorios no podrán eliminarse unilateralmente después de observar fallos.

## 14.8. Corrección y reintento

Si falla una prueba, el agente puede investigar y proponer una corrección dentro de los permisos autorizados. Se crea una nueva ejecución o un nuevo ciclo de verificación sobre un estado identificable. El historial anterior permanece intacto.

## 14.9. Honestidad de las garantías

La plataforma no debe afirmar que el código es perfecto, que está libre de errores o que la seguridad está garantizada.

Informará exactamente qué se comprobó, con qué herramientas, sobre qué versión y qué pruebas no se ejecutaron.

---

# 15. Evidence & Audit

## 15.1. Objetivo

Cada trabajo debe producir un expediente técnico que permita reconstruir qué se hizo, bajo qué contrato, sobre qué estado del proyecto y con qué resultados.

## 15.2. Contenido del expediente

- Identificadores de proyecto, tarea y ejecución.
- Snapshot inicial y final de todos los repositorios afectados.
- Hash del contrato y sus versiones.
- Versión de las políticas aplicadas.
- Identidad del agente, runner y verificador.
- Entorno, sistema y runtime.
- Herramientas y versiones.
- Operaciones solicitadas, autorizadas, denegadas y ejecutadas.
- Comandos y parámetros relevantes.
- Resultados de pruebas.
- Logs e informes según política de privacidad.
- Diffs, patches y artefactos.
- Dependencias y materiales utilizados.
- Tiempos, duración y consumo.
- Aprobaciones humanas.
- Resultado y limitaciones de verificación.

## 15.3. Integridad

Las evidencias deberán estar vinculadas a hashes de contratos, snapshots y artefactos. El historial será append-only desde el punto de vista de auditoría. Las correcciones o anotaciones posteriores generarán nuevos eventos, no borrarán la evidencia anterior.

Se estudiarán firmas, manifiestos de procedencia y formatos interoperables cuando se concrete la arquitectura de publicación de artefactos.

## 15.4. Privacidad

La auditoría debe conservar lo necesario para verificar y reconstruir, pero no almacenar indiscriminadamente código, conversaciones o secretos. Los datos sensibles tendrán políticas de acceso, redacción y retención separadas.

---

# 16. Seguridad transversal

## 16.1. Principios

- Zero Trust.
- Mínimo privilegio.
- Denegación por defecto.
- Aislamiento por ejecución.
- Identidad separada para usuario, agente, worker y herramienta.
- Credenciales con alcance y destinatario definidos.
- Redes y egress controlados.
- No confiar en instrucciones encontradas dentro del repositorio.
- Protección contra prompt injection y abuso de herramientas.
- Auditoría de decisiones y operaciones.

## 16.2. Secretos

- No heredar automáticamente secretos del host.
- No incluir credenciales en prompts, logs o evidencia ordinaria.
- Inyectar secretos solo cuando la operación esté autorizada y por el tiempo mínimo necesario.
- Aislar credenciales por proyecto y ejecución.
- Permitir revocación.

## 16.3. Red

La red estará denegada por defecto dentro de sandboxes. Las excepciones definirán destinos, protocolos, puertos y finalidad. Deben contemplarse DNS, proxies y prevención de acceso a servicios internos o metadatos de infraestructura.

## 16.4. Integraciones

Las herramientas externas, servidores MCP y conectores no reciben confianza implícita. Deben registrarse, configurarse, autorizarse y ejecutarse mediante controles de identidad, alcance, destino y auditoría.

## 16.5. Amenazas que deben formar parte del análisis de seguridad

- Prompt injection en README, issues, documentación, páginas y comentarios.
- Abuso de herramientas.
- Exceso de privilegios.
- Exfiltración de código o secretos.
- Ejecución de scripts o dependencias maliciosas.
- Escape del sandbox.
- Manipulación de pruebas o evidencias.
- Confusión entre proyectos y contextos.
- Repetición de operaciones externas.
- Worker antiguo que actúa después de perder autorización.
- Compromiso de la cadena de suministro.

Esta lista es una base inicial, no un análisis de amenazas exhaustivo. Deberá ampliarse con STRIDE u otra metodología formal durante el diseño técnico.

---

# 17. Arquitectura lógica de referencia

La arquitectura conceptual se organiza en módulos. La separación lógica no implica que cada módulo sea un microservicio.

## 17.1. Experience Layer

- Desktop Application.
- CLI.
- Public API.

## 17.2. Control Plane

- Identity & Access.
- Workspace Manager.
- Project Manager.
- Repository Manager.
- Task Manager.
- Contract Manager.
- Project Intelligence.
- Context Builder.
- Policy Engine.
- Authorization Manager.
- Agent / Model Orchestrator.
- Workflow Runtime.
- Execution Scheduler.
- Evidence Coordinator.

## 17.3. AI Runtime

- Provider Adapters.
- Local Model Adapter.
- BYOK Adapters.
- Managed Model Adapter.
- Planner / Executor / Reviewer roles.
- Model Routing.
- Context and token budgeting.

## 17.4. Execution Plane

- Local Runner.
- Cloud Runner.
- Sandbox Manager.
- Workspace and Snapshot Manager.
- Tool Broker.
- Resource Manager.
- Checkpoint Manager.
- Artifact Collector.

## 17.5. Verification Plane

- Verification Orchestrator.
- Static Analysis.
- Test Runner.
- Security Scanner.
- Functional / Integration Tests.
- Domain Verification Profiles.
- Independent Review.

## 17.6. Data & Evidence Plane

- Transactional State Store.
- Execution Journal.
- Dispatch / Outbox.
- Artifact Store.
- Evidence Store.
- Audit and Observability.

## 17.7. Regla arquitectónica

El Control Plane coordina. El Execution Plane ejecuta. El Policy Engine autoriza. El Verification Engine comprueba. Evidence & Audit conserva la trazabilidad.

El agente no debe poder saltarse esas fronteras invocando directamente el host o una herramienta no intermediada.

---

# 18. Requisitos fundacionales

Los requisitos siguientes consolidan la primera matriz funcional y no funcional. La prioridad es inicial y puede ajustarse al descomponer el MVP.

## 18.1. Requisitos funcionales

| ID | Requisito | Prioridad inicial |
|---|---|---|
| FR-01 | Conectar repositorios Git existentes | P0 |
| FR-02 | Analizar estructura y tecnologías del proyecto | P0 |
| FR-03 | Construir contexto técnico del repositorio/proyecto | P0 |
| FR-04 | Crear tareas estructuradas desde solicitudes | P0 |
| FR-05 | Generar planes revisables | P0 |
| FR-06 | Definir contratos y criterios de aceptación | P0 |
| FR-07 | Aplicar permisos antes de operaciones | P0 |
| FR-08 | Ejecutar en entornos aislados | P0 |
| FR-09 | Mostrar y conservar cambios | P0 |
| FR-10 | Ejecutar verificadores | P0 |
| FR-11 | Generar evidencias | P0 |
| FR-12 | Aprobar, rechazar o descartar cambios | P0 |
| FR-13 | Recuperar trabajos interrumpidos | P1 |
| FR-14 | Incorporar proveedores de modelos | P1 |
| FR-15 | Incorporar agentes especializados | P1 |
| FR-16 | Gestionar varios proyectos | P1 |
| FR-17 | Incorporar dominios de ingeniería | P1 |
| FR-18 | Integrar CI/CD y herramientas externas | P2 |

La recuperación durable tiene una importancia arquitectónica fundacional aunque su implementación completa pueda desplegarse incrementalmente.

## 18.2. Requisitos no funcionales

| ID | Propiedad | Requisito |
|---|---|---|
| NFR-01 | Seguridad | Mínimo privilegio y aislamiento por ejecución |
| NFR-02 | Independencia | Ningún proveedor de IA obligatorio |
| NFR-03 | Portabilidad | Local y cloud |
| NFR-04 | Integridad | El estado estable queda fuera del alcance directo del agente |
| NFR-05 | Recuperación | Persistencia y recuperación controlada |
| NFR-06 | Trazabilidad | Acciones y resultados identificables |
| NFR-07 | Verificabilidad | Comprobaciones con evidencias |
| NFR-08 | Privacidad | Control de envío y conservación del código |
| NFR-09 | Extensibilidad | Nuevos dominios sin modificar el núcleo |
| NFR-10 | Interoperabilidad | Interfaces documentadas |
| NFR-11 | Economía | Coste y consumo visibles por tarea |
| NFR-12 | Usabilidad | Estado y acciones comprensibles |
| NFR-13 | Mantenibilidad | Modularidad y pruebas automatizadas |
| NFR-14 | Reproducibilidad | Versiones, configuración y entorno identificables |

---

# 19. MVP: primera demostración de valor

## 19.1. Objetivo

Demostrar una tarea completa de ingeniería sobre un repositorio existente, desde la comprensión inicial hasta una entrega verificable y revisable.

## 19.2. Flujo del MVP

1. El desarrollador conecta un proyecto existente.
2. La plataforma inspecciona el repositorio sin ejecutar scripts no autorizados.
3. Construye un perfil técnico inicial y muestra sus incertidumbres.
4. El desarrollador solicita una modificación concreta.
5. Se genera una tarea y un Task Contract.
6. El agente presenta plan, riesgos y criterios de aceptación.
7. El usuario autoriza el trabajo.
8. Se crea snapshot y workspace independiente.
9. Se provisiona un sandbox.
10. El agente modifica código mediante herramientas controladas.
11. Se recopilan diffs y artefactos.
12. El Verification Engine ejecuta las comprobaciones obligatorias.
13. Se presenta un Verification Report y un expediente de evidencias.
14. El desarrollador acepta, rechaza o solicita cambios.
15. La integración en el destino se realiza mediante operación separada y autorizada.

## 19.3. Caso de demostración recomendado

Añadir una funcionalidad a una API existente, con pruebas previas y posteriores.

La demostración debe probar:

- Descubrimiento del proyecto.
- Plan y contrato.
- Autorización.
- Sandbox y workspace aislado.
- Cambios Git.
- Pruebas y verificación independiente.
- Evidencias.
- Aprobación o descarte.
- Cancelación o interrupción controlada.
- Recuperación de una ejecución interrumpida.

Primero en local. Posteriormente se repetirá un flujo equivalente en cloud.

## 19.4. Fuera del primer MVP

- Multiagente complejo obligatorio.
- Soporte completo para todos los lenguajes y sistemas operativos.
- Migraciones destructivas autónomas.
- Despliegue automático a producción.
- Marketplace de extensiones.
- Panel empresarial completo.
- Infraestructura cloud de gran escala.

---

# 20. Decisiones técnicas actuales y su estado

Esta sección debe evitar que una sesión futura confunda una dirección adoptada con una tecnología definitivamente certificada.

| Área | Dirección actual | Estado |
|---|---|---|
| Identidad | PACTORA: infraestructura de ingeniería autónoma y verificable | APROBADO |
| Nombre del producto | PACTORA | APROBADO POR EL USUARIO |
| Usuario inicial | Desarrolladores individuales | APROBADO |
| Despliegue | Local y cloud | APROBADO |
| Prioridad inicial | Proyectos existentes | APROBADO |
| Interfaz | Desktop-first + CLI completa + API pública | APROBADO |
| Autonomía | Agente supervisado, autonomía ampliable | APROBADO |
| Modelos | Locales + BYOK + gestionados | APROBADO |
| Privacidad | Local-first, Cloud-optional | APROBADO |
| Proyecto | Uno o varios repositorios | APROBADO |
| Conocimiento | Persistente, versionado y con procedencia | APROBADO |
| Actualización de conocimiento | Automática para hechos derivados; supervisada para decisiones | APROBADO |
| Permisos | Basados en riesgos, R0–R4 | APROBADO |
| Verificación | Independiente y basada en evidencias | APROBADO |
| Ejecución | Sandbox propio por ejecución | APROBADO |
| Integración Git | Separada y autorizada | APROBADO |
| Runner local | OCI rootless reforzado sobre Linux | ADOPTADO POR DELEGACIÓN; validar |
| Runner cloud | gVisor | ADOPTADO POR DELEGACIÓN; validar |
| Evolución de aislamiento | Firecracker/microVM | DIRECCIÓN FUTURA |
| Persistencia local | SQLite | ADOPTADO POR DELEGACIÓN; validar configuración |
| Persistencia cloud | PostgreSQL | ADOPTADO POR DELEGACIÓN |
| Journal | Append-only por ejecución | ADOPTADO POR DELEGACIÓN |
| Estado | Modelo relacional transaccional | ADOPTADO POR DELEGACIÓN |
| Dispatch | Transactional Outbox y dispatcher | ADOPTADO POR DELEGACIÓN |
| Broker externo | No en MVP por defecto | ADOPTADO POR DELEGACIÓN |
| Durable workflows | Runtime propio inicial, intercambiable | ADOPTADO POR DELEGACIÓN |
| Temporal | Evaluar más adelante | NO ES DEPENDENCIA DEL MVP |
| Checkpoints | Selectivos y recuperables | ADOPTADO POR DELEGACIÓN |
| Idempotencia | Idempotency keys, leases, fencing tokens | ADOPTADO POR DELEGACIÓN |
| Artefactos | Local content-addressed / cloud object storage | DIRECCIÓN ADOPTADA |

---

# 21. Decisiones pendientes

No se debe asumir que los siguientes temas están resueltos.

## 21.1. Identidad y producto

- Comprobación de disponibilidad y posibles conflictos de la marca PACTORA en las jurisdicciones y clases pertinentes.
- Disponibilidad de dominios y nombres de usuario relevantes.
- Registro de marca y estrategia de protección.
- Posicionamiento comercial y sistema de identidad visual.
- Modelo de distribución y licencias.
- Modelo de precios y facturación de modelos gestionados.

## 21.2. Sistemas operativos

- Sistemas soportados por la aplicación de escritorio inicial.
- Soporte local para Linux, macOS y Windows.
- Estrategia de runner local por sistema operativo.
- Compatibilidad del runner rootless en cada distribución.
- Alternativas para hosts sin KVM o sin compatibilidad gVisor.

La primera dirección de runner local supone un host Linux compatible. No se ha aprobado todavía soporte local equivalente en todos los sistemas operativos.

## 21.3. Stack de desarrollo

Todavía no están elegidos:

- Lenguaje principal del backend.
- Framework del Control Plane.
- Framework de escritorio.
- Framework de API.
- Lenguaje y distribución de la CLI.
- Formato y tecnología de contratos.
- ORM o estrategia de acceso a datos.
- Migraciones de esquema.
- Mecanismo de autenticación.
- Gestión de secretos.
- Sistema de observabilidad.

No elegir estas tecnologías hasta comparar requisitos de portabilidad local/cloud, seguridad, ecosistema, rendimiento y mantenibilidad.

## 21.4. Modelos y agentes

- Interfaz común de proveedores.
- Adaptadores iniciales y modelos a soportar.
- Protocolo de herramientas.
- Decisión sobre uso de MCP y límites de confianza.
- Presupuestos y límites de tokens/costes.
- Context Builder y estrategia de recuperación de conocimiento.
- Evaluación de modelos y agentes.
- Criterios para introducir multiagente.

## 21.5. Contratos y políticas

- Esquema definitivo del Task Contract.
- Esquema de autorización.
- Reglas ejecutables de clasificación R0–R4.
- Política de aprobación y caducidad.
- Modelo de identidad y permisos.
- Gestión de excepciones críticas.

## 21.6. Verificación

- Esquema de perfiles de verificación.
- Herramientas iniciales por lenguaje.
- Política de pruebas de referencia.
- Modelo de independencia por nivel de riesgo.
- Formato de Evidence Bundle.
- Firmas y atestaciones.
- Criterios cuantitativos de aceptación del MVP.

## 21.7. Ejecución y persistencia

- Imágenes OCI iniciales.
- Configuración concreta de rootless.
- Versión y configuración de gVisor.
- Política de filesystem y red.
- Storage de artefactos cloud.
- Diseño de esquemas SQLite/PostgreSQL.
- Protocolo de worker y leases.
- Algoritmo de recuperación y reconciliación.
- Umbrales de recursos y costes.
- Evaluación futura de Temporal.

## 21.8. Escala y distribución

- Concurrencia inicial.
- Gestión de colas y backpressure.
- Alta disponibilidad cloud.
- Multiusuario y equipos.
- Distribución y actualizaciones de runners.
- Instalación y actualización local.

---

# 22. Plan de trabajo recomendado

Este plan ordena el trabajo futuro sin imponer todavía plazos.

## Etapa 0 — Cerrar la definición del producto

- Nombrar el producto.
- Formalizar visión, usuarios y alcance del MVP.
- Definir sistemas operativos iniciales.
- Establecer los criterios de éxito.

## Etapa 1 — Especificación arquitectónica

- Elaborar arquitectura C4: contexto, contenedores, componentes y despliegue.
- Definir módulos y límites.
- Definir interfaces y contratos entre módulos.
- Definir modelos de dominio y estados.
- Formalizar políticas R0–R4.
- Formalizar el Task Contract.
- Formalizar Evidence Bundle.
- Elaborar análisis de amenazas.
- Registrar ADRs.

## Etapa 2 — Prototipos técnicos de riesgo

Antes de construir toda la plataforma, realizar pruebas de concepto para:

- Runner OCI rootless local.
- Compatibilidad de gVisor en cloud.
- Comunicación Control Plane–Worker.
- Snapshot de repositorio con cambios locales.
- Persistencia durable y recuperación.
- Ejecución de herramientas mediante broker.
- Verificación independiente.

## Etapa 3 — Núcleo mínimo

- Gestión de workspace y proyectos.
- Conexión Git.
- Project Intelligence inicial.
- Task Manager y contratos.
- Policy Engine.
- Runner local aislado.
- Tool Broker.
- State Store y Journal.
- CLI básica pero funcional.

## Etapa 4 — Primera tarea end-to-end

- Análisis del proyecto.
- Planificación.
- Autorización.
- Ejecución aislada.
- Diff.
- Pruebas.
- Evidencias.
- Revisión humana.
- Integración autorizada.

## Etapa 5 — Experiencia Desktop y API

- Aplicación de escritorio.
- API pública versionada.
- Paridad de operaciones esenciales con CLI.
- Panel de tareas, ejecuciones, permisos y evidencias.

## Etapa 6 — Durabilidad y cloud

- Recuperación avanzada.
- Workers cloud.
- gVisor.
- Artifact Store cloud.
- Modo híbrido.

## Etapa 7 — Extensibilidad

- Más perfiles de lenguajes.
- Perfiles de verificación por dominio.
- Modelos y proveedores adicionales.
- Integraciones.
- Agentes especializados cuando aporten valor.

---

# 23. Criterios para aceptar la primera versión funcional

El MVP no se considerará válido solo porque pueda generar código.

Como mínimo deberá demostrar:

1. Conectar un repositorio existente sin modificarlo.
2. Inspeccionar su estructura de forma segura.
3. Identificar tecnologías, pruebas y puntos de entrada.
4. Construir Project Knowledge con procedencia e incertidumbres.
5. Crear un Task Contract revisable.
6. Presentar un plan y los riesgos.
7. Aplicar autorización antes de operar.
8. Crear un snapshot identificable.
9. Ejecutar en un sandbox independiente.
10. Impedir acceso directo al repositorio original.
11. Registrar operaciones y cambios.
12. Recuperar una interrupción controlada sin duplicar operaciones peligrosamente.
13. Ejecutar verificaciones independientes.
14. Generar evidencias ligadas al resultado exacto.
15. Mostrar fallos, advertencias e incertidumbres.
16. Permitir aceptar o descartar cambios.
17. Integrar solo mediante operación autorizada.
18. Ejecutar un flujo esencial tanto desde CLI como desde Desktop/API cuando estén disponibles.

---

# 24. Glosario fundacional

| Término | Definición en este proyecto |
|---|---|
| Agent | Proceso lógico que utiliza modelo, contexto y herramientas para perseguir una tarea |
| Artifact | Archivo o resultado generado durante una ejecución |
| BYOK | Uso de credenciales de proveedor aportadas por el usuario |
| Checkpoint | Estado persistente desde el que se puede evaluar una recuperación |
| Control Plane | Capa que coordina tareas, políticas, autorizaciones y estado |
| Execution Plane | Infraestructura donde se ejecuta el trabajo |
| Execution | Intento concreto de realizar una Task |
| Evidence | Registro verificable de una comprobación o acontecimiento |
| Project | Unidad lógica de software, potencialmente multirrepositorio |
| Project Intelligence | Conocimiento técnico persistente y versionado del proyecto |
| Project Snapshot | Conjunto exacto de revisiones y estados de repositorios usados por una ejecución |
| Policy Engine | Componente que decide si una operación está permitida |
| Tool Broker | Intermediario que aplica políticas antes de ejecutar herramientas |
| Sandbox | Entorno aislado de ejecución |
| Task | Unidad de trabajo de ingeniería solicitada por el usuario |
| Task Contract | Contrato estructurado de objetivo, alcance, permisos y criterios de aceptación |
| Verification Engine | Sistema independiente que comprueba resultados |
| Worker / Runner | Componente que ejecuta operaciones dentro de un entorno controlado |
| Workflow Runtime | Motor que gestiona el ciclo de vida y la recuperación de ejecuciones |

---

# 25. Instrucciones de continuidad para la siguiente sesión

La siguiente sesión debe tratar este documento como la referencia fundacional del proyecto.

## 25.1. No volver a abrir decisiones ya aprobadas sin motivo

No volver a debatir desde cero:

- Identidad B: infraestructura de ingeniería de software autónoma y verificable.
- Usuario inicial: desarrolladores individuales.
- Despliegue local y cloud.
- Prioridad: trabajar sobre proyectos existentes.
- Desktop-first con CLI completa y API pública.
- Agente supervisado.
- Modelos locales, BYOK y gestionados.
- Local-first, Cloud-optional.
- Proyecto con uno o varios repositorios.
- Project Intelligence persistente y supervisado.
- Permisos por riesgo R0–R4.
- Verificación independiente.
- Sandbox obligatorio por ejecución.
- Persistencia durable y recuperación controlada.

Se pueden refinar o revisar si aparece una razón técnica importante, pero cualquier cambio debe hacerse explícito y registrarse.

## 25.2. Próximo trabajo recomendado

El siguiente paso debe ser convertir la constitución en una **especificación de arquitectura técnica**, sin empezar todavía a programar el producto completo.

Orden recomendado:

1. Resolver los sistemas operativos soportados por el MVP.
2. Definir los requisitos cuantificables de ejecución local y cloud.
3. Comparar y elegir lenguaje y stack del backend.
4. Elegir framework de escritorio y tecnología de CLI.
5. Definir API y contratos versionados.
6. Elaborar diagramas C4.
7. Formalizar el Task Contract, Policy Model y Evidence Bundle.
8. Diseñar los esquemas de datos y migraciones.
9. Crear ADRs para decisiones tecnológicas.
10. Diseñar el primer prototipo end-to-end.

## 25.3. Método de trabajo para decisiones futuras

- Presentar una recomendación principal, no una lista interminable de alternativas.
- Explicar ventajas, costes, límites y consecuencias.
- Diferenciar hechos, inferencias y preferencias arquitectónicas.
- No elegir tecnología por moda.
- No añadir microservicios, colas o agentes especializados sin una necesidad demostrada.
- Priorizar seguridad, integridad, verificabilidad y portabilidad.
- Registrar las decisiones en un ADR con estado: propuesto, aprobado, rechazado o sustituido.
- Mantener esta Constitución actualizada cuando cambie el ADN del producto.

## 25.4. Pregunta de arranque sugerida para la siguiente sesión

> Continuemos PACTORA usando `PACTORA_CONSTITUCION_ARQUITECTONICA_V1_1.md` como fuente de verdad. No es una evolución de Legible: es un producto independiente. Primero revisa el estado de las decisiones, identifica los puntos pendientes y comienza la especificación técnica. No escribas código todavía. Empecemos por definir los sistemas operativos objetivo y los requisitos de ejecución local/cloud; después compararemos el stack tecnológico y registraremos cada decisión mediante ADRs.

---

## Historial de versiones

| Versión | Cambio | Estado |
|---|---|---|
| 1.1 | Se adopta **PACTORA** como nombre del producto y del proyecto; se actualizan portada, identidad, registro de decisiones y guía de continuidad. | Actualizado |
| 1.0 | Constitución fundacional inicial y documento de continuidad. | Anterior |

---

# 26. Declaración final

La plataforma no debe pedir confianza ciega en la inteligencia artificial.

Debe proporcionar un entorno en el que los agentes puedan realizar trabajo útil, pero con autoridad limitada, acciones controladas, estado recuperable y resultados verificables.

La inteligencia genera propuestas y soluciones. La arquitectura limita lo que puede hacer. El motor de políticas gobierna sus operaciones. El entorno de ejecución protege el sistema. La verificación comprueba el resultado. Las evidencias permiten inspeccionarlo. El desarrollador conserva la autoridad final.

**Ese es el ADN del nuevo proyecto.**

---

**Fin del documento — PACTORA, Constitución arquitectónica V1.1**
