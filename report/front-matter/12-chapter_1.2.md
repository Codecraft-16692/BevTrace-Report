## 1.2. Solution Profile
### 1.2.1. Antecedentes y problemática

Las empresas embotelladoras y distribuidoras de bebidas deben controlar el ingreso y la salida de productos, mantener la correspondencia entre el inventario físico y sus registros, preparar despachos y supervisar el traslado de la mercadería. En las entrevistas exploratorias registradas en la sección 2.2 se identificaron dificultades asociadas a la combinación de registros manuales, hojas de cálculo y sistemas de información que no siempre se encuentran integrados.

Para comprender la problemática se aplica la técnica 5W+2H:

*   **What (¿Qué?):** Discrepancias entre el inventario físico y registrado, demoras en la preparación y validación de despachos, y dificultades para consultar información consolidada sobre el estado de la carga durante la distribución.
*   **Why (¿Por qué?):** La información puede quedar distribuida entre registros físicos, hojas de cálculo, sistemas ERP y reportes de transportistas. La transcripción manual, la coordinación entre responsables y la detección tardía de incidencias dificultan el seguimiento de las operaciones.
*   **Who (¿Quién?):** Jefes y gerentes de logística, operarios y supervisores de almacén de empresas embotelladoras y distribuidoras de bebidas. Las empresas pueden verse afectadas por errores de inventario, retrasos y costos operativos.
*   **When (¿Cuándo?):** Durante la recepción de productos, el control de inventario, la preparación de pedidos, la validación de la carga, la salida de vehículos y el seguimiento de las entregas.
*   **Where (¿Dónde?):** En almacenes y centros de distribución, así como durante los recorridos de transporte hasta los destinos de entrega.
*   **How (¿Cómo?):** El personal registra cantidades, verifica físicamente los productos y contrasta la información con la documentación del despacho. Cuando los datos deben copiarse o consultarse en varias herramientas, se incrementa el esfuerzo requerido para identificar diferencias y reconstruir el historial de una operación.
*   **How much (¿Cuánto?):** Según los registros de la sección 2.2.2, un responsable logístico reportó entre dos y tres discrepancias mensuales y entre dos y tres días hábiles para consolidar sus reportes. Dos supervisoras de almacén señalaron que registrar la salida de una unidad puede tomar entre 10 y 20 minutos y entre 20 y 30 minutos, respectivamente. Estas cifras corresponden a experiencias individuales de la muestra exploratoria y no representan una estimación de pérdidas de toda la industria.

**Objetivos de la solución**

- Centralizar los registros de inventario por lote, movimientos, mermas y conciliaciones.
- Facilitar la programación, asignación, validación y seguimiento de despachos.
- Proporcionar información sobre el recorrido y estado de las entregas mediante registros de trazabilidad y telemetría.
- Facilitar la identificación y gestión de incidencias, así como la consulta de indicadores logísticos.
- Ofrecer una experiencia web adaptable a las necesidades de los segmentos objetivo.

**Alcance y restricciones**

El alcance comprende una Landing Page, una aplicación web y servicios RESTful para la gestión logística de bebidas, con funcionalidades de inventario, despachos, trazabilidad, telemetría, incidencias, analítica y gestión de acceso y suscripciones. La validación de las funcionalidades se realiza mediante escenarios de prueba y la participación de usuarios de los segmentos objetivo.

La telemetría del alcance académico utiliza datos simulados, de acuerdo con la sección 4.6. La instalación y calibración de sensores físicos, antenas RFID y otros dispositivos de campo, así como la medición de ahorros económicos en una operación comercial sostenida, no se consideran resultados demostrados por el proyecto. La integración con sistemas de terceros y el alcance de cada servicio se deben sustentar mediante las evidencias de implementación correspondientes.

### 1.2.2. Lean UX Process

#### 1.2.2.1. Lean UX Problem Statements

<b>Problem Statement</b>

