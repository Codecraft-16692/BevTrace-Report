## 4.6. Domain-Driven Software Architecture.

En esta sección se parte de lo obtenido en el Big Picture Event Storming para profundizar en el dominio de BevTrace desde la perspectiva de Domain-Driven Design. Primero se presenta el Design-Level Event Storming, con el que se identificaron los Commands, Policies, Read Models, sistemas externos, Aggregates y Bounded Contexts. Luego se presenta la arquitectura de software con C4 Model en sus niveles de contexto, contenedores y componentes.

### 4.6.1. Design-Level Event Storming.

Para identificar los eventos de dominio, es recomendable realizar una sesión de Event Storming. Esta técnica permite visualizar y comprender el flujo de eventos dentro del dominio, facilitando la identificación de los *Bounded Contexts*.
El desarrollo del proceso del Domain-Driven Design se realizó en la aplicación Miro: [https://sl1nk.com/17uavc5]

#### Paso 1: Timelines

Posteriormente, organizamos los eventos en líneas de tiempo para visualizar el flujo de interacciones y secuencias entre eventos de negocio. Se identificaron los siguientes 6 flujos principales (Bounded Contexts):

* **Inventory Management Flow:** cubre las necesidades de los responsables de almacén para registrar, consultar y mantener un control preciso de los productos, reduciendo las discrepancias.
* **Dispatch Management Flow:** enfocado en las necesidades operativas de los responsables de logística para registrar, asignar y supervisar los envíos salientes desde los almacenes hacia los centros de distribución.
* **Product Traceability Flow:** dedicado a los responsables de distribución para conocer el estado y la ruta exacta de los productos desde el almacén hasta su destino final.
* **IoT Telemetry Flow:** maneja la integración tecnológica que permite recopilar información operativa en tiempo real sobre los productos durante su distribución.
* **Incident & Alert Management Flow:** módulo automatizado que permite la identificación oportuna de eventos anómalos o inconsistencias que puedan afectar el inventario o causar retrasos en el transporte.
* **Operations Analytics Flow:** dirigido a los responsables de operaciones para visualizar información consolidada sobre inventarios, despachos y trazabilidad para la toma de decisiones logísticas.

Esta organización temporal facilitó la comprensión de dependencias y secuencias críticas entre la operación logística humana y la automatización del sistema.

#### Paso 2: Commands

En este paso definimos los comandos que los diferentes actores pueden ejecutar en el sistema. Los comandos representan las intenciones o acciones (en verbo imperativo) que mutan el estado de la aplicación y desencadenan los eventos en el dominio logístico.

| Actor | Comandos |
|-------|----------|
| **Logistics Manager** | Schedule Dispatch, Assign Transport Vehicle, Authorize Dispatch, Link IoT Device To Batch, Acknowledge Route Incident, Initiate Corrective Action, Resolve Incident. |
| **Warehouse Manager** | Register Product Batch, Reconcile Physical Inventory, Detect Inventory Discrepancy. |
| **Warehouse Operator** | Update Inventory Stock, Register Product Waste, Assign Cargo To Dispatch, Register Dispatch Departure. |
| **Distribution Manager** | Start Route Traceability, Change Product Status, Deliver Product At Destination, Finalize Batch Traceability. |
| **Operations Manager** | Evaluate Shrinkage Rate, Generate Logistics Report. |
| **System Admin** | Provision IoT Device. |
| **System / Analytics Engine** | Deplete Inventory Stock, Start Telemetry Stream, Capture Sensor Data, Update Product Location, Reach Checkpoint, Lose Device Connectivity, Restore Device Connectivity, Detect Distribution Anomaly, Generate Automated Alert, Send Incident Notification, Complete Dispatch, Consolidate Operational Performance, Calculate Inventory Metric, Update Dispatch Indicator. |

<img src="../assets/Chapter4/event11.png" alt="Bounded Context Commands" width="80%"/>
<img src="../assets/Chapter4/event12.png" alt="Bounded Context Commands" width="80%"/>
<img src="../assets/Chapter4/event13.png" alt="Bounded Context Commands" width="80%"/>

#### Paso 3: Policies and Actors

En este paso identificamos las políticas de negocio (reglas WHEN/THEN) y los actores responsables de cada flujo. Las políticas representan las reglas automáticas que el sistema ejecuta en respuesta a ciertos eventos, garantizando el estricto control de inventarios y la visibilidad de la distribución sin depender de la intervención humana constante.

Las políticas identificadas fueron:

* **WHEN** physical inventory is reconciled and discrepancies are found **THEN** auto-detect inventory discrepancy and flag for review.
* **WHEN** product waste is registered **THEN** auto-deplete inventory stock and evaluate shrinkage rate.
* **WHEN** dispatch departure is registered **THEN** auto-start route traceability and initialize telemetry stream.
* **WHEN** checkpoint is reached via telemetry **THEN** auto-update product location.
* **WHEN** telemetry stream loses device connectivity **THEN** generate automated alert for the logistics manager.
* **WHEN** sensor data captures an unexpected delay or route deviation **THEN** detect distribution anomaly.
* **WHEN** distribution anomaly is detected **THEN** generate automated alert and send incident notification to the distribution team.
* **WHEN** route incident is resolved **THEN** update dispatch indicator and consolidate operational performance.
* **WHEN** product is delivered at destination **THEN** auto-complete dispatch and finalize batch traceability.
* **WHEN** logistics report is generated **THEN** auto-calculate and update global shrinkage and performance metrics.

Estas políticas permiten automatizar procesos críticos del sistema, reduciendo drásticamente el error humano y asegurando respuestas oportunas ante incidencias en ruta o discrepancias de stock que podrían generar pérdidas económicas o retrasos en la entrega de bebidas.

<img src="../assets/Chapter4/event21.png" alt="Bounded Context Commands" width="80%"/>
<img src="../assets/Chapter4/event22.png" alt="Bounded Context Commands" width="80%"/>
<img src="../assets/Chapter4/event23.png" alt="Bounded Context Commands" width="80%"/>
<img src="../assets/Chapter4/event24.png" alt="Bounded Context Commands" width="80%"/>
<img src="../assets/Chapter4/event25.png" alt="Bounded Context Commands" width="80%"/>
<img src="../assets/Chapter4/event26.png" alt="Bounded Context Commands" width="80%"/>

Una vez identificados los eventos, flujos, comandos y políticas del dominio, se procedió al descubrimiento de contextos candidatos. Esta etapa permitió agrupar elementos relacionados según su cohesión funcional y sus reglas de negocio compartidas, delimitando áreas específicas como el control de inventarios, la gestión de despachos, la trazabilidad de rutas, el monitoreo por telemetría y el manejo de incidencias logísticas. De esta manera, el equipo logró estructurar el dominio de BevTrace en contextos con responsabilidades claramente diferenciadas y alineadas a los módulos de la arquitectura del software.

#### Paso 4: Read Models

Los Read Models representan las vistas de consulta críticas que los actores utilizan para tomar decisiones dentro del sistema. Para mantener el enfoque en el Core Domain, el modelado destaca las 4 vistas principales (post-its verdes) que cruzan mayor cantidad de información operativa:

* **Inventory & Shrinkage Catalog:** utilizado por el Warehouse Manager y los operadores para verificar el stock de bebidas disponible en tiempo real, los lotes registrados y las mermas (waste) detectadas.
* **Dispatch & Fleet Assignment Board:** panel operativo utilizado por el Logistics Manager para consultar los envíos programados, asignar carga a los vehículos y autorizar las salidas desde el centro de distribución.
* **Active Route Traceability Map:** vista esencial utilizada por el Distribution Manager para monitorear la ubicación en tiempo real de los despachos, validar los puntos de control (checkpoints) alcanzados y gestionar alertas de incidencias.
* **Logistics Performance & KPI Dashboard:** panel gerencial utilizado por el Operations Manager para visualizar el rendimiento de las entregas, evaluar la tasa global de mermas (shrinkage rate) y analizar el impacto de las anomalías en la distribución.

<img src="../assets/Chapter4/event31.png" alt="Bounded Context Commands" width="80%"/>
<img src="../assets/Chapter4/event32.png" alt="Bounded Context Commands" width="80%"/>
<img src="../assets/Chapter4/event33.png" alt="Bounded Context Commands" width="80%"/>

#### Paso 5: External Systems

En este paso identificamos los sistemas externos que interactúan con el dominio, pero que están fuera del control directo del sistema (representados con post-its rosados). Dado el enfoque actual del producto, el rastreo se apoya en servicios simulados en lugar de hardware físico.

* **Maps API (Geocoding / Routing):** sistema externo utilizado únicamente para validar las direcciones de los destinos y trazar las rutas estáticas planificadas, sin requerir rastreo satelital en tiempo real.
* **Fleet Tracking API:** servicio externo que provee el flujo de datos de ubicación, puntos de control alcanzados y estado de conectividad de los vehículos en ruta.
* **Notification Gateway:** plataforma de mensajería externa utilizada en el contexto de gestión de incidencias para despachar alertas automáticas a los responsables logísticos.
* **Cloud Storage Service:** servicio de almacenamiento en la nube utilizado para resguardar de forma segura los comprobantes de entrega (Proof of Delivery) y los reportes logísticos generados.

<img src="../assets/Chapter4/event41.png" alt="Bounded Context Commands" width="80%"/>
<img src="../assets/Chapter4/event42.png" alt="Bounded Context Commands" width="80%"/>
<img src="../assets/Chapter4/event43.png" alt="Bounded Context Commands" width="80%"/>

#### Paso 6: Add Aggregates

En este paso identificamos los Aggregates, que representan los objetos de dominio centrales que agrupan entidades relacionadas y se tratan como una sola unidad de consistencia. Cada aggregate (post-it amarillo grande) actúa como el punto central alrededor del cual giran los eventos y comandos operativos de la cadena de suministro:

* **Product Batch & Inventory Ledger:** gestiona el registro de lotes de bebidas, la disponibilidad de stock, el registro de mermas y el cuadre físico.
* **Dispatch Order & Cargo Assignment:** controla la programación de salidas, autorizaciones y la asignación de productos a los vehículos de transporte.
* **Traceability Log & Delivery Record:** controla la trazabilidad de la ruta, el registro de puntos de control alcanzados y la confirmación de entrega en destino.
* **Telemetry Stream & Device Link:** centraliza la captura de datos (simulados) de ubicación y gestiona el estado de conexión de la flota.
* **Incident Record & Alert Engine:** gestiona la detección de anomalías, la emisión de notificaciones automáticas y el flujo de acciones correctivas.
* **Logistics Report & Performance KPI:** encapsula el cálculo de tasas de mermas operativas y la generación de documentos de auditoría logística.
  
<img src="../assets/Chapter4/event51.png" alt="Bounded Context Commands" width="80%"/>
<img src="../assets/Chapter4/event52.png" alt="Bounded Context Commands" width="80%"/>
<img src="../assets/Chapter4/event53.png" alt="Bounded Context Commands" width="80%"/>

#### Paso 7: Bounded Contexts

El Design-Level Event Storming inicial delimitó seis contextos vinculados al núcleo de la operación logística. Estas áreas representan el modelo de descubrimiento que se ilustra en las figuras siguientes. Estos son los seis contextos del modelado inicial:

| Bounded Context | Descripción de Componentes Clave |
|-----------------|----------------------------------|
| **BC: Inventory Management** | Contiene el Aggregate `Product Batch & Inventory Ledger` para controlar integralmente el estado del almacén. |
| **BC: Dispatch Management** | Agrupa el Aggregate `Dispatch Order & Cargo Assignment` para orquestar la preparación y salida de los vehículos. |
| **BC: Product Traceability** | Contiene el Aggregate `Traceability Log & Delivery Record` para el seguimiento continuo de la carga hasta su destino. |
| **BC: IoT Telemetry** | Gestiona el Aggregate `Telemetry Stream & Device Link` para procesar los datos de ruta simulados. |
| **BC: Incident & Alert Management** | Agrupa el Aggregate `Incident Record & Alert Engine` para el manejo centralizado de excepciones y alertas. |
| **BC: Operations Analytics** | Contiene el Aggregate `Logistics Report & Performance KPI` para la evaluación de mermas y toma de decisiones gerenciales. |

<img src="../assets/Chapter4/event61.png" alt="Bounded Context Commands" width="80%"/>
<img src="../assets/Chapter4/event62.png" alt="Bounded Context Commands" width="80%"/>
<img src="../assets/Chapter4/event63.png" alt="Bounded Context Commands" width="80%"/>
<img src="../assets/Chapter4/event64.png" alt="Bounded Context Commands" width="80%"/>
<img src="../assets/Chapter4/event65.png" alt="Bounded Context Commands" width="80%"/>
<img src="../assets/Chapter4/event66.png" alt="Bounded Context Commands" width="80%"/>

#### Evolución del modelo de dominio en la implementación

Las seis áreas logísticas identificadas en el Event Storming constituyeron la primera división del problema. Durante la implementación se separaron las responsabilidades de identidad, autorización y contratación del servicio de las operaciones propias de distribución. De esta manera se consolidaron ocho Bounded Contexts funcionales, presentes en los módulos del backend y del frontend. IAM y Subscription no sustituyen ni duplican los seis contextos originales: resuelven necesidades distintas de acceso y de relación comercial.

| Bounded Context | Responsabilidad y elementos del modelo implementado | Colaboración con otros contextos |
|---|---|---|
| Inventory Management (`inventory`) | Gestiona productos, lotes, zonas, disponibilidad, mermas y conciliaciones. `Product`, `ProductBatch`, `WasteRecord`, `InventoryReconciliation`, `InventoryDiscrepancy`. | Proporciona disponibilidad de lotes y datos para despachos e indicadores. |
| Dispatch Management (`dispatch`) | Programa y controla órdenes de despacho, vehículos, destinos, asignación y validación de carga. `DispatchOrder`, `CargoAssignment`, `TransportVehicle`, `Driver`, `DeliveryDestination`. | Utiliza información de inventario y recibe el resultado de entrega mediante eventos internos. |
| Product Traceability (`traceability`) | Mantiene el expediente del despacho, recorrido, checkpoints y resultado de entrega. `TraceabilityLog`, `RouteCheckpoint`, `DeliveryRecord`. | Se relaciona con despachos y con lecturas de dispositivos; publica `DeliveryConfirmed`. |
| IoT Telemetry (`telemetry`) | Registra dispositivos, lecturas de ubicación, velocidad y temperatura, y periodos de desconexión. `TelemetryDevice`, `LocationStream`, `DisconnectionPeriod`, `DeviceModel`. | Las lecturas alimentan el seguimiento; la demostración usa datos simulados. |
| Incident & Alert Management (`incident`) | Administra incidencias, reglas, acciones correctivas y avisos internos. `IncidentRecord`, `AlertRule`, `CorrectiveAction`, `Notification`. | Evalúa condiciones operativas y registra la atención a anomalías. |
| Operations Analytics (`analytics`) | Consolida reportes e indicadores del desempeño logístico. `LogisticsReport`, `Indicators`, `KpiMetric`. | Consume información operativa de los contextos responsables de sus respectivos datos. |
| Identity and Access Management (`iam`) | Administra identidad, roles, autenticación y permisos. `User`, `Role`, recursos de registro y autorización. | Permite identificar a los actores y restringir operaciones según sus permisos. |
| Subscription Management (`subscription`) | Gestiona planes, suscripciones, pagos simulados, cancelaciones e historial de facturación. `Subscription`, `SubscriptionPlan`, `Payment`. | Identifica al cliente registrado y mantiene separadas las reglas comerciales de las reglas logísticas. |

El módulo `shared` proporciona elementos técnicos reutilizables: clase base de agregados, resultados de aplicación, transformación de respuestas y soporte transversal. Su existencia como paquete no lo convierte automáticamente en un noveno Bounded Context del negocio. En el frontend también centraliza elementos comunes de presentación e infraestructura. La arquitectura de backend se organiza por contextos con capas domain, application, infrastructure e interfaces; el frontend utiliza domain, application, infrastructure y presentation. Los adaptadores de persistencia separan los modelos de dominio de las entidades JPA, y las ACL Facades y eventos internos facilitan la colaboración entre contextos. La clase base de agregados utiliza Spring Data Commons para registrar eventos, sin mezclar directamente el dominio con las entidades de persistencia JPA.

La separación de IAM y Subscription se aprecia en el árbol de código, los recursos REST y los diagramas de base de datos de la sección 4.8. Las figuras de los seis contextos originales representan el descubrimiento logístico y no se presentan como diagramas nuevos de IAM y Subscription. Referencias: [backend](https://github.com/Codecraft-16692/BevTrace-BackEnd/tree/bf7e7f672f61e12c23baaf670e08f903d573a612/src/main/java/com/codecraft/bevtrace/platform), [frontend](https://github.com/Codecraft-16692/BevTrace-FrontEnd/tree/afe88ec11cc610b7f7fda2962a8b5b0ef4e5ec19/src/app), [ACL Facades](https://github.com/Codecraft-16692/BevTrace-BackEnd/commit/f39c7f3a) y Evans (2003).

## 4.6.2. Software Architecture Context Diagram

En este nivel se presenta una vista de alto nivel de la arquitectura, donde el foco está en el sistema de software BevTrace como una "caja negra" y en las interacciones que mantiene con sus usuarios y con otros sistemas externos.

El context diagram muestra a la **BevTrace Platform** como un recuadro en el centro, rodeado por los principales actores y sistemas con los que se comunica:

- **Visitante:** prospecto que conoce BevTrace desde la landing page, revisa los planes de suscripción y solicita contacto con el equipo comercial.

- **Logistics Manager:** usuario interno responsable de programar los despachos, asignar la flota de transporte, autorizar las salidas desde los centros de distribución, gestionar incidencias en ruta y evaluar métricas operativas gerenciales.

- **Warehouse Operator:** usuario operativo encargado de controlar el stock físico, registrar la entrada y salida de lotes de bebidas, reportar mermas (waste), validar y escanear los pallets y asignar la carga física a los vehículos antes del despacho.

- **Administrador:** usuario que gestiona las cuentas de usuario, los roles de acceso y las suscripciones de la plataforma.

- **Telemetry Mock API:** simulador externo que provee lecturas de ubicación, temperatura, humedad y estado de conectividad de la flota, además de los puntos de control (checkpoints) alcanzados. Reemplaza temporalmente a los dispositivos GPS/IoT físicos y se comunica con BevTrace mediante endpoints REST.

- **Maps API:** sistema externo (como Google Maps o Mapbox) utilizado para la geocodificación de las direcciones de los destinos y el trazado de las rutas planificadas para los despachos.

- **Notification Gateway:** plataforma externa de mensajería (ej. Twilio o SendGrid) utilizada para enviar notificaciones transaccionales y alertas automáticas a los responsables logísticos cuando se detectan anomalías o retrasos en la distribución.

- **Cloud Storage Service:** servicio en la nube utilizado para almacenar de forma segura y permanente los comprobantes de entrega (Proof of Delivery), las evidencias de incidentes y los reportes logísticos generados para el área gerencial.

- **Payment Gateway:** pasarela de pagos externa que procesa los pagos con tarjeta de las suscripciones de la plataforma.

En el diagrama se representan las relaciones entre estos elementos. El Visitante accede a la landing page y, cuando decide registrarse, es dirigido a la aplicación web. El Logistics Manager, el Warehouse Operator y el Administrador interactúan con BevTrace a través de la interfaz web. BevTrace se encarga de orquestar las integraciones con los servicios externos: obtención de telemetría, validación de rutas, notificaciones por mensajería, almacenamiento de documentos y procesamiento de pagos. Esta vista permite entender el alcance del sistema, los límites de responsabilidad y el ecosistema logístico en el que se inserta BevTrace antes de entrar a detalles de implementación.

<img src="../assets/Chapter4/ContextDiagram-dark.png" alt="Context Diagram" width="100%"/>

---

## 4.6.3. Software Architecture Container Diagrams

En el nivel de contenedores, la atención se desplaza desde "quién usa el sistema" hacia "cómo se organiza internamente el sistema en aplicaciones y fuentes de datos". El container diagram muestra los elementos de alto nivel de la arquitectura de BevTrace, sus responsabilidades principales y la forma en que se comunican entre sí y con los sistemas externos.

La arquitectura lógica de BevTrace se estructura en los siguientes contenedores:

- **Web Service:** hosting estático (Nginx o un servicio de hosting estático; en el despliegue actual, Vercel) que sirve los archivos HTML, JavaScript y CSS de la aplicación Angular. El navegador del usuario los descarga y los ejecuta en su propia máquina. Este contenedor separa la responsabilidad de servir el contenido estático de la lógica de negocio del backend.

- **BevTrace Web Client:** aplicación web principal (SPA) implementada en **Angular 22** que corre directamente en el navegador del usuario. Una vez entregado el bundle por el Web Service, el Logistics Manager, el Warehouse Operator y el Administrador interactúan con esta SPA, que está disponible en inglés y español (ngx-translate 17) y controla el acceso según el rol del usuario. Se organiza en nueve contextos: IAM, Subscription, Inventory, Dispatch, Traceability, Telemetry, Incident, Analytics y Shared, e incorpora Angular Material 22 para la interfaz y ng2-charts 10 para los gráficos de KPIs.

- **BevTrace API:** backend implementado con **Java 27** y **Spring Boot 4.1.2**, con Spring Data JPA y Spring Security, que expone una API REST y encapsula la lógica de negocio, la seguridad, las reglas de validación logística y la orquestación de trazabilidad. Este contenedor agrupa los componentes backend por contexto (IAM & Subscriptions, Inventory Management, Dispatch Management, Product Traceability, IoT Telemetry, Incident & Alert, Operations Analytics y Shared).

- **Database:** base de datos relacional **MySQL 8.4**, donde se persiste la información estructurada del sistema: usuarios y suscripciones, catálogos de productos, disponibilidad de stock, órdenes de despacho, asignación de carga, logs de trazabilidad en ruta, telemetría, registro de incidencias y métricas operativas.

En el diagrama se observa que:

- El **Visitante**, el **Logistics Manager**, el **Warehouse Operator** y el **Administrador** visitan el sitio por **HTTPS** y el **Web Service** les entrega el bundle de la aplicación Angular, que se descarga y se ejecuta en el navegador como el **BevTrace Web Client**. Desde allí, el Visitante revisa los planes y solicita contacto, y los demás usuarios trabajan según su rol.
- El **BevTrace Web Client** consume la **BevTrace API** mediante peticiones **HTTP/HTTPS** con mensajes **JSON**, siguiendo un estilo REST bajo el prefijo `/api/v1`.
- La **BevTrace API** lee y escribe datos en la **Database** mediante **Spring Data JPA** y mapeo objeto–relacional.
- La **Telemetry Mock API** envía las lecturas de los sensores a la **BevTrace API** mediante `POST /api/v1/location-streams`.
- La **BevTrace API** envía correos y SMS de alertas por el **Notification Gateway**, guarda y recupera documentos y evidencias en el **Cloud Storage Service** y procesa los pagos de suscripción con el **Payment Gateway**, que le notifica el resultado del pago mediante un webhook.
- El **BevTrace Web Client** obtiene del **Maps API** los mapas para dibujar las rutas.

Esta vista permite apreciar cómo se distribuyen las responsabilidades entre la capa de presentación (Web Service y BevTrace Web Client), la capa de lógica de negocio (BevTrace API) y la capa de persistencia (Database).

<img src="../assets/Chapter4/ContainerDiagram-dark.png" alt="Container Diagram" width="100%"/>

---

## 4.6.4. Software Architecture Components Diagrams

En el nivel de componentes se detalla la descomposición interna de los contenedores **BevTrace API** y **BevTrace Web Client**, mostrando los bloques estructurales que conforman cada uno y las relaciones entre ellos. Dado que la **Database** se aborda en su respectivo diseño, ambos diagramas se organizan por capa técnica; la división por bounded contexts se mantiene dentro de cada capa, ya que cada módulo (iam, subscription, inventory, dispatch, traceability, telemetry, incident y analytics) tiene sus propios controladores, servicios, modelo de dominio y repositorios.

El component diagram de la **BevTrace API** (Java 27 y Spring Boot 4.1.2) muestra los siguientes componentes:

- **Security Filter Chain:** construido con Spring Security y JWT, valida el token en cada petición y autoriza por rol mediante `@PreAuthorize`. Recibe las peticiones del BevTrace Web Client y de los sistemas externos y reenvía la petición autenticada a los controladores.

- **REST Controllers:** controladores de Spring MVC con Bean Validation que exponen los endpoints bajo `/api/v1`. Reciben los recursos, validan la entrada y delegan en los servicios de comandos y de consultas.

- **Resource Assemblers:** clases Java que convierten los recursos REST en comandos y las entidades de dominio en recursos de respuesta.

- **Command Services:** servicios de Spring con los casos de uso que modifican el estado; ejecutan comandos sobre el dominio.

- **Query Services:** servicios de Spring con los casos de uso de solo lectura.

- **ACL Facades:** puntos de acceso entre los módulos del monolito. Exponen comandos y consultas de un módulo a los demás sin que estos dependan de su código interno.

- **Domain Model:** agregados, value objects, comandos, consultas, eventos y reglas de negocio, escritos en Java sin dependencias de framework.

- **Persistence Adapters:** implementan los repositorios del dominio con Spring Data JPA e Hibernate, y leen y escriben los datos en la **Database**.

- **Event Handlers y Schedulers:** reaccionan a los eventos de dominio con Spring Events y ejecutan tareas programadas con `@Scheduled`, como el monitor de conectividad y la detección de anomalías.

- **Shared Kernel:** elementos comunes en Java: Result y ApplicationError, el manejo global de errores, la estrategia de nombres de las tablas, la entidad auditable, la configuración de OpenAPI y la internacionalización.

En el diagrama de la API se observa que:

- El **BevTrace Web Client** consume la API por **JSON/HTTPS** bajo `/api/v1`, y toda petición pasa primero por el **Security Filter Chain**.
- Los **REST Controllers** usan los **Resource Assemblers** para convertir los recursos, ejecutan comandos en los **Command Services** y consultas en los **Query Services**, y usan el **Shared Kernel** para el Result y el manejo de errores.
- Los **Command Services** aplican las reglas de negocio del **Domain Model** y guardan los agregados por medio de los **Persistence Adapters**, de los que también leen los **Query Services**.
- El **Domain Model** publica eventos que atienden los **Event Handlers y Schedulers**, que a su vez disparan nuevos comandos.
- Las **ACL Facades** exponen comandos y consultas a otros módulos.
- En el diagrama, la **Telemetry Mock API** envía las lecturas de los sensores y el **Payment Gateway** notifica el resultado del pago mediante un webhook; ambos entran por el **Security Filter Chain**.

El component diagram del **BevTrace Web Client** (Angular 22) muestra los siguientes componentes:

- **Router y Guards:** con Angular Router y guards `CanActivate`, define las rutas y restringe el acceso a cada vista según el rol del usuario.

- **Pages y Layout:** componentes de Angular y Angular Material con las vistas, formularios, paneles y la navegación de la aplicación, incluida la home pública.

- **Stores:** basados en `BaseStore` con Angular Signals y servicios, mantienen el estado de las vistas y coordinan la carga y actualización de los datos.

- **i18n:** traducciones en inglés y español con ngx-translate, y el selector de idioma.

- **Charts y Mapa de ruta:** gráficos de KPIs con ng2-charts y la visualización de las rutas en SVG.

- **API Endpoints:** clientes HTTP basados en `BaseApiEndpoint` y HttpClient que consumen la API REST de BevTrace.

- **Auth Interceptor:** interceptor HTTP de Angular que adjunta el token JWT a cada petición hacia la API y, cuando el backend responde 401, cierra la sesión del usuario.

En el diagrama del Web Client se observa que el **Router y Guards** muestra la vista permitida en **Pages y Layout**; estas leen y actualizan el estado en los **Stores**, traducen sus textos con **i18n** y muestran gráficos y rutas con **Charts y Mapa de ruta**. Los **Stores** solicitan los datos a los **API Endpoints**, que envían las peticiones HTTP a través del **Auth Interceptor** hacia la **BevTrace API**.

De esta forma, los component diagrams muestran cómo cada contenedor se descompone en capas con responsabilidades claras, mientras que los bounded contexts del dominio logístico se mantienen como módulos dentro de esas capas.

<img src="../assets/Chapter4/ComponentDiagram-dark1.png" alt="Component Diagram" width="100%"/>
<img src="../assets/Chapter4/ComponentDiagram-dark2.png" alt="Component Diagram" width="100%"/>
