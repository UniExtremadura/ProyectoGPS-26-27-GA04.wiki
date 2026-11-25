# Estado final y conclusiones

## 1. Historias implementadas

Hemos implementado las 14 historias de usuario de los sprints IT-001 a IT-006,
con un total de 64,5 horas-persona estimadas. Cada una tiene su rama, sus dos
subtareas, frontend y backend, y su Pull Request aprobado hacia `develop`.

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

Quedan fuera de esta entrega la US-015, de prioridad Could, y las historias
US-016 a US-018, de prioridad Won't. Ninguna de ellas estaba planificada en un
sprint.

Todas las historias Must y Should, de la US-001 a la US-010, y las Could
planificadas, de la US-011 a la US-014, están integradas en `develop`.

## 2. Tareas de gestión

Las tareas de gestión tuvieron sus propias ramas. Son el inicio de proyecto,
que es la SCRUM-25, y el planning, la review y la retrospectiva de los seis
sprints, que van de la SCRUM-24 a la SCRUM-42. Cada acta está en `docs/actas/`
con el nombre `it-00X-sprint-planning.md`, `it-00X-sprint-review.md` o
`it-00X-sprint-retrospective.md`.

## 3. Integración final en main

Al terminar el sprint 6, `develop` contiene todas las historias y todas las
actas. La integramos en `main` con un Pull Request con base `main` y compare
`develop`, aprobado por otro integrante y fusionado con *Create a merge commit*.
El mensaje del commit fue `Versión final del sprint: todos los requisitos integrados`.

Como contamos en la página de incidencias, la reversión de la US-009 en `main`
podía hacer que su código no llegara en esta integración. Por eso, después del
merge revisamos el historial con `git log --graph --oneline --all` y el
contenido de `main`.

## 4. Estado de Jira

- Las historias y las subtareas aparecen en DONE, con el tiempo registrado
  mediante `#time` y el comentario de cada commit.
- Las ramas, los commits y los Pull Requests aparecen en el panel de desarrollo
  de cada incidencia gracias a GitHub for Jira.
- Iniciamos y ejecutamos todos los sprints en GitHub y los dejamos abiertos en
  Jira de forma deliberada. Al completar un sprint, Jira deja de mostrarlo en el
  tablero y queremos que sigan visibles con sus historias, subtareas y tiempos.
  Lo explicamos también en la página de planificación.

### Informes de Jira

Estos son los informes que genera Jira para nuestro proyecto SCRUM.
![Imagen reporte Jira](https://github.com/user-attachments/assets/d17e6edb-fe20-448d-9832-35201e5deee0)

Las tareas que ponen "sin asignar" en realidad están asignadas a nuestro compañero Alfonso Canal Sánchez, pero por alguna razón no se ve reflejado en este informe

![Imagen reporte Jira](https://github.com/user-attachments/assets/5412ad12-3bd8-49a7-8a8d-298daf9b2f83)

## 5. Cumplimiento de la práctica

| Requisito del enunciado | Cumplimiento |
|---|---|
| Cada requisito en una rama distinta | Sí, una rama por historia y por tarea de gestión |
| Reparto entre los miembros | Sí, entre los tres perfiles técnicos, con el PO y el SM en gestión |
| Integración en `develop` y, al final, en `main` | Sí, con `--no-ff` usando *Create a merge commit* |
| Smart commits con tiempo, comentario y transición | Sí, un commit por subtarea |
| Integración continua | No cumplido, no hay un workflow de CI en el repositorio |
| Planificación de cada sprint trasladada a Jira | Sí, con sprints, historias y subtareas |
| Opcional: ramas protegidas con PR aprobado | Sí, en `main` y en `develop` |
| Informe en la Wiki | Esta documentación |

## 6. Limitaciones y trabajo pendiente

- Toda la lógica está en un único fichero, `src/app.js`, y eso nos dio
  conflictos. Convendría dividirlo en módulos antes de la siguiente práctica.
- Los datos se guardan en el `localStorage` del navegador, sin servidor ni base
  de datos. Basta para el prototipo, pero no para un uso real.
- Los sprints se planificaron suponiendo que no habría código y la ejecución se
  concentró en unas dos semanas, así que las fechas reales no coinciden con las
  iteraciones de una semana.
- Las historias US-015 a US-018 no se han implementado.
- Varios Pull Requests se dirigieron a `main` antes de que corrigiéramos el
  procedimiento, como explicamos en la página de incidencias.
- No hemos configurado la integración continua. Habría que añadir un workflow
  de GitHub Actions que compile o valide `main` en cada Pull Request.

## 7. Conclusiones

Esta práctica nos ha servido para ver cómo se enlazan en la práctica la gestión
en Jira y el desarrollo en Git y GitHub. Lo que más nos gustó fue comprobar que
un mensaje de commit bien escrito actualiza el tiempo, el comentario y el estado
de la tarea sin salir de la terminal, y que cada historia queda trazada desde su
rama hasta su integración.

Lo que más nos costó fue trabajar en paralelo sobre un mismo fichero y no
equivocarnos de rama de destino en los Pull Requests. La protección de ramas
mejoró la calidad de las integraciones porque obliga a una segunda revisión,
pero no sustituye a comprobar uno mismo la base del PR.

En próximas iteraciones tomaríamos tres medidas. Modularizaríamos el código para
reducir conflictos, traeríamos `develop` a nuestras ramas con más frecuencia y
fijaríamos `develop` como rama por defecto del repositorio.