# 📊 Alineación de la Planificación: Excel, ProjectLibre y Jira

Este documento detalla la correspondencia matemática y metodológica entre la estimación de capacidad/costes en **Excel**, la programación temporal en **ProjectLibre** (`Planificación_Sprints_Corregido.pod`) y el seguimiento de tareas en **Jira**.

---

## 1. Justificación Metodológica: Esfuerzo (`Trabajo`) vs. Tiempo de Calendario (`Duración`)

Siguiendo las directrices de la asignatura, el proyecto **Centinela (Release 1)** se estructura en **6 Sprints de 1 semana laboral (5 días)** cada uno, precedidos de 1 día para las tareas de inicio del proyecto (**29 días laborables en total**, del 14/10/2026 al 23/11/2026).

Dado que los miembros del equipo tienen una dedicación parcial al proyecto (definida en la pestaña *Capacidad del equipo* del Excel mediante su factor de enfoque real, sumando **15,5 h-p efectivas/semana** para desarrollo y **7,5 h-p/semana** para Ceremonias Scrum), en **ProjectLibre** se ha diferenciado estrictamente entre dos magnitudes mediante tareas de **Duración Fijada**:

1. **Columna `Trabajo` (Esfuerzo en horas-persona, `h-p`):** Representa las horas reales de esfuerzo humano invertidas e imputables al presupuesto del proyecto:
   * **Historias de Usuario (`US-001` a `US-014`):** Suman **12 h-p por Sprint** (en los Sprints 1 a 5) y **4,5 h-p en el Sprint 6**, dando un total exacto de **64,5 h-p** (que multiplicadas por la tarifa media ponderada de 33,03 €/h-p arrojan el coste exacto de **2.130,58 €** reflejado en el Excel).
   * **Ceremonias Scrum (`MGT`):** En cada Sprint suman exactamente **7,5 h-p** (`3h` en *Sprint Planning*, `2,5h` en *Sprint Review* y `2h` en *Sprint Retrospective*), coincidiendo exactamente con las **7,5 h-p semanales** reservadas para ceremonias en la tabla de *Capacidad del equipo* del Excel (`1,5 h` × 5 integrantes).
   * **Tareas de inicio de proyecto (`MGT`):** Suponen **3 h-p** iniciales previas al arranque del Sprint 1.
   * **Esfuerzo Total en ProjectLibre:** $64,5\text{ h-p (US)} + 45\text{ h-p (MGT de 6 Sprints)} + 3\text{ h-p (Inicio)} = \mathbf{112,5\text{ horas}}$.

2. **Columna `Duración` (Ventana temporal en días de calendario):** Representa los días laborables del calendario en los que transcurre la actividad para ajustarse a la dedicación diaria reducida de cada miembro (indicada por el porcentaje `[XX %]` junto a cada recurso en ProjectLibre), garantizando que los Sprints 1 a 5 duren exactamente **5 días** (de jueves a las 08:00 a miércoles a las 17:00) sin solapamientos ni sobrecargas.

> **Nota técnica sobre ProjectLibre:** Se utiliza el formato nativo `.pod` con configuración de *Duración Fijada*, evitando así la pérdida de calendarios y la alteración automática de duraciones que produce la exportación al formato `.xml`.

---

## 2. Regla de Asignación para Tareas de 1 Persona vs. 2 Personas (Trabajo Simultáneo)

Un aspecto fundamental para todo el equipo al interpretar ProjectLibre e introducir los datos en Jira es entender cómo funcionan las tareas con **2 recursos asignados**:

* **¿Trabajan juntos o uno después del otro?**  
  **Trabajan JUNTOS y simultáneamente (en paralelo) dentro de la misma franja horaria.** Por ejemplo, en una ceremonia de *Sprint Planning*, el Product Owner (Jorge) y el Scrum Master (Sergio) asisten a la misma reunión al mismo tiempo; no trabaja primero uno y luego el otro.
