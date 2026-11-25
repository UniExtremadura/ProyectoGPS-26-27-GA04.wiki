
# Práctica 3 — Implementación e Integración con GitFlow, GitHub y Jira Software (Informe Individual)

## 1. Datos Generales, Rol en el Equipo y Alcance

Este informe recoge mi contribución individual al desarrollo, integración y seguimiento del proyecto **Centinela** (sistema de gestión de inventario y solicitudes de repuestos industriales) durante la **Práctica 3**, aplicando la metodología **Scrum**, el flujo de trabajo **GitFlow** sobre GitHub y la trazabilidad con **Jira Software**.

| Concepto | Detalle |
| :--- | :--- |
| **Alumna** | Elena Cancho González |
| **Usuario GitHub / Jira** | `elenacanchog` / `Elena Cancho González` |
| **Repositorio compartido** | https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04 |
| **Proyecto en Jira Software** | `GA04-GPS26` (Clave de incidencias: `SCRUM`) |
| **Rol asignado (Práctica 1)** | Encargada de **DevOps** |
| **Alcance individual completado** | **4 Historias de Usuario** (7 subtareas de desarrollo), **3 subtareas de Sprint Review** y **10 Pull Requests** (propias y revisadas) |
| **Tiempo total registrado en Jira** | **19 h 30 min** (`15 h 45 min` de desarrollo + `3 h 45 min` de gestión) |

### Contextualización del Rol (DevOps) y Participación en Ceremonias (`MGT`)

En la organización inicial del equipo definida en la Práctica 1 asumí el rol de responsable de **DevOps**. Durante la ejecución de esta Práctica 3, donde el foco principal recae en la implementación iterativa de requisitos sobre GitFlow, dicho perfil se tradujo en velar por la correcta estructura de ramas (`main`, `develop` y `feature/`), la resolución limpia de conflictos en las integraciones, el cumplimiento de la política de *merges* sin *fast-forward* (`--no-ff`) y la revisión de *Pull Requests* bajo protección de ramas, asumiendo además el desarrollo completo de las funcionalidades asignadas en el reparto equitativo del *Backlog*.

Respecto a las tareas de gestión (`MGT` — *Sprint Planning*, *Sprint Review* y *Sprint Retrospective*), todo el equipo participó de forma conjunta en las sesiones de seguimiento de cada iteración. No obstante, para evitar conflictos de edición y mantener un historial limpio en el repositorio compartido, la creación de ramas y *commits* de las actas en formato Markdown fue centralizada por **Sergio Jiménez** y **Jorge Acedo**, mientras que mi participación formal quedó registrada en Jira mediante la imputación manual de tiempo y cierre de las subtareas de *Sprint Review* correspondientes (`SCRUM-57`, `SCRUM-72` y `SCRUM-84`).

---

## 2. Configuración del Entorno e Integración Jira + GitHub

Para garantizar la trazabilidad completa entre la gestión del proyecto en Jira y el código fuente en GitHub, se aplicaron las siguientes configuraciones y normas de trabajo:

1. **Integración bidireccional (`GitHub for Jira`):** El repositorio `UniExtremadura/ProyectoGPS-26-27-GA04` se vinculó con el espacio `GA04-GPS26` de Jira. Gracias a incluir siempre la clave `SCRUM-XX` en el nombre de las ramas, los mensajes de *commit* y los títulos de las *Pull Requests*, cada historia y subtarea en Jira muestra automáticamente el estado de su desarrollo asociado.
2. **Política de fusión sin *fast-forward* (`--no-ff`):** Se configuró Git localmente (`git config merge.ff false`) y se empleó exclusivamente la opción **`Create a merge commit`** en las *Pull Requests* de GitHub, asegurando que cada integración dejara su propio nodo de *merge* explícito en el grafo histórico del repositorio.
3. **Protección de ramas (`main` y `develop`) y revisión por pares:** Ambas ramas principales se configuraron con reglas de protección que impiden *pushes* directos y exigen abrir una *Pull Request* aprobada (*Approved*) por al menos otro miembro del equipo antes de poder fusionar cambios.
4. **Gestión de *Smart Commits* y sincronización de correo electrónico:** Todos los *commits* de subtareas se redactaron siguiendo la sintaxis de *Smart Commits* en una sola línea (`<CLAVE-SUBTAREA> #time Xh Ym #comment <Descripción> #done`).
   * *Nota técnica sobre la sincronización:* En mi entorno local mantuve mi dirección de correo electrónico personal configurada previamente en Git (distinta de la cuenta institucional `@alumnos.unex.es` utilizada en Atlassian/Jira). Como consecuencia, la aplicación *GitHub for Jira* enlazó correctamente todas las ramas, *commits* y *Pull Requests* a sus tarjetas mediante la clave `SCRUM-XX`, pero el procesamiento automático de los comandos `#time` y `#done` no se disparó por la diferencia de correo, por lo que realicé el registro de horas trabajadas y la transición a estado **Finalizada (`Done`)** directamente en cada subtarea de Jira tras efectuar cada `git push`.

