## 2.5. Ubiquitous Language

El lenguaje ubicuo de BevTrace reúne los términos del negocio que emplean los responsables de logística, los operarios de almacén y el equipo de desarrollo para describir inventarios, despachos, trazabilidad, incidencias y el servicio por suscripción. El significado de cada término se establece dentro de su contexto de negocio. El glosario se contrastó con los modelos de dominio de los Web Services y la Frontend Web Application para mantener la coherencia entre requisitos, diseño e implementación, sin convertirlo en un catálogo de elementos técnicos.

| Término | Definición |
|---|---|
| **Distribution Hub (Centro de distribución)** | Instalación en la que se reciben, almacenan y preparan productos destinados a su distribución. |
| **Product (Producto)** | Tipo de bebida comercializada e identificada mediante un código de producto o SKU. Puede estar asociado a distintos lotes. |
| **Product Batch (Lote de producto)** | Conjunto de unidades de un mismo producto identificado por un número de lote, con cantidad inicial, cantidad disponible, zona y fecha de vencimiento. Puede estar esperado, disponible o agotado. |
| **Warehouse Zone (Zona de almacén)** | Ubicación definida dentro del almacén en la que se registra o almacena un lote. |
| **Inventory Stock (Stock de inventario)** | Cantidad disponible de unidades de producto registrada en los lotes. Se distingue del conteo físico, con el que puede presentar diferencias. |
| **Batch Receipt (Recepción de lote)** | Confirmación del ingreso físico de un lote previamente registrado, que permite disponer de sus unidades en el inventario. |
| **Inventory Discrepancy (Discrepancia de inventario)** | Diferencia entre la cantidad esperada de un lote y la cantidad obtenida en un conteo físico. Se registra para su revisión y resolución. |
| **Inventory Reconciliation (Conciliación de inventario)** | Proceso de comparación entre las cantidades registradas y las contadas para detectar diferencias y confirmar la revisión del inventario una vez atendidas las discrepancias. |
| **Product Waste (Merma de producto)** | Cantidad de unidades que se pierden o dejan de estar disponibles por daños, vencimiento u otra causa registrada. |
| **Waste Record (Registro de merma)** | Registro de la cantidad perdida de un lote, su motivo, la fecha y el responsable que la reporta. |
| **Dispatch Order (Orden de despacho)** | Orden que programa la distribución de una cantidad de productos hacia un destino. Identifica la fecha, prioridad, vehículo asignado y estado del despacho. |
| **Cargo (Carga)** | Conjunto de unidades de producto destinadas a ser transportadas en un despacho. |
| **Cargo Assignment (Asignación de carga)** | Asociación de una cantidad de unidades de un lote a una orden de despacho, con información de peso y pallets. |
| **Cargo Validation (Validación de carga)** | Comprobación de que los identificadores de carga esperados coinciden con los identificadores registrados durante la revisión previa a la salida. |
| **Transport Vehicle (Vehículo de transporte)** | Unidad de transporte que puede asignarse a una orden para trasladar los productos. |
| **Driver (Conductor)** | Persona encargada de conducir la unidad de transporte asignada a la distribución. |
| **Delivery Destination (Destino de entrega)** | Lugar de entrega previsto para los productos asociados a una orden de despacho. |
| **Dispatch Priority (Prioridad de despacho)** | Clasificación que permite distinguir la urgencia de una orden de despacho: estándar, logística o urgente. |
| **Dispatch Status (Estado de despacho)** | Situación de una orden a lo largo de su ciclo de vida: programada, autorizada, en tránsito, entregada o cancelada. |
| **Route Traceability (Trazabilidad de ruta)** | Capacidad de consultar el seguimiento de un despacho desde su salida hasta el resultado de su entrega, mediante las posiciones y puntos de control registrados. |
| **Traceability Log (Registro de trazabilidad)** | Historial asociado a un despacho que registra su seguimiento, posición, tiempos y estado de la distribución. |
| **Route Checkpoint (Punto de control de ruta)** | Lugar previsto en el recorrido de un despacho, identificado por una secuencia y ubicación; su estado indica si fue alcanzado. |
| **Delivery Record (Registro de entrega)** | Registro del resultado de una entrega, sea confirmada o rechazada; incluye información del receptor o motivo de rechazo según corresponda. |
| **Proof of Delivery (Constancia de entrega)** | Evidencia que respalda la recepción de los productos en el destino. El modelo contempla una referencia de firma; esto no implica que exista una firma física o digital para cada entrega. |
| **Telemetry Device (Dispositivo de telemetría)** | Dispositivo asociado al seguimiento de una unidad de transporte, del que se espera recibir datos de ubicación y estado de conexión. En el alcance actual las lecturas utilizadas se simulan. |
| **Location Stream (Lectura de seguimiento)** | Registro de telemetría con posición geográfica, velocidad, temperatura y momento de captura, asociado a un dispositivo. El conjunto de lecturas permite seguir el recorrido. |
| **Disconnection Period (Periodo de desconexión)** | Intervalo durante el cual se registra una ausencia de comunicación de un dispositivo, delimitado por su inicio y, cuando corresponde, su final. |
| **Distribution Anomaly (Anomalía de distribución)** | Situación que se aparta de una condición operativa esperada durante el despacho o su seguimiento, y puede requerir atención. |
| **Alert Rule (Regla de alerta)** | Condición definida por un tipo de evento, un umbral y una severidad que permite identificar situaciones que requieren atención. |
| **Incident Record (Registro de incidencia)** | Registro de una situación anómala detectada, con su descripción, severidad, estado y datos de atención o resolución. |
| **Corrective Action (Acción correctiva)** | Medida documentada que realiza un responsable para atender una incidencia, identificando la acción y el momento de aplicación. |
| **Notification (Notificación)** | Aviso dirigido a un usuario para comunicar un evento relevante que requiere conocimiento o seguimiento. |
| **Inventory Record Accuracy (ERI / Exactitud de inventario)** | Indicador de coincidencia entre los lotes revisados y los lotes cuyas cantidades registradas coinciden con el conteo. |
| **On-Time In-Full (OTIF)** | Indicador de cumplimiento de entregas a tiempo y completas respecto de las condiciones previstas. |
| **Fill Rate (Tasa de cumplimiento de cantidad)** | Indicador que relaciona la cantidad entregada con la cantidad solicitada. |
| **Inventory Rotation (Rotación de inventario)** | Indicador de movimiento o renovación del inventario durante un periodo. |
| **Shrinkage Rate (Tasa de mermas)** | Indicador de pérdida de producto respecto del volumen de referencia definido para el periodo analizado. |
| **Logistics Report (Reporte logístico)** | Consolidación de información e indicadores de las operaciones para un periodo, utilizada para evaluar su desempeño. |
| **Warehouse Operator (Operario de almacén)** | Usuario encargado de realizar o apoyar las actividades de recepción, control de lotes, conciliación y preparación de cargas según sus permisos. |
| **Logistics Manager (Jefe de logística)** | Usuario responsable de supervisar las operaciones, coordinar despachos y revisar la trazabilidad, incidencias e indicadores según sus permisos. |
| **Administrator (Administrador)** | Usuario responsable de gestionar accesos y funciones administrativas de la plataforma según sus permisos. No constituye por sí mismo un tercer segmento de investigación. |
| **Subscription Plan (Plan de suscripción)** | Oferta comercial que establece las condiciones de acceso al servicio y su modalidad de cobro. |
| **Subscription (Suscripción)** | Relación comercial que vincula una cuenta y una empresa con un plan, un ciclo de facturación y un periodo de servicio. |
| **Payment (Pago)** | Registro de una operación de cobro relacionada con la suscripción y de su resultado. El flujo de demostración no acredita un cobro comercial real. |

Los términos Product Batch, Inventory Discrepancy, Inventory Reconciliation, Waste Record, Dispatch Order, Cargo Assignment, Route Checkpoint, Traceability Log, Delivery Record, Location Stream, Disconnection Period, Incident Record, Alert Rule y Corrective Action corresponden a conceptos explícitos en los modelos de negocio de BevTrace. Otros términos, como Distribution Hub o Proof of Delivery, describen conceptos del sector y no presuponen una funcionalidad independiente.

Referencias de implementación consultadas: [modelo de dominio de los Web Services](https://github.com/Codecraft-16692/BevTrace-BackEnd/tree/bf7e7f672f61e12c23baaf670e08f903d573a612/src/main/java) y [modelos de negocio de la Web Application](https://github.com/Codecraft-16692/BevTrace-FrontEnd/tree/afe88ec11cc610b7f7fda2962a8b5b0ef4e5ec19/src/app).
