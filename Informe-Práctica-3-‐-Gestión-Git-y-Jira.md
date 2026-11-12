# Práctica 3: Git, Jira e Integración Continua

Proyecto: Centinela, de Corvalen Dynamics para el Escuadrón 12
Grupo: GA04
Fecha de entrega: 13 de noviembre de 2026
Repositorio: https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04
Jira: https://gpsga04.atlassian.net, proyecto SCRUM

## 1. Objetivo

En esta práctica hemos llevado a código el proyecto que definimos en las
prácticas anteriores. Para ello hemos enlazado la gestión de tareas en Jira con
el desarrollo en Git y GitHub usando el flujo de trabajo GitFlow. Cada historia
de usuario se implementa en su propia rama, se integra en `develop` y, cuando
termina el desarrollo, `develop` se integra en `main`.

## 2. Equipo y roles

| Miembro | Rol en Scrum | Papel en esta práctica |
|---|---|---|
| Jorge Acedo Guerra | Product Owner | Actas de review de los sprints pares y de todas las retrospectivas |
| Sergio Jiménez Cruces | Scrum Master | Actas de planning y de review de los sprints impares |
| Alfonso Canal Sánchez | Tech Lead | US-002 backend, US-005, US-006, US-011 y US-014 |
| Elena Cancho González | QA / DevOps | US-002 frontend, US-004, US-009 y US-012 |
| Adolfo Lozano López | Desarrollador | US-001, US-003, US-007, US-008, US-010 y US-013 |

La capacidad del equipo es de 15,5 horas-persona por sprint. Los sprints duran
una semana, de IT-001 a IT-006, con el planning el miércoles y la review y la
retrospectiva el martes.

## 3. Herramientas utilizadas

| Herramienta | Uso |
|---|---|
| Jira, proyecto SCRUM | Planificación de sprints, historias, subtareas y registro de tiempo |
| GitHub for Jira | Vincular ramas, commits y Pull Requests con las incidencias de Jira |
| GitHub, organización UniExtremadura | Repositorio común, ramas, Pull Requests y revisión entre compañeros |
| Smart commits de Jira | Registrar tiempo, comentario y transición desde el propio mensaje de commit |
| Git en terminal | Control de versiones en local, con `git config merge.ff false` en todos los equipos |
| Tecnología del producto | Aplicación web con HTML, CSS y JavaScript, con datos simulados en `localStorage` |
| Integración continua | GitHub Actions, con la compilación de `main` configurada |
| Protección de ramas | `main` y `develop` protegidas, de modo que todo merge exige un Pull Request aprobado por otro integrante |

## 4. Resumen del trabajo realizado

- Hemos implementado las 14 historias de usuario, de la US-001 a la US-014, a lo
  largo de los seis sprints. Cada una tiene su propia rama con el formato
  `feature/SCRUM-XX-us-XXX-descripcion`, por ejemplo
  `feature/SCRUM-13-us-004-listado-pendientes`. Las historias US-015 a US-018
  quedaron fuera de alcance.
- Cada historia se dividió en dos subtareas, frontend y backend, y cada subtarea
  se cerró con un único commit en formato smart commit. Un ejemplo real es
  `SCRUM-93 #time 2h #comment Implementada vista almacen.html con tabla de solicitudes pendientes #done`.
- Antes de integrar cada rama traíamos a ella los últimos cambios de `develop`
  con `git merge --no-ff` y resolvíamos allí los conflictos antes de publicar.
- La integración en `develop` se hizo con Pull Request, aprobado por otro
  compañero y fusionado con la opción *Create a merge commit*, que equivale a
  `--no-ff`. Los commits de merge no llevan `#time` para no duplicar el tiempo
  ya registrado en las subtareas.
- Las tareas de gestión también tuvieron su propia rama. El acta se subió al
  repositorio en `docs/actas/` y el segundo asistente a la reunión registró su
  tiempo directamente en Jira.
- Todo el trabajo de implementación se hizo en unas dos semanas.
- Tuvimos varias incidencias de integración, como conflictos en `src/app.js` y
  Pull Requests dirigidos por error a `main`. Las explicamos en la página de
  incidencias.

## 5. Índice de la documentación

1. [Planificación y cambios](https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04/wiki/P3---Planificaci%C3%B3n-y-cambios)
2. [Estrategia GitFlow](https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04/wiki/P3---Estrategia-GitFlow)
3. [Incidencias y lecciones aprendidas](https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04/wiki/P3---Incidencias-y-lecciones-aprendidas)
4. [Estado final y conclusiones](https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04/wiki/P3---Estado-final-y-conclusiones)