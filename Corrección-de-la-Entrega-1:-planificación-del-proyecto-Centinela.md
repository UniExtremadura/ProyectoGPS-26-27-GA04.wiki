<html>
<body>
<!--StartFragment--><p dir="ltr">Esta página recoge los cambios hechos en la planificación, tanto en el Excel como en los ficheros de ProjectLibre, a partir de las observaciones de la corrección de la Entrega 1. Los ficheros afectados son Planificacion_Centinela.xlsx, Planificación_Sprints.xml y Planificación_Épicas.xml.</p>

<p dir="ltr">El equipo está formado por Jorge Acedo como PO, Sergio Jiménez como SM, Alfonso Canal como TL, Elena Cancho como QA y DevOps y Adolfo Lozano como Dev. En las tablas se usan solo los nombres de pila.</p>

<h2 dir="ltr">1. Resumen de cambios</h2>

<div dir="ltr">
Observación de la corrección | Qué se ha cambiado | Dónde
-- | -- | --
No hay gráfico con la carga de cada miembro | Se ha añadido un gráfico con el porcentaje de uso de la capacidad de cada persona en cada sprint, con una línea en el 100 %, y otro con las horas asignadas frente a la capacidad. Las celdas se colorean en verde entre el 70 % y el 100 %, en amarillo por debajo del 70 % y en rojo por encima del 100 % | Excel, hoja Carga y Capacidad
El Excel no calcula la carga real y reparte en proporción a la capacidad | La carga es ahora la suma real de las horas de las subtareas asignadas a cada persona en cada sprint. Se han eliminado las cifras escritas a mano | Excel, hojas Carga y Capacidad y Viabilidad
Personas muy poco cargadas e iteraciones sin trabajo | Se han planificado 75 h-p de las 93 disponibles, un 81 %. Todas las personas tienen trabajo en los seis sprints y se han incorporado historias que antes estaban diferidas | Excel y XML
Compañeros sobrecargados que ProjectLibre no mostraba | Nadie supera el 100 % de su capacidad en ningún sprint. En ProjectLibre cada recurso tiene Unidades máx. al 15 %, que son 6 h de 40 h semanales | Excel y XML
Reuniones con todo el equipo, cada una en su día y a su hora | Planning el miércoles, review el lunes y retrospectiva el martes, a las 08:00 y con 30 min de duración, en los seis sprints | Excel, hoja Reuniones, y XML
Falta el POD con la vista por épicas y con tiempos | Nuevo fichero Planificación_Épicas.xml con EP-001 a EP-004, sus historias, subtareas, fechas y recursos, más el grupo Gestión y Ceremonias | Planificación_Épicas.xml
Dependencias en cadena y temporales | Solo quedan dependencias reales entre subtareas, por código o datos compartidos. Las relaciones de maquetación pasan a ser no bloqueantes y las historias cuelgan de su épica | Excel, hoja Dependencias, y XML
Historias que dan por hecho el login y los permisos | Se han documentado los supuestos del prototipo y la precondición que sustituye a haber iniciado sesión. Falta reescribir los criterios en los spec.md | Excel, hoja Product Backlog
El coste usa la tarifa media de 33,03 €/h | El coste de cada subtarea son sus horas por la tarifa de su responsable. Hay totales por historia, por persona y por iteración, con una comprobación cruzada | Excel, hoja Coste
Falta mostrar quién hace cada historia, cuánto tiempo y lo de Jira y ProjectLibre | Matriz de historias por persona con horas y porcentajes, y una hoja con la estructura de Jira, con las claves por rellenar, y los UID de ProjectLibre | Excel, hojas Asignación US x persona y Jira y ProjectLibre
Justificar que no se hacen dailys | Justificación con números en el apartado 7 y tarea de seguimiento asíncrono en cada sprint | Este documento y tareas MGT-IT-00X-SEG
Actas de reunión, decisiones, acuerdos y team charter | Hay tareas planificadas en cada sprint para escribir las actas y el team charter. Falta redactar los documentos | Excel, hoja Subtareas US, filas MGT
Informes del agente de planificación | Falta subir a la wiki las salidas de los agentes | Pendiente

</div>

<p dir="ltr" style="">Estas son algunas de las dependencias bloqueantes, que en ProjectLibre son enlaces fin a inicio:</p>

<ul dir="ltr" style="">
<li>La subtarea US-002-S3, que crea el modelo de solicitud, necesita US-001-S2, que crea los datos mock y el modelo de pieza.</li>
<li>US-003, US-004, US-005, US-009 y US-014 leen o modifican el modelo de solicitud creado en US-002-S3.</li>
<li>US-006-S2 crea la función modificarStock, que reutilizan US-008, US-013 y US-017.</li>
<li>US-006-S3, que entrega la solicitud, necesita el estado Aceptada que fija US-005-S2.</li>
</ul>

