# Práctica 5 · Monitorización con Grafana Cloud

> Proyecto **Centinela** · Grupo GA04 · Gestión de Proyectos Software
>
> **Dashboard público:** https://dreamynarwhal2201.grafana.net/public-dashboards/75b52131e97d4ee092804fcdf0893661

## 1. Objetivo y enfoque

El objetivo de la práctica es monitorizar el proyecto en ejecución con Grafana Cloud: conectar el proyecto a la nube, visualizar la evolución de su estado en un dashboard con al menos cuatro visualizaciones, generar tráfico para que muestre actividad real y publicar el dashboard con una URL pública.

**Decisión de enfoque.** Centinela es una aplicación **solo de frontend** (HTML, CSS y JavaScript; los datos se guardan en `localStorage`) y se ejecuta en local. No tiene backend ni microservicios, por lo que no tiene sentido el agente OpenTelemetry de Java ni las métricas de servidor que menciona la guía. En su lugar usamos **Grafana Faro**, la librería de observabilidad para frontend, que mide la actividad directamente desde el navegador.

El resultado es un dashboard de **10 paneles** que se actualiza cada 10 segundos y que muestra visitas, flujo de solicitudes, operaciones rechazadas, errores de JavaScript y tiempos de carga.

## 2. Arquitectura

```mermaid
flowchart LR
    A["Navegador<br/>Centinela + faro.js"] -->|"eventos, errores, rendimiento web"| B["Colector de Faro<br/>(Grafana Cloud)"]
    B --> C[("Loki<br/>logs")]
    C --> D["Dashboard<br/>10 paneles LogQL"]
    D --> E["URL pública<br/>(Share externally)"]
    G["generar-trafico.mjs<br/>(Playwright)"] -.->|"uso simulado"| A
```

| Elemento | Detalle |
|---|---|
| Stack de Grafana Cloud | `dreamynarwhal2201` (plan gratuito, región Francia: AWS `eu-west-3`) |
| Aplicación en Frontend Observability | `centinela-frontend` (entorno `practica`) |
| Origen de datos de los paneles | Loki (`grafanacloud-dreamynarwhal2201-logs`) |
| SDK de Faro | `@grafana/faro-web-sdk` 2.14.0, cargado desde jsDelivr |

## 3. Paso a paso

### 3.1 Cuenta y stack en Grafana Cloud
1. Registro en https://grafana.com con el plan gratuito. Al registrarse, Grafana crea automáticamente un stack con un nombre por defecto.
2. Se comprobó el stack en *My Account* y se usó tal cual.
3. Se invitó al resto del grupo desde *Administration → Users and access → Users → Invite user* con rol Administrador.

### 3.2 Aplicación en Frontend Observability
1. En el stack: *Frontend Observability → Create new*.
2. Nombre: `centinela-frontend`.
3. **CORS Allowed Origins:** `http://localhost:*` y `http://127.0.0.1:*`. Faro solo acepta datos de los orígenes permitidos, por eso la web debe servirse por `http://localhost` y no abriendo los HTML con doble clic (`file://`).
4. En *Web SDK Configuration* se copia la URL del colector, que se usa en `faro.js`. No es un secreto: va dentro del código del frontend y queda protegida por la lista de orígenes.

### 3.3 Instrumentación del código
Se añadieron cambios en `src/`, sin tocar `app.js`:

- **`src/faro.js` (nuevo):** carga el SDK de Faro (versión fijada a 2.14.0), lo inicializa con la URL del colector y registra los eventos de negocio.
- **Las 6 páginas HTML** (`index`, `catalogo`, `solicitar`, `mis-solicitudes`, `almacen`, `historico`): una línea nueva en el `<head>`, `<script src="faro.js"></script>`.

`faro.js` envuelve las funciones de `app.js` (`crearSolicitud`, `aceptarSolicitud`…) desde fuera, de modo que no hay que modificar la lógica de la aplicación y se evitan conflictos de merge.

Faro envía automáticamente sesiones, errores de JavaScript y rendimiento web (Core Web Vitals). Además, `faro.js` registra estos **eventos propios**:

| Evento | Cuándo se envía |
|---|---|
| `pagina_vista` | Cada carga de página (atributo `pagina`) |
| `solicitud_creada` | Se crea una solicitud (pieza, cantidad, id) |
| `solicitud_aceptada`, `solicitud_rechazada`, `solicitud_entregada`, `solicitud_cancelada` | Cambios de estado de una solicitud |
| `pieza_creada`, `stock_ajustado` | Operaciones de almacén |
| `operacion_rechazada` | Una operación falla (validación, stock insuficiente, estado no permitido) |

No se envía el nombre de usuario ni otros datos personales.

