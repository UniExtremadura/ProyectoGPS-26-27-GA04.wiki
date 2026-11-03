# 📋 Informe Práctica 2: Traslado de la Planificación y Gestión en Jira

El presente informe detalla exhaustivamente el proceso metodológico y técnico seguido por el equipo para el despliegue del proyecto **Centinela** en Jira. El objetivo principal ha sido garantizar una trazabilidad absoluta entre el catálogo de requisitos, la estimación de capacidad/costes definida en el Excel y la programación temporal elaborada en ProjectLibre.

> 🔗 **Nota importante de alineación:** Todo el despliegue en Jira (fechas, horas, prioridades y asignaciones) se ha extraído milimétricamente del documento matriz elaborado por el equipo, que puede consultarse aquí: **[Tabla Maestra de Planificación (Excel / ProjectLibre / Jira)](https://github.com/UniExtremadura/ProyectoGPS-26-27-GA04/wiki/Planificaci%C3%B3n-Temporal-y-Asignaci%C3%B3n-de-Esfuerzo-(Excel-%E2%80%90-ProjectLibre-%E2%80%90-Jira))**. Dicha tabla demuestra la coherencia total entre el presupuesto del Excel, el cronograma corregido en formato `.pod` y el tablero ágil.

## 1. Configuración Inicial y Auditoría de la Planificación

Antes del volcado a la herramienta, el equipo realizó una auditoría conjunta de los artefactos generados en la Práctica 1 para garantizar su coherencia técnica:

1.  **Revisión del Excel Base:** Se verificó que el sumatorio del esfuerzo de desarrollo de las Historias de Usuario (`US-001` a `US-014`) arrojara exactamente las **64,5 horas-persona** estipuladas, y que las Ceremonias Scrum (`MGT`) correspondieran a **45 horas-persona** (7,5h por Sprint), confirmando la viabilidad económica y la capacidad del equipo.
2.  **Corrección de Desviaciones en ProjectLibre:** Durante la revisión, detectamos que la exportación inicial al formato `.xml` alteraba los calendarios de los recursos, deformando la duración de los Sprints (con decimales erróneos e iteraciones superiores a 5 días). Para garantizar la sincronía con Jira, restauramos el modelo al formato nativo `.pod`, configurando todas las actividades como **"Duración Fijada"**. Esto nos permitió fijar los Sprints en exactamente 5 días laborables (ej. de Jueves 08:00 a Miércoles 17:00) y blindar la columna de **Trabajo (Esfuerzo real)**, logrando que el cronograma cuadrase al milímetro con el Excel.
3.  **Configuración del Entorno Ágil:** Se creó la Organización y el Proyecto bajo la nomenclatura exigida (**GXXX-GPS26**), implementando una plantilla basada en Scrum para gestionar el flujo iterativo e incremental del producto.

## 2. Metodología de Trabajo en Equipo y Registro en Jira (Mob Planning)

Para asegurar una configuración homogénea del tablero, evitar duplicidades y fomentar el consenso en las decisiones de planificación, el volcado a Jira no se realizó de forma aislada, sino mediante **sesiones de trabajo síncrono (Mob Planning)**. 

En estas sesiones, todo el equipo se reunió (vía llamada/presencial) con el Excel y ProjectLibre como referencia. Mientras el equipo debatía las dependencias, la priorización y la división de tareas, **2-3 miembros actuaron como "pilotos" o facilitadores**, compartiendo pantalla y siendo los encargados de ejecutar físicamente las interacciones en Jira (creación de incidencias, configuración de campos y registro de *Log work*). 

Este enfoque ágil justifica que los registros de actividad del sistema recaigan principalmente sobre cuentas específicas, garantizando al mismo tiempo que la estructura final es fruto del consenso de los cinco integrantes. A nivel lógico, las responsabilidades se estructuraron de la siguiente manera:

*   **Configuración de Épicas y Tareas Base:** Creación de las Épicas (`EP-001` a `EP-004`) y parametrización de las incidencias genéricas.
*   **Volcado y Refinamiento (Desarrollo):** Introducción de las Historias de Usuario (`US-001` a `US-014`), volcando la codificación exacta, la descripción del requisito, la priorización MoSCoW (traducida a *Highest, High, Medium, Low*) y las etiquetas (`Labels`) correspondientes.
*   **Gestión de Dependencias (Trazabilidad):** Trazado de las relaciones funcionales identificadas en ProjectLibre utilizando los enlaces de bloqueo interno de Jira (*"is blocked by"* / *"blocks"*).
*   **Registro de Tiempo (Log Work) y Seguimiento:** Parametrización del campo *Estimación original* en horas y ejecución simulada de los Sprints finalizados, introduciendo las imputaciones manuales de tiempo según las fechas de nuestro calendario base.


### Responsables de introducción de requisitos en Jira

Durante el traslado de la planificación desde ProjectLibre a Jira, se realizó el registro de las historias de usuario del Product Backlog, manteniendo sus identificadores, épicas, estimaciones y dependencias.

La siguiente tabla identifica al integrante del equipo responsable de introducir cada requisito en Jira. Esta responsabilidad corresponde al registro de la historia en la herramienta y no necesariamente a su posterior implementación.

| Historia de usuario | Responsable de introducción |
|---------------------|-----------------------------|
| US-001 | Jorge Acedo Guerra |
| US-002 | Sergio Jiménez Cruces |
| US-003 | Elena Cancho González |
| US-004 | Alfonso Canal Sánchez |
| US-005 | Adolfo Lozano López |
| US-006 | Jorge Acedo Guerra |
| US-007 | Alfonso Canal Sánchez |
| US-008 | Sergio Jiménez Cruces |
| US-009 | Elena Cancho González |
| US-010 | Elena Cancho González |
| US-011 | Jorge Acedo Guerra |
| US-012 | Sergio Jiménez Cruces |
| US-013 | Adolfo Lozano López |
| US-014 | Alfonso Canal Sánchez |

La distribución de responsabilidades se documenta para garantizar la trazabilidad del proceso de migración y permitir identificar quién realizó el registro de cada requisito.


## 3. Criterios Avanzados de Asignación y Esfuerzo

El reto técnico principal de esta práctica ha sido adaptar una planificación multicomponente a las restricciones nativas de Jira (que solo permite un único responsable por incidencia principal), sin alterar ni un solo céntimo del coste presupuestado ni duplicar las horas de esfuerzo. Para solucionarlo, el equipo implementó la siguiente regla de negocio:

*   **Tareas de Esfuerzo Individual (1 recurso):** Las Historias de Usuario convencionales (ej. `US-001`) se asignan directamente al desarrollador correspondiente. El esfuerzo total de la tarea se registra en el campo *Estimación original* de la incidencia padre. No se generan subtareas.
*   **Tareas de Esfuerzo Conjunto y Simultáneo (2 recursos):** Las ceremonias de gestión (ej. `MGT. Sprint planning`) y las historias compartidas (ej. `US-002`) implican trabajo en paralelo. Si asignáramos el tiempo total a cada miembro, Jira duplicaría el coste de la tarea.
    *   **Solución implementada:** La tarea principal se ha configurado con la *Estimación original* vacía (activando la consolidación de tiempo de las hijas). Posteriormente, se ha creado **una subtarea por cada participante**. El esfuerzo total (ej. 7,5h de la `US-002`) se ha dividido entre los dos trabajadores (3h 45m por subtarea). De este modo, cada integrante registra su dedicación en su propia tarjeta, y Jira consolida la suma matemáticamente perfecta en la incidencia padre.

## 4. Conclusiones y Análisis de Asignación (Informes de Jira)

Tras la configuración de todo el Backlog, el arranque del proyecto y el cierre simulado de los Sprints finalizados hasta la fecha actual (24 de octubre), el análisis de los informes generados por Jira nos permite extraer dos grandes conclusiones:

1.  **Desviación controlada entre el modelo teórico y la especialización real:** 
    En el cálculo inicial del Excel, la capacidad de desarrollo se analizó de forma proporcional (dividiendo el esfuerzo de cada Sprint teóricamente entre todos para demostrar viabilidad matemática). Sin embargo, al descender a la asignación real y tangible dentro de Jira, el tablero refleja la verdadera naturaleza de los roles Scrum: el **Product Owner** y el **Scrum Master** absorben un porcentaje abrumadoramente mayoritario de las horas de Gestión (`MGT`), mientras que la carga técnica de las Historias de Usuario recae de manera exclusiva en los roles de **Tech Lead, QA y Dev**. Esta desviación demuestra la madurez del equipo al entender que la capacidad bruta no implica que todos los perfiles deban programar.
2.  **Validación de la Viabilidad del Proyecto:**
    Los registros históricos y los informes de carga de trabajo de Jira certifican que ningún miembro ha superado su *Capacidad Efectiva* semanal máxima. La distribución estratégica del trabajo a lo largo de las iteraciones garantiza que las 112,5 horas totales del proyecto se ejecutan sin cuellos de botella bloqueantes, confirmando que la planificación temporal de ProjectLibre y la dotación presupuestaria (2.130,58 €) elaborada en la Práctica 1 son plenamente realistas y viables en un entorno de producción ágil.