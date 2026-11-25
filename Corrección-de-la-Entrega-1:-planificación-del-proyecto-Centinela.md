Esta página recoge los cambios hechos en la planificación, tanto en el Excel como en los ficheros de ProjectLibre, a partir de las observaciones de la corrección de la Entrega 1. Los ficheros afectados son Planificacion_Centinela.xlsx, Planificación_Sprints.xml y Planificación_Épicas.xml.

El equipo está formado por Jorge Acedo como PO, Sergio Jiménez como SM, Alfonso Canal como TL, Elena Cancho como QA y DevOps y Adolfo Lozano como Dev. En las tablas se usan solo los nombres de pila.

## 1. Resumen de cambios

| Observación de la corrección | Qué se ha cambiado | Dónde |
|---|---|---|
| No hay gráfico con la carga de cada miembro | Se ha añadido un gráfico con el porcentaje de uso de la capacidad de cada persona en cada sprint, con una línea en el 100 %, y otro con las horas asignadas frente a la capacidad. Las celdas se colorean en verde entre el 70 % y el 100 %, en amarillo por debajo del 70 % y en rojo por encima del 100 % | Excel, hoja Carga y Capacidad |
| El Excel no calcula la carga real y reparte en proporción a la capacidad | La carga es ahora la suma real de las horas de las subtareas asignadas a cada persona en cada sprint. Se han eliminado las cifras escritas a mano | Excel, hojas Carga y Capacidad y Viabilidad |
| Personas muy poco cargadas e iteraciones sin trabajo | Se han planificado 75 h-p de las 93 disponibles, un 81 %. Todas las personas tienen trabajo en los seis sprints y se han incorporado historias que antes estaban diferidas | Excel y XML |
| Compañeros sobrecargados que ProjectLibre no mostraba | Nadie supera el 100 % de su capacidad en ningún sprint. En ProjectLibre cada recurso tiene Unidades máx. al 15 %, que son 6 h de 40 h semanales | Excel y XML |
| Reuniones con todo el equipo, cada una en su día y a su hora | Planning el miércoles, review el lunes y retrospectiva el martes, a las 08:00 y con 30 min de duración, en los seis sprints | Excel, hoja Reuniones, y XML |
| Falta el POD con la vista por épicas y con tiempos | Nuevo fichero Planificación_Épicas.xml con EP-001 a EP-004, sus historias, subtareas, fechas y recursos, más el grupo Gestión y Ceremonias | Planificación_Épicas.xml |
| Dependencias en cadena y temporales | Solo quedan dependencias reales entre subtareas, por código o datos compartidos. Las relaciones de maquetación pasan a ser no bloqueantes y las historias cuelgan de su épica | Excel, hoja Dependencias, y XML |
| Historias que dan por hecho el login y los permisos | Se han documentado los supuestos del prototipo y la precondición que sustituye a haber iniciado sesión. Falta reescribir los criterios en los spec.md | Excel, hoja Product Backlog |
| El coste usa la tarifa media de 33,03 €/h | El coste de cada subtarea son sus horas por la tarifa de su responsable. Hay totales por historia, por persona y por iteración, con una comprobación cruzada | Excel, hoja Coste |
| Falta mostrar quién hace cada historia, cuánto tiempo y lo de Jira y ProjectLibre | Matriz de historias por persona con horas y porcentajes, y una hoja con la estructura de Jira, con las claves por rellenar, y los UID de ProjectLibre | Excel, hojas Asignación US x persona y Jira y ProjectLibre |
| Justificar que no se hacen dailys | Justificación con números en el apartado 7 y tarea de seguimiento asíncrono en cada sprint | Este documento y tareas MGT-IT-00X-SEG |
| Actas de reunión, decisiones, acuerdos y team charter | Hay tareas planificadas en cada sprint para escribir las actas y el team charter. Falta redactar los documentos | Excel, hoja Subtareas US, filas MGT |
| Informes del agente de planificación | Falta subir a la wiki las salidas de los agentes | Pendiente |

## 2. Modelo de capacidad

Cada persona dedica 6 h nominales por semana. Esas horas se reparten así:

- Reuniones de equipo: 1,5 h, con planning, review y retrospectiva de 0,5 h cada una.
- Gestión propia del rol: 1,5 h para el PO, 1,5 h para el SM, 1 h para el TL, 0,5 h para QA y DevOps y ninguna para el Dev.
- Imprevistos: 0,5 h de reserva que no se asigna a nadie.
- Historias de usuario: es la capacidad efectiva, con 2,5 h para el PO, 2,5 h para el SM, 3 h para el TL, 3,5 h para QA y DevOps y 4 h para el Dev.