**Deduplicación.** Por defecto Faro descarta un evento idéntico al anterior. Eso hacía que dos rechazos seguidos o dos recargas de la misma página contaran como una sola. Se corrigió pasando `skipDedupe: true` a cada evento, para que los recuentos sean exactos.

### 3.4 Ejecutar la aplicación en local
```bash
cd src
python -m http.server 8000
```
y abrir `http://localhost:8000`. Es imprescindible usar un navegador sin bloqueador de anuncios para esa página (ver el apartado de problemas encontrados).

### 3.5 Verificación en Grafana
- En *Frontend Observability → centinela-frontend* aparecen sesiones, cargas de página y las métricas de rendimiento.
- Para ver los datos en bruto: *Explore*, data source `grafanacloud-dreamynarwhal2201-logs`, rango de tiempo reciente y la consulta:
```
{app_id="4", kind="event"} | logfmt event_name | event_name=~"solicitud_.*|pieza_creada|stock_ajustado|operacion_rechazada"
```
Cada línea es un registro en formato logfmt con campos como `event_name=solicitud_creada` y `event_data_solicitud_id=SOL-004`.

### 3.6 Dashboard
El dashboard se llama **GPS · GA04 · Centinela — Salud del frontend**, se refresca cada 10 s y su rango por defecto es de 6 horas. Su definición está en el repositorio, en `monitoring/dashboard.json` (se importa desde *Dashboards → New → Import* eligiendo el data source de Loki).

| # | Panel | Tipo | Qué muestra |
|---|---|---|---|
| 1 | Sesiones | Stat | Sesiones de usuario iniciadas |
| 2 | Cargas de página | Stat | Páginas cargadas (evento `pagina_vista`) |
| 3 | Solicitudes creadas | Stat | Solicitudes creadas con éxito |
| 4 | Errores JavaScript | Stat | Excepciones capturadas en el navegador |
| 5 | Cargas de página por página | Serie temporal | Evolución de las visitas a cada página |
| 6 | Flujo de solicitudes por estado | Serie temporal | Creación, aceptación, rechazo, entrega y cancelación |
| 7 | Operaciones de negocio (total) | Bar gauge | Recuento de cada operación en el rango |
| 8 | Operaciones rechazadas por tipo | Bar gauge | Validaciones fallidas o estados no permitidos |
| 9 | Tiempo de carga por página (ms) | Serie temporal | Tiempo medio de carga de cada página |
| 10 | Actividad en directo | Logs | Últimos eventos de negocio recibidos |


**Consultas LogQL utilizadas**

Panel 1 · Sesiones
```
sum(count_over_time({app_id="4", kind="event"} |= "event_name=session_start" [$__range])) or vector(0)
```
Panel 2 · Cargas de página
```
sum(count_over_time({app_id="4", kind="event"} |= "event_name=pagina_vista" [$__range])) or vector(0)
```
Panel 3 · Solicitudes creadas
```
sum(count_over_time({app_id="4", kind="event"} |= "event_name=solicitud_creada" [$__range])) or vector(0)
```
Panel 4 · Errores JavaScript
```
sum(count_over_time({app_id="4", kind="exception"} [$__range])) or vector(0)
```
Panel 5 · Cargas de página por página
```
sum by (event_data_pagina) (count_over_time({app_id="4", kind="event"} | logfmt event_name, event_data_pagina | event_name="pagina_vista" [$__auto]))
```
Panel 6 · Flujo de solicitudes por estado
```
sum by (event_name) (count_over_time({app_id="4", kind="event"} | logfmt event_name | event_name=~"solicitud_.*" [$__auto]))
```
Panel 7 · Operaciones de negocio (total)
```
sum by (event_name) (count_over_time({app_id="4", kind="event"} | logfmt event_name | event_name=~"solicitud_creada|solicitud_aceptada|solicitud_rechazada|solicitud_entregada|solicitud_cancelada|pieza_creada|stock_ajustado|operacion_rechazada" [$__range]))
```
Panel 8 · Operaciones rechazadas por tipo
```
sum by (event_data_operacion) (count_over_time({app_id="4", kind="event"} | logfmt event_name, event_data_operacion | event_name="operacion_rechazada" [$__range]))
```
Panel 9 · Tiempo de carga por página
```
avg by (page_id) (avg_over_time({app_id="4", kind="event"} |= "event_name=faro.performance.navigation" | logfmt page_id, event_data_pageLoadTime | unwrap event_data_pageLoadTime [$__auto]))
```
Panel 10 · Actividad en directo
```
{app_id="4", kind="event"} | logfmt event_name, page_id | event_name=~"solicitud_creada|solicitud_aceptada|solicitud_rechazada|solicitud_entregada|solicitud_cancelada|pieza_creada|stock_ajustado|operacion_rechazada" | line_format "{{.event_name}}  ·  {{.page_id}}"
```

