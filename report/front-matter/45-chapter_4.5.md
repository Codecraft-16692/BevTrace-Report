## 4.5. Web Applications Prototyping.

La sección de Web Applications Prototyping presenta el prototipo interactivo de la versión Desktop de la Web Application de BevTrace. Este prototipo permite simular la navegación real dentro de la plataforma, desde la Landing Page hasta cada uno de los nueve contextos del producto, y visualizar cómo los usuarios recorren los principales paths definidos en los User Flow Diagrams.

Las decisiones de interacción tomadas en esta etapa responden a tres criterios fundamentales:

- Claridad y eficiencia operativa, considerando que los Warehouse Operators y Logistics Managers necesitan registrar lotes, programar despachos y atender incidencias durante su jornada, donde cada paso innecesario resta tiempo.

- Rapidez de acceso a la información de trazabilidad, alineada con la necesidad de seguir un lote desde el almacén hasta su entrega, monitorear dispositivos IoT y atender alertas antes de que afecten la operación.

- Consistencia visual y funcional, asegurando que las interacciones sean predecibles y estén alineadas con la guía de estilos de BevTrace (tipografía Roboto, paleta Azul Petróleo/Azul Cian y espaciado base de 8px).

<br>

**Criterios que guiaron las decisiones de interacción**

1. Arquitectura de información basada en el flujo logístico

La estructura del contenido sigue el recorrido real de un lote en la distribución de bebidas. Los módulos se organizaron en el mismo orden en que se utilizan en la operación:

- Inventario: registro de lotes, mermas y conciliación
- Despachos: cola de despachos y detalle de cada despacho
- Trazabilidad: seguimiento del lote, mapa de ruta e historial de entregas
- Telemetría: dispositivos IoT y su aprovisionamiento
- Incidencias: incidentes, reglas de alerta y centro de notificaciones
- Analítica: indicadores de desempeño y reportes
- Suscripción: planes, pago y facturación

2. Navegación clara y consistente

Se utiliza un menú lateral persistente en las pantallas internas de la aplicación, que mantiene visibles los módulos principales y resalta la sección activa para orientar al usuario. Las pantallas públicas (Landing, Sign In y Sign Up) no muestran este menú, de modo que el acceso a la aplicación quede separado del contenido comercial.

Esta decisión refleja la arquitectura de información definida en el Capítulo IV y garantiza que las rutas de navegación coincidan con los User Flow Diagrams.

3. Interacciones basadas en patrones familiares

Para reducir la curva de aprendizaje se utilizaron patrones estándar, como:

- Tarjetas e indicadores en el Dashboard para resumir el estado de la operación.
- Tablas con acciones por fila para inventario, despachos y usuarios.
- Formularios de registro separados de los listados (Batch Entry, Register Batch, Provision Device).
- Gráficos para los indicadores de desempeño.
- Pasos secuenciales para la suscripción (Plans, Checkout, Billing).
- Soporte bilingüe ES/EN en toda la interfaz.

4. Consistencia con los roles de usuario

El prototipo considera los tres tipos de usuario del producto: el Warehouse Operator, que se enfoca en inventario y despachos; el Logistics Manager, que consulta trazabilidad, incidencias e indicadores; y el Administrador, que gestiona usuarios, roles y suscripción.

<br>

**Pantallas del prototipo**

| Contexto | Pantallas |
|----------|-----------|
| Shared | Landing Page, Dashboard |
| IAM | Sign In, Sign Up, Users & Roles |
| Inventory | Inventory, Batch Entry, Register Batch, Reconciliation, Waste |
| Dispatch | Dispatch Queue, Dispatch Detail |
| Traceability | Traceability, Route Map, Delivery History |
| Telemetry | Devices, Provision Device |
| Incident | Incidents, Alert Rules, Notifications |
| Analytics | Performance, Reports |
| Subscription | Plans, Checkout, Billing, Subscription Admin |

<br>

**Descripción de los flujos principales**

- **Acceso a la plataforma:** el visitante llega desde la Landing Page a Sign In o Sign Up y, una vez autenticado, ingresa al Dashboard, que resume el estado general de la operación y da acceso a los demás módulos.

- **Gestión de inventario:** desde Inventory el usuario registra un lote (Batch Entry y Register Batch), registra mermas (Waste) y concilia las diferencias de stock (Reconciliation).

- **Despacho y trazabilidad:** el usuario programa y valida un despacho desde Dispatch Queue y Dispatch Detail, sigue el lote en Traceability y Route Map, y consulta lo ya entregado en Delivery History.

- **Monitoreo de dispositivos:** en Devices se revisa la conectividad de los dispositivos IoT, y en Provision Device se registra uno nuevo.

- **Gestión de incidencias:** en Incidents se revisan los incidentes y su acción correctiva, en Alert Rules se configuran las reglas que los generan y en Notifications se atienden los avisos.

- **Indicadores y reportes:** en Performance el Logistics Manager consulta los indicadores logísticos y en Reports genera los reportes.

- **Suscripción y administración:** el cliente elige un plan en Plans, completa el pago en Checkout y consulta su facturación en Billing. El Administrador gestiona las suscripciones en Subscription Admin y los accesos en Users & Roles.

<br>

**Relación con los User Flow Diagrams**

Cada pantalla fue diseñada respetando los recorridos definidos en los User Flows, garantizando que:

- Las pantallas aparezcan en el orden lógico previsto.
- No existan rutas muertas o pasos innecesarios.
- Las tareas principales (registrar un lote, programar un despacho, seguir un lote en tránsito, atender una incidencia, suscribirse a un plan) se completen con la menor cantidad de clics posible.
- La navegación sea intuitiva para usuarios con distintos niveles tecnológicos, desde operadores de almacén hasta gerentes de logística.

<img src="../assets/Chapter4/prototype-bevtrace.png" alt="Prototipo Web Application BevTrace" style="width: auto; height: auto; border: 2px solid #00bfff;">

Enlace al prototipo en Figma: https://l1nq.com/h7keolr

**Alcance de la versión Mobile y evidencia de navegación**

El prototipo presentado en esta sección corresponde a Desktop. Para la versión Mobile se propone conservar los objetivos de usuario y el orden lógico de las tareas, adaptando el menú, los formularios, las tablas y la presentación de indicadores al espacio disponible. Debe priorizarse la consulta de lotes, la validación de despachos y la revisión de incidencias mediante controles accesibles, sin eliminar la información necesaria para operar.

La verificación de esta propuesta requiere un prototipo navegable de Mobile y un video que muestre recorridos representativos en ambos tamaños de pantalla. La captura y el enlace existentes corresponden al prototipo Desktop; no acreditan la finalización del prototipo Mobile ni del video solicitado.