* **¿Qué significa el valor de la columna `Trabajo` cuando hay 2 personas?**  
  La columna `Trabajo` refleja la **suma del esfuerzo de ambos participantes (`h-p` totales de la tarea)**:
  * **En `MGT. Sprint planning` (`Trabajo = 3 horas`):** La reunión dura **1,5 horas** (`1h 30m`), a la que asisten Jorge y Sergio simultáneamente ($1,5\text{ h} + 1,5\text{ h} = 3\text{ h-p}$).
  * **En `MGT. Sprint review` (`Trabajo = 2,5 horas`):** La reunión dura **1,25 horas** (`1h 15m`), a la que asisten Jorge y Elena simultáneamente ($1,25\text{ h} + 1,25\text{ h} = 2,5\text{ h-p}$).
  * **En `MGT. Sprint retrospective` (`Trabajo = 2 horas`):** La reunión dura **1 hora** (`1h`), a la que asisten Sergio y el desarrollador/TL simultáneamente ($1\text{ h} + 1\text{ h} = 2\text{ h-p}$).
  * **En `US-002. Solicitar una pieza` (`Trabajo = 7,5 horas`):** Alfonso y Elena colaboran en paralelo durante la ventana de la tarea aportando **3,75 horas** (`3h 45m`) de esfuerzo cada uno ($3,75\text{ h} + 3,75\text{ h} = 7,5\text{ h-p}$).

### Cómo se traduce esto a Jira:
* **Tareas de 1 sola persona:** Se asigna la tarea principal al responsable y se introduce el **Trabajo Total** en el campo *Estimación original* (y en *Registrar trabajo*). No se crean subtareas.
* **Tareas de 2 personas:** La tarea principal se deja con la *Estimación original* **vacía** (con el check *Incluir subtareas* activado) y se crean **2 subtareas** (una para cada persona). En cada subtarea se introduce el **Trabajo por Persona** (la mitad del Trabajo Total), de modo que Jira sume automáticamente ambas subtareas y muestre el Trabajo Total exacto sin duplicar horas ni costes.

---

## 3. Tabla Maestra de Planificación por Sprint (ProjectLibre / Excel / Jira)

### 🚀 Fase Inicial (14 Oct 2026)
| ID | Tarea / US | Épica | Descripción | Duración | Trabajo Total | Asignados | Trabajo por Persona (Subtarea Jira) | Prioridad | Predecesora | Inicio | Fin |
| :-: | :--- | :-: | :--- | :-: | :-: | :--- | :-: | :-: | :--- | :--- | :--- |
| **2** | **MGT. Tareas de inicio de proyecto** | - | Tareas administrativas y configuración inicial | 1 day | **3h** | Sergio Jiménez (SM), Alfonso Canal (TL) | **1h 30m** c/u | Highest | - | 14/10/26, 08:00 | 14/10/26, 17:00 |

