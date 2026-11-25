# Planificación y cambios respecto al plan original

## 1. Contexto

Los sprints IT-001 a IT-006 se planificaron en las prácticas anteriores
suponiendo que no íbamos a escribir código, así que sus tareas eran solo de
planificación y gestión. En esta práctica nos pidieron implementar el producto y
dejar todo el código listo para la práctica siguiente. Por eso tuvimos que
adaptar el uso de los sprints.

## 2. Decisiones tomadas

### 2.1 Ejecución de todos los sprints en GitHub

Iniciamos todos los sprints y los ejecutamos en GitHub siguiendo el
procedimiento de GitFlow: una rama por historia, commits con la clave de Jira y
merge `--no-ff` a `develop`. Gracias a eso el repositorio contiene el código
completo de las historias planificadas.

### 2.2 Sprints abiertos en Jira

Dejamos todos los sprints abiertos en Jira. Cuando se completa un sprint, Jira
deja de mostrarlo en el tablero y queremos que se sigan viendo con sus
historias, subtareas y tiempos imputados. Además, la planificación original no
contemplaba implementación, así que el cierre formal de los sprints lo
valoraremos más adelante.

### 2.3 Reasignación de las tareas de gestión

Para que en cada tarea de gestión figure como responsable quien hace el commit,
cambiamos las subtareas de las tareas de gestión.

| Ceremonia | Quién hace el commit |
|---|---|
| Inicio de proyecto y todos los sprint planning | Sergio Jiménez Cruces |
| Sprint review de los sprints 1, 3 y 5 | Sergio Jiménez Cruces |
| Sprint review de los sprints 2, 4 y 6 | Jorge Acedo Guerra |
| Todas las sprint retrospective | Jorge Acedo Guerra |

Cada tarea de gestión tiene dos subtareas, porque a cada reunión asisten dos
personas. Solo quien tiene el commit sube el acta a GitHub. El otro asistente
registra su parte del tiempo a mano en Jira y cierra su subtarea. Esto cambia el
reparto que figuraba en ProjectLibre.

### 2.4 Reparto de las historias de usuario

El Product Owner y el Scrum Master se ocuparon de las tareas de gestión, y las
14 historias se repartieron entre los tres perfiles técnicos siguiendo la
planificación de ProjectLibre.

| Historia | Clave | Rama | Frontend | Backend |
|---|---|---|---|---|
| US-001 | SCRUM-10 | `feature/SCRUM-10-us-001-buscar-piezas` | Adolfo | Adolfo |
| US-002 | SCRUM-11 | `feature/SCRUM-11-us-002-solicitar-pieza` | Elena | Alfonso |
| US-003 | SCRUM-12 | `feature/SCRUM-12-us-003-estado-solicitudes` | Adolfo | Adolfo |
| US-004 | SCRUM-13 | `feature/SCRUM-13-us-004-listado-pendientes` | Elena | Elena |
| US-005 | SCRUM-14 | `feature/SCRUM-14-us-005-aceptar-rechazar` | Alfonso | Alfonso |
| US-006 | SCRUM-15 | `feature/SCRUM-15-us-006-entregar-descontar-stock` | Alfonso | Alfonso |
| US-007 | SCRUM-16 | `feature/SCRUM-16-us-007-alta-pieza-ficticia` | Adolfo | Adolfo |
| US-008 | SCRUM-17 | `feature/SCRUM-17-us-008-ajustar-existencias` | Adolfo | Adolfo |
| US-009 | SCRUM-18 | `feature/SCRUM-18-us-009-cancelar-solicitud` | Elena | Elena |
| US-010 | SCRUM-19 | `feature/SCRUM-19-us-010-motivo-rechazo` | Adolfo | Adolfo |
| US-011 | SCRUM-20 | `feature/SCRUM-20-us-011-filtrar-categoria` | Alfonso | Alfonso |
| US-012 | SCRUM-21 | `feature/SCRUM-21-us-012-ordenar-stock` | Elena | Elena |
| US-013 | SCRUM-22 | `feature/SCRUM-22-us-013-historico-movimientos` | Adolfo | Adolfo |
| US-014 | SCRUM-23 | `feature/SCRUM-23-us-014-duplicar-solicitud` | Alfonso | Alfonso |

La US-002 necesitaba dos personas. Elena y Alfonso trabajaron por turnos en la
misma rama: primero Elena publicó su commit y solo entonces Alfonso hizo
`git pull` y subió el suyo.

## 3. Impacto sobre la planificación

- Las horas que imputamos en Jira con `#time` corresponden al trabajo de cada
  subtarea.
- La norma era que los commits de merge no llevaran `#time`, para no duplicar el
  tiempo ya registrado, aunque en algunos sí se incluyó, así que esas horas
  pueden aparecer duplicadas en Jira.
- Las fechas reales de los commits no coinciden con las iteraciones de una
  semana del plan original, porque toda la implementación se concentró en unas
  dos semanas.