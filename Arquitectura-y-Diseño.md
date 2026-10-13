# Arquitectura y diseño

## Introducción

Esta página describe la organización técnica prevista para Centinela, las responsabilidades principales de sus componentes, el modelo de datos y las decisiones de diseño necesarias para garantizar la coherencia del inventario y el seguimiento de las solicitudes.

La arquitectura definitiva se completará cuando se hayan acordado las tecnologías, el framework y la estructura concreta del código.

## Arquitectura general

Centinela será una aplicación web accesible desde un navegador. Su funcionamiento se organizará conceptualmente en tres partes:

### 1. Interfaz de usuario

Será la parte con la que interactuarán el personal técnico y el personal de almacén.

Sus responsabilidades principales serán:
- Mostrar el catálogo de piezas y sus existencias.
- Permitir la creación y el seguimiento de solicitudes.
- Mostrar las solicitudes pendientes al personal de almacén.
- Ofrecer las acciones de aceptación, rechazo y entrega.
- Mostrar mensajes de validación y confirmación.
- Adaptar las opciones disponibles al rol del usuario.

### 2. Lógica de negocio

Contendrá las reglas que determinan cómo funciona el sistema, independientemente de la presentación de las pantallas.

Sus responsabilidades principales serán:
- Validar las solicitudes y sus cantidades.
- Calcular el stock disponible.
- Generar referencias únicas.
- Gestionar los cambios de estado.
- Comprobar permisos y restricciones.
- Controlar las cancelaciones, aceptaciones, rechazos y entregas.
- Evitar que las operaciones simultáneas produzcan inconsistencias en el inventario.

### 3. Persistencia de datos

Será responsable de almacenar y recuperar la información necesaria para el funcionamiento de la aplicación.

Deberá conservar, como mínimo:
- El catálogo de piezas.
- Las solicitudes y sus datos asociados.
- Los estados y las fechas relevantes.
- La información necesaria para identificar a los usuarios y sus roles.
- Los motivos de rechazo y cancelación, cuando corresponda.
- Los movimientos de stock que se decida registrar.

## Roles y permisos

El sistema distinguirá dos roles principales.

**Personal técnico**
- Consultar las piezas disponibles.
- Crear solicitudes.
- Consultar sus propias solicitudes.
- Cancelar sus solicitudes mientras estén pendientes.

**Personal de almacén**
- Consultar las solicitudes pendientes.
- Aceptar o rechazar solicitudes.
- Registrar entregas.
- Dar de alta piezas.
- Ajustar existencias.

La autorización deberá comprobarse en la lógica de negocio o en el servidor, no únicamente ocultando botones en la interfaz.

## Modelo de datos conceptual

El modelo inicial estará compuesto por las siguientes entidades.

### Usuario

Representa a una persona que accede al sistema.

Atributos previstos:
- Identificador.
- Nombre o identificador de acceso.
- Rol.
- Datos de autenticación que sean necesarios según la solución elegida.

### Pieza

Representa un repuesto del catálogo.

Atributos previstos:
- Identificador.
- Código único.
- Nombre.
- Categoría.
- Ubicación.
- Cantidad física en stock.

### Solicitud

Representa la petición de una pieza realizada por un usuario.

Atributos previstos:
- Identificador interno.
- Referencia única visible.
- Usuario solicitante.
- Pieza solicitada.
- Cantidad.
- Tarea de mantenimiento asociada.
- Estado.
- Fecha y hora de creación.
- Motivo de rechazo, cuando corresponda.
- Información temporal y de usuario necesaria para registrar las operaciones relevantes.

Cada solicitud estará asociada a una única pieza.

### Movimiento de inventario

Representa una operación que modifica las existencias de una pieza.

Atributos previstos:
- Identificador.
- Pieza afectada.
- Tipo de movimiento.
- Variación de cantidad.
- Fecha y hora.
- Usuario responsable.
- Motivo, cuando corresponda.

El registro de movimientos permitirá consultar las entregas y los ajustes manuales si se implementa la funcionalidad correspondiente.

## Relaciones principales

- Un usuario técnico puede crear muchas solicitudes.
- Cada solicitud pertenece a un único usuario solicitante.
- Cada solicitud hace referencia a una única pieza.
- Una pieza puede aparecer en muchas solicitudes.
- Una pieza puede tener muchos movimientos de inventario.
- Cada movimiento de inventario corresponde a una pieza y registra la operación responsable del cambio.

