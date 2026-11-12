# Estado final y conclusiones

## 1. Historias implementadas

Se han implementado las 14 historias de usuario de los sprints IT-001 a IT-006
(64,5 horas-persona estimadas). Cada una tiene su rama, sus dos subtareas
(frontend y backend) y su Pull Request aprobado hacia `develop`.

| Sprint | Historia | Clave Jira | Rama | Prioridad | Horas | Responsable |
|---|---|---|---|---|---|---|
| IT-001 | US-001 Buscar piezas por nombre o código | SCRUM-10 | `feature/SCRUM-10-us-001-buscar-piezas` | Must | 4,5 | Adolfo |
| IT-001 | US-002 Solicitar una pieza | SCRUM-11 | `feature/SCRUM-11-us-002-solicitar-pieza` | Must | 7,5 | Elena y Alfonso |
| IT-002 | US-003 Consultar el estado de las propias solicitudes | SCRUM-12 | `feature/SCRUM-12-us-003-estado-solicitudes` | Must | 4,5 | Adolfo |
| IT-002 | US-004 Consultar el listado de solicitudes pendientes | SCRUM-13 | `feature/SCRUM-13-us-004-listado-pendientes` | Must | 4,5 | Elena |
| IT-002 | US-005 Aceptar o rechazar una solicitud | SCRUM-14 | `feature/SCRUM-14-us-005-aceptar-rechazar` | Must | 3,0 | Alfonso |
| IT-003 | US-006 Marcar como entregada y descontar stock | SCRUM-15 | `feature/SCRUM-15-us-006-entregar-descontar-stock` | Must | 4,5 | Alfonso |
| IT-003 | US-007 Dar de alta una pieza | SCRUM-16 | `feature/SCRUM-16-us-007-alta-pieza-ficticia` | Should | 7,5 | Adolfo |
| IT-004 | US-008 Ajustar stock manualmente | SCRUM-17 | `feature/SCRUM-17-us-008-ajustar-existencias` | Should | 4,5 | Adolfo |
| IT-004 | US-009 Cancelar una solicitud propia | SCRUM-18 | `feature/SCRUM-18-us-009-cancelar-solicitud` | Should | 4,5 | Elena |
| IT-004 | US-010 Nota obligatoria al rechazar | SCRUM-19 | `feature/SCRUM-19-us-010-motivo-rechazo` | Should | 3,0 | Adolfo |
| IT-005 | US-011 Filtrar inventario por categoría | SCRUM-20 | `feature/SCRUM-20-us-011-filtrar-categoria` | Could | 3,0 | Alfonso |
| IT-005 | US-012 Ordenar inventario por stock | SCRUM-21 | `feature/SCRUM-21-us-012-ordenar-stock` | Could | 3,0 | Elena |
| IT-005 | US-013 Histórico de movimientos de una pieza | SCRUM-22 | `feature/SCRUM-22-us-013-historico-movimientos` | Could | 6,0 | Adolfo |
| IT-006 | US-014 Duplicar una solicitud anterior | SCRUM-23 | `feature/SCRUM-23-us-014-duplicar-solicitud` | Could | 4,5 | Alfonso |

Quedan fuera de esta entrega las historias US-015 (Could) y US-016 a US-018
(Won't), que no estaban planificadas en ningún sprint.

Todas las historias Must y Should (US-001 a US-010) y las Could planificadas
(US-011 a US-014) están integradas en `develop`.

## 2. Tareas de gestión

Se registraron como ramas propias las tareas de inicio de proyecto (SCRUM-25) y
las de planning, review y retrospectiva de los seis sprints (SCRUM-24 y
SCRUM-26 a SCRUM-42, excepto las claves de las historias). Cada acta está en
`docs/actas/`, con el nombre `it-00X-sprint-planning.md`,
`it-00X-sprint-review.md` o `it-00X-sprint-retrospective.md`.

## 3. Integración final en `main`

Al terminar el sprint 6, `develop` contiene todas las historias y todas las
actas. Se integró en `main` con un Pull Request (`base: main`,
`compare: develop`), aprobado por otro integrante y fusionado con
*Create a merge commit*, con el mensaje
`Versión final del sprint: todos los requisitos integrados`.

Como se explica en [Incidencias](P3---Incidencias-y-lecciones-aprendidas), la
reversión de la US-009 en `main` podía hacer que su código no llegara en esta
integración, por lo que tras el merge se revisó el historial con
`git log --graph --oneline --all` y el contenido de `main`.

## 4. Estado de Jira

- Las historias y subtareas aparecen en DONE, con el tiempo registrado mediante
  `#time` y el comentario de cada commit.
- Las ramas, commits y Pull Requests aparecen en el panel de desarrollo de cada
  incidencia gracias a GitHub for Jira.
- Todos los sprints se han iniciado y ejecutado en GitHub, y se han dejado
  **abiertos en Jira** de forma deliberada: al completar un sprint, Jira deja de
  mostrarlo en el tablero, y queremos que sigan visibles con sus historias,
  subtareas y tiempos (ver
  [Planificación y cambios](P3---Planificación-y-cambios)).

## 5. Cumplimiento de la práctica

| Requisito del enunciado | Cumplimiento |
|---|---|
| Cada requisito en una rama distinta | Sí, una rama por historia y por tarea de gestión |
| Reparto entre los miembros | Sí, entre los tres perfiles técnicos; PO y SM en gestión |
| Integración en `develop` y, al final, en `main` | Sí, con `--no-ff` mediante *Create a merge commit* |
| Smart commits con tiempo, comentario y transición | Sí, un commit por subtarea |
| Integración continua | Sí, compilación de `main` en el CI |
| Planificación de cada sprint trasladada a Jira | Sí, con sprints, historias y subtareas |
| Opcional: ramas protegidas con PR aprobado | Sí, en `main` y `develop` |
| Informe en la Wiki | Esta documentación |

## 6. Limitaciones y trabajo pendiente

- **Conflictos en `src/app.js`:** toda la lógica está en un único fichero. Se
  recomienda dividirlo en módulos antes de la siguiente práctica.
- **Persistencia simulada:** los datos se guardan en `localStorage` del
  navegador, sin servidor ni base de datos. Es suficiente para el prototipo,
  pero no para un uso real.
- **Planificación original:** los sprints se planificaron suponiendo que no se
  implementaría código, y la ejecución se concentró en unas dos semanas, por lo
  que las fechas reales no coinciden con las iteraciones de una semana.
- **Historias sin implementar:** US-015 a US-018.
- **Errores de proceso:** varios Pull Requests se dirigieron a `main` antes de
  corregir el procedimiento (ver [Incidencias](P3---Incidencias-y-lecciones-aprendidas)).

## 7. Conclusiones

La práctica nos ha permitido comprobar en la práctica cómo se enlazan la gestión
(Jira) y el desarrollo (Git y GitHub). Lo más útil fue ver cómo un mensaje de
commit bien escrito actualiza el tiempo, el comentario y el estado de la tarea
sin salir de la terminal, y cómo cada historia queda trazada desde su rama
hasta su integración.

Lo que más nos costó fue el trabajo en paralelo sobre un mismo fichero y el
cuidado con la rama de destino de los Pull Requests. La protección de ramas
mejoró la calidad de las integraciones porque obliga a una segunda revisión, pero
no sustituye a comprobar uno mismo la base del PR.

Para próximas iteraciones adoptaríamos tres medidas: modularizar el código para
reducir conflictos, traer `develop` a las ramas con más frecuencia y fijar
`develop` como rama por defecto del repositorio.