### 🏃 IT-001 — Sprint 1 (15/10/26, 08:00 – 21/10/26, 17:00 | Duración: 5 days | Trabajo: 19,5 horas)
| ID | Tarea / US | Épica | Descripción | Duración | Trabajo Total | Asignados | Trabajo por Persona (Jira) | Prioridad | Predecesora | Inicio | Fin |
| :-: | :--- | :-: | :--- | :-: | :-: | :--- | :-: | :-: | :--- | :--- | :--- |
| **4** | **MGT IT-001. Sprint planning** | - | Ceremonia de planificación del Sprint 1 | 0,5 days | **3h** | Jorge Acedo (PO), Sergio Jiménez (SM) | **1h 30m** c/u (2 subtareas) | Highest | ID 2 (**MGT. Tareas de inicio**) | 15/10/26, 08:00 | 15/10/26, 13:00 |
| **5** | **US-001. Buscar piezas por nombre o código** | EP-001 | Buscar pieza por nombre o código para ver disponibilidad. | 1,5 days | **4h 30m** | Adolfo Lozano (Dev) | **4h 30m** (Sin subtareas) | Highest (Must) | ID 4 (**MGT IT-001. Sprint planning**) | 15/10/26, 13:00 | 16/10/26, 17:00 |
| **6** | **US-002. Solicitar una pieza** | EP-002 | Solicitar pieza indicando tarea de mantenimiento asociada. | 2 days | **7h 30m** | Alfonso Canal (TL), Elena Cancho (QA/DevOps) | **3h 45m** c/u (2 subtareas) | Highest (Must) | ID 5 (**US-001**) | 19/10/26, 08:00 | 20/10/26, 17:00 |
| **7** | **MGT IT-001. Sprint review** | - | Ceremonia de revisión del Sprint 1 | 0,5 days | **2h 30m** | Jorge Acedo (PO), Elena Cancho (QA/DevOps) | **1h 15m** c/u (2 subtareas) | Highest | ID 6 (**US-002**) | 21/10/26, 08:00 | 21/10/26, 13:00 |
| **8** | **MGT IT-001. Sprint retrospective** | - | Ceremonia de retrospectiva del Sprint 1 | 0,5 days | **2h** | Sergio Jiménez (SM), Adolfo Lozano (Dev) | **1h** c/u (2 subtareas) | Highest | ID 7 (**MGT IT-001. Sprint review**) | 21/10/26, 13:00 | 21/10/26, 17:00 |

### 🏃 IT-002 — Sprint 2 (22/10/26, 08:00 – 28/10/26, 17:00 | Duración: 5 days | Trabajo: 19,5 horas)
| ID | Tarea / US | Épica | Descripción | Duración | Trabajo Total | Asignados | Trabajo por Persona (Jira) | Prioridad | Predecesora | Inicio | Fin |
| :-: | :--- | :-: | :--- | :-: | :-: | :--- | :-: | :-: | :--- | :--- | :--- |
| **10** | **MGT IT-002. Sprint planning** | - | Ceremonia de planificación del Sprint 2 | 0,5 days | **3h** | Jorge Acedo (PO), Sergio Jiménez (SM) | **1h 30m** c/u (2 subtareas) | Highest | ID 4SS+5d (**MGT IT-001. Sprint planning**) | 22/10/26, 08:00 | 22/10/26, 13:00 |
| **11** | **US-003. Consultar el estado de las propias solicitudes** | EP-004 | Consultar el estado (pendiente/aceptada/entregada) de mis solicitudes. | 1,25 days | **4h 30m** | Adolfo Lozano (Dev) | **4h 30m** (Sin subtareas) | Highest (Must) | ID 10 (**MGT IT-002. Sprint planning**) | 22/10/26, 13:00 | 23/10/26, 15:00 |
| **12** | **US-004. Consultar el listado de solicitudes pendientes** | EP-003 | Ver listado de solicitudes pendientes en almacén. | 1,25 days | **4h 30m** | Elena Cancho (QA/DevOps) | **4h 30m** (Sin subtareas) | Highest (Must) | ID 11 (**US-003**) | 23/10/26, 15:00 | 26/10/26, 17:00 |
| **13** | **US-005. Aceptar o rechazar una solicitud** | EP-003 | Aceptar o rechazar una solicitud pendiente. | 1 day | **3h** | Alfonso Canal (TL) | **3h** (Sin subtareas) | Highest (Must) | ID 12 (**US-004**) | 27/10/26, 08:00 | 27/10/26, 17:00 |
| **14** | **MGT IT-002. Sprint review** | - | Ceremonia de revisión del Sprint 2 | 0,5 days | **2h 30m** | Jorge Acedo (PO), Elena Cancho (QA/DevOps) | **1h 15m** c/u (2 subtareas) | Highest | ID 13 (**US-005**) | 28/10/26, 08:00 | 28/10/26, 13:00 |
| **15** | **MGT IT-002. Sprint retrospective** | - | Ceremonia de retrospectiva del Sprint 2 | 0,5 days | **2h** | Sergio Jiménez (SM), Alfonso Canal (TL) | **1h** c/u (2 subtareas) | Highest | ID 14 (**MGT IT-002. Sprint review**) | 28/10/26, 13:00 | 28/10/26, 17:00 |