El estado actual de la gestión logística en las empresas embotelladoras y distribuidoras de bebidas se apoya en registros físicos, hojas de cálculo y sistemas de información utilizados por los jefes y gerentes de logística, y por los operarios y supervisores de almacén. Según las entrevistas exploratorias, estas actividades pueden requerir verificaciones repetitivas y la consulta de información en diferentes fuentes.

La brecha identificada en los flujos estudiados es la dificultad para disponer de información consolidada que permita relacionar el inventario por lote, los despachos, la trazabilidad y las incidencias sin reconstruir manualmente los registros de cada operación.

BevTrace abordará esta brecha mediante una plataforma web SaaS que centralice los registros operativos, facilite la validación de despachos y presente información de trazabilidad, telemetría e indicadores logísticos para apoyar las decisiones de los usuarios.

Nuestro enfoque inicial estará dirigido a los jefes y gerentes de logística, así como a los operarios y supervisores de almacén de empresas embotelladoras y distribuidoras de bebidas en envases PET no retornables.

Consideraremos exitosa la propuesta cuando, durante las pruebas de validación, al menos el 70 % de los participantes de cada segmento complete sin ayuda los escenarios de control de inventario o gestión de despachos que correspondan a su rol, y al menos el 80 % de los participantes asignados a escenarios de trazabilidad o incidencias pueda identificar correctamente el estado de un despacho o la alerta presentada. Estos porcentajes son metas propuestas de validación, no resultados obtenidos.

#### 1.2.2.2. Lean UX Assumptions

Los siguientes supuestos representan las creencias iniciales del equipo respecto al negocio, los resultados esperados, los usuarios, los beneficios y las funcionalidades que conformarán la solución BevTrace.

<b>Business Assumptions</b>

- Creemos que las empresas embotelladoras y distribuidoras de bebidas están dispuestas a adoptar soluciones SaaS para digitalizar y optimizar sus procesos logísticos.
- Creemos que reducir las mermas y mejorar el control de los despachos representa un beneficio económico relevante para las empresas del sector.
- Creemos que un modelo SaaS puede resultar viable para empresas que buscan digitalizar sus operaciones sin asumir el desarrollo y mantenimiento de una solución tecnológica propia.
- Creemos que la integración de tecnologías IoT puede representar un elemento diferenciador frente a soluciones que únicamente permiten administrar inventarios y operaciones de manera tradicional.

<b>Business Outcome Assumptions</b>
- Creemos que BevTrace permitirá reducir las discrepancias entre el inventario registrado y el inventario real.
- Creemos que BevTrace permitirá reducir las pérdidas de productos asociadas a mermas durante el proceso de distribución.
- Creemos que BevTrace permitirá mejorar la eficiencia de la gestión de despachos.
- Creemos que disponer de información actualizada permitirá mejorar la toma de decisiones relacionadas con las operaciones logísticas.

<b>User Assumptions</b>
- Creemos que los responsables de almacén necesitan consultar y actualizar información relacionada con el inventario de productos.
- Creemos que los responsables de logística necesitan registrar, gestionar y supervisar los despachos realizados por la empresa.
- Creemos que los responsables de distribución necesitan conocer el estado y recorrido de los productos durante su traslado.
- Creemos que los responsables de operaciones necesitan consultar información consolidada sobre el desempeño de las operaciones logísticas.

<b>User Outcome and Benefit Assumptions</b>
- Creemos que los responsables de almacén podrán identificar con mayor rapidez las diferencias entre el inventario registrado y el inventario disponible.
- Creemos que los responsables de logística podrán gestionar y supervisar los despachos de manera más eficiente al disponer de información centralizada y actualizada.
- Creemos que los responsables de distribución podrán conocer el estado y recorrido de los productos durante el proceso de traslado.
- Creemos que los responsables de operaciones podrán tomar decisiones más oportunas al disponer de información confiable sobre inventarios, despachos y distribución.

<b>Feature Assumptions</b>

