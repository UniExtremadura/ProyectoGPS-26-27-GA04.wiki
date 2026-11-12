# Incidencias y lecciones aprendidas

Durante la implementación aparecieron tres tipos de incidencias: errores al
traer `develop` a una rama, conflictos en `src/app.js` y Pull Requests dirigidos
a la rama equivocada. Se documentan aquí con su causa, su resolución y lo que
cambiamos a raíz de ellas.

## Resumen

| Nº | Incidencia | Historias afectadas | Gravedad | Estado |
|---|---|---|---|---|
| 1 | `develop` no existe como rama local | US-004, US-009 | Baja | Resuelta |
| 2 | Conflicto de merge en `src/app.js` | US-004, US-009 | Media | Resuelta |
| 3 | Intento de nuevo merge con uno a medias | US-004, US-009 | Baja | Resuelta |
| 4 | Pull Requests dirigidos a `main` en lugar de `develop` | US-009 y otras integraciones anteriores | Alta | Corregida desde la US-010 |

## Incidencia 1: `develop` no es una rama local

**Qué pasó.** Al ejecutar `git merge --no-ff develop` para traer los últimos
cambios a la rama de la historia, Git respondió
`merge: develop - not something we can merge` y sugirió `origin/develop`.

**Causa.** En los equipos locales solo existían las ramas `feature/...` que se
habían descargado con `git checkout`. La rama `develop` solo existía en el
remoto, con el nombre `origin/develop`.

**Resolución.** Se hizo `git fetch origin` y se usó la referencia remota:

    git merge --no-ff origin/develop -m "SCRUM-13 #comment Integrados los últimos cambios de develop"

**Lección.** Usar siempre `origin/develop` en el paso de traer `develop` a la
rama, después de un `git fetch`. Así se parte de la versión actualizada del
remoto y no de una copia local que puede estar obsoleta.

## Incidencia 2: conflicto de merge en `src/app.js`

**Qué pasó.** Al traer `origin/develop` a las ramas de la US-004
(`feature/SCRUM-13-us-004-listado-pendientes`) y de la US-009
(`feature/SCRUM-18-us-009-cancelar-solicitud`), Git informó:

    Auto-merging src/app.js
    CONFLICT (content): Merge conflict in src/app.js
    Automatic merge failed; fix conflicts and then commit the result.

**Causa.** Todas las historias añaden su lógica al mismo fichero, `src/app.js`.
Mientras se trabajaba en la rama de la US-004, otro compañero integró en
`develop` la historia anterior (US-003), que también modificaba ese fichero. Lo
mismo ocurrió con la US-009 respecto a las historias integradas durante el
sprint 4. Git no puede decidir qué versión conservar cuando dos ramas cambian las
mismas líneas, así que detiene el merge y marca el conflicto en el fichero con
`<<<<<<<`, `=======` y `>>>>>>>`.

**Resolución.**

1. Se editó `src/app.js` para eliminar las marcas de conflicto y conservar la
   versión correcta, que reúne las funciones ya integradas en `develop` y las de
   la historia nueva.
2. Se marcó el conflicto como resuelto con `git add src/app.js`.
3. Se cerró el merge con un commit:

       git commit -m "SCRUM-13 #comment Integrados los últimos cambios de develop tras resolver conflictos"

4. Se publicó la rama con `git push origin feature/SCRUM-13-us-004-listado-pendientes`
   y se abrió el Pull Request hacia `develop`.

Tras resolver el conflicto se comprobó que la aplicación seguía funcionando,
incluidas las historias anteriores, tal como exige el procedimiento.

**Lección.** Concentrar la lógica de varias historias en un único fichero
(`app.js`) hace casi inevitables los conflictos cuando se trabaja en ramas
paralelas. Para evitarlos en el futuro:

- Dividir el código en módulos por funcionalidad, un fichero por historia.
- Traer `develop` a la rama con más frecuencia, no solo al final.
- Coordinar por turnos las historias que tocan el mismo fichero.

## Incidencia 3: segundo merge con un merge a medias

**Qué pasó.** Tras el conflicto, se volvió a lanzar el mismo `git merge`, y Git
rechazó el comando:

    error: Merging is not possible because you have unmerged files.
    fatal: You have not concluded your merge (MERGE_HEAD exists).

