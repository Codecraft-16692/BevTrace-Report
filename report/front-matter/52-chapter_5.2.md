## 5.2. Landing Page, Services & Applications Implementation.

### 5.2.1. Sprint 1

El primer sprint constituyó el punto de partida de la implementación de BevTrace. En esta etapa el alcance se concentró en la Landing Page y en comunicar de forma comprensible la propuesta de valor dirigida a los jefes y gerentes de logística y a los operarios y supervisores de almacén. Se priorizó disponer de una presencia web que explicara la problemática del inventario, las mermas, los despachos y la trazabilidad de las bebidas en envases PET, antes de implementar los flujos operativos internos del producto. Esta decisión permitió separar el trabajo de comunicación comercial del desarrollo posterior de la aplicación.

El aporte principal de este incremento fue establecer una primera estructura navegable, una identidad visual y una presentación de las capacidades previstas del sistema. La descripción se sustenta en la revisión y retrospectiva del Sprint 2 (sección 5.2.2.1), las historias del Capítulo III y el historial de la Landing Page.

#### 5.2.1.1. Sprint Planning 1

La prioridad recuperada de esta etapa fue trasladar la propuesta del Capítulo I al sitio web público, con énfasis en US19 (conocer la propuesta de valor de BevTrace) y US20 (suscripción a información comercial). El cuadro resume la información histórica disponible para esta etapa.

| Sprint Planning 1 | Información histórica |
|---|---|
| Sprint Planning Background | Primera implementación del sitio web estático y comunicación de la propuesta a los segmentos objetivo. |
| Date, Time, Location | Sin registro histórico disponible. |
| Prepared By / Attendees | Registro de asistentes no disponible. |
| Previous Sprint Review / Retrospective | No aplica como revisión de un sprint de implementación anterior. |
| Sprint Goal | Objetivo identificado a partir de US19, US20 y la revisión del Sprint 1: presentar el valor del producto y orientar al visitante hacia el siguiente paso de interés comercial. |
| Sprint Velocity / Sum of Story Points | Estimación histórica no registrada. |

**Sprint Goal (síntesis retrospectiva):**

- **Our focus is on** presenting BevTrace's value proposition through a navigable public landing page for the beverage distribution sector.
- **We believe it delivers** a clearer understanding of inventory, dispatch and traceability needs **to** logistics managers and warehouse operators.
- **This will be confirmed when** a visitor can identify the target audience, understand the proposed benefits and navigate to the relevant product and contact sections.

El primer incremento se enfocó en comunicar la propuesta comercial. La operación de almacenes, los servicios REST y la telemetría corresponden al desarrollo funcional de las siguientes etapas.

#### 5.2.1.2. Aspect Leaders and Collaborators

En esta etapa los aspectos de trabajo pueden identificarse como contenido de la propuesta, diseño visual, implementación HTML/CSS/JavaScript y organización de los recursos del sitio. El historial inicial registra a Mauricio Castillo (M4uricioCastillo) como autor del primer commit verificable de la Landing Page. Su aporte registrado corresponde a la incorporación de los archivos iniciales del sitio. La distribución formal de liderazgo se describe en las matrices de los sprints posteriores.

La retrospectiva recogida en el Sprint 2 indica que las contribuciones iniciales se concentraron en pocos integrantes y ramas. Esa experiencia motivó una separación más clara de responsabilidades por funcionalidad y bounded context, el uso de feature branches, Conventional Commits y Pull Requests. La composición del equipo evolucionó a lo largo de las entregas.

#### 5.2.1.3. Sprint Backlog 1

A partir de las historias identificadas en la revisión del Sprint 1 y de los archivos de la primera versión disponible, se presenta el alcance histórico del incremento y su relación con las actividades de implementación.

| User Story | Actividad | Evidencia y alcance |
|---|---|---|
| US19 — Conocer la propuesta de valor | Presentar la problemática, la solución y sus beneficios para ambos segmentos. | Las secciones hero, problema, solución, funcionalidades y segmentos están presentes en el HTML inicial. |
| US19 | Organizar la navegación y la identidad visual. | El HTML incluye enlaces internos, menú, selección de idioma y llamados a la acción; se conservan hojas de estilos y recursos de marca. |
| US19 | Presentar información del equipo y el dominio del producto. | Secciones de equipo, dominios y pie de página de la revisión histórica. |
| US20 — Suscripción a información comercial | Orientar al visitante hacia el contacto o solicitud de demostración. | Se verifica el llamado a la acción de solicitud de demo y los enlaces internos. La revisión posterior menciona un formulario; la versión inicial evidencia el llamado a la acción y la navegación comercial. |

La relación del Product Backlog vigente puede consultarse en [3.3. Product Backlog](33-chapter_3.3.md). La tabla se centra en el alcance documentado de las historias y su relación con el código histórico.

#### 5.2.1.4. Development Evidence for Sprint Review