---

## 3. Flujo de Trabajo GitFlow Aplicado

En cada una de las iteraciones (*Sprints* 1 a 6) se siguió de forma sistemática la siguiente secuencia de trabajo:

1. **Creación de rama de característica desde `develop`:** Al iniciar cada Historia de Usuario se creó su rama dedicada partiendo siempre de `develop` con el formato `feature/SCRUM-XX-us-YYY-descripcion`.
2. **Desarrollo atómico por subtarea:** Cada Historia de Usuario se dividió en dos subtareas técnicas: **S1 (Frontend — interfaz HTML/CSS)** y **S2 (Backend — lógica de negocio y persistencia en `localStorage`)**. Tras implementar y verificar cada parte en local, se realizó un único *commit* atómico identificado con la clave de la subtarea.
3. **Coordinación secuencial entre desarrolladores:** En las historias compartidas entre dos integrantes (como `SCRUM-11` / `US-002`, desarrollada junto a Alfonso Canal), se trabajó por turnos estrictos sobre la misma rama (`git push` de S1 antes de ejecutar `git pull` para iniciar S2), evitando colisiones.
4. **Integración en dos pasos hacia `develop` (`--no-ff`):**
   * *Paso 1:* Actualización de la rama de característica trayendo los últimos cambios de `develop` mediante `git merge --no-ff develop`, resolviendo localmente los conflictos surgidos en ficheros compartidos (`src/app.js`, `src/almacen.html`, `src/catalogo.html`) antes de subir la rama.
   * *Paso 2:* Apertura de *Pull Request* hacia `develop`, revisión y aprobación por un compañero y fusión mediante *Create a merge commit*.
5. **Control de incidencias en el flujo (Reversión en `main`):** Durante el cierre del Sprint 4 (`SCRUM-18` / `US-009`), la *Pull Request* `#29` apuntó por error hacia `main` en lugar de `develop`. Para respetar estrictamente el modelo GitFlow —donde `main` solo recibe versiones completas de iteración desde `develop`—, se procedió inmediatamente a revertir dicho *merge* mediante la **PR `#30`** y a canalizar correctamente la integración hacia `develop` a través de la **PR `#31`**.

---

## 4. Desglose Detallado de Tareas, Subtareas y Commits Desarrollados

### 4.1. Tabla Resumen de Trazabilidad Individual

| Sprint | Historia / Tarea Padre | Subtarea Jira | Tipo / Rol | Tiempo | Rama GitFlow | Hash Commit | PR Asociada |
| :---: | :--- | :--- | :--- | :---: | :--- | :---: | :---: |
| **IT-001** | `SCRUM-11` (`US-002`) | `SCRUM-46` | Frontend (`S1`) | `3h 45m` | `feature/SCRUM-11-us-002-solicitar-pieza` | `ccefb45` | **PR `#11`** *(Aprobada)* |
| **IT-002** | `SCRUM-13` (`US-004`) | `SCRUM-93` | Frontend (`S1`) | `2h 00m` | `feature/SCRUM-13-us-004-listado-pendientes` | `e539185` | **PR `#18`** *(Merged)* |
| **IT-002** | `SCRUM-13` (`US-004`) | `SCRUM-94` | Backend (`S2`) | `2h 30m` | `feature/SCRUM-13-us-004-listado-pendientes` | `b654a76` | **PR `#18`** *(Merged)* |
| **IT-002** | `SCRUM-29` (`MGT`) | `SCRUM-57` | *Sprint Review* | `1h 15m` | Gestión / Seguimiento en Jira | — | — |
| **IT-004** | `SCRUM-18` (`US-009`) | `SCRUM-103` | Frontend (`S1`) | `2h 00m` | `feature/SCRUM-18-us-009-cancelar-solicitud` | `e71924f` | **PR `#29` / `#30` / `#31`** |
| **IT-004** | `SCRUM-18` (`US-009`) | `SCRUM-104` | Backend (`S2`) | `2h 30m` | `feature/SCRUM-18-us-009-cancelar-solicitud` | `3070a1d` | **PR `#29` / `#30` / `#31`** |
| **IT-004** | `SCRUM-35` (`MGT`) | `SCRUM-72` | *Sprint Review* | `1h 15m` | Gestión / Seguimiento en Jira | — | — |
| **IT-005** | `SCRUM-21` (`US-012`) | `SCRUM-109` | Frontend (`S1`) | `1h 30m` | `feature/SCRUM-21-us-012-ordenar-stock` | `5fff73c` | **PR `#37`** *(Merged)* |
| **IT-005** | `SCRUM-21` (`US-012`) | `SCRUM-110` | Backend (`S2`) | `1h 30m` | `feature/SCRUM-21-us-012-ordenar-stock` | `c999471` | **PR `#37`** *(Merged)* |
| **IT-006** | `SCRUM-41` (`MGT`) | `SCRUM-84` | *Sprint Review* | `1h 15m` | Gestión / Seguimiento en Jira | — | — |

