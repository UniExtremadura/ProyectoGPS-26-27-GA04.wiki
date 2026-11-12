# Incidencias y lecciones aprendidas

Durante la implementación nos encontramos con tres tipos de problemas: errores al
traer `develop` a una rama, conflictos en `src/app.js` y Pull Requests dirigidos
a la rama equivocada. Aquí contamos qué pasó en cada caso, por qué y qué
hicimos al respecto.

## Resumen

| Nº | Incidencia | Historias afectadas | Gravedad | Estado |
|---|---|---|---|---|
| 1 | `develop` no existe como rama local | US-004 y US-009 | Baja | Resuelta |
| 2 | Conflicto de merge en `src/app.js` | US-004 y US-009 | Media | Resuelta |
| 3 | Segundo merge lanzado con otro a medias | US-004 y US-009 | Baja | Resuelta |
| 4 | Pull Requests dirigidos a `main` en lugar de `develop` | US-009 y otras integraciones anteriores | Alta | Corregida desde la US-010 |

## Incidencia 1: develop no existe como rama local

### Qué pasó

Al ejecutar `git merge --no-ff develop` para traer los últimos cambios a la rama
de la historia, Git respondió `merge: develop - not something we can merge` y
nos sugirió usar `origin/develop`.

### Por qué pasó

En nuestros equipos solo existían las ramas `feature/...` que habíamos
descargado con `git checkout`. La rama `develop` solo estaba en el remoto, con
el nombre `origin/develop`.

### Cómo se resolvió

Hicimos `git fetch origin` y usamos la referencia remota.

    git merge --no-ff origin/develop -m "SCRUM-13 #comment Integrados los últimos cambios de develop"

### Qué aprendimos

Conviene usar siempre `origin/develop` tras un `git fetch`. Así partimos de la
versión actualizada del remoto y no de una copia local que puede estar
desfasada.

## Incidencia 2: conflicto de merge en src/app.js

### Qué pasó

Al traer `origin/develop` a las ramas de la US-004 y de la US-009, Git avisó de
un conflicto.

    Auto-merging src/app.js
    CONFLICT (content): Merge conflict in src/app.js
    Automatic merge failed; fix conflicts and then commit the result.

### Por qué pasó

Todas las historias añaden su lógica al mismo fichero, `src/app.js`. Mientras
trabajábamos en la rama de la US-004, otro compañero integró en `develop` la
historia anterior, que también tocaba ese fichero. Con la US-009 pasó lo mismo
respecto a las historias integradas durante el sprint 4. Cuando dos ramas
cambian las mismas líneas, Git no sabe qué versión conservar. Detiene el merge y
marca el conflicto dentro del fichero con `<<<<<<<`, `=======` y `>>>>>>>`.

### Cómo se resolvió

1. Editamos `src/app.js`, quitamos las marcas de conflicto y nos quedamos con la
   versión correcta, la que reúne las funciones que ya estaban en `develop` y
   las de la historia nueva.
2. Marcamos el conflicto como resuelto con `git add src/app.js`.
3. Cerramos el merge con un commit.

        git commit -m "SCRUM-13 #comment Integrados los últimos cambios de develop tras resolver conflictos"

4. Publicamos la rama con `git push origin feature/SCRUM-13-us-004-listado-pendientes`
   y abrimos el Pull Request hacia `develop`.

Después comprobamos que la aplicación seguía funcionando, incluidas las
historias anteriores.

### Qué aprendimos

Meter la lógica de varias historias en un solo fichero hace casi inevitables los
conflictos cuando se trabaja en ramas paralelas. Para evitarlo en el futuro
vamos a dividir el código en módulos, uno por funcionalidad, a traer `develop`
a nuestras ramas con más frecuencia y a coordinar por turnos las historias que
tocan el mismo fichero.

## Incidencia 3: segundo merge con otro merge a medias

### Qué pasó

Después del conflicto volvimos a lanzar el mismo `git merge` y Git lo rechazó.

    error: Merging is not possible because you have unmerged files.
    fatal: You have not concluded your merge (MERGE_HEAD exists).