<p dir="ltr" style="">Las relaciones no bloqueantes son las de maquetación, por ejemplo cuando US-005-S1 añade botones a la tabla de US-004-S1. Quedan anotadas en la hoja Dependencias, pero no bloquean porque se pueden maquetar en paralelo y se integran por Git. La lista completa con su motivo está en esa hoja.</p>

<h2 dir="ltr" style="">7. Por qué no se hacen reuniones diarias</h2>

<p dir="ltr" style="">Cada persona dispone de 6 h semanales. Cinco dailys de 15 minutos son 1,25 h por persona y semana, es decir el 21 % de su dedicación y casi lo mismo que todas las ceremonias juntas, que suman 1,5 h. Con sprints de una semana y un equipo tan pequeño, ese tiempo se aprovecha mejor en las historias. Por eso se sustituyen por un seguimiento asíncrono. Es la tarea SEG de cada sprint, que consiste en revisar el tablero de Jira y el canal del equipo y anotar los bloqueos en docs/seguimiento/it-00X.md. Esta justificación debe recogerse también en el team charter.</p>

<h2 dir="ltr" style="">8. Requisitos sin sesión ni permisos</h2>

<p dir="ltr" style="">Se han documentado estos supuestos del prototipo en la hoja Product Backlog:</p>

<ol dir="ltr" style="">
<li>El prototipo no tiene autenticación y ninguna historia supone que el usuario ha iniciado sesión. El usuario técnico es un usuario simulado fijo.</li>
<li>El rol lo determina el portal desde el que se accede, el de técnicos o el de almacén, y no se modelan permisos.</li>
<li>Las precondiciones de los criterios de aceptación se escriben como "Dado que estoy en el portal de técnicos" o "Dado que estoy en el portal de almacén", en lugar de "Dado que he iniciado sesión como técnico" o "como almacén".</li>
</ol>

<p dir="ltr" style="">Falta aplicar esta redacción en los criterios de aceptación de los spec.md de cada épica.</p>

<h2 dir="ltr" style="">9. ProjectLibre</h2>

<p dir="ltr" style="">Los dos ficheros se abren desde ProjectLibre con Archivo, Abrir y el formato XML, y se pueden guardar como .pod.</p>

<ul dir="ltr" style="">
<li>Planificación_Sprints.xml tiene la vista por sprints, de IT-001 a IT-006, con las reuniones, la gestión y las historias.</li>
<li>Planificación_Épicas.xml tiene la vista por épicas, de EP-001 a EP-004, con sus historias y subtareas, y además el grupo Gestión y Ceremonias.</li>
<li>Cada recurso tiene Unidades máx. al 15 %. ProjectLibre mide el porcentaje sobre una jornada completa de 40 h semanales y 6 h de 40 h es el 15 %. Todas las tareas se asignan al 15 %, así que nadie puede acumular más de 6 h por semana y, si dos tareas de una persona se solapan, ProjectLibre lo marca como sobrecarga. En el histograma, la línea del 15 % equivale al 100 % de capacidad del Excel.</li>
<li>Las reuniones son tareas fijas de todo el equipo y no están asignadas a recursos, para que no se solapen con el trabajo individual. Sus 1,5 h por persona se cuentan en el Excel.</li>
<li>Las filas resumen de épicas y sprints suman las duraciones de sus hijos. Sus fechas de inicio y fin son las correctas.</li>
</ul>

<h2 dir="ltr" style="">10. Decisiones y limitaciones</h2>

<ul dir="ltr" style="">
<li>US-017 y US-018 pasan de Won't have a Could have porque hay capacidad libre para hacerlas sin sobrecargar a nadie.</li>
<li>US-013, con 6 h-p y Could have, y US-016, con 7,5 h-p y Won't have, quedan sin planificar porque no caben en los seis sprints sin sobrecargar a nadie ni romper dependencias.</li>
<li>Se han dividido las subtareas de US-001, US-002, US-006 y US-007 para que las historias que dependen de ellas no esperen a la historia completa. Los totales de cada historia no cambian.</li>
<li>Jorge y Sergio hacen también alguna subtarea de backend.</li>
<li>Hay 10 casillas de persona y sprint por debajo del 70 % de su capacidad efectiva, como se explica en el apartado 3.</li>
<li>Las subtareas se llaman US-00X-SN y no ST-XXXX como indica el enunciado.</li></ul><!--EndFragment-->
</body>
</html>