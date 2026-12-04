# Informe individual de la Práctica 3: Alfonso Canal

**Rol en el equipo: Tech Lead** 
**Grupo:** GA04, proyecto Centinela

---

## 1. Rol en la práctica

Mi trabajo se centró en la implementación de historias de usuario. Desarrollé cinco de las catorce historias del proyecto, tanto en la parte de interfaz como en la de lógica:

- **US-002** Solicitar una pieza
- **US-005** Aceptar o rechazar una solicitud
- **US-006** Marcar una solicitud como entregada y descontar stock
- **US-011** Filtrar el catálogo por categoría
- **US-014** Duplicar una solicitud anterior


## 2. Tareas en las que participo con commits

Cada historia de usuario tiene dos subtareas (Frontend y Backend) y cada subtarea lleva un único commit con su smart commit.

| Historia | Subtarea | Sprint | Qué implementé | Tiempo |
|---|---|---|---|---|
| SCRUM-11 (US-002) | S2 Backend | IT-001 | Validaciones y función `crearSolicitud` en localStorage | 3 h 45 min |
| SCRUM-14 (US-005) | S1 Frontend | IT-002 | Botones Aceptar y Rechazar en cada fila de solicitudes pendientes | 1 h 30 min |
| SCRUM-14 (US-005) | S2 Backend | IT-002 | Funciones `aceptarSolicitud` y `rechazarSolicitud` en localStorage | 1 h 30 min |
| SCRUM-15 (US-006) | S1 Frontend | IT-003 | Tabla de solicitudes aceptadas y botón Marcar como entregada | 2 h |
| SCRUM-15 (US-006) | S2 Backend | IT-003 | Funciones `modificarStock` y `entregarSolicitud` con control de stock | 2 h 30 min |
| SCRUM-20 (US-011) | S1 Frontend | IT-005 | Desplegable de categoría junto al buscador del catálogo | 1 h 30 min |
| SCRUM-20 (US-011) | S2 Backend | IT-005 | Funciones `obtenerCategorias` y `filtrarPiezas` combinadas con la búsqueda | 1 h 30 min |
| SCRUM-23 (US-014) | S1 Frontend | IT-006 | Botón Duplicar en Mis solicitudes y aviso de datos precargados | 2 h |
| SCRUM-23 (US-014) | S2 Backend | IT-006 | Función `duplicarSolicitud` que precarga los datos en el formulario | 2 h 30 min |

En total fueron **9 commits** y **18 h 45 min** de trabajo en commits.

Cada commit tiene este formato, con la clave de mi subtarea:

```
SCRUM-XX #time 1h 30m #comment Añadidos botones Aceptar y Rechazar en cada fila de solicitudes pendientes #done
```


## 3. Flujo seguido

Con cada historia seguí los mismos pasos:

1. Pasaba la historia y la subtarea a **En curso** en Jira.
2. Me situaba en la rama `feature/SCRUM-XX-...` creada desde Jira a partir de `develop`.
3. Copiaba los archivos de la subtarea y hacía **un único commit y un único push** con el smart commit.
4. Pasaba a la segunda subtarea y repetía el proceso, con su propio commit y push.
5. Traía `develop` a la rama con `git merge --no-ff develop`, con el mensaje `SCRUM-XX #comment Integrados los últimos cambios de develop` (sin `#time`, para no duplicar horas).
6. Abría un **Pull Request** con base `develop` y compare mi rama. Otro compañero lo aprobaba y se fusionaba con **Create a merge commit** (nunca Squash ni Rebase), con el mensaje `SCRUM-XX #comment Requisito integrado en develop #done`.

## 4. Problemas enfrentados

El principal problema de la práctica era asegurar que el scrum master hacía bien los commits, es donde se ha invertido más tiempo y esfuerzo mental.