Nos pasó en las dos ramas, la de la US-004 y la de la US-009.

### Por qué pasó

Un merge con conflictos no termina solo. Hasta que se resuelve el fichero y se
hace el commit, Git mantiene el estado `MERGE_HEAD` y no admite otro merge.
Entendimos el error como un fallo del comando cuando en realidad lo que faltaba
era cerrar el merge anterior.

### Cómo se resolvió

No hay que repetir el merge. Hay que resolver, añadir y confirmar.

    git add src/app.js
    git commit -m "SCRUM-18 #comment Integrados los ultimos cambios de develop tras resolver conflictos"
    git push origin feature/SCRUM-18-us-009-cancelar-solicitud

Con ese commit desaparece el estado `MERGE_HEAD` y el push se acepta.

### Qué aprendimos

Ante un conflicto el orden es siempre el mismo: editar, `git add`, `git commit`
y `git push`. Si tenemos dudas sobre el estado, `git status` nos dice si hay un
merge en curso.

## Incidencia 4: Pull Requests dirigidos a main

### Qué pasó

Al abrir el Pull Request de la US-009 elegimos `main` como base en lugar de
`develop`, y el PR se aprobó y se fusionó. Al revisar el historial de `main`
vimos que en integraciones anteriores, por ejemplo la de la US-008, había pasado
lo mismo. Según el procedimiento, `main` solo debe recibir el código de
`develop` al cerrar cada sprint.

### Por qué pasó

El botón *New pull request* de GitHub propone `main` como base por defecto, y la
protección de ramas no lo evitó. Exige que alguien apruebe el PR, pero no
comprueba que el destino sea el correcto. Quien revisó se fijó en el código y no
en la rama de destino.

### Cómo se resolvió en la US-009

1. Deshicimos el merge en `main`. Desde el Pull Request ya fusionado pulsamos
   *Revert*, que genera un nuevo Pull Request con base `main`. Lo aprobamos y lo
   fusionamos, y `main` se quedó sin el código de la US-009.
2. Integramos el código donde corresponde. Seguía intacto en
   `feature/SCRUM-18-us-009-cancelar-solicitud`, así que abrimos un Pull Request
   con base `develop` y compare esa rama, y lo aprobamos y fusionamos con
   *Create a merge commit*.

El historial de `main` conserva los commits originales y los de la reversión.
Git no borra el pasado. El revert añade un commit que deshace los cambios, así
que el rastro del error se ve en el historial pero los ficheros ya no están en
`main`.

### Qué decidimos sobre las integraciones anteriores

No revertimos las anteriores a la US-009. Habría que deshacer una cadena de
merges entrelazados, con mucho riesgo de nuevos conflictos, y el código de
`main` y de `develop` era el mismo, así que no afectaba al funcionamiento.
Acordamos corregir el procedimiento a partir de la US-010.

### Riesgo pendiente al integrar develop en main

Como en `main` revertimos la US-009, Git considera ese cambio ya deshecho. En la
integración final de `develop` en `main` puede ocurrir que el código de la
US-009 no llegue a `main`, aunque esté en `develop`. Si pasa, se arregla
revirtiendo el revert con un commit nuevo. Esta comprobación aparece en la
página de estado final.

### Qué aprendimos y qué medida adoptamos

Desde la US-010, antes de crear un Pull Request comprobamos que el desplegable
de la izquierda, el de la base, dice `develop`. Además, quien revisa mira
también la rama de destino antes de aprobar. Como mejora futura, se podría
cambiar la rama por defecto del repositorio a `develop` para que GitHub la
proponga como base.

## Conclusión

Las incidencias 1 a 3 son errores de uso de Git que se resuelven con un flujo
fijo: `fetch`, merge con `origin/develop`, resolver, `add`, `commit` y `push`. La
incidencia 4 es un problema de proceso. La protección de ramas obliga a revisar,
pero la revisión también tiene que incluir la rama de destino. En ningún caso
perdimos código ni historial.