La capacidad efectiva del equipo es de 15,5 h-p por sprint y de 93 h-p en los seis sprints. La carga real se compara con la capacidad efectiva de cada persona y no con un reparto proporcional.

## 3. Plan resultante

Los sprints van de miércoles a martes: IT-001 del 14/10 al 20/10, IT-002 del 21/10 al 27/10, IT-003 del 28/10 al 03/11, IT-004 del 04/11 al 10/11, IT-005 del 11/11 al 17/11 e IT-006 del 18/11 al 24/11.

### Horas de historias asignadas por persona y sprint, en h-p

| Sprint | Jorge | Sergio | Alfonso | Elena | Adolfo | Total | Uso del equipo |
|---|---|---|---|---|---|---|---|
| IT-001 | 1,5 | 2,0 | 3,0 | 2,0 | 3,5 | 12,0 | 77 % |
| IT-002 | 1,5 | 2,0 | 2,5 | 3,0 | 3,0 | 12,0 | 77 % |
| IT-003 | 1,5 | 2,0 | 2,0 | 2,5 | 4,0 | 12,0 | 77 % |
| IT-004 | 1,5 | 2,0 | 2,5 | 2,0 | 4,0 | 12,0 | 77 % |
| IT-005 | 1,5 | 2,5 | 3,0 | 2,5 | 4,0 | 13,5 | 87 % |
| IT-006 | 1,5 | 2,5 | 2,0 | 3,5 | 4,0 | 13,5 | 87 % |
| TOTAL | 9,0 | 13,0 | 15,0 | 15,5 | 22,5 | 75,0 | 81 % |

### Porcentaje de uso de la capacidad efectiva de cada persona

| Sprint | Jorge | Sergio | Alfonso | Elena | Adolfo |
|---|---|---|---|---|---|
| IT-001 | 60 % | 80 % | 100 % | 57 % | 88 % |
| IT-002 | 60 % | 80 % | 83 % | 86 % | 75 % |
| IT-003 | 60 % | 80 % | 67 % | 71 % | 100 % |
| IT-004 | 60 % | 80 % | 83 % | 57 % | 100 % |
| IT-005 | 60 % | 100 % | 100 % | 71 % | 100 % |
| IT-006 | 60 % | 100 % | 67 % | 100 % | 100 % |
| TOTAL | 60 % | 87 % | 83 % | 74 % | 94 % |

Nadie supera el 100 % en ningún sprint. Hay 10 casillas de persona y sprint por debajo del 70 %. Jorge está al 60 % en todos los sprints y el resto de casos más bajos son Elena con un 57 % en IT-001 e IT-004. Se debe a las dependencias entre subtareas y al tamaño de las historias que caben en cada sprint, y el Excel las marca en amarillo.

### Resumen por persona en los seis sprints

| Persona | Reuniones | Gestión | Historias | Total | Uso de la capacidad nominal | Uso de la capacidad efectiva |
|---|---|---|---|---|---|---|
| Jorge | 9,0 | 9,0 | 9,0 | 27,0 | 75 % | 60 % |
| Sergio | 9,0 | 9,0 | 13,0 | 31,0 | 86 % | 87 % |
| Alfonso | 9,0 | 6,0 | 15,0 | 30,0 | 83 % | 83 % |
| Elena | 9,0 | 3,0 | 15,5 | 27,5 | 76 % | 74 % |
| Adolfo | 9,0 | 0,0 | 22,5 | 31,5 | 88 % | 94 % |
| Equipo | 45,0 | 27,0 | 75,0 | 147,0 | 82 % | 81 % |

### Coste con la tarifa de cada persona

| Persona | Tarifa en €/h | Historias | Gestión | Reuniones | Total |
|---|---|---|---|---|---|
| Jorge | 32,0 | 288 € | 288 € | 288 € | 864 € |
| Sergio | 30,0 | 390 € | 270 € | 270 € | 930 € |
| Alfonso | 42,0 | 630 € | 252 € | 378 € | 1.260 € |
| Elena | 34,0 | 527 € | 102 € | 306 € | 935 € |
| Adolfo | 28,0 | 630 € | 0 € | 252 € | 882 € |
| Equipo | | 2.465 € | 912 € | 1.494 € | 4.871 € |

La capacidad nominal contratada cuesta 5.976 € y el coste planificado es de 4.871 €, un 82 %. La diferencia es la reserva de imprevistos y la holgura. Antes se multiplicaban todas las horas por la tarifa media ponderada de 33,03 €/h.

