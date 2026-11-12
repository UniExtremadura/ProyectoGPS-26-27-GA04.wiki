# Práctica 3: Git, Jira e Integración Continua

**Proyecto:** Centinela (Corvalen Dynamics para Escuadrón 12)
**Grupo:** GA04
**Fecha de entrega:** 13 de noviembre de 2026
**Repositorio:** https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04
**Jira:** https://gpsga04.atlassian.net (proyecto SCRUM)

## 1. Objetivo

El objetivo de esta práctica es llevar a la implementación el proyecto definido
en las prácticas anteriores, enlazando la gestión de tareas (Jira) con el
desarrollo (Git y GitHub) mediante el flujo de trabajo **GitFlow**. Cada
historia de usuario se implementa en su propia rama, se integra en `develop` y,
al terminar el desarrollo, `develop` se integra en `main`.

## 2. Equipo y roles

| Miembro | Rol en Scrum | Papel en esta práctica |
|---|---|---|
| Jorge Acedo Guerra | Product Owner | Actas de review (sprints pares) y de retrospectiva |
| Sergio Jiménez Cruces | Scrum Master | Actas de planning y de review (sprints impares) |
| Alfonso Canal Sánchez | Tech Lead | US-002 (backend), US-005, US-006, US-011, US-014 |
| Elena Cancho González | QA / DevOps | US-002 (frontend), US-004, US-009, US-012, CI |
| Adolfo Lozano López | Desarrollador | US-001, US-003, US-007, US-008, US-010, US-013 |

Capacidad del equipo: 15,5 horas-persona por sprint. Sprints de 1 semana
(IT-001 a IT-006), con planning el miércoles y review y retrospectiva el martes.

## 3. Herramientas utilizadas

| Herramienta | Uso |
|---|---|
| Jira (proyecto SCRUM) | Planificación de sprints, historias, subtareas y registro de tiempo |
| GitHub for Jira | Vinculación de ramas, commits y Pull Requests con las incidencias de Jira |
| GitHub (organización UniExtremadura) | Repositorio común, ramas, Pull Requests y revisión entre compañeros |
| Smart Commits de Jira | Registrar tiempo (`#time`), comentario (`#comment`) y transición (`#done`) desde el commit |
| Git (terminal) | Control de versiones en local, con `git config merge.ff false` en todos los equipos |
| Tecnología del producto | Aplicación web con HTML, CSS y JavaScript; datos simulados en `localStorage` |
| Integración continua | GitHub Actions: compilación de `main` configurada en el CI |
| Protección de ramas | `main` y `develop` protegidas: todo merge exige un Pull Request aprobado por otro integrante |

## 4. Resumen del trabajo realizado

- Se implementaron las **14 historias de usuario** (US-001 a US-014) de los seis
  sprints (IT-001 a IT-006), cada una en su propia rama con formato
  `feature/SCRUM-XX-us-XXX-descripcion` (por ejemplo,
  `feature/SCRUM-13-us-004-listado-pendientes`). Las US-015 a US-018 quedaron
  fuera de alcance (Could y Won't).
- Cada historia se dividió en dos subtareas (frontend y backend), y cada
  subtarea se cerró con un único commit en formato smartcommit. Ejemplo real:
  `SCRUM-93 #time 2h #comment Implementada vista almacen.html con tabla de solicitudes pendientes #done`
- Antes de integrar cada rama se traían a ella los últimos cambios de `develop`
  con `git merge --no-ff`, y se resolvían los conflictos antes de publicar.
- La integración en `develop` se hizo con Pull Request, aprobado por otro
  compañero y fusionado con la opción *Create a merge commit* (equivalente a
  `--no-ff`). Los commits de merge no llevan `#time`, para no duplicar el
  tiempo ya registrado en las subtareas.
- Las tareas de gestión (planning, review y retrospectiva) también se
  trabajaron como ramas independientes: el acta se subió al repositorio en
  `docs/actas/` y el segundo asistente de la reunión registró su tiempo
  directamente en Jira.
- Todo el trabajo de implementación se realizó en aproximadamente **dos
  semanas**.
- Se produjeron incidencias de integración (conflictos en `src/app.js` y Pull
  Requests dirigidos por error a `main`), documentadas en
  [P3 - Incidencias y lecciones aprendidas](P3---Incidencias-y-lecciones-aprendidas).

## 5. Índice de la documentación

1. [Planificación y cambios](P3---Planificación-y-cambios)
2. [Estrategia GitFlow](P3---Estrategia-GitFlow)
3. [Incidencias y lecciones aprendidas](P3---Incidencias-y-lecciones-aprendidas)
4. [Estado final y conclusiones](P3---Estado-final-y-conclusiones)