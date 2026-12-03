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

La matriz compara las actividades habituales de José Pérez (Jefe de Logística) y María Paz (Operaria de Almacén), los arquetipos de la sección 2.3.1. Se consideran tareas del proceso actual, antes de la incorporación de BevTrace, y se conserva la valoración cualitativa de frecuencia e importancia de las matrices previas. Las valoraciones no constituyen una medición estadística de frecuencia: representan la síntesis de los perfiles y entrevistas. El símbolo — indica que la tarea no se identificó como responsabilidad principal de ese arquetipo o que no se cuenta con una valoración suficiente. Often, Occasionally y Monthly indican frecuencia habitual, ocasional y mensual, respectivamente; High y Medium representan importancia alta y media.

<table>
  <thead>
    <tr><th rowspan="2">Tarea (Task)</th><th colspan="2">José Pérez — Jefe de Logística</th><th colspan="2">María Paz — Operaria de Almacén</th></tr>
    <tr><th>Frecuencia</th><th>Importancia</th><th>Frecuencia</th><th>Importancia</th></tr>
  </thead>
  <tbody>
    <tr><td>Dar seguimiento a órdenes de compra y recepción de materiales.</td><td>Often</td><td>High</td><td>—</td><td>—</td></tr>
    <tr><td>Recibir y contar la mercadería que ingresa al almacén.</td><td>—</td><td>—</td><td>Often</td><td>High</td></tr>
    <tr><td>Registrar los parámetros de la carga al ingreso (peso, altura y unidad de medida).</td><td>Often</td><td>High</td><td>—</td><td>—</td></tr>
    <tr><td>Registrar las cantidades de inventario después del conteo.</td><td>—</td><td>—</td><td>Often</td><td>High</td></tr>
    <tr><td>Verificar la documentación y la carga asociada a las operaciones.</td><td>Often</td><td>High</td><td>Often</td><td>High</td></tr>
    <tr><td>Supervisar el cumplimiento del plan de abastecimiento.</td><td>Often</td><td>High</td><td>—</td><td>—</td></tr>
    <tr><td>Preparar los pedidos (picking).</td><td>—</td><td>—</td><td>Often</td><td>High</td></tr>
    <tr><td>Validar las cantidades y pallets contra la orden de despacho.</td><td>—</td><td>—</td><td>Often</td><td>High</td></tr>
    <tr><td>Registrar la salida de las unidades de transporte.</td><td>—</td><td>—</td><td>Often</td><td>Medium</td></tr>
    <tr><td>Revisar el indicador de exactitud de inventario (ERI).</td><td>Often</td><td>High</td><td>—</td><td>—</td></tr>
    <tr><td>Atender o comunicar incidencias y desviaciones de la operación.</td><td>Occasionally</td><td>High</td><td>Occasionally</td><td>High</td></tr>
    <tr><td>Contrastar los registros con las existencias físicas y revisar diferencias.</td><td>Monthly</td><td>High</td><td>Occasionally</td><td>Medium</td></tr>
    <tr><td>Consolidar reportes de indicadores logísticos (OTIF, Fill Rate y otros).</td><td>Monthly</td><td>Medium</td><td>—</td><td>—</td></tr>
  </tbody>
</table>

**Análisis comparativo.** Ambos arquetipos participan en la verificación de la información de la carga, el tratamiento de incidencias y el control de diferencias de inventario, pero con responsabilidades distintas. José supervisa el cumplimiento del plan, coordina acciones ante desviaciones y revisa los indicadores; María realiza el conteo, registra cantidades, prepara pedidos y contrasta la carga con la orden. La diferencia explica por qué el primero necesita información consolidada para decidir y la segunda requiere flujos de registro simples y verificaciones oportunas. Las tareas frecuentes y de alta importancia del almacén se relacionan con las historias US01, US02, US04, US07, US31, US32 y US33; las actividades de supervisión y respuesta a desviaciones se relacionan con US05, US09, US14, US16 y US17. Las tareas de conciliación y reporte se mantienen en la matriz aunque su frecuencia sea menor, por su influencia en la exactitud de inventario y las decisiones de distribución. Las referencias a historias describen la respuesta propuesta por BevTrace; no convierten las tareas actuales en opciones de la interfaz ni demuestran una mejora medida.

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

