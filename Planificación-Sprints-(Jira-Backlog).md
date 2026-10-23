# 📅 Planificación de Sprints y Tareas (Jira Backlog)

Este documento centraliza la información cruzada entre las estimaciones técnicas (Excel) y el cronograma de fechas (ProjectLibre). Sirve como guía exacta para la creación de incidencias, enlace a épicas y el registro preciso de tiempos (Log work) en Jira.

**Notas de configuración para el equipo:**
*   **Tiempo:** El formato (ej. `4h 30m`) es el requerido por el campo "Estimación original" de Jira.
*   **Subtareas:** Todas las tareas con 2 asignados deben dividirse en Jira creando una subtarea por persona (asignando a cada uno el tiempo correspondiente de la reunión/tarea).
*   **Prioridad:** Mapeo directo del Excel (MGT/Must = Highest, Should = High, Could = Medium, Won't have = Low).

---

## 🚀 Fase Inicial (Previo al Sprint 1)
| Tarea / US | Épica | Descripción | Tiempo | Asignados | Personas Asignadas | Prioridad | Dependencias | Inicio | Fin |
| :--- | :---: | :--- | :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| **MGT. Tareas de inicio de proyecto** | - | Tareas administrativas y configuración inicial | 8h | 2 | Sergio Jiménez (SM), Alfonso Canal (TL) | Highest | - | 14 Oct 2026, 08:00 | 14 Oct 2026, 17:00 |

## 🏃 Sprint 1 (15 Oct 2026 - 22 Oct 2026)
| Tarea / US | Épica | Descripción | Tiempo | Asignados | Personas Asignadas | Prioridad | Dependencias | Inicio | Fin |
| :--- | :---: | :--- | :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| **MGT IT-001. Sprint planning** | - | Ceremonia de planificación del Sprint 1 | 8h | 2 | Jorge Acedo (PO), Sergio Jiménez (SM) | Highest | Bloqueada por: **MGT. Tareas de inicio de proyecto** | 15 Oct 2026, 08:00 | 15 Oct 2026, 17:00 |
| **US-001. Buscar piezas por nombre o código** | EP-001 | Buscar pieza por nombre o código para ver disponibilidad. | 4h 30m | 1 | Adolfo Lozano (Dev) | Highest | Bloqueada por: **MGT IT-001. Sprint planning** | 16 Oct 2026, 08:00 | 19 Oct 2026, 13:00 |
| **US-002. Solicitar una pieza** | EP-002 | Solicitar pieza indicando tarea de mantenimiento asociada. | 7h 30m | 2 | Alfonso Canal (TL), Elena Cancho (QA) | Highest | Bloqueada por: **US-001. Buscar piezas por nombre o código** | 19 Oct 2026, 13:00 | 20 Oct 2026, 11:30 |
| **MGT IT-001. Sprint review** | - | Ceremonia de revisión del Sprint 1 | 3h 45m | 2 | Jorge Acedo (PO), Elena Cancho (QA) | Highest | Bloqueada por: **US-002. Solicitar una pieza** | 20 Oct 2026, 11:30 | 20 Oct 2026, 16:15 |
| **MGT IT-001. Sprint retrospective** | - | Ceremonia de retrospectiva del Sprint 1 | 9h 45m | 2 | Sergio Jiménez (SM), Adolfo Lozano (Dev) | Highest | Bloqueada por: **MGT IT-001. Sprint review** | 20 Oct 2026, 16:15 | 22 Oct 2026, 09:00 |

## 🏃 Sprint 2 (22 Oct 2026 - 30 Oct 2026)
| Tarea / US | Épica | Descripción | Tiempo | Asignados | Personas Asignadas | Prioridad | Dependencias | Inicio | Fin |
| :--- | :---: | :--- | :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| **MGT IT-002. Sprint planning** | - | Ceremonia de planificación del Sprint 2 | 7h 45m | 2 | Jorge Acedo (PO), Sergio Jiménez (SM) | Highest | Bloqueada por: **MGT IT-001. Sprint planning** (SS+5d) | 22 Oct 2026, 08:00 | 22 Oct 2026, 16:45 |
| **US-003. Consultar el estado de las propias solicitudes** | EP-004 | Consultar el estado (pendiente/aceptada/entregada) de mis solicitudes. | 4h 30m | 1 | Adolfo Lozano (Dev) | Highest | Bloqueada por: **MGT IT-002. Sprint planning** | 22 Oct 2026, 16:45 | 26 Oct 2026, 11:30 |
| **US-004. Consultar el listado de solicitudes pendientes** | EP-003 | Ver listado de solicitudes pendientes en almacén. | 4h 30m | 1 | Elena Cancho (QA) | Highest | Bloqueada por: **US-003. Consultar el estado de las propias solicitudes** | 26 Oct 2026, 11:30 | 27 Oct 2026, 10:45 |
| **US-005. Aceptar o rechazar una solicitud** | EP-003 | Aceptar o rechazar una solicitud pendiente. | 3h | 1 | Alfonso Canal (TL) | Highest | Bloqueada por: **US-004. Consultar el listado de solicitudes pendientes** | 27 Oct 2026, 10:45 | 28 Oct 2026, 14:30 |
| **MGT IT-002. Sprint review** | - | Ceremonia de revisión del Sprint 2 | 7h 45m | 2 | Jorge Acedo (PO), Elena Cancho (QA) | Highest | Bloqueada por: **US-005. Aceptar o rechazar una solicitud** | 28 Oct 2026, 14:30 | 29 Oct 2026, 14:15 |
| **MGT IT-002. Sprint retrospective** | - | Ceremonia de retrospectiva del Sprint 2 | 5h 45m | 2 | Sergio Jiménez (SM), Alfonso Canal (TL) | Highest | Bloqueada por: **MGT IT-002. Sprint review** | 29 Oct 2026, 14:15 | 30 Oct 2026, 11:00 |

## 🏃 Sprint 3 (29 Oct 2026 - 05 Nov 2026)
| Tarea / US | Épica | Descripción | Tiempo | Asignados | Personas Asignadas | Prioridad | Dependencias | Inicio | Fin |
| :--- | :---: | :--- | :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| **MGT IT-003. Sprint planning** | - | Ceremonia de planificación del Sprint 3 | 11h 45m | 2 | Jorge Acedo (PO), Sergio Jiménez (SM) | Highest | Bloqueada por: **MGT IT-002. Sprint planning** (SS+5d) | 29 Oct 2026, 08:00 | 30 Oct 2026, 11:45 |
| **US-006. Marcar una solicitud como entregada y descontar stock** | EP-003 | Marcar solicitud como entregada y descontar stock. | 4h 30m | 1 | Alfonso Canal (TL) | Highest | Bloqueada por: **MGT IT-003. Sprint planning** | 30 Oct 2026, 11:45 | 02 Nov 2026, 11:30 |
| **US-007. Dar de alta una pieza ficticia en el inventario** | EP-003 | Dar de alta manualmente una nueva pieza ficticia en el inventario. | 7h 30m | 1 | Adolfo Lozano (Dev) | High | Bloqueada por: **US-006. Marcar una solicitud como entregada y descontar stock** | 02 Nov 2026, 11:30 | 03 Nov 2026, 15:45 |
| **MGT IT-003. Sprint review** | - | Ceremonia de revisión del Sprint 3 | 3h 45m | 2 | Jorge Acedo (PO), Elena Cancho (QA) | Highest | Bloqueada por: **US-007. Dar de alta una pieza ficticia en el inventario** | 03 Nov 2026, 15:45 | 04 Nov 2026, 10:30 |
| **MGT IT-003. Sprint retrospective** | - | Ceremonia de retrospectiva del Sprint 3 | 9h 45m | 2 | Sergio Jiménez (SM), Alfonso Canal (TL) | Highest | Bloqueada por: **MGT IT-003. Sprint review** | 04 Nov 2026, 10:30 | 05 Nov 2026, 13:15 |

## 🏃 Sprint 4 (05 Nov 2026 - 13 Nov 2026)
| Tarea / US | Épica | Descripción | Tiempo | Asignados | Personas Asignadas | Prioridad | Dependencias | Inicio | Fin |
| :--- | :---: | :--- | :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| **MGT IT-004. Sprint planning** | - | Ceremonia de planificación del Sprint 4 | 7h 45m | 2 | Jorge Acedo (PO), Sergio Jiménez (SM) | Highest | Bloqueada por: **MGT IT-003. Sprint planning** (SS+5d) | 05 Nov 2026, 08:00 | 05 Nov 2026, 16:45 |
| **US-008. Ajustar manualmente las existencias de una pieza** | EP-003 | Ajustar manualmente la cantidad de stock de una pieza. | 4h 30m | 1 | Adolfo Lozano (Dev) | High | Bloqueada por: **MGT IT-004. Sprint planning** | 05 Nov 2026, 16:45 | 09 Nov 2026, 11:30 |
| **US-009. Cancelar una solicitud propia** | EP-002 | Cancelar una solicitud propia antes de ser gestionada por almacén. | 4h 30m | 1 | Elena Cancho (QA) | High | Bloqueada por: **US-008. Ajustar manualmente las existencias de una pieza** | 09 Nov 2026, 11:30 | 10 Nov 2026, 10:45 |
| **US-010. Añadir un motivo obligatorio al rechazar una solicitud** | EP-003 | Añadir nota explicativa obligatoria al rechazar una solicitud. | 3h | 1 | Adolfo Lozano (Dev) | High | Bloqueada por: **US-009. Cancelar una solicitud propia** | 10 Nov 2026, 10:45 | 11 Nov 2026, 14:30 |
| **MGT IT-004. Sprint review** | - | Ceremonia de revisión del Sprint 4 | 7h 45m | 2 | Jorge Acedo (PO), Elena Cancho (QA) | Highest | Bloqueada por: **US-010. Añadir un motivo obligatorio al rechazar una solicitud** | 11 Nov 2026, 14:30 | 12 Nov 2026, 14:15 |
| **MGT IT-004. Sprint retrospective** | - | Ceremonia de retrospectiva del Sprint 4 | 5h 45m | 2 | Sergio Jiménez (SM), Adolfo Lozano (Dev) | Highest | Bloqueada por: **MGT IT-004. Sprint review** | 12 Nov 2026, 14:15 | 13 Nov 2026, 11:00 |

## 🏃 Sprint 5 (12 Nov 2026 - 19 Nov 2026)
| Tarea / US | Épica | Descripción | Tiempo | Asignados | Personas Asignadas | Prioridad | Dependencias | Inicio | Fin |
| :--- | :---: | :--- | :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| **MGT IT-005. Sprint planning** | - | Ceremonia de planificación del Sprint 5 | 11h 45m | 2 | Jorge Acedo (PO), Sergio Jiménez (SM) | Highest | Bloqueada por: **MGT IT-004. Sprint planning** (SS+5d) | 12 Nov 2026, 08:00 | 13 Nov 2026, 11:45 |
| **US-011. Filtrar el catálogo por categoría** | EP-001 | Filtrar catálogo de inventario por categoría de la pieza. | 3h | 1 | Alfonso Canal (TL) | Medium | Bloqueada por: **MGT IT-005. Sprint planning** | 13 Nov 2026, 11:45 | 16 Nov 2026, 11:30 |
| **US-012. Ordenar las piezas por cantidad de stock** | EP-001 | Ordenar las piezas de inventario por cantidad de stock disponible. | 3h | 1 | Elena Cancho (QA) | Medium | Bloqueada por: **US-011. Filtrar el catálogo por categoría** | 16 Nov 2026, 11:30 | 17 Nov 2026, 08:15 |
| **US-013. Consultar el histórico de movimientos** | EP-004 | Ver histórico de movimientos (entradas/salidas) de una pieza específica. | 6h | 1 | Adolfo Lozano (Dev) | Medium | Bloqueada por: **US-012. Ordenar las piezas por cantidad de stock** | 17 Nov 2026, 08:15 | 18 Nov 2026, 10:00 |
| **MGT IT-005. Sprint review** | - | Ceremonia de revisión del Sprint 5 | 3h 45m | 2 | Jorge Acedo (PO), Elena Cancho (QA) | Highest | Bloqueada por: **US-013. Consultar el histórico de movimientos** | 18 Nov 2026, 10:00 | 18 Nov 2026, 14:45 |
| **MGT IT-005. Sprint retrospective** | - | Ceremonia de retrospectiva del Sprint 5 | 9h 45m | 2 | Sergio Jiménez (SM), Alfonso Canal (TL) | Highest | Bloqueada por: **MGT IT-005. Sprint review** | 18 Nov 2026, 14:45 | 19 Nov 2026, 16:30 |

## 🏃 Sprint 6 (19 Nov 2026 - 24 Nov 2026)
| Tarea / US | Épica | Descripción | Tiempo | Asignados | Personas Asignadas | Prioridad | Dependencias | Inicio | Fin |
| :--- | :---: | :--- | :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| **MGT IT-006. Sprint planning** | - | Ceremonia de planificación del Sprint 6 | 7h 45m | 2 | Jorge Acedo (PO), Sergio Jiménez (SM) | Highest | Bloqueada por: **MGT IT-005. Sprint planning** (SS+5d) | 19 Nov 2026, 08:00 | 19 Nov 2026, 16:45 |
| **US-014. Duplicar una solicitud anterior para precargar** | EP-002 | Duplicar una solicitud anterior para agilizar pedidos recurrentes. | 4h 30m | 1 | Alfonso Canal (TL) | Medium | Bloqueada por: **MGT IT-006. Sprint planning** | 19 Nov 2026, 16:45 | 23 Nov 2026, 11:30 |
| **MGT IT-006. Sprint review** | - | Ceremonia de revisión del Sprint 6 | 7h 15m | 2 | Jorge Acedo (PO), Elena Cancho (QA) | Highest | Bloqueada por: **US-014. Duplicar una solicitud anterior para precargar** | 23 Nov 2026, 11:30 | 24 Nov 2026, 10:45 |
| **MGT IT-006. Sprint retrospective** | - | Ceremonia de retrospectiva del Sprint 6 | 5h 15m | 2 | Sergio Jiménez (SM), Adolfo Lozano (Dev) | Highest | Bloqueada por: **MGT IT-006. Sprint review** | 24 Nov 2026, 10:45 | 24 Nov 2026, 17:00 |