# Decisiones pendientes

Cuestiones abiertas según la [Constitución V1.1](constitucion/PACTORA_CONSTITUCION_ARQUITECTONICA_V1_1.md) (§21). **Ninguna debe darse por resuelta.** Cada una se cierra mediante un [ADR](adr/README.md); al cerrarla, marca la casilla y enlaza el ADR.

## Prioridad inmediata (orden recomendado, §25.2)

- [ ] Sistemas operativos soportados por el MVP.
- [ ] Requisitos cuantificables de ejecución local y cloud.
- [ ] Lenguaje y stack del backend.
- [ ] Framework de escritorio y tecnología de la CLI.
- [ ] Estilo de API, contratos versionados, autenticación y límites.
- [ ] Diagramas C4 (contexto, contenedores, componentes, despliegue).
- [ ] Esquemas formales de Task Contract, Policy Model y Evidence Bundle.
- [ ] Esquemas de datos y migraciones.
- [ ] Diseño del primer prototipo end-to-end.

## Identidad y producto (§21.1)

- [ ] Disponibilidad y conflictos de la marca PACTORA en jurisdicciones y clases pertinentes.
- [ ] Disponibilidad de dominios y nombres de usuario.
- [ ] Registro de marca y estrategia de protección.
- [ ] Posicionamiento comercial e identidad visual.
- [ ] Modelo de distribución y **licencia**.
- [ ] Modelo de precios y facturación de modelos gestionados.

## Sistemas operativos (§21.2)

- [ ] Sistemas soportados por la aplicación de escritorio inicial.
- [ ] Soporte local para Linux, macOS y Windows.
- [ ] Estrategia de runner local por sistema operativo.
- [ ] Compatibilidad del runner rootless en cada distribución.
- [ ] Alternativas para hosts sin KVM o sin compatibilidad gVisor.

> La dirección actual del runner local supone un host Linux compatible. No hay todavía soporte local equivalente aprobado para macOS ni Windows.

## Stack de desarrollo (§21.3)

- [ ] Lenguaje principal del backend.
- [ ] Framework del Control Plane.
- [ ] Framework de escritorio.
- [ ] Framework de API.
- [ ] Lenguaje y distribución de la CLI.
- [ ] Formato y tecnología de contratos.
- [ ] ORM o estrategia de acceso a datos.
- [ ] Migraciones de esquema.
- [ ] Mecanismo de autenticación.
- [ ] Gestión de secretos.
- [ ] Sistema de observabilidad.

No elegir estas tecnologías hasta comparar portabilidad local/cloud, seguridad, ecosistema, rendimiento y mantenibilidad.

## Modelos y agentes (§21.4)

- [ ] Interfaz común de proveedores.
- [ ] Adaptadores iniciales y modelos a soportar.
- [ ] Protocolo de herramientas.
- [ ] Uso de MCP y límites de confianza.
- [ ] Presupuestos y límites de tokens y costes.
- [ ] Context Builder y estrategia de recuperación de conocimiento.
- [ ] Evaluación de modelos y agentes.
- [ ] Criterios para introducir multiagente.

## Contratos y políticas (§21.5)

- [ ] Esquema definitivo del Task Contract.
- [ ] Esquema de autorización.
- [ ] Reglas ejecutables de clasificación R0–R4.
- [ ] Política de aprobación y caducidad.
- [ ] Modelo de identidad y permisos.
- [ ] Gestión de excepciones críticas.

## Verificación (§21.6)

- [ ] Esquema de perfiles de verificación.
- [ ] Herramientas iniciales por lenguaje.
- [ ] Política de pruebas de referencia.
- [ ] Modelo de independencia por nivel de riesgo.
- [ ] Formato de Evidence Bundle.
- [ ] Firmas y atestaciones.
- [ ] Criterios cuantitativos de aceptación del MVP.

## Ejecución y persistencia (§21.7)

- [ ] Imágenes OCI iniciales.
- [ ] Configuración concreta de rootless.
- [ ] Versión y configuración de gVisor.
- [ ] Política de filesystem y red.
- [ ] Storage de artefactos cloud.
- [ ] Esquemas SQLite/PostgreSQL.
- [ ] Protocolo de worker y leases.
- [ ] Algoritmo de recuperación y reconciliación.
- [ ] Umbrales de recursos y costes.
- [ ] Evaluación futura de Temporal.

## Escala y distribución (§21.8)

- [ ] Concurrencia inicial.
- [ ] Gestión de colas y backpressure.
- [ ] Alta disponibilidad cloud.
- [ ] Multiusuario y equipos.
- [ ] Distribución y actualizaciones de runners.
- [ ] Instalación y actualización local.

## Seguridad

- [ ] Análisis de amenazas formal (STRIDE u otra metodología) a partir de la lista base de §16.5.

## Inconsistencias detectadas en la Constitución V1.1

Puntos menores a corregir en la próxima revisión del documento (V1.2):

- [ ] §4.1 usa `platform` como nombre del ejecutable en los ejemplos de CLI; con el nombre adoptado debería ser `pactora` (o decidirse explícitamente).
- [ ] §22, Etapa 0, sigue listando «Nombrar el producto», ya resuelto en V1.1.
- [ ] §25.1 menciona «Identidad B» sin definirla en el documento; conviene sustituirlo por la definición explícita (§2.1).