1. <b>Gestión de inventarios</b>
<br>Creemos que un módulo digital para registrar, consultar y actualizar el inventario permitirá a los responsables de almacén mantener un control más preciso de los productos disponibles.</br>
2. <b>Gestión de despachos</b>
<br>Creemos que un módulo centralizado para registrar, asignar y supervisar los despachos permitirá a los responsables de logística mejorar el control de las operaciones de distribución.</br>
3. <b>Trazabilidad de productos</b>
<br>Creemos que una funcionalidad de trazabilidad permitirá a los responsables de distribución consultar el recorrido y estado de los productos desde el almacén hasta su destino.</br>
4. <b>Monitoreo mediante IoT</b>
<br>Creemos que la integración con dispositivos IoT permitirá obtener información de telemetría en tiempo real sobre los productos durante su distribución.</br>
5. <b>Alertas de incidencias</b>
<br>Creemos que un sistema automatizado de alertas permitirá identificar oportunamente eventos o inconsistencias que puedan afectar el inventario o la distribución de los productos.</br>
6. <b>Dashboard de indicadores</b>
<br>Creemos que un dashboard con indicadores logísticos permitirá a los responsables de operaciones visualizar información consolidada sobre inventarios, despachos y trazabilidad para apoyar la toma de decisiones.</br>

#### 1.2.2.3. Lean UX Hypothesis Statements
- <b>Hipótesis 1:</b> Creemos que lograremos reducir las discrepancias de inventario si los responsables de almacén obtienen mayor precisión y visibilidad sobre los productos disponibles mediante un módulo centralizado de gestión de inventarios. Sabremos que esto es cierto cuando al menos el 70% de los responsables de almacén que utilicen la solución reporten una reducción de las diferencias entre el inventario registrado y el inventario real durante el periodo de validación.
- <b>Hipótesis 2:</b> Creemos que lograremos mejorar la eficiencia de los despachos si los responsables de logística obtienen mayor control y visibilidad sobre las operaciones de distribución mediante un módulo centralizado de gestión de despachos. Sabremos que esto es cierto cuando al menos el 70% de los responsables de logística que utilicen la solución reporten una mejora en el seguimiento y gestión de los despachos durante el periodo de validación.
- <b>Hipótesis 3:</b> Creemos que lograremos incrementar la visibilidad de los productos durante el proceso de distribución si los responsables de distribución obtienen acceso al estado y recorrido de los productos mediante una funcionalidad de trazabilidad. Sabremos que esto es cierto cuando al menos el 80% de los responsables de distribución puedan consultar correctamente el estado y recorrido de los productos durante las pruebas de validación.
- <b>Hipótesis 4:</b> Creemos que lograremos detectar oportunamente eventos ocurridos durante la distribución si los responsables de logística y distribución obtienen información operativa en tiempo real mediante la integración de dispositivos IoT. Sabremos que esto es cierto cuando al menos el 80% de los eventos generados durante las pruebas sean detectados y visualizados correctamente por los usuarios responsables.
- <b>Hipótesis 5:</b> Creemos que lograremos reducir las incidencias de inventario y distribución no detectadas oportunamente si los responsables de almacén y logística reciben información sobre eventos relevantes mediante un sistema automatizado de alertas. Sabremos que esto es cierto cuando al menos el 80% de las alertas generadas durante las pruebas sean recibidas y reconocidas correctamente por los usuarios responsables.
- <b>Hipótesis 6:</b> Creemos que lograremos mejorar la toma de decisiones logísticas si los responsables de operaciones obtienen una visión consolidada de los indicadores de inventario, despachos y trazabilidad mediante un dashboard de indicadores. Sabremos que esto es cierto cuando al menos el 80% de los responsables de operaciones puedan identificar correctamente los principales indicadores y utilizarlos para analizar situaciones relacionadas con inventarios y despachos durante las pruebas de validación.

#### 1.2.2.4. Lean UX Canvas

<p align="center">
  <img src="../assets/Chapter1/LeanUXCanvas-BevTrace.png" alt="Lean UX Canvas — BevTrace" width="100%">
</p>
<p align="center"><i>Lean UX Canvas — BevTrace</i></p>