### 4.2. Detalle Técnico de las Historias de Usuario Implementadas

#### 1. Sprint 1 (`IT-001`) — `SCRUM-11` (`US-002`: Solicitar una pieza)
* **Rama:** `feature/SCRUM-11-us-002-solicitar-pieza` (desarrollada en coordinación secuencial con Alfonso Canal).
* **Subtarea `SCRUM-46` (`US-002-S1` — Frontend, `3h 45m`):**
  * **Commit:** `ccefb45` — `SCRUM-46 #time 3h 45m #comment Implementado formulario solicitar.html y enlace desde el catalogo #done`
  * **Trabajo realizado:** Creación de la vista `src/solicitar.html` con el formulario de solicitud de repuestos (selector de pieza del catálogo, cantidad numérica, campo de tarea/orden de trabajo asociada y contenedores de validación), conectando el enlace directo desde cada fila de `src/catalogo.html` con preselección automática por parámetro URL (`?pieza=...`). Una vez completada por mi compañero la subtarea `S2` (lógica en `app.js`), revisé y aprobé la **PR `#11`** hacia `develop`.

#### 2. Sprint 2 (`IT-002`) — `SCRUM-13` (`US-004`: Consultar el listado de solicitudes pendientes)
* **Rama:** `feature/SCRUM-13-us-004-listado-pendientes`.
* **Subtarea `SCRUM-93` (`US-004-S1` — Frontend, `2h 00m`):**
  * **Commit:** `e539185` — `SCRUM-93 #time 2h #comment Implementada vista almacen.html con tabla de solicitudes pendientes #done`
  * **Trabajo realizado:** Maquetación de la vista de gestión de almacén (`src/almacen.html`) incorporando la tabla estructurada de solicitudes pendientes (número de solicitud, solicitante, pieza, cantidad, tarea, fecha y stock disponible en tiempo real) junto con el estado vacío informativo.
* **Subtarea `SCRUM-94` (`US-004-S2` — Backend, `2h 30m`):**
  * **Commit:** `b654a76` — `SCRUM-94 #time 2h 30m #comment Implementada funcion obtenerSolicitudesPendientes ordenada por llegada FIFO #done`
  * **Trabajo realizado:** Implementación en `src/app.js` de `obtenerSolicitudesPendientes()` y `renderizarPendientesAlmacen()`, filtrando las solicitudes en estado `Pendiente`, cruzando cada registro con el inventario actual para mostrar el stock disponible y ordenando la cola por criterio FIFO (fecha y código ascendentes).
* **Integración:** Sincronización previa con `develop` tras resolver conflictos (`f52d4da`) y fusión aprobada mediante la **PR `#18`** (`8da4bae`).

#### 3. Sprint 4 (`IT-004`) — `SCRUM-18` (`US-009`: Cancelar una solicitud propia)
* **Rama:** `feature/SCRUM-18-us-009-cancelar-solicitud`.
* **Subtarea `SCRUM-103` (`US-009-S1` — Frontend, `2h 00m`):**
  * **Commit:** `e71924f` — `SCRUM-103 #time 2h #comment Añadido boton Cancelar en solicitudes pendientes y etiqueta gris Cancelada #done`
  * **Trabajo realizado:** Actualización de la vista `src/mis-solicitudes.html` y `src/style.css` para mostrar el botón de acción **Cancelar** exclusivamente en las solicitudes propias que permanecen en estado `Pendiente`, añadiendo el estilo visual distintivo (`badge-cancelada`) y la zona de alertas de confirmación.
* **Subtarea `SCRUM-104` (`US-009-S2` — Backend, `2h 30m`):**
  * **Commit:** `3070a1d` — `SCRUM-104 #time 2h 30m #comment Implementada funcion cancelarSolicitud validando estado Pendiente #done`
  * **Trabajo realizado:** Implementación de `cancelarSolicitud(id, usuario)` y `manejarCancelarSolicitud(id)` en `src/app.js`, verificando la existencia de la solicitud, la autoría del usuario actual y que su estado sea `Pendiente` antes de actualizarla a `Cancelada` en `localStorage` y refrescar la tabla.
