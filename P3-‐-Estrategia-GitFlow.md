# Estrategia GitFlow

## 1. Modelo de ramas

| Rama | Función | Quién escribe en ella |
|---|---|---|
| `main` | Código final de cada versión. Solo recibe merges de `develop`. | Nadie directamente (protegida) |
| `develop` | Integración de todos los requisitos terminados. | Nadie directamente (protegida) |
| `feature/SCRUM-XX-...` | Una rama por historia de usuario o tarea de gestión. | Los desarrolladores asignados |

```mermaid
gitGraph
   commit id: "main"
   branch develop
   commit id: "develop"
   branch feature/SCRUM-13
   commit id: "SCRUM-93 (S1)"
   commit id: "SCRUM-94 (S2)"
   merge develop id: "1. traer develop (--no-ff)"
   checkout develop
   merge feature/SCRUM-13 id: "2. PR a develop (--no-ff)"
   checkout main
   merge develop id: "3. develop a main (--no-ff)"
```

## 2. Configuración previa

Antes de hacer ningún commit, los cinco miembros ejecutaron en su repositorio local:

- `git config merge.ff false`: obliga a que todos los merges se hagan con
  `--no-ff` y dejen su propio commit.
- `git config user.email`: se comprobó que el correo de Git coincide con el de
  la cuenta de Jira. Si no coincide, los smart commits no actúan sobre la tarea.

Además se instaló la app **GitHub for Jira** y se conectó la organización
UniExtremadura, de modo que ramas, commits y Pull Requests aparecen en el panel
de desarrollo de cada incidencia.

## 3. Creación de las ramas

Cada rama se crea **desde Jira**, para que quede vinculada a la incidencia desde
el primer momento:

1. Se abre la historia de usuario (por ejemplo, SCRUM-13).
2. En el panel *Desarrollo* se pulsa *Crear rama*.
3. Se elige el repositorio del grupo y como origen **`develop`**, nunca `main`.
4. Se escribe el nombre con el prefijo `feature/`, la clave de Jira y una
   descripción corta: `feature/SCRUM-13-us-004-listado-pendientes`.

Cada desarrollador se trae la rama a su copia local con `git fetch` y
`git checkout`.

## 4. Desarrollo de una historia

Cada historia tiene dos subtareas (frontend y backend), con su propia clave de
Jira. Para cada subtarea se siguió siempre la misma secuencia:

1. Pasar la historia y la subtarea a **En curso** en Jira antes de tocar código.
2. Situarse en la rama y actualizarla con `git pull`.
3. Implementar y probar lo descrito en la subtarea.
4. Hacer **un único commit** con el smart commit de la subtarea y **un único
   push**.
5. Comprobar en Jira que la subtarea queda en **DONE**, con el tiempo y el
   comentario registrados.

### Formato del smart commit

Todo en una línea: clave de la subtarea, `#time`, `#comment` y, si la tarea
está terminada, la transición.

    SCRUM-93 #time 2h #comment Implementada vista almacen.html con tabla de solicitudes pendientes #done
    SCRUM-94 #time 2h 30m #comment Implementada funcion obtenerSolicitudesPendientes ordenada por llegada FIFO #done

Reglas que se respetaron:

- Cada commit lleva solo la clave de su subtarea. La historia padre queda
  vinculada por el nombre de la rama y se cierra en el commit de merge.
- El tiempo imputado en `#time` coincide con la estimación de la subtarea.
- La transición `#done` funcionó correctamente en nuestro flujo de trabajo, por
  lo que no hizo falta usar ningún otro nombre de transición.

### Coordinación entre varios recursos

Solo la US-002 tuvo dos desarrolladores distintos (Elena en frontend y Alfonso
en backend). Trabajaron por turnos y no a la vez: Elena hizo su commit y su
push, avisó a Alfonso, y solo entonces él hizo `git pull` en la misma rama
y publicó el suyo.

## 5. Integración de una historia en `develop`

Cuando todas las subtareas están en DONE, la rama se integra en `develop` en dos
pasos y siempre en este orden:

**Paso 1: traer `develop` a la rama de la historia.**

    git checkout feature/SCRUM-13-us-004-listado-pendientes
    git pull origin feature/SCRUM-13-us-004-listado-pendientes
    git merge --no-ff origin/develop -m "SCRUM-13 #comment Integrados los últimos cambios de develop"
    git push origin feature/SCRUM-13-us-004-listado-pendientes

Si otra historia se había integrado mientras tanto, este paso trae sus cambios y
puede producir conflictos, que se resuelven en la propia rama antes de publicar
(ver [Incidencias](P3---Incidencias-y-lecciones-aprendidas)). Si `develop` no ha
cambiado, Git indica *Already up to date*, lo cual es correcto.

**Paso 2: llevar la rama a `develop` con un Pull Request.**

1. En GitHub se abre un Pull Request con `base: develop` y
   `compare: feature/SCRUM-XX-...`.
2. Otro integrante del equipo revisa los cambios y pulsa **Approve**.
3. Se fusiona con la opción **Create a merge commit**, que equivale a
   `--no-ff`. No se usó nunca *Squash* ni *Rebase*.
4. El mensaje del commit de merge es
   `SCRUM-XX #comment Requisito integrado en develop #done`, que cierra la
   historia en Jira.

Los commits de merge **no llevan `#time`**, porque duplicarían el tiempo ya
registrado en las subtareas.

## 6. Protección de `main` y `develop` (punto opcional)

Se activaron reglas de protección en ambas ramas. Ningún integrante puede hacer
push directo: todo cambio llega mediante Pull Request y requiere la aprobación
de al menos otro miembro del grupo. Esto garantiza que cada integración haya
sido revisada por una segunda persona.

## 7. Tareas de gestión (MGT)

Las tareas de gestión (inicio de proyecto, planning, review y retrospectiva de
cada sprint) siguieron el mismo flujo que una historia, con rama propia y
Pull Request a `develop`, pero con estas particularidades:

- Cada MGT tiene **dos subtareas**, una por asistente a la reunión.
- Solo quien tiene el commit sube el acta (`docs/actas/*.md`) a GitHub, con su
  smart commit.
- El segundo asistente no hace commit: registra manualmente su tiempo en Jira
  (*Registrar trabajo*) y pasa su subtarea a DONE.

## 8. Cierre de cada sprint y versión final

Al terminar los requisitos de un sprint, `develop` se integra en `main` con un
Pull Request aprobado y *Create a merge commit*, con el mensaje
`Versión final del sprint IT-00X: todos los requisitos integrados`. Los sprints
se mantienen abiertos en Jira para que sigan visibles. Al terminar el sprint 6,
`develop` contiene las catorce historias y las actas de gestión, y se hace la
integración final en `main`.

Para comprobar que cada integración dejó su propio commit de merge se usó:

    git log --graph --oneline --all

## 9. Lista de comprobación aplicada

- [x] Cada rama se creó desde Jira a partir de `develop`.
- [x] Cada commit de subtarea empieza por su clave de Jira y aparece en la
      incidencia correspondiente.
- [x] Cada subtarea tiene tiempo y comentario registrados y está en DONE.
- [x] Cada desarrollador hizo un único commit y push por subtarea.
- [x] Todos los merges se hicieron con `--no-ff` (*Create a merge commit*).
- [x] `main` y `develop` están protegidas y exigen un Pull Request aprobado.
- [x] La compilación de `main` está configurada en el CI.