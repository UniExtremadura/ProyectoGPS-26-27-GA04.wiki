# Centinela — Gestión de inventario y logística

## Descripción del proyecto

Centinela es una aplicación web desarrollada por **Corvalen Dynamics** para facilitar la consulta del inventario y la gestión de solicitudes de repuestos de mantenimiento.

El sistema está pensado para que el personal técnico pueda localizar piezas, consultar su disponibilidad y ubicación, solicitar repuestos y realizar el seguimiento de sus solicitudes. Por su parte, el personal de almacén podrá gestionar las peticiones recibidas y mantener un control coherente de las existencias.

El proyecto se desarrolla en el contexto de una unidad de mantenimiento que necesita mejorar la visibilidad de su inventario y reducir los problemas derivados de una gestión manual o fragmentada.

## Empresa desarrolladora

**Corvalen Dynamics** es una empresa de desarrollo de software especializada en sistemas de gestión logística y operativa para organizaciones con altos requisitos de fiabilidad, trazabilidad y disponibilidad.

Sus principales servicios son:

- Desarrollo de software a medida para logística, mantenimiento y gestión de activos.
- Consultoría para la digitalización de procesos operativos.
- Mantenimiento evolutivo y soporte de los sistemas desarrollados.

La empresa combina metodologías ágiles con una documentación rigurosa de los requisitos y las decisiones técnicas.

## Cliente y contexto

El cliente del proyecto es el **Escuadrón 12**, una unidad ficticiamente representada en la documentación del proyecto como cliente del ámbito del mantenimiento aeronáutico.

El escenario de trabajo parte de una gestión de repuestos mediante hojas de cálculo dispersas y comunicaciones por teléfono o correo electrónico. Esta situación puede dificultar la consulta de las existencias, provocar solicitudes duplicadas y generar retrasos en las tareas de mantenimiento.

Para desarrollar y evaluar Centinela se utilizarán exclusivamente datos sintéticos. No se introducirán datos reales de personal, unidades ni equipamiento militar.

## Objetivos principales

- **Consulta de inventario:** localizar piezas por nombre o código y conocer su stock disponible y ubicación.
- **Solicitud de repuestos:** permitir que el personal técnico solicite una pieza asociada a una tarea de mantenimiento.
- **Gestión de solicitudes:** facilitar al personal de almacén la aceptación, el rechazo y la entrega de las peticiones.
- **Seguimiento y trazabilidad:** asignar una referencia única a cada solicitud y conservar información sobre su estado.
- **Entrega verificable:** producir incrementos que puedan instalarse, ejecutarse y evaluarse siguiendo la documentación del proyecto.

## Usuarios del sistema

**Personal técnico**
- Consultar el inventario.
- Crear solicitudes de repuestos.
- Consultar el estado de sus solicitudes.
- Cancelar solicitudes propias mientras sigan pendientes.

**Personal de almacén**
- Consultar solicitudes pendientes.
- Aceptar o rechazar solicitudes.
- Registrar las entregas.
- Dar de alta piezas y ajustar existencias según las funcionalidades planificadas.

## Alcance de la primera versión

La primera versión se centra en el recorrido esencial de consulta, solicitud, gestión y entrega de una pieza de repuesto.

Se trabajará con un catálogo limitado y completamente ficticio. Quedan fuera del alcance inicial las integraciones con sistemas reales de logística, ERP corporativos, proveedores externos, compras, pagos y procesos formales de adquisición.

## Organización del proyecto

El trabajo se organiza en cuatro épicas:

1. **EP-001 — Consulta de inventario:** búsqueda y consulta de la disponibilidad de las piezas.
2. **EP-002 — Solicitud de repuestos:** creación de solicitudes por parte del personal técnico.
3. **EP-003 — Gestión de solicitudes en almacén:** tramitación de las solicitudes y registro de las entregas.
4. **EP-004 — Seguimiento y trazabilidad:** consulta de estados e historial de solicitudes y movimientos.

El catálogo completo contiene 18 historias de usuario, priorizadas mediante MoSCoW y estimadas en horas-persona. Las seis historias Must have constituyen el núcleo funcional prioritario.

## Documentación del proyecto

- **Misión y objetivos:** propósito del producto, problema, propuesta de valor, métricas, alcance y restricciones.
- **Requisitos e historias de usuario:** catálogo de requisitos, prioridades, estimaciones, dependencias y criterios de aceptación.
- **Arquitectura y diseño:** organización técnica, modelo de datos, reglas de negocio y decisiones de diseño.
- **Equipo y acuerdos de trabajo:** roles, responsabilidades y Team Charter.
- **Capacidad del equipo:** disponibilidad nominal y efectiva por sprint.
- **Gestión de requisitos y planificación:** catálogo detallado, estimaciones y dependencias.
- **Revisión de IA y trazabilidad mínima:** registro de propuestas de los agentes y decisiones de aceptación o rechazo.

## Metodología de trabajo

El equipo utiliza GitHub para el código, las especificaciones y la Wiki; Jira para el seguimiento de tareas; y Discord para la comunicación.

La especificación aceptada constituye la referencia para planificar, descomponer el trabajo, implementar las funcionalidades y verificar sus resultados. Las decisiones relevantes se documentan para mantener la trazabilidad durante todo el proyecto.