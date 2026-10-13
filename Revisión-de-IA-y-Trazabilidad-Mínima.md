# Trazabilidad de Revisiones con IA

| Agente e ID | Entrada | Propuesta / Hallazgo | Justificación del Agente | Decisión del Equipo |
| :--- | :--- | :--- | :--- | :--- |
| `requirements-reviewer` (F-01) | EP-002, EP-003 | Clarificar cantidad en la entrega. | US-002 pide una cantidad, pero US-006 solo descuenta "1 unidad" por defecto. | **Aceptada con cambios.** Modificaremos la US-006 en Git para que descuente "la cantidad solicitada" y no solo 1. |
| `requirements-reviewer` (F-02) | EP-001, EP-002 | Definir momento exacto de la reserva de stock. | Hay ambigüedad entre "stock físico", "virtual" y concurrencia de envíos. | **Aceptada.** Añadiremos una regla de negocio aclarando que la reserva en firme se hace al "Aceptar" en almacén. |
| `requirements-reviewer` (F-03) | EP-003 | Arreglar dependencia cíclica en el rechazo. | US-005 (Rechazar) y US-010 (Motivo) tienen dependencias cruzadas que impiden el flujo. | **Aceptada.** Integraremos la obligación de poner el motivo directamente dentro de los Criterios de Aceptación de la US-005. |
| `requirements-reviewer` (F-04) | Archivos Git | No encuentra el archivo `goals.md`. | El agente no pudo validar los Goals porque no encontró la ruta. | **Rechazada (Falso positivo).** El archivo existe en `docs/specs/product/goals.md`. |
