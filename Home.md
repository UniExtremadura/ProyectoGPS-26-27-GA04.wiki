Welcome to the ProyectoGPS-26-27-GA04 wiki!
# Centinela — Gestión de inventario y logística

## Descripción del proyecto:

Centinela es una aplicación web destinada a facilitar la consulta del inventario y la gestión de solicitudes de repuestos de mantenimiento.

El sistema permite al personal técnico consultar las piezas disponibles, conocer su ubicación en el almacén, solicitar repuestos y realizar el seguimiento de sus solicitudes. Por su parte, el personal de almacén puede gestionar las peticiones recibidas, controlar las existencias y mantener actualizado el inventario.

El objetivo es centralizar este proceso en una única aplicación, reduciendo la dependencia de gestiones manuales y proporcionando información clara y trazable sobre el stock y las solicitudes.

## Objetivos principales

- Consulta de inventario: localizar piezas por su nombre o código y consultar su disponibilidad y ubicación.
- Solicitud de repuestos: permitir al personal técnico solicitar piezas indicando la cantidad y la tarea de mantenimiento asociada.
- Gestión de solicitudes: facilitar al personal de almacén la aceptación, el rechazo y la entrega de las solicitudes.
- Seguimiento y trazabilidad: proporcionar una referencia única para cada solicitud y permitir consultar su estado posteriormente.
- Control del inventario: mantener la información del stock coherente con las solicitudes aceptadas y las entregas realizadas.

## Usuarios del sistema

Usuario: Personal técnico Funciones principales: consultar el inventario, solicitar repuestos y realizar el seguimiento de sus propias solicitudes.

Usuario: Personal de almacén Funciones principales: consultar las existencias, gestionar las solicitudes y actualizar el stock cuando corresponda.

## Alcance de la primera versión

La primera versión se centra en el flujo completo de consulta, solicitud y gestión de repuestos dentro de la propia aplicación. Se utilizará un catálogo de piezas y datos de ejemplo completamente ficticios.

Quedan fuera del alcance inicial las integraciones con sistemas externos de logística, proveedores, compras y pagos, así como otras funcionalidades complementarias que no sean imprescindibles para el funcionamiento básico del servicio.

Restricción de datos: no se utilizarán datos reales de personal, unidades ni equipamiento militar.

## Documentación del proyecto

- Misión y objetivos: propósito del producto, objetivos, métricas de éxito, alcance y restricciones.
- Requisitos e historias de usuario: funcionalidades, criterios de aceptación, reglas de negocio y prioridades.
- Arquitectura y diseño: tecnologías, estructura del sistema, modelo de datos y decisiones técnicas.

## Organización del trabajo

Los requisitos se organizan en cuatro épicas principales:

1. EP-001 — Consulta de inventario: búsqueda y consulta de la disponibilidad de las piezas.
2. EP-002 — Solicitud de repuestos: creación de solicitudes por parte del personal técnico.
3. EP-003 — Gestión de solicitudes en almacén: tramitación y entrega de los repuestos solicitados.
4. EP-004 — Seguimiento y trazabilidad de solicitudes: consulta de estados y registro de la actividad relacionada con las solicitudes.

Cada épica agrupa historias de usuario que definen las funcionalidades concretas y sus criterios de aceptación.