### 🏃 IT-003 — Sprint 3 (29/10/26, 08:00 – 04/11/26, 17:00 | Duración: 5 days | Trabajo: 19,5 horas)
| ID | Tarea / US | Épica | Descripción | Duración | Trabajo Total | Asignados | Trabajo por Persona (Jira) | Prioridad | Predecesora | Inicio | Fin |
| :-: | :--- | :-: | :--- | :-: | :-: | :--- | :-: | :-: | :--- | :--- | :--- |
| **17** | **MGT IT-003. Sprint planning** | - | Ceremonia de planificación del Sprint 3 | 0,5 days | **3h** | Jorge Acedo (PO), Sergio Jiménez (SM) | **1h 30m** c/u (2 subtareas) | Highest | ID 10SS+5d (**MGT IT-002. Sprint planning**) | 29/10/26, 08:00 | 29/10/26, 13:00 |
| **18** | **US-006. Marcar una solicitud como entregada y descontar stock** | EP-003 | Marcar solicitud como entregada y descontar stock. | 1,5 days | **4h 30m** | Alfonso Canal (TL) | **4h 30m** (Sin subtareas) | Highest (Must) | ID 17 (**MGT IT-003. Sprint planning**) | 29/10/26, 13:00 | 30/10/26, 17:00 |
| **19** | **US-007. Dar de alta una pieza ficticia en el inventario** | EP-003 | Dar de alta manualmente una nueva pieza ficticia en el inventario. | 2 days | **7h 30m** | Adolfo Lozano (Dev) | **7h 30m** (Sin subtareas) | High (Should) | ID 18 (**US-006**) | 02/11/26, 08:00 | 03/11/26, 17:00 |
| **20** | **MGT IT-003. Sprint review** | - | Ceremonia de revisión del Sprint 3 | 0,5 days | **2h 30m** | Jorge Acedo (PO), Elena Cancho (QA/DevOps) | **1h 15m** c/u (2 subtareas) | Highest | ID 19 (**US-007**) | 04/11/26, 08:00 | 04/11/26, 13:00 |
| **21** | **MGT IT-003. Sprint retrospective** | - | Ceremonia de retrospectiva del Sprint 3 | 0,5 days | **2h** | Sergio Jiménez (SM), Alfonso Canal (TL) | **1h** c/u (2 subtareas) | Highest | ID 20 (**MGT IT-003. Sprint review**) | 04/11/26, 13:00 | 04/11/26, 17:00 |

