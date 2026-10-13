# Misión y objetivos

## Idea del producto

Centinela es una aplicación web para gestionar de forma sencilla y trazable el inventario y las solicitudes de repuestos de mantenimiento.

El personal técnico podrá consultar la disponibilidad de las piezas, conocer su ubicación, solicitar los repuestos que necesite indicando la tarea de mantenimiento asociada y consultar posteriormente el estado de sus solicitudes.

El personal de almacén podrá controlar el inventario y gestionar las solicitudes recibidas, manteniendo la coherencia entre las existencias y las operaciones realizadas.

## Problema que se quiere resolver

Una gestión del inventario fragmentada o principalmente manual puede provocar:

- Que el personal técnico desconozca si una pieza está disponible antes de desplazarse al almacén.
- Que se dupliquen solicitudes realizadas previamente por otros compañeros.
- Que no exista información clara sobre el estado de cada petición.
- Que la falta de piezas provoque retrasos en las tareas de mantenimiento.
- Que resulte difícil consultar solicitudes anteriores y reconstruir lo ocurrido.

Centinela busca centralizar este proceso y proporcionar información clara, consistente y trazable sobre el inventario y las solicitudes.

## Usuarios principales

**Personal técnico de mantenimiento:** necesita consultar y solicitar repuestos de manera autónoma, conocer su disponibilidad y realizar el seguimiento de sus peticiones.

**Personal de almacén y logística:** necesita mantener un control del inventario, revisar las solicitudes pendientes y registrar las decisiones y entregas realizadas.

## Propuesta de valor

Centinela reúne en una única aplicación la consulta del inventario, la solicitud de repuestos y el seguimiento de las peticiones.

La aplicación pretende ofrecer:

- Continuidad entre la búsqueda de una pieza, su solicitud y su entrega.
- Información comprensible sobre el stock disponible y la ubicación.
- Una referencia única para identificar cada solicitud.
- Información actualizada sobre el estado de las solicitudes al consultarlas.
- Un registro de las operaciones necesarias para facilitar el control del inventario.
- Una base de trabajo verificable que permita evaluar el producto de forma reproducible.

## Declaración de misión

La misión de Centinela es hacer que la gestión de repuestos de mantenimiento resulte comprensible, continua y fiable para el personal técnico, proporcionando al mismo tiempo una base tangible para que el personal de almacén controle el inventario y gestione las solicitudes de forma trazable.

## Experiencia deseada

Centinela debe ofrecer una experiencia:

- **Centrada:** orientada a las tareas principales del usuario.
- **Clara:** con información comprensible sobre la disponibilidad, los estados y los siguientes pasos.
- **Continua:** con un flujo coherente desde la consulta hasta la gestión de la solicitud.
- **Transparente:** comunicando el resultado de las operaciones.
- **Recuperable:** permitiendo corregir errores de entrada sin tener que empezar de nuevo cuando sea posible.
- **Fiable:** manteniendo la coherencia entre las solicitudes, las reservas y el stock.
- **Inclusiva:** facilitando el uso a personas con distintos niveles de familiaridad tecnológica.

## Objetivos del producto

### G-01. Autonomía del técnico

El técnico debe poder consultar la disponibilidad y solicitar una pieza sin depender de llamadas o correos electrónicos para realizar el proceso habitual.

### G-02. Visibilidad y control del inventario

El personal de almacén debe disponer de información clara sobre el stock y las solicitudes pendientes, de modo que pueda gestionar las peticiones y mantener el inventario coherente con las operaciones realizadas.

### G-03. Incremento revisable

Una persona que no haya implementado el producto debe poder instalar, ejecutar y evaluar de forma estable el incremento desarrollado siguiendo la documentación disponible.

Este objetivo incorpora la necesidad de que el proyecto sea verificable y reproducible, además de funcional.

## Indicadores de éxito

- **M-01 — Autonomía del técnico:** al menos cuatro de cada cinco participantes completan una solicitud de repuesto en menos de cinco minutos y sin ayuda.
- **M-02 — Comprensión de la información:** al menos cuatro de cada cinco participantes comprenden correctamente el estado del stock y de sus solicitudes.
- **M-03 — Reproducibilidad:** una persona que no haya implementado el producto puede seguir el guion de instalación y evaluación sin necesitar intervenciones no documentadas.
- **M-04 — Calidad:** no existe ningún defecto bloqueante abierto durante la revisión final.

## Alcance incluido

La primera versión incluye:

- **S-01:** un recorrido esencial y coherente para consultar y solicitar una pieza individual.
- **S-02:** un catálogo controlado de piezas e inventario completamente ficticios.
- **S-03:** las funciones de almacén imprescindibles para recibir, aceptar o rechazar solicitudes y marcar las entregas.
- Seguimiento del estado de las solicitudes.
- Referencias únicas para identificar las peticiones.
- Control de la coherencia entre las reservas y el stock disponible.
- Documentación y pruebas suficientes para evaluar el incremento desarrollado.

Las funcionalidades complementarias se incorporarán únicamente si están aprobadas y existe capacidad para realizarlas.

## Exclusiones

Quedan fuera del proyecto:

- **EX-01:** integración con sistemas reales de logística militar, ERP corporativos o proveedores externos.
- **EX-02:** gestión de compras, pagos, contratos o procesos formales de adquisición.

También quedan fuera de la primera versión las funcionalidades clasificadas como Won't have en el catálogo, como las notificaciones visuales automáticas, el indicador automático de stock bajo y la exportación de justificantes PDF.

## Supuestos

- El catálogo de piezas será limitado y conocido de antemano por el equipo.
- Cada solicitud corresponderá a una única pieza.
- Los usuarios tendrán acceso a un dispositivo con navegador web.
- El sistema contará con los datos necesarios para identificar las piezas y registrar las solicitudes.
- El personal de almacén será responsable de gestionar las solicitudes y registrar las entregas.

## Restricciones

- No se utilizarán datos reales de personal, unidades ni equipamiento militar.
- Se emplearán las tecnologías y convenciones aprobadas en la asignatura.
- El desarrollo deberá mantener la trazabilidad entre requisitos, tareas, código, pruebas y evidencias.
- Las funcionalidades deberán respetar el alcance aprobado y las prioridades acordadas.

## Trazabilidad

La cadena de trazabilidad del proyecto será:

Misión → objetivos → épicas → historias de usuario → tareas → código y pruebas → evidencias.

Toda funcionalidad deberá estar vinculada a una necesidad o requisito aprobado. Las funcionalidades que no contribuyan a los objetivos del producto quedarán fuera del alcance hasta que se apruebe un cambio.

## Gestión de cambios

Cualquier modificación de un objetivo, métrica, alcance, exclusión, supuesto o restricción deberá seguir este procedimiento:

1. Revisión de la propuesta por parte del equipo.
2. Decisión explícita del Product Owner.
3. Registro de la decisión y de su justificación.
4. Revisión del impacto sobre la planificación, las especificaciones, Jira y la capacidad disponible.
5. Actualización de todos los documentos y referencias afectados.

Las decisiones relevantes deberán quedar registradas para mantener la trazabilidad del proyecto.