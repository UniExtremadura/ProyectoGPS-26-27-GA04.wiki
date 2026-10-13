# Requisitos e historias de usuario

## Introducción

Esta página recoge los requisitos funcionales y no funcionales de Centinela, junto con las historias de usuario que describen las funcionalidades esperadas y sus criterios de aceptación.

Los requisitos se organizan en cuatro épicas principales: consulta de inventario, solicitud de repuestos, gestión de solicitudes en almacén y seguimiento y trazabilidad.

## Actores del sistema

### Personal técnico

Puede consultar el inventario, crear solicitudes de repuestos y consultar el estado de sus propias solicitudes. También puede cancelar solicitudes mientras permanezcan pendientes.

### Personal de almacén

Puede consultar las solicitudes pendientes, aceptarlas o rechazarlas, registrar las entregas, dar de alta piezas ficticias y realizar ajustes de stock.

## Requisitos funcionales

### RF-01. Consulta de inventario

El sistema permitirá buscar piezas por nombre o código y mostrará, como mínimo, su nombre, código, stock disponible y ubicación.

Si no existen resultados, se mostrará el mensaje «Pieza no encontrada en el catálogo».

El stock disponible deberá tener en cuenta las unidades comprometidas en solicitudes aceptadas. Las piezas sin existencias se mostrarán con una indicación visual en rojo.

### RF-02. Creación de solicitudes

El personal técnico podrá solicitar una pieza indicando la cantidad y la tarea de mantenimiento asociada.

Cada solicitud estará vinculada a una única pieza y tendrá una referencia única. Al crearse, su estado inicial será «Pendiente».

No se permitirá enviar una solicitud cuya cantidad supere el stock disponible en el momento de tramitarla.

### RF-03. Gestión de solicitudes

El personal de almacén podrá consultar las solicitudes pendientes, ordenadas de la más antigua a la más reciente.

Desde esta vista podrá aceptar o rechazar una solicitud. Para rechazarla será obligatorio indicar un motivo.

Las solicitudes aceptadas podrán marcarse como entregadas. Al registrar una entrega, el sistema actualizará el stock y el estado de la solicitud de forma conjunta.

### RF-04. Seguimiento de solicitudes

El personal técnico podrá consultar un apartado denominado «Mis solicitudes», donde aparecerán sus solicitudes y los estados correspondientes:

- Pendiente.
- Aceptada.
- Rechazada.
- Entregada.
- Cancelada.

Las solicitudes rechazadas mostrarán el motivo del rechazo. Cada técnico solo podrá consultar sus propias solicitudes.

Las solicitudes canceladas permanecerán disponibles en el historial.

### RF-05. Administración básica del inventario

El personal de almacén podrá dar de alta piezas ficticias indicando su nombre, código, categoría, ubicación y cantidad inicial.

También podrá ajustar las existencias, siempre que indique el motivo del ajuste. En ningún caso se permitirá que el stock quede en negativo.

## Requisitos no funcionales

### RNF-01. Rendimiento

Las búsquedas de piezas deberán completarse en menos de un segundo en las condiciones de prueba establecidas para el proyecto.

### RNF-02. Accesibilidad

Las funcionalidades principales deberán poder utilizarse mediante el teclado.

### RNF-03. Integridad de los datos

Las referencias de las solicitudes deberán ser únicas. Los cambios de estado y las modificaciones de stock relacionadas deberán realizarse de forma consistente, evitando estados parciales o cantidades negativas.

### RNF-04. Seguridad y privacidad

El acceso a las funciones deberá respetar el rol del usuario. El personal técnico solo podrá consultar sus propias solicitudes y las operaciones de gestión del almacén estarán reservadas al personal autorizado.

No se utilizarán datos reales de personal, unidades ni equipamiento militar.

### RNF-05. Mantenibilidad

El código deberá organizarse de forma que las responsabilidades de la aplicación estén diferenciadas y resulte sencillo modificar o ampliar sus funcionalidades.

## Épicas e historias de usuario

### EP-001. Consulta de inventario

**US-001 — Buscar piezas (Must have)**

Como personal técnico, quiero buscar piezas por nombre o código para conocer su disponibilidad y ubicación.

Criterios de aceptación:
- Los resultados muestran nombre, código, stock disponible y ubicación.
- Si no hay resultados, aparece el mensaje «Pieza no encontrada en el catálogo».
- Las búsquedas se completan en menos de un segundo en las condiciones de prueba.
- La búsqueda puede utilizarse mediante teclado.
- Las piezas con stock cero se muestran en rojo.
- Se validan y sanitizan las entradas de búsqueda.