### 🏃 IT-004 — Sprint 4 (05/11/26, 08:00 – 11/11/26, 17:00 | Duración: 5 days | Trabajo: 19,5 horas)
| ID | Tarea / US | Épica | Descripción | Duración | Trabajo Total | Asignados | Trabajo por Persona (Jira) | Prioridad | Predecesora | Inicio | Fin |
| :-: | :--- | :-: | :--- | :-: | :-: | :--- | :-: | :-: | :--- | :--- | :--- |
| **23** | **MGT IT-004. Sprint planning** | - | Ceremonia de planificación del Sprint 4 | 0,5 days | **3h** | Jorge Acedo (PO), Sergio Jiménez (SM) | **1h 30m** c/u (2 subtareas) | Highest | ID 17SS+5d (**MGT IT-003. Sprint planning**) | 05/11/26, 08:00 | 05/11/26, 13:00 |
| **24** | **US-008. Ajustar manualmente las existencias de una pieza** | EP-003 | Ajustar manualmente la cantidad de stock de una pieza. | 1,25 days | **4h 30m** | Adolfo Lozano (Dev) | **4h 30m** (Sin subtareas) | High (Should) | ID 23 (**MGT IT-004. Sprint planning**) | 05/11/26, 13:00 | 06/11/26, 15:00 |
| **25** | **US-009. Cancelar una solicitud propia** | EP-002 | Cancelar una solicitud propia antes de ser gestionada por almacén. | 1,25 days | **4h 30m** | Elena Cancho (QA/DevOps) | **4h 30m** (Sin subtareas) | High (Should) | ID 24 (**US-008**) | 06/11/26, 15:00 | 09/11/26, 17:00 |
| **26** | **US-010. Añadir un motivo obligatorio al rechazar una solicitud** | EP-003 | Añadir nota explicativa obligatoria al rechazar una solicitud. | 1 day | **3h** | Adolfo Lozano (Dev) | **3h** (Sin subtareas) | High (Should) | ID 25 (**US-009**) | 10/11/26, 08:00 | 10/11/26, 17:00 |
| **27** | **MGT IT-004. Sprint review** | - | Ceremonia de revisión del Sprint 4 | 0,5 days | **2h 30m** | Jorge Acedo (PO), Elena Cancho (QA/DevOps) | **1h 15m** c/u (2 subtareas) | Highest | ID 26 (**US-010**) | 11/11/26, 08:00 | 11/11/26, 13:00 |
| **28** | **MGT IT-004. Sprint retrospective** | - | Ceremonia de retrospectiva del Sprint 4 | 0,5 days | **2h** | Sergio Jiménez (SM), Adolfo Lozano (Dev) | **1h** c/u (2 subtareas) | Highest | ID 27 (**MGT IT-004. Sprint review**) | 11/11/26, 13:00 | 11/11/26, 17:00 |

### 🏃 IT-005 — Sprint 5 (12/11/26, 08:00 – 18/11/26, 17:00 | Duración: 5 days | Trabajo: 19,5 horas)
| ID | Tarea / US | Épica | Descripción | Duración | Trabajo Total | Asignados | Trabajo por Persona (Jira) | Prioridad | Predecesora | Inicio | Fin |
| :-: | :--- | :-: | :--- | :-: | :-: | :--- | :-: | :-: | :--- | :--- | :--- |
| **30** | **MGT IT-005. Sprint planning** | - | Ceremonia de planificación del Sprint 5 | 0,5 days | **3h** | Jorge Acedo (PO), Sergio Jiménez (SM) | **1h 30m** c/u (2 subtareas) | Highest | ID 23SS+5d (**MGT IT-004. Sprint planning**) | 12/11/26, 08:00 | 12/11/26, 13:00 |
| **31** | **US-011. Filtrar el catálogo por categoría** | EP-001 | Filtrar catálogo de inventario por categoría de la pieza. | 1 day | **3h** | Alfonso Canal (TL) | **3h** (Sin subtareas) | Medium (Could) | ID 30 (**MGT IT-005. Sprint planning**) | 12/11/26, 13:00 | 13/11/26, 13:00 |
| **32** | **US-012. Ordenar las piezas por cantidad de stock** | EP-001 | Ordenar las piezas de inventario por cantidad de stock disponible. | 1 day | **3h** | Elena Cancho (QA/DevOps) | **3h** (Sin subtareas) | Medium (Could) | ID 31 (**US-011**) | 13/11/26, 13:00 | 16/11/26, 13:00 |
| **33** | **US-013. Consultar el histórico de movimientos** | EP-004 | Ver histórico de movimientos (entradas/salidas) de una pieza específica. | 1,5 days | **6h** | Adolfo Lozano (Dev) | **6h** (Sin subtareas) | Medium (Could) | ID 32 (**US-012**) | 16/11/26, 13:00 | 17/11/26, 17:00 |
| **34** | **MGT IT-005. Sprint review** | - | Ceremonia de revisión del Sprint 5 | 0,5 days | **2h 30m** | Jorge Acedo (PO), Elena Cancho (QA/DevOps) | **1h 15m** c/u (2 subtareas) | Highest | ID 33 (**US-013**) | 18/11/26, 08:00 | 18/11/26, 13:00 |
| **35** | **MGT IT-005. Sprint retrospective** | - | Ceremonia de retrospectiva del Sprint 5 | 0,5 days | **2h** | Sergio Jiménez (SM), Alfonso Canal (TL) | **1h** c/u (2 subtareas) | Highest | ID 34 (**MGT IT-005. Sprint review**) | 18/11/26, 13:00 | 18/11/26, 17:00 |

