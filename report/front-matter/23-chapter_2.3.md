## 2.3. Needfinding

En esta sección se presentan los artefactos que resultan del análisis de las entrevistas realizadas a los dos segmentos objetivo: User Personas, User Task Matrix, User Journey Maps y Empathy Maps. Los artefactos se construyen uno sobre otro, ya que las fichas de User Persona son la base para identificar las tareas, el recorrido actual y lo que piensa y siente cada segmento.

### 2.3.1. User Personas

Las fichas de User Persona representan a cada segmento objetivo como un arquetipo construido a partir de las entrevistas. Para el segmento de Jefes y Gerentes de Logística se elaboró a José Pérez, un perfil analítico cuyo objetivo es cumplir el plan de abastecimiento, mantener el ERI por encima del 99 % y consolidar indicadores como OTIF y Fill Rate sin días de trabajo manual. Para el segmento de Operarios y Supervisores de Almacén se elaboró a María Paz, un perfil operativo que busca reducir los conteos y registros manuales y detectar a tiempo los daños o diferencias en la carga. En cada ficha se consideraron los objetivos, la motivación, las frustraciones, las habilidades y los dispositivos que usa cada persona, porque son las características que guían el resto de artefactos de esta sección. Las fichas se elaboraron en UXPressia.

#### Para el segmento de Jefes y Gerentes de Logística

<p align="center">
  <img src="../assets/Chapter2/Jose Peréz.png" alt="User Persona — José Pérez (Jefe de Logística)" width="100%">
</p>
<p align="center"><i>User Persona — José Pérez (Jefe de Logística)</i></p>

#### Para el segmento de Operarios y Supervisores de Almacén

<p align="center">
  <img src="../assets/Chapter2/María Paz.png" alt="User Persona — María Paz (Operaria de Almacén)" width="100%">
</p>
<p align="center"><i>User Persona — María Paz (Operaria de Almacén)</i></p>


### 2.3.2. User Task Matrix

El User Task Matrix presenta las tareas que realizan los User Persona para cumplir sus objetivos en su día a día, independientemente de si usan nuestro software o no. Se evalúa la frecuencia y la importancia de cada tarea para identificar dónde aportar valor.

#### 2.3.2.1. Segmento: Jefes y Gerentes de Logística

|Tarea (Task)|Jefe de Distribución (David)<br>Frecuencia|Jefe de Distribución (David)<br>Importancia|
|:----|:----:|:----:|
|Seguimiento de la orden de compra y recepción de materiales en SAP|Often|High|
|Registro de parámetros de carga (peso, altura, unidad de medida) al ingreso|Often|High|
|Verificación de guías de remisión, facturas y certificados de calidad|Often|High|
|Monitoreo del cumplimiento del plan de abastecimiento|Often|High|
|Seguimiento del indicador ERI (exactitud de inventario)|Often|High|
|Coordinación con proveedores ante retrasos o incumplimientos|Occasionally|High|
|Auditorías internas de inventario|Monthly|High|
|Consolidación de reportes de indicadores logísticos (OTIF, Fill Rate, etc.)|Monthly|Medium|

**Análisis del Task Matrix:** Se observa que las tareas *Seguimiento de la orden de compra*, *Registro de parámetros de carga* y *Monitoreo del cumplimiento del plan de abastecimiento* tienen una Importancia **High** y Frecuencia **Often**, lo cual confirma que estas tareas son el **Core** del negocio y deben ser priorizadas mediante automatización e integración con SAP. Además, la tarea *Coordinación con proveedores ante retrasos*, aunque es **Occasionally**, tiene una importancia **High**, validando la necesidad de mecanismos de alerta temprana ante desviaciones del plan. Por su parte, las *Auditorías internas* y la *Consolidación de reportes*, si bien son de frecuencia **Monthly**, concentran una carga operativa considerable (hasta dos días por consolidación), lo que las convierte en candidatas claras para automatización de reportería.

<br>

#### 2.3.2.2. Segmento: Operarios y Supervisores de Almacén