El primer commit verificable de [BevTrace-LandingPage](https://github.com/Codecraft-16692/BevTrace-LandingPage) es [356c0d6a](https://github.com/Codecraft-16692/BevTrace-LandingPage/commit/356c0d6a0f3932d0f0bd7fe1f473c05f989164f7), registrado por Mauricio Castillo el 23/09/2026 (UTC). La planificación del Sprint 2 consigna el 22/09/2026. La revisión del 23/09/2026 constituye la primera publicación del código disponible en el historial del repositorio.

| Recurso histórico | Aporte al incremento |
|---|---|
| [index.html](https://github.com/Codecraft-16692/BevTrace-LandingPage/blob/356c0d6a0f3932d0f0bd7fe1f473c05f989164f7/index.html) | Estructura del sitio, navegación, textos, segmentos, propuesta de valor, equipo y CTA. |
| [css/styles.css](https://github.com/Codecraft-16692/BevTrace-LandingPage/blob/356c0d6a0f3932d0f0bd7fe1f473c05f989164f7/css/styles.css) | Presentación visual del sitio inicial. |
| [js/main.js](https://github.com/Codecraft-16692/BevTrace-LandingPage/blob/356c0d6a0f3932d0f0bd7fe1f473c05f989164f7/js/main.js) | Comportamientos de interacción del sitio. |
| [assets](https://github.com/Codecraft-16692/BevTrace-LandingPage/tree/356c0d6a0f3932d0f0bd7fe1f473c05f989164f7/assets) | Logos, fotografías de equipo y recursos audiovisuales de la versión. |
| [README.md](https://github.com/Codecraft-16692/BevTrace-LandingPage/blob/356c0d6a0f3932d0f0bd7fe1f473c05f989164f7/README.md) | Documentación del proyecto en su versión inicial. |

La separación de contenido, estilos, comportamiento y recursos permitió mantener el sitio como un producto estático independiente de los Web Services. Esta base facilitó que la evolución de la Landing Page pudiera desarrollarse en paralelo con la implementación de la experiencia operativa de BevTrace.

#### 5.2.1.5. Execution Evidence for Sprint Review

El recorrido recuperable a partir de la versión histórica comienza con la presentación de BevTrace, continúa por la explicación del problema y la propuesta de solución, muestra los módulos previstos y los segmentos a los que se dirige el producto, y finaliza en las secciones de equipo y llamado a la acción. Los enlaces internos y controles de idioma incluidos en el código permiten identificar las rutas de navegación previstas. Para reproducir esta versión se puede clonar el repositorio, seleccionar el commit 356c0d6a y abrir el archivo index.html mediante un servidor web estático local. El recorrido descrito corresponde a la navegación prevista en esta versión del sitio.

<div align="center">
  <img src="../assets/Chapter5/sprint1/landing-historical-reconstruction.png" alt="Landing Page del Sprint 1" width="90%">
  <p><em>Figura: Landing Page del Sprint 1</em></p>
</div>

#### 5.2.1.6. Services Documentation Evidence for Sprint Review

El producto de software de esta etapa corresponde a un sitio web estático. Su documentación técnica se concentra en el repositorio y en los archivos que definen su estructura y comportamiento. Estos aspectos se desarrollan en las etapas posteriores descritas en las secciones 5.2.2 y 5.2.3.

#### 5.2.1.7. Software Deployment Evidence for Sprint Review

El repositorio histórico permite obtener y reproducir el sitio estático sin requerir los servicios de negocio de la aplicación. La [Landing Page vigente](https://bev-trace-landing-page.vercel.app) se encuentra referenciada en las secciones de despliegue posteriores del informe. El enlace corresponde al despliegue vigente; la revisión histórica del sitio puede consultarse mediante el repositorio.

#### 5.2.1.8. Team Collaboration Insights during Sprint

El historial temprano del sitio muestra una incorporación inicial concentrada en un commit. La revisión del Sprint 1 consignada en el Sprint Planning 2 identifica la comunicación de la propuesta de valor como el resultado principal y la retrospectiva destaca oportunidades de mejora en la distribución del trabajo y el uso de ramas. La evidencia histórica se puede consultar en el [commit inicial y sus archivos](https://github.com/Codecraft-16692/BevTrace-LandingPage/commit/356c0d6a0f3932d0f0bd7fe1f473c05f989164f7) y en el [historial del repositorio](https://github.com/Codecraft-16692/BevTrace-LandingPage/commits/main/). El historial de commits constituye la referencia disponible para la colaboración registrada en esta etapa.

Como aprendizaje de la etapa inicial, el equipo identificó la necesidad de separar los aspectos de implementación, establecer responsables y registrar avances mediante ramas y tareas de seguimiento. En el Sprint 2, estas mejoras se reflejaron en la organización por contextos, la construcción de una aplicación navegable y la utilización de una Mock API para desarrollar los flujos antes de integrar los servicios reales. Así, el Sprint 1 aportó la base de comunicación del producto, mientras que los sprints posteriores concentraron el incremento funcional.

### 5.2.2. Sprint 2

<p align="justify">
Durante el Sprint 2, el equipo CodeCraft se enfocó en el desarrollo de la primera versión de la <strong>FrontEnd Web Application</strong> de BevTrace, construida como una SPA en <strong>Angular 21</strong> con Angular Material. Este sprint permitió transformar la propuesta de valor presentada en la Landing Page en una experiencia interna navegable para los usuarios de la distribución de bebidas: el <em>Warehouse Operator</em>, el <em>Logistics Manager</em> y el <em>Administrador</em>.
</p>

<p align="justify">
El desarrollo abarcó los nueve contextos de la SPA definidos en el Capítulo IV: <strong>Shared</strong>, <strong>IAM</strong>, <strong>Subscription</strong>, <strong>Inventory</strong>, <strong>Dispatch</strong>, <strong>Traceability</strong>, <strong>Telemetry</strong>, <strong>Incident</strong> y <strong>Analytics</strong>. Cada contexto se organizó con las capas <code>domain</code>, <code>application</code>, <code>infrastructure</code> y <code>presentation</code>, siguiendo el enfoque DDD. La aplicación cuenta con soporte bilingüe ES/EN mediante <code>ngx-translate</code> y aplica la guía de estilos del Capítulo IV (Roboto, paleta Azul Petróleo/Azul Cian y espaciado base de 8px).
</p>

<p align="justify">
Para este entregable, los datos se obtienen de una <strong>Mock API</strong> construida con <code>json-server</code> y desplegada en <strong>Railway</strong>, que expone los recursos de todos los contextos bajo el prefijo <code>/api/v1</code>. La Frontend Web Application se encuentra desplegada en <strong>Vercel</strong>. El desarrollo de los Web Services reales se abordará en sprints posteriores.
</p>

<p><strong>Repositorio Frontend:</strong> <a href="https://github.com/Codecraft-16692/BevTrace-FrontEnd" target="_blank">https://github.com/Codecraft-16692/BevTrace-FrontEnd</a></p>
<p><strong>Repositorio Mock API (carpeta <code>server</code>):</strong> <a href="https://github.com/Codecraft-16692/BevTrace-BackEnd" target="_blank">https://github.com/Codecraft-16692/BevTrace-BackEnd</a></p>
<p><strong>Frontend Web Application desplegada (Vercel):</strong> <a href="https://bev-trace-front-end.vercel.app" target="_blank">https://bev-trace-front-end.vercel.app</a></p>
<p><strong>Mock API desplegada (Railway):</strong> <a href="https://bevtrace-backend-production.up.railway.app/api/v1" target="_blank">https://bevtrace-backend-production.up.railway.app/api/v1</a></p>

#### 5.2.2.1. Sprint Planning 2

<table border="1" cellpadding="4" cellspacing="0">
  <thead>
    <tr><th colspan="2" style="text-align:center;">Sprint Planning Sprint 2</th></tr>
  </thead>
  <tbody>
    <tr><td colspan="2" style="text-align:center;"><strong>Sprint Planning Background</strong></td></tr>
    <tr><td>Date</td><td>22/09/2026</td></tr>
    <tr><td>Time</td><td>4:00 p.m.</td></tr>
    <tr><td>Location</td><td>WhatsApp, Microsoft Teams y Class (UPC)</td></tr>
    <tr><td>Prepared By</td><td>Castillo Yataco, Mauricio Sebastian</td></tr>
    <tr>
      <td>Attendees (to planning meeting)</td>
      <td>
        Castillo Yataco, Mauricio Sebastian<br>
        Heredia Hoyos, Danitza Ivonne<br>
        Ochoa Prado, Enrique Augusto
      </td>
    </tr>
    <tr><td colspan="2" style="text-align:center;"><strong>Sprint 1 Review Summary</strong></td></tr>
    <tr>
      <td colspan="2" align="justify">
        Se completó el desarrollo de la Landing Page de BevTrace, que presenta la propuesta de valor y los beneficios de la plataforma por segmento (US19) y el formulario de suscripción a información comercial (US20). Durante la revisión se confirmó que la página comunica con claridad el valor del producto a los visitantes externos y los redirige hacia la aplicación web.
      </td>
    </tr>
    <tr><td colspan="2" style="text-align:center;"><strong>Sprint 1 Retrospective Summary</strong></td></tr>
    <tr>
      <td colspan="2" align="justify">
        El equipo identificó que el trabajo del Sprint 1 se concentró en pocas ramas y pocos integrantes. Además, el retiro del curso de uno de los integrantes redujo el equipo a tres personas, por lo que se acordó redistribuir las responsabilidades por bounded context para el Sprint 2. Como acciones de mejora se acordó aplicar GitFlow con una rama <code>feature/*</code> por contexto, usar Conventional Commits en todos los aportes e integrar los cambios mediante Pull Requests hacia <code>develop</code>.
      </td>
    </tr>
    <tr><td colspan="2" style="text-align:center;"><strong>Sprint Goal &amp; User Stories</strong></td></tr>
    <tr>
      <td colspan="2" align="justify">
        <strong>Sprint 2 Goal (Outcome–Impact–Customer–Confirmation):</strong><br><br>
        <em>Our focus is on allowing warehouse operators and logistics managers to explore the main BevTrace operational workflows through the first navigable Angular web application.</em><br><br>
        <em>We believe it delivers a clearer understanding of how Warehouse Operators and Logistics Managers would manage inventory, dispatches, route traceability, device telemetry, incidents and logistics indicators in their daily work, by letting them simulate the complete distribution flow from a unified interface.</em><br><br>
        <em>This will be confirmed when a user can sign in or sign up, review the subscription plans, register batches and waste, reconcile the inventory, schedule and validate a dispatch, follow a batch in transit, check the connectivity of devices, review incidents and corrective actions, consult the logistics KPIs, switch between English and Spanish, and use the deployed version connected to the Mock API.</em>
      </td>
    </tr>
    <tr><td>Sprint 2 Velocity</td><td>64 Story Points</td></tr>
    <tr>
      <td>Sum of Story Points</td>
      <td>64 SP (Inventory: 13 · Dispatch: 13 · Traceability: 16 · Telemetry: 5 · Incident: 9 · Analytics: 8)</td>
    </tr>
  </tbody>
</table>

#### 5.2.2.2. Aspect Leaders and Collaborators

<p align="justify">
En esta sección se presenta la matriz <strong>Leadership-and-Collaboration (LACX)</strong> del Sprint 2. Su propósito es identificar los aspectos principales del sprint y asignar responsabilidades de liderazgo (<strong>L</strong>) y colaboración (<strong>C</strong>) para fortalecer la coordinación y trazabilidad del trabajo dentro del equipo CodeCraft. Los aspectos se derivan del Sprint 2 Goal:
</p>

<ul>
  <li><strong>Shared, Inventory, Dispatch &amp; Analytics:</strong> layout, internacionalización y clases base; gestión de lotes, mermas, discrepancias y conciliación; programación y validación de despachos; reporte de indicadores logísticos.</li>
  <li><strong>IAM, Subscription &amp; Incident:</strong> autenticación y roles; planes y suscripción; detección, resolución y acciones correctivas de incidencias.</li>
  <li><strong>Traceability, Telemetry &amp; Mock API:</strong> seguimiento de lotes en tránsito, checkpoints, conectividad de dispositivos y servidor de datos de prueba (carpeta <code>server</code>).</li>
</ul>

<table border="1" cellpadding="4" cellspacing="0" align="center">
  <thead>
    <tr>
      <th>Team Member (Last Name, First Name)</th>
      <th>GitHub Username</th>
      <th>Shared, Inventory, Dispatch &amp; Analytics</th>
      <th>IAM, Subscription &amp; Incident</th>
      <th>Traceability, Telemetry &amp; Mock API</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>Castillo Yataco, Mauricio Sebastian</td><td>M4uricioCastillo</td><td>L</td><td>C</td><td>C</td></tr>
    <tr><td>Heredia Hoyos, Danitza Ivonne</td><td>UDnTzh</td><td>C</td><td>L</td><td>C</td></tr>
    <tr><td>Ochoa Prado, Enrique Augusto</td><td>EnriqueO-18</td><td>C</td><td>C</td><td>L</td></tr>
  </tbody>
</table>

<ul>
  <li><strong>L</strong> = Líder del aspecto</li>
  <li><strong>C</strong> = Colaborador en el aspecto</li>
</ul>

#### 5.2.2.3. Sprint Backlog 2

<p align="justify">
El Sprint Backlog 2 reúne las historias de usuario y tareas necesarias para implementar la primera versión de la Frontend Web Application de BevTrace, organizadas por bounded context. Las historias de usuario provienen del Product Backlog del Capítulo III y las tareas son monitoreadas mediante <strong>Jira</strong>.
</p>

<p><strong>Tablero del Sprint 2 en Jira:</strong> <a href="https://acortar.link/3wP02w" target="_blank">https://acortar.link/3wP02w</a></p>

<div align="center">
  <img src="../assets/Chapter5/sprint2-board.png" alt="Sprint 2 Board Screenshot" width="100%">
  <p><em>Figura: Tablero del Sprint 2 en Jira (Proyecto BevTrace)</em></p>
</div>

<table border="1" cellpadding="4" cellspacing="0">
  <thead>
    <tr><th colspan="8" style="text-align:center;">Sprint # 2</th></tr>
    <tr><th colspan="2">User Story</th><th colspan="6">Work-Item / Task</th></tr>
    <tr>
      <th>Id</th><th>Title</th><th>Id</th><th>Title</th><th>Description</th>
      <th>Estimation (Hours)</th><th>Assigned To</th><th>Status (To-do / In-Process / To-Review / Done)</th>
    </tr>
  </thead>
  <tbody>
    <tr><td rowspan="3">—</td><td rowspan="3">Componentes base y layout principal (Shared)</td><td>T201</td><td>Implementar clases base de consumo de API</td><td>Crear <code>BaseApiEndpoint</code> y <code>BaseStore</code> (signals) con manejo centralizado de errores y notificaciones.</td><td>5h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td>T202</td><td>Implementar layout, toolbar, sidebar y footer</td><td>Desarrollar el layout principal con toolbar, sidebar, dashboard principal, vista 404, componentes de banner y chips de estado, y el mapa de ruta, aplicando la paleta (Azul Petróleo / Azul Cian) y la tipografía Roboto de la guía de estilos.</td><td>6h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td>T203</td><td>Implementar internacionalización ES/EN y selector de idioma</td><td>Configurar ngx-translate, los archivos de traducción en español e inglés y el selector de idioma para todas las vistas.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td rowspan="3">—</td><td rowspan="3">Identidad y acceso (IAM)</td><td>T204</td><td>Implementar gestión de roles y validación de credenciales</td><td>Crear entidades <code>User</code> y <code>Role</code> y las reglas de validación (correo con "@"; contraseña de más de 8 caracteres, con al menos una mayúscula y un número).</td><td>4h</td><td>Heredia, Danitza</td><td>Done</td></tr>
    <tr><td>T205</td><td>Implementar vistas sign-in y sign-up</td><td>Desarrollar los formularios de inicio de sesión y registro con validaciones y selección de rol.</td><td>4h</td><td>Heredia, Danitza</td><td>Done</td></tr>
    <tr><td>T206</td><td>Implementar gestión de usuarios y sesión</td><td>Desarrollar el store de autenticación, la gestión de usuarios, la sesión y el guard de rutas según rol.</td><td>4h</td><td>Heredia, Danitza</td><td>Done</td></tr>
    <tr><td rowspan="2">—</td><td rowspan="2">Suscripciones y planes (Subscription)</td><td>T207</td><td>Implementar entidades, API y store de Subscription</td><td>Crear entidades <code>SubscriptionPlan</code>, <code>Subscription</code> y <code>Payment</code>, con endpoints, assemblers y store.</td><td>4h</td><td>Heredia, Danitza</td><td>Done</td></tr>
    <tr><td>T208</td><td>Implementar vistas de planes y suscripción</td><td>Desarrollar la gestión de planes y de la suscripción vigente, el checkout y pago con tarjeta (se conservan solo los últimos cuatro dígitos), la facturación, las solicitudes de contacto y la suscripción al boletín.</td><td>4h</td><td>Heredia, Danitza</td><td>Done</td></tr>
    <tr><td rowspan="3">US01</td><td rowspan="3">Registro automático de ingreso de lote</td><td>T209</td><td>Implementar modelos de dominio de Inventory</td><td>Crear las entidades ProductBatch, BeverageProduct y WarehouseZone con sus reglas de dominio.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td>T210</td><td>Implementar API, assemblers y store de Inventory</td><td>Configurar los endpoints, DTOs y assemblers de productos, lotes y zonas, y el store basado en signals.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td>T211</td><td>Implementar vista de ingreso de lote</td><td>Desarrollar el registro de ingreso por código de lote, con rechazo y solicitud de verificación manual si el código no es válido.</td><td>5h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td rowspan="2">US02</td><td rowspan="2">Alerta de discrepancia de inventario</td><td>T212</td><td>Implementar modelos e infraestructura de conciliación y discrepancias</td><td>Definir las entidades de conciliación y discrepancia con su lógica y configurar sus endpoints y assemblers.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td>T213</td><td>Implementar vista de discrepancias</td><td>Desarrollar la lista de discrepancias entre cantidad esperada y contada, con estado y nota de resolución.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td rowspan="2">US03</td><td rowspan="2">Registro de mermas de producto</td><td>T214</td><td>Implementar modelo y endpoints de mermas</td><td>Definir el modelo de registro de merma y configurar sus endpoints y assembler.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td>T215</td><td>Implementar formulario y listado de mermas</td><td>Desarrollar el registro de merma (lote, cantidad y motivo) y su listado.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td rowspan="1">US04</td><td rowspan="1">Conciliación de inventario físico</td><td>T216</td><td>Implementar vista de conciliación</td><td>Desarrollar la confirmación de la conciliación y el porcentaje de exactitud (ERI).</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td rowspan="3">US05</td><td rowspan="3">Programación de un despacho</td><td>T217</td><td>Implementar modelos de dominio de Dispatch</td><td>Crear las entidades DispatchOrder y CargoAssignment con sus comandos y reglas de asignación de carga.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td>T218</td><td>Implementar API, assemblers y store de Dispatch</td><td>Configurar los endpoints, DTOs y assemblers de órdenes y carga, y el store de Dispatch.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td>T219</td><td>Implementar vista de programación de despacho</td><td>Desarrollar el formulario para programar un despacho (lotes, destino, fecha y prioridad) y la lista de órdenes.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td rowspan="2">US06</td><td rowspan="2">Asignación de vehículo a despacho</td><td>T220</td><td>Implementar modelos e infraestructura de flota y destinos</td><td>Crear las entidades TransportVehicle, Driver y DeliveryDestination con sus endpoints y assemblers.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td>T221</td><td>Implementar vista de asignación de vehículo</td><td>Desarrollar la selección de vehículo y conductor con validación de capacidad y autorización de salida.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td rowspan="1">US07</td><td rowspan="1">Validación masiva de pallets antes del despacho</td><td>T222</td><td>Implementar vista de validación de pallets</td><td>Desarrollar la validación de la carga contra la orden, indicando pallets conformes y faltantes.</td><td>5h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td rowspan="1">US08</td><td rowspan="1">Registro de salida de un despacho</td><td>T223</td><td>Implementar registro de salida y detalle del despacho</td><td>Desarrollar la acción de registrar la salida del transporte en la vista de detalle y actualizar el estado del despacho en la cola.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td rowspan="3">US09</td><td rowspan="3">Seguimiento en tiempo real de un lote en tránsito</td><td>T224</td><td>Implementar modelos y planificador de rutas de Traceability</td><td>Crear TraceabilityLog, RouteCheckpoint y DeliveryRecord, con los comandos de ruta y el planificador que estima la duración del recorrido.</td><td>4h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
    <tr><td>T225</td><td>Implementar API, assemblers y store de Traceability</td><td>Configurar los DTOs, los servicios de endpoints y los assemblers de trazabilidad, y el store de Traceability.</td><td>4h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
    <tr><td>T226</td><td>Implementar vista de seguimiento en tránsito</td><td>Desarrollar la vista con la ubicación actual, el estado y el avance del lote en ruta.</td><td>8h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
    <tr><td rowspan="1">US10</td><td rowspan="1">Registro de checkpoint en ruta</td><td>T227</td><td>Implementar vista de checkpoints</td><td>Desarrollar el registro de puntos de control con su orden, estado y hora de llegada.</td><td>5h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
    <tr><td rowspan="2">US11</td><td rowspan="2">Finalización de la trazabilidad de un lote</td><td>T228</td><td>Implementar cierre de trazabilidad y registro de entrega</td><td>Desarrollar la confirmación de entrega o rechazo con su registro (<code>DeliveryRecord</code>).</td><td>4h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
    <tr><td>T229</td><td>Implementar historial de entregas</td><td>Desarrollar la vista de historial de entregas con el receptor, la fecha y el estado de cada entrega.</td><td>4h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
    <tr><td rowspan="3">US12</td><td rowspan="3">Visualización de estado de conectividad de dispositivos</td><td>T230</td><td>Implementar modelos, API y store de Telemetry</td><td>Crear TelemetryDevice, LocationStream y ConnectionStatus con sus comandos, DTOs, endpoints, assemblers y store.</td><td>4h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
    <tr><td>T231</td><td>Implementar vista de conectividad de dispositivos</td><td>Desarrollar la vista de estado de dispositivos, marcando como crítica la unidad con más de 30 minutos sin señal.</td><td>4h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
    <tr><td>T232</td><td>Implementar formulario de aprovisionamiento de dispositivo</td><td>Desarrollar el formulario que registra un dispositivo con su modelo y su vehículo, validando los datos antes de enviarlos.</td><td>4h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
    <tr><td rowspan="1">US13</td><td rowspan="1">Notificación de reconexión de dispositivo</td><td>T233</td><td>Implementar notificación de reconexión</td><td>Desarrollar el aviso al usuario cuando un dispositivo recupera la conexión.</td><td>4h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
    <tr><td rowspan="3">US14</td><td rowspan="3">Detección de anomalía en la distribución</td><td>T234</td><td>Implementar entidades, API y store de Incident</td><td>Crear <code>IncidentRecord</code>, <code>AlertRule</code> y <code>AutomatedAlert</code>, con endpoints, assemblers y store.</td><td>4h</td><td>Heredia, Danitza</td><td>Done</td></tr>
    <tr><td>T235</td><td>Implementar vista de incidencias</td><td>Desarrollar la gestión de incidencias detectadas con su tipo, severidad y estado.</td><td>5h</td><td>Heredia, Danitza</td><td>Done</td></tr>
    <tr><td>T236</td><td>Implementar vista de reglas de alerta</td><td>Desarrollar la gestión de las reglas de alerta con su condición, umbral y severidad.</td><td>4h</td><td>Heredia, Danitza</td><td>Done</td></tr>
    <tr><td rowspan="1">US15</td><td rowspan="1">Notificación de resolución de incidencia</td><td>T237</td><td>Implementar notificación de resolución</td><td>Desarrollar el centro de notificaciones, que avisa al usuario cuando una incidencia es resuelta.</td><td>4h</td><td>Heredia, Danitza</td><td>Done</td></tr>
    <tr><td rowspan="1">US16</td><td rowspan="1">Registro de acción correctiva</td><td>T238</td><td>Implementar formulario de acción correctiva</td><td>Desarrollar el registro de la acción tomada sobre una incidencia.</td><td>4h</td><td>Heredia, Danitza</td><td>Done</td></tr>
    <tr><td rowspan="3">US17</td><td rowspan="3">Reporte consolidado de indicadores logísticos</td><td>T239</td><td>Implementar entidades, API y store de Analytics</td><td>Crear <code>LogisticsReport</code> y <code>LogisticsKPI</code>, con endpoints y store.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td>T240</td><td>Implementar vista de reporte de indicadores</td><td>Desarrollar el dashboard de indicadores (OTIF, Fill Rate, ERI y rotación) con gráficos mediante <code>ng2-charts</code>.</td><td>5h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td>T241</td><td>Implementar generador de reportes logísticos</td><td>Desarrollar la vista que genera reportes logísticos por periodo a partir de los indicadores.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td rowspan="1">US18</td><td rowspan="1">Cálculo automático de la tasa de mermas</td><td>T242</td><td>Implementar vista de tasa de mermas</td><td>Desarrollar la visualización de la tasa de mermas calculada a partir de los registros de merma.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td rowspan="4">—</td><td rowspan="4">Configuración y despliegue</td><td>T243</td><td>Implementar la Mock API</td><td>Crear el servidor <code>json-server</code> con el script <code>seed.mjs</code> que genera los datos de prueba de todos los contextos.</td><td>4h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
    <tr><td>T244</td><td>Desplegar la Mock API en Railway con rutas personalizadas</td><td>Configurar las rutas personalizadas del servidor, publicar la carpeta server en Railway y exponer la API bajo /api/v1.</td><td>4h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
    <tr><td>T245</td><td>Desplegar la Frontend Web Application en Vercel</td><td>Conectar el repositorio a Vercel, generar el build de producción de Angular y publicarlo.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td>T246</td><td>Conectar el frontend con la API desplegada y verificar el consumo</td><td>Actualizar la URL base de consumo hacia la Mock API en Railway y verificar que todos los módulos obtengan sus datos desplegados.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
  </tbody>
</table>

#### 5.2.2.4. Development Evidence for Sprint Review

<p align="justify">
En esta sección se presentan los avances de implementación del Sprint 2 en la Frontend Web Application de BevTrace. Se construyó la primera versión de la SPA Angular con los nueve contextos del dominio, aplicando la arquitectura por capas del Capítulo IV, soporte bilingüe y consumo de la Mock API. El repositorio registra <strong>146 commits</strong> de código (156 en total incluyendo los merges de integración), <strong>18 Pull Requests</strong> integrados y la versión <code>1.0.0</code> entre el 22 de septiembre y el 07 de octubre de 2026. La tabla resume los commits más relevantes, indicando rama, identificador, mensaje (según Conventional Commits), descripción y fecha.
</p>

<table border="1" cellpadding="4" cellspacing="0">
  <thead>
    <tr>
      <th>Repository</th><th>Branch</th><th>Commit Id</th><th>Commit Message</th><th>Commit Message Body</th><th>Committed on (Date)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="83"><a href="https://github.com/Codecraft-16692/BevTrace-FrontEnd">BevTrace-FrontEnd</a></td>
      <td>main</td><td>e67f6cc</td><td>chore(core): initialize base project configuration and angular shell.</td><td>Inicializa el proyecto Angular 21 con la configuración base y el shell de la aplicación.</td><td>22-09-2026</td>
    </tr>
    <tr>
      <td>feature/shared</td><td>673d95c</td><td>feat(shared): implement core domain models and entities</td><td>Implementa los modelos de dominio y entidades base compartidos por los contextos.</td><td>22-09-2026</td>
    </tr>
    <tr>
      <td>feature/shared</td><td>87ab7b9</td><td>feat(shared): setup base api client and endpoints</td><td>Crea el cliente base de API y los endpoints genéricos para el consumo de la Mock API.</td><td>22-09-2026</td>
    </tr>
    <tr>
      <td>feature/shared</td><td>c2e9109</td><td>feat(shared): add base assembler for data mapping</td><td>Agrega el assembler base para transformar recursos de la API en entidades.</td><td>22-09-2026</td>
    </tr>
    <tr>
      <td>feature/shared</td><td>9ed94a3</td><td>feat(shared): implement base state management store</td><td>Implementa el store base con signals para la gestión de estado.</td><td>23-09-2026</td>
    </tr>
    <tr>
      <td>feature/shared</td><td>8fdd0a4</td><td>feat(shared): develop toolbar component</td><td>Desarrolla la barra de navegación superior de la aplicación.</td><td>22-09-2026</td>
    </tr>
    <tr>
      <td>feature/shared</td><td>0ede625</td><td>feat(shared): implement base layout component</td><td>Implementa el layout base con sidebar y área de contenido.</td><td>23-09-2026</td>
    </tr>
    <tr>
      <td>feature/shared</td><td>fa4a702</td><td>feat(shared): add language switcher component and translations</td><td>Agrega el selector de idioma ES/EN y las primeras traducciones.</td><td>23-09-2026</td>
    </tr>
    <tr>
      <td>feature/shared</td><td>f0bda27</td><td>feat(shared): create message banner and status chip ui elements</td><td>Crea los componentes de banner de mensajes y chips de estado.</td><td>23-09-2026</td>
    </tr>
    <tr>
      <td>feature/shared</td><td>2ab9bc9</td><td>feat(shared):implement route canvas map component</td><td>Implementa el componente de mapa de ruta para visualizar recorridos.</td><td>23-09-2026</td>
    </tr>
    <tr>
      <td>feature/shared</td><td>b1a5641</td><td>feat(shared): implement dashboard main view</td><td>Implementa la vista principal (dashboard) de la aplicación.</td><td>23-09-2026</td>
    </tr>
    <tr>
      <td>feature/shared</td><td>692d987</td><td>feat(shared): add 404 page not found view</td><td>Agrega la vista de página no encontrada.</td><td>23-09-2026</td>
    </tr>
    <tr>
      <td>feature/analytics</td><td>db87371</td><td>feat(analytics): add logistics report entity and generation command.</td><td>Crea la entidad LogisticsReport y el comando de generación de reportes.</td><td>26-09-2026</td>
    </tr>
    <tr>
      <td>feature/analytics</td><td>8366cdc</td><td>feat(analytics): implement kpi metric models and calculation logic.</td><td>Implementa los modelos de indicadores (KPI) y su lógica de cálculo.</td><td>26-09-2026</td>
    </tr>
    <tr>
      <td>feature/analytics</td><td>2bcc5be</td><td>feat(analytics): develop kpi dashboard view layout and logic.</td><td>Desarrolla la vista del dashboard de indicadores logísticos.</td><td>26-09-2026</td>
    </tr>
    <tr>
      <td>feature/analytics</td><td>12286e4</td><td>feat(analytics): build logistics report generator interface.</td><td>Construye la interfaz del generador de reportes logísticos.</td><td>26-09-2026</td>
    </tr>
    <tr>
      <td>feature/dispatch</td><td>c65fdcd</td><td>feat(dispatch): add dispatch order domain models and commands</td><td>Crea los modelos de dominio y comandos de las órdenes de despacho.</td><td>26-09-2026</td>
    </tr>
    <tr>
      <td>feature/dispatch</td><td>a756206</td><td>feat(dispatch): implement cargo assignment domain logic</td><td>Implementa la lógica de asignación de carga a un despacho.</td><td>26-09-2026</td>
    </tr>
    <tr>
      <td>feature/dispatch</td><td>4d08243</td><td>feat(dispatch): add driver and transport vehicle entities</td><td>Agrega las entidades de conductor y vehículo de transporte.</td><td>28-09-2026</td>
    </tr>
    <tr>
      <td>feature/dispatch</td><td>8811385</td><td>feat(dispatch): configure endpoints and dtos for orders and cargo</td><td>Configura los endpoints y DTOs de órdenes y carga.</td><td>28-09-2026</td>
    </tr>
    <tr>
      <td>feature/dispatch</td><td>d1e9b95</td><td>feat(dispatch): implement state management store for dispatch</td><td>Implementa el store de estado del contexto Dispatch.</td><td>28-09-2026</td>
    </tr>
    <tr>
      <td>feature/dispatch</td><td>3d583d0</td><td>feat(dispatch): build dispatch queue presentation view</td><td>Construye la vista de cola de despachos (programación, asignación y salida).</td><td>28-09-2026</td>
    </tr>
    <tr>
      <td>feature/dispatch</td><td>f67bec9</td><td>feat(dispatch): develop dispatch detail view</td><td>Desarrolla la vista de detalle de un despacho (carga y validación de pallets).</td><td>28-09-2026</td>
    </tr>
    <tr>
      <td>feature/dispatch</td><td>ba35a16</td><td>feat(dispatch): configure routing for dispatch module</td><td>Configura las rutas del módulo Dispatch.</td><td>28-09-2026</td>
    </tr>
    <tr>
      <td>feature/inventory</td><td>99b6990</td><td>feat(inventory): add product and batch domain models</td><td>Agrega los modelos de dominio de productos y lotes.</td><td>24-09-2026</td>
    </tr>
    <tr>
      <td>feature/inventory</td><td>b439aed</td><td>feat(inventory): define reconciliation and discrepancy logic</td><td>Define la lógica de conciliación y discrepancias de inventario.</td><td>24-09-2026</td>
    </tr>
    <tr>
      <td>feature/inventory</td><td>902ff7d</td><td>feat(inventory): configure dtos and endpoints for products and batches</td><td>Configura los DTOs y endpoints de productos y lotes.</td><td>25-09-2026</td>
    </tr>
    <tr>
      <td>feature/inventory</td><td>c78878d</td><td>feat(inventory): implement state management store</td><td>Implementa el store de estado del contexto Inventory.</td><td>25-09-2026</td>
    </tr>
    <tr>
      <td>feature/inventory</td><td>f01a112</td><td>feat(inventory): build inventory catalog view</td><td>Construye la vista de catálogo de inventario.</td><td>25-09-2026</td>
    </tr>
    <tr>
      <td>feature/inventory</td><td>87f230e</td><td>feat(inventory): create batch entry and form views</td><td>Crea las vistas de ingreso de lote y su formulario (US01).</td><td>25-09-2026</td>
    </tr>
    <tr>
      <td>feature/inventory</td><td>07ce40a</td><td>feat(inventory): develop reconciliation management view</td><td>Desarrolla la vista de conciliación y discrepancias (US02, US04).</td><td>25-09-2026</td>
    </tr>
    <tr>
      <td>feature/inventory</td><td>db8c9f5</td><td>feat(inventory): implement waste management interface</td><td>Implementa la interfaz de registro de mermas (US03).</td><td>25-09-2026</td>
    </tr>
    <tr>
      <td>feature/inventory</td><td>1cc5f85</td><td>feat(inventory): configure routing for inventory module</td><td>Configura las rutas del módulo Inventory.</td><td>25-09-2026</td>
    </tr>
    <tr>
      <td>feature/iam</td><td>28c4924</td><td>feat(iam): implement role management</td><td>Implementa la gestión de roles (administrador, Logistics Manager y Warehouse Operator).</td><td>07-10-2026</td>
    </tr>
    <tr>
      <td>feature/iam</td><td>436d63b</td><td>feat(iam): implement credentials validation</td><td>Implementa las reglas de validación de correo y contraseña.</td><td>07-10-2026</td>
    </tr>
    <tr>
      <td>feature/iam</td><td>b1ce6bb</td><td>feat(iam): implement sign in</td><td>Implementa el formulario y el flujo de inicio de sesión.</td><td>07-10-2026</td>
    </tr>
    <tr>
      <td>feature/iam</td><td>a1f0e63</td><td>feat(iam): implement sign up</td><td>Implementa el formulario y el flujo de registro de usuarios.</td><td>07-10-2026</td>
    </tr>
    <tr>
      <td>feature/iam</td><td>8edc190</td><td>feat(iam): implement user management</td><td>Implementa la gestión de usuarios del contexto IAM.</td><td>07-10-2026</td>
    </tr>
    <tr>
      <td>feature/iam</td><td>d9c57d3</td><td>feat(iam): implement iam session management</td><td>Implementa el manejo de la sesión del usuario autenticado.</td><td>07-10-2026</td>
    </tr>
    <tr>
      <td>feature/iam</td><td>a01c5ee</td><td>fix(main): Revise README with English content and setup instructions</td><td>Actualiza el README con contenido en inglés e instrucciones de instalación.</td><td>07-10-2026</td>
    </tr>
    <tr>
      <td>feature/subscription</td><td>80906cd</td><td>feat(subscription): implement subscription plan management</td><td>Implementa la gestión de planes de suscripción.</td><td>05-10-2026</td>
    </tr>
    <tr>
      <td>feature/subscription</td><td>ac38e9a</td><td>feat(subscription): implement subscription management</td><td>Implementa la gestión de la suscripción vigente del cliente.</td><td>06-10-2026</td>
    </tr>
    <tr>
      <td>feature/subscription</td><td>5fb1f39</td><td>feat(subscription): implement checkout and payment</td><td>Implementa el checkout y el pago con tarjeta.</td><td>06-10-2026</td>
    </tr>
    <tr>
      <td>feature/subscription</td><td>87515a7</td><td>feat(subscription): implement billing view</td><td>Implementa la vista de facturación.</td><td>06-10-2026</td>
    </tr>
    <tr>
      <td>feature/subscription</td><td>e375574</td><td>feat(subscription): implement contact requests</td><td>Implementa las solicitudes de contacto comercial.</td><td>06-10-2026</td>
    </tr>
    <tr>
      <td>feature/subscription</td><td>bceca8e</td><td>feat(subscription): implement newsletter subscription</td><td>Implementa la suscripción al boletín informativo.</td><td>06-10-2026</td>
    </tr>
    <tr>
      <td>feature/subscription</td><td>62f9620</td><td>feat(subscription): implement subscription administration and card</td><td>Implementa la administración de suscripciones y la tarjeta de pago.</td><td>06-10-2026</td>
    </tr>
    <tr>
      <td>feature/incident</td><td>366ab2e</td><td>feat(incident): configure incident api</td><td>Configura los endpoints y servicios API del contexto Incident.</td><td>01-10-2026</td>
    </tr>
    <tr>
      <td>feature/incident</td><td>1f7e3be</td><td>feat(incident): configure incident application</td><td>Configura la capa de aplicación (store, comandos y consultas) de Incident.</td><td>02-10-2026</td>
    </tr>
    <tr>
      <td>feature/incident</td><td>4b063f7</td><td>feat(incident): implement incident record management</td><td>Implementa la gestión de incidencias (US14, US15).</td><td>01-10-2026</td>
    </tr>
    <tr>
      <td>feature/incident</td><td>386be4b</td><td>feat(incident): implement alert rule management</td><td>Implementa la gestión de reglas de alerta.</td><td>01-10-2026</td>
    </tr>
    <tr>
      <td>feature/incident</td><td>68b8bf7</td><td>feat(incident): implement corrective action management</td><td>Implementa el registro de acciones correctivas (US16).</td><td>01-10-2026</td>
    </tr>
    <tr>
      <td>feature/incident</td><td>8ae4c5c</td><td>feat(incident): implement notification center</td><td>Implementa el centro de notificaciones.</td><td>01-10-2026</td>
    </tr>
    <tr>
      <td>feature/traceability</td><td>5af7590</td><td>feat(traceability): add traceability module</td><td>Agrega el módulo de trazabilidad: seguimiento, checkpoints y registro de entrega (US09, US10, US11).</td><td>30-09-2026</td>
    </tr>
    <tr>
      <td>feature/telemetry</td><td>65e2f57</td><td>feat(telemetry): add telemetry module</td><td>Agrega el módulo de telemetría: dispositivos, conectividad y reconexión (US12, US13).</td><td>05-10-2026</td>
    </tr>
    <tr>
      <td>feature/server</td><td>148ecf3</td><td>feat(server): add mock api server</td><td>Agrega el servidor de la Mock API con los datos de prueba de todos los contextos.</td><td>24-09-2026</td>
    </tr>
    <tr>
      <td>feature/shared</td><td>ba91bbb</td><td>feat(shared): add i18n translation files</td><td>Agrega los archivos de traducción ES/EN de la aplicación.</td><td>23-09-2026</td>
    </tr>
    <tr>
      <td>feature/analytics-v2</td><td>0fb40c5</td><td>feat(analytics): add logistics report domain entity</td><td>Rehace el contexto Analytics: agrega la entidad de dominio LogisticsReport.</td><td>02-10-2026</td>
    </tr>
    <tr>
      <td>feature/analytics-v2</td><td>458d825</td><td>feat(analytics): implement kpi metric models and calculation logic</td><td>Implementa los modelos de KPI y su lógica de cálculo.</td><td>02-10-2026</td>
    </tr>
    <tr>
      <td>feature/analytics-v2</td><td>9f633bf</td><td>feat(analytics): configure analytics api client and endpoints</td><td>Configura el cliente de API y los endpoints de Analytics.</td><td>02-10-2026</td>
    </tr>
    <tr>
      <td>feature/analytics-v2</td><td>6e5b0b9</td><td>feat(analytics): implement state management store for analytics</td><td>Implementa el store de estado de Analytics.</td><td>02-10-2026</td>
    </tr>
    <tr>
      <td>feature/analytics-v2</td><td>1f0aa30</td><td>feat(analytics): build kpi dashboard presentation view</td><td>Construye la vista del dashboard de indicadores (US17).</td><td>02-10-2026</td>
    </tr>
    <tr>
      <td>feature/analytics-v2</td><td>cb064ec</td><td>feat(analytics): develop report generator view components</td><td>Desarrolla los componentes del generador de reportes y la tasa de mermas (US17, US18).</td><td>02-10-2026</td>
    </tr>
    <tr>
      <td>feature/analytics-v2</td><td>fde2555</td><td>feat(analytics): configure routing for analytics module</td><td>Configura las rutas del módulo Analytics.</td><td>03-10-2026</td>
    </tr>
    <tr>
      <td>develop</td><td>6d1478d</td><td>Merge pull request #1 from Codecraft-16692/feature/shared</td><td>Integra el contexto Shared a develop.</td><td>04-10-2026</td>
    </tr>
    <tr>
      <td>develop</td><td>de2b95c</td><td>Merge pull request #2 from Codecraft-16692/feature/server</td><td>Integra la Mock API a develop.</td><td>04-10-2026</td>
    </tr>
    <tr>
      <td>main</td><td>4825063</td><td>chore: release 1.0.0</td><td>Publica la versión 1.0.0 de la aplicación completa.</td><td>07-10-2026</td>
    </tr>
    <tr>
      <td>develop</td><td>96bb6f8</td><td>feat: integrate inventory module</td><td>Integra el módulo Inventory a develop.</td><td>04-10-2026</td>
    </tr>
    <tr>
      <td>develop</td><td>cb319b6</td><td>chore: release 0.2.0</td><td>Publica la versión 0.2.0 (incluye Inventory).</td><td>04-10-2026</td>
    </tr>
    <tr>
      <td>develop</td><td>a2eb0ab</td><td>feat: integrate dispatch module</td><td>Integra el módulo Dispatch a develop.</td><td>04-10-2026</td>
    </tr>
    <tr>
      <td>develop</td><td>7a89aa6</td><td>chore: release 0.3.0</td><td>Publica la versión 0.3.0 (incluye Dispatch).</td><td>04-10-2026</td>
    </tr>
    <tr>
      <td>develop</td><td>345cb12</td><td>Merge pull request #8 from Codecraft-16692/feature/traceability</td><td>Integra el contexto Traceability.</td><td>04-10-2026</td>
    </tr>
    <tr>
      <td>develop</td><td>73d1644</td><td>Merge pull request #9 from Codecraft-16692/develop</td><td>Publica la versión 0.4.0 (incluye Traceability).</td><td>04-10-2026</td>
    </tr>
    <tr>
      <td>develop</td><td>7227b82</td><td>Merge pull request #10 from Codecraft-16692/feature/incident</td><td>Integra el contexto Incident.</td><td>04-10-2026</td>
    </tr>
    <tr>
      <td>develop</td><td>eb3af0a</td><td>Merge pull request #11 from Codecraft-16692/develop</td><td>Publica la versión 0.5.0 (incluye Incident).</td><td>04-10-2026</td>
    </tr>
    <tr>
      <td>develop</td><td>b5b1d69</td><td>Merge pull request #12 from Codecraft-16692/feature/analytics-v2</td><td>Integra el contexto Analytics.</td><td>04-10-2026</td>
    </tr>
    <tr>
      <td>develop</td><td>6bc73cc</td><td>Merge pull request #13 from Codecraft-16692/feature/telemetry</td><td>Integra el contexto Telemetry.</td><td>04-10-2026</td>
    </tr>
    <tr>
      <td>develop</td><td>406dcd5</td><td>Merge pull request #14 from Codecraft-16692/develop</td><td>Publica la versión 0.6.0 (incluye Analytics y Telemetry).</td><td>04-10-2026</td>
    </tr>
    <tr>
      <td>develop</td><td>b350d61</td><td>Merge pull request #15 from Codecraft-16692/feature/subscription</td><td>Integra el contexto Subscription.</td><td>04-10-2026</td>
    </tr>
    <tr>
      <td>develop</td><td>5b85d7a</td><td>Merge pull request #16 from Codecraft-16692/develop</td><td>Publica la versión 0.7.0 (incluye Subscription).</td><td>04-10-2026</td>
    </tr>
    <tr>
      <td>develop</td><td>3ef01f3</td><td>Merge pull request #17 from Codecraft-16692/feature/iam</td><td>Integra el contexto IAM.</td><td>04-10-2026</td>
    </tr>
    <tr>
      <td>main</td><td>158f61e</td><td>Merge pull request #18 from Codecraft-16692/develop</td><td>Integra develop a main con los nueve contextos (versiones 0.8.0 y 1.0.0).</td><td>04-10-2026</td>
    </tr>
    <tr>
      <td>main</td><td>f8c51ea</td><td>fix(api): update base URL to point to Railway backend</td><td>Actualiza la URL base de la API para consumir la Mock API desplegada en Railway.</td><td>07-10-2026</td>
    </tr>
  </tbody>
</table>

#### 5.2.2.5. Execution Evidence for Sprint Review

<p align="justify">
Durante el Sprint 2 se completó la primera versión funcional de la Frontend Web Application de BevTrace. La revisión del sprint se enfocó en validar que un usuario pueda ingresar a la aplicación, navegar por los módulos desde el layout interno y recorrer el flujo completo de distribución: registrar lotes, programar y validar un despacho, seguir su ruta, revisar la conectividad de los dispositivos, atender incidencias y consultar los indicadores logísticos.
</p>

<p><strong>Frontend Web Application:</strong> <a href="https://bev-trace-front-end.vercel.app" target="_blank">https://bev-trace-front-end.vercel.app</a></p>
<p><strong>Sprint 2 Demo Video:</strong> <a href="https://sl1nk.com/9hevegq" target="_blank">https://sl1nk.com/9hevegq</a></p>

<div align="center">
  <img src="../assets/Chapter5/sign-in.png" alt="Sign In BevTrace" width="90%">
  <p><em>Figura: IAM — Pantalla de inicio de sesión con validación de credenciales.</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sign-up.png" alt="Sign Up BevTrace" width="90%">
  <p><em>Figura: IAM — Pantalla de registro con las reglas de validación de correo y contraseña.</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/suscription-plans.png" alt="Subscription Plans BevTrace" width="90%">
  <p><em>Figura: Subscription — Planes de suscripción disponibles y suscripción vigente del cliente.</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/batch-entry.png" alt="Batch Entry BevTrace" width="90%">
  <p><em>Figura: Inventory — Registro de ingreso de lote (US01), con rechazo de códigos inválidos.</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/waste-discrepancies.png" alt="Waste and Discrepancies BevTrace" width="90%">
  <p><em>Figura: Inventory — Registro de mermas y alertas de discrepancia (US02, US03).</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/reconciliation.png" alt="Reconciliation BevTrace" width="90%">
  <p><em>Figura: Inventory — Conciliación de inventario físico con el porcentaje de exactitud (ERI) (US04).</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/dispatch-schedule.png" alt="Dispatch Scheduling BevTrace" width="90%">
  <p><em>Figura: Dispatch — Programación de despacho y lista de órdenes con su estado (US05).</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/pallet-validation.png" alt="Pallet Validation BevTrace" width="90%">
  <p><em>Figura: Dispatch — Asignación de vehículo, validación de pallets y registro de salida (US06, US07, US08).</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/traceability-tracking.png" alt="Traceability BevTrace" width="90%">
  <p><em>Figura: Traceability — Seguimiento de un lote en tránsito, con checkpoints y cierre de la entrega (US09, US10, US11).</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/telemetry-devices.png" alt="Telemetry BevTrace" width="90%">
  <p><em>Figura: Telemetry — Estado de conectividad de los dispositivos y notificación de reconexión (US12, US13).</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/incidents.png" alt="Incidents BevTrace" width="90%">
  <p><em>Figura: Incident — Incidencias detectadas, resolución y acciones correctivas (US14, US15, US16).</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/kpi-dashboard.png" alt="KPI Dashboard BevTrace" width="90%">
  <p><em>Figura: Analytics — Reporte consolidado de indicadores logísticos y tasa de mermas (US17, US18).</em></p>
</div>

<p align="justify">
En conjunto, estas evidencias muestran que el Sprint 2 entregó una experiencia interna navegable de BevTrace que cubre los nueve contextos. Los datos provienen de una Mock API desplegada en la nube, por lo que la aplicación permitió validar la estructura visual, la navegación, el soporte bilingüe y los flujos operativos que serán conectados a los Web Services reales en los siguientes sprints.
</p>

#### 5.2.2.6. Services Documentation Evidence for Sprint Review

<p align="justify">
En el Sprint 2, la Frontend Web Application consume una <strong>Mock API</strong> construida con <code>json-server</code> (carpeta <code>server</code>), desplegada en Railway. El script <code>seed.mjs</code> genera el archivo <code>db.json</code> con los datos de prueba de todos los contextos, y el archivo <code>routes.json</code> reescribe las rutas para que todos los recursos se expongan bajo el prefijo <code>/api/v1</code>, con la misma convención (kebab-case en plural) definida en el Capítulo V para los Web Services. La implementación y documentación (Swagger/OpenAPI) de los Web Services reales se abordará en los sprints orientados al backend.
</p>

<p align="justify">
<code>json-server</code> admite filtros por campo mediante query params (por ejemplo, <code>?status=OPEN</code>). La tabla resume los recursos utilizados por la aplicación, agrupados por bounded context.
</p>

<table border="1" cellpadding="4" cellspacing="0">
  <thead>
    <tr>
      <th>End Point Base (Mock API)</th><th>Método HTTP</th><th>Acción Implementada</th><th>Sintaxis de Llamada (Ejemplo)</th><th>Explicación del Response</th>
    </tr>
  </thead>
  <tbody>
    <tr><td colspan="6" style="text-align:center;"><strong>Bounded Context: IAM</strong></td></tr>
    <tr>
      <td rowspan="3"><code>/api/v1/users</code></td>
      <td><strong>GET</strong></td><td>Autenticar o consultar usuarios (filtro por correo).</td><td><code>GET /api/v1/users?email=alex.rivera@bevtrace.com</code></td><td><code>200 OK</code>: Array de objetos User (<code>id, roleId, name, email, phone, active</code>); vacío si no existe.</td>
    </tr>
    <tr>
      <td><strong>POST</strong></td><td>Registrar un nuevo usuario.</td><td><code>POST /api/v1/users</code></td><td><code>201 Created</code>: Objeto User creado con ID asignado.</td>
    </tr>
    <tr>
      <td><strong>PATCH</strong></td><td>Activar/desactivar o editar un usuario.</td><td><code>PATCH /api/v1/users/{id}</code></td><td><code>200 OK</code>: Objeto User actualizado. <code>404</code> si no existe.</td>
    </tr>
    <tr>
      <td rowspan="1"><code>/api/v1/roles</code></td>
      <td><strong>GET</strong></td><td>Obtener los roles de acceso.</td><td><code>GET /api/v1/roles</code></td><td><code>200 OK</code>: Array de Role (<code>ROLE_ADMIN</code>, <code>ROLE_LOGISTICS_MANAGER</code>, <code>ROLE_WAREHOUSE_OPERATOR</code>).</td>
    </tr>
    <tr><td colspan="6" style="text-align:center;"><strong>Bounded Context: Subscription</strong></td></tr>
    <tr>
      <td rowspan="1"><code>/api/v1/subscription-plans</code></td>
      <td><strong>GET</strong></td><td>Obtener los planes de suscripción.</td><td><code>GET /api/v1/subscription-plans</code></td><td><code>200 OK</code>: Array de SubscriptionPlan (<code>code, priceAmount, billingPeriod, maxRoutes, maxDevices, maxUsers</code>).</td>
    </tr>
    <tr>
      <td rowspan="3"><code>/api/v1/subscriptions</code></td>
      <td><strong>GET</strong></td><td>Consultar la suscripción de un usuario.</td><td><code>GET /api/v1/subscriptions?userId=2</code></td><td><code>200 OK</code>: Array de Subscription.</td>
    </tr>
    <tr>
      <td><strong>POST</strong></td><td>Contratar un plan.</td><td><code>POST /api/v1/subscriptions</code></td><td><code>201 Created</code>: Objeto Subscription creado.</td>
    </tr>
    <tr>
      <td><strong>PATCH</strong></td><td>Cancelar o actualizar la suscripción.</td><td><code>PATCH /api/v1/subscriptions/{id}</code></td><td><code>200 OK</code>: Objeto Subscription actualizado.</td>
    </tr>
    <tr>
      <td rowspan="2"><code>/api/v1/payments</code></td>
      <td><strong>GET</strong></td><td>Consultar pagos de una suscripción.</td><td><code>GET /api/v1/payments?subscriptionId=1</code></td><td><code>200 OK</code>: Array de Payment (<code>amount, status, cardLast4</code>).</td>
    </tr>
    <tr>
      <td><strong>POST</strong></td><td>Registrar un pago.</td><td><code>POST /api/v1/payments</code></td><td><code>201 Created</code>: Objeto Payment creado.</td>
    </tr>
    <tr><td colspan="6" style="text-align:center;"><strong>Bounded Context: Inventory</strong></td></tr>
    <tr>
      <td rowspan="1"><code>/api/v1/products</code></td>
      <td><strong>GET</strong></td><td>Obtener el catálogo de productos (SKU).</td><td><code>GET /api/v1/products</code></td><td><code>200 OK</code>: Array de BeverageProduct.</td>
    </tr>
    <tr>
      <td rowspan="1"><code>/api/v1/zones</code></td>
      <td><strong>GET</strong></td><td>Obtener las zonas del almacén.</td><td><code>GET /api/v1/zones</code></td><td><code>200 OK</code>: Array de WarehouseZone.</td>
    </tr>
    <tr>
      <td rowspan="2"><code>/api/v1/batches</code></td>
      <td><strong>GET</strong></td><td>Obtener los lotes.</td><td><code>GET /api/v1/batches</code></td><td><code>200 OK</code>: Array de ProductBatch.</td>
    </tr>
    <tr>
      <td><strong>POST</strong></td><td>Registrar el ingreso de un lote.</td><td><code>POST /api/v1/batches</code></td><td><code>201 Created</code>: Objeto ProductBatch creado.</td>
    </tr>
    <tr>
      <td rowspan="2"><code>/api/v1/waste-records</code></td>
      <td><strong>GET</strong></td><td>Obtener las mermas registradas.</td><td><code>GET /api/v1/waste-records?batchId=3</code></td><td><code>200 OK</code>: Array de WasteRecord.</td>
    </tr>
    <tr>
      <td><strong>POST</strong></td><td>Registrar una merma.</td><td><code>POST /api/v1/waste-records</code></td><td><code>201 Created</code>: Objeto WasteRecord creado.</td>
    </tr>
    <tr>
      <td rowspan="2"><code>/api/v1/reconciliations</code></td>
      <td><strong>GET</strong></td><td>Obtener las conciliaciones.</td><td><code>GET /api/v1/reconciliations</code></td><td><code>200 OK</code>: Array de Reconciliation (<code>eriPercentage, status</code>).</td>
    </tr>
    <tr>
      <td><strong>POST</strong></td><td>Confirmar una conciliación.</td><td><code>POST /api/v1/reconciliations</code></td><td><code>201 Created</code>: Objeto Reconciliation creado.</td>
    </tr>
    <tr>
      <td rowspan="2"><code>/api/v1/discrepancies</code></td>
      <td><strong>GET</strong></td><td>Obtener las discrepancias de inventario.</td><td><code>GET /api/v1/discrepancies</code></td><td><code>200 OK</code>: Array de Discrepancy (<code>expectedQty, countedQty, status</code>).</td>
    </tr>
    <tr>
      <td><strong>PATCH</strong></td><td>Registrar la resolución de una discrepancia.</td><td><code>PATCH /api/v1/discrepancies/{id}</code></td><td><code>200 OK</code>: Objeto Discrepancy actualizado.</td>
    </tr>
    <tr><td colspan="6" style="text-align:center;"><strong>Bounded Context: Dispatch</strong></td></tr>
    <tr>
      <td rowspan="1"><code>/api/v1/destinations</code></td>
      <td><strong>GET</strong></td><td>Obtener los destinos de entrega.</td><td><code>GET /api/v1/destinations</code></td><td><code>200 OK</code>: Array de DeliveryDestination.</td>
    </tr>
    <tr>
      <td rowspan="1"><code>/api/v1/drivers</code></td>
      <td><strong>GET</strong></td><td>Obtener los conductores.</td><td><code>GET /api/v1/drivers</code></td><td><code>200 OK</code>: Array de Driver.</td>
    </tr>
    <tr>
      <td rowspan="1"><code>/api/v1/vehicles</code></td>
      <td><strong>GET</strong></td><td>Obtener los vehículos y su disponibilidad.</td><td><code>GET /api/v1/vehicles</code></td><td><code>200 OK</code>: Array de TransportVehicle (<code>plateNumber, maxCapacity, isAvailable</code>).</td>
    </tr>
    <tr>
      <td rowspan="3"><code>/api/v1/dispatch-orders</code></td>
      <td><strong>GET</strong></td><td>Obtener las órdenes de despacho.</td><td><code>GET /api/v1/dispatch-orders</code></td><td><code>200 OK</code>: Array de DispatchOrder.</td>
    </tr>
    <tr>
      <td><strong>POST</strong></td><td>Programar un despacho.</td><td><code>POST /api/v1/dispatch-orders</code></td><td><code>201 Created</code>: Objeto DispatchOrder creado.</td>
    </tr>
    <tr>
      <td><strong>PATCH</strong></td><td>Asignar vehículo, validar carga o registrar salida.</td><td><code>PATCH /api/v1/dispatch-orders/{id}</code></td><td><code>200 OK</code>: Objeto DispatchOrder actualizado.</td>
    </tr>
    <tr>
      <td rowspan="2"><code>/api/v1/cargo-assignments</code></td>
      <td><strong>GET</strong></td><td>Obtener la carga de un despacho.</td><td><code>GET /api/v1/cargo-assignments?dispatchOrderId=5</code></td><td><code>200 OK</code>: Array de CargoAssignment (<code>quantity, totalWeight, palletCount</code>).</td>
    </tr>
    <tr>
      <td><strong>POST</strong></td><td>Asignar un lote a un despacho.</td><td><code>POST /api/v1/cargo-assignments</code></td><td><code>201 Created</code>: Objeto CargoAssignment creado.</td>
    </tr>
    <tr><td colspan="6" style="text-align:center;"><strong>Bounded Context: Traceability</strong></td></tr>
    <tr>
      <td rowspan="2"><code>/api/v1/logs</code></td>
      <td><strong>GET</strong></td><td>Obtener los registros de trazabilidad en ruta.</td><td><code>GET /api/v1/logs</code></td><td><code>200 OK</code>: Array de TraceabilityLog (<code>currentStatus, currentLatitude, currentLongitude</code>).</td>
    </tr>
    <tr>
      <td><strong>PATCH</strong></td><td>Actualizar el estado del viaje.</td><td><code>PATCH /api/v1/logs/{id}</code></td><td><code>200 OK</code>: Objeto TraceabilityLog actualizado.</td>
    </tr>
    <tr>
      <td rowspan="2"><code>/api/v1/route-checkpoints</code></td>
      <td><strong>GET</strong></td><td>Obtener los checkpoints de un viaje.</td><td><code>GET /api/v1/route-checkpoints?logId=1</code></td><td><code>200 OK</code>: Array de RouteCheckpoint (<code>sequence, status, reachedAt</code>).</td>
    </tr>
    <tr>
      <td><strong>PATCH</strong></td><td>Registrar un checkpoint alcanzado.</td><td><code>PATCH /api/v1/route-checkpoints/{id}</code></td><td><code>200 OK</code>: Objeto RouteCheckpoint actualizado.</td>
    </tr>
    <tr>
      <td rowspan="2"><code>/api/v1/delivery-records</code></td>
      <td><strong>GET</strong></td><td>Obtener los registros de entrega.</td><td><code>GET /api/v1/delivery-records</code></td><td><code>200 OK</code>: Array de DeliveryRecord.</td>
    </tr>
    <tr>
      <td><strong>POST</strong></td><td>Registrar la entrega o el rechazo.</td><td><code>POST /api/v1/delivery-records</code></td><td><code>201 Created</code>: Objeto DeliveryRecord creado.</td>
    </tr>
    <tr><td colspan="6" style="text-align:center;"><strong>Bounded Context: Telemetry</strong></td></tr>
    <tr>
      <td rowspan="1"><code>/api/v1/devices</code></td>
      <td><strong>GET</strong></td><td>Obtener los dispositivos y su conectividad.</td><td><code>GET /api/v1/devices</code></td><td><code>200 OK</code>: Array de TelemetryDevice (<code>connectionStatus, lastSignalAt</code>).</td>
    </tr>
    <tr>
      <td rowspan="1"><code>/api/v1/models</code></td>
      <td><strong>GET</strong></td><td>Obtener los modelos de dispositivo.</td><td><code>GET /api/v1/models</code></td><td><code>200 OK</code>: Array de DeviceModel.</td>
    </tr>
    <tr>
      <td rowspan="1"><code>/api/v1/location-streams</code></td>
      <td><strong>GET</strong></td><td>Obtener las lecturas de un dispositivo.</td><td><code>GET /api/v1/location-streams?deviceId=1</code></td><td><code>200 OK</code>: Array de LocationStream (<code>latitude, longitude, speed, temperature</code>).</td>
    </tr>
    <tr>
      <td rowspan="1"><code>/api/v1/disconnection-periods</code></td>
      <td><strong>GET</strong></td><td>Obtener los periodos sin conexión.</td><td><code>GET /api/v1/disconnection-periods?deviceId=1</code></td><td><code>200 OK</code>: Array de DisconnectionPeriod.</td>
    </tr>
    <tr><td colspan="6" style="text-align:center;"><strong>Bounded Context: Incident</strong></td></tr>
    <tr>
      <td rowspan="1"><code>/api/v1/rules</code></td>
      <td><strong>GET</strong></td><td>Obtener las reglas de alerta.</td><td><code>GET /api/v1/rules</code></td><td><code>200 OK</code>: Array de AlertRule (<code>conditionType, threshold, severity</code>).</td>
    </tr>
    <tr>
      <td rowspan="3"><code>/api/v1/incidents</code></td>
      <td><strong>GET</strong></td><td>Obtener las incidencias.</td><td><code>GET /api/v1/incidents?status=OPEN</code></td><td><code>200 OK</code>: Array de IncidentRecord.</td>
    </tr>
    <tr>
      <td><strong>POST</strong></td><td>Registrar una incidencia detectada.</td><td><code>POST /api/v1/incidents</code></td><td><code>201 Created</code>: Objeto IncidentRecord creado.</td>
    </tr>
    <tr>
      <td><strong>PATCH</strong></td><td>Reconocer o resolver una incidencia.</td><td><code>PATCH /api/v1/incidents/{id}</code></td><td><code>200 OK</code>: Objeto IncidentRecord actualizado.</td>
    </tr>
    <tr>
      <td rowspan="2"><code>/api/v1/corrective-actions</code></td>
      <td><strong>GET</strong></td><td>Obtener las acciones correctivas.</td><td><code>GET /api/v1/corrective-actions?incidentId=2</code></td><td><code>200 OK</code>: Array de CorrectiveAction.</td>
    </tr>
    <tr>
      <td><strong>POST</strong></td><td>Registrar una acción correctiva.</td><td><code>POST /api/v1/corrective-actions</code></td><td><code>201 Created</code>: Objeto CorrectiveAction creado.</td>
    </tr>
    <tr>
      <td rowspan="2"><code>/api/v1/notifications</code></td>
      <td><strong>GET</strong></td><td>Obtener las notificaciones por rol.</td><td><code>GET /api/v1/notifications?recipientRole=ROLE_LOGISTICS_MANAGER</code></td><td><code>200 OK</code>: Array de Notification.</td>
    </tr>
    <tr>
      <td><strong>PATCH</strong></td><td>Marcar una notificación como leída.</td><td><code>PATCH /api/v1/notifications/{id}</code></td><td><code>200 OK</code>: Objeto Notification actualizado.</td>
    </tr>
    <tr><td colspan="6" style="text-align:center;"><strong>Bounded Context: Analytics</strong></td></tr>
    <tr>
      <td rowspan="2"><code>/api/v1/logistics-reports</code></td>
      <td><strong>GET</strong></td><td>Obtener los reportes logísticos con sus KPI.</td><td><code>GET /api/v1/logistics-reports</code></td><td><code>200 OK</code>: Array de LogisticsReport (<code>periodStart, periodEnd, kpis</code>).</td>
    </tr>
    <tr>
      <td><strong>POST</strong></td><td>Generar un reporte.</td><td><code>POST /api/v1/logistics-reports</code></td><td><code>201 Created</code>: Objeto LogisticsReport creado.</td>
    </tr>
  </tbody>
</table>

#### 5.2.2.7. Software Deployment Evidence for Sprint Review

<p align="justify">
Durante el Sprint 2 se desplegaron dos artefactos: la <strong>Frontend Web Application</strong> en <strong>Vercel</strong> y la <strong>Mock API</strong> en <strong>Railway</strong>. De este modo la aplicación Angular quedó disponible mediante una URL pública y consume sus datos desde un servicio en la nube, en lugar de un servidor local.
</p>

<p><strong>Despliegue de la Mock API (Railway):</strong></p>

<ol>
  <li>Se creó un proyecto en Railway a partir del repositorio <code>BevTrace-BackEnd</code>, usando la rama <code>main</code> y la carpeta <code>server</code> como directorio raíz.</li>
  <li>Railway instaló las dependencias definidas en <code>package.json</code> (<code>json-server</code>).</li>
  <li>Se utilizó como comando de inicio <code>npm start</code>, que ejecuta <code>json-server --watch db.json --routes routes.json --port $PORT --host 0.0.0.0</code>, de modo que la API escuche en el puerto asignado por la plataforma.</li>
  <li>Se generó un dominio público para el servicio.</li>
  <li>Se verificó el funcionamiento consultando un recurso, por ejemplo <code>GET https://bevtrace-backend-production.up.railway.app/api/v1/batches</code>.</li>
</ol>

<p><strong>Despliegue de la Frontend Web Application (Vercel):</strong></p>

<ol>
  <li>Se importó el repositorio <code>BevTrace-FrontEnd</code> en Vercel.</li>
  <li>Se configuró el build de producción de Angular (<code>ng build</code>) y su directorio de salida.</li>
  <li>Se configuró la reescritura de rutas hacia <code>index.html</code> para el correcto funcionamiento de la SPA.</li>
  <li>Se actualizó la URL base de la API para apuntar a la Mock API en Railway (commit <code>908fa5a</code>).</li>
  <li>Se publicó la aplicación desde la rama <code>main</code> y se validó el acceso desde la URL pública.</li>
</ol>

<p><strong>URL de producción del Frontend:</strong> <a href="https://bev-trace-front-end.vercel.app" target="_blank">https://bev-trace-front-end.vercel.app</a></p>
<p><strong>URL de la Mock API:</strong> <a href="https://bevtrace-backend-production.up.railway.app/api/v1" target="_blank">https://bevtrace-backend-production.up.railway.app/api/v1</a></p>

<div align="center">
  <img src="../assets/Chapter5/deployment-vercel.png" alt="Vercel Deployment Evidence Sprint 2" width="90%">
  <p><em>Figura: Despliegue de la Frontend Web Application de BevTrace en Vercel</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/deployment-railway.png" alt="Railway Deployment Evidence Sprint 2" width="90%">
  <p><em>Figura: Despliegue de la Mock API de BevTrace en Railway</em></p>
</div>

<p align="justify">
Este despliegue permitió validar que la aplicación podía ejecutarse íntegramente desde servicios cloud, con navegación entre módulos y datos servidos por la Mock API. Con ello, el Sprint 2 cerró con una versión demostrable de BevTrace, lista para integrarse con los Web Services reales.
</p>

#### 5.2.2.8. Team Collaboration Insights during Sprint

<p align="justify">
Durante el Sprint 2, el esfuerzo del equipo CodeCraft se centró en la implementación de la Frontend Web Application, trabajando en paralelo sobre los distintos bounded contexts. A diferencia del Sprint 1, se aplicó GitFlow con una rama por módulo (<code>feature/shared</code>, <code>feature/analytics</code>, <code>feature/dispatch</code>, <code>feature/inventory</code>, <code>feature/iam</code>, <code>feature/subscription</code>, <code>feature/incident</code>, <code>feature/traceability</code>, <code>feature/telemetry</code> y <code>feature/server</code>), integradas hacia <code>develop</code> mediante Pull Requests y versionadas con Semantic Versioning (<code>1.0.0</code>), cumpliendo la acción de mejora acordada en la retrospectiva del Sprint 1. Durante el periodo del sprint (22 de septiembre al 7 de octubre de 2026) se integraron <strong>18 Pull Requests</strong> y se registraron <strong>146 commits</strong> de código (sin considerar los merges de integración), según se observa en las métricas de GitHub del repositorio.
</p>

<div align="center">
  <img src="../assets/Chapter5/team-collaboration-insights.png" alt="Team Collaboration Insights - BevTrace FrontEnd" width="100%">
  <p><em>Figura: Métricas de colaboración del repositorio FrontEnd durante el Sprint 2 (GitHub Insights)</em></p>
</div>

<p align="justify">
El trabajo se distribuyó entre los tres integrantes del equipo, con colaboración mutua en la definición de la arquitectura, la revisión de contextos y la integración final. <strong>Mauricio Castillo</strong> (<code>M4uricioCastillo</code>) desarrolló la mayor parte de la aplicación: el contexto Shared (layout, componentes de interfaz, internacionalización y clases base), Inventory, Dispatch y Analytics, además de la integración mediante Pull Requests, la versión publicada y el despliegue en Vercel. En el historial concentra 78 de los 156 commits. <strong>Danitza Heredia</strong> (<code>UDnTzh</code>) implementó los contextos IAM (roles, validación de credenciales, sign-in, sign-up, gestión de usuarios y sesión), Subscription (planes, checkout, facturación, contacto y boletín) e Incident (incidencias, reglas de alerta, acciones correctivas y centro de notificaciones), con 37 commits organizados por capa (modelos de dominio, servicios de API, store y vistas). <strong>Enrique Ochoa</strong> (<code>EnriqueO-18</code>) implementó los contextos Traceability y Telemetry, y la carpeta <code>server</code> con la Mock API, con 41 commits que siguen el mismo enfoque por capas: entidades y comandos de dominio, DTOs y servicios de endpoint, assemblers, store, vistas y routing, incluyendo correcciones posteriores a la integración.
</p>

<div align="center">
  <img src="../assets/Chapter5/commits-frontend.png" alt="Commit History Frontend Sprint 2" width="90%">
  <p><em>Figura: Historial de commits del repositorio BevTrace-FrontEnd durante el Sprint 2.</em></p>
</div>

<p align="justify">
El Network Graph de GitHub refleja el uso de GitFlow con múltiples feature branches creadas a partir de <code>develop</code> y merges posteriores mediante Pull Requests. Esta estructura permitió que los contextos se desarrollaran en paralelo sin conflictos: Shared proveyó el layout, la internacionalización y las clases base reutilizadas por todos los módulos, mientras IAM, Subscription, Incident, Traceability y Telemetry avanzaron de forma independiente.
</p>

<div align="center">
  <img src="../assets/Chapter5/network-frontend.png" alt="Network Graph Sprint 2" width="90%">
  <p><em>Figura: Network Graph del repositorio BevTrace-FrontEnd mostrando el flujo de feature branches y merges durante el Sprint 2.</em></p>
</div>

<p align="justify">
El seguimiento de las tareas, su estimación y el aporte individual de cada integrante durante el sprint se encuentra en Jira: <strong>https://acortar.link/3wP02w</strong>.
</p>


[1]: https://trello.com "Trello"
[2]: https://cucumber.io/docs/gherkin/ "Guía Gherkin"
[3]: https://figma.com "Figma"
[4]: https://code.visualstudio.com "VS Code"
[5]: https://git-scm.com "Git"
[6]: https://pages.github.com "GitHub Pages"
[7]: https://miro.com "Miro"
[8]: https://plantuml.com "PlantUML"
[9]: https://github.com/Codecraft-16692/BevTrace-Report.git "Report"
[10]: https://github.com/Codecraft-16692/BevTrace-LandingPage.git "LandingPage"
[11]: https://github.com/Codecraft-16692/BevTrace-FrontEnd.git "FrontEnd"
[12]: https://github.com/Codecraft-16692/BevTrace-BackEnd.git "BackEnd"


[html-css]: https://google.github.io/styleguide/htmlcssguide.html "Google HTML/CSS Style Guide"
[js]: https://google.github.io/styleguide/jsguide.html "Google JavaScript Style Guide"
[ts]: https://google.github.io/styleguide/tsguide.html "Google TypeScript Style Guide"
[angular]: https://angular.dev/style-guide "Angular Style Guide"
[java]: https://google.github.io/styleguide/javaguide.html "Google Java Style Guide"
[spring]: https://docs.spring.io/spring-boot/documentation.html "Spring Boot Documentation"
[gherkin]: https://cucumber.io/docs/gherkin/reference/ "Gherkin Reference"

### 5.2.3. Sprint 3

<p align="justify">
Durante el Sprint 3, el equipo CodeCraft se enfocó en la implementación de la primera versión de los <strong>Web Services</strong> de BevTrace, construidos como una RESTful API con <strong>Java 21</strong>, <strong>Spring Boot 4</strong>, <strong>Spring Data JPA</strong>, <strong>Spring Security (JWT)</strong> y <strong>MySQL</strong>, documentada con <strong>OpenAPI</strong>. Este sprint reemplazó la Mock API utilizada en el Sprint 2 por un backend real que traslada las reglas de negocio del navegador a comandos de dominio, manteniendo los mismos nombres de recursos que consume la Frontend Web Application.
</p>

<p align="justify">
El backend se organizó en los bounded contexts definidos en el Capítulo IV: <strong>Shared</strong>, <strong>IAM</strong>, <strong>Inventory</strong>, <strong>Dispatch</strong>, <strong>Traceability</strong>, <strong>Telemetry</strong>, <strong>Incident</strong>, <strong>Analytics</strong> y <strong>Subscription</strong>, cada uno con las capas <code>domain</code>, <code>application</code>, <code>infrastructure</code> e <code>interfaces</code>. Además, la Frontend Web Application fue actualizada para consumir los Web Services con autenticación JWT, y los Web Services fueron desplegados en <strong>Railway</strong> junto con una base de datos MySQL.
</p>

<p><strong>Repositorio Web Services:</strong> <a href="https://github.com/Codecraft-16692/BevTrace-BackEnd" target="_blank">https://github.com/Codecraft-16692/BevTrace-BackEnd</a></p>
<p><strong>Repositorio Frontend:</strong> <a href="https://github.com/Codecraft-16692/BevTrace-FrontEnd" target="_blank">https://github.com/Codecraft-16692/BevTrace-FrontEnd</a></p>
<p><strong>Web Services desplegados en Railway:</strong> <a href="https://bevtrace-backend-production-fcb0f88f.up.railway.app/api/v1" target="_blank">https://bevtrace-backend-production-fcb0f88f.up.railway.app/api/v1</a></p>
<p><strong>Documentación OpenAPI en Swagger UI:</strong> <a href="https://bevtrace-backend-production-fcb0f88f.up.railway.app/swagger-ui/index.html" target="_blank">https://bevtrace-backend-production-fcb0f88f.up.railway.app/swagger-ui/index.html</a></p>
<p><strong>Frontend Web Application en Vercel:</strong> <a href="https://bev-trace-front-end.vercel.app" target="_blank">https://bev-trace-front-end.vercel.app</a></p>

#### 5.2.3.1. Sprint Planning 3

<table border="1" cellpadding="4" cellspacing="0">
  <thead>
    <tr><th colspan="2" style="text-align:center;">Sprint Planning Sprint 3</th></tr>
  </thead>
  <tbody>
    <tr><td colspan="2" style="text-align:center;"><strong>Sprint Planning Background</strong></td></tr>
    <tr><td>Date</td><td>28/10/2026</td></tr>
    <tr><td>Time</td><td>4:00 p.m.</td></tr>
    <tr><td>Location</td><td>WhatsApp, Microsoft Teams y Class (UPC)</td></tr>
    <tr><td>Prepared By</td><td>Castillo Yataco, Mauricio Sebastian</td></tr>
    <tr>
      <td>Attendees (to planning meeting)</td>
      <td>
        Castillo Yataco, Mauricio Sebastian<br>
        Ochoa Prado, Enrique Augusto
      </td>
    </tr>
    <tr><td>Sprint 3 Period</td><td>28/10/2026 - 12/11/2026</td></tr>
    <tr><td colspan="2" style="text-align:center;"><strong>Sprint 2 Review Summary</strong></td></tr>
    <tr>
      <td colspan="2" align="justify">
        Se completó la primera versión de la Frontend Web Application en Angular, con los nueve contextos de la SPA navegables, soporte bilingüe ES/EN y despliegue en Vercel. Durante la revisión se confirmó que los flujos principales de inventario, despacho, trazabilidad, telemetría, incidencias y analítica podían recorrerse de extremo a extremo, aunque los datos provenían de una Mock API con <code>json-server</code> y las reglas de negocio se ejecutaban en el navegador.
      </td>
    </tr>
    <tr><td colspan="2" style="text-align:center;"><strong>Sprint 2 Retrospective Summary</strong></td></tr>
    <tr>
      <td colspan="2" align="justify">
        El equipo identificó que la Mock API no permitía validar reglas de negocio, autenticación real ni persistencia, por lo que se acordó implementar los Web Services en Spring Boot respetando los mismos nombres de recursos y campos que consume la aplicación Angular, para facilitar la migración. Como acciones de mejora se acordó mantener GitFlow con una rama <code>feature/*</code> por bounded context, documentar cada endpoint con OpenAPI y desplegar los Web Services en un proveedor cloud con base de datos administrada.
      </td>
    </tr>
    <tr><td colspan="2" style="text-align:center;"><strong>Sprint Goal &amp; User Stories</strong></td></tr>
    <tr>
      <td colspan="2" align="justify">
        <strong>Sprint 3 Goal (Outcome-Impact-Customer-Confirmation):</strong><br><br>
        <em>Our focus is on providing the first version of the BevTrace RESTful Web Services and connecting the web application to them.</em><br><br>
        <em>We believe it delivers reliable and persistent operational data to Warehouse Operators and Logistics Managers, by moving the business rules of inventory, dispatch, traceability, telemetry, incidents, analytics and subscriptions from the browser to secured domain services.</em><br><br>
        <em>This will be confirmed when a user can sign up and sign in with a JWT token, the documented endpoints can be executed from the deployed OpenAPI documentation with sample data, and the deployed web application consumes the deployed Web Services instead of the Mock API.</em>
      </td>
    </tr>
    <tr><td>Sprint 3 Velocity</td><td>34 Story Points</td></tr>
    <tr>
      <td>Sum of Story Points</td>
      <td>34 SP (TS01: 2 · TS02: 2 · TS03: 3 · TS04: 3 · TS05: 3 · TS06: 8 · TS07: 2 · TS08: 2 · TS09: 2 · TS10: 2 · TS11: 3 · TS12: 2)</td>
    </tr>
  </tbody>
</table>

#### 5.2.3.2. Aspect Leaders and Collaborators

<p align="justify">
En esta sección se presenta la matriz <strong>Leadership-and-Collaboration (LACX)</strong> del Sprint 3. Los aspectos se derivan del Sprint 3 Goal:
</p>

<ul>
  <li><strong>Web Services: Shared, IAM, Inventory, Dispatch, Incident, Analytics &amp; Subscription:</strong> clases base, seguridad JWT, endpoints y reglas de dominio de estos contextos.</li>
  <li><strong>Web Services: Traceability &amp; Telemetry:</strong> endpoints de registros de trazabilidad, checkpoints, entregas, dispositivos IoT, lecturas y periodos de desconexión.</li>
  <li><strong>Web Services Deployment:</strong> despliegue en Railway, base de datos MySQL, variables de entorno y correcciones de producción.</li>
  <li><strong>Web Application Integration:</strong> migración de la aplicación Angular desde la Mock API hacia los Web Services.</li>
</ul>

<table border="1" cellpadding="4" cellspacing="0" align="center">
  <thead>
    <tr>
      <th>Team Member (Last Name, First Name)</th>
      <th>GitHub Username</th>
      <th>Web Services: Shared, IAM, Inventory, Dispatch, Incident, Analytics &amp; Subscription</th>
      <th>Web Services: Traceability &amp; Telemetry</th>
      <th>Web Services Deployment</th>
      <th>Web Application Integration</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>Castillo Yataco, Mauricio Sebastian</td><td>M4uricioCastillo</td><td>L</td><td>C</td><td>C</td><td>L</td></tr>
    <tr><td>Ochoa Prado, Enrique Augusto</td><td>EnriqueO-18</td><td>C</td><td>L</td><td>L</td><td>C</td></tr>
  </tbody>
</table>

<ul>
  <li><strong>L</strong> = Líder del aspecto</li>
  <li><strong>C</strong> = Colaborador en el aspecto</li>
</ul>

#### 5.2.3.3. Sprint Backlog 3

<p align="justify">
El Sprint Backlog 3 reúne las Technical Stories del Product Backlog definido en el Capítulo III asociadas a los Web Services de BevTrace, junto con las tareas de despliegue e integración. Las tareas son monitoreadas mediante <strong>Jira</strong>.
</p>

<p><strong>Tablero del Sprint 3 en Jira:</strong> <a href="https://acortar.link/3wP02w" target="_blank">https://acortar.link/3wP02w</a></p>

<div align="center">
  <img src="../assets/Chapter5/sprint3-board.png" alt="Sprint 3 Board Screenshot" width="100%">
  <p><em>Figura: Tablero del Sprint 3 en Jira</em></p>
</div>

<table border="1" cellpadding="4" cellspacing="0">
  <thead>
    <tr><th colspan="8" style="text-align:center;">Sprint # 3</th></tr>
    <tr><th colspan="2">User Story</th><th colspan="6">Work-Item / Task</th></tr>
    <tr><th>Id</th><th>Title</th><th>Id</th><th>Title</th><th>Description</th><th>Estimation (Hours)</th><th>Assigned To</th><th>Status (To-do / In-Process / To-Review / Done)</th></tr>
  </thead>
  <tbody>
    <tr><td rowspan="2">TS09</td><td rowspan="2">Endpoint de autenticación de usuarios</td><td>T301</td><td>Implementar hashing de contraseñas y generación de tokens JWT</td><td>Servicios de hashing con BCrypt y de emisión y validación de tokens JWT en la capa de infraestructura de IAM.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td>T302</td><td>Implementar endpoint de tokens y filtro de autorización</td><td>Endpoint <code>POST /api/v1/authentication/tokens</code> que valida credenciales y retorna el token, y filtro que autoriza cada solicitud con el token.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td rowspan="2">TS10</td><td rowspan="2">Endpoint de registro de usuario</td><td>T303</td><td>Implementar comando de registro con política de contraseñas</td><td>Comando de registro en el aggregate <code>User</code> que valida el rol solicitado y aplica la política de contraseñas.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td>T304</td><td>Implementar endpoint de registros y semilla de roles</td><td>Endpoint <code>POST /api/v1/authentication/registrations</code> y carga inicial de los roles y del usuario administrador.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td rowspan="3">TS01</td><td rowspan="3">Endpoint de consulta de nivel de stock por lote</td><td>T305</td><td>Implementar aggregates de productos, lotes y zonas</td><td>Aggregates <code>Product</code>, <code>ProductBatch</code> y <code>WarehouseZone</code> con sus servicios de comandos y consultas.</td><td>6h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td>T306</td><td>Implementar registro de mermas y conciliación</td><td>Aggregates <code>WasteRecord</code>, <code>InventoryReconciliation</code> e <code>InventoryDiscrepancy</code> con el ajuste de stock al resolver discrepancias.</td><td>6h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td>T307</td><td>Implementar endpoints REST de inventario</td><td>Endpoints de <code>products</code>, <code>batches</code>, <code>zones</code>, <code>waste-records</code>, <code>reconciliations</code> y <code>discrepancies</code>.</td><td>5h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td rowspan="2">TS02</td><td rowspan="2">Endpoint de consulta de estado de despacho</td><td>T308</td><td>Implementar aggregate de órdenes de despacho</td><td>Aggregate <code>DispatchOrder</code> con programación, prioridad y asignación de vehículo, junto con conductores, vehículos y destinos.</td><td>6h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td>T309</td><td>Implementar validación de carga, salida y cancelación</td><td>Comandos de validación de carga, salida y cancelación expuestos como subrecursos de <code>dispatch-orders</code>.</td><td>6h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td rowspan="2">TS03</td><td rowspan="2">Webhook de notificación de despacho completado</td><td>T310</td><td>Publicar el evento de despacho completado</td><td>Emitir un evento de dominio cuando una orden de despacho se completa.</td><td>4h</td><td>Ochoa, Enrique</td><td>To-do</td></tr>
    <tr><td>T311</td><td>Implementar el envío del webhook</td><td>Enviar la notificación del evento a la URL configurada por el sistema externo.</td><td>4h</td><td>Ochoa, Enrique</td><td>To-do</td></tr>
    <tr><td rowspan="2">TS04</td><td rowspan="2">Endpoint de historial de trazabilidad de un lote</td><td>T312</td><td>Implementar aggregate de trazabilidad y su manejador de eventos</td><td>Aggregate <code>TraceabilityLog</code> con checkpoints de ruta, creado a partir de los eventos de despacho.</td><td>5h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
    <tr><td>T313</td><td>Implementar confirmación y rechazo de entregas</td><td>Endpoints de <code>logs</code>, <code>route-checkpoints</code> y <code>delivery-records</code>, con las entregas y rechazos como subrecursos de <code>logs</code>.</td><td>4h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
    <tr><td rowspan="2">TS05</td><td rowspan="2">Endpoint de aprovisionamiento de dispositivo IoT</td><td>T314</td><td>Implementar aggregate de dispositivos y modelos</td><td>Aggregates <code>TelemetryDevice</code> y <code>DeviceModel</code> con la regla de un dispositivo por vehículo.</td><td>4h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
    <tr><td>T315</td><td>Implementar endpoints de aprovisionamiento</td><td>Endpoints de <code>devices</code> y <code>models</code> para aprovisionar y consultar dispositivos.</td><td>4h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
    <tr><td rowspan="2">TS06</td><td rowspan="2">Servicio de ingesta de telemetría de sensores</td><td>T316</td><td>Implementar ingesta de lecturas</td><td>Aggregate <code>LocationStream</code> y endpoint <code>location-streams</code> para registrar ubicación, velocidad y temperatura.</td><td>4h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
    <tr><td>T317</td><td>Implementar detección de desconexiones</td><td>Tarea programada que registra los periodos de desconexión y endpoint <code>disconnection-periods</code>.</td><td>4h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
    <tr><td rowspan="2">TS07</td><td rowspan="2">Endpoint de consulta de incidencias abiertas</td><td>T318</td><td>Implementar reglas de alerta y detección de incidentes</td><td>Aggregates <code>AlertRule</code> e <code>IncidentRecord</code> con la detección de anomalías según las tolerancias.</td><td>5h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td>T319</td><td>Implementar atención de incidentes y notificaciones</td><td>Reconocimiento, acciones correctivas y resolución de incidentes, y notificaciones por rol, con sus endpoints.</td><td>5h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td rowspan="2">TS08</td><td rowspan="2">Endpoint de exportación de indicadores operativos</td><td>T320</td><td>Implementar cálculo de indicadores</td><td>Servicio de consulta y endpoint <code>analytics/indicators</code> con los indicadores operativos.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td>T321</td><td>Implementar reportes logísticos</td><td>Aggregate <code>LogisticsReport</code> y endpoint <code>logistics-reports</code> para generar y consultar reportes por periodo.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td rowspan="2">TS11</td><td rowspan="2">Endpoint de creación de suscripción con pago</td><td>T322</td><td>Implementar aggregate de suscripción con pago simulado</td><td>Aggregates <code>Subscription</code> y <code>Payment</code> con los planes de <code>SubscriptionPlan</code> y el pago simulado.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td>T323</td><td>Implementar endpoints de suscripción y cancelación</td><td>Endpoints de <code>subscriptions</code> y <code>subscription-plans</code>, con la cancelación como subrecurso.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td rowspan="1">TS12</td><td rowspan="1">Endpoint de consulta de pagos</td><td>T324</td><td>Implementar consulta de pagos por usuario</td><td>Endpoint de <code>payments</code> con el historial de pagos, restringido a los pagos del usuario autenticado.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td rowspan="2">-</td><td rowspan="2">Despliegue de los Web Services</td><td>T325</td><td>Desplegar Web Services y MySQL en Railway</td><td>Configurar el servicio desde el repositorio con el <code>Dockerfile</code> y agregar la base de datos MySQL.</td><td>4h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
    <tr><td>T326</td><td>Configurar el entorno de producción</td><td>Variables de entorno, dominio público y <code>@EnableJpaAuditing</code> para registrar <code>createdAt</code> y <code>updatedAt</code>.</td><td>4h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
    <tr><td rowspan="2">-</td><td rowspan="2">Integración de la Web Application</td><td>T327</td><td>Migrar la aplicación Angular a los Web Services</td><td>Reemplazar la Mock API por los Web Services con autenticación JWT en todos los contextos.</td><td>6h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td>T328</td><td>Apuntar la aplicación desplegada a los Web Services</td><td>Actualizar la URL de producción en <code>environment.ts</code> hacia Railway y verificar la integración desplegada.</td><td>4h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
  </tbody>
</table>

#### 5.2.3.4. Development Evidence for Sprint Review

<p align="justify">
En el Sprint 3 se implementó la primera versión de los Web Services de BevTrace y se integró la Frontend Web Application con ellos. En el repositorio de Web Services se desarrolló cada bounded context en una rama <code>feature/*</code> integrada a <code>develop</code> mediante Pull Requests y luego a <code>main</code>. En el repositorio Frontend se reemplazó la Mock API por llamadas autenticadas a los Web Services. Al cierre del sprint, en la rama <code>feat/rest-resource-naming</code> de ambos repositorios, los endpoints de acciones se renombraron a sustantivos en plural (por ejemplo <code>/tokens</code>, <code>/registrations</code> y <code>/departures</code>), se incorporó la gestión de permisos de usuarios y el registro de productos, y se retiraron los formularios de newsletter y contacto. La siguiente tabla presenta los commits de implementación de cada repositorio durante el sprint, sin considerar los commits de merge.
</p>

<p><strong>Repositorio:</strong> <a href="https://github.com/Codecraft-16692/BevTrace-BackEnd" target="_blank">Codecraft-16692/BevTrace-BackEnd</a> (141 commits)</p>

<table border="1" cellpadding="4" cellspacing="0">
  <thead><tr><th>Repository</th><th>Branch</th><th>Commit Id</th><th>Commit Message</th><th>Commit Message Body</th><th>Committed on (Date)</th></tr></thead>
  <tbody>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feat/rest-resource-naming</td><td>5c67554</td><td>docs(api): update endpoint paths and incident class diagram</td><td>-</td><td>14/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feat/rest-resource-naming</td><td>cc5b406</td><td>refactor(subscription): remove newsletter and contact request endpoints</td><td>-</td><td>14/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feat/rest-resource-naming</td><td>2b4da6e</td><td>refactor(subscription): expose subscription cancellation as cancellations resource</td><td>-</td><td>14/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feat/rest-resource-naming</td><td>499b915</td><td>refactor(traceability): use plural resource names for traceability log actions</td><td>-</td><td>14/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feat/rest-resource-naming</td><td>be8efe5</td><td>fix(inventory): restrict batch registration to administrators and logistics managers</td><td>-</td><td>14/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feat/rest-resource-naming</td><td>d8e395a</td><td>refactor(inventory): use plural resource names for reconciliation and discrepancy actions</td><td>-</td><td>14/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feat/rest-resource-naming</td><td>040833e</td><td>feat(inventory): add product registration endpoint</td><td>-</td><td>14/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feat/rest-resource-naming</td><td>ca0bbca</td><td>refactor(dispatch): use plural resource names for dispatch order actions</td><td>-</td><td>14/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feat/rest-resource-naming</td><td>aae2680</td><td>refactor(incident): use plural resource names for incident actions</td><td>-</td><td>14/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feat/rest-resource-naming</td><td>bc6c661</td><td>refactor(iam): expose authentication as tokens and registrations resources</td><td>-</td><td>14/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feat/rest-resource-naming</td><td>072a295</td><td>feat(iam): manage user access through permissions and revocations</td><td>-</td><td>14/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feat/rest-resource-naming</td><td>bd66345</td><td>feat(iam): seed default roles and administrator account</td><td>-</td><td>14/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>fix/enable-jpa-auditing</td><td>32173e1</td><td>fix(shared): enable jpa auditing to populate created and updated timestamps</td><td>-</td><td>10/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>2543fdc</td><td>docs(telemetry): add database diagram</td><td>-</td><td>09/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>4d706a0</td><td>docs(traceability): add database diagram</td><td>-</td><td>09/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>90043c3</td><td>docs(telemetry): add backend class diagram</td><td>-</td><td>09/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>d3a8160</td><td>docs(traceability): add backend class diagram</td><td>-</td><td>09/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>d68a7a7</td><td>feat(telemetry): add disconnection periods controller</td><td>-</td><td>09/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>bef8485</td><td>feat(traceability): add delivery records controller</td><td>-</td><td>09/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>871fc93</td><td>feat(telemetry): add disconnection period resource and assembler</td><td>-</td><td>09/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>aa34ede</td><td>feat(traceability): add delivery record resource and assembler</td><td>-</td><td>09/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>1240127</td><td>feat(telemetry): add location streams controller</td><td>-</td><td>09/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>9dfce63</td><td>feat(traceability): add route checkpoints controller</td><td>-</td><td>09/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>414b944</td><td>feat(telemetry): add location stream resource and assembler</td><td>-</td><td>09/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>bfe7db5</td><td>feat(telemetry): add telemetry devices controller</td><td>-</td><td>09/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>b788c83</td><td>feat(traceability): add route checkpoint resource and assembler</td><td>-</td><td>09/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>261cef2</td><td>feat(telemetry): add telemetry device resources and assemblers</td><td>-</td><td>09/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>a709d41</td><td>feat(traceability): add traceability logs controller</td><td>-</td><td>09/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>e0e5c59</td><td>feat(telemetry): add device models controller</td><td>-</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>ff8b705</td><td>feat(traceability): add traceability log resources and assemblers</td><td>-</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>e33356e</td><td>feat(telemetry): add device model resource and assembler</td><td>-</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>691fcc4</td><td>feat(traceability): add traceability context facade for other bounded contexts</td><td>-</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>chore/project-docs-and-tests</td><td>7451962</td><td>docs: add architecture, api and context map documentation</td><td>Architecture notes, REST API reference, redundancy review, frontend migration guide and the bounded context map.</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>chore/project-docs-and-tests</td><td>39d126f</td><td>test: add application context loads test</td><td>Boots the Spring application context against an in-memory H2 database.</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/analytics</td><td>0eb1c28</td><td>docs(analytics): add backend and database diagrams</td><td>PlantUML class diagram of the analytics context and its database diagram.</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>3ee4e18</td><td>feat(telemetry): add telemetry context facade for other bounded contexts</td><td>-</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/analytics</td><td>4b372ae</td><td>feat(analytics): add indicators and reports controllers</td><td>IndicatorsController and LogisticsReportsController with their resources and assemblers.</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/analytics</td><td>6419a66</td><td>feat(analytics): add jpa adapter, report entity and kpi embeddable</td><td>LogisticsReportPersistenceEntity and KpiMetricEmbeddable with their repository and adapter.</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/analytics</td><td>1bf6b06</td><td>feat(analytics): add report and indicator services</td><td>LogisticsReportCommandService, LogisticsReportQueryService and IndicatorQueryService. Includes the ACL outbound service that reads data from other contexts.</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/analytics</td><td>056212e</td><td>feat(analytics): add report command, queries and kpi calculator</td><td>GenerateLogisticsReportCommand, report and indicator queries, the repository port and the KpiCalculator domain service.</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/analytics</td><td>f9ecd00</td><td>feat(analytics): add logistics report aggregate and value objects</td><td>LogisticsReport aggregate and the value objects used by its KPIs.</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>9404169</td><td>feat(traceability): add delivery record query service</td><td>-</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>fa51ef1</td><td>feat(telemetry): add disconnection period query service</td><td>-</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>6dded8a</td><td>feat(traceability): add route checkpoint query service</td><td>-</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>b6364a5</td><td>feat(telemetry): add location stream query service</td><td>-</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/dispatch</td><td>5680a85</td><td>docs(dispatch): add backend and database diagrams</td><td>PlantUML class diagram of the dispatch context and its database diagram.</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/dispatch</td><td>d989a31</td><td>feat(dispatch): add rest controllers, resources and facade</td><td>Controllers for dispatch orders, cargo assignments, destinations, drivers and vehicles. Includes resources, assemblers and DispatchContextFacade.</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/dispatch</td><td>482ec9f</td><td>feat(dispatch): add jpa entities, repositories and adapters</td><td>Persistence of the five dispatch aggregates with Spring Data JPA.</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>9a05df3</td><td>feat(telemetry): add telemetry device query service</td><td>-</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/dispatch</td><td>92824ba</td><td>feat(dispatch): add command service, query services and event handler</td><td>DispatchOrderCommandService, five query services and DeliveryConfirmedEventHandler.</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/dispatch</td><td>bf00851</td><td>feat(dispatch): add dispatch commands, queries and cargo policy</td><td>Commands: ScheduleDispatchOrder, AssignVehicle, ValidateCargo, RegisterDeparture, CompleteDelivery, ChangeDispatchPriority and CancelDispatchOrder. Includes the repository ports and the CargoPolicy domain service.</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/dispatch</td><td>d9a6612</td><td>feat(dispatch): add dispatch aggregates and domain events</td><td>Aggregates: DispatchOrder, CargoAssignment, DeliveryDestination, Driver and TransportVehicle.</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/iam</td><td>440da7d</td><td>docs(iam): add backend and database diagrams</td><td>PlantUML class diagram of the iam context and its database diagram.</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/iam</td><td>d584e1d</td><td>feat(iam): add auth, users and roles controllers</td><td>AuthenticationController, UsersController and RolesController with their resources and assemblers. Includes IamContextFacade for other contexts.</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>46b9dd6</td><td>feat(traceability): add traceability log query service</td><td>-</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/iam</td><td>ae9596c</td><td>feat(iam): add bcrypt hashing, jwt tokens and security pipeline</td><td>Includes WebSecurityConfiguration, the request authorization pipeline and UserDetailsServiceImpl.</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/iam</td><td>67d20dd</td><td>feat(iam): add jpa entities, repositories and adapters</td><td>Persistence of users and roles with Spring Data JPA.</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/iam</td><td>ce014a1</td><td>feat(iam): add user command service and query services</td><td>UserCommandService, UserQueryService and RoleQueryService. Includes the outbound ports used for password hashing and token generation.</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>f6fb83b</td><td>feat(telemetry): add device model query service</td><td>-</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/iam</td><td>105520d</td><td>feat(iam): add auth commands, queries and password policy</td><td>Commands: SignInCommand, SignUpCommand, AssignRoleCommand, ChangeUserStatusCommand. Includes the repository ports and the PasswordPolicy domain service.</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/iam</td><td>8c7d62e</td><td>feat(iam): add User aggregate and Role entity</td><td>Domain model of the identity and access context.</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>c62442a</td><td>feat(traceability): add event handlers for dispatch departure and telemetry readings</td><td>-</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>c6fa17a</td><td>feat(telemetry): add connectivity monitor scheduler</td><td>-</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>e34c359</td><td>feat(traceability): add traceability log command service</td><td>-</td><td>08/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>155aba0</td><td>feat(telemetry): add location stream command service</td><td>-</td><td>07/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>6c3809b</td><td>feat(traceability): add delivery record repository adapter</td><td>-</td><td>07/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>2bfd7a6</td><td>feat(telemetry): add telemetry device command service</td><td>-</td><td>07/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>383ef3b</td><td>feat(traceability): add delivery record persistence entity and jpa repository</td><td>-</td><td>07/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>ab596e6</td><td>feat(telemetry): add disconnection period repository adapter</td><td>-</td><td>07/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>1e7f71c</td><td>feat(telemetry): add disconnection period persistence entity and jpa repository</td><td>-</td><td>07/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>cabcac2</td><td>feat(traceability): add route checkpoint repository adapter</td><td>-</td><td>07/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>5dbdd06</td><td>feat(telemetry): add location stream repository adapter</td><td>-</td><td>07/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>4afee87</td><td>feat(traceability): add route checkpoint persistence entity and jpa repository</td><td>-</td><td>07/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>a67c043</td><td>feat(telemetry): add location stream persistence entity and jpa repository</td><td>-</td><td>07/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>7c09b3f</td><td>feat(traceability): add traceability log repository adapter</td><td>-</td><td>07/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>8c047f0</td><td>feat(telemetry): add telemetry device repository adapter</td><td>-</td><td>07/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>1b2780c</td><td>feat(traceability): add traceability log persistence entity and jpa repository</td><td>-</td><td>07/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>ce3e66b</td><td>feat(telemetry): add telemetry device persistence entity and jpa repository</td><td>-</td><td>07/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>120f371</td><td>feat(traceability): add route planner domain service</td><td>-</td><td>07/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/incident</td><td>c70a42f</td><td>docs(incident): add backend and database diagrams</td><td>-</td><td>06/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>8c97430</td><td>feat(telemetry): add device model repository adapter</td><td>-</td><td>06/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>5942edf</td><td>feat(telemetry): add device model persistence entity and jpa repository</td><td>-</td><td>06/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/incident</td><td>27d992b</td><td>feat(incident): add rest controllers and resources</td><td>-</td><td>06/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>b22930f</td><td>feat(traceability): add delivery record repository port</td><td>-</td><td>06/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/incident</td><td>0405a77</td><td>feat(incident): add jpa entities, repositories and adapters</td><td>-</td><td>06/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>d2b117a</td><td>feat(telemetry): add disconnection period repository port</td><td>-</td><td>06/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>b12a71f</td><td>feat(traceability): add route checkpoint repository port</td><td>-</td><td>06/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/incident</td><td>d6d5273</td><td>feat(incident): add services, event handlers and anomaly scheduler</td><td>-</td><td>06/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>7fddc18</td><td>feat(telemetry): add location stream repository port</td><td>-</td><td>06/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/incident</td><td>8558f1c</td><td>feat(incident): add domain model, commands and queries</td><td>-</td><td>06/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>1f275be</td><td>feat(traceability): add traceability log repository port</td><td>-</td><td>06/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>3fe469b</td><td>feat(telemetry): add telemetry device repository port</td><td>-</td><td>06/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>d2b023e</td><td>feat(traceability): add delivery record queries</td><td>-</td><td>06/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>23e8a00</td><td>feat(telemetry): add device model repository port</td><td>-</td><td>06/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>58e2847</td><td>feat(traceability): add route checkpoint queries</td><td>-</td><td>06/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>3c7130a</td><td>feat(telemetry): add disconnection period queries</td><td>-</td><td>06/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>0a6c29f</td><td>feat(telemetry): add location stream queries</td><td>-</td><td>06/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>6756884</td><td>feat(traceability): add traceability log queries</td><td>-</td><td>06/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>0056121</td><td>feat(telemetry): add telemetry device queries</td><td>-</td><td>06/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>178e89a</td><td>feat(traceability): add confirm and reject delivery commands</td><td>-</td><td>05/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>bc240b8</td><td>feat(telemetry): add device model queries</td><td>-</td><td>05/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>a31b98d</td><td>feat(traceability): add update position command</td><td>-</td><td>05/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>59771ae</td><td>feat(telemetry): add detect disconnections command</td><td>-</td><td>05/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>4e0329d</td><td>feat(traceability): add start route command</td><td>-</td><td>05/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>92713cd</td><td>feat(telemetry): add record reading command</td><td>-</td><td>05/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>ef34634</td><td>feat(traceability): add delivery record aggregate</td><td>-</td><td>05/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>40cec44</td><td>feat(telemetry): add provision device command</td><td>-</td><td>05/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>86f0892</td><td>feat(traceability): add delivery confirmed domain event</td><td>-</td><td>05/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>d63c544</td><td>feat(telemetry): add disconnection period aggregate</td><td>-</td><td>05/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>d479e95</td><td>feat(telemetry): add location stream aggregate</td><td>-</td><td>05/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>d5e1a90</td><td>feat(traceability): add route checkpoint aggregate</td><td>-</td><td>05/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>f4f1866</td><td>feat(telemetry): add reading recorded domain event</td><td>-</td><td>05/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>6b35438</td><td>feat(traceability): add traceability log aggregate</td><td>-</td><td>05/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>12fff2e</td><td>feat(telemetry): add telemetry device aggregate</td><td>-</td><td>05/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>aed0989</td><td>feat(traceability): add delivery outcome value object</td><td>-</td><td>04/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>575720c</td><td>feat(telemetry): add device model aggregate</td><td>-</td><td>04/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>2206347</td><td>feat(traceability): add checkpoint status value object</td><td>-</td><td>04/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>8245010</td><td>feat(telemetry): add data status value object</td><td>-</td><td>04/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/traceability</td><td>c0d6393</td><td>feat(traceability): add log status value object</td><td>-</td><td>04/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/telemetry</td><td>5a71caf</td><td>feat(telemetry): add connection status value object</td><td>-</td><td>04/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/subscription</td><td>c585d70</td><td>docs(subscription): add backend and database diagrams</td><td>-</td><td>04/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/subscription</td><td>09334a4</td><td>feat(subscription): add rest controllers and resources</td><td>-</td><td>04/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/subscription</td><td>b2efa47</td><td>feat(subscription): add jpa entities, repositories and adapters</td><td>-</td><td>04/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/subscription</td><td>e004484</td><td>feat(subscription): add command and query services</td><td>-</td><td>04/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/subscription</td><td>076eb20</td><td>feat(subscription): add domain model, commands and queries</td><td>-</td><td>04/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/inventory</td><td>47eabfd</td><td>docs(inventory): add backend and database diagrams</td><td>-</td><td>04/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/inventory</td><td>4a318b2</td><td>feat(inventory): add rest controllers, resources and acl facade</td><td>-</td><td>04/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/inventory</td><td>a34d8cb</td><td>feat(inventory): add jpa entities, repositories and adapters</td><td>-</td><td>04/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/inventory</td><td>7f7b34d</td><td>feat(inventory): add command and query services</td><td>-</td><td>04/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/inventory</td><td>a9e330c</td><td>feat(inventory): add domain model, commands and queries</td><td>-</td><td>04/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/shared</td><td>57a02e9</td><td>docs(shared): add backend diagram</td><td>-</td><td>04/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/shared</td><td>54df3b1</td><td>feat(shared): add global exception handler and response assemblers</td><td>-</td><td>04/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/shared</td><td>ed6d496</td><td>feat(shared): add openapi and i18n configuration</td><td>-</td><td>04/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/shared</td><td>a9f4d73</td><td>feat(shared): add auditable entity, naming strategy and filter specifications</td><td>-</td><td>04/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/shared</td><td>fa8b800</td><td>feat(shared): add result types and base aggregate root</td><td>-</td><td>04/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>main</td><td>e0b3f8c</td><td>docs: add project readme</td><td>-</td><td>04/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>main</td><td>cd62abb</td><td>feat: add spring boot application entry point</td><td>-</td><td>04/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>main</td><td>d24dc28</td><td>chore: add docker and docker compose setup</td><td>-</td><td>04/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>main</td><td>87770b9</td><td>chore: add application properties for dev and prod</td><td>-</td><td>04/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>main</td><td>c8145f4</td><td>chore: add maven build and gitignore</td><td>-</td><td>04/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>main</td><td>f72ad95</td><td>Delete server directory</td><td>-</td><td>04/11/2026</td></tr>
  </tbody>
</table>

<p><strong>Repositorio:</strong> <a href="https://github.com/Codecraft-16692/BevTrace-FrontEnd" target="_blank">Codecraft-16692/BevTrace-FrontEnd</a> (34 commits)</p>

<table border="1" cellpadding="4" cellspacing="0">
  <thead><tr><th>Repository</th><th>Branch</th><th>Commit Id</th><th>Commit Message</th><th>Commit Message Body</th><th>Committed on (Date)</th></tr></thead>
  <tbody>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feat/rest-resource-naming</td><td>a47ada2</td><td>feat(i18n): add translations for permissions, product registration and role restrictions</td><td>-</td><td>14/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feat/rest-resource-naming</td><td>7630f68</td><td>refactor(subscription): remove newsletter and contact request features</td><td>-</td><td>14/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feat/rest-resource-naming</td><td>6ce8310</td><td>feat(telemetry): add device provisioning shortcut for logistics managers</td><td>-</td><td>14/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feat/rest-resource-naming</td><td>9399e4d</td><td>feat(incident): restrict rule management and detection to logistics managers</td><td>-</td><td>14/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feat/rest-resource-naming</td><td>b1cc160</td><td>feat(dispatch): restrict order scheduling to logistics managers</td><td>-</td><td>14/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feat/rest-resource-naming</td><td>6f2cb24</td><td>feat(inventory): restrict discrepancy resolution to logistics managers</td><td>-</td><td>14/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feat/rest-resource-naming</td><td>fb09514</td><td>feat(shared): show navigation options according to the user role</td><td>-</td><td>14/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feat/rest-resource-naming</td><td>00aa021</td><td>feat(inventory): add product registration form</td><td>-</td><td>14/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feat/rest-resource-naming</td><td>573ba2a</td><td>feat(iam): grant permissions and revoke access from the user list</td><td>-</td><td>14/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feat/rest-resource-naming</td><td>63c4faf</td><td>refactor(traceability): use plural resource names for traceability log actions</td><td>-</td><td>14/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feat/rest-resource-naming</td><td>da76067</td><td>refactor(inventory): use plural resource names for reconciliation and discrepancy actions</td><td>-</td><td>14/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feat/rest-resource-naming</td><td>ab5061e</td><td>refactor(dispatch): use plural resource names for dispatch order actions</td><td>-</td><td>14/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feat/rest-resource-naming</td><td>4e7022d</td><td>refactor(incident): use plural resource names for incident actions</td><td>-</td><td>14/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feat/rest-resource-naming</td><td>8301c7b</td><td>refactor(iam): call tokens and registrations authentication endpoints</td><td>-</td><td>14/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feat/backend-integration</td><td>ee2fbbc</td><td>chore: remove json-server mock</td><td>Delete the server folder, the api script and the json-server dependency. Update the README to run against the backend.</td><td>10/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feat/backend-integration</td><td>c4d1b2f</td><td>feat(subscription): subscribe, cancel and public forms via the backend</td><td>Payment, card validation and declined-card handling are done by the server. Cancellation uses POST /subscriptions/{id}/cancellation.</td><td>10/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feat/backend-integration</td><td>863f511</td><td>feat(analytics): generate reports on the backend</td><td>POST /logistics-reports computes the KPIs server-side.</td><td>10/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feat/backend-integration</td><td>c9a27b0</td><td>feat(incident): run detection and incident actions on the backend</td><td>Detection uses POST /incidents/detections. Acknowledge, corrective action and resolution are commands. Notifications are created by the server.</td><td>10/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feat/backend-integration</td><td>23f2c10</td><td>feat(telemetry): provision devices through the backend</td><td>The server validates duplicated codes and one device per vehicle.</td><td>10/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feat/backend-integration</td><td>754da33</td><td>feat(traceability): confirm and reject deliveries through the backend</td><td>Route tracing now starts on departure on the server. Remove the client-side log, checkpoint and record creation.</td><td>10/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feat/backend-integration</td><td>9d7008a</td><td>feat(dispatch): use dispatch order commands</td><td>Schedule, vehicle assignment, cargo validation, priority, departure and cancellation are single calls. Weight, pallets, stock and vehicle release are handled by the server.</td><td>10/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feat/backend-integration</td><td>f3bd482</td><td>feat(inventory): use batch, waste and reconciliation commands</td><td>The backend enforces duplicate codes, stock deduction, discrepancies and notifications. Client-side stock updates are removed.</td><td>10/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feat/backend-integration</td><td>0897ef9</td><td>feat(iam): authenticate against the backend with JWT</td><td>Sign-in and sign-up post to /authentication. The interceptor only touches API requests and signs out on 401. Role and active changes use PATCH /users/{id}/role|active.</td><td>10/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feat/backend-integration</td><td>a7b7a5c</td><td>feat(shared): map backend error details and add command calls</td><td>Errors carrying an i18n key in details become BusinessError. BaseApiEndpoint gets command() for POST/PATCH sub-resources and tolerates forbidden relation lookups.</td><td>10/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feat/backend-integration</td><td>1cb5216</td><td>chore(env): point development API to the Spring backend</td><td>Use http://localhost:8080/api/v1 instead of the json-server mock.</td><td>10/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>main</td><td>72e2a1b</td><td>chore(release): 1.1.0</td><td>-</td><td>28/10/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>fix/remove-simulations-and-plural-routes</td><td>6d0d78b</td><td>fix(traceability): close lifecycle hook comment in route map</td><td>-</td><td>28/10/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>fix/remove-simulations-and-plural-routes</td><td>c4d4e5b</td><td>fix(routing): redirect empty path to home before the authenticated layout</td><td>-</td><td>28/10/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>fix/remove-simulations-and-plural-routes</td><td>75be5b4</td><td>docs(i18n): update translations and README after removing simulations</td><td>-</td><td>28/10/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>fix/remove-simulations-and-plural-routes</td><td>d711826</td><td>feat(shared): add auto-refresh helper and refresh buttons</td><td>-</td><td>28/10/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>fix/remove-simulations-and-plural-routes</td><td>81e75bb</td><td>refactor(dispatch): remove simulated pallet scan buttons</td><td>-</td><td>28/10/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>fix/remove-simulations-and-plural-routes</td><td>4b3129d</td><td>refactor(traceability): remove simulated checkpoints and read position from API</td><td>-</td><td>28/10/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>fix/remove-simulations-and-plural-routes</td><td>0a7171b</td><td>refactor(telemetry): remove IoT simulator and make device panel read-only</td><td>-</td><td>28/10/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>fix/remove-simulations-and-plural-routes</td><td>10a9a79</td><td>refactor(routing): use plural resource paths under each bounded context</td><td>-</td><td>28/10/2026</td></tr>
  </tbody>
</table>

#### 5.2.3.5. Execution Evidence for Sprint Review

<p align="justify">
Al cierre del Sprint 3, BevTrace cuenta con Web Services desplegados y documentados, y con una Frontend Web Application que consume dichos servicios mediante autenticación JWT. El usuario puede registrarse, iniciar sesión y operar los flujos de inventario, despacho, trazabilidad, telemetría, incidencias, analítica y suscripción con datos persistidos en MySQL.
</p>

<p align="justify">
Las siguientes capturas muestran el recorrido principal realizado sobre la Frontend Web Application desplegada en Vercel, conectada a los Web Services en Railway: ingreso de lotes, registro de mermas, programación, autorización, validación y salida de un despacho, seguimiento de la ruta en el mapa de trazabilidad, aprovisionamiento de un dispositivo IoT y consulta de los planes de suscripción. Para el recorrido se utilizaron un usuario con rol <em>Logistics Manager</em> y otro con rol <em>Warehouse Operator</em>, junto con datos de catálogo de ejemplo cargados en la base de datos.
</p>

<div align="center">
  <img src="../assets/Chapter5/sprint3/webapp-dashboard.png" alt="dashboard" width="90%">
  <p><em>Figura: Panel principal con el resumen operativo calculado a partir de los Web Services</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint3/webapp-inventory-catalog.png" alt="inventory-catalog" width="90%">
  <p><em>Figura: Catálogo de inventario con los lotes registrados e ingresados al almacén</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint3/webapp-waste-registry.png" alt="waste-registry" width="90%">
  <p><em>Figura: Registro de una merma y actualización del stock del lote</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint3/webapp-schedule-dispatch.png" alt="schedule-dispatch" width="90%">
  <p><em>Figura: Programación de un despacho con destino, prioridad y carga</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint3/webapp-cargo-validated.png" alt="cargo-validated" width="90%">
  <p><em>Figura: Validación de los pallets cargados por el operador de almacén</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint3/webapp-dispatch-in-transit.png" alt="dispatch-in-transit" width="90%">
  <p><em>Figura: Despacho en tránsito luego del registro de salida</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint3/webapp-traceability-map.png" alt="traceability-map" width="90%">
  <p><em>Figura: Mapa de trazabilidad de la ruta activa generado al iniciar el despacho</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint3/webapp-device-connectivity.png" alt="device-connectivity" width="90%">
  <p><em>Figura: Conectividad del dispositivo IoT aprovisionado en el vehículo</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint3/webapp-plans.png" alt="plans" width="90%">
  <p><em>Figura: Planes de suscripción obtenidos desde los Web Services</em></p>
</div>

<p align="justify">
El video de navegación del Sprint 3, de 9:03 minutos, recorre la Frontend Web Application desplegada y conectada a los Web Services, con la sesión iniciada como Jefe de Logística. Se muestran todos los módulos de la aplicación: Panel, Inventario, Despachos, Trazabilidad, Dispositivos IoT, Incidencias, Analítica y Suscripción, con datos obtenidos desde los Web Services.
</p>

<div align="center">
  <img src="../assets/Chapter5/sprint3/navigation-video.png" alt="Video de navegación del Sprint 3" width="90%">
  <p><em>Figura: Video de navegación de la aplicación web en el Sprint 3</em></p>
</div>

<p><strong>Video de navegación del Sprint 3:</strong> <a href="https://1drv.ms/v/c/bb1bb7d896cb1613/IQBDOaR2aKNZRJyLhGtDC-OcAdXM8ihRa0MAaPlmpVy5dPE?e=BzvgVG" target="_blank">https://1drv.ms/v/c/bb1bb7d896cb1613/IQBDOaR2aKNZRJyLhGtDC-OcAdXM8ihRa0MAaPlmpVy5dPE?e=BzvgVG</a></p>

#### 5.2.3.6. Services Documentation Evidence for Sprint Review

<p align="justify">
En este sprint se documentaron con <strong>OpenAPI</strong> mediante springdoc los 88 endpoints de los Web Services de BevTrace, agrupados por recurso. La documentación se encuentra desplegada junto con los Web Services y permite ejecutar cada endpoint con datos de muestra desde Swagger UI. Los endpoints protegidos requieren un token JWT obtenido en <code>authentication/tokens</code>, que se envía en la cabecera <code>Authorization: Bearer &lt;token&gt;</code> mediante el botón <strong>Authorize</strong>. Los endpoints de listado aceptan filtros con <code>?campo=valor</code>, ordenamiento con <code>_sort</code> y <code>_order</code>, y límite con <code>_limit</code>.
</p>

<p><strong>Documentación desplegada:</strong> <a href="https://bevtrace-backend-production-fcb0f88f.up.railway.app/swagger-ui/index.html" target="_blank">https://bevtrace-backend-production-fcb0f88f.up.railway.app/swagger-ui/index.html</a></p>
<p><strong>Especificación OpenAPI en formato JSON:</strong> <a href="https://bevtrace-backend-production-fcb0f88f.up.railway.app/v3/api-docs" target="_blank">https://bevtrace-backend-production-fcb0f88f.up.railway.app/v3/api-docs</a></p>
<p><strong>Repositorio Web Services:</strong> <a href="https://github.com/Codecraft-16692/BevTrace-BackEnd" target="_blank">https://github.com/Codecraft-16692/BevTrace-BackEnd</a></p>

<table border="1" cellpadding="4" cellspacing="0">
  <thead><tr><th>Resource</th><th>HTTP Verb</th><th>Endpoint</th><th>Action</th><th>Parameters</th><th>Request Body</th><th>Response</th></tr></thead>
  <tbody>
    <tr><td>Authentication</td><td>POST</td><td><code>/api/v1/authentication/registrations</code></td><td>Register a user</td><td>-</td><td><code>SignUpResource</code>: roleId, name, email, phone, password</td><td>201: usuario creado</td></tr>
    <tr><td>Authentication</td><td>POST</td><td><code>/api/v1/authentication/tokens</code></td><td>Sign in</td><td>-</td><td><code>SignInResource</code>: email, password</td><td>200: usuario autenticado con <code>roles</code> y <code>token</code> JWT</td></tr>
    <tr><td>Users</td><td>GET</td><td><code>/api/v1/users</code></td><td>List users</td><td>filtros opcionales  (query)</td><td>-</td><td>200: lista de recursos</td></tr>
    <tr><td>Users</td><td>GET</td><td><code>/api/v1/users/{id}</code></td><td>Get a user by id</td><td>id (path)</td><td>-</td><td>200: recurso; 404 si no existe</td></tr>
    <tr><td>Users</td><td>POST</td><td><code>/api/v1/users/{id}/permissions</code></td><td>Grant a permission to a user</td><td>id (path)</td><td><code>GrantPermissionResource</code>: roleId</td><td>201: permiso otorgado y cuenta habilitada</td></tr>
    <tr><td>Users</td><td>POST</td><td><code>/api/v1/users/{id}/revocations</code></td><td>Revoke the access of a user</td><td>id (path)</td><td>-</td><td>201: acceso revocado y cuenta deshabilitada</td></tr>
    <tr><td>Roles</td><td>GET</td><td><code>/api/v1/roles</code></td><td>List roles</td><td>filtros opcionales  (query)</td><td>-</td><td>200: lista de recursos</td></tr>
    <tr><td>Roles</td><td>GET</td><td><code>/api/v1/roles/{id}</code></td><td>Get a role by id</td><td>id (path)</td><td>-</td><td>200: recurso; 404 si no existe</td></tr>
    <tr><td>Products</td><td>GET</td><td><code>/api/v1/products</code></td><td>List products</td><td>filtros opcionales  (query)</td><td>-</td><td>200: lista de recursos</td></tr>
    <tr><td>Products</td><td>GET</td><td><code>/api/v1/products/{id}</code></td><td>Get a product by id</td><td>id (path)</td><td>-</td><td>200: recurso; 404 si no existe</td></tr>
    <tr><td>Products</td><td>POST</td><td><code>/api/v1/products</code></td><td>Add a product to the catalogue</td><td>-</td><td><code>RegisterProductResource</code>: skuCode, name, category, volumeMl, packagingType</td><td>201: recurso creado</td></tr>
    <tr><td>WarehouseZones</td><td>GET</td><td><code>/api/v1/zones</code></td><td>List warehouse zones</td><td>filtros opcionales  (query)</td><td>-</td><td>200: lista de recursos</td></tr>
    <tr><td>WarehouseZones</td><td>GET</td><td><code>/api/v1/zones/{id}</code></td><td>Get a warehouse zone by id</td><td>id (path)</td><td>-</td><td>200: recurso; 404 si no existe</td></tr>
    <tr><td>ProductBatches</td><td>GET</td><td><code>/api/v1/batches</code></td><td>List product batches</td><td>filtros opcionales  (query)</td><td>-</td><td>200: lista de recursos</td></tr>
    <tr><td>ProductBatches</td><td>GET</td><td><code>/api/v1/batches/{id}</code></td><td>Get a product batch by id</td><td>id (path)</td><td>-</td><td>200: recurso; 404 si no existe</td></tr>
    <tr><td>ProductBatches</td><td>POST</td><td><code>/api/v1/batches</code></td><td>Register a batch announced by the plant</td><td>-</td><td><code>RegisterBatchResource</code>: productId, zoneId, batchNumber, initialQty, expirationDate</td><td>201: recurso creado</td></tr>
    <tr><td>ProductBatches</td><td>POST</td><td><code>/api/v1/batches/receptions</code></td><td>Receive a batch by scanning its code</td><td>-</td><td><code>ReceiveBatchResource</code>: scanCode</td><td>201: recurso creado</td></tr>
    <tr><td>WasteRecords</td><td>GET</td><td><code>/api/v1/waste-records</code></td><td>List waste records</td><td>filtros opcionales  (query)</td><td>-</td><td>200: lista de recursos</td></tr>
    <tr><td>WasteRecords</td><td>GET</td><td><code>/api/v1/waste-records/{id}</code></td><td>Get a waste record by id</td><td>id (path)</td><td>-</td><td>200: recurso; 404 si no existe</td></tr>
    <tr><td>WasteRecords</td><td>POST</td><td><code>/api/v1/waste-records</code></td><td>Report waste</td><td>-</td><td><code>ReportWasteResource</code>: batchId, quantity, reason</td><td>201: recurso creado</td></tr>
    <tr><td>InventoryReconciliations</td><td>GET</td><td><code>/api/v1/reconciliations</code></td><td>List inventory reconciliations</td><td>filtros opcionales  (query)</td><td>-</td><td>200: lista de recursos</td></tr>
    <tr><td>InventoryReconciliations</td><td>GET</td><td><code>/api/v1/reconciliations/{id}</code></td><td>Get an inventory reconciliation by id</td><td>id (path)</td><td>-</td><td>200: recurso; 404 si no existe</td></tr>
    <tr><td>InventoryReconciliations</td><td>POST</td><td><code>/api/v1/reconciliations</code></td><td>Run a physical reconciliation</td><td>-</td><td><code>RunReconciliationResource</code>: counts</td><td>201: recurso creado</td></tr>
    <tr><td>InventoryReconciliations</td><td>POST</td><td><code>/api/v1/reconciliations/{id}/confirmations</code></td><td>Confirm a reconciliation</td><td>id (path)</td><td>-</td><td>200: recurso actualizado</td></tr>
    <tr><td>InventoryDiscrepancies</td><td>GET</td><td><code>/api/v1/discrepancies</code></td><td>List inventory discrepancies</td><td>filtros opcionales  (query)</td><td>-</td><td>200: lista de recursos</td></tr>
    <tr><td>InventoryDiscrepancies</td><td>GET</td><td><code>/api/v1/discrepancies/{id}</code></td><td>Get an inventory discrepancy by id</td><td>id (path)</td><td>-</td><td>200: recurso; 404 si no existe</td></tr>
    <tr><td>InventoryDiscrepancies</td><td>POST</td><td><code>/api/v1/discrepancies/{id}/resolutions</code></td><td>Resolve a discrepancy</td><td>id (path)</td><td><code>ResolveDiscrepancyResource</code>: note</td><td>200: recurso actualizado</td></tr>
    <tr><td>DeliveryDestinations</td><td>GET</td><td><code>/api/v1/destinations</code></td><td>List delivery destinations</td><td>filtros opcionales  (query)</td><td>-</td><td>200: lista de recursos</td></tr>
    <tr><td>DeliveryDestinations</td><td>GET</td><td><code>/api/v1/destinations/{id}</code></td><td>Get a delivery destination by id</td><td>id (path)</td><td>-</td><td>200: recurso; 404 si no existe</td></tr>
    <tr><td>Drivers</td><td>GET</td><td><code>/api/v1/drivers</code></td><td>List drivers</td><td>filtros opcionales  (query)</td><td>-</td><td>200: lista de recursos</td></tr>
    <tr><td>Drivers</td><td>GET</td><td><code>/api/v1/drivers/{id}</code></td><td>Get a driver by id</td><td>id (path)</td><td>-</td><td>200: recurso; 404 si no existe</td></tr>
    <tr><td>TransportVehicles</td><td>GET</td><td><code>/api/v1/vehicles</code></td><td>List transport vehicles</td><td>filtros opcionales  (query)</td><td>-</td><td>200: lista de recursos</td></tr>
    <tr><td>TransportVehicles</td><td>GET</td><td><code>/api/v1/vehicles/{id}</code></td><td>Get a transport vehicle by id</td><td>id (path)</td><td>-</td><td>200: recurso; 404 si no existe</td></tr>
    <tr><td>DispatchOrders</td><td>GET</td><td><code>/api/v1/dispatch-orders</code></td><td>List dispatch orders</td><td>filtros opcionales  (query)</td><td>-</td><td>200: lista de recursos</td></tr>
    <tr><td>DispatchOrders</td><td>GET</td><td><code>/api/v1/dispatch-orders/{id}</code></td><td>Get a dispatch order by id</td><td>id (path)</td><td>-</td><td>200: recurso; 404 si no existe</td></tr>
    <tr><td>DispatchOrders</td><td>POST</td><td><code>/api/v1/dispatch-orders</code></td><td>Schedule a dispatch</td><td>-</td><td><code>ScheduleDispatchOrderResource</code>: destinationId, scheduledDate, priority, items</td><td>201: recurso creado</td></tr>
    <tr><td>DispatchOrders</td><td>PATCH</td><td><code>/api/v1/dispatch-orders/{id}/priorities</code></td><td>Change the priority of a pending dispatch</td><td>id (path)</td><td><code>ChangeDispatchPriorityResource</code>: priority</td><td>200: recurso actualizado</td></tr>
    <tr><td>DispatchOrders</td><td>POST</td><td><code>/api/v1/dispatch-orders/{id}/vehicle-assignments</code></td><td>Assign a vehicle</td><td>id (path)</td><td><code>AssignVehicleResource</code>: vehicleId</td><td>200: recurso actualizado</td></tr>
    <tr><td>DispatchOrders</td><td>POST</td><td><code>/api/v1/dispatch-orders/{id}/cargo-validations</code></td><td>Validate the scanned pallets</td><td>id (path)</td><td><code>ValidateCargoResource</code>: scannedPallets</td><td>200: recurso actualizado</td></tr>
    <tr><td>DispatchOrders</td><td>POST</td><td><code>/api/v1/dispatch-orders/{id}/departures</code></td><td>Register the departure</td><td>id (path)</td><td>-</td><td>200: recurso actualizado</td></tr>
    <tr><td>DispatchOrders</td><td>POST</td><td><code>/api/v1/dispatch-orders/{id}/cancellations</code></td><td>Cancel a pending dispatch</td><td>id (path)</td><td>-</td><td>200: recurso actualizado</td></tr>
    <tr><td>CargoAssignments</td><td>GET</td><td><code>/api/v1/cargo-assignments</code></td><td>List cargo assignments</td><td>filtros opcionales  (query)</td><td>-</td><td>200: lista de recursos</td></tr>
    <tr><td>CargoAssignments</td><td>GET</td><td><code>/api/v1/cargo-assignments/{id}</code></td><td>Get a cargo assignment by id</td><td>id (path)</td><td>-</td><td>200: recurso; 404 si no existe</td></tr>
    <tr><td>TraceabilityLogs</td><td>GET</td><td><code>/api/v1/logs</code></td><td>List traceability logs</td><td>filtros opcionales  (query)</td><td>-</td><td>200: lista de recursos</td></tr>
    <tr><td>TraceabilityLogs</td><td>GET</td><td><code>/api/v1/logs/{id}</code></td><td>Get a traceability log by id</td><td>id (path)</td><td>-</td><td>200: recurso; 404 si no existe</td></tr>
    <tr><td>TraceabilityLogs</td><td>POST</td><td><code>/api/v1/logs/{id}/deliveries</code></td><td>Confirm the delivery</td><td>id (path)</td><td><code>ConfirmDeliveryResource</code>: receivedBy</td><td>200: recurso actualizado</td></tr>
    <tr><td>TraceabilityLogs</td><td>POST</td><td><code>/api/v1/logs/{id}/rejections</code></td><td>Register a rejected delivery</td><td>id (path)</td><td><code>RejectDeliveryResource</code>: reason</td><td>200: recurso actualizado</td></tr>
    <tr><td>RouteCheckpoints</td><td>GET</td><td><code>/api/v1/route-checkpoints</code></td><td>List route checkpoints</td><td>filtros opcionales  (query)</td><td>-</td><td>200: lista de recursos</td></tr>
    <tr><td>RouteCheckpoints</td><td>GET</td><td><code>/api/v1/route-checkpoints/{id}</code></td><td>Get a route checkpoint by id</td><td>id (path)</td><td>-</td><td>200: recurso; 404 si no existe</td></tr>
    <tr><td>DeliveryRecords</td><td>GET</td><td><code>/api/v1/delivery-records</code></td><td>List delivery records</td><td>filtros opcionales  (query)</td><td>-</td><td>200: lista de recursos</td></tr>
    <tr><td>DeliveryRecords</td><td>GET</td><td><code>/api/v1/delivery-records/{id}</code></td><td>Get a delivery record by id</td><td>id (path)</td><td>-</td><td>200: recurso; 404 si no existe</td></tr>
    <tr><td>DeviceModels</td><td>GET</td><td><code>/api/v1/models</code></td><td>List device models</td><td>filtros opcionales  (query)</td><td>-</td><td>200: lista de recursos</td></tr>
    <tr><td>DeviceModels</td><td>GET</td><td><code>/api/v1/models/{id}</code></td><td>Get a device model by id</td><td>id (path)</td><td>-</td><td>200: recurso; 404 si no existe</td></tr>
    <tr><td>TelemetryDevices</td><td>GET</td><td><code>/api/v1/devices</code></td><td>List telemetry devices</td><td>filtros opcionales  (query)</td><td>-</td><td>200: lista de recursos</td></tr>
    <tr><td>TelemetryDevices</td><td>GET</td><td><code>/api/v1/devices/{id}</code></td><td>Get a telemetry device by id</td><td>id (path)</td><td>-</td><td>200: recurso; 404 si no existe</td></tr>
    <tr><td>TelemetryDevices</td><td>POST</td><td><code>/api/v1/devices</code></td><td>Provision a device in a vehicle</td><td>-</td><td><code>ProvisionDeviceResource</code>: vehicleId, modelId, deviceCode</td><td>201: recurso creado</td></tr>
    <tr><td>LocationStreams</td><td>GET</td><td><code>/api/v1/location-streams</code></td><td>List location streams</td><td>filtros opcionales  (query)</td><td>-</td><td>200: lista de recursos</td></tr>
    <tr><td>LocationStreams</td><td>GET</td><td><code>/api/v1/location-streams/{id}</code></td><td>Get a location stream by id</td><td>id (path)</td><td>-</td><td>200: recurso; 404 si no existe</td></tr>
    <tr><td>LocationStreams</td><td>POST</td><td><code>/api/v1/location-streams</code></td><td>Ingest a device reading</td><td>-</td><td><code>RecordReadingResource</code>: deviceId, latitude, longitude, speed, temperature, timestamp</td><td>201: recurso creado</td></tr>
    <tr><td>DisconnectionPeriods</td><td>GET</td><td><code>/api/v1/disconnection-periods</code></td><td>List disconnection periods</td><td>filtros opcionales  (query)</td><td>-</td><td>200: lista de recursos</td></tr>
    <tr><td>DisconnectionPeriods</td><td>GET</td><td><code>/api/v1/disconnection-periods/{id}</code></td><td>Get a disconnection period by id</td><td>id (path)</td><td>-</td><td>200: recurso; 404 si no existe</td></tr>
    <tr><td>AlertRules</td><td>GET</td><td><code>/api/v1/rules</code></td><td>List alert rules</td><td>filtros opcionales  (query)</td><td>-</td><td>200: lista de recursos</td></tr>
    <tr><td>AlertRules</td><td>GET</td><td><code>/api/v1/rules/{id}</code></td><td>Get an alert rule by id</td><td>id (path)</td><td>-</td><td>200: recurso; 404 si no existe</td></tr>
    <tr><td>AlertRules</td><td>POST</td><td><code>/api/v1/rules</code></td><td>Create an alert rule</td><td>-</td><td><code>CreateAlertRuleResource</code>: conditionType, threshold, severity, description</td><td>201: recurso creado</td></tr>
    <tr><td>AlertRules</td><td>PATCH</td><td><code>/api/v1/rules/{id}/states</code></td><td>Enable or disable a rule</td><td>id (path)</td><td><code>UpdateAlertRuleStatusResource</code>: active</td><td>200: recurso actualizado</td></tr>
    <tr><td>Incidents</td><td>GET</td><td><code>/api/v1/incidents</code></td><td>List incident records</td><td>filtros opcionales  (query)</td><td>-</td><td>200: lista de recursos</td></tr>
    <tr><td>Incidents</td><td>GET</td><td><code>/api/v1/incidents/{id}</code></td><td>Get an incident record by id</td><td>id (path)</td><td>-</td><td>200: recurso; 404 si no existe</td></tr>
    <tr><td>Incidents</td><td>POST</td><td><code>/api/v1/incidents/detections</code></td><td>Run the anomaly detection now</td><td>-</td><td>-</td><td>201: recurso creado</td></tr>
    <tr><td>Incidents</td><td>POST</td><td><code>/api/v1/incidents/{id}/acknowledgments</code></td><td>Acknowledge an open incident</td><td>id (path)</td><td>-</td><td>200: recurso actualizado</td></tr>
    <tr><td>Incidents</td><td>POST</td><td><code>/api/v1/incidents/{id}/corrective-actions</code></td><td>Register a corrective action</td><td>id (path)</td><td><code>RegisterCorrectiveActionResource</code>: description</td><td>200: recurso actualizado</td></tr>
    <tr><td>Incidents</td><td>POST</td><td><code>/api/v1/incidents/{id}/resolutions</code></td><td>Resolve an incident</td><td>id (path)</td><td>-</td><td>200: recurso actualizado</td></tr>
    <tr><td>CorrectiveActions</td><td>GET</td><td><code>/api/v1/corrective-actions</code></td><td>List corrective actions</td><td>filtros opcionales  (query)</td><td>-</td><td>200: lista de recursos</td></tr>
    <tr><td>CorrectiveActions</td><td>GET</td><td><code>/api/v1/corrective-actions/{id}</code></td><td>Get a corrective action by id</td><td>id (path)</td><td>-</td><td>200: recurso; 404 si no existe</td></tr>
    <tr><td>Notifications</td><td>GET</td><td><code>/api/v1/notifications</code></td><td>List notifications</td><td>filtros opcionales  (query)</td><td>-</td><td>200: lista de recursos</td></tr>
    <tr><td>Notifications</td><td>GET</td><td><code>/api/v1/notifications/{id}</code></td><td>Get a notification by id</td><td>id (path)</td><td>-</td><td>200: recurso; 404 si no existe</td></tr>
    <tr><td>Notifications</td><td>PATCH</td><td><code>/api/v1/notifications/{id}/read-receipts</code></td><td>Mark a notification as read</td><td>id (path)</td><td>-</td><td>200: recurso actualizado</td></tr>
    <tr><td>Indicators</td><td>GET</td><td><code>/api/v1/analytics/indicators</code></td><td>Compute the indicators of a period</td><td>periodStart (query), periodEnd (query)</td><td>-</td><td>200: lista de recursos</td></tr>
    <tr><td>LogisticsReports</td><td>GET</td><td><code>/api/v1/logistics-reports</code></td><td>List logistics reports</td><td>filtros opcionales  (query)</td><td>-</td><td>200: lista de recursos</td></tr>
    <tr><td>LogisticsReports</td><td>GET</td><td><code>/api/v1/logistics-reports/{id}</code></td><td>Get a logistics report by id</td><td>id (path)</td><td>-</td><td>200: recurso; 404 si no existe</td></tr>
    <tr><td>LogisticsReports</td><td>POST</td><td><code>/api/v1/logistics-reports</code></td><td>Generate and save a logistics report</td><td>-</td><td><code>GenerateLogisticsReportResource</code>: periodStart, periodEnd</td><td>201: recurso creado</td></tr>
    <tr><td>SubscriptionPlans</td><td>GET</td><td><code>/api/v1/subscription-plans</code></td><td>List subscription plans</td><td>filtros opcionales  (query)</td><td>-</td><td>200: lista de recursos</td></tr>
    <tr><td>SubscriptionPlans</td><td>GET</td><td><code>/api/v1/subscription-plans/{id}</code></td><td>Get a subscription plan by id</td><td>id (path)</td><td>-</td><td>200: recurso; 404 si no existe</td></tr>
    <tr><td>Subscriptions</td><td>GET</td><td><code>/api/v1/subscriptions</code></td><td>List subscriptions</td><td>filtros opcionales  (query)</td><td>-</td><td>200: lista de recursos</td></tr>
    <tr><td>Subscriptions</td><td>GET</td><td><code>/api/v1/subscriptions/{id}</code></td><td>Get a subscription by id</td><td>id (path)</td><td>-</td><td>200: recurso; 404 si no existe</td></tr>
    <tr><td>Subscriptions</td><td>POST</td><td><code>/api/v1/subscriptions</code></td><td>Buy a plan</td><td>-</td><td><code>SubscribeResource</code>: companyName, planCode, billingCycle, cardHolder, cardNumber</td><td>201: recurso creado</td></tr>
    <tr><td>Subscriptions</td><td>POST</td><td><code>/api/v1/subscriptions/{id}/cancellations</code></td><td>Cancel a subscription</td><td>id (path)</td><td>-</td><td>200: recurso actualizado</td></tr>
    <tr><td>Payments</td><td>GET</td><td><code>/api/v1/payments</code></td><td>List payments</td><td>filtros opcionales  (query)</td><td>-</td><td>200: lista de recursos</td></tr>
    <tr><td>Payments</td><td>GET</td><td><code>/api/v1/payments/{id}</code></td><td>Get a payment by id</td><td>id (path)</td><td>-</td><td>200: recurso; 404 si no existe</td></tr>
  </tbody>
</table>

<p align="justify">
A continuación se presentan capturas de la interacción con la documentación utilizando datos de muestra. El registro y el inicio de sesión se ejecutaron sobre la versión con nombres de recurso en plural, levantada en un entorno local con Docker Compose antes de su despliegue. Primero se registró un usuario con el rol <em>Warehouse Operator</em> mediante <code>authentication/registrations</code>, que respondió <strong>201</strong> con la cuenta deshabilitada (<code>active: false</code>) hasta que un jefe de logística o el administrador le otorgue un permiso; luego se inició sesión como administrador con <code>authentication/tokens</code>, que respondió <strong>200</strong> con sus roles y el token JWT. En la documentación desplegada, con un token autorizado, se creó una regla de alerta de temperatura con <code>POST /api/v1/rules</code> (<strong>201</strong>) y se consultó la lista de reglas con <code>GET /api/v1/rules</code> (<strong>200</strong>).
</p>

<div align="center">
  <img src="../assets/Chapter5/sprint3/swagger-home.png" alt="Swagger UI BevTrace" width="90%">
  <p><em>Figura: Documentación OpenAPI de los Web Services de BevTrace desplegada en Railway</em></p>
</div>

<p><strong>Ejemplo de request para registrations:</strong></p>

```json
{
  "roleId": 3,
  "name": "Operador Prueba",
  "email": "operador2@bevtrace.com",
  "phone": "987654321",
  "password": "********"
}
```

<div align="center">
  <img src="../assets/Chapter5/sprint3/swagger-registrations.png" alt="Registrations response" width="90%">
  <p><em>Figura: Respuesta 201 del endpoint POST /api/v1/authentication/registrations</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint3/swagger-tokens.png" alt="Tokens response" width="90%">
  <p><em>Figura: Respuesta 200 del endpoint POST /api/v1/authentication/tokens</em></p>
</div>

<p><strong>Ejemplo de request para crear una regla de alerta:</strong></p>

```json
{
  "conditionType": "TEMPERATURE_MAX",
  "threshold": 8,
  "severity": "HIGH",
  "description": "Temperatura de carga mayor a 8 C"
}
```

<div align="center">
  <img src="../assets/Chapter5/sprint3/swagger-post-rules.png" alt="Create alert rule" width="90%">
  <p><em>Figura: Respuesta 201 del endpoint POST /api/v1/rules</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint3/swagger-get-rules.png" alt="List alert rules" width="90%">
  <p><em>Figura: Respuesta 200 del endpoint GET /api/v1/rules con la regla creada</em></p>
</div>

<p><strong>Commits relacionados con documentación en este sprint:</strong></p>
<table border="1" cellpadding="4" cellspacing="0">
  <thead><tr><th>Commit Id</th><th>Commit Message</th><th>Committed on (Date)</th></tr></thead>
  <tbody>
    <tr><td>5c67554</td><td>docs(api): update endpoint paths and incident class diagram</td><td>14/11/2026</td></tr>
    <tr><td>2543fdc</td><td>docs(telemetry): add database diagram</td><td>09/11/2026</td></tr>
    <tr><td>4d706a0</td><td>docs(traceability): add database diagram</td><td>09/11/2026</td></tr>
    <tr><td>90043c3</td><td>docs(telemetry): add backend class diagram</td><td>09/11/2026</td></tr>
    <tr><td>d3a8160</td><td>docs(traceability): add backend class diagram</td><td>09/11/2026</td></tr>
    <tr><td>7451962</td><td>docs: add architecture, api and context map documentation</td><td>08/11/2026</td></tr>
    <tr><td>0eb1c28</td><td>docs(analytics): add backend and database diagrams</td><td>08/11/2026</td></tr>
    <tr><td>5680a85</td><td>docs(dispatch): add backend and database diagrams</td><td>08/11/2026</td></tr>
    <tr><td>440da7d</td><td>docs(iam): add backend and database diagrams</td><td>08/11/2026</td></tr>
    <tr><td>c70a42f</td><td>docs(incident): add backend and database diagrams</td><td>06/11/2026</td></tr>
    <tr><td>c585d70</td><td>docs(subscription): add backend and database diagrams</td><td>04/11/2026</td></tr>
    <tr><td>47eabfd</td><td>docs(inventory): add backend and database diagrams</td><td>04/11/2026</td></tr>
    <tr><td>57a02e9</td><td>docs(shared): add backend diagram</td><td>04/11/2026</td></tr>
    <tr><td>e0b3f8c</td><td>docs: add project readme</td><td>04/11/2026</td></tr>
  </tbody>
</table>

#### 5.2.3.7. Software Deployment Evidence for Sprint Review

<p align="justify">
Durante el Sprint 3 se desplegaron por primera vez los <strong>Web Services</strong> de BevTrace en <strong>Railway</strong>, junto con una base de datos <strong>MySQL</strong> administrada en el mismo proyecto. Además, se actualizó la Frontend Web Application desplegada en Vercel para que consuma los Web Services en lugar de la Mock API.
</p>

<p><strong>Despliegue de los Web Services en Railway:</strong></p>

<ol>
  <li>Se creó un nuevo proyecto en Railway con una cuenta del equipo y se conectó el repositorio <code>Codecraft-16692/BevTrace-BackEnd</code>, rama <code>main</code>, con despliegue automático en cada push.</li>
  <li>Railway construyó la imagen a partir del <code>Dockerfile</code> multi-etapa del repositorio (Maven con JDK 21 para el build y JRE 21 para la ejecución).</li>
  <li>Se agregó un servicio de base de datos <strong>MySQL</strong> al proyecto, con un volumen persistente.</li>
  <li>Se configuraron las variables de entorno del servicio: <code>SPRING_PROFILES_ACTIVE=prod</code>, los datos de conexión <code>DATABASE_URL</code>, <code>DATABASE_PORT</code>, <code>DATABASE_NAME</code>, <code>DATABASE_USER</code> y <code>DATABASE_PASSWORD</code>, referenciados desde el servicio MySQL; <code>JWT_SECRET</code>; <code>SWAGGER_ENABLED</code>; <code>CORS_ORIGINS</code> con el dominio de la aplicación en Vercel; y <code>SERVER_FORWARD_HEADERS_STRATEGY</code> para que la documentación OpenAPI reconozca el protocolo HTTPS del proxy.</li>
  <li>Se generó un dominio público asociado al puerto 8080.</li>
  <li>Se cargaron los roles iniciales (<code>ROLE_ADMIN</code>, <code>ROLE_LOGISTICS_MANAGER</code> y <code>ROLE_WAREHOUSE_OPERATOR</code>) en la tabla <code>roles</code>, necesarios para el registro de usuarios.</li>
  <li>Al probar el registro se detectó que los comandos POST fallaban porque <code>created_at</code> quedaba nulo; se corrigió habilitando <code>@EnableJpaAuditing</code> en la aplicación y Railway redesplegó automáticamente la nueva versión.</li>
  <li>Se verificó el despliegue con el endpoint de salud <code>/actuator/health</code> (estado <code>UP</code>) y ejecutando endpoints desde Swagger UI.</li>
</ol>

<p><strong>URL de los Web Services:</strong> <a href="https://bevtrace-backend-production-fcb0f88f.up.railway.app/api/v1" target="_blank">https://bevtrace-backend-production-fcb0f88f.up.railway.app/api/v1</a></p>

<div align="center">
  <img src="../assets/Chapter5/sprint3/railway-repo-connected.png" alt="Railway project" width="90%">
  <p><em>Figura: Creación del servicio BevTrace-BackEnd en Railway desde el repositorio de GitHub</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint3/railway-variables.png" alt="Railway variables" width="90%">
  <p><em>Figura: Variables de entorno configuradas en el servicio, con sus valores ocultos</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint3/railway-networking.png" alt="Railway networking" width="90%">
  <p><em>Figura: Dominio público del servicio y servicios MySQL y BevTrace-BackEnd en línea</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint3/railway-mysql-roles.png" alt="Railway MySQL roles" width="90%">
  <p><em>Figura: Carga de los roles iniciales en la base de datos MySQL</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint3/railway-deployments.png" alt="Railway deployments" width="90%">
  <p><em>Figura: Historial de despliegues de los Web Services en Railway</em></p>
</div>

<p><strong>Actualización de la Frontend Web Application en Vercel:</strong></p>

<ol>
  <li>Se migró la aplicación Angular para consumir los Web Services con autenticación JWT y se eliminó la Mock API (rama <code>feat/backend-integration</code>).</li>
  <li>Se actualizó la URL de producción de la API en <code>src/environments/environment.ts</code> hacia el despliegue de Railway.</li>
  <li>Vercel redesplegó automáticamente la aplicación desde la rama <code>main</code>.</li>
</ol>

<p><strong>URL de producción del Frontend:</strong> <a href="https://bev-trace-front-end.vercel.app" target="_blank">https://bev-trace-front-end.vercel.app</a></p>

<div align="center">
  <img src="../assets/Chapter5/sprint3/vercel-frontend-deployments.png" alt="Frontend Vercel deployments" width="90%">
  <p><em>Figura: Historial de despliegues de la Frontend Web Application en Vercel desde el repositorio</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint3/frontend-live.png" alt="Frontend Web Application in production" width="90%">
  <p><em>Figura: Frontend Web Application en producción consumiendo los Web Services desplegados</em></p>
</div>

<p><strong>Actualización de la Landing Page en Vercel:</strong></p>

<ol>
  <li>Se actualizaron los estilos de la Landing Page para alinearlos con la paleta de la Frontend Web Application y se agregaron los espacios para los videos del producto y del equipo.</li>
  <li>Se incorporó la página de política de privacidad en español e inglés.</li>
  <li>Vercel redesplegó automáticamente la Landing Page con cada cambio integrado en la rama <code>main</code>.</li>
</ol>

<p><strong>URL de producción de la Landing Page:</strong> <a href="https://bev-trace-landing-page.vercel.app" target="_blank">https://bev-trace-landing-page.vercel.app</a></p>

<div align="center">
  <img src="../assets/Chapter5/sprint3/vercel-landing-deployments.png" alt="Landing Page Vercel deployments" width="90%">
  <p><em>Figura: Historial de despliegues de la Landing Page en Vercel desde el repositorio</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint3/landing-live.png" alt="Landing Page in production" width="90%">
  <p><em>Figura: Landing Page de BevTrace en producción</em></p>
</div>

#### 5.2.3.8. Team Collaboration Insights during Sprint

<p align="justify">
Durante el Sprint 3, el esfuerzo del equipo CodeCraft se centró en la implementación de los Web Services y su integración con la Frontend Web Application. En el repositorio de Web Services se aplicó GitFlow con una rama por bounded context (<code>feature/shared</code>, <code>feature/iam</code>, <code>feature/inventory</code>, <code>feature/dispatch</code>, <code>feature/traceability</code>, <code>feature/telemetry</code>, <code>feature/incident</code>, <code>feature/analytics</code> y <code>feature/subscription</code>), integradas hacia <code>develop</code> mediante Pull Requests y luego hacia <code>main</code>, además de la rama <code>fix/enable-jpa-auditing</code> para la corrección detectada en producción.
</p>

<p align="justify">
<strong>Mauricio Castillo</strong> (<code>M4uricioCastillo</code>) implementó la base del proyecto Spring Boot y los contextos Shared, IAM, Inventory, Dispatch, Incident, Analytics y Subscription, la documentación técnica del repositorio y la migración de la aplicación Angular hacia los Web Services. <strong>Enrique Ochoa</strong> (<code>EnriqueO-18</code>) implementó los contextos Traceability y Telemetry con sus diagramas, desplegó los Web Services y la base de datos en Railway, corrigió la auditoría JPA requerida por los comandos POST y actualizó la URL de producción de la aplicación.
</p>

<div align="center">
  <img src="../assets/Chapter5/sprint3/github-insights-backend.png" alt="Insights BackEnd" width="90%">
  <p><em>Figura: Contribuciones del equipo en el repositorio de Web Services según GitHub Insights</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint3/github-insights-frontend.png" alt="Insights FrontEnd" width="90%">
  <p><em>Figura: Contribuciones del equipo en el repositorio Frontend según GitHub Insights</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint3/github-insights-landing.png" alt="Insights Landing Page" width="90%">
  <p><em>Figura: Contribuciones del equipo en el repositorio de la Landing Page según GitHub Insights</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint3/github-insights-report.png" alt="Insights Report" width="90%">
  <p><em>Figura: Contribuciones del equipo en el repositorio del informe según GitHub Insights</em></p>
</div>

### 5.2.4. Sprint 4

<p align="justify">
Durante el Sprint 4, el equipo CodeCraft, ya conformado por cinco integrantes, se enfocó en consolidar BevTrace a partir de las observaciones del profesor sobre el AV2 y de la revisión de avance del 27/11/2026. Se actualizaron las tecnologías a <strong>Angular 22</strong>, <strong>Java 27</strong> y <strong>Spring Boot 4.1.2</strong>, se renombraron las rutas de los Web Services con sustantivos semánticos y se completó su documentación en <strong>Swagger</strong>, se agregaron facades ACL entre bounded contexts y el registro de usuarios pasó a <code>POST /api/v1/users</code>.
</p>

<p align="justify">
En la Frontend Web Application se incorporó el ordenamiento del catálogo de inventario por columna, el mismo footer de la Landing Page con los enlaces a los términos de servicio y la política de privacidad, y los cinco integrantes en la sección de equipo. En la Landing Page se agregó un llamado a la acción al final de la página, el botón principal pasó a "Get started", se incorporó a los Administradores de la plataforma como tercer perfil y se actualizó la sección de equipo.
</p>

<p><strong>Repositorio Web Services:</strong> <a href="https://github.com/Codecraft-16692/BevTrace-BackEnd" target="_blank">https://github.com/Codecraft-16692/BevTrace-BackEnd</a></p>
<p><strong>Repositorio Frontend:</strong> <a href="https://github.com/Codecraft-16692/BevTrace-FrontEnd" target="_blank">https://github.com/Codecraft-16692/BevTrace-FrontEnd</a></p>
<p><strong>Repositorio Landing Page:</strong> <a href="https://github.com/Codecraft-16692/BevTrace-LandingPage" target="_blank">https://github.com/Codecraft-16692/BevTrace-LandingPage</a></p>
<p><strong>Web Services desplegados en Railway:</strong> <a href="https://bevtrace-backend-production-fcb0f88f.up.railway.app/api/v1" target="_blank">https://bevtrace-backend-production-fcb0f88f.up.railway.app/api/v1</a></p>
<p><strong>Documentación OpenAPI en Swagger UI:</strong> <a href="https://bevtrace-backend-production-fcb0f88f.up.railway.app/swagger-ui/index.html" target="_blank">https://bevtrace-backend-production-fcb0f88f.up.railway.app/swagger-ui/index.html</a></p>
<p><strong>Frontend Web Application en Vercel:</strong> <a href="https://bev-trace-front-end.vercel.app" target="_blank">https://bev-trace-front-end.vercel.app</a></p>
<p><strong>Landing Page en Vercel:</strong> <a href="https://bev-trace-landing-page.vercel.app" target="_blank">https://bev-trace-landing-page.vercel.app</a></p>

#### 5.2.4.1. Sprint Planning 4

<p align="justify">
La reunión de planificación del Sprint 4 se realizó por WhatsApp el 26/11/2026, luego de recibir la calificación del AV2. En ella se repartió el trabajo entre los cinco integrantes y se definió el Sprint Goal a partir de las observaciones del profesor. A continuación se presenta el resumen de la reunión.
</p>

<table border="1" cellpadding="4" cellspacing="0">
  <thead>
    <tr><th colspan="2" style="text-align:center;">Sprint Planning Sprint 4</th></tr>
  </thead>
  <tbody>
    <tr><td colspan="2" style="text-align:center;"><strong>Sprint Planning Background</strong></td></tr>
    <tr><td>Date</td><td>26/11/2026</td></tr>
    <tr><td>Time</td><td>2:30 p.m.</td></tr>
    <tr><td>Location</td><td>WhatsApp</td></tr>
    <tr><td>Prepared By</td><td>Ochoa Prado, Enrique Augusto</td></tr>
    <tr>
      <td>Attendees (to planning meeting)</td>
      <td>
        Castillo Yataco, Mauricio Sebastian<br>
        Lucas Córdova, Alvar<br>
        Ochoa Prado, Enrique Augusto<br>
        Rojas Huaranga, Diego Rances<br>
        Villanueva Rodríguez, Giuseppe Adrián
      </td>
    </tr>
    <tr><td>Sprint 4 Period</td><td>26/11/2026 - 02/12/2026</td></tr>
    <tr><td colspan="2" style="text-align:center;"><strong>Sprint 3 Review Summary</strong></td></tr>
    <tr>
      <td colspan="2" align="justify">
        Se completó la primera versión de los Web Services de BevTrace, documentados con OpenAPI y desplegados en Railway con una base de datos MySQL, y la Frontend Web Application pasó a consumirlos con autenticación JWT en lugar de la Mock API. En la revisión del AV2, el profesor observó que las User Stories del Sprint Backlog no se habían descompuesto en tareas de 4 a 8 horas como máximo, aunque se evidenciaba el seguimiento de los estados To Do, In Process, To Review y Done en la herramienta ágil, y que el video About-the-Team evidenciaba solo parcialmente el registro de las sesiones de trabajo del equipo.
      </td>
    </tr>
    <tr><td colspan="2" style="text-align:center;"><strong>Sprint 3 Retrospective Summary</strong></td></tr>
    <tr>
      <td colspan="2" align="justify">
        El equipo identificó que el desarrollo del Sprint 3 se concentró en dos integrantes, que algunas rutas de la API todavía no seguían una convención uniforme, que la documentación en Swagger no incluía una guía de uso de la API y que la compilación del backend dependía de la configuración local de cada integrante. Con la incorporación de Alvar Lucas Córdova, Giuseppe Adrián Villanueva Rodríguez y Diego Rances Rojas Huaranga, se acordó repartir el trabajo entre los cinco integrantes, renombrar las rutas con sustantivos en plural, completar la documentación de la API en Swagger, agregar el Maven Wrapper para compilar el backend sin configuración previa y actualizar las versiones del framework, manteniendo GitFlow y los Pull Requests hacia <code>develop</code>, con cada cambio en una rama propia en lugar de trabajar directamente sobre <code>main</code>.
      </td>
    </tr>
    <tr><td colspan="2" style="text-align:center;"><strong>Sprint Goal &amp; User Stories</strong></td></tr>
    <tr>
      <td colspan="2" align="justify">
        <strong>Sprint 4 Goal (Outcome-Impact-Customer-Confirmation):</strong><br><br>
        <em>Our focus is on consolidating BevTrace as a stable platform updated to Angular 22 and Spring Boot 4.1.2, with a stock catalog that can be sorted by any column, clear and documented API routes, and direct access to the terms of service and privacy policy from the application.</em><br><br>
        <em>We believe it delivers to Warehouse Operators and Logistics Managers less time looking for stock information, to new users a clear view of the service terms and of the team behind the product before they sign up, and to the companies that integrate with BevTrace an API that is easier to understand and consume.</em><br><br>
        <em>This will be confirmed when a user can sort the stock catalog by any column, the application footer links to the terms of service and privacy policy, a new user can create an account through <code>POST /api/v1/users</code>, every endpoint can be executed from the deployed Swagger documentation through its semantic route, and the deployed application keeps working after the framework update.</em>
      </td>
    </tr>
    <tr><td>Sprint 4 Velocity</td><td>9 Story Points</td></tr>
    <tr>
      <td>Sum of Story Points</td>
      <td>9 SP (US19: 3 · US31: 3 · US22: 3)</td>
    </tr>
  </tbody>
</table>

#### 5.2.4.2. Aspect Leaders and Collaborators

<p align="justify">
En esta sección se presenta la matriz <strong>Leadership-and-Collaboration (LACX)</strong> del Sprint 4. Los aspectos se derivan del Sprint 4 Goal y de la división del trabajo acordada en la planificación:
</p>

<ul>
  <li><strong>Web Services: rutas semánticas, Swagger y ACL:</strong> renombrado de rutas, guía de uso de la API, respuestas documentadas, facades entre bounded contexts y compilación con Maven Wrapper.</li>
  <li><strong>Web Services: IAM:</strong> registro de usuarios con <code>POST /api/v1/users</code> y respuestas de los permisos y revocaciones.</li>
  <li><strong>Web Application:</strong> ordenamiento del catálogo, footer, sección de equipo y consumo de las rutas semánticas.</li>
  <li><strong>Landing Page:</strong> llamado a la acción final, menú móvil y sección de equipo.</li>
  <li><strong>Framework Update &amp; Deployment:</strong> actualización a Angular 22, Java 27 y Spring Boot 4.1.2, y despliegue en Railway y Vercel.</li>
  <li><strong>Project Report:</strong> secciones del informe, diagramas C4, Sprint Goal y entrevistas.</li>
</ul>

<table border="1" cellpadding="4" cellspacing="0" align="center">
  <thead>
    <tr>
      <th>Team Member (Last Name, First Name)</th>
      <th>GitHub Username</th>
      <th>Web Services: rutas semánticas, Swagger y ACL</th>
      <th>Web Services: IAM</th>
      <th>Web Application</th>
      <th>Landing Page</th>
      <th>Framework Update &amp; Deployment</th>
      <th>Project Report</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>Castillo Yataco, Mauricio Sebastian</td><td>M4uricioCastillo</td><td>-</td><td>-</td><td>C</td><td>-</td><td>L</td><td>C</td></tr>
    <tr><td>Lucas Córdova, Alvar</td><td>AlvarLC</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>C</td></tr>
    <tr><td>Ochoa Prado, Enrique Augusto</td><td>EnriqueO-18</td><td>C</td><td>L</td><td>L</td><td>C</td><td>C</td><td>L</td></tr>
    <tr><td>Rojas Huaranga, Diego Rances</td><td>diego27-16</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>C</td></tr>
    <tr><td>Villanueva Rodríguez, Giuseppe Adrián</td><td>Giuseppe152004</td><td>L</td><td>-</td><td>C</td><td>L</td><td>C</td><td>C</td></tr>
  </tbody>
</table>

<ul>
  <li><strong>L</strong> = Líder del aspecto</li>
  <li><strong>C</strong> = Colaborador en el aspecto</li>
</ul>

#### 5.2.4.3. Sprint Backlog 4

<p align="justify">
El Sprint Backlog 4 reúne las User Stories del Product Backlog definido en el Capítulo III que se atendieron en este sprint, junto con las tareas técnicas que surgieron de las observaciones del profesor. Siguiendo la observación del AV2, cada historia se descompuso en tareas estimadas entre 4 y 8 horas, y el avance se registró en Jira con los estados To Do, In Process, To Review y Done.
</p>

<p><strong>Tablero del Sprint 4 en Jira:</strong> <a href="https://acortar.link/3wP02w" target="_blank">https://acortar.link/3wP02w</a></p>

<div align="center">
  <img src="../assets/Chapter5/sprint4/jira-backlog.png" alt="Sprint 4 backlog in Jira" width="100%">
  <p><em>Figura: Historias y tareas del Sprint 4 en el backlog de Jira</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint4/jira-board.jpg" alt="Sprint 4 board in Jira" width="100%">
  <p><em>Figura: Tablero del Sprint 4 en Jira</em></p>
</div>

<table border="1" cellpadding="4" cellspacing="0">
  <thead>
    <tr><th colspan="8" style="text-align:center;">Sprint # 4</th></tr>
    <tr><th colspan="2">User Story</th><th colspan="6">Work-Item / Task</th></tr>
    <tr><th>Id</th><th>Title</th><th>Id</th><th>Title</th><th>Description</th><th>Estimation (Hours)</th><th>Assigned To</th><th>Status (To-do / In-Process / To-Review / Done)</th></tr>
  </thead>
  <tbody>
    <tr><td rowspan="2">US19</td><td rowspan="2">Conocer la propuesta de valor de BevTrace</td><td>T401</td><td>Agregar el call to action final y el menú móvil adaptable</td><td>Sección final con los botones "Try BevTrace" y "See plans", y menú móvil que cambia el color de sus letras según el fondo.</td><td>4h</td><td>Villanueva, Giuseppe</td><td>Done</td></tr>
    <tr><td>T402</td><td>Agregar a Alvar, Giuseppe y Diego en la sección de equipo</td><td>Fotos, nombres y descripción de los nuevos integrantes en la Landing Page.</td><td>4h</td><td>Villanueva, Giuseppe</td><td>Done</td></tr>
    <tr><td rowspan="1">US31</td><td rowspan="1">Consulta del catálogo de inventario</td><td>T403</td><td>Ordenar la tabla del catálogo por columna</td><td>Encabezados ordenables por lote, producto, zona, stock y vencimiento.</td><td>4h</td><td>Villanueva, Giuseppe</td><td>Done</td></tr>
    <tr><td rowspan="2">US22</td><td rowspan="2">Registro de nueva cuenta de usuario</td><td>T404</td><td>Registrar usuarios con <code>POST /api/v1/users</code> en los Web Services</td><td>El registro pasa del recurso de autenticación al recurso de usuarios.</td><td>4h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
    <tr><td>T405</td><td>Usar <code>POST /users</code> en el formulario de registro</td><td>La Frontend Web Application envía el registro al nuevo endpoint.</td><td>4h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
    <tr><td rowspan="5">-</td><td rowspan="5">Refinamiento de los Web Services</td><td>T406</td><td>Renombrar las rutas a rutas semánticas y documentarlas en Swagger</td><td>Rutas como <code>/traceability-logs</code>, <code>/alert-rules</code> y <code>/device-models</code>, con guía de uso y respuestas de error documentadas.</td><td>8h</td><td>Villanueva, Giuseppe</td><td>Done</td></tr>
    <tr><td>T407</td><td>Usar las rutas semánticas en la Frontend Web Application</td><td>Actualización de los endpoints que consume la aplicación Angular.</td><td>4h</td><td>Villanueva, Giuseppe</td><td>Done</td></tr>
    <tr><td>T408</td><td>Agregar las facades ACL de analytics, incident y subscription</td><td>Facades para que otros bounded contexts consulten estos contextos sin acceder a sus repositorios.</td><td>6h</td><td>Villanueva, Giuseppe</td><td>Done</td></tr>
    <tr><td>T409</td><td>Agregar el Maven Wrapper y configurar Lombok</td><td>Compilación del backend sin configuración previa y prueba de contexto con H2.</td><td>4h</td><td>Villanueva, Giuseppe</td><td>Done</td></tr>
    <tr><td>T415</td><td>Corregir las respuestas de permisos y los textos de Swagger</td><td>Conceder un permiso y revocar el acceso responden 200, y se corrigen las descripciones de Swagger.</td><td>4h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
    <tr><td rowspan="2">-</td><td rowspan="2">Documentación de la API y los repositorios</td><td>T416</td><td>Agregar la guía de uso de la API en Swagger</td><td>Guía separada en párrafos para que el código de una línea no se superponga con la siguiente.</td><td>4h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
    <tr><td>T418</td><td>Completar los README de los repositorios</td><td>Enlaces desplegados, cuentas de prueba, planes de suscripción y equipo.</td><td>4h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
    <tr><td rowspan="3">-</td><td rowspan="3">Actualización del framework y de la base de datos</td><td>T411</td><td>Actualizar el backend a Java 27 y Spring Boot 4.1.2</td><td>Actualización del runtime y de la configuración de compilación.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td>T412</td><td>Actualizar el frontend a Angular 22</td><td>Actualización del framework y de las herramientas del proyecto Angular.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td>T417</td><td>Corregir las foreign keys de la base de datos</td><td>Corrección de las claves foráneas en la base de datos MySQL de producción.</td><td>4h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
    <tr><td rowspan="4">-</td><td rowspan="4">Interfaz de la Web Application y datos de demostración</td><td>T410</td><td>Alinear los íconos de los botones y el botón de posición del dispositivo</td><td>Íconos centrados en los botones de acción y secundarios.</td><td>4h</td><td>Villanueva, Giuseppe</td><td>Done</td></tr>
    <tr><td>T413</td><td>Actualizar los integrantes del equipo en la home de la app</td><td>Fotos y nombres de los cinco integrantes en la home pública.</td><td>4h</td><td>Castillo, Mauricio</td><td>Done</td></tr>
    <tr><td>T414</td><td>Usar el mismo footer de la landing en la home de la app</td><td>Columnas de producto, proyecto, contacto y legal, en inglés y español.</td><td>4h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
    <tr><td>T419</td><td>Cargar datos de demostración para el video</td><td>Regla de alerta, discrepancia de inventario, despacho e incidencia para la navegación del producto.</td><td>4h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
    <tr><td rowspan="2">-</td><td rowspan="2">Ajustes de la Landing Page</td><td>T420</td><td>Ajustar la landing con los 3 perfiles de persona</td><td>Agregar a los Administradores de la plataforma como tercer perfil, junto a los Jefes de Logística y los Operarios de Almacén.</td><td>4h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
    <tr><td>T421</td><td>Cambiar el texto del botón Try BevTrace</td><td>El botón principal pasa a "Get started / Comenzar" y la sección final deja un solo botón "Go to the application / Ir a la aplicación".</td><td>4h</td><td>Ochoa, Enrique</td><td>Done</td></tr>
  </tbody>
</table>

#### 5.2.4.4. Development Evidence for Sprint Review

<p align="justify">
En el Sprint 4 se trabajó en los tres repositorios de software siguiendo GitFlow: cada cambio se desarrolló en una rama <code>feature/*</code>, <code>fix/*</code> o <code>docs/*</code>, se integró a <code>develop</code> mediante Pull Requests y luego se publicó en <code>main</code> con un Pull Request de release. La siguiente tabla presenta los commits del sprint, del 26/11/2026 al 02/12/2026.
</p>

<p><strong>Repositorios:</strong> <a href="https://github.com/Codecraft-16692/BevTrace-BackEnd" target="_blank">Codecraft-16692/BevTrace-BackEnd</a> (180 commits), <a href="https://github.com/Codecraft-16692/BevTrace-FrontEnd" target="_blank">Codecraft-16692/BevTrace-FrontEnd</a> (240 commits) y <a href="https://github.com/Codecraft-16692/BevTrace-LandingPage" target="_blank">Codecraft-16692/BevTrace-LandingPage</a> (44 commits)</p>

<table border="1" cellpadding="4" cellspacing="0">
  <thead><tr><th>Repository</th><th>Branch</th><th>Commit Id</th><th>Commit Message</th><th>Commit Message Body</th><th>Committed on (Date)</th></tr></thead>
  <tbody>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>docs/readme-badges</td><td>0e765fa</td><td>docs(readme): add technology badges</td><td>-</td><td>02/12/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>fix/swagger-usage-guide</td><td>16b0cd0</td><td>docs(api): space out the usage guide shown in Swagger</td><td>Each item of the guide is a separate paragraph so the inline code of one line no longer overlaps the next one, and the POST and PATCH conventions are split into two items.</td><td>01/12/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/user-registration</td><td>d528e08</td><td>docs: update the route references to the semantic routes</td><td>The frontend guide and the architecture notes still used the previous routes and listed the newsletter and contact endpoints, which no longer exist.</td><td>01/12/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/user-registration</td><td>f7810fd</td><td>fix(api): return 200 on permission changes and correct the Swagger texts</td><td>Granting a permission and revoking access update an existing user, so they answer 200 instead of 201 (Swagger no longer lists a 409 for them). Also fixes the sign-in response description, the article of four summaries and the convention about PATCH actions in the usage guide.</td><td>01/12/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/user-registration</td><td>67c7ffa</td><td>docs(iam): describe the permission and revocation responses</td><td>-</td><td>01/12/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/user-registration</td><td>cef7ac5</td><td>refactor(iam): register users with POST /users</td><td>The sign-up creates a user, so it moves from POST /authentication/registrations to POST /users. The authentication resource keeps only the token endpoint.</td><td>01/12/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/swagger-refinement</td><td>652ec74</td><td>refactor(api): use semantic routes and document the API in Swagger</td><td>Routes renamed to the resource they expose: - /logs -&gt; /traceability-logs - /models -&gt; /device-models - /rules -&gt; /alert-rules - /zones -&gt; /warehouse-zones - /destinations -&gt; /delivery-destinations - /discrepancies -&gt; /inventory-discrepancies - /reconciliations -&gt; /inventory-reconciliations - /analytics/indicators -&gt; /indicators Swagger: - Usage guide (authentication, conventions, roles and errors) and ErrorResource schema. - Tags grouped by bounded context. - Typed success responses on every endpoint and standard error responses (400, 401, 403, 404, 409, 422) added by an OperationCustomizer. - Documented list parameters (_sort, _order, _limit) and path ids. - Descriptions and examples for every request body field. Interface layer: - The indicators endpoint returns an IndicatorsResource instead of the domain value object.</td><td>01/12/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>feature/swagger-refinement</td><td>f39c7f3</td><td>feat(acl): add context facades for analytics, incident and subscription</td><td>-</td><td>01/12/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>fix/maven-build</td><td>8e64cdd</td><td>test: use the H2 driver in the context test</td><td>-</td><td>29/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>fix/maven-build</td><td>d7ea53f</td><td>build: add Maven Wrapper</td><td>-</td><td>29/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>fix/maven-build</td><td>fc5fbd1</td><td>fix(build): configure Lombok annotation processing and use an existing Maven image</td><td>-</td><td>29/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-BackEnd</td><td>develop</td><td>5f720b6</td><td>build: update runtime and build configuration</td><td>-</td><td>26/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>docs/readme-badges</td><td>f98b05c</td><td>docs(readme): add technology badges</td><td>-</td><td>02/12/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feature/web-app-footer</td><td>d830b30</td><td>feat(home): use the same footer as the landing page</td><td>The footer now has the product, project, contact and legal columns of the landing page, with the same texts in English and Spanish and links to its sections, terms of service and privacy policy.</td><td>01/12/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>docs/readme-overview</td><td>0108641</td><td>docs(readme): add the deployed links, related repositories and team</td><td>Also lists the technologies, the deployment and the branching model, and drops the generic Angular CLI sections.</td><td>01/12/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>docs/readme-accounts</td><td>86babf3</td><td>docs(readme): list the working accounts of the deployed application</td><td>The previous accounts depended on a seed option the backend does not have. The subscription context no longer has newsletter or contact.</td><td>01/12/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feature/user-registration</td><td>bfa758f</td><td>refactor(iam): sign up with POST /users</td><td>-</td><td>01/12/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feature/semantic-routes</td><td>edddb64</td><td>refactor(api): use the semantic backend routes</td><td>-</td><td>01/12/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>develop</td><td>250bb12</td><td>style(home): center team grid for five members</td><td>-</td><td>01/12/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>develop</td><td>015c9bd</td><td>feat(home): update team member photos</td><td>Replace photos with the ones from the landing page and add the new members. Remove the photo of Danitza.</td><td>01/12/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>develop</td><td>2fc02c6</td><td>feat(home): update CodeCraft team members in landing page</td><td>Remove Danitza Heredia Hoyos and add Alvar Lucas Córdova, Giuseppe Adrián Villanueva Rodríguez and Diego Rances Rojas Huaranga, using the full names shown in the BevTrace landing page. Update es/en translations.</td><td>01/12/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feature/inventory-sort-device-button</td><td>7efc4e7</td><td>fix(styles): align icons inside action and secondary buttons</td><td>-</td><td>29/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>feature/inventory-sort-device-button</td><td>ec94fa3</td><td>feat(inventory): sort the catalog table by column</td><td>-</td><td>29/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>develop</td><td>27c2f23</td><td>build: modernize frontend framework and tooling</td><td>-</td><td>26/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-FrontEnd</td><td>develop</td><td>1c55be1</td><td>build: update framework core and tooling</td><td>-</td><td>26/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-LandingPage</td><td>docs/readme-landing</td><td>faf102d</td><td>docs(readme): add the legal pages, local run and repository structure</td><td>-</td><td>02/12/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-LandingPage</td><td>docs/readme-landing</td><td>55af642</td><td>docs(readme): list the interactions and icons the page really uses</td><td>-</td><td>02/12/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-LandingPage</td><td>docs/readme-landing</td><td>5102f5e</td><td>docs(readme): add the platform administrators to the target roles</td><td>-</td><td>02/12/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-LandingPage</td><td>docs/readme-badges</td><td>b9c7c6b</td><td>docs(readme): add technology badges</td><td>-</td><td>02/12/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-LandingPage</td><td>feature/admin-profile</td><td>cbf759b</td><td>feat(segments): add the platform administrator as a third profile</td><td>-</td><td>02/12/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-LandingPage</td><td>feature/cta-wording</td><td>2a5bce6</td><td>feat(landing): leave a single go to the application button in the final call to action</td><td>-</td><td>02/12/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-LandingPage</td><td>feature/cta-wording</td><td>ceb99b3</td><td>feat(landing): rename the main call to action to get started</td><td>-</td><td>02/12/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-LandingPage</td><td>docs/readme-plans</td><td>54944c7</td><td>docs(readme): fill in the subscription plans, team codes and live links</td><td>The plans table kept template placeholders; it now shows the three plans of the page. Also adds the codes of Alvar and Diego and the links of the deployed site.</td><td>01/12/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-LandingPage</td><td>feature/team-members</td><td>ca0b813</td><td>feat(team): add Alvar, Giuseppe and Diego to the team section</td><td>-</td><td>29/11/2026</td></tr>
    <tr><td>Codecraft-16692/BevTrace-LandingPage</td><td>feature/final-cta-mobile-menu</td><td>5e280ef</td><td>feat(landing): add final CTA and adaptive transparent mobile menu</td><td>- Final section (#cierre): add &quot;Probar BevTrace&quot; and &quot;Ver planes&quot; buttons reusing the hero CTA styles, reveal and magnetic effects (ES/EN). - Mobile menu: move the drawer out of the header. The header&#x27;s backdrop-filter (when scrolled) clipped the fixed drawer to the header height, so the links spilled over the page. - Mobile menu is now transparent; each link, the close button and the language switch turn dark over light backgrounds and white over dark ones, updating on open and while scrolling. - Menu &quot;Probar BevTrace&quot; button sits under the links, hidden at the top of the page (the hero already shows it) and shown after scrolling.</td><td>27/11/2026</td></tr>
  </tbody>
</table>

#### 5.2.4.5. Execution Evidence for Sprint Review

<p align="justify">
Al cierre del Sprint 4, BevTrace cuenta con la Landing Page, la Frontend Web Application y los Web Services desplegados y conectados, con las mejoras solicitadas en la revisión de avance. Las siguientes capturas muestran las principales vistas implementadas o modificadas en este sprint.
</p>

<div align="center">
  <img src="../assets/Chapter5/sprint4/landing-final-cta.png" alt="Landing final call to action" width="90%">
  <p><em>Figura: Llamado a la acción al final de la Landing Page con un solo botón Go to the application</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint4/landing-admin-profile.png" alt="Landing administrator profile" width="90%">
  <p><em>Figura: Administradores de la plataforma como tercer perfil en la sección Who it's for de la Landing Page</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint4/landing-team.png" alt="Landing team section" width="90%">
  <p><em>Figura: Sección de equipo de la Landing Page con los cinco integrantes</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint4/webapp-home-team.png" alt="Web application team section" width="90%">
  <p><em>Figura: Sección de equipo en la home pública de la Frontend Web Application</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint4/webapp-footer.png" alt="Web application footer" width="90%">
  <p><em>Figura: Footer de la Frontend Web Application, igual al de la Landing Page, con los enlaces a los términos de servicio y la política de privacidad</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint4/webapp-sign-up.png" alt="Sign up form" width="70%">
  <p><em>Figura: Formulario de registro que envía la cuenta nueva a POST /api/v1/users</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint4/webapp-access-permissions.png" alt="Access and permissions" width="90%">
  <p><em>Figura: Vista de accesos del administrador, con cuentas activas y cuentas pendientes de permiso</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint4/webapp-inventory-sorted.png" alt="Inventory catalog sorted by stock" width="90%">
  <p><em>Figura: Catálogo de inventario ordenado por stock de menor a mayor</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint4/webapp-devices.png" alt="Device connectivity" width="90%">
  <p><em>Figura: Conectividad de dispositivos IoT con los íconos alineados en los botones de acción</em></p>
</div>

<p align="justify">
El video de navegación del Sprint 4, con una duración de 3:31 minutos, presenta el recorrido previsto para las mejoras de BevTrace: actualización de la Landing Page (US19), registro de usuarios y administración de permisos (US22), consulta y ordenamiento del catálogo de inventario (US31), enlaces a las páginas legales y documentación de los Web Services en Swagger.
</p>

<div align="center">
  <a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u202324461_upc_edu_pe/IQAwMqJkrUSvS6uXH1tltK0tAYq58Cl742JWm86reT5QJj0?e=8hmBR8&amp;nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D"><img src="../assets/Chapter5/sprint4/navigation-video.png" alt="Video de navegación del Sprint 4" width="90%"></a>
  <p><em>Figura: Reproductor del video de navegación del Sprint 4 en Microsoft Stream (captura de duración).</em></p>
</div>

<p><strong>Video de navegación del Sprint 4:</strong> <a href="https://upcedupe-my.sharepoint.com/:v:/g/personal/u202324461_upc_edu_pe/IQAwMqJkrUSvS6uXH1tltK0tAYq58Cl742JWm86reT5QJj0?e=8hmBR8&amp;nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D">Ver video en Microsoft Stream</a> (3:31 min).</p>

#### 5.2.4.6. Services Documentation Evidence for Sprint Review

<p align="justify">
En este sprint se refinó la documentación OpenAPI de los Web Services. Se renombraron las rutas con sustantivos semánticos, se agregó al inicio de Swagger una guía de uso con la autenticación, las convenciones, los roles y los errores, y cada endpoint documenta su respuesta exitosa y las respuestas de error 400, 401, 403, 404, 409 y 422. Además, el registro de usuarios pasó a <code>POST /api/v1/users</code>, y conceder un permiso o revocar el acceso ahora responden 200.
</p>

<p><strong>Documentación desplegada:</strong> <a href="https://bevtrace-backend-production-fcb0f88f.up.railway.app/swagger-ui/index.html" target="_blank">https://bevtrace-backend-production-fcb0f88f.up.railway.app/swagger-ui/index.html</a></p>
<p><strong>Especificación OpenAPI en formato JSON:</strong> <a href="https://bevtrace-backend-production-fcb0f88f.up.railway.app/v3/api-docs" target="_blank">https://bevtrace-backend-production-fcb0f88f.up.railway.app/v3/api-docs</a></p>

<table border="1" cellpadding="4" cellspacing="0">
  <thead><tr><th>Resource</th><th>HTTP Verb</th><th>Endpoint</th><th>Action</th><th>Parameters</th><th>Request Body</th><th>Response</th></tr></thead>
  <tbody>
    <tr><td>Users</td><td>POST</td><td><code>/api/v1/users</code></td><td>Register a user</td><td>-</td><td><code>SignUpResource</code>: roleId, name, email, phone, password</td><td>201: usuario creado; la cuenta queda pendiente hasta que se le conceda un permiso</td></tr>
    <tr><td>Users</td><td>POST</td><td><code>/api/v1/users/{id}/permissions</code></td><td>Grant a permission to a user</td><td>id (path)</td><td><code>GrantPermissionResource</code>: roleId</td><td>200: usuario actualizado y habilitado</td></tr>
    <tr><td>Users</td><td>POST</td><td><code>/api/v1/users/{id}/revocations</code></td><td>Revoke the access of a user</td><td>id (path)</td><td>-</td><td>200: usuario actualizado y deshabilitado</td></tr>
    <tr><td>Traceability Logs</td><td>GET</td><td><code>/api/v1/traceability-logs</code></td><td>List traceability logs</td><td>_sort, _order, _limit (query)</td><td>-</td><td>200: lista de recursos; antes <code>/api/v1/logs</code></td></tr>
    <tr><td>Device Models</td><td>GET</td><td><code>/api/v1/device-models</code></td><td>List device models</td><td>_sort, _order, _limit (query)</td><td>-</td><td>200: lista de recursos; antes <code>/api/v1/models</code></td></tr>
    <tr><td>Alert Rules</td><td>GET</td><td><code>/api/v1/alert-rules</code></td><td>List alert rules</td><td>_sort, _order, _limit (query)</td><td>-</td><td>200: lista de recursos; antes <code>/api/v1/rules</code></td></tr>
    <tr><td>Warehouse Zones</td><td>GET</td><td><code>/api/v1/warehouse-zones</code></td><td>List warehouse zones</td><td>_sort, _order, _limit (query)</td><td>-</td><td>200: lista de recursos; antes <code>/api/v1/zones</code></td></tr>
    <tr><td>Delivery Destinations</td><td>GET</td><td><code>/api/v1/delivery-destinations</code></td><td>List delivery destinations</td><td>_sort, _order, _limit (query)</td><td>-</td><td>200: lista de recursos; antes <code>/api/v1/destinations</code></td></tr>
    <tr><td>Inventory Discrepancies</td><td>GET</td><td><code>/api/v1/inventory-discrepancies</code></td><td>List inventory discrepancies</td><td>_sort, _order, _limit (query)</td><td>-</td><td>200: lista de recursos; antes <code>/api/v1/discrepancies</code></td></tr>
    <tr><td>Inventory Reconciliations</td><td>GET</td><td><code>/api/v1/inventory-reconciliations</code></td><td>List inventory reconciliations</td><td>_sort, _order, _limit (query)</td><td>-</td><td>200: lista de recursos; antes <code>/api/v1/reconciliations</code></td></tr>
    <tr><td>Indicators</td><td>GET</td><td><code>/api/v1/indicators</code></td><td>Get the logistics indicators</td><td>-</td><td>-</td><td>200: <code>IndicatorsResource</code>; antes <code>/api/v1/analytics/indicators</code></td></tr>
  </tbody>
</table>

<div align="center">
  <img src="../assets/Chapter5/sprint4/swagger-home.png" alt="Swagger usage guide" width="90%">
  <p><em>Figura: Guía de uso de la API al inicio de Swagger, con la autenticación, las convenciones, los roles y los errores</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint4/swagger-post-users.png" alt="POST users responses" width="90%">
  <p><em>Figura: Respuestas documentadas del endpoint POST /api/v1/users</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint4/swagger-permissions.png" alt="Grant permission responses" width="90%">
  <p><em>Figura: Respuestas del endpoint POST /api/v1/users/{id}/permissions, con 200 para el permiso concedido</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint4/swagger-semantic-routes.png" alt="Semantic routes in Swagger" width="90%">
  <p><em>Figura: Rutas semánticas de traceability-logs, alert-rules y device-models agrupadas por bounded context</em></p>
</div>

<p><strong>Commits relacionados con documentación en este sprint:</strong></p>
<table border="1" cellpadding="4" cellspacing="0">
  <thead><tr><th>Commit Id</th><th>Commit Message</th><th>Committed on (Date)</th></tr></thead>
  <tbody>
    <tr><td>16b0cd0</td><td>docs(api): space out the usage guide shown in Swagger</td><td>01/12/2026</td></tr>
    <tr><td>d528e08</td><td>docs: update the route references to the semantic routes</td><td>01/12/2026</td></tr>
    <tr><td>f7810fd</td><td>fix(api): return 200 on permission changes and correct the Swagger texts</td><td>01/12/2026</td></tr>
    <tr><td>67c7ffa</td><td>docs(iam): describe the permission and revocation responses</td><td>01/12/2026</td></tr>
    <tr><td>652ec74</td><td>refactor(api): use semantic routes and document the API in Swagger</td><td>01/12/2026</td></tr>
  </tbody>
</table>

#### 5.2.4.7. Software Deployment Evidence for Sprint Review

<p align="justify">
En el Sprint 4 no se crearon servicios nuevos: los Web Services siguen desplegados en Railway, y la Frontend Web Application y la Landing Page en Vercel. Cada Pull Request de release hacia <code>main</code> generó un nuevo despliegue automático. Durante el sprint, un despliegue de los Web Services falló después de la actualización del runtime, y se corrigió configurando Lombok y una imagen de Maven existente en la rama <code>fix/maven-build</code>.
</p>

<p><strong>Despliegue de los Web Services en Railway:</strong></p>

<ol>
  <li>Railway desplegó automáticamente cada release integrado en la rama <code>main</code> del repositorio <code>Codecraft-16692/BevTrace-BackEnd</code>.</li>
  <li>El despliegue del release de la actualización del runtime falló; tras la corrección de la compilación, el release siguiente se desplegó correctamente.</li>
  <li>Se mantuvieron las variables de entorno del servicio, con sus valores ocultos, incluidas las del administrador inicial <code>ADMIN_EMAIL</code> y <code>ADMIN_PASSWORD</code>.</li>
  <li>El último despliegue activo corresponde al release del Pull Request #23, con el espaciado de la guía de uso de Swagger.</li>
</ol>

<p><strong>URL de los Web Services:</strong> <a href="https://bevtrace-backend-production-fcb0f88f.up.railway.app/api/v1" target="_blank">https://bevtrace-backend-production-fcb0f88f.up.railway.app/api/v1</a></p>

<div align="center">
  <img src="../assets/Chapter5/sprint4/railway-deployments.png" alt="Railway deployments" width="90%">
  <p><em>Figura: Historial de despliegues de los Web Services en Railway durante el Sprint 4</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint4/railway-variables.png" alt="Railway variables" width="80%">
  <p><em>Figura: Variables de entorno del servicio con sus valores ocultos</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint4/railway-networking.png" alt="Railway networking" width="60%">
  <p><em>Figura: Dominio público y red privada del servicio BevTrace-BackEnd</em></p>
</div>

<p><strong>Despliegue de la Frontend Web Application y la Landing Page en Vercel:</strong></p>

<ol>
  <li>Vercel desplegó automáticamente cada release integrado en la rama <code>main</code> de los repositorios <code>Codecraft-16692/BevTrace-FrontEnd</code> y <code>Codecraft-16692/BevTrace-LandingPage</code>.</li>
  <li>El último despliegue de producción de la Frontend Web Application corresponde al Pull Request #40, que incluye el nuevo footer.</li>
  <li>El último despliegue de producción de la Landing Page corresponde al Pull Request #7, con el README actualizado.</li>
</ol>

<p><strong>URL de producción del Frontend:</strong> <a href="https://bev-trace-front-end.vercel.app" target="_blank">https://bev-trace-front-end.vercel.app</a></p>

<div align="center">
  <img src="../assets/Chapter5/sprint4/vercel-frontend.png" alt="Frontend production deployment" width="90%">
  <p><em>Figura: Despliegue de producción de la Frontend Web Application en Vercel desde la rama main</em></p>
</div>

<p><strong>URL de producción de la Landing Page:</strong> <a href="https://bev-trace-landing-page.vercel.app" target="_blank">https://bev-trace-landing-page.vercel.app</a></p>

<div align="center">
  <img src="../assets/Chapter5/sprint4/vercel-landing.png" alt="Landing Page production deployment" width="90%">
  <p><em>Figura: Despliegue de producción de la Landing Page en Vercel desde la rama main</em></p>
</div>

#### 5.2.4.8. Team Collaboration Insights during Sprint

<p align="justify">
Durante el Sprint 4, el equipo trabajó con cinco integrantes y repartió las tareas en la planificación del 26/11/2026. <strong>Giuseppe Villanueva</strong> (<code>Giuseppe152004</code>) lideró el refinamiento de los Web Services con las rutas semánticas, la documentación en Swagger, las facades ACL y la compilación con Maven Wrapper, además del ordenamiento del catálogo y los cambios de la Landing Page. <strong>Enrique Ochoa</strong> (<code>EnriqueO-18</code>) se encargó del registro con <code>POST /api/v1/users</code>, las respuestas de permisos, el footer de la aplicación, los README, los datos de demostración, el Sprint Goal y la mayor parte del informe. <strong>Mauricio Castillo</strong> (<code>M4uricioCastillo</code>) actualizó el framework del backend y del frontend, la sección de equipo de la aplicación y los diagramas C4. <strong>Diego Rojas</strong> (<code>diego27-16</code>) realizó y registró las entrevistas de validación de la sección 5.3.
</p>

<p align="justify"><strong>Alvar Lucas Córdova</strong> (<code>AlvarLC</code>) revisó el informe, reformuló el análisis de entrevistas y el lenguaje del dominio, unificó la matriz de tareas, documentó el alcance del Sprint 1 e integró los cambios del equipo mediante el <a href="https://github.com/Codecraft-16692/BevTrace-Report/pull/47">PR #47</a>. La actualización de las rutas y la integración de los módulos permitieron explicar el incremento desde la perspectiva del negocio y de la implementación.</p>

Para el detalle de aportes y referencias a commits, consultar [Project Report Collaboration Insights](03-project-report-collaboration-insights.md#tb2--colaboración-y-trazabilidad-del-informe).

<div align="center">
  <img src="../assets/Chapter5/sprint4/github-insights-backend.png" alt="Insights BackEnd" width="90%">
  <p><em>Figura: Contribuciones del equipo en el repositorio Web Services durante el Sprint 4 según GitHub Insights</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint4/github-insights-frontend.png" alt="Insights FrontEnd" width="90%">
  <p><em>Figura: Contribuciones del equipo en el repositorio Frontend durante el Sprint 4 según GitHub Insights</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint4/github-insights-landing.png" alt="Insights Landing Page" width="90%">
  <p><em>Figura: Contribuciones del equipo en el repositorio de la Landing Page durante el Sprint 4 según GitHub Insights</em></p>
</div>

<div align="center">
  <img src="../assets/Chapter5/sprint4/github-insights-report.png" alt="Insights Report" width="90%">
  <p><em>Figura: Contribuciones del equipo en el repositorio del informe durante el Sprint 4 según GitHub Insights</em></p>
</div>

