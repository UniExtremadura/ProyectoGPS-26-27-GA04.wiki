# Arquitectura y diseño

## Introducción

Esta página recoge la arquitectura conceptual de Centinela, las responsabilidades de sus componentes, el modelo de datos y las decisiones de diseño que condicionan el desarrollo.

El proyecto sigue un enfoque de desarrollo dirigido por especificaciones: primero se define y aprueba qué necesita el sistema; después se planifica, implementa y verifica el incremento correspondiente.

La arquitectura técnica concreta se completará a medida que se confirmen las tecnologías y las decisiones del equipo. No se consideran definitivas herramientas o soluciones que todavía no se hayan aprobado.

## Arquitectura general

Centinela será una aplicación web accesible desde un navegador. Conceptualmente, el sistema se organiza en tres capas de responsabilidad.

### 1. Presentación

Es la parte con la que interactúan los usuarios.

Sus responsabilidades son:
- Mostrar el catálogo de piezas y su disponibilidad.
- Permitir la creación y consulta de solicitudes.
- Mostrar al personal de almacén las solicitudes pendientes.
- Proporcionar las acciones de aceptación, rechazo y entrega.
- Mostrar mensajes de confirmación, validación y error.
- Facilitar la navegación mediante teclado y una presentación comprensible.

### 2. Lógica de negocio

Contiene las reglas que determinan el comportamiento de Centinela.

Sus responsabilidades son:
- Validar los datos introducidos por los usuarios.
- Comprobar la disponibilidad del inventario.
- Crear solicitudes y generar referencias únicas.
- Controlar las transiciones permitidas entre estados.
- Gestionar las reservas virtuales de stock.
- Coordinar cancelaciones, aceptaciones, rechazos y entregas.
- Evitar inconsistencias cuando varias operaciones afectan simultáneamente al mismo inventario.
- Comprobar que cada usuario puede ejecutar únicamente las operaciones autorizadas.

### 3. Persistencia de datos

Se encarga de almacenar y recuperar la información necesaria para el funcionamiento del sistema.

Deberá permitir conservar:
- El catálogo de piezas ficticias.
- Los usuarios y sus roles.
- Las solicitudes y sus referencias.
- Las cantidades solicitadas y las tareas asociadas.
- Los estados y las fechas relevantes.
- Los motivos de rechazo y los datos de cancelación que se decida registrar.
- Los movimientos de inventario, si se implementa la historia correspondiente.

## Roles y permisos

### Personal técnico

Puede:
- Consultar las piezas disponibles.
- Crear solicitudes.
- Consultar sus propias solicitudes.
- Cancelar sus solicitudes mientras continúen pendientes.

No puede aceptar o rechazar solicitudes ni realizar ajustes de inventario.

### Personal de almacén

Puede:
- Consultar las solicitudes pendientes.
- Aceptar o rechazar solicitudes.
- Registrar las entregas.
- Dar de alta piezas ficticias.
- Ajustar las existencias cuando la funcionalidad esté disponible.
- Consultar los movimientos registrados del inventario cuando se implemente esa funcionalidad.

Los permisos deben comprobarse en el servidor o en la lógica de negocio. Ocultar un botón en la interfaz no constituye por sí solo un control de acceso suficiente.

## Modelo de datos conceptual

### Usuario

Representa a una persona que utiliza el sistema.

Atributos previstos:
- Identificador.
- Nombre o identificador de acceso.
- Rol.
- Información de autenticación necesaria según la solución elegida.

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

Representa una petición de una pieza realizada por un usuario.

Atributos previstos:
- Identificador interno.
- Referencia única visible.
- Usuario solicitante.
- Pieza solicitada.
- Cantidad.
- Tarea de mantenimiento asociada.
- Estado actual.
- Fecha y hora de creación.
- Motivo de rechazo, cuando corresponda.
- Datos de las operaciones de gestión necesarios para mantener la trazabilidad.

Cada solicitud corresponde a una única pieza.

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