## 4. Reparto de las historias

| US | Épica | MoSCoW | Estimación en h-p | Sprint | Depende de | Responsables |
|---|---|---|---|---|---|---|
| US-001 | EP-001 | Must have | 4,5 | IT-001 | - | Adolfo, Alfonso |
| US-002 | EP-002 | Must have | 7,5 | IT-001 | US-001 | Alfonso, Jorge, Elena, Sergio |
| US-003 | EP-004 | Must have | 4,5 | IT-003 | US-002 | Adolfo, Elena |
| US-004 | EP-003 | Must have | 4,5 | IT-002 | US-002 | Sergio, Alfonso |
| US-005 | EP-003 | Must have | 3,0 | IT-002 | US-002 | Adolfo |
| US-006 | EP-003 | Must have | 4,5 | IT-002 | US-001, US-005 | Elena, Jorge |
| US-007 | EP-003 | Should have | 7,5 | IT-003 | US-001 | Alfonso, Jorge, Adolfo, Sergio |
| US-008 | EP-003 | Should have | 4,5 | IT-004 | US-006 | Sergio, Alfonso |
| US-009 | EP-002 | Should have | 4,5 | IT-004 | US-002 | Elena, Adolfo |
| US-010 | EP-003 | Should have | 3,0 | IT-004 | US-005 | Jorge, Adolfo |
| US-011 | EP-001 | Could have | 3,0 | IT-005 | US-001 | Adolfo, Alfonso |
| US-012 | EP-001 | Could have | 3,0 | IT-005 | US-001 | Jorge, Alfonso |
| US-013 | EP-004 | Could have | 6,0 | Sin planificar | US-006 | Sin asignar |
| US-014 | EP-002 | Could have | 4,5 | IT-006 | US-002 | Adolfo, Sergio |
| US-015 | EP-003 | Could have | 3,0 | IT-006 | US-004 | Jorge, Elena |
| US-016 | EP-004 | Won't have | 7,5 | Sin planificar | US-005 | Sin asignar |
| US-017 | EP-001 | Could have | 7,5 | IT-005 | US-006 | Sergio, Elena, Adolfo |
| US-018 | EP-004 | Could have | 6,0 | IT-006 | US-006 | Elena, Adolfo, Alfonso |

La matriz con las horas de cada persona en cada historia está en la hoja Asignación US x persona del Excel.

## 5. Reuniones y gestión

| Reunión | Día | Hora | Duración | Asistentes |
|---|---|---|---|---|
| Sprint planning | Miércoles | 08:00 | 30 min | Todo el equipo |
| Sprint review | Lunes | 08:00 | 30 min | Todo el equipo |
| Sprint retrospective | Martes | 08:00 | 30 min | Todo el equipo |

Cada sprint incluye además estas tareas de gestión. Cada una es una subtarea con un commit y un documento en markdown.

| Tarea | Identificador | Responsable | Horas |
|---|---|---|---|
| Acta del sprint planning | MGT-IT-00X-PLAN | Sergio | 0,6 |
| Acta del sprint review | MGT-IT-00X-REV | Jorge | 0,6 |
| Acta del sprint retrospective | MGT-IT-00X-RETRO | Alfonso | 0,6 |
| Seguimiento asíncrono del sprint | MGT-IT-00X-SEG | Sergio | 0,9 |
| Refinamiento y priorización del backlog | MGT-IT-00X-REF | Jorge | 0,9 |
| Revisión técnica y acuerdos de arquitectura | MGT-IT-00X-TEC | Alfonso | 0,4 |
| Mantenimiento de la integración entre Jira y GitHub | MGT-IT-00X-OPS | Elena | 0,5 |

En IT-001 la tarea de seguimiento se sustituye por el acta de inicio, MGT-IT-001-INI, y la de refinamiento por el team charter con las decisiones y los acuerdos, MGT-IT-001-CHARTER. Las actas recogen las decisiones y los acuerdos tomados en cada reunión.

## 6. Dependencias

Las dependencias se declaran entre subtareas y solo cuando una necesita código o datos que crea otra. Las historias cuelgan de su épica y no forman una cadena temporal, porque el orden entre sprints lo marcan las fechas. A nivel de historia quedan así:

| US | Depende de |
|---|---|
| US-001 | - |
| US-002 | US-001 |
| US-003 | US-002 |
| US-004 | US-002 |
| US-005 | US-002 |
| US-006 | US-001, US-005 |
| US-007 | US-001 |
| US-008 | US-006 |
| US-009 | US-002 |
| US-010 | US-005 |
| US-011 | US-001 |
| US-012 | US-001 |
| US-013 | US-006 |
| US-014 | US-002 |
| US-015 | US-004 |
| US-016 | US-005 |
| US-017 | US-006 |
| US-018 | US-006 |