## Gestión del stock

Para mantener la coherencia del inventario, se distinguirán las existencias físicas de las unidades reservadas virtualmente.

El stock disponible se calculará mediante la siguiente expresión:

**Stock disponible = stock físico − unidades reservadas**

Las unidades reservadas serán las correspondientes a solicitudes aceptadas que todavía no se hayan entregado.

Las solicitudes pendientes no reservarán stock. Al aceptar una solicitud, el sistema comprobará que la cantidad solicitada está disponible y registrará la reserva correspondiente.

Cuando se entregue una solicitud:
1. Se comprobará que su estado es Aceptada.
2. Se verificará que las existencias son suficientes.
3. Se descontará la cantidad entregada del stock físico.
4. Se cambiará el estado de la solicitud a Entregada.
5. Se registrará el movimiento de inventario, si esta funcionalidad está implementada.

Las operaciones relacionadas deberán ejecutarse de forma atómica para evitar que se actualice el estado sin modificar el stock, o viceversa.

## Concurrencia e integridad

El sistema debe contemplar que dos usuarios puedan realizar operaciones sobre el mismo inventario al mismo tiempo.

Por ejemplo, si solo queda una unidad disponible, no se deben aceptar dos solicitudes que pretendan reservar esa misma unidad.

Para evitarlo, las comprobaciones de disponibilidad y las reservas deberán realizarse mediante operaciones seguras frente a concurrencia en la base de datos.

También deberán garantizarse las siguientes condiciones:
- Las referencias de solicitud serán únicas.
- El stock físico no podrá ser negativo.
- Solo las solicitudes pendientes podrán aceptarse, rechazarse o cancelarse.
- Solo las solicitudes aceptadas podrán marcarse como entregadas.
- Las entregas no podrán descontar stock más de una vez.
- Los cambios de estado deberán respetar las transiciones permitidas.

La técnica concreta para implementar estas garantías dependerá de la base de datos y las tecnologías seleccionadas.

## Diseño de la interfaz

La aplicación se organizará alrededor de las principales tareas de cada usuario.

### Vistas para el personal técnico
- Catálogo y búsqueda de piezas.
- Formulario de solicitud.
- Apartado «Mis solicitudes».
- Detalle y seguimiento de una solicitud.

### Vistas para el personal de almacén
- Listado de solicitudes pendientes.
- Detalle de una solicitud.
- Acciones para aceptar, rechazar y registrar la entrega.
- Alta de piezas.
- Ajuste de existencias.

Las pantallas deberán mostrar mensajes claros cuando no haya resultados, cuando una operación se complete correctamente o cuando exista un error de validación.

## Tecnologías

Las tecnologías concretas todavía deberán quedar registradas cuando el equipo tome una decisión definitiva.

Se documentarán, como mínimo:
- Lenguaje o lenguajes de programación.
- Framework o tecnología de la aplicación web.
- Sistema gestor de bases de datos.
- Herramientas de control de versiones.
- Herramientas de gestión del proyecto.
- Entorno de ejecución y despliegue.

La selección deberá respetar las restricciones de la asignatura y las decisiones acordadas por el equipo.

## Organización del código

Se recomienda mantener separadas las responsabilidades principales:

- **Presentación:** páginas, componentes y formularios de la interfaz.
- **Servicios o lógica de negocio:** validaciones, reglas de stock y gestión de solicitudes.
- **Acceso a datos:** consultas y operaciones sobre la base de datos.
- **Modelos:** representación de usuarios, piezas, solicitudes y movimientos.
- **Pruebas:** comprobación del comportamiento de las funcionalidades y de las reglas de negocio.

Esta organización busca facilitar el mantenimiento y evitar que las reglas importantes del inventario dependan únicamente de la interfaz.

La estructura definitiva de carpetas y módulos se añadirá cuando se haya establecido la organización real del repositorio.

## Decisiones de diseño pendientes

Las siguientes decisiones deberán concretarse durante el desarrollo:

- Framework y lenguaje de programación.
- Sistema gestor de bases de datos.
- Método de autenticación.
- Implementación concreta de los roles y permisos.
- Estrategia de transacciones y control de concurrencia.
- Formato y generación de las referencias de solicitud.
- Alcance definitivo del historial de movimientos.
- Entorno de despliegue.

Las decisiones adoptadas se documentarán junto con su justificación y, cuando corresponda, las alternativas que se hayan considerado.