Esta entidad permitirá implementar el histórico de movimientos previsto en US-013. Su alcance definitivo dependerá de la implementación de esa historia.

## Relaciones entre entidades

- Un usuario puede crear varias solicitudes.
- Cada solicitud pertenece a un único usuario solicitante.
- Cada solicitud está asociada a una única pieza.
- Una pieza puede aparecer en varias solicitudes.
- Una pieza puede tener varios movimientos de inventario.
- Cada movimiento corresponde a una pieza y registra la operación que produjo el cambio.

Las restricciones de integridad deberán impedir referencias duplicadas y relaciones incoherentes.

## Gestión del inventario

Para evitar comprometer unidades que ya no están disponibles, Centinela distinguirá entre stock físico y stock reservado.

**Stock disponible = stock físico − unidades reservadas**

Las unidades reservadas corresponden a solicitudes aceptadas que todavía no se han entregado.

Las solicitudes pendientes no reservan stock. La aceptación de una solicitud debe comprobar la disponibilidad y reservar virtualmente la cantidad solicitada.

Cuando se registre una entrega, el sistema deberá:

1. Comprobar que la solicitud está en estado Aceptada.
2. Verificar que la operación puede completarse sin dejar el stock en negativo.
3. Descontar del stock físico la cantidad solicitada.
4. Cambiar el estado de la solicitud a Entregada.
5. Registrar el movimiento de inventario cuando corresponda.

El cambio de estado y la actualización del stock deben realizarse dentro de una única transacción de base de datos. Si una parte falla, la operación completa debe revertirse.

## Concurrencia e integridad

El sistema debe controlar las operaciones simultáneas que afecten a las mismas existencias.

Por ejemplo, si queda una única unidad disponible, no se pueden aceptar dos solicitudes que pretendan reservarla.

Para garantizarlo:
- La comprobación de disponibilidad y la reserva deben realizarse de forma segura frente a operaciones simultáneas.
- Las referencias de solicitud deben ser únicas.
- El stock no puede quedar en negativo.
- Una solicitud solo puede aceptarse, rechazarse o cancelarse si continúa pendiente.
- Una solicitud solo puede marcarse como entregada si está aceptada.
- Una entrega no puede descontar las existencias más de una vez.
- Las transiciones de estado deben respetar las reglas de negocio.

La técnica concreta de bloqueo, aislamiento o control de concurrencia se decidirá según el sistema gestor de bases de datos finalmente elegido.

## Trazabilidad y auditoría

La trazabilidad es uno de los principios fundamentales de Centinela y de Corvalen Dynamics.

Cada solicitud tendrá una referencia única que permitirá identificarla durante su ciclo de vida.

Las operaciones relevantes deberán conservar información suficiente para conocer qué ocurrió y cuándo. En particular, la aceptación y el rechazo deben registrar la fecha y hora, así como el usuario responsable. Los ajustes de stock deberán incluir un motivo obligatorio.

Si se implementa US-013, el histórico de movimientos será de solo lectura y recogerá las entregas y los ajustes manuales registrados desde la incorporación de esa funcionalidad.

## Organización del código

Se recomienda separar las responsabilidades del proyecto en los siguientes módulos conceptuales:

- **Presentación:** páginas, componentes y formularios.
- **Lógica de negocio:** validaciones, reglas de stock y gestión de solicitudes.
- **Acceso a datos:** consultas y operaciones de persistencia.
- **Modelos:** representación de usuarios, piezas, solicitudes y movimientos.
- **Pruebas:** comprobación del comportamiento esperado y de las reglas de negocio.

La estructura definitiva de carpetas, módulos y clases se documentará una vez acordada y aplicada en el repositorio.

## Tecnologías y herramientas

Las tecnologías concretas de implementación deberán registrarse cuando estén aprobadas por el equipo y sean compatibles con los requisitos de la asignatura.

