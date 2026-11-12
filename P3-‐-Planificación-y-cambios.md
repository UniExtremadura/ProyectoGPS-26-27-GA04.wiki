# Planificación y cambios respecto al plan original

## 1. Contexto

Los sprints IT-001 a IT-006 se planificaron en las prácticas anteriores bajo la
premisa de que **no se iba a implementar código**: las tareas del sprint eran de
planificación y gestión. En esta práctica se nos pidió implementar el código
y disponer del producto para la práctica siguiente, por lo que hubo que ajustar
el uso de los sprints.

## 2. Decisiones tomadas

### 2.1 Ejecución de todos los sprints en GitHub

Hemos iniciado todos los sprints y los hemos ejecutado en GitHub siguiendo el
procedimiento de GitFlow (rama por historia, commits con clave de Jira, merge
`--no-ff` a `develop`). Así, el repositorio contiene el código completo de las
historias planificadas.

### 2.2 Sprints abiertos en Jira

Hemos dejado **todos los sprints abiertos en Jira**. Al completar un sprint, Jira
deja de mostrarlo en el tablero, y queremos que se sigan viendo con sus
historias, subtareas y tiempos imputados. Además, la planificación original no
contemplaba implementación, por lo que el cierre formal de los sprints se
valorará más adelante.

### 2.3 Reasignación de las tareas de gestión (MGT)

Para que en cada tarea de gestión figure como responsable quien ejecuta el
commit correspondiente, modificamos las subtareas de las MGT:

| Ceremonia | Responsable del commit |
|---|---|
| Inicio de proyecto y todos los sprint planning | Sergio Jiménez Cruces |
| Sprint review, sprints 1, 3 y 5 | Sergio Jiménez Cruces |
| Sprint review, sprints 2, 4 y 6 | Jorge Acedo Guerra |
| Todas las sprint retrospective | Jorge Acedo Guerra |

Cada MGT tiene dos subtareas porque asisten dos personas a la reunión. Solo
quien tiene el commit sube el acta a GitHub; el segundo asistente registra su
mitad del tiempo manualmente en Jira y cierra su subtarea. Esto modifica el
reparto que figuraba en ProjectLibre.

### 2.4 Reparto de las historias de usuario

El Product Owner y el Scrum Master se encargaron de las tareas de gestión, y las
14 historias se repartieron entre los tres perfiles técnicos, según la
planificación de ProjectLibre.

| Historia | Rama | Subtarea frontend | Subtarea backend |
|---|---|---|---|
| US-001 (SCRUM-10) | `feature/SCRUM-10-us-001-buscar-piezas` | Adolfo | Adolfo |
| US-002 (SCRUM-11) | `feature/SCRUM-11-us-002-solicitar-pieza` | Elena | Alfonso |
| US-003 (SCRUM-12) | `feature/SCRUM-12-us-003-estado-solicitudes` | Adolfo | Adolfo |
| US-004 (SCRUM-13) | `feature/SCRUM-13-us-004-listado-pendientes` | Elena | Elena |
| US-005 (SCRUM-14) | `feature/SCRUM-14-us-005-aceptar-rechazar` | Alfonso | Alfonso |
| US-006 (SCRUM-15) | `feature/SCRUM-15-us-006-entregar-descontar-stock` | Alfonso | Alfonso |
| US-007 (SCRUM-16) | `feature/SCRUM-16-us-007-alta-pieza-ficticia` | Adolfo | Adolfo |
| US-008 (SCRUM-17) | `feature/SCRUM-17-us-008-ajustar-existencias` | Adolfo | Adolfo |
| US-009 (SCRUM-18) | `feature/SCRUM-18-us-009-cancelar-solicitud` | Elena | Elena |
| US-010 (SCRUM-19) | `feature/SCRUM-19-us-010-motivo-rechazo` | Adolfo | Adolfo |
| US-011 (SCRUM-20) | `feature/SCRUM-20-us-011-filtrar-categoria` | Alfonso | Alfonso |
| US-012 (SCRUM-21) | `feature/SCRUM-21-us-012-ordenar-stock` | Elena | Elena |
| US-013 (SCRUM-22) | `feature/SCRUM-22-us-013-historico-movimientos` | Adolfo | Adolfo |
| US-014 (SCRUM-23) | `feature/SCRUM-23-us-014-duplicar-solicitud` | Alfonso | Alfonso |

En la US-002, que requería dos recursos, Elena y Alfonso trabajaron por turnos
en la misma rama: Elena publicó su commit y solo entonces Alfonso hizo `git pull`
y subió el suyo.

## 3. Impacto sobre la planificación

- Las horas imputadas en Jira (`#time`) corresponden al trabajo de cada subtarea.
- Los commits de merge no llevan `#time`, para no duplicar el tiempo ya
  registrado en las subtareas.
- Las fechas reales de ejecución de los commits no coinciden con las de las
  iteraciones de 1 semana originales, porque todo el trabajo de implementación se
  realizó en aproximadamente **dos semanas**.