### 3.7 Generación de tráfico
Como Centinela solo se ejecuta en local y Faro envía datos desde un navegador, no basta con lanzar peticiones HTTP. Se creó un generador en `scripts/`:

- `generar-trafico.mjs`: abre Centinela en un navegador real (Edge o Chrome, con Playwright Core), navega por las páginas y repite ciclos de uso. También arranca un servidor estático sobre `src/` si no hay uno.
- `acciones-pagina.mjs`: operaciones de negocio que se ejecutan dentro de la página (crear solicitudes válidas e inválidas, aceptar, rechazar, entregar, cancelar, crear piezas y ajustar stock).

```bash
cd scripts
npm install
node generar-trafico.mjs --minutos 10 --ritmo 20
node generar-trafico.mjs --ver        # muestra la ventana del navegador
```

**Aviso:** es tráfico **simulado**. Llama a las propias funciones de la aplicación dentro de un navegador real, por lo que Faro lo trata igual que el uso de una persona, pero no es uso humano. Además de esto, el grupo usó la aplicación con normalidad en sus ordenadores. Cada navegador lanzado por el script tiene su propio `localStorage`, así que no afecta a los datos de cada persona.

### 3.8 Publicación del dashboard
1. Rango por defecto del dashboard en **Last 6 hours** y guardado (*Edit → Save dashboard*), para que la vista pública muestre histórico.
2. *Share → Share externally → Link access: Anyone with the link* y aceptar la confirmación.
3. Se activó **Enable time range** para que quien abra el enlace pueda cambiar el rango.
4. URL generada: https://dreamynarwhal2201.grafana.net/public-dashboards/75b52131e97d4ee092804fcdf0893661

Se comprobó que funciona desde una ventana de incógnito, sin sesión de Grafana, con los 10 paneles mostrando datos. La vista pública es de solo lectura y solo ejecuta las consultas guardadas en el dashboard.

## 4. Problemas encontrados y soluciones

| Problema | Causa | Solución |
|---|---|---|
| `net::ERR_BLOCKED_BY_CLIENT` al enviar datos a Faro | Un bloqueador de anuncios del navegador bloquea los colectores de telemetría | Desactivarlo en `localhost` o usar un perfil sin extensiones. El generador de tráfico usa un perfil limpio |
| Error *Invalid redirect URI* al entrar en Grafana tras renombrar el stack | El inicio de sesión (OAuth) seguía apuntando a la URL antigua | Se volvió al nombre original del stack |
| Los datos no llegaban abriendo los HTML con doble clic | Con `file://` el navegador no envía un origen válido y el colector aplica CORS | Servir la web por `http://localhost` |
| Las consultas con `service_name` no devolvían datos | En los logs de Faro la etiqueta real es `app_id` (y `app`), no `service_name` | Se usa `{app_id="4"}` en las consultas |
| Recuentos más bajos de lo esperado | Deduplicación por defecto de Faro | `skipDedupe: true` en cada evento |

## 5. Limitaciones y posibles mejoras

- **Los datos solo existen mientras se usa la aplicación**, porque se ejecuta en local. Si nadie la usa durante días, el dashboard solo mostrará el histórico anterior.
- **Retención de logs limitada** en el plan gratuito de Grafana Cloud: los datos antiguos desaparecen pasado un tiempo.
- **No hay backend**, así que no se monitorizan métricas de servidor (latencia HTTP, memoria, etc.) como las de la guía. Si el proyecto tuviera backend, se añadiría el agente OpenTelemetry.
- La URL del colector de Faro es visible en el código del frontend; la protege la lista de orígenes permitidos.
- Mejora posible: alertas en Grafana cuando suban los errores o las operaciones rechazadas.

## 6. Mantenimiento

- Si se modifica el dashboard desde la interfaz de Grafana, hay que exportarlo de nuevo (*Share → Export → Export as JSON*, con **Export the dashboard to use in another instance**) y actualizar `monitoring/dashboard.json`.
- El token OTLP de la guía no se usa en este proyecto. Si se generó uno, puede revocarse.

## 7. Reparto de tareas

| Tarea | Responsable |
|---|---|
| Stack y aplicación en Grafana | Alfonso Canal Sánchez |
| Instrumentación con Faro (`faro.js` y HTML) | Elena Cancho González |
| Dashboard y consultas | Adolfo Lozano López |
| Generador de tráfico | Jorge Acedo Guerra |
| Wiki y revisión final | Sergio Jiménez Cruces |