### 🏃 IT-006 — Sprint 6 (19/11/26, 08:00 – 23/11/26, 17:00 | Duración: 3 days | Trabajo: 12 horas)
| ID | Tarea / US | Épica | Descripción | Duración | Trabajo Total | Asignados | Trabajo por Persona (Jira) | Prioridad | Predecesora | Inicio | Fin |
| :-: | :--- | :-: | :--- | :-: | :-: | :--- | :-: | :-: | :--- | :--- | :--- |
| **37** | **MGT IT-006. Sprint planning** | - | Ceremonia de planificación del Sprint 6 | 0,5 days | **3h** | Jorge Acedo (PO), Sergio Jiménez (SM) | **1h 30m** c/u (2 subtareas) | Highest | ID 30SS+5d (**MGT IT-005. Sprint planning**) | 19/11/26, 08:00 | 19/11/26, 13:00 |
| **38** | **US-014. Duplicar una solicitud anterior para precargar** | EP-002 | Duplicar una solicitud anterior para agilizar pedidos recurrentes. | 1,5 days | **4h 30m** | Alfonso Canal (TL) | **4h 30m** (Sin subtareas) | Medium (Could) | ID 37 (**MGT IT-006. Sprint planning**) | 19/11/26, 13:00 | 20/11/26, 17:00 |
| **39** | **MGT IT-006. Sprint review** | - | Ceremonia de revisión del Sprint 6 | 0,5 days | **2h 30m** | Jorge Acedo (PO), Elena Cancho (QA/DevOps) | **1h 15m** c/u (2 subtareas) | Highest | ID 38 (**US-014**) | 23/11/26, 08:00 | 23/11/26, 13:00 |
| **40** | **MGT IT-006. Sprint retrospective** | - | Ceremonia de retrospectiva del Sprint 6 | 0,5 days | **2h** | Sergio Jiménez (SM), Adolfo Lozano (Dev) | **1h** c/u (2 subtareas) | Highest | ID 39 (**MGT IT-006. Sprint review**) | 23/11/26, 13:00 | 23/11/26, 17:00 |

### ⏸️ Requisitos en Backlog (No planificados en Release 1 — 24 h-p diferidas)
| Código | Épica | Descripción | Esfuerzo Estimado | Prioridad MoSCoW | Dependencias Funcionales | Estado |
| :-: | :-: | :--- | :-: | :-: | :--- | :--- |
| **US-015** | EP-003 | Filtrar solicitudes en almacén por fecha de creación. | **3h** | Medium (Could) | Depende de US-004 | En Backlog (Sin Sprint) |
| **US-016** | EP-004 | Recibir alerta visual en el sistema cuando cambie el estado de mi solicitud. | **7h 30m** | Low (Won't) | Depende de US-005 | Descartada Release 1 |
| **US-017** | EP-001 | Marcar una pieza como "stock bajo" automáticamente. | **7h 30m** | Low (Won't) | Depende de US-006, US-008 | Descartada Release 1 |
| **US-018** | EP-004 | Exportar el justificante de entrega de una solicitud a PDF. | **6h** | Low (Won't) | Depende de US-006 | Descartada Release 1 |