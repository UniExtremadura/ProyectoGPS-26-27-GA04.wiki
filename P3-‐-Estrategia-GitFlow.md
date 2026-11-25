# Estrategia GitFlow

## 1. Modelo de ramas

| Rama | Para qué sirve | Quién escribe en ella |
|---|---|---|
| `main` | Guarda el código final de cada versión y solo recibe merges de `develop` | Nadie directamente, está protegida |
| `develop` | Reúne todos los requisitos terminados | Nadie directamente, está protegida |
| `feature/SCRUM-XX-...` | Una rama por cada historia de usuario o tarea de gestión | Los desarrolladores asignados |

## 2. Configuración previa

Antes de hacer ningún commit, los cinco miembros del equipo ejecutamos en
nuestro repositorio local dos comandos.

- `git config merge.ff false` obliga a que todos los merges se hagan con
  `--no-ff` y dejen su propio commit.
- `git config user.email` sirve para comprobar que el correo de Git es el mismo
  que el de nuestra cuenta de Jira. Si no coincide, los smart commits no
  actúan sobre la tarea.

También instalamos la aplicación GitHub for Jira y conectamos la organización
UniExtremadura. Gracias a eso, las ramas, los commits y los Pull Requests
aparecen en el panel de desarrollo de cada incidencia.

## 3. Creación de las ramas

Creamos cada rama desde Jira para que quedara vinculada a la incidencia desde el
principio.

1. Abrimos la historia de usuario, por ejemplo SCRUM-13.
2. En el panel de desarrollo pulsamos *Crear rama*.
3. Elegimos el repositorio del grupo y como origen la rama `develop`, nunca
   `main`.
4. Escribimos el nombre con el prefijo `feature/`, la clave de Jira y una
   descripción corta, como `feature/SCRUM-13-us-004-listado-pendientes`.

Después cada desarrollador se traía la rama a su copia local con `git fetch` y
`git checkout`.

## 4. Desarrollo de una historia

Cada historia tiene dos subtareas, frontend y backend, y cada una con su propia
clave de Jira. Con cada subtarea seguimos siempre los mismos pasos.

1. Pasar la historia y la subtarea a *En curso* en Jira antes de tocar código.
2. Situarse en la rama y actualizarla con `git pull`.
3. Implementar y probar lo que describe la subtarea.
4. Hacer un único commit con el smart commit y un único push.
5. Comprobar en Jira que la subtarea queda en DONE, con el tiempo y el
   comentario registrados.

### Formato del smart commit

Todo va en una sola línea. Primero la clave de la subtarea, luego `#time`,
`#comment` y, si la tarea está terminada, la transición.

    SCRUM-93 #time 2h #comment Implementada vista almacen.html con tabla de solicitudes pendientes #done
    SCRUM-94 #time 2h 30m #comment Implementada funcion obtenerSolicitudesPendientes ordenada por llegada FIFO #done

Reglas que respetamos:

- Cada commit lleva solo la clave de su subtarea. La historia padre queda
  vinculada por el nombre de la rama y se cierra en el commit de merge.
- El tiempo de `#time` coincide con la estimación de la subtarea.
- La transición `#done` funcionó bien en nuestro flujo de trabajo, así que no
  hizo falta probar otros nombres.

### Coordinación entre varios recursos

Solo la US-002 tuvo dos desarrolladores distintos, Elena en el frontend y
Alfonso en el backend. No trabajaron a la vez. Elena hizo su commit y su push,
avisó a Alfonso y solo entonces él hizo `git pull` en la misma rama y publicó el
suyo.

## 5. Integración de una historia en develop

Cuando todas las subtareas están en DONE, la rama se integra en `develop` en dos
pasos, siempre en este orden.

### Paso 1: traer develop a la rama de la historia

    git checkout feature/SCRUM-13-us-004-listado-pendientes
    git pull origin feature/SCRUM-13-us-004-listado-pendientes
    git merge --no-ff origin/develop -m "SCRUM-13 #comment Integrados los últimos cambios de develop"
    git push origin feature/SCRUM-13-us-004-listado-pendientes

Si mientras tanto se había integrado otra historia, este paso trae sus cambios y
puede dar conflictos. Los resolvemos en la propia rama antes de publicar, como
contamos en la página de incidencias. Si `develop` no ha cambiado, Git responde
*Already up to date*, que también es correcto.

### Paso 2: llevar la rama a develop con un Pull Request

1. En GitHub abrimos un Pull Request con base `develop` y compare
   `feature/SCRUM-XX-...`.
2. Otro integrante del equipo revisa los cambios y pulsa *Approve*.
3. Fusionamos con la opción *Create a merge commit*, que equivale a `--no-ff`.
   No usamos nunca *Squash* ni *Rebase*.
4. Como mensaje del commit de merge ponemos
   `SCRUM-XX #comment Requisito integrado en develop #done`, que cierra la
   historia en Jira.

La norma era no poner `#time` en los commits de merge, porque duplicaría el
tiempo que ya registran las subtareas. En algunos merges se incluyó por error.

## 6. Protección de main y develop

Activamos reglas de protección en las dos ramas. Nadie puede hacer push directo.
Todo cambio llega mediante un Pull Request que necesita la aprobación de al
menos otro miembro del grupo. Así nos aseguramos de que cada integración la
revisa una segunda persona.

## 7. Tareas de gestión

Las tareas de gestión, es decir, el inicio de proyecto y el planning, la review
y la retrospectiva de cada sprint, siguieron el mismo flujo que una historia,
con su rama y su Pull Request a `develop`. Hubo tres particularidades.

- Cada tarea tiene dos subtareas, una por cada asistente a la reunión.
- Solo quien tiene el commit sube el acta a la carpeta `docs/actas/`, con su
  smart commit.
- El otro asistente no hace commit. Registra su tiempo a mano en Jira y pasa su
  subtarea a DONE.

## 8. Cierre de cada sprint y versión final

Al acabar los requisitos de un sprint, `develop` se integra en `main` con un
Pull Request aprobado y *Create a merge commit*, con el mensaje
`Versión final del sprint IT-00X: todos los requisitos integrados`. Los sprints
se mantienen abiertos en Jira para que sigan visibles. Al terminar el sprint 6,
`develop` contiene las catorce historias y las actas de gestión, y se hace la
integración final en `main`.

Para comprobar que cada integración dejó su propio commit de merge usamos este
comando.

    git log --graph --oneline --all

## 9. Comprobaciones aplicadas

- Cada rama se creó desde Jira a partir de `develop`.
- Cada commit de subtarea empieza por su clave de Jira y aparece en la
  incidencia correspondiente.
- Cada subtarea tiene tiempo y comentario registrados y está en DONE.
- Cada desarrollador hizo un único commit y push por subtarea.
- Todos los merges se hicieron con `--no-ff`, usando *Create a merge commit*.
- `main` y `develop` están protegidas y exigen un Pull Request aprobado.
- No llegamos a configurar la compilación de `main` en un sistema de integración continua, así que esa comprobación queda pendiente.