Estas son algunas de las dependencias bloqueantes, que en ProjectLibre son enlaces fin a inicio:

- La subtarea US-002-S3, que crea el modelo de solicitud, necesita US-001-S2, que crea los datos mock y el modelo de pieza.
- US-003, US-004, US-005, US-009 y US-014 leen o modifican el modelo de solicitud creado en US-002-S3.
- US-006-S2 crea la función modificarStock, que reutilizan US-008, US-013 y US-017.
- US-006-S3, que entrega la solicitud, necesita el estado Aceptada que fija US-005-S2.

Las relaciones no bloqueantes son las de maquetación, por ejemplo cuando US-005-S1 añade botones a la tabla de US-004-S1. Quedan anotadas en la hoja Dependencias, pero no bloquean porque se pueden maquetar en paralelo y se integran por Git. La lista completa con su motivo está en esa hoja.

## 7. Por qué no se hacen reuniones diarias

Cada persona dispone de 6 h semanales. Cinco dailys de 15 minutos son 1,25 h por persona y semana, es decir el 21 % de su dedicación y casi lo mismo que todas las ceremonias juntas, que suman 1,5 h. Con sprints de una semana y un equipo tan pequeño, ese tiempo se aprovecha mejor en las historias. Por eso se sustituyen por un seguimiento asíncrono. Es la tarea SEG de cada sprint, que consiste en revisar el tablero de Jira y el canal del equipo y anotar los bloqueos en docs/seguimiento/it-00X.md. Esta justificación debe recogerse también en el team charter.

## 8. Requisitos sin sesión ni permisos

Se han documentado estos supuestos del prototipo en la hoja Product Backlog:

1. El prototipo no tiene autenticación y ninguna historia supone que el usuario ha iniciado sesión. El usuario técnico es un usuario simulado fijo.
2. El rol lo determina el portal desde el que se accede, el de técnicos o el de almacén, y no se modelan permisos.
3. Las precondiciones de los criterios de aceptación se escriben como "Dado que estoy en el portal de técnicos" o "Dado que estoy en el portal de almacén", en lugar de "Dado que he iniciado sesión como técnico" o "como almacén".

Falta aplicar esta redacción en los criterios de aceptación de los spec.md de cada épica.

## 9. ProjectLibre

Los dos ficheros se abren desde ProjectLibre con Archivo, Abrir y el formato XML, y se pueden guardar como .pod.

- Planificación_Sprints.xml tiene la vista por sprints, de IT-001 a IT-006, con las reuniones, la gestión y las historias.
- Planificación_Épicas.xml tiene la vista por épicas, de EP-001 a EP-004, con sus historias y subtareas, y además el grupo Gestión y Ceremonias.
- Cada recurso tiene Unidades máx. al 15 %. ProjectLibre mide el porcentaje sobre una jornada completa de 40 h semanales y 6 h de 40 h es el 15 %. Todas las tareas se asignan al 15 %, así que nadie puede acumular más de 6 h por semana y, si dos tareas de una persona se solapan, ProjectLibre lo marca como sobrecarga. En el histograma, la línea del 15 % equivale al 100 % de capacidad del Excel.
- Las reuniones son tareas fijas de todo el equipo y no están asignadas a recursos, para que no se solapen con el trabajo individual. Sus 1,5 h por persona se cuentan en el Excel.
- Las filas resumen de épicas y sprints suman las duraciones de sus hijos. Sus fechas de inicio y fin son las correctas.

## 10. Decisiones y limitaciones

- US-017 y US-018 pasan de Won't have a Could have porque hay capacidad libre para hacerlas sin sobrecargar a nadie.
- US-013, con 6 h-p y Could have, y US-016, con 7,5 h-p y Won't have, quedan sin planificar porque no caben en los seis sprints sin sobrecargar a nadie ni romper dependencias.
- Se han dividido las subtareas de US-001, US-002, US-006 y US-007 para que las historias que dependen de ellas no esperen a la historia completa. Los totales de cada historia no cambian.
- Jorge y Sergio hacen también alguna subtarea de backend.
- Hay 10 casillas de persona y sprint por debajo del 70 % de su capacidad efectiva, como se explica en el apartado 3.
- Las subtareas se llaman US-00X-SN y no ST-XXXX como indica el enunciado.