Ocurrió en las dos ramas (US-004 y US-009).

**Causa.** Un merge con conflictos no termina por sí solo. Hasta que se resuelve
el fichero y se hace el commit, Git mantiene el estado `MERGE_HEAD` y no admite
otro merge. Se interpretó el error como un fallo del comando cuando en realidad
faltaba cerrar el anterior.

**Resolución.** No repetir el merge: resolver, añadir y confirmar.

    git add src/app.js
    git commit -m "SCRUM-18 #comment Integrados los ultimos cambios de develop tras resolver conflictos"
    git push origin feature/SCRUM-18-us-009-cancelar-solicitud

Con ese commit el estado `MERGE_HEAD` desaparece y el push se acepta.

**Lección.** Ante un conflicto, el orden es siempre el mismo: editar, `git add`,
`git commit`, `git push`. Si hay dudas sobre el estado, `git status` indica si
hay un merge en curso.

## Incidencia 4: Pull Requests dirigidos a `main`

**Qué pasó.** Al abrir el Pull Request de la US-009, la rama base elegida fue
`main` en lugar de `develop`, y el PR se aprobó y se fusionó. Al revisar el
historial de `main` se vio que en integraciones anteriores (por ejemplo la de la
US-008) había ocurrido lo mismo. Según el procedimiento, `main` solo debe recibir
el código de `develop` al cerrar cada sprint.

**Causa.** El botón *New pull request* de GitHub propone `main` como base por
defecto, y la protección de ramas no lo impidió: exige que alguien apruebe el
PR, pero no comprueba que el destino sea el correcto. El revisor aprobó
centrándose en el código y no en la rama de destino.

**Resolución para la US-009.**

1. **Deshacer el merge en `main`.** Desde el Pull Request ya fusionado se pulsó
   *Revert*, lo que genera un nuevo Pull Request (`Revert "..."`) con base
   `main`. Se aprobó y se fusionó, y `main` quedó sin el código de la US-009.
2. **Integrar donde corresponde.** El código seguía íntegro en
   `feature/SCRUM-18-us-009-cancelar-solicitud`, así que se abrió un nuevo Pull
   Request con **base `develop`** y **compare `feature/SCRUM-18-...`**, que se
   aprobó y se fusionó con *Create a merge commit*.

El historial de `main` conserva los commits originales y los de la reversión.
Git no borra el pasado: el revert añade un commit que deshace los cambios, de
modo que el rastro del error queda visible en el historial pero los ficheros ya
no están en `main`.

**Decisión sobre las integraciones anteriores.** No se revirtieron las
anteriores a la US-009. Hacerlo habría exigido deshacer una cadena de merges
entrelazados con riesgo alto de nuevos conflictos, y el código de `main` y
`develop` era el mismo, por lo que no afectaba al funcionamiento. Se acordó
corregir el procedimiento desde la US-010 en adelante.

**Riesgo pendiente al integrar `develop` en `main`.** Al haber revertido en
`main` la US-009, Git considera ese cambio ya deshecho. Al hacer la integración
final de `develop` en `main`, el código de la US-009 puede no llegar a `main`
aunque esté en `develop`. Si ocurre, se soluciona *revirtiendo el revert* con un
nuevo commit. Esta comprobación está recogida en
[Estado final y conclusiones](P3---Estado-final-y-conclusiones).

**Lección y medida adoptada.** Desde la US-010, antes de crear un Pull Request
se comprueba que el desplegable de la izquierda (**base**) dice `develop`, y el
revisor verifica también la rama de destino antes de aprobar. Como mejora
futura, se podría cambiar la rama por defecto del repositorio a `develop` para
que GitHub la proponga como base.

## Conclusión sobre las incidencias

Las incidencias 1 a 3 son errores de uso de Git que se resuelven con un flujo
fijo: `fetch`, merge con `origin/develop`, resolver, `add`, `commit`, `push`. La
incidencia 4 es de proceso: la protección de ramas obliga a revisar, pero la
revisión debe incluir también la rama de destino. En ningún caso se perdió
código ni historial.