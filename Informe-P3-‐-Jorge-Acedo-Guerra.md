## Práctica 3 — GitFlow, GitHub y Jira Software

### 1. Datos generales

| Concepto | Información |
|---|---|
| **Alumno** | Jorge Acedo Guerra |
| **Usuario GitHub** | `Tortu0` |
| **Grupo** | GA04 |
| **Proyecto** | Centinela |
| **Rol** | Product Owner (PO) |
| **Repositorio** | [[ProyectoGPS-26-27-GA04](https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04)](https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04) |
| **Proyecto Jira** | GA04-GPS26 |

Durante la Práctica 3 he participado en el desarrollo y seguimiento de **Centinela**, utilizando GitHub y Jira para organizar las tareas, controlar los cambios e integrar el trabajo de los distintos miembros del equipo.

Mi participación se ha centrado principalmente en la gestión Scrum y la documentación de reuniones, además de intervenir en la historia de usuario US-001.

### 2. Trabajo realizado

#### Desarrollo de US-001

En el primer sprint participé en la tarea `SCRUM-10`, correspondiente a la búsqueda de piezas por nombre o código.

En su historial aparecen las subtareas `SCRUM-89` (Frontend) y `SCRUM-90` (Backend), relacionadas con la interfaz de búsqueda, los datos de ejemplo y la lógica de filtrado.

La integración se realizó mediante la [[Pull Request #10](https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04/pull/10)](https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04/pull/10).

#### Gestión Scrum

He participado en las reuniones de **Sprint Planning, Sprint Review y Sprint Retrospective** de los seis sprints, con 18 subtareas de gestión asignadas y finalizadas en Jira.

| Sprint | Planning | Review | Retrospective |
|---|---|---|---|
| IT-001 | SCRUM-44 | SCRUM-51 | SCRUM-52 |
| IT-002 | SCRUM-54 | SCRUM-56 | SCRUM-62 |
| IT-003 | SCRUM-63 | SCRUM-65 | SCRUM-68 |
| IT-004 | SCRUM-69 | SCRUM-71 | SCRUM-74 |
| IT-005 | SCRUM-75 | SCRUM-77 | SCRUM-80 |
| IT-006 | SCRUM-81 | SCRUM-83 | SCRUM-86 |

Además de participar en las reuniones, me encargué de realizar los commits de las actas de las **tres Sprint Reviews de los sprints pares** y las **seis Sprint Retrospectives**.

| Sprint | Acta subida | Pull Request |
|---|---|---|
| IT-001 | Retrospective | [[#13](https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04/pull/13)](https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04/pull/13) |
| IT-002 | Review y Retrospective | [[#20](https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04/pull/20)](https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04/pull/20) · [[#21](https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04/pull/21)](https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04/pull/21) |
| IT-003 | Retrospective | [[#26](https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04/pull/26)](https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04/pull/26) |
| IT-004 | Review y Retrospective | [[#33](https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04/pull/33)](https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04/pull/33) · [[#34](https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04/pull/34)](https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04/pull/34) |
| IT-005 | Retrospective | [[#40](https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04/pull/40)](https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04/pull/40) |
| IT-006 | Review y Retrospective | [[#44](https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04/pull/44)](https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04/pull/44) · [[#45](https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04/pull/45)](https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04/pull/45) |

### 3. Trabajo con GitFlow y Jira

Para subir mis tareas he seguido el flujo de trabajo establecido en la práctica:

1. Trabajar en una rama `feature/SCRUM-XX` creada desde `develop`.
2. Realizar el commit de la subtarea utilizando su clave de Jira y los Smart Commits (`#time`, `#comment`, `#done`).
3. Subir los cambios a GitHub mediante `git push`.
4. Incorporar los últimos cambios de `develop` a la rama del requisito con `git merge --no-ff`.
5. Crear una Pull Request hacia `develop` y fusionarla mediante **Create a merge commit**, tras su revisión.

Durante las integraciones también surgieron algunos conflictos con archivos de otros compañeros. Por ejemplo, en SCRUM-41 fue necesario revisar los archivos de `docs/actas` y corregir una Pull Request que inicialmente apuntaba a `main` en lugar de `develop`.

En total, tengo **10 Pull Requests fusionadas** relacionadas con mis tareas, además de otras dos cerradas sin fusionar.

### 4. Evidencias

#### 4.1. Pull Requests en GitHub

![Pull Requests de Jorge](PEGAR_AQUI_URL_CAPTURA_1)

*Figura 1. Pull Requests creadas por mi usuario `Tortu0`, mostrando las integraciones realizadas y su estado.*

#### 4.2. Subtareas en Jira

![Subtareas de Jorge en Jira](PEGAR_AQUI_URL_CAPTURA_2)

*Figura 2. Mis 18 subtareas de gestión Scrum asignadas en Jira, correspondientes a las reuniones de los seis sprints, todas en estado Finalizada.*

#### 4.3. Historial GitFlow

![Git Graph del proyecto](PEGAR_AQUI_URL_CAPTURA_3)

*Figura 3. Historial de ramas, commits y merges del proyecto, mostrando la integración de las ramas feature en develop.*

### 5. Conclusión

Esta práctica me ha servido para trabajar con un flujo GitFlow real, utilizar Smart Commits para relacionar GitHub con Jira y gestionar las integraciones mediante Pull Requests.

También he participado en el seguimiento de las seis iteraciones del proyecto, documentando las reuniones Scrum que tenía asignadas y coordinando mi trabajo con el resto del equipo.