**US-011 — Filtrar por categoría (Could have)**

Como usuario, quiero filtrar las piezas por categoría para localizar más fácilmente las que necesito.

Criterios de aceptación:
- Se muestran las categorías existentes en el catálogo.
- Cada pieza pertenece a una categoría principal.
- Las opciones se obtienen de los datos disponibles en el sistema.

**US-012 — Ordenar por stock (Could have)**

Como usuario, quiero ordenar las piezas por stock ascendente o descendente para comparar su disponibilidad.

Criterios de aceptación:
- Se puede ordenar de menor a mayor stock.
- Se puede ordenar de mayor a menor stock.

**US-017 — Indicador automático de stock bajo (Won't have en la primera versión)**

Se descarta para la primera versión la identificación automática de stock bajo cuando queden menos de cinco unidades.

### EP-002. Solicitud de repuestos

**US-002 — Crear una solicitud (Must have)**

Como personal técnico, quiero solicitar una pieza indicando la cantidad y la tarea de mantenimiento asociada para obtener el repuesto que necesito.

Criterios de aceptación:
- La solicitud contiene una pieza, una cantidad y una tarea asociada.
- La solicitud recibe una referencia única.
- El estado inicial es «Pendiente».
- No se permite solicitar una cantidad superior al stock disponible.
- Una solicitud pendiente no reserva stock.
- La aceptación por parte del almacén reserva virtualmente las unidades solicitadas.
- Las operaciones simultáneas no pueden comprometer más unidades de las disponibles.
- Si ocurre un error, los datos introducidos en el formulario se conservan cuando sea posible.

**US-009 — Cancelar una solicitud (Should have)**

Como personal técnico, quiero cancelar una solicitud pendiente para retirar una petición que ya no necesito.

Criterios de aceptación:
- Solo se pueden cancelar solicitudes propias que estén pendientes.
- Se solicita confirmación antes de cancelar.
- El estado pasa a «Cancelada».
- La solicitud deja de aparecer entre las pendientes del almacén, pero permanece en el historial.
- No se puede cancelar una solicitud que el almacén ya haya procesado.

**US-014 — Duplicar una solicitud anterior (Could have)**

Como personal técnico, quiero reutilizar los datos de una solicitud anterior para crear otra similar más rápidamente.

Criterios de aceptación:
- Se precargan los datos de la solicitud anterior en el formulario.
- La nueva solicitud no se envía automáticamente.
- Se comprueba la disponibilidad actual antes de tramitarla.

### EP-003. Gestión de solicitudes en almacén

**US-004 — Consultar solicitudes pendientes (Must have)**

Como personal de almacén, quiero consultar las solicitudes pendientes para organizar su tramitación.

Criterios de aceptación:
- Cada solicitud muestra referencia, pieza, tarea y fecha y hora.
- Las solicitudes se ordenan por antigüedad, primero las más antiguas.
- Se muestra un mensaje cuando no hay solicitudes pendientes.
- Si existen muchas solicitudes, se muestran en páginas de hasta veinte elementos.

**US-005 — Aceptar o rechazar solicitudes (Must have)**

Como personal de almacén, quiero aceptar o rechazar solicitudes pendientes para gestionar las peticiones recibidas.

Criterios de aceptación:
- Solo se pueden procesar solicitudes pendientes.
- Al aceptar una solicitud, se reservan virtualmente las unidades solicitadas.
- Al rechazarla, es obligatorio indicar un motivo.
- El rechazo es definitivo.
- Se registra la fecha y hora de la operación y el usuario responsable.
- La operación debe coordinarse correctamente con una posible cancelación simultánea.

**US-006 — Registrar una entrega (Must have)**

Como personal de almacén, quiero marcar una solicitud aceptada como entregada para reflejar la salida de las piezas del inventario.

Criterios de aceptación:
- Solo se pueden entregar solicitudes aceptadas.
- El estado pasa a «Entregada».
- El stock se reduce en la cantidad solicitada.
- El stock nunca puede quedar en negativo.
- La actualización del stock y del estado se realiza en una única transacción de base de datos.

**US-007 — Dar de alta una pieza (Should have)**

Como personal de almacén, quiero registrar nuevas piezas ficticias para ampliar el catálogo disponible.

Criterios de aceptación:
- Se solicitan nombre, código, categoría, ubicación y cantidad inicial.
- Todos los campos son obligatorios.
- No se permiten códigos duplicados.
- Se validan y sanitizan los datos introducidos.

**US-008 — Ajustar existencias (Should have)**

Como personal de almacén, quiero ajustar el stock para corregir las existencias registradas.

Criterios de aceptación:
- Solo el personal de almacén puede realizar ajustes.
- Es obligatorio indicar un motivo.
- No se permite dejar el stock en negativo.

**US-010 — Consultar el motivo de rechazo (Should have)**

Como personal técnico, quiero conocer el motivo por el que se ha rechazado una solicitud para entender la decisión del almacén.

Criterios de aceptación:
- El motivo es obligatorio al rechazar.
- El motivo aparece en el seguimiento de la solicitud correspondiente.

**US-015 — Filtrar solicitudes por fecha (Could have, descartado en la primera versión)**

Se descarta para la primera versión el filtrado de solicitudes por fecha.

### EP-004. Seguimiento y trazabilidad

**US-003 — Consultar mis solicitudes (Must have)**

Como personal técnico, quiero consultar mis solicitudes para conocer su estado y su historial.

Criterios de aceptación:
- Se muestran referencia, pieza, tarea y estado.
- Las solicitudes más recientes aparecen primero.
- Solo se muestran las solicitudes del técnico autenticado.
- Los estados se distinguen visualmente mediante colores claros.
- Las solicitudes rechazadas muestran su motivo.
- Se muestra un mensaje cuando no existen solicitudes.
- Al actualizar la página o volver a entrar, se muestra el estado actualizado.
- Las solicitudes canceladas permanecen en el historial.

**US-013 — Consultar movimientos de una pieza (Could have)**

Como usuario autorizado, quiero consultar los movimientos de una pieza para conocer los cambios registrados en su stock.

Criterios de aceptación:
- Se muestran fecha y hora, tipo de movimiento, cantidad y usuario responsable.
- Se incluyen entregas y ajustes manuales.
- Los movimientos se presentan en modo de solo lectura.
- No se exige recuperar movimientos anteriores al despliegue de esta funcionalidad.

**US-016 — Notificaciones visuales (Won't have en la primera versión)**

Se descarta la incorporación de notificaciones mediante una campana al cambiar el estado de una solicitud.

**US-018 — Justificante PDF (Won't have en la primera versión)**

Se descarta la generación de justificantes PDF para solicitudes entregadas.

## Reglas de negocio

- **RB-01. Stock disponible:** las unidades disponibles se calculan teniendo en cuenta las reservas virtuales de solicitudes aceptadas.
- **RB-02. Solicitudes pendientes:** las solicitudes pendientes no reservan unidades del inventario.
- **RB-03. Reserva de stock:** la aceptación de una solicitud debe comprobar la disponibilidad y reservar virtualmente las unidades solicitadas.
- **RB-04. Entregas:** una solicitud solo puede marcarse como entregada si está aceptada.
- **RB-05. Actualización del inventario:** la entrega y la actualización del stock deben realizarse de forma atómica.
- **RB-06. Cancelaciones:** solo se pueden cancelar solicitudes propias que continúen pendientes.
- **RB-07. Rechazos:** todo rechazo debe incluir un motivo y no puede revertirse mediante una nueva transición de estado.
- **RB-08. Referencias:** cada solicitud debe tener una referencia única.
- **RB-09. Permisos:** los técnicos solo pueden consultar sus propias solicitudes; las operaciones de almacén requieren autorización.
- **RB-10. Datos ficticios:** todos los datos utilizados en el proyecto deberán ser ficticios.

## Estados y transiciones de las solicitudes

Los estados posibles son:

- Pendiente: solicitud creada y todavía no procesada.
- Aceptada: solicitud aprobada y con unidades reservadas virtualmente.
- Rechazada: solicitud denegada por el almacén.
- Entregada: solicitud completada y stock descontado.
- Cancelada: solicitud retirada por el técnico antes de ser procesada.

Transiciones permitidas:

- Pendiente → Aceptada.
- Pendiente → Rechazada.
- Pendiente → Cancelada.
- Aceptada → Entregada.

Los estados Rechazada, Cancelada y Entregada son finales en el flujo definido para la primera versión.

## Priorización

Las historias se clasifican según su prioridad:

- Must have: funcionalidades imprescindibles para completar el flujo principal.
- Should have: funcionalidades importantes, pero no esenciales para la primera demostración.
- Could have: mejoras que se incorporarán si hay tiempo y capacidad.
- Won't have: funcionalidades expresamente excluidas de la primera versión.

La prioridad definitiva de implementación deberá respetar los acuerdos del equipo y la planificación del proyecto.