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

Los siguientes supuestos representan las creencias iniciales del equipo sobre el modelo de negocio, sus resultados esperados, los segmentos objetivo, los beneficios para los usuarios y las funcionalidades de BevTrace. Se distinguen de los resultados de validación porque todavía requieren ser contrastados con evidencia.

<b>Business Assumptions</b>

- Creemos que las empresas embotelladoras y distribuidoras de bebidas valoran una plataforma que centralice la información de sus operaciones logísticas.
- Creemos que estas empresas considerarían contratar un servicio por suscripción si perciben beneficios operativos frente a las herramientas que utilizan actualmente.
- Creemos que el modelo SaaS puede facilitar el acceso al producto sin exigir a cada cliente desarrollar y mantener una solución propia.
- Creemos que la adaptación al flujo de trabajo de cada empresa, la capacitación y el costo de adopción son factores relevantes para la decisión de contratación.

<b>Business Outcome Assumptions</b>

- Creemos que una experiencia de inventario y despacho útil aumentará la activación de empresas que prueben la plataforma; se medirá por el porcentaje de cuentas de prueba que completen sus primeras operaciones.
- Creemos que la disponibilidad de información de trazabilidad y telemetría favorecerá el uso recurrente; se medirá por la proporción de cuentas activas que consulten sus despachos en periodos sucesivos.
- Creemos que una gestión de incidencias comprensible contribuirá a la retención de clientes; se medirá por la proporción de cuentas que mantengan su suscripción al finalizar el periodo contratado.
- Creemos que los indicadores operativos contribuirán a la conversión de interesados en clientes; se medirá por la proporción de cuentas de prueba que contraten un plan.

<b>User Assumptions</b>

- Creemos que los operarios y supervisores de almacén registran movimientos de productos, verifican existencias y participan en la preparación y validación de cargas.
- Creemos que los jefes y gerentes de logística coordinan los despachos, supervisan los recorridos y necesitan información sobre incidencias y entregas.
- Creemos que ambos segmentos utilizan herramientas digitales, pero pueden depender también de registros manuales y reportes de otros trabajadores.
- Creemos que la facilidad de aprendizaje, la claridad de los datos y la adaptación a las actividades cotidianas condicionan la adopción de una nueva herramienta.

<b>User Outcome and Benefit Assumptions</b>

- Creemos que los operarios y supervisores podrán identificar discrepancias entre las cantidades registradas y físicas con menor esfuerzo.
- Creemos que los jefes y gerentes podrán consultar y supervisar los despachos sin reconstruir su estado a partir de fuentes dispersas.
- Creemos que los responsables de logística podrán reconocer anomalías y consultar las lecturas asociadas a una operación con mayor facilidad.
- Creemos que los responsables de logística podrán interpretar los indicadores disponibles para evaluar el estado de sus operaciones.

<b>Feature Assumptions</b>

1. **Gestión de inventarios:** Creemos que registrar lotes, mermas y conciliaciones en un módulo centralizado facilitará el control de existencias.
2. **Gestión de despachos:** Creemos que programar, asignar y validar despachos en un mismo módulo facilitará su seguimiento y reducirá consultas dispersas.
3. **Trazabilidad de productos:** Creemos que un historial de recorridos, checkpoints y entregas permitirá consultar el estado de los despachos.
4. **Monitoreo mediante telemetría:** Creemos que la presentación de lecturas y estados de conectividad, utilizando datos simulados en el alcance académico, facilitará la identificación de eventos durante la distribución.
5. **Alertas e incidencias:** Creemos que la visualización de alertas, incidencias y acciones correctivas facilitará la identificación y atención de anomalías operativas.
6. **Dashboard de indicadores:** Creemos que un panel de indicadores de inventario, despachos y trazabilidad facilitará la interpretación del desempeño logístico.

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