* **Integración y gestión de incidencia:** Sincronización con `develop` (`f97c2d9`), reversión controlada en `main` de la fusión accidental (`PR #29` $\rightarrow$ `PR #30`, *commits* `a31af9f` y `094c97e`) e integración definitiva en `develop` mediante la **PR `#31`** (`a0aa739`).

#### 4. Sprint 5 (`IT-005`) — `SCRUM-21` (`US-012`: Ordenar las piezas por cantidad de stock)
* **Rama:** `feature/SCRUM-21-us-012-ordenar-stock`.
* **Subtarea `SCRUM-109` (`US-012-S1` — Frontend, `1h 30m`):**
  * **Commit:** `5fff73c` — `SCRUM-109 #time 1h 30m #comment Implementada cabecera clicable Stock con indicador visual ascendente y descendente #done`
  * **Trabajo realizado:** Incorporación de la cabecera interactiva `#thOrdenStock` en `src/catalogo.html` con indicador visual dinámico (`▲` / `▼`) y estilos de interacción en `src/style.css`.
* **Subtarea `SCRUM-110` (`US-012-S2` — Backend, `1h 30m`):**
  * **Commit:** `c999471` — `SCRUM-110 #time 1h 30m #comment Implementada funcion ordenarPorStock con desempate por nombre y filtros activos #done`
  * **Trabajo realizado:** Implementación de `ordenarPorStock(lista, direccion)` e `inicializarOrdenStock()` en `src/app.js`, permitiendo alternar entre orden ascendente y descendente por unidades disponibles con desempate alfabético por nombre (`localeCompare`) y manteniendo compatibles los filtros activos de búsqueda por texto y categoría.
* **Integración:** Sincronización con `develop` tras resolver conflictos (`6e80b26`) y fusión aprobada mediante la **PR `#37`**.

### 4.3. Revisión por Pares (*Pull Requests* Aprobadas a Compañeros)

En cumplimiento de la política de ramas protegidas, realicé la revisión de código y aprobación (*Approve*) de las siguientes *Pull Requests* de otros integrantes del equipo:

| PR | Rama / Tarea Revisada | Autor | Resultado |
| :---: | :--- | :--- | :---: |
| **#11** | `feature/SCRUM-11-us-002-solicitar-pieza` (`US-002` Backend) | Alfonso Canal (`AlfonsoCS2`) | **Approved & Merged** |
| **#27** | `SCRUM-70` (*MGT IT-002. Sprint Planning*) | Sergio Jiménez (`sjimenezgd`) | **Approved & Merged** |
| **#39** | `SCRUM-78` (*MGT IT-005. Sprint Review*) | Sergio Jiménez (`sjimenezgd`) | **Approved & Merged** |
| **#41** | `SCRUM-82` (*MGT IT-006. Sprint Planning*) | Sergio Jiménez (`sjimenezgd`) | **Approved & Merged** |
| **#44** | `feature/scrum-41-mgt-it-006-sprint-review` (*MGT IT-006. Sprint Review*) | Jorge Acedo (`Tortu0`) | **Approved & Merged** |

---

## 5. Evidencias Visuales y Conclusiones

### 5.1. Evidencias en GitHub y Jira Software


![Listado de Pull Requests cerradas en GitHub](https://github.com/user-attachments/assets/447f045e-4338-414e-9cb3-7206327ff685)

*Figura 1: Trazabilidad de Pull Requests propias integradas (`#18`, `#29`, `#30`, `#31`, `#37`) y revisiones aprobadas a compañeros (`#11`, `#27`, `#39`, `#41`, `#44`).*


![Listado de actividades asignadas en Jir](https://github.com/user-attachments/assets/cabc138a-7756-4c01-98bb-8e8584f6ab6e)

*Figura 2: Desglose individual en Jira mostrando las 3 Historias de Usuario principales, las 7 subtareas de desarrollo y las 3 subtareas de Sprint Review en estado Finalizada.*


![Diagrama de flujo acumulado en Jira](https://github.com/user-attachments/assets/20339784-f0c0-40eb-b5e8-7dbad1b970fe)

*Figura 3: Evolución temporal del proyecto en Jira reflejando la transición progresiva de todas las actividades desde el Backlog hasta Done.*

### 5.2. Conclusiones

La aplicación conjunta de **GitFlow** y **Jira Software** ha permitido mantener un control preciso sobre el ciclo de vida de cada requisito, vinculando cada cambio en el código con su subtarea, tiempo estimado y responsable. La imposición de ramas protegidas con revisión por pares y *merges* explícitos (`--no-ff`) resultó especialmente útil para detectar y revertir a tiempo errores de destino de rama (como ocurrió con la PR `#29` / `#30`) y para integrar de forma ordenada funcionalidades concurrentes sobre ficheros compartidos como `src/app.js`.