La documentación técnica recogerá:
- Lenguajes de programación.
- Framework o tecnología web.
- Sistema gestor de bases de datos.
- Entorno de ejecución.
- Herramientas de pruebas y validación.
- Procedimiento de instalación y ejecución.
- Instrucciones necesarias para evaluar el incremento.

Las herramientas de trabajo acordadas son:

- **GitHub:** repositorio de código, especificaciones y Wiki.
- **Jira:** seguimiento de historias, tareas y planificación.
- **Discord:** comunicación del equipo.
- **Excel:** catálogo de requisitos, estimaciones y cálculos de capacidad.
- **ProjectLibre:** planificación temporal del proyecto.

## Flujo de trabajo del desarrollo

El desarrollo seguirá la siguiente secuencia:

1. Identificar la necesidad y vincularla a un objetivo.
2. Definir la historia de usuario y sus criterios de aceptación.
3. Revisar que cumple el Definition of Ready.
4. Estimar el esfuerzo y comprobar las dependencias.
5. Descomponer la historia en tareas.
6. Implementar el código y las pruebas correspondientes.
7. Revisar e integrar los cambios.
8. Verificar los criterios de aceptación y los requisitos no funcionales.
9. Actualizar la documentación y registrar las evidencias.
10. Comprobar que se cumple el Definition of Done.

Los agentes de revisión configurados en `.github/agents` podrán proponer mejoras sobre las especificaciones y la planificación. Sus propuestas se registrarán en la página «Revisión de IA y Trazabilidad Mínima», indicando la decisión tomada por el equipo y su justificación.

## Capacidad y planificación

El equipo tiene una capacidad nominal de 30 horas semanales: cinco integrantes con una dedicación acordada de seis horas por persona.

Tras descontar las ceremonias, la coordinación asociada a cada rol y el margen para imprevistos, la capacidad efectiva estimada es de **15,5 horas-persona por sprint semanal**.

Esta cifra será la referencia inicial para asignar historias al Sprint Backlog y evaluar la viabilidad del trabajo.

El núcleo formado por las historias Must have y Should have suma 48 horas-persona, equivalentes a aproximadamente 3,1 sprints de capacidad efectiva. El catálogo completo suma 88,5 horas-persona.

Estas cifras son estimaciones de esfuerzo. La duración real dependerá de las dependencias, la distribución de tareas, las pruebas, las revisiones y los posibles cambios de alcance.

## Responsabilidades técnicas y de calidad

El equipo distribuye las responsabilidades de la siguiente manera:

- **Product Owner:** mantiene y prioriza el Product Backlog, aclara las necesidades del producto y acepta o rechaza las funcionalidades terminadas.
- **Scrum Master:** facilita el proceso de trabajo, ayuda a eliminar bloqueos y vela por el cumplimiento de los acuerdos del equipo.
- **Tech Lead:** coordina las decisiones de arquitectura, establece los estándares de código y dirige las revisiones técnicas.
- **DevOps / QA:** coordina la estrategia de pruebas, los entornos y la comprobación de los requisitos no funcionales.
- **Developer:** implementa las funcionalidades y las pruebas asociadas, colaborando en la estimación y planificación técnica.

Las decisiones de producto corresponden al Product Owner y las decisiones técnicas se gestionan conforme a los acuerdos del equipo. Las decisiones relevantes y sus consecuencias deben documentarse.

## Decisiones técnicas pendientes

Se mantendrá un registro de las decisiones que todavía deban concretarse, incluyendo:

- Lenguaje y framework definitivos.
- Sistema gestor de bases de datos.
- Método de autenticación y autorización.
- Implementación de las transacciones y del control de concurrencia.
- Formato de las referencias de solicitud.
- Estructura final de módulos y carpetas.
- Estrategia de pruebas automatizadas.
- Procedimiento de instalación, ejecución y evaluación.

Cuando se tome una decisión, se documentarán la alternativa elegida, su justificación y los documentos afectados. Las decisiones importantes deberán conservarse en la Wiki para que puedan ser revisadas por el equipo y por terceros.