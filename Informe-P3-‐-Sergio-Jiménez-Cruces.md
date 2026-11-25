# Informe individual de la Práctica 3: Sergio Jiménez Cruces

Rol en el equipo: Scrum Master
Grupo: GA04, proyecto Centinela

## 1. Mi papel en esta práctica

Como Scrum Master no implementé ninguna historia de usuario. Mi trabajo fue la
gestión de los sprints: redacté y subí al repositorio las actas de todos los
sprint planning, del inicio de proyecto y de las sprint review de los sprints
impares. También participé como segundo asistente en algunas retrospectivas.

## 2. Tareas en las que hice el commit

En cada tarea de gestión hay dos subtareas, una por asistente a la reunión.
Yo hice el commit del acta en estas:

| Tarea | Acta | Sprint | Tiempo |
|---|---|---|---|
| SCRUM-25 | Inicio de proyecto | Inicio | 1 h 30 min |
| SCRUM-24 | Sprint planning | IT-001 | 1 h 30 min |
| SCRUM-26 | Sprint review | IT-001 | 1 h 15 min |
| SCRUM-28 | Sprint planning | IT-002 | 1 h 30 min |
| SCRUM-31 | Sprint planning | IT-003 | 1 h 30 min |
| SCRUM-32 | Sprint review | IT-003 | 1 h 15 min |
| SCRUM-34 | Sprint planning | IT-004 | 1 h 30 min |
| SCRUM-37 | Sprint planning | IT-005 | 1 h 30 min |
| SCRUM-38 | Sprint review | IT-005 | 1 h 15 min |
| SCRUM-40 | Sprint planning | IT-006 | 1 h 30 min |

En total fueron 14 h 15 min en commits. El reparto de las actas lo acordamos en
el equipo: yo hago todos los planning y las review de los sprints impares, y
Jorge hace las review de los sprints pares y todas las retrospectivas.

Cada commit tiene este formato, con la clave de mi subtarea:

    SCRUM-XX #time 1h 30m #comment Redactada el acta del Sprint Planning IT-001 #done

## 3. Tareas en las que fui segundo asistente

En las retrospectivas, el commit del acta lo hace Jorge. Yo participé como
segundo asistente en [CONFIRMAR: lista de retrospectivas]. En esos casos no hice
commit. Registré a mano 1 h de mi tiempo en mi subtarea de Jira y la pasé a DONE.

## 4. Cómo seguí el flujo de trabajo

Con cada acta seguí los mismos pasos. Pasaba mi subtarea a En curso, me
situaba en la rama de la tarea, subía el acta a `docs/actas/` y hacía un único
commit y un único push con el smart commit. Después traía `origin/develop` a la
rama con `git merge --no-ff`, y abría un Pull Request hacia `develop` para que
otro compañero lo aprobara y se fusionara con *Create a merge commit*. En el
inicio de proyecto el Pull Request lo aprobó Alfonso.

## 5. Problemas que tuve

Algunos de los commits mal hechos son cosa mia, aunque al final se hicieron correctamente, no hay forma de eliminar los erroneos por lo que hemos estado probando.