|Tarea (Task)|Operaria de Almacén (María)<br>Frecuencia|Operaria de Almacén (María)<br>Importancia|
|:----|:----:|:----:|
|Recepción y conteo de mercadería|Often|High|
|Registro de información de inventario tras el conteo|Often|High|
|Preparación de pedidos (picking)|Often|High|
|Verificación de la carga antes del despacho|Often|High|
|Validación manual de pallets contra la orden de despacho|Often|High|
|Detección de daños o discrepancias en la mercadería|Occasionally|High|
|Registro manual de salida de unidades de transporte|Often|Medium|
|Conciliación de información entre documentos en papel y sistema|Occasionally|Medium|

**Análisis del Task Matrix:** Las tareas de *Recepción y conteo de mercadería*, *Preparación de pedidos* y *Verificación de la carga* presentan Frecuencia **Often** e Importancia **High**, confirmando que constituyen el **Core operativo** del almacén y deben priorizarse mediante lectura masiva y automatización (ej. códigos de barras). La *Detección de daños o discrepancias*, aunque es **Occasionally**, mantiene una importancia **High**, evidenciando la necesidad de alertas automáticas que hoy no existen y que dependen únicamente de la revisión visual del personal. Asimismo, la *Conciliación entre papel y sistema* refleja un problema estructural: procesos no integrados que generan doble verificación y retrasos, siendo un punto clave a resolver con una plataforma digital unificada.

### 2.3.3. User Journey Mapping

Los User Journey Maps muestran en su versión As-Is el recorrido actual de cada User Persona, sin que exista BevTrace. El recorrido de José Pérez va desde el seguimiento de compras y la recepción en almacén hasta la supervisión del plan, la gestión de incidencias, las auditorías y reportes y la evaluación de la operación; su momento más bajo ocurre en la gestión de incidencias, cuando un proveedor o una unidad de transporte falla. El recorrido de María Paz pasa por la recepción de mercadería, el conteo y registro, la preparación de pedidos, la verificación y despacho, el manejo de incidencias y la adopción de una herramienta. Cada mapa está vinculado a la ficha de su User Persona en UXPressia e incluye por etapa los objetivos, el proceso, la experiencia, los KPI, los problemas y las oportunidades.

#### Para el segmento de Jefes y Gerentes de Logística

<p align="center">
  <img src="../assets/Chapter2/Customer journey - Jefes y Gerentes de Logistica.png" alt="Customer Journey — Jefes y Gerentes de Logística" width="100%">
</p>
<p align="center"><i>Customer Journey — Jefes y Gerentes de Logística</i></p>

#### Para el segmento de Operarios y Supervisores de Almacén

<p align="center">
  <img src="../assets/Chapter2/Customer journey - Operarios y Supervisores de Almacen.png" alt="Customer Journey — Operarios y Supervisores de Almacén" width="100%">
</p>
<p align="center"><i>Customer Journey — Operarios y Supervisores de Almacén</i></p>

### 2.3.4. Empathy Mapping

Los Empathy Maps se elaboraron en UXPressia colocando al centro a cada User Persona. Sobre esa base se registraron las observaciones del equipo para responder con quién se empatiza, qué necesita hacer, qué dice, qué ve, qué hace, qué escucha y qué piensa y siente. Finalmente se identificaron los pains y gains de cada segmento a partir de lo recogido en las entrevistas.

#### Para el segmento de Jefes y Gerentes de Logística

<p align="center">
  <img src="../assets/Chapter2/Empathy map Logistica.png" alt="Empathy Map — Jefes y Gerentes de Logística" width="100%">
</p>
<p align="center"><i>Empathy Map — Jefes y Gerentes de Logística</i></p>

#### Para el segmento de Operarios y Supervisores de Almacén

<p align="center">
  <img src="../assets/Chapter2/Empathy map Almacen.png" alt="Empathy Map — Operarios y Supervisores de Almacén" width="100%">
</p>
<p align="center"><i>Empathy Map — Operarios y Supervisores de Almacén</i></p>

