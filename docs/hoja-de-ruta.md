# Hoja de ruta

Plan de trabajo recomendado en la [Constitución V1.1](constitucion/PACTORA_CONSTITUCION_ARQUITECTONICA_V1_1.md) (§22). No impone plazos.

**Etapa actual:** cierre de la Etapa 0 e inicio de la Etapa 1. No se escribe código del producto hasta completar la especificación técnica.

## Etapa 0 — Cerrar la definición del producto

- [x] Nombrar el producto (PACTORA, V1.1).
- [ ] Formalizar visión, usuarios y alcance del MVP.
- [ ] Definir sistemas operativos iniciales.
- [ ] Establecer los criterios de éxito.

## Etapa 1 — Especificación arquitectónica

- [ ] Arquitectura C4: contexto, contenedores, componentes y despliegue.
- [ ] Módulos y límites.
- [ ] Interfaces y contratos entre módulos.
- [ ] Modelos de dominio y estados.
- [ ] Políticas R0–R4 formalizadas.
- [ ] Task Contract formalizado.
- [ ] Evidence Bundle formalizado.
- [ ] Análisis de amenazas.
- [ ] ADRs de las decisiones tecnológicas.

## Etapa 2 — Prototipos técnicos de riesgo

- [ ] Runner OCI rootless local.
- [ ] Compatibilidad de gVisor en cloud.
- [ ] Comunicación Control Plane–Worker.
- [ ] Snapshot de repositorio con cambios locales.
- [ ] Persistencia durable y recuperación.
- [ ] Ejecución de herramientas mediante broker.
- [ ] Verificación independiente.

## Etapa 3 — Núcleo mínimo

- [ ] Gestión de workspace y proyectos.
- [ ] Conexión Git.
- [ ] Project Intelligence inicial.
- [ ] Task Manager y contratos.
- [ ] Policy Engine.
- [ ] Runner local aislado.
- [ ] Tool Broker.
- [ ] State Store y Journal.
- [ ] CLI básica pero funcional.

## Etapa 4 — Primera tarea end-to-end

Análisis → planificación → autorización → ejecución aislada → diff → pruebas → evidencias → revisión humana → integración autorizada.

**Caso de demostración recomendado:** añadir una funcionalidad a una API existente, con pruebas previas y posteriores, incluyendo cancelación controlada y recuperación de una ejecución interrumpida. Primero en local; después un flujo equivalente en cloud.

## Etapa 5 — Experiencia Desktop y API

- [ ] Aplicación de escritorio.
- [ ] API pública versionada.
- [ ] Paridad de operaciones esenciales con la CLI.
- [ ] Panel de tareas, ejecuciones, permisos y evidencias.

## Etapa 6 — Durabilidad y cloud

- [ ] Recuperación avanzada.
- [ ] Workers cloud.
- [ ] gVisor.
- [ ] Artifact Store cloud.
- [ ] Modo híbrido.

## Etapa 7 — Extensibilidad

- [ ] Más perfiles de lenguajes.
- [ ] Perfiles de verificación por dominio.
- [ ] Modelos y proveedores adicionales.
- [ ] Integraciones.
- [ ] Agentes especializados cuando aporten valor.

## Criterios de aceptación de la primera versión funcional (§23)

El MVP no es válido solo porque genere código. Debe demostrar:

1. Conectar un repositorio existente sin modificarlo.
2. Inspeccionar su estructura de forma segura.
3. Identificar tecnologías, pruebas y puntos de entrada.
4. Construir Project Knowledge con procedencia e incertidumbres.
5. Crear un Task Contract revisable.
6. Presentar un plan y los riesgos.
7. Aplicar autorización antes de operar.
8. Crear un snapshot identificable.
9. Ejecutar en un sandbox independiente.
10. Impedir el acceso directo al repositorio original.
11. Registrar operaciones y cambios.
12. Recuperar una interrupción controlada sin duplicar operaciones peligrosamente.
13. Ejecutar verificaciones independientes.
14. Generar evidencias ligadas al resultado exacto.
15. Mostrar fallos, advertencias e incertidumbres.
16. Permitir aceptar o descartar cambios.
17. Integrar solo mediante operación autorizada.
18. Ejecutar un flujo esencial desde la CLI y desde Desktop/API cuando estén disponibles.
