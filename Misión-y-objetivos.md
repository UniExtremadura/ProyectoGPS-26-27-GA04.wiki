# Misión y objetivos

## Misión del producto

La misión de Centinela es facilitar una gestión del inventario comprensible, continua y fiable para el personal técnico y de almacén. La aplicación busca centralizar la consulta de existencias y la gestión de solicitudes de repuestos, ofreciendo información clara sobre la disponibilidad de las piezas, su ubicación y el estado de cada solicitud.

De esta forma, se pretende reducir los errores derivados de la gestión manual, evitar solicitudes incompatibles con el stock disponible y facilitar el seguimiento de todo el proceso.

## Problema que se pretende resolver

La gestión del inventario mediante procedimientos manuales o información dispersa puede provocar diferentes problemas:

- Dificultad para conocer las existencias reales y la ubicación de las piezas.
- Desplazamientos innecesarios cuando un repuesto no está disponible.
- Duplicación de solicitudes y problemas relacionados con la disponibilidad del stock.
- Falta de información sobre el estado de las solicitudes realizadas.
- Dificultad para consultar el historial de movimientos y operaciones.

Centinela pretende resolver estos problemas mediante una aplicación web centralizada que permita consultar el inventario y gestionar las solicitudes de forma sencilla y trazable.

## Objetivos del producto

### G-01. Independencia del personal técnico

Permitir que el personal técnico consulte el inventario y solicite los repuestos que necesita sin depender de llamadas, correos electrónicos u otras gestiones manuales.

### G-02. Visibilidad para el personal de almacén

Proporcionar al personal de almacén una visión clara de las existencias y de las solicitudes pendientes, facilitando su gestión y el control del inventario.

### G-03. Coherencia y actualización del inventario

Mantener la información del inventario coherente con las solicitudes aceptadas y las entregas realizadas, evitando que varias solicitudes comprometan unidades que ya no están disponibles.

## Métricas de éxito

Para comprobar si el producto cumple sus objetivos, se establecen las siguientes métricas:

- M-01. Facilidad para realizar solicitudes: al menos 4 de cada 5 usuarios deben poder completar una solicitud en menos de 5 minutos y sin ayuda.
- M-02. Comprensión de la información: al menos 4 de cada 5 usuarios deben comprender el estado del stock y de las solicitudes.
- M-03. Calidad del producto: no debe quedar ningún defecto bloqueante al finalizar el desarrollo.

## Alcance de la primera versión

La primera versión de Centinela incluirá las funcionalidades necesarias para completar el flujo básico de consulta y gestión de repuestos:

- Consultar piezas por nombre o código, mostrando su disponibilidad y ubicación.
- Crear solicitudes indicando la cantidad y la tarea de mantenimiento asociada.
- Consultar el estado de las solicitudes propias.
- Permitir al personal de almacén aceptar o rechazar solicitudes.
- Marcar como entregadas las solicitudes aceptadas.
- Actualizar las existencias cuando se registren las entregas o los ajustes de stock contemplados.
- Mantener una referencia única para cada solicitud y conservar su historial de estados.

Se utilizará un catálogo limitado con datos ficticios, suficiente para demostrar el funcionamiento de la aplicación.

## Fuera del alcance

En esta primera versión no se desarrollarán las siguientes funcionalidades:

- Integraciones con sistemas externos de logística.
- Gestión de proveedores y procesos de compra.
- Pagos o trámites de adquisición de repuestos.
- Integración con sistemas empresariales externos.
- Funcionalidades avanzadas de logística que no sean necesarias para el flujo básico.

Las funcionalidades complementarias podrán valorarse en futuras versiones, siempre que se justifique su necesidad y se apruebe su incorporación.

## Supuestos y restricciones

El desarrollo parte de los siguientes supuestos y restricciones:

- Los usuarios accederán a la aplicación mediante un navegador web.
- Se utilizará un catálogo de piezas limitado y completamente ficticio.
- No se emplearán datos reales de personal, unidades ni equipamiento militar.
- Cada solicitud estará asociada a una única pieza.
- El sistema deberá mantener la coherencia del stock cuando se acepten solicitudes y se registren entregas.
- El desarrollo respetará las tecnologías, convenciones y requisitos establecidos en la asignatura.

## Gestión de cambios

Cualquier modificación del alcance o de los requisitos deberá revisarse antes de incorporarse al proyecto.

El procedimiento será el siguiente:

1. Proponer y describir el cambio solicitado.
2. Revisar su impacto sobre los requisitos, el diseño, la planificación y la carga de trabajo.
3. Obtener la aprobación explícita del Product Owner.
4. Registrar la decisión y actualizar los documentos, el roadmap y las tareas de Jira que se vean afectados.
5. Comprobar que el equipo dispone de capacidad para implementar el cambio.

De esta manera, se busca evitar que se incorporen funcionalidades sin valorar previamente sus consecuencias sobre los objetivos y la planificación del proyecto.