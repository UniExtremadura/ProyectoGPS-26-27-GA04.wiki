# Informe individual de la Práctica 3: Adolfo Lozano López

**Rol en el equipo: [indica aquí tu rol]**
**Grupo:** GA04, proyecto Centinela

---

## 1. Rol en la práctica

Mi trabajo se centró en la implementación de historias de usuario. Desarrollé seis de las catorce historias del proyecto, tanto en la parte de interfaz como en la de lógica:

- **US-001** Buscar piezas por nombre o código
- **US-003** Consultar el estado de las propias solicitudes
- **US-007** Dar de alta una pieza ficticia en el inventario
- **US-008** Ajustar manualmente las existencias de una pieza
- **US-010** Añadir un motivo obligatorio al rechazar una solicitud
- **US-013** Consultar el histórico de movimientos


## 2. Tareas en las que participo con commits

Cada historia de usuario tiene dos subtareas (Frontend y Backend) y cada subtarea lleva un único commit con su smart commit.

| Historia | Subtarea | Sprint | Qué implementé | Tiempo |
|---|---|---|---|---|
| SCRUM-10 (US-001) | S1 Frontend | IT-001 | Interfaz de catálogo con buscador y etiquetas de disponibilidad | 2 h |
| SCRUM-10 (US-001) | S2 Backend | IT-001 | Semilla de 15 piezas mock y función `buscarPiezas` sin tildes | 2 h 30 min |
| SCRUM-12 (US-003) | S1 Frontend | IT-002 | Vista `mis-solicitudes.html` y etiquetas de estado por color | 2 h |
| SCRUM-12 (US-003) | S2 Backend | IT-002 | Función `obtenerSolicitudesDeUsuario` ordenada por fecha descendente | 2 h 30 min |
| SCRUM-16 (US-007) | S1 Frontend | IT-003 | Formulario Nueva pieza en almacén con desplegable de categorías | 3 h 30 min |
| SCRUM-16 (US-007) | S2 Backend | IT-003 | Función `crearPieza` validando código único y stock inicial | 4 h |
| SCRUM-17 (US-008) | S1 Frontend | IT-004 | Tabla de inventario en almacén con campo numérico y botón Ajustar | 2 h |
| SCRUM-17 (US-008) | S2 Backend | IT-004 | Función `ajustarStock` reutilizando `modificarStock` con validaciones | 2 h 30 min |
| SCRUM-19 (US-010) | S1 Frontend | IT-004 | Cuadro modal de motivo de rechazo con contador de 200 caracteres | 1 h 30 min |
| SCRUM-19 (US-010) | S2 Backend | IT-004 | Validación de motivo obligatorio en `rechazarSolicitud` y visualización | 1 h 30 min |
| SCRUM-22 (US-013) | S1 Frontend | IT-005 | Vista `historico.html` y botón Histórico en el catálogo | 3 h |
| SCRUM-22 (US-013) | S2 Backend | IT-005 | Funciones `registrarMovimiento` y `obtenerHistorico` conectadas a `modificarStock` | 3 h |

En total fueron **12 commits** y **30 h** de trabajo en commits.

Cada commit tiene este formato, con la clave de mi subtarea:

```
SCRUM-XX #time 2h #comment Implementada interfaz de catalogo con buscador y etiquetas de disponibilidad #done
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

[Escribe aquí tu experiencia real: por ejemplo, conflictos al sobrescribir archivos de subtareas anteriores, el email de Git no coincidente con el de Jira, o el orden correcto de los dos pasos de integración.]