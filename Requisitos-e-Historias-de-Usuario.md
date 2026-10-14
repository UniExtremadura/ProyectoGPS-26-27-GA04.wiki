# Requisitos e historias de usuario

## Introducción

Esta página recoge el catálogo de requisitos de Centinela, sus prioridades, estimaciones y dependencias. La especificación detallada de cada épica y de sus historias de usuario se mantiene en los documentos del repositorio, que constituyen la referencia para la implementación y las pruebas.

El catálogo contiene 18 historias de usuario, agrupadas en cuatro épicas. Las historias se identifican mediante códigos estables (`US-XXX`) para conservar su trazabilidad en la Wiki, el repositorio, Excel, ProjectLibre y Jira.

## Actores del sistema

### Personal técnico

Puede consultar el inventario, crear solicitudes, consultar sus propios estados y cancelar solicitudes que continúen pendientes.

### Personal de almacén

Puede consultar las solicitudes pendientes, aceptarlas o rechazarlas, registrar las entregas, dar de alta piezas ficticias y ajustar existencias.

## Épicas

| Identificador | Épica | Objetivo relacionado |
| --- | --- | --- |
| EP-001 | Consulta de inventario | G-02 |
| EP-002 | Solicitud de repuestos | G-01 |
| EP-003 | Gestión de solicitudes en almacén | G-02 |
| EP-004 | Seguimiento y trazabilidad de solicitudes | G-01, G-02 |

### EP-001. Consulta de inventario

Permite localizar piezas del catálogo y consultar su disponibilidad, código y ubicación.

### EP-002. Solicitud de repuestos

Permite al personal técnico crear solicitudes de piezas, asociarlas a tareas de mantenimiento y obtener una referencia única.

### EP-003. Gestión de solicitudes en almacén

Agrupa las funciones necesarias para consultar, aceptar, rechazar y entregar solicitudes, además de las operaciones de inventario contempladas en el catálogo.

### EP-004. Seguimiento y trazabilidad

Permite consultar el estado de las solicitudes y, si se implementa la funcionalidad correspondiente, revisar los movimientos registrados de una pieza.

## Catálogo de requisitos

La siguiente tabla recoge las 18 historias de usuario, su prioridad, estimación consensuada y dependencias principales.

| ID | Épica | Historia de usuario | Prioridad | Estimación (h-p) | Dependencias |
| --- | --- | --- | --- | ---: | --- |
| US-001 | EP-001 | Buscar piezas por nombre o código y consultar su disponibilidad. | Must have | 4,5 | — |
| US-002 | EP-002 | Solicitar una pieza indicando la tarea de mantenimiento asociada. | Must have | 7,5 | US-001 |
| US-003 | EP-004 | Consultar el estado de las propias solicitudes. | Must have | 4,5 | US-002 |
| US-004 | EP-003 | Consultar el listado de solicitudes pendientes del almacén. | Must have | 4,5 | US-002 |
| US-005 | EP-003 | Aceptar o rechazar una solicitud pendiente. | Must have | 3,0 | US-004 |
| US-006 | EP-003 | Marcar una solicitud como entregada y descontar el stock correspondiente. | Must have | 4,5 | US-005 |
| US-007 | EP-003 | Dar de alta una pieza ficticia en el inventario. | Should have | 7,5 | — |
| US-008 | EP-003 | Ajustar manualmente las existencias de una pieza. | Should have | 4,5 | US-007 |
| US-009 | EP-002 | Cancelar una solicitud propia antes de que sea procesada. | Should have | 4,5 | US-002 |
| US-010 | EP-003 | Añadir un motivo obligatorio al rechazar una solicitud. | Should have | 3,0 | US-005 |
| US-011 | EP-001 | Filtrar el catálogo por categoría. | Could have | 3,0 | US-001 |
| US-012 | EP-001 | Ordenar las piezas por cantidad de stock disponible. | Could have | 3,0 | US-001 |
| US-013 | EP-004 | Consultar el histórico de movimientos de una pieza. | Could have | 6,0 | US-006, US-008 |
| US-014 | EP-002 | Duplicar una solicitud anterior para precargar un nuevo formulario. | Could have | 4,5 | US-003 |
| US-015 | EP-003 | Filtrar solicitudes por fecha de creación. | Could have | 3,0 | US-004 |
| US-016 | EP-004 | Recibir notificaciones visuales cuando cambie el estado de una solicitud. | Won't have | 7,5 | US-005 |
| US-017 | EP-001 | Marcar automáticamente las piezas con stock bajo. | Won't have | 7,5 | US-006, US-008 |
| US-018 | EP-004 | Exportar a PDF un justificante de entrega. | Won't have | 6,0 | US-006 |

**Esfuerzo total estimado del catálogo: 88,5 horas-persona.**

Las estimaciones representan esfuerzo de trabajo, no duración de calendario. La planificación definitiva deberá tener en cuenta las dependencias y la capacidad efectiva del equipo.

## Priorización MoSCoW

### Must have — Imprescindibles

Historias: US-001, US-002, US-003, US-004, US-005 y US-006.

Estas historias forman el núcleo funcional del sistema: permiten consultar una pieza, crear una solicitud, hacer seguimiento, tramitarla desde almacén y registrar la entrega.

Son imprescindibles porque, sin ellas, no se puede completar el flujo principal de Centinela.

### Should have — Importantes

Historias: US-007, US-008, US-009 y US-010.

Aportan capacidades importantes de administración del inventario y gestión de solicitudes. Su prioridad se justifica por su utilidad para mantener la información correcta y permitir corregir operaciones, aunque el flujo esencial pueda demostrarse sin todas ellas.

### Could have — Deseables

Historias: US-011, US-012, US-013, US-014 y US-015.

Mejoran la navegación, la consulta histórica y la eficiencia de uso, pero dependen de que exista capacidad suficiente después de atender las funcionalidades de mayor prioridad.

### Won't have — Excluidas de la primera versión

Historias: US-016, US-017 y US-018.

Se posponen las notificaciones automáticas, el indicador automático de stock bajo y la generación de justificantes PDF para proteger la capacidad disponible y mantener el foco en el flujo principal.

## Dependencias entre historias

Las dependencias determinan el orden lógico de implementación. Las principales son:

- **US-001 → US-002:** primero debe existir la consulta del catálogo para poder seleccionar una pieza.
- **US-002 → US-003:** el seguimiento necesita solicitudes creadas.
- **US-002 → US-004 → US-005:** el almacén necesita solicitudes antes de poder listarlas y procesarlas.
- **US-005 → US-006:** solo una solicitud aceptada puede marcarse como entregada.
- **US-005 → US-010:** el motivo se introduce durante el rechazo.
- **US-002 → US-009:** solo se pueden cancelar solicitudes existentes.
- **US-007 → US-008:** para ajustar una pieza mediante este flujo, debe existir previamente en el catálogo.
- **US-006 y US-008 → US-013:** el histórico necesita movimientos que registrar.
- **US-003 → US-014:** la duplicación se inicia desde una solicitud anterior.
- **US-004 → US-015:** el filtro por fecha amplía el listado del almacén.
- **US-006 y US-008 → US-017:** la evaluación automática de stock bajo depende de cambios en las existencias.
- **US-006 → US-018:** el justificante requiere una solicitud entregada.

Las dependencias funcionales y técnicas deben mantenerse también en la planificación y en las tareas de Jira.

## Estimación del esfuerzo

El equipo ha utilizado una estimación consensuada basada en Planning Poker. La referencia acordada es:

**1 punto de historia (SP) ≈ 1,5 horas-persona de trabajo efectivo.**

La calibración utiliza US-001 como referencia: 3 SP equivalen aproximadamente a 4,5 horas-persona.

| Estimación | Equivalencia | Historias |
| --- | --- | --- |
| 2 SP | 3,0 h-p | US-005, US-010, US-011, US-012, US-015 |
| 3 SP | 4,5 h-p | US-001, US-003, US-004, US-006, US-008, US-009, US-014 |
| 4 SP | 6,0 h-p | US-013, US-018 |
| 5 SP | 7,5 h-p | US-002, US-007, US-016, US-017 |

Las historias deben estimarse individualmente antes de acordar la estimación definitiva. Las diferencias importantes deben discutirse teniendo en cuenta la complejidad, la incertidumbre, las dependencias y los criterios de aceptación.

## Muestra detallada de requisitos

Las seis historias Must have constituyen la muestra detallada o muestra VIP del proyecto:

- US-001 — Buscar piezas por nombre o código.
- US-002 — Solicitar una pieza.
- US-003 — Consultar el estado de las solicitudes propias.
- US-004 — Consultar las solicitudes pendientes del almacén.
- US-005 — Aceptar o rechazar una solicitud.
- US-006 — Registrar la entrega y actualizar el stock.

Estas historias deben disponer de especificaciones completas, criterios de aceptación verificables, casos límite, restricciones y pruebas asociadas. Las historias restantes podrán utilizar inicialmente un formato reducido y ampliarse cuando se aproximen a su implementación.

Las especificaciones detalladas se almacenan en:

- `specs/EP-001-consulta-inventario/spec.md`
- `specs/EP-002-solicitud-repuestos/spec.md`
- `specs/EP-003-gestion-almacen/spec.md`
- `specs/EP-004-seguimiento-solicitudes/spec.md`

## Definition of Ready (DoR)

Una historia está preparada para entrar en un Sprint Backlog cuando:

- Tiene un identificador único y una épica asociada.
- Está vinculada a uno o varios objetivos del producto.
- Identifica al usuario y el valor esperado.
- Define criterios de aceptación observables y verificables.
- Tiene prioridad MoSCoW y estimación consensuada en horas-persona.
- Identifica dependencias, incertidumbres y requisitos no funcionales aplicables.
- Respeta las restricciones del proyecto y el alcance aprobado.
- No tiene dudas abiertas que impidan comprenderla o planificarla.

La lista completa de comprobación se mantiene en `docs/quality/definition-of-ready.md`.

## Definition of Done (DoD)

Una historia está terminada cuando:

- La funcionalidad está implementada conforme a la especificación aprobada.
- Se cumplen y verifican todos sus criterios de aceptación.
- Se han ejecutado las pruebas pertinentes, incluidas las condiciones de error relevantes.
- El cambio está integrado y no introduce regresiones críticas conocidas.
- Se han comprobado los requisitos no funcionales aplicables.
- La documentación y la trazabilidad están actualizadas.
- El trabajo ha recibido la revisión de código acordada por el equipo.
- No queda ningún defecto bloqueante abierto.

La lista completa de comprobación se mantiene en `docs/quality/definition-of-done.md`.

## Trazabilidad y revisión de requisitos

Los identificadores de épicas e historias se mantendrán estables en las especificaciones, Excel, ProjectLibre y Jira.

Durante la revisión de los requisitos se utilizarán los agentes configurados en `.github/agents` para proponer mejoras en la descripción, los criterios de aceptación, la granularidad, las prioridades, las dependencias y las estimaciones.

Las propuestas se registrarán en la página «Revisión de IA y Trazabilidad Mínima», indicando si se aceptan o rechazan y la justificación de la decisión. Las sugerencias de los agentes no sustituyen la decisión del equipo ni la aprobación del Product Owner.

## Planificación, Coste y Viabilidad (Release 1)

### 1. Primera aproximación a la planificación
La planificación inicial se ha estructurado en 6 iteraciones (sprints) de una semana de duración. La asignación de las historias de usuario se ha realizado priorizando el núcleo crítico del sistema (Must have y Should have) en los primeros sprints, asegurando que ninguna iteración supere la capacidad efectiva del equipo. 

El desglose detallado por historia, persona e iteración se encuentra en el archivo Excel adjunto (Hojas "Coste" y "Carga y Capacidad").

### 2. Cálculo de coste
El presupuesto de la Release 1 se ha calculado multiplicando el esfuerzo planificado por la tarifa media ponderada del equipo.

*   **Tarifa media ponderada:** 33,03 €/h-p
*   **Esfuerzo planificado:** 64,5 h-p
*   **Coste total estimado:** 2.130,58 €

### 3. Revisión de viabilidad
El proyecto se considera **VIABLE**. El análisis demuestra que puede ejecutarse sin sobreasignación de recursos en ningún sprint:

*   **Capacidad efectiva por sprint:** 15,5 h-p
*   **Capacidad total del proyecto (6 sprints):** 93 h-p
*   **Margen disponible para imprevistos:** 28,5 h-p (31% de la capacidad total)

Este margen garantiza tiempo suficiente para absorber posibles retrasos o la inclusión futura de historias complementarias.

![Viabilidad](https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04/blob/main/images/viabilidad.png)