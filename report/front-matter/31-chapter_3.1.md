# Capítulo III: Requirements Specification

En este capítulo se especifican los requisitos de BevTrace a partir del análisis de las entrevistas y de los artefactos de Needfinding. Se presentan las User Stories, Technical Stories y Epics con sus criterios de aceptación, el Impact Mapping que relaciona las metas de negocio con los User Personas y el Product Backlog estimado y priorizado.

## 3.1. User Stories.

En esta sección se presenta en un solo cuadro el conjunto de 10 Epics, 50 User Stories y 12 Technical Stories de BevTrace. Las User Stories se redactan desde el rol de cada segmento y, para la Landing Page, desde el rol de visitante. Las Technical Stories se redactan con el rol Developer y describen los escenarios de request y response del RESTful API. Cada historia incluye sus criterios de aceptación en formato Gherkin y el Epic con el que se relaciona.

<br>

<table border="1" style="border-collapse:collapse; width:100%; table-layout:fixed;">
<tr>
  <th style="width:15%;">Epic /<br> Story/<br>ID</th>
  <th style="width:15%;">Título</th>
  <th style="width:35%;">Descripción</th>
  <th style="width:25%;">Criterios de Aceptación</th>
  <th style="width:10%;">Relacionado con<br>(Epic ID)</th>
</tr>
<tr>
  <td>EP01</td>
  <td>Gestión de Lotes e Inventario</td>
  <td>
    <b>Como</b> Operario de Almacén o Jefe de Distribución,
    <p><b>deseo</b> registrar, actualizar y conciliar el inventario de lotes de producto de forma automática,</p>
    <p><b>para</b> mantener la exactitud del inventario (ERI) y reducir los errores del conteo manual.</p>
  </td>
  <td>-</td>
  <td>-</td>
</tr>
<tr>
  <td>EP02</td>
  <td>Gestión de Despachos</td>
  <td>
    <b>Como</b> Jefe de Distribución u Operario de Almacén,
    <p><b>deseo</b> programar, autorizar y validar un despacho antes de su salida,</p>
    <p><b>para</b> asegurar que la carga coincida con la orden antes de que el transporte abandone el almacén.</p>
  </td>
  <td>-</td>
  <td>-</td>
</tr>
<tr>
  <td>EP03</td>
  <td>Trazabilidad de Ruta</td>
  <td>
    <b>Como</b> Jefe de Distribución,
    <p><b>deseo</b> dar seguimiento en tiempo real a la ubicación y estado de un lote en tránsito,</p>
    <p><b>para</b> confirmar su entrega sin depender de llamadas telefónicas con el transportista.</p>
  </td>
  <td>-</td>
  <td>-</td>
</tr>
<tr>
  <td>EP04</td>
  <td>Monitoreo IoT y Telemetría</td>
  <td>
    <b>Como</b> Developer,
    <p><b>deseo</b> vincular dispositivos IoT a los lotes de producto y capturar su telemetría (temperatura, ubicación, estado de conexión),</p>
    <p><b>para</b> proveer datos objetivos que alimenten la trazabilidad y la detección de anomalías.</p>
  </td>
  <td>-</td>
  <td>-</td>
</tr>
<tr>
  <td>EP05</td>
  <td>Gestión de Incidencias</td>
  <td>
    <b>Como</b> Operario de Almacén o Jefe de Distribución,
    <p><b>deseo</b> que el sistema detecte y notifique automáticamente anomalías en la distribución,</p>
    <p><b>para</b> reaccionar antes de que el problema se descubra recién en la etapa de entrega.</p>
  </td>
  <td>-</td>
  <td>-</td>
</tr>
<tr>
  <td>EP06</td>
  <td>Reportería e Indicadores Operativos</td>
  <td>
    <b>Como</b> Jefe de Distribución,
    <p><b>deseo</b> consolidar automáticamente los indicadores logísticos (OTIF, Fill Rate, ERI, rotación de inventario),</p>
    <p><b>para</b> presentarlos a la alta dirección sin invertir días en su elaboración manual.</p>
  </td>
  <td>-</td>
  <td>-</td>
</tr>
<tr>
  <td>EP07</td>
  <td>Sitio Web Estático (Landing Page)</td>
  <td>
    <b>Como</b> visitante,
    <p><b>deseo</b> conocer la propuesta de valor de BevTrace y sus beneficios para mi segmento,</p>
    <p><b>para</b> evaluar si es la solución adecuada para mi operación antes de contactar al equipo comercial.</p>
  </td>
  <td>-</td>
  <td>-</td>
</tr>

<tr>
  <td>EP08</td>
  <td>Seguridad y Gestión de Accesos (IAM)</td>
  <td>
    <b>Como</b> usuario de BevTrace,
    <p><b>deseo</b> autenticarme de forma segura y que el sistema administre mi cuenta y rol,</p>
    <p><b>para</b> que cada persona acceda únicamente a las funciones de su perfil.</p>
  </td>
  <td>-</td>
  <td>-</td>
</tr>
<tr>
  <td>EP09</td>
  <td>Gestión de Suscripciones y Pagos</td>
  <td>
    <b>Como</b> Administrador,
    <p><b>deseo</b> gestionar el ciclo de vida de las suscripciones de BevTrace con pago simulado,</p>
    <p><b>para</b> controlar el acceso comercial a la plataforma y mantener el registro de facturación.</p>
  </td>
  <td>-</td>
  <td>-</td>
</tr>
<tr>
  <td>EP10</td>
  <td>Panel Operativo y Experiencia de Uso</td>
  <td>
    <b>Como</b> usuario de BevTrace,
    <p><b>deseo</b> contar con un panel que consolide la operación y una interfaz en mi idioma,</p>
    <p><b>para</b> iniciar cada jornada con una visión general y usar la plataforma en mi preferencia de idioma.</p>
  </td>
  <td>-</td>
  <td>-</td>
</tr>
<tr>
  <td>US01</td>
  <td>Registro automático de ingreso de lote</td>
  <td>
    <b>Como</b> Operario de Almacén,<br>
    <b>deseo</b> registrar el ingreso de un lote escaneando su código,<br>
    <b>para</b> actualizar el inventario sin digitación manual.
  </td>
  <td>
    <b>Escenario 1: Registro exitoso de lote</b><br>
    <b>Dado</b> que un lote de producto llega al centro de acopio con un código válido,<br>
    <b>Cuando</b> el operario escanea el código del lote,<br>
    <b>Entonces</b> el sistema registra el ingreso y actualiza el inventario disponible.<br><br>
    <b>Escenario 2: Código de lote inválido</b><br>
    <b>Dado</b> que el código escaneado no corresponde a un lote registrado,<br>
    <b>Cuando</b> el operario intenta registrar el ingreso,<br>
    <b>Entonces</b> el sistema rechaza el registro y solicita verificación manual.
  <br><br><strong>Alcance de implementación TB2:</strong> Recepci&#243;n de lote mediante el c&#243;digo de un lote esperado; la actualizaci&#243;n del stock se realiza al confirmar su recepci&#243;n. No requiere afirmar la instalaci&#243;n de un lector f&#237;sico.</td>
  <td>EP01</td>
</tr>
<tr>
  <td>US02</td>
  <td>Alerta de discrepancia de inventario</td>
  <td>
    <b>Como</b> Jefe de Distribución,<br>
    <b>deseo</b> recibir una alerta cuando se detecte una discrepancia de inventario,<br>
    <b>para</b> investigarla antes del cierre del turno.
  </td>
  <td>
    <b>Escenario 1: Discrepancia detectada</b><br>
    <b>Dado</b> que el inventario físico conciliado no coincide con el inventario registrado en el sistema,<br>
    <b>Cuando</b> se ejecuta la conciliación diaria,<br>
    <b>Entonces</b> el sistema genera una alerta de discrepancia dirigida al Jefe de Distribución.<br><br>
    <b>Escenario 2: Sin discrepancias</b><br>
    <b>Dado</b> que el inventario físico coincide con el inventario registrado,<br>
    <b>Cuando</b> se ejecuta la conciliación diaria,<br>
    <b>Entonces</b> el sistema marca el inventario como conciliado sin generar alertas.
  <br><br><strong>Alcance de implementación TB2:</strong> La conciliaci&#243;n registra diferencias abiertas por lote; la confirmaci&#243;n se realiza cuando las diferencias fueron atendidas. No equivale a una conciliaci&#243;n autom&#225;tica diaria.</td>
  <td>EP01</td>
</tr>
<tr>
  <td>US03</td>
  <td>Registro de mermas de producto</td>
  <td>
    <b>Como</b> Operario de Almacén,<br>
    <b>deseo</b> registrar el desperdicio o merma de un producto dañado,<br>
    <b>para</b> mantener el inventario actualizado con la cantidad real disponible.
  </td>
  <td>
    <b>Escenario 1: Registro de merma exitoso</b><br>
    <b>Dado</b> que un producto presenta daño visible durante la manipulación,<br>
    <b>Cuando</b> el operario registra la merma indicando el motivo,<br>
    <b>Entonces</b> el sistema descuenta la cantidad del inventario disponible y guarda el motivo registrado.<br><br>
    <b>Escenario 2: Registro sin motivo especificado</b><br>
    <b>Dado</b> que el operario intenta registrar una merma sin indicar el motivo,<br>
    <b>Cuando</b> se envía el registro,<br>
    <b>Entonces</b> el sistema rechaza el registro y solicita completar el motivo de la merma.
  </td>
  <td>EP01</td>
</tr>
<tr>
  <td>US04</td>
  <td>Conciliación de inventario físico</td>
  <td>
    <b>Como</b> Jefe de Distribución,<br>
    <b>deseo</b> confirmar la conciliación del inventario físico frente al inventario registrado en el sistema,<br>
    <b>para</b> cerrar el ciclo de auditoría diaria sin discrepancias pendientes.
  </td>
  <td>
    <b>Escenario 1: Conciliación conforme</b><br>
    <b>Dado</b> que el conteo físico registrado coincide con el inventario del sistema,<br>
    <b>Cuando</b> el Jefe de Distribución confirma la conciliación,<br>
    <b>Entonces</b> el sistema marca el periodo como conciliado y actualiza el indicador ERI.<br><br>
    <b>Escenario 2: Conciliación con diferencias pendientes</b><br>
    <b>Dado</b> que existen discrepancias sin resolver al momento de conciliar,<br>
    <b>Cuando</b> el Jefe de Distribución intenta confirmar la conciliación,<br>
    <b>Entonces</b> el sistema impide el cierre y lista las discrepancias pendientes de resolución.
  </td>
  <td>EP01</td>
</tr>
<tr>
  <td>US05</td>
  <td>Programación de un despacho</td>
  <td>
    <b>Como</b> Jefe de Distribución,<br>
    <b>deseo</b> programar un despacho indicando los lotes y el destino,<br>
    <b>para</b> planificar la salida de mercadería con anticipación.
  </td>
  <td>
    <b>Escenario 1: Programación exitosa</b><br>
    <b>Dado</b> que los lotes seleccionados están disponibles en inventario,<br>
    <b>Cuando</b> el Jefe de Distribución programa el despacho con un destino y fecha,<br>
    <b>Entonces</b> el sistema crea el despacho en estado programado.<br><br>
    <b>Escenario 2: Lote no disponible</b><br>
    <b>Dado</b> que uno de los lotes seleccionados no cuenta con stock suficiente,<br>
    <b>Cuando</b> se intenta programar el despacho,<br>
    <b>Entonces</b> el sistema rechaza la programación e indica el lote con stock insuficiente.
  </td>
  <td>EP02</td>
</tr>
<tr>
  <td>US06</td>
  <td>Asignación de vehículo a despacho</td>
  <td>
    <b>Como</b> Jefe de Distribución,<br>
    <b>deseo</b> asignar un vehículo de transporte a un despacho programado,<br>
    <b>para</b> autorizar la salida de la mercadería.
  </td>
  <td>
    <b>Escenario 1: Asignación exitosa</b><br>
    <b>Dado</b> que existe un despacho programado y un vehículo disponible,<br>
    <b>Cuando</b> el Jefe de Distribución asigna el vehículo al despacho,<br>
    <b>Entonces</b> el sistema autoriza el despacho y notifica al equipo de almacén.<br><br>
    <b>Escenario 2: Vehículo no disponible</b><br>
    <b>Dado</b> que el vehículo seleccionado ya está asignado a otro despacho,<br>
    <b>Cuando</b> el Jefe de Distribución intenta asignarlo,<br>
    <b>Entonces</b> el sistema rechaza la asignación e indica que el vehículo no está disponible.
  <br><br><strong>Alcance de implementación TB2:</strong> Asignaci&#243;n de veh&#237;culo y autorizaci&#243;n de orden; la notificaci&#243;n al almac&#233;n es una condici&#243;n de negocio que debe comprobarse de forma separada.</td>
  <td>EP02</td>
</tr>
<tr>
  <td>US07</td>
  <td>Validación masiva de pallets antes del despacho</td>
  <td>
    <b>Como</b> Operario de Almacén,<br>
    <b>deseo</b> validar mediante lectura masiva que los pallets cargados coincidan con la orden de despacho,<br>
    <b>para</b> evitar errores antes de la salida del transporte.
  </td>
  <td>
    <b>Escenario 1: Carga coincide con la orden</b><br>
    <b>Dado</b> que los pallets cargados fueron leídos mediante el lector masivo,<br>
    <b>Cuando</b> el sistema compara la lectura contra la orden de despacho,<br>
    <b>Entonces</b> el sistema registra la carga como validada y permite continuar con el registro de salida cuando el despacho está autorizado.<br><br>
    <b>Escenario 2: Discrepancia entre carga y orden</b><br>
    <b>Dado</b> que la lectura masiva detecta un pallet no incluido en la orden,<br>
    <b>Cuando</b> el sistema realiza la comparación,<br>
    <b>Entonces</b> el sistema bloquea la salida y notifica la discrepancia al operario.
  <br><br><strong>Alcance de implementación TB2:</strong> Validaci&#243;n por comparaci&#243;n de identificadores esperados y registrados; la salida es una acci&#243;n posterior que exige autorizaci&#243;n y carga validada.</td>
  <td>EP02</td>
</tr>
<tr>
  <td>US08</td>
  <td>Registro de salida de un despacho</td>
  <td>
    <b>Como</b> Operario de Almacén,<br>
    <b>deseo</b> registrar la salida del transporte una vez autorizado el despacho,<br>
    <b>para</b> dejar constancia del inicio del trayecto.
  </td>
  <td>
    <b>Escenario 1: Registro de salida exitoso</b><br>
    <b>Dado</b> que el despacho fue autorizado y la carga validada,<br>
    <b>Cuando</b> el operario registra la salida del transporte,<br>
    <b>Entonces</b> el sistema marca el despacho como en tránsito y registra la hora de salida.<br><br>
    <b>Escenario 2: Intento de salida sin autorización</b><br>
    <b>Dado</b> que el despacho no cuenta con autorización previa,<br>
    <b>Cuando</b> el operario intenta registrar la salida,<br>
    <b>Entonces</b> el sistema impide el registro e indica que el despacho no está autorizado.
  </td>
  <td>EP02</td>
</tr>
<tr>
  <td>US09</td>
  <td>Seguimiento en tiempo real de un lote en tránsito</td>
  <td>
    <b>Como</b> Jefe de Distribución,<br>
    <b>deseo</b> visualizar la ubicación en tiempo real de un lote en tránsito,<br>
    <b>para</b> dar seguimiento a la entrega sin depender de llamadas telefónicas.
  </td>
  <td>
    <b>Escenario 1: Lote con señal activa</b><br>
    <b>Dado</b> que un lote en tránsito cuenta con un dispositivo IoT conectado,<br>
    <b>Cuando</b> el Jefe de Distribución consulta el estado del lote,<br>
    <b>Entonces</b> el sistema muestra la ubicación y el estado actualizados.<br><br>
    <b>Escenario 2: Pérdida de conectividad del dispositivo</b><br>
    <b>Dado</b> que el dispositivo IoT del lote pierde conectividad,<br>
    <b>Cuando</b> el sistema detecta la pérdida de señal,<br>
    <b>Entonces</b> el sistema marca la última ubicación conocida y notifica la pérdida de conectividad.
  <br><br><strong>Alcance de implementación TB2:</strong> Seguimiento del despacho por TraceabilityLog y lecturas de dispositivo asociado; los datos de demostraci&#243;n son simulados.</td>
  <td>EP03</td>
</tr>
<tr>
  <td>US10</td>
  <td>Registro de checkpoint en ruta</td>
  <td>
    <b>Como</b> Jefe de Distribución,<br>
    <b>deseo</b> que el sistema registre automáticamente cuando un lote alcanza un checkpoint de ruta,<br>
    <b>para</b> conocer su avance sin depender de reportes manuales.
  </td>
  <td>
    <b>Escenario 1: Checkpoint alcanzado</b><br>
    <b>Dado</b> que un lote en tránsito ingresa al radio de un checkpoint definido,<br>
    <b>Cuando</b> el sistema detecta la posición del dispositivo IoT,<br>
    <b>Entonces</b> el sistema registra el checkpoint alcanzado con fecha y hora.<br><br>
    <b>Escenario 2: Checkpoint omitido</b><br>
    <b>Dado</b> que un lote pasa de un checkpoint a otro sin registrar el intermedio,<br>
    <b>Cuando</b> el sistema detecta el salto en la secuencia,<br>
    <b>Entonces</b> el sistema marca el checkpoint como omitido y genera una observación en la trazabilidad.
  <br><br><strong>Alcance de implementación TB2:</strong> El expediente contiene checkpoints con secuencia, estado y fecha; el estado omitido y sus condiciones deben verificarse con lecturas de prueba.</td>
  <td>EP03</td>
</tr>
<tr>
  <td>US11</td>
  <td>Finalización de la trazabilidad de un lote</td>
  <td>
    <b>Como</b> Jefe de Distribución,<br>
    <b>deseo</b> que la trazabilidad del lote se finalice automáticamente al confirmarse la entrega,<br>
    <b>para</b> contar con el expediente completo del lote sin gestión manual adicional.
  </td>
  <td>
    <b>Escenario 1: Entrega confirmada en destino</b><br>
    <b>Dado</b> que el lote alcanza el checkpoint final de destino,<br>
    <b>Cuando</b> el sistema registra la llegada,<br>
    <b>Entonces</b> el sistema finaliza la trazabilidad del lote y consolida el expediente.<br><br>
    <b>Escenario 2: Entrega rechazada</b><br>
    <b>Dado</b> que el cliente rechaza la entrega en destino,<br>
    <b>Cuando</b> el operario registra el rechazo,<br>
    <b>Entonces</b> el sistema mantiene el lote en estado abierto y registra el motivo del rechazo.
  <br><br><strong>Alcance de implementación TB2:</strong> El registro de entrega confirma o rechaza la entrega con el receptor o motivo. El rechazo no equivale a una entrega completada; el estado del expediente se determina por la operaci&#243;n de rechazo.</td>
  <td>EP03</td>
</tr>
<tr>
  <td>US12</td>
  <td>Visualización de estado de conectividad de dispositivos</td>
  <td>
    <b>Como</b> Jefe de Distribución,<br>
    <b>deseo</b> visualizar qué dispositivos IoT están conectados o han perdido señal,<br>
    <b>para</b> actuar antes de perder visibilidad de un lote en tránsito.
  </td>
  <td>
    <b>Escenario 1: Dispositivos con estado visible</b><br>
    <b>Dado</b> que existen dispositivos IoT vinculados a lotes activos,<br>
    <b>Cuando</b> el Jefe de Distribución consulta el panel de conectividad,<br>
    <b>Entonces</b> el sistema muestra el estado (conectado / desconectado) de cada dispositivo.<br><br>
    <b>Escenario 2: Dispositivo sin reportar señal por un periodo prolongado</b><br>
    <b>Dado</b> que un dispositivo no reporta señal por más de 30 minutos,<br>
    <b>Cuando</b> el sistema evalúa el estado de conectividad,<br>
    <b>Entonces</b> el sistema resalta el dispositivo como crítico dentro del panel.
  </td>
  <td>EP04</td>
</tr>
<tr>
  <td>US13</td>
  <td>Notificación de reconexión de dispositivo</td>
  <td>
    <b>Como</b> Operario de Almacén,<br>
    <b>deseo</b> que el sistema notifique cuando un dispositivo recupera la conectividad,<br>
    <b>para</b> confirmar que el monitoreo del lote continúa con normalidad.
  </td>
  <td>
    <b>Escenario 1: Reconexión exitosa</b><br>
    <b>Dado</b> que un dispositivo IoT que había perdido señal vuelve a transmitir datos,<br>
    <b>Cuando</b> el sistema detecta la reconexión,<br>
    <b>Entonces</b> el sistema notifica al operario y reanuda el monitoreo del lote.<br><br>
    <b>Escenario 2: Reconexión con datos incompletos</b><br>
    <b>Dado</b> que el dispositivo se reconecta pero reporta datos incompletos,<br>
    <b>Cuando</b> el sistema valida la telemetría recibida,<br>
    <b>Entonces</b> el sistema marca el periodo de desconexión como información no disponible.
  <br><br><strong>Alcance de implementación TB2:</strong> LocationStreamCommandService recibe lecturas y el monitor registra conectividad; comprobar el aviso y el tratamiento de los periodos de desconexi&#243;n por separado.</td>
  <td>EP04</td>
</tr>
<tr>
  <td>US14</td>
  <td>Detección de anomalía en la distribución</td>
  <td>
    <b>Como</b> Operario de Almacén,<br>
    <b>deseo</b> que el sistema genere una alerta automática cuando detecte una anomalía en la carga o en ruta,<br>
    <b>para</b> reportarla de inmediato sin depender de una revisión visual.
  </td>
  <td>
    <b>Escenario 1: Anomalía detectada</b><br>
    <b>Dado</b> que la telemetría de un lote excede los parámetros de rango permitido,<br>
    <b>Cuando</b> el sistema evalúa los datos del sensor,<br>
    <b>Entonces</b> el sistema genera una alerta automática y notifica al responsable.<br><br>
    <b>Escenario 2: Parámetros dentro de rango</b><br>
    <b>Dado</b> que la telemetría del lote se mantiene dentro de los parámetros permitidos,<br>
    <b>Cuando</b> el sistema evalúa los datos del sensor,<br>
    <b>Entonces</b> el sistema no genera ninguna alerta.
  <br><br><strong>Alcance de implementación TB2:</strong> La API expone POST /api/v1/incidents/detections y reglas de alerta; la detecci&#243;n utiliza los datos disponibles y no demuestra integraci&#243;n f&#237;sica.</td>
  <td>EP05</td>
</tr>
<tr>
  <td>US15</td>
  <td>Notificación de resolución de incidencia</td>
  <td>
    <b>Como</b> Jefe de Distribución,<br>
    <b>deseo</b> recibir una notificación cuando se resuelva una incidencia reportada en ruta,<br>
    <b>para</b> mantener actualizado el estado del despacho.
  </td>
  <td>
    <b>Escenario 1: Incidencia resuelta</b><br>
    <b>Dado</b> que una incidencia en ruta fue marcada como resuelta por el responsable asignado,<br>
    <b>Cuando</b> el sistema actualiza el estado de la incidencia,<br>
    <b>Entonces</b> el sistema notifica al Jefe de Distribución la resolución del caso.<br><br>
    <b>Escenario 2: Incidencia reabierta</b><br>
    <b>Dado</b> que una incidencia marcada como resuelta reaparece dentro de las siguientes 24 horas,<br>
    <b>Cuando</b> el sistema detecta la recurrencia,<br>
    <b>Entonces</b> el sistema reabre la incidencia y notifica al equipo responsable.
  </td>
  <td>EP05</td>
</tr>
<tr>
  <td>US16</td>
  <td>Registro de acción correctiva</td>
  <td>
    <b>Como</b> Jefe de Distribución,<br>
    <b>deseo</b> registrar la acción correctiva tomada ante una incidencia,<br>
    <b>para</b> dejar evidencia de cómo se resolvió el problema.
  </td>
  <td>
    <b>Escenario 1: Registro exitoso de acción correctiva</b><br>
    <b>Dado</b> que una incidencia se encuentra en estado reconocido,<br>
    <b>Cuando</b> el Jefe de Distribución registra la acción correctiva aplicada,<br>
    <b>Entonces</b> el sistema asocia la acción a la incidencia y actualiza su estado.<br><br>
    <b>Escenario 2: Incidencia sin reconocer</b><br>
    <b>Dado</b> que la incidencia aún no ha sido reconocida por ningún responsable,<br>
    <b>Cuando</b> se intenta registrar una acción correctiva,<br>
    <b>Entonces</b> el sistema exige primero el reconocimiento de la incidencia.
  </td>
  <td>EP05</td>
</tr>
<tr>
  <td>US17</td>
  <td>Reporte consolidado de indicadores logísticos</td>
  <td>
    <b>Como</b> Jefe de Distribución,<br>
    <b>deseo</b> generar un reporte consolidado de indicadores logísticos (OTIF, Fill Rate, ERI, rotación de inventario),<br>
    <b>para</b> presentarlo a la alta dirección sin invertir días en su consolidación manual.
  </td>
  <td>
    <b>Escenario 1: Generación exitosa del reporte</b><br>
    <b>Dado</b> que existe información operativa registrada para el periodo seleccionado,<br>
    <b>Cuando</b> el Jefe de Distribución solicita el reporte consolidado,<br>
    <b>Entonces</b> el sistema genera el reporte con los cuatro indicadores en menos de un minuto.<br><br>
    <b>Escenario 2: Periodo sin información suficiente</b><br>
    <b>Dado</b> que el periodo seleccionado no cuenta con información operativa registrada,<br>
    <b>Cuando</b> se solicita el reporte,<br>
    <b>Entonces</b> el sistema notifica que no hay datos suficientes para consolidar el periodo.
  <br><br><strong>Alcance de implementación TB2:</strong> La API crea reportes log&#237;sticos y consulta indicadores; la meta de un minuto se conserva como requisito de rendimiento, sin resultado de medici&#243;n atribuido.</td>
  <td>EP06</td>
</tr>
<tr>
  <td>US18</td>
  <td>Cálculo automático de la tasa de mermas</td>
  <td>
    <b>Como</b> Jefe de Distribución,<br>
    <b>deseo</b> que el sistema calcule automáticamente la tasa de mermas del periodo,<br>
    <b>para</b> identificar tendencias sin tener que hacerlo manualmente.
  </td>
  <td>
    <b>Escenario 1: Cálculo con datos disponibles</b><br>
    <b>Dado</b> que existen registros de mermas para el periodo evaluado,<br>
    <b>Cuando</b> el sistema calcula el indicador de shrinkage rate,<br>
    <b>Entonces</b> el sistema muestra el porcentaje de merma del periodo y su variación respecto al periodo anterior.<br><br>
    <b>Escenario 2: Sin registros de mermas</b><br>
    <b>Dado</b> que no se registraron mermas durante el periodo evaluado,<br>
    <b>Cuando</b> el sistema calcula el indicador,<br>
    <b>Entonces</b> el sistema muestra una tasa de merma de 0% para dicho periodo.
  </td>
  <td>EP06</td>
</tr>
<tr>
  <td>US19</td>
  <td>Conocer la propuesta de valor de BevTrace</td>
  <td>
    <b>Como</b> visitante del segmento Jefes y Gerentes de Logística,<br>
    <b>deseo</b> conocer los beneficios de BevTrace para mi operación,<br>
    <b>para</b> evaluar si es la solución adecuada para mi empresa.
  </td>
  <td>
    <b>Escenario 1: Visualización de la propuesta de valor</b><br>
    <b>Dado</b> que un visitante ingresa a la Landing Page de BevTrace,<br>
    <b>Cuando</b> navega a la sección dirigida a su segmento,<br>
    <b>Entonces</b> el sitio muestra los beneficios y casos de uso relevantes para su rol.<br><br>
    <b>Escenario 2: Solicitud de contacto</b><br>
    <b>Dado</b> que el visitante desea más información,<br>
    <b>Cuando</b> consulta el canal de contacto comercial publicado en la Landing Page,<br>
    <b>Entonces</b> el sitio muestra la información de contacto y permite al visitante iniciar la comunicación con el equipo comercial.
  <br><br><strong>Alcance de implementación TB2:</strong> La Landing Page muestra perfiles, propuesta de valor, correo de contacto y CTA hacia la aplicaci&#243;n. No representa un formulario persistido en el sitio est&#225;tico.</td>
  <td>EP07</td>
</tr>
<tr>
  <td>US20</td>
  <td>Suscripción a información comercial</td>
  <td>
    <b>Como</b> visitante,<br>
    <b>deseo</b> suscribirme para recibir más información sobre BevTrace,<br>
    <b>para</b> mantenerme al tanto de futuras actualizaciones del producto.
  </td>
  <td>
    <b>Escenario 1: Suscripción exitosa</b><br>
    <b>Dado</b> que el visitante ingresa un correo electrónico válido,<br>
    <b>Cuando</b> confirma la suscripción,<br>
    <b>Entonces</b> el sitio registra el correo y muestra un mensaje de confirmación.<br><br>
    <b>Escenario 2: Correo ya suscrito</b><br>
    <b>Dado</b> que el correo ingresado ya se encuentra suscrito,<br>
    <b>Cuando</b> el visitante intenta suscribirse nuevamente,<br>
    <b>Entonces</b> el sitio indica que el correo ya está registrado, sin duplicar la suscripción.
  <br><br><strong>Alcance de implementación TB2:</strong> La suscripci&#243;n a comunicaciones comerciales permanece como requisito de producto; el correo de contacto de la Landing Page no constituye evidencia de suscripci&#243;n persistida.</td>
  <td>EP07</td>
</tr>
<tr>
  <td>TS01</td>
  <td>Endpoint de consulta de nivel de stock por lote</td>
  <td>
    <b>Como</b> Developer,<br>
    <b>deseo</b> exponer un endpoint REST que retorne el nivel de stock actual de un lote,<br>
    <b>para</b> integrarlo con sistemas externos como SAP.
  </td>
  <td>
    <b>Escenario 1: Consulta exitosa</b><br>
    <b>Dado</b> un identificador de lote válido,<br>
    <b>Cuando</b> el sistema externo realiza una solicitud GET al endpoint de stock,<br>
    <b>Entonces</b> el API responde con código 200 y el nivel de stock actual en formato JSON.<br><br>
    <b>Escenario 2: Lote inexistente</b><br>
    <b>Dado</b> un identificador de lote que no existe en el sistema,<br>
    <b>Cuando</b> se realiza la solicitud GET,<br>
    <b>Entonces</b> el API responde con código 404 y un mensaje de error correspondiente.
  </td>
  <td>EP01</td>
</tr>
<tr>
  <td>TS02</td>
  <td>Endpoint de consulta de estado de despacho</td>
  <td>
    <b>Como</b> Developer,<br>
    <b>deseo</b> consultar mediante un endpoint REST el estado actual de un despacho,<br>
    <b>para</b> integrarlo con sistemas externos como SAP.
  </td>
  <td>
    <b>Escenario 1: Consulta exitosa</b><br>
    <b>Dado</b> un identificador de despacho válido,<br>
    <b>Cuando</b> el sistema externo realiza una solicitud GET al endpoint de despachos,<br>
    <b>Entonces</b> el API responde con código 200 y el estado actual del despacho en formato JSON.<br><br>
    <b>Escenario 2: Despacho inexistente</b><br>
    <b>Dado</b> un identificador de despacho que no existe en el sistema,<br>
    <b>Cuando</b> el sistema externo realiza la solicitud GET,<br>
    <b>Entonces</b> el API responde con código 404 y un mensaje de error correspondiente.
  </td>
  <td>EP02</td>
</tr>
<tr>
  <td>TS03</td>
  <td>Webhook de notificación de despacho completado</td>
  <td>
    <b>Como</b> Developer,<br>
    <b>deseo</b> que el sistema envíe un webhook cuando un despacho se marque como completado,<br>
    <b>para</b> que sistemas externos actualicen su información sin consultar constantemente el API.
  </td>
  <td>
    <b>Escenario 1: Envío exitoso del webhook</b><br>
    <b>Dado</b> que un despacho cambia su estado a completado,<br>
    <b>Cuando</b> el sistema dispara el evento correspondiente,<br>
    <b>Entonces</b> el API envía una solicitud POST al endpoint suscrito con el detalle del despacho y recibe una respuesta 200.<br><br>
    <b>Escenario 2: Endpoint suscrito no disponible</b><br>
    <b>Dado</b> que el endpoint suscrito no responde a la notificación,<br>
    <b>Cuando</b> el sistema intenta enviar el webhook,<br>
    <b>Entonces</b> el sistema reintenta el envío hasta 3 veces y registra el fallo si no se recibe respuesta.
  <br><br><strong>Alcance de implementación TB2:</strong> La emisi&#243;n del evento interno DeliveryConfirmed no equivale al env&#237;o de un webhook externo. Mantener como requisito de integraci&#243;n del roadmap.</td>
  <td>EP02</td>
</tr>
<tr>
  <td>TS04</td>
  <td>Endpoint de historial de trazabilidad de un lote</td>
  <td>
    <b>Como</b> Developer,<br>
    <b>deseo</b> exponer un endpoint REST que retorne el historial completo de checkpoints de un lote,<br>
    <b>para</b> soportar auditorías de trazabilidad end-to-end.
  </td>
  <td>
    <b>Escenario 1: Historial disponible</b><br>
    <b>Dado</b> un lote con checkpoints registrados,<br>
    <b>Cuando</b> el sistema externo realiza una solicitud GET al endpoint de historial,<br>
    <b>Entonces</b> el API responde con código 200 y la lista ordenada de checkpoints en formato JSON.<br><br>
    <b>Escenario 2: Lote sin checkpoints registrados</b><br>
    <b>Dado</b> un lote que aún no registra checkpoints,<br>
    <b>Cuando</b> se realiza la solicitud GET,<br>
    <b>Entonces</b> el API responde con código 200 y una lista vacía.
  </td>
  <td>EP03</td>
</tr>
<tr>
  <td>TS05</td>
  <td>Endpoint de aprovisionamiento de dispositivo IoT</td>
  <td>
    <b>Como</b> Developer,<br>
    <b>deseo</b> exponer un endpoint REST para aprovisionar un nuevo dispositivo IoT en el sistema,<br>
    <b>para</b> prepararlo antes de vincularlo a un lote.
  </td>
  <td>
    <b>Escenario 1: Aprovisionamiento exitoso</b><br>
    <b>Dado</b> un identificador de dispositivo único no registrado previamente,<br>
    <b>Cuando</b> el sistema externo realiza una solicitud POST al endpoint de aprovisionamiento,<br>
    <b>Entonces</b> el API responde con código 201 y los datos del dispositivo aprovisionado.<br><br>
    <b>Escenario 2: Dispositivo ya aprovisionado</b><br>
    <b>Dado</b> un identificador de dispositivo ya registrado en el sistema,<br>
    <b>Cuando</b> se realiza la solicitud POST con el mismo identificador,<br>
    <b>Entonces</b> el API responde con código 409 indicando conflicto.
  </td>
  <td>EP04</td>
</tr>
<tr>
  <td>TS06</td>
  <td>Servicio de ingesta de telemetría de sensores</td>
  <td>
    <b>Como</b> Developer,<br>
    <b>deseo</b> exponer un endpoint de ingesta de alta frecuencia para los datos de sensores,<br>
    <b>para</b> capturar la telemetría de temperatura y ubicación sin pérdida de datos.
  </td>
  <td>
    <b>Escenario 1: Ingesta exitosa</b><br>
    <b>Dado</b> un dispositivo IoT vinculado y autenticado,<br>
    <b>Cuando</b> el dispositivo envía una solicitud POST con datos de telemetría válidos,<br>
    <b>Entonces</b> la API responde con código 201 y devuelve el registro de lectura creado.<br><br>
    <b>Escenario 2: Payload de telemetría inválido</b><br>
    <b>Dado</b> que el payload enviado no cumple con el esquema esperado,<br>
    <b>Cuando</b> el dispositivo envía la solicitud POST,<br>
    <b>Entonces</b> el API responde con código 400 y detalla el campo inválido.
  <br><br><strong>Alcance de implementación TB2:</strong> POST /api/v1/location-streams devuelve 201 al crear una lectura v&#225;lida; el controlador exige un usuario autenticado con ROLE_ADMIN. No se afirma una cola as&#237;ncrona.</td>
  <td>EP04</td>
</tr>
<tr>
  <td>TS07</td>
  <td>Endpoint de consulta de incidencias abiertas</td>
  <td>
    <b>Como</b> Developer,<br>
    <b>deseo</b> exponer un endpoint REST que permita consultar las incidencias abiertas,<br>
    <b>para</b> integrarlas con el sistema de monitoreo central de la planta.
  </td>
  <td>
    <b>Escenario 1: Consulta exitosa</b><br>
    <b>Dado</b> que existen incidencias en estado abierto o reconocido,<br>
    <b>Cuando</b> el sistema externo realiza una solicitud GET al endpoint de incidencias,<br>
    <b>Entonces</b> el API responde con código 200 y la lista de incidencias abiertas en formato JSON.<br><br>
    <b>Escenario 2: Sin incidencias abiertas</b><br>
    <b>Dado</b> que no existen incidencias abiertas al momento de la consulta,<br>
    <b>Cuando</b> se realiza la solicitud GET,<br>
    <b>Entonces</b> el API responde con código 200 y una lista vacía.
  </td>
  <td>EP05</td>
</tr>
<tr>
  <td>TS08</td>
  <td>Endpoint de exportación de indicadores operativos</td>
  <td>
    <b>Como</b> Developer,<br>
    <b>deseo</b> exponer un endpoint REST que permita exportar los indicadores operativos consolidados en formato JSON/CSV,<br>
    <b>para</b> integrarlos con herramientas externas de Business Intelligence.
  </td>
  <td>
    <b>Escenario 1: Exportación exitosa</b><br>
    <b>Dado</b> un periodo con indicadores consolidados disponibles,<br>
    <b>Cuando</b> el sistema externo realiza una solicitud GET indicando el formato deseado,<br>
    <b>Entonces</b> el API responde con código 200 y el archivo de indicadores en el formato solicitado.<br><br>
    <b>Escenario 2: Formato no soportado</b><br>
    <b>Dado</b> que el sistema externo solicita un formato no soportado por el API,<br>
    <b>Cuando</b> se realiza la solicitud GET,<br>
    <b>Entonces</b> el API responde con código 400 e indica los formatos disponibles.
  <br><br><strong>Alcance de implementación TB2:</strong> La consulta GET /api/v1/indicators devuelve indicadores; la exportaci&#243;n CSV/JSON con negociaci&#243;n de formato es un requisito a verificar, no una capacidad demostrada por la consulta.</td>
  <td>EP06</td>
</tr>

<tr>
  <td>US21</td>
  <td>Inicio de sesión con credenciales</td>
  <td>
    <b>Como</b> usuario de BevTrace,<br>
    <b>deseo</b> iniciar sesión con mi correo y contraseña,<br>
    <b>para</b> acceder al panel operativo asignado a mi rol.
  </td>
  <td>
    <b>Escenario 1: Inicio de sesión exitoso</b><br>
    <b>Dado</b> que el usuario está registrado con credenciales válidas,<br>
    <b>Cuando</b> ingresa su correo y contraseña y confirma el inicio de sesión,<br>
    <b>Entonces</b> el sistema crea la sesión, muestra su nombre y rol en la barra de navegación y lo redirige a la vista que intentaba visitar o al panel principal.<br><br>
    <b>Escenario 2: Credenciales inválidas</b><br>
    <b>Dado</b> el usuario ingresa un correo con formato inválido o una contraseña que no corresponde a su cuenta,<br>
    <b>Cuando</b> intenta iniciar sesión,<br>
    <b>Entonces</b> el sistema no crea la sesión y muestra un mensaje de error indicando que las credenciales son incorrectas.<br><br>
    <b>Escenario 3: Bloqueo temporal por intentos fallidos</b><br>
    <b>Dado</b> el usuario ingresó una contraseña incorrecta varias veces consecutivas,<br>
    <b>Cuando</b> intenta iniciar sesión nuevamente antes de que transcurra el periodo de bloqueo,<br>
    <b>Entonces</b> el sistema no evalúa las credenciales e indica los segundos restantes para volver a intentarlo.
  </td>
  <td>EP08</td>
</tr>

<tr>
  <td>US22</td>
  <td>Registro de nueva cuenta de usuario</td>
  <td>
    <b>Como</b> nuevo usuario,<br>
    <b>deseo</b> registrarme proporcionando mis datos y una contraseña segura,<br>
    <b>para</b> obtener una cuenta con la que acceder a la plataforma.
  </td>
  <td>
    <b>Escenario 1: Registro exitoso</b><br>
    <b>Dado</b> el nuevo usuario ingresa su nombre, un correo con formato válido, un rol y una contraseña de más de ocho caracteres con al menos una mayúscula y un número,<br>
    <b>Cuando</b> confirma el registro y la confirmación de contraseña coincide,<br>
    <b>Entonces</b> el sistema crea la cuenta y confirma el registro; el acceso a las operaciones protegidas requiere la concesión de permiso por un administrador.<br><br>
    <b>Escenario 2: Contraseña que no cumple la política</b><br>
    <b>Dado</b> el nuevo usuario ingresa una contraseña sin mayúscula, sin número o con ocho caracteres o menos,<br>
    <b>Cuando</b> intenta enviar el registro,<br>
    <b>Entonces</b> el sistema no crea la cuenta e indica las reglas de contraseña que no se cumplen.
  <br><br><strong>Alcance de implementación TB2:</strong> POST /api/v1/users crea el usuario con 201; la cuenta nueva requiere permiso administrativo antes de utilizar las funciones protegidas.</td>
  <td>EP08</td>
</tr>

<tr>
  <td>US23</td>
  <td>Persistencia y cierre de sesión</td>
  <td>
    <b>Como</b> usuario de BevTrace,<br>
    <b>deseo</b> que mi sesión se mantenga activa al recargar la aplicación y poder cerrarla,<br>
    <b>para</b> no repetir el ingreso innecesariamente y terminar mi turno de forma segura.
  </td>
  <td>
    <b>Escenario 1: Sesión restaurada</b><br>
    <b>Dado</b> el usuario tiene una sesión activa no expirada,<br>
    <b>Cuando</b> recarga la aplicación o abre una nueva pestaña,<br>
    <b>Entonces</b> el sistema restaura la sesión y mantiene al usuario autenticado en la vista solicitada.<br><br>
    <b>Escenario 2: Cierre de sesión</b><br>
    <b>Dado</b> el usuario tiene una sesión activa,<br>
    <b>Cuando</b> selecciona la opción de cerrar sesión,<br>
    <b>Entonces</b> el sistema elimina la sesión persistida, deja de enviar el token en las peticiones y redirige al usuario a la página de inicio.
  </td>
  <td>EP08</td>
</tr>

<tr>
  <td>US24</td>
  <td>Protección de vistas por sesión y rol</td>
  <td>
    <b>Como</b> usuario de BevTrace,<br>
    <b>deseo</b> que las vistas operativas requieran sesión iniciada y que la administración esté reservada al Administrador,<br>
    <b>para</b> la información operativa no sea accesible sin autorización.
  </td>
  <td>
    <b>Escenario 1: Acceso sin sesión</b><br>
    <b>Dado</b> un visitante intenta navegar directamente a una vista protegida sin sesión activa,<br>
    <b>Cuando</b> el sistema evalúa el acceso a la ruta,<br>
    <b>Entonces</b> el sistema redirige al visitante al inicio de sesión y, tras autenticarse, lo regresa a la vista originalmente solicitada.<br><br>
    <b>Escenario 2: Acceso sin rol de administrador</b><br>
    <b>Dado</b> un usuario autenticado sin el rol de administrador intenta acceder a la gestión de usuarios,<br>
    <b>Cuando</b> el sistema evalúa el acceso a la ruta,<br>
    <b>Entonces</b> el sistema bloquea la navegación y no muestra la administración de usuarios.
  </td>
  <td>EP08</td>
</tr>

<tr>
  <td>US25</td>
  <td>Administración de usuarios y roles</td>
  <td>
    <b>Como</b> Administrador,<br>
    <b>deseo</b> ver los usuarios registrados, cambiar su rol y activarlos o desactivarlos,<br>
    <b>para</b> mantener el acceso de la operación bajo control.
  </td>
  <td>
    <b>Escenario 1: Gestión de rol y estado</b><br>
    <b>Dado</b> el Administrador visualiza la lista de usuarios registrados,<br>
    <b>Cuando</b> cambia el rol asignado a un usuario o alterna su estado entre activo e inactivo,<br>
    <b>Entonces</b> el sistema actualiza el rol o estado del usuario y refleja el cambio en la lista y en el resumen de usuarios por rol.<br><br>
    <b>Escenario 2: Autogestión impedida</b><br>
    <b>Dado</b> el Administrador intenta cambiar el rol o desactivar su propia cuenta,<br>
    <b>Cuando</b> confirma la acción,<br>
    <b>Entonces</b> el sistema rechaza el cambio e indica que un administrador no puede modificarse a sí mismo.
  <br><br><strong>Alcance de implementación TB2:</strong> Los recursos de permisos y revocaciones actualizan el acceso; no se debe equiparar el permiso con una edici&#243;n libre del rol.</td>
  <td>EP08</td>
</tr>

<tr>
  <td>TS09</td>
  <td>Endpoint de autenticación de usuarios</td>
  <td>
    <b>Como</b> Developer,<br>
    <b>deseo</b> exponer un endpoint REST que valide credenciales y retorne un token de sesión,<br>
    <b>para</b> que el frontend autentique a los usuarios contra la API.
  </td>
  <td>
    <b>Escenario 1: Autenticación exitosa</b><br>
    <b>Dado</b> un usuario registrado y activo,<br>
    <b>Cuando</b> se realiza una solicitud POST al endpoint de autenticación con correo y contraseña correctos,<br>
    <b>Entonces</b> la API responde con código 200 y el token junto a los datos y roles del usuario en formato JSON.<br><br>
    <b>Escenario 2: Credenciales incorrectas</b><br>
    <b>Dado</b> un correo o contraseña que no corresponden a un usuario activo,<br>
    <b>Cuando</b> se realiza la solicitud POST al endpoint de autenticación,<br>
    <b>Entonces</b> la API responde con código 401 y un mensaje de credenciales inválidas.
  </td>
  <td>EP08</td>
</tr>

<tr>
  <td>TS10</td>
  <td>Endpoint de registro de usuario</td>
  <td>
    <b>Como</b> Developer,<br>
    <b>deseo</b> exponer un endpoint REST para registrar nuevos usuarios con su rol,<br>
    <b>para</b> que el frontend pueda crear cuentas desde el formulario de registro.
  </td>
  <td>
    <b>Escenario 1: Registro exitoso</b><br>
    <b>Dado</b> un nombre, correo, rol y contraseña que cumple la política de contraseñas,<br>
    <b>Cuando</b> se realiza una solicitud POST a /api/v1/users,<br>
    <b>Entonces</b> la API responde con código 201 y los datos del usuario creado sin exponer la contraseña.<br><br>
    <b>Escenario 2: Correo ya registrado</b><br>
    <b>Dado</b> un correo que ya pertenece a un usuario existente,<br>
    <b>Cuando</b> se realiza la solicitud POST al endpoint de registro,<br>
    <b>Entonces</b> la API responde con código 409 e indica que el correo ya se encuentra registrado.
  <br><br><strong>Alcance de implementación TB2:</strong> POST /api/v1/users crea una cuenta; el acceso se gestiona por permisos, separados del registro.</td>
  <td>EP08</td>
</tr>

<tr>
  <td>US26</td>
  <td>Consulta de planes de suscripción</td>
  <td>
    <b>Como</b> Administrador,<br>
    <b>deseo</b> ver los planes de suscripción disponibles con sus características,<br>
    <b>para</b> elegir el plan adecuado para la operación.
  </td>
  <td>
    <b>Escenario 1: Visualización de planes</b><br>
    <b>Dado</b> existen planes de suscripción registrados,<br>
    <b>Cuando</b> el usuario accede a la vista de planes,<br>
    <b>Entonces</b> el sistema muestra cada plan con su nombre, precio y características diferenciadas.<br><br>
    <b>Escenario 2: Sin planes disponibles</b><br>
    <b>Dado</b> no existen planes de suscripción registrados,<br>
    <b>Cuando</b> el usuario accede a la vista de planes,<br>
    <b>Entonces</b> el sistema muestra un estado vacío indicando que no hay planes disponibles.
  </td>
  <td>EP09</td>
</tr>

<tr>
  <td>US27</td>
  <td>Pago simulado y activación de suscripción</td>
  <td>
    <b>Como</b> Administrador,<br>
    <b>deseo</b> suscribirme a un plan completando un pago simulado con tarjeta,<br>
    <b>para</b> activar el acceso de la organización a la plataforma.
  </td>
  <td>
    <b>Escenario 1: Pago aprobado</b><br>
    <b>Dado</b> el usuario seleccionó un plan e ingresó los datos de una tarjeta válida,<br>
    <b>Cuando</b> confirma el pago en la vista de checkout,<br>
    <b>Entonces</b> el sistema registra la suscripción en estado activo, registra el pago con su fecha y muestra la confirmación de activación.<br><br>
    <b>Escenario 2: Pago rechazado</b><br>
    <b>Dado</b> el usuario ingresó una tarjeta rechazada por el sistema de pago simulado,<br>
    <b>Cuando</b> confirma el pago,<br>
    <b>Entonces</b> el sistema mantiene la suscripción sin activar, registra el pago fallido e informa el rechazo.
  <br><br><strong>Alcance de implementación TB2:</strong> Pago simulado: una tarjeta aceptada activa la suscripci&#243;n y registra el pago. Una tarjeta de prueba rechazada deja registro de suscripci&#243;n y pago fallido sin activarla.</td>
  <td>EP09</td>
</tr>

<tr>
  <td>US28</td>
  <td>Cancelación de suscripción</td>
  <td>
    <b>Como</b> Administrador,<br>
    <b>deseo</b> cancelar una suscripción activa,<br>
    <b>para</b> detener el servicio cuando la organización ya no lo requiera.
  </td>
  <td>
    <b>Escenario 1: Cancelación exitosa</b><br>
    <b>Dado</b> existe una suscripción en estado activo,<br>
    <b>Cuando</b> el Administrador solicita su cancelación,<br>
    <b>Entonces</b> el sistema actualiza la suscripción al estado cancelado y refleja el cambio en la lista de suscripciones.<br><br>
    <b>Escenario 2: Suscripción ya cancelada</b><br>
    <b>Dado</b> una suscripción ya se encuentra en estado cancelado,<br>
    <b>Cuando</b> se intenta cancelarla nuevamente,<br>
    <b>Entonces</b> el sistema indica que no puede cancelarse una suscripción ya cancelada y mantiene su estado.
  </td>
  <td>EP09</td>
</tr>

<tr>
  <td>US29</td>
  <td>Consulta de facturación e historial de pagos</td>
  <td>
    <b>Como</b> Administrador,<br>
    <b>deseo</b> consultar mis suscripciones y el historial de pagos realizados,<br>
    <b>para</b> llevar el control de facturación de la organización.
  </td>
  <td>
    <b>Escenario 1: Historial con pagos</b><br>
    <b>Dado</b> existen pagos registrados para la organización,<br>
    <b>Cuando</b> el Administrador accede a la vista de facturación,<br>
    <b>Entonces</b> el sistema lista los pagos ordenados del más reciente al más antiguo con su monto, plan y fecha.<br><br>
    <b>Escenario 2: Sin pagos registrados</b><br>
    <b>Dado</b> la organización no ha registrado pagos,<br>
    <b>Cuando</b> el Administrador accede a la vista de facturación,<br>
    <b>Entonces</b> el sistema muestra un estado vacío indicando que no existen pagos registrados.
  </td>
  <td>EP09</td>
</tr>

<tr>
  <td>US30</td>
  <td>Administración de suscripciones</td>
  <td>
    <b>Como</b> Administrador,<br>
    <b>deseo</b> ver el estado de todas las suscripciones registradas,<br>
    <b>para</b> supervisar el estado comercial de las organizaciones en la plataforma.
  </td>
  <td>
    <b>Escenario 1: Panel de administración</b><br>
    <b>Dado</b> existen suscripciones registradas,<br>
    <b>Cuando</b> el Administrador accede a la vista de administración de suscripciones,<br>
    <b>Entonces</b> el sistema muestra cada suscripción con su plan, estado y organización asociada.<br><br>
    <b>Escenario 2: Acceso restringido</b><br>
    <b>Dado</b> un usuario autenticado sin rol de administrador intenta acceder a la administración de suscripciones,<br>
    <b>Cuando</b> el sistema evalúa el acceso a la ruta,<br>
    <b>Entonces</b> el sistema bloquea la navegación y no muestra la información comercial.
  </td>
  <td>EP09</td>
</tr>

<tr>
  <td>TS11</td>
  <td>Endpoint de creación de suscripción con pago</td>
  <td>
    <b>Como</b> Developer,<br>
    <b>deseo</b> exponer un endpoint REST que registre una suscripción a un plan y procese el pago simulado,<br>
    <b>para</b> que el frontend active suscripciones desde el checkout.
  </td>
  <td>
    <b>Escenario 1: Suscripción creada</b><br>
    <b>Dado</b> un plan vigente y datos de tarjeta válidos,<br>
    <b>Cuando</b> se realiza una solicitud POST al endpoint de suscripciones,<br>
    <b>Entonces</b> la API responde con código 201, la suscripción en estado activo y el registro del pago asociado.<br><br>
    <b>Escenario 2: Pago rechazado</b><br>
    <b>Dado</b> datos de tarjeta rechazados por el procesador simulado,<br>
    <b>Cuando</b> se realiza la solicitud POST al endpoint de suscripciones,<br>
    <b>Entonces</b> la API informa el rechazo como error de negocio; registra el intento y el pago fallido sin activar la suscripción.
  <br><br><strong>Alcance de implementación TB2:</strong> POST /api/v1/subscriptions devuelve 201 al crear una suscripci&#243;n aceptada. El rechazo de tarjeta de prueba se registra como error de regla de negocio, con pago fallido y suscripci&#243;n sin activar.</td>
  <td>EP09</td>
</tr>

<tr>
  <td>TS12</td>
  <td>Endpoint de consulta de pagos</td>
  <td>
    <b>Como</b> Developer,<br>
    <b>deseo</b> exponer un endpoint REST que retorne el historial de pagos registrados,<br>
    <b>para</b> que el frontend muestre la facturación de cada organización.
  </td>
  <td>
    <b>Escenario 1: Consulta exitosa</b><br>
    <b>Dado</b> existen pagos registrados,<br>
    <b>Cuando</b> se realiza una solicitud GET al endpoint de pagos,<br>
    <b>Entonces</b> la API responde con código 200 y la lista de pagos ordenada del más reciente al más antiguo en formato JSON.<br><br>
    <b>Escenario 2: Sin pagos registrados</b><br>
    <b>Dado</b> no existen pagos para la organización consultada,<br>
    <b>Cuando</b> se realiza la solicitud GET al endpoint de pagos,<br>
    <b>Entonces</b> la API responde con código 200 y una lista vacía.
  </td>
  <td>EP09</td>
</tr>

<tr>
  <td>US31</td>
  <td>Consulta del catálogo de inventario</td>
  <td>
    <b>Como</b> Operario de Almacén,<br>
    <b>deseo</b> consultar el catálogo de productos y zonas con su stock disponible,<br>
    <b>para</b> conocer la disponibilidad antes de programar las operaciones.
  </td>
  <td>
    <b>Escenario 1: Visualización del catálogo</b><br>
    <b>Dado</b> existen productos, zonas y lotes registrados,<br>
    <b>Cuando</b> el usuario accede al catálogo de inventario,<br>
    <b>Entonces</b> el sistema lista los productos con sus lotes, el stock disponible y la zona de almacenamiento.<br><br>
    <b>Escenario 2: Catálogo sin productos</b><br>
    <b>Dado</b> no existen productos registrados,<br>
    <b>Cuando</b> el usuario accede al catálogo,<br>
    <b>Entonces</b> el sistema muestra un estado vacío sin errores.<br><br><b>Escenario 3: Ordenamiento del catálogo</b><br><b>Dado</b> que el catálogo contiene varios lotes,<br><b>Cuando</b> el usuario selecciona una columna ordenable y alterna su dirección,<br><b>Entonces</b> el catálogo presenta los registros en orden ascendente o descendente, manteniendo los filtros y la paginación aplicables.
  <br><br><strong>Alcance de implementación TB2:</strong> El cat&#225;logo permite buscar, filtrar, paginar y ordenar por columnas de lote, producto, zona, stock, vencimiento y estado, conforme al Sprint 4.</td>
  <td>EP01</td>
</tr>

<tr>
  <td>US32</td>
  <td>Recepción física de un lote</td>
  <td>
    <b>Como</b> Operario de Almacén,<br>
    <b>deseo</b> registrar la recepción física de un lote pendiente escaneando su código,<br>
    <b>para</b> confirmar que la mercadería está disponible para el despacho.
  </td>
  <td>
    <b>Escenario 1: Recepción exitosa</b><br>
    <b>Dado</b> un lote se encuentra en estado pendiente de recepción con un código válido,<br>
    <b>Cuando</b> el operario ingresa el código y confirma la recepción,<br>
    <b>Entonces</b> el sistema marca el lote como disponible, asigna su stock inicial como cantidad actual y registra la fecha de recepción.<br><br>
    <b>Escenario 2: Código de lote inválido</b><br>
    <b>Dado</b> el código ingresado no corresponde a ningún lote registrado,<br>
    <b>Cuando</b> el operario confirma la recepción,<br>
    <b>Entonces</b> el sistema rechaza el registro e indica que el código es inválido.<br><br>
    <b>Escenario 3: Lote ya recibido</b><br>
    <b>Dado</b> el lote ya fue recibido previamente,<br>
    <b>Cuando</b> se intenta registrar su recepción nuevamente,<br>
    <b>Entonces</b> el sistema rechaza la operación e indica que el lote ya fue recibido.
  </td>
  <td>EP01</td>
</tr>

<tr>
  <td>US33</td>
  <td>Resolución de una discrepancia de inventario</td>
  <td>
    <b>Como</b> Jefe de Distribución,<br>
    <b>deseo</b> resolver una discrepancia detectada registrando el ajuste aplicado,<br>
    <b>para</b> cerrar la auditoría con la trazabilidad del ajuste de stock.
  </td>
  <td>
    <b>Escenario 1: Resolución con ajuste de stock</b><br>
    <b>Dado</b> una discrepancia fue identificada durante la conciliación,<br>
    <b>Cuando</b> el Jefe registra su resolución con una nota explicativa,<br>
    <b>Entonces</b> el sistema marca la discrepancia como resuelta y ajusta el stock del lote a la cantidad contada.<br><br>
    <b>Escenario 2: Nota de resolución insuficiente</b><br>
    <b>Dado</b> la nota de resolución tiene menos de tres caracteres,<br>
    <b>Cuando</b> se intenta registrar la resolución,<br>
    <b>Entonces</b> el sistema rechaza la operación y solicita una nota explicativa.
  </td>
  <td>EP01</td>
</tr>

<tr>
  <td>US34</td>
  <td>Consulta de la cola de despachos</td>
  <td>
    <b>Como</b> Jefe de Distribución,<br>
    <b>deseo</b> consultar la cola de despachos con el detalle de cada orden,<br>
    <b>para</b> priorizar y supervisar las salidas del día.
  </td>
  <td>
    <b>Escenario 1: Visualización de la cola</b><br>
    <b>Dado</b> existen despachos registrados,<br>
    <b>Cuando</b> el Jefe accede a la cola de despachos,<br>
    <b>Entonces</b> el sistema lista las órdenes con su estado, prioridad y destino, y al seleccionar una muestra su detalle con los lotes y el vehículo asignados.<br><br>
    <b>Escenario 2: Cola sin despachos</b><br>
    <b>Dado</b> no existen despachos registrados,<br>
    <b>Cuando</b> el Jefe accede a la cola,<br>
    <b>Entonces</b> el sistema muestra un estado vacío.
  </td>
  <td>EP02</td>
</tr>

<tr>
  <td>US35</td>
  <td>Cambio de prioridad de un despacho</td>
  <td>
    <b>Como</b> Jefe de Distribución,<br>
    <b>deseo</b> cambiar la prioridad de un despacho programado,<br>
    <b>para</b> atender con urgencia las salidas críticas.
  </td>
  <td>
    <b>Escenario 1: Prioridad actualizada</b><br>
    <b>Dado</b> un despacho se encuentra en estado programado o autorizado,<br>
    <b>Cuando</b> el Jefe cambia su prioridad,<br>
    <b>Entonces</b> el sistema actualiza la prioridad de la orden y refleja el cambio en la cola.<br><br>
    <b>Escenario 2: Orden no editable</b><br>
    <b>Dado</b> un despacho se encuentra en tránsito o completado,<br>
    <b>Cuando</b> se intenta cambiar su prioridad,<br>
    <b>Entonces</b> el sistema rechaza el cambio e indica que la orden ya no es editable.
  </td>
  <td>EP02</td>
</tr>

<tr>
  <td>US36</td>
  <td>Cancelación de una orden de despacho</td>
  <td>
    <b>Como</b> Jefe de Distribución,<br>
    <b>deseo</b> cancelar una orden de despacho programada,<br>
    <b>para</b> liberar el stock reservado cuando la salida ya no procede.
  </td>
  <td>
    <b>Escenario 1: Cancelación con liberación de stock</b><br>
    <b>Dado</b> un despacho se encuentra en estado programado o autorizado,<br>
    <b>Cuando</b> el Jefe cancela la orden,<br>
    <b>Entonces</b> el sistema marca la orden como cancelada y libera el stock reservado de los lotes asignados.<br><br>
    <b>Escenario 2: Cancelación no permitida</b><br>
    <b>Dado</b> un despacho se encuentra en tránsito o completado,<br>
    <b>Cuando</b> se intenta cancelar la orden,<br>
    <b>Entonces</b> el sistema rechaza la cancelación e indica que la orden ya no es editable.
  <br><br><strong>Alcance de implementación TB2:</strong> La cancelaci&#243;n se realiza mediante POST /api/v1/dispatch-orders/{id}/cancellations; la liberaci&#243;n de stock debe comprobarse con el caso de reserva real.</td>
  <td>EP02</td>
</tr>

<tr>
  <td>US37</td>
  <td>Confirmación de entrega del despacho</td>
  <td>
    <b>Como</b> Jefe de Distribución,<br>
    <b>deseo</b> que el despacho se complete al confirmarse la entrega del lote en destino,<br>
    <b>para</b> cerrar la orden con la evidencia de entrega para los indicadores.
  </td>
  <td>
    <b>Escenario 1: Entrega confirmada</b><br>
    <b>Dado</b> un despacho se encuentra en tránsito y su trazabilidad registra la llegada del lote al destino final,<br>
    <b>Cuando</b> se confirma la recepción de la carga en destino,<br>
    <b>Entonces</b> el sistema marca el despacho como entregado, registra la cantidad entregada y la fecha de entrega, y consolida los datos para el cálculo de OTIF.<br><br>
    <b>Escenario 2: Entrega pendiente</b><br>
    <b>Dado</b> la entrega del lote aún no ha sido confirmada en el destino,<br>
    <b>Cuando</b> se consulta el estado del despacho,<br>
    <b>Entonces</b> el sistema lo mantiene en tránsito sin registrar fecha de entrega.
  <br><br><strong>Alcance de implementación TB2:</strong> La entrega se registra en POST /api/v1/traceability-logs/{id}/deliveries; DeliveryConfirmed comunica internamente el resultado al contexto de despachos.</td>
  <td>EP02</td>
</tr>

<tr>
  <td>US38</td>
  <td>Visualización del mapa de ruta</td>
  <td>
    <b>Como</b> Jefe de Distribución,<br>
    <b>deseo</b> visualizar la ruta de un lote en el mapa con sus checkpoints,<br>
    <b>para</b> conocer gráficamente el avance de la entrega.
  </td>
  <td>
    <b>Escenario 1: Ruta con checkpoints</b><br>
    <b>Dado</b> un lote tiene trazabilidad iniciada y checkpoints registrados,<br>
    <b>Cuando</b> el Jefe abre el mapa de ruta,<br>
    <b>Entonces</b> el sistema dibuja la ruta con los checkpoints alcanzados y los pendientes.<br><br>
    <b>Escenario 2: Lote sin trazabilidad</b><br>
    <b>Dado</b> un lote no tiene trazabilidad iniciada,<br>
    <b>Cuando</b> se abre su mapa de ruta,<br>
    <b>Entonces</b> el sistema indica que no existe información de ruta para el lote.
  <br><br><strong>Alcance de implementación TB2:</strong> El mapa representa esquem&#225;ticamente posiciones y checkpoints; el detalle identifica nombre, secuencia y estado, sin afirmar un servicio externo de mapas.</td>
  <td>EP03</td>
</tr>

<tr>
  <td>US39</td>
  <td>Consulta del historial de entregas</td>
  <td>
    <b>Como</b> Jefe de Distribución,<br>
    <b>deseo</b> consultar el historial de entregas con el expediente de cada lote,<br>
    <b>para</b> auditar las operaciones completadas sin revisar registros manuales.
  </td>
  <td>
    <b>Escenario 1: Expediente completo</b><br>
    <b>Dado</b> existen registros de entrega,<br>
    <b>Cuando</b> el Jefe accede al historial,<br>
    <b>Entonces</b> el sistema lista las entregas y al seleccionar una muestra el expediente con sus checkpoints y registros de ruta.<br><br>
    <b>Escenario 2: Historial sin registros</b><br>
    <b>Dado</b> no existen registros de entrega,<br>
    <b>Cuando</b> el Jefe accede al historial,<br>
    <b>Entonces</b> el sistema muestra un estado vacío.
  </td>
  <td>EP03</td>
</tr>

<tr>
  <td>US40</td>
  <td>Aprovisionamiento de un dispositivo IoT</td>
  <td>
    <b>Como</b> Jefe de Distribución,<br>
    <b>deseo</b> registrar un nuevo dispositivo IoT con su código y modelo,<br>
    <b>para</b> dejarlo listo para vincularse a los vehículos y lotes en tránsito.
  </td>
  <td>
    <b>Escenario 1: Aprovisionamiento exitoso</b><br>
    <b>Dado</b> el código de dispositivo es único y el modelo es válido,<br>
    <b>Cuando</b> se registra el dispositivo,<br>
    <b>Entonces</b> el sistema lo crea y lo muestra en el panel de dispositivos listo para vincular.<br><br>
    <b>Escenario 2: Código duplicado</b><br>
    <b>Dado</b> el código ingresado ya pertenece a otro dispositivo,<br>
    <b>Cuando</b> se intenta aprovisionar,<br>
    <b>Entonces</b> el sistema rechaza el registro e indica que el código ya existe.
  <br><br><strong>Alcance de implementación TB2:</strong> Aprovisionamiento de dispositivos mediante la API; las lecturas de demostraci&#243;n no requieren hardware f&#237;sico.</td>
  <td>EP04</td>
</tr>

<tr>
  <td>US41</td>
  <td>Consulta de lecturas y desconexiones</td>
  <td>
    <b>Como</b> Jefe de Distribución,<br>
    <b>deseo</b> consultar las lecturas de ubicación y los periodos de desconexión de un dispositivo,<br>
    <b>para</b> evaluar la calidad del monitoreo del lote.
  </td>
  <td>
    <b>Escenario 1: Telemetría disponible</b><br>
    <b>Dado</b> un dispositivo tiene lecturas registradas,<br>
    <b>Cuando</b> el Jefe lo selecciona en el panel,<br>
    <b>Entonces</b> el sistema muestra sus lecturas de ubicación y sus periodos de desconexión.<br><br>
    <b>Escenario 2: Dispositivo sin lecturas</b><br>
    <b>Dado</b> un dispositivo no tiene lecturas registradas,<br>
    <b>Cuando</b> el Jefe lo selecciona,<br>
    <b>Entonces</b> el sistema indica que no hay información de telemetría disponible.
  </td>
  <td>EP04</td>
</tr>

<tr>
  <td>US42</td>
  <td>Reconocimiento de una incidencia</td>
  <td>
    <b>Como</b> Jefe de Distribución,<br>
    <b>deseo</b> reconocer una incidencia generada por una alerta,<br>
    <b>para</b> asignar responsable antes de tratar el caso.
  </td>
  <td>
    <b>Escenario 1: Incidencia reconocida</b><br>
    <b>Dado</b> una incidencia fue generada por una alerta,<br>
    <b>Cuando</b> el Jefe la reconoce,<br>
    <b>Entonces</b> el sistema actualiza su estado a reconocido y registra el reconocimiento.<br><br>
    <b>Escenario 2: Reconocimiento previo requerido</b><br>
    <b>Dado</b> la incidencia aún no ha sido reconocida,<br>
    <b>Cuando</b> se intenta registrar una acción correctiva sobre ella,<br>
    <b>Entonces</b> el sistema exige el reconocimiento previo de la incidencia.
  </td>
  <td>EP05</td>
</tr>

<tr>
  <td>US43</td>
  <td>Resolución de una incidencia</td>
  <td>
    <b>Como</b> Jefe de Distribución,<br>
    <b>deseo</b> marcar como resuelta una incidencia atendida,<br>
    <b>para</b> cerrar el caso con la evidencia de su atención.
  </td>
  <td>
    <b>Escenario 1: Resolución exitosa</b><br>
    <b>Dado</b> una incidencia está reconocida y cuenta con una acción correctiva registrada,<br>
    <b>Cuando</b> el Jefe la marca como resuelta,<br>
    <b>Entonces</b> el sistema actualiza su estado a resuelta y registra la fecha de resolución.<br><br>
    <b>Escenario 2: Acción correctiva requerida</b><br>
    <b>Dado</b> una incidencia no registra ninguna acción correctiva,<br>
    <b>Cuando</b> se intenta marcarla como resuelta,<br>
    <b>Entonces</b> el sistema rechaza la resolución e indica que se requiere registrar primero una acción correctiva.
  </td>
  <td>EP05</td>
</tr>

<tr>
  <td>US44</td>
  <td>Configuración de reglas de alerta</td>
  <td>
    <b>Como</b> Jefe de Distribución,<br>
    <b>deseo</b> crear reglas de alerta con umbrales para los parámetros de telemetría,<br>
    <b>para</b> que las anomalías se detecten según los criterios de la operación.
  </td>
  <td>
    <b>Escenario 1: Regla creada</b><br>
    <b>Dado</b> una regla define parámetro, condición y umbral,<br>
    <b>Cuando</b> el Jefe la crea,<br>
    <b>Entonces</b> el sistema la registra y la aplica en la detección de anomalías.<br><br>
    <b>Escenario 2: Regla con datos incompletos</b><br>
    <b>Dado</b> una regla no define completamente sus datos,<br>
    <b>Cuando</b> se intenta crear,<br>
    <b>Entonces</b> el sistema rechaza el registro y solicita completar la información de la regla.
  </td>
  <td>EP05</td>
</tr>

<tr>
  <td>US45</td>
  <td>Activación de reglas de alerta</td>
  <td>
    <b>Como</b> Jefe de Distribución,<br>
    <b>deseo</b> activar o desactivar reglas de alerta,<br>
    <b>para</b> ajustar la detección de anomalías a la operación vigente.
  </td>
  <td>
    <b>Escenario 1: Estado actualizado</b><br>
    <b>Dado</b> una regla de alerta está configurada,<br>
    <b>Cuando</b> el Jefe alterna su estado entre activa e inactiva,<br>
    <b>Entonces</b> el sistema actualiza el estado de la regla y la detección la aplica o la omite según corresponda.<br><br>
    <b>Escenario 2: Regla desactivada</b><br>
    <b>Dado</b> una regla se encuentra desactivada,<br>
    <b>Cuando</b> ocurre una condición que solo esa regla cubre,<br>
    <b>Entonces</b> el sistema no genera la alerta correspondiente.
  </td>
  <td>EP05</td>
</tr>

<tr>
  <td>US46</td>
  <td>Centro de notificaciones</td>
  <td>
    <b>Como</b> usuario de BevTrace,<br>
    <b>deseo</b> consultar las notificaciones del sistema y marcarlas como leídas,<br>
    <b>para</b> mantener bajo control los avisos de la operación.
  </td>
  <td>
    <b>Escenario 1: Listado de notificaciones</b><br>
    <b>Dado</b> existen notificaciones generadas,<br>
    <b>Cuando</b> el usuario abre el centro de notificaciones,<br>
    <b>Entonces</b> el sistema lista las notificaciones distinguiendo las leídas de las no leídas.<br><br>
    <b>Escenario 2: Marcado de lectura</b><br>
    <b>Dado</b> una notificación se encuentra sin leer,<br>
    <b>Cuando</b> el usuario la marca como leída,<br>
    <b>Entonces</b> el sistema actualiza su estado y el contador de no leídas.
  </td>
  <td>EP05</td>
</tr>

<tr>
  <td>US47</td>
  <td>Comparación de indicadores por periodo</td>
  <td>
    <b>Como</b> Jefe de Distribución,<br>
    <b>deseo</b> comparar los indicadores del periodo seleccionado contra el periodo anterior,<br>
    <b>para</b> identificar tendencias sin construir comparativos manuales.
  </td>
  <td>
    <b>Escenario 1: Comparativo disponible</b><br>
    <b>Dado</b> existen datos operativos registrados,<br>
    <b>Cuando</b> el usuario selecciona un periodo de la vista de KPIs,<br>
    <b>Entonces</b> el sistema muestra los indicadores del periodo comparados con el periodo anterior de igual duración.<br><br>
    <b>Escenario 2: Periodo sin datos</b><br>
    <b>Dado</b> el periodo seleccionado no contiene datos operativos,<br>
    <b>Cuando</b> se solicita la visualización,<br>
    <b>Entonces</b> el sistema muestra los indicadores en cero e indica que el periodo no contiene datos.
  </td>
  <td>EP06</td>
</tr>

<tr>
  <td>US48</td>
  <td>Gestión de suscriptores y solicitudes de contacto</td>
  <td>
    <b>Como</b> Administrador,<br>
    <b>deseo</b> consultar los suscriptores del newsletter y las solicitudes de contacto,<br>
    <b>para</b> dar seguimiento comercial a los prospectos.
  </td>
  <td>
    <b>Escenario 1: Registros comerciales</b><br>
    <b>Dado</b> existen suscriptores del newsletter y solicitudes de contacto,<br>
    <b>Cuando</b> el Administrador accede a la administración,<br>
    <b>Entonces</b> el sistema lista ambos registros con sus datos.<br><br>
    <b>Escenario 2: Sin registros</b><br>
    <b>Dado</b> no existen suscriptores ni solicitudes,<br>
    <b>Cuando</b> el Administrador accede a la administración,<br>
    <b>Entonces</b> el sistema muestra un estado vacío.
  <br><br><strong>Alcance de implementación TB2:</strong> La Landing Page publica un correo de contacto; el requisito de listar suscriptores y solicitudes comerciales no se considera demostrado por ese enlace.</td>
  <td>EP09</td>
</tr>

<tr>
  <td>US49</td>
  <td>Panel de control operativo</td>
  <td>
    <b>Como</b> usuario de BevTrace,<br>
    <b>deseo</b> contar con un panel que consolide el estado de los módulos operativos,<br>
    <b>para</b> iniciar cada jornada con una visión general de la operación.
  </td>
  <td>
    <b>Escenario 1: Consolidado visible</b><br>
    <b>Dado</b> el usuario inicia sesión con éxito,<br>
    <b>Cuando</b> accede al panel de control,<br>
    <b>Entonces</b> el sistema muestra el resumen consolidado de inventario, despachos, trazabilidad, telemetría e incidencias con datos actualizados.<br><br>
    <b>Escenario 2: Módulo sin datos</b><br>
    <b>Dado</b> un módulo no registra datos,<br>
    <b>Cuando</b> se visualiza el panel,<br>
    <b>Entonces</b> el sistema muestra sus indicadores en cero sin impedir la visualización del resto.
  </td>
  <td>EP10</td>
</tr>

<tr>
  <td>US50</td>
  <td>Cambio de idioma de la interfaz</td>
  <td>
    <b>Como</b> usuario de BevTrace,<br>
    <b>deseo</b> cambiar el idioma de la interfaz entre español e inglés,<br>
    <b>para</b> usar la plataforma en mi idioma preferido.
  </td>
  <td>
    <b>Escenario 1: Idioma cambiado</b><br>
    <b>Dado</b> el usuario se encuentra en cualquier vista de la aplicación,<br>
    <b>Cuando</b> selecciona el idioma en el selector de la barra de navegación,<br>
    <b>Entonces</b> la interfaz muestra los textos en el idioma seleccionado en todas las vistas.<br><br>
    <b>Escenario 2: Idioma persistente</b><br>
    <b>Dado</b> el usuario cambió previamente el idioma,<br>
    <b>Cuando</b> navega a otra vista de la aplicación,<br>
    <b>Entonces</b> la interfaz mantiene el idioma seleccionado.
  </td>
  <td>EP10</td>
</tr>
</table>

### Trazabilidad de criterios de aceptación con la implementación (TB2)

Se contrastaron las 50 User Stories y 12 Technical Stories con los módulos de dominio, controladores y vistas de la revisión de cierre. Se conserva el Product Backlog como especificación de necesidades y se distinguen los criterios implementados de los que requieren verificación de ejecución. La inspección estática permite identificar rutas, operaciones y reglas, pero no acredita por sí sola una prueba de aceptación aprobada. Las referencias de código son [backend](https://github.com/Codecraft-16692/BevTrace-BackEnd/tree/bf7e7f672f61e12c23baaf670e08f903d573a612/src/main/java/com/codecraft/bevtrace/platform) y [frontend](https://github.com/Codecraft-16692/BevTrace-FrontEnd/tree/afe88ec11cc610b7f7fda2962a8b5b0ef4e5ec19/src/app).

| Historias | Elementos de implementación contrastados | Criterios de verificación |
|---|---|---|
| US01, US32 | ProductBatch, ProductBatchesController, POST /batches/receptions | Recibir un lote esperado; verificar stock y estado; rechazar código inválido y recepción repetida. |
| US02, US04, US33 | InventoryReconciliation, InventoryDiscrepancy, InventoryReconciliationsController | Registrar conteo, identificar diferencias, exigir nota al resolver y comprobar bloqueo de confirmación. |
| US03 | WasteRecord, ProductBatch, WasteRecordsController | Registrar merma, validar motivo/cantidad y comprobar stock resultante. |
| US05, US06 | DispatchOrder, DispatchOrdersController, CargoAssignment | Programar una orden y asignar vehículo; verificar stock, disponibilidad y cambios de estado. |
| US07, US08 | cargo-validations, departures, DispatchOrder | Contrastar identificadores; comprobar salida autorizada y rechazo sin validación. |
| US09, US10, US11 | TraceabilityLog, RouteCheckpoint, DeliveryRecord, TraceabilityLogsController | Consultar lecturas y estados; verificar checkpoints y resultado de entrega, incluido rechazo. |
| US12, US13 | TelemetryDevice, DisconnectionPeriod, ConnectivityMonitor | Estado, alerta de desconexión, reingesta y periodos registrados; telemetría simulada. |
| US14, US15, US16 | IncidentRecord, AlertRule, CorrectiveAction, Notification | Detectar, reconocer, registrar acciones, resolver y verificar reapertura y notificaciones internas. |
| US17, US18, US47 | LogisticsReport, Indicators, GET /indicators, POST /logistics-reports | Consultar indicadores y comparar periodos; medir tiempo de generación y comprobar cálculo sin datos. |
| US19, US20 | Landing Page, CTA y correo comercial | Mostrar propuesta y acceso; la captación persistida de correo permanece como alcance comercial por implementar o verificar. |
| TS01, TS02 | GET /batches/{id}, GET /dispatch-orders/{id} | Consultar recurso, stock o estado; comprobar respuesta 200 y caso inexistente. |
| TS03 | DeliveryConfirmed y su event handler interno | El evento interno no es un webhook HTTP saliente; requisito de integración futura. |
| TS04 | GET /route-checkpoints, GET /traceability-logs/{id} | Consultar expediente y filtrar checkpoints; comprobar orden y lista vacía. |
| TS05, US40 | TelemetryDevicesController y formulario de aprovisionamiento | Crear dispositivo, validar identificador y duplicados. |
| TS06, US41 | POST /location-streams, DisconnectionPeriodsController | Crear lectura (201), validar payload y permisos; consultar lecturas y periodos. |
| TS07 | GET /incidents | Filtrar por estado y comprobar lista vacía. |
| TS08 | GET /indicators | Consulta de indicadores identificada; verificar exportación solicitada como requisito diferenciado. |
| US21, US23, US24, TS09 | AuthenticationController, iamGuard, interceptor, sesión JWT | Inicio de sesión, credenciales inválidas, persistencia, cierre de sesión y restricciones por rol; verificar control de reintentos. |
| US22, US25, TS10 | UsersController, POST /users, permissions, revocations | Registrar cuenta, comprobar duplicados y aprobación administrativa; validar respuestas 201/200 y restricciones. |
| US26, US27, US28, US29, US30, TS11, TS12 | Subscription, SubscriptionPlan, Payment, SubscriptionsController, PaymentsController | Listar planes, pago simulado aceptado/rechazado, cancelación, historial y permisos; verificar estados y respuestas. |
| US31 | InventoryCatalog, MatSort, búsqueda y paginación | Ordenar columnas ascendente/descendente y verificar filtros, stock y estado vacío. |
| US34, US35, US36, US37 | DispatchOrdersController, DispatchOrder, DeliveryConfirmedEventHandler | Consultar cola, cambiar prioridad, cancelar y confirmar entrega; comprobar restricciones de estados y efecto en cantidades. |
| US38, US39 | RouteMap, TraceabilityDetail, DeliveryRecord | Consultar mapa esquemático, checkpoints, expediente e historial; probar ausencia de registros. |
| US42, US43, US44, US45, US46 | IncidentsController, AlertRulesController, NotificationsController | Reconocer, resolver con acción correctiva, configurar reglas y consultar/marcar notificaciones. |
| US48 | Contacto comercial de la Landing Page | El listado de suscriptores/solicitudes no se demuestra mediante la página estática; validar el alcance del requisito comercial. |
| US49, US50 | Dashboard, stores y ngx-translate | Consultar resúmenes, estados vacíos y cambio/persistencia de idioma; verificar todas las vistas. |

Las rutas de la tabla se expresan relativas al prefijo `/api/v1`. Para los criterios de rendimiento, experiencia de usuario y datos físicos se requieren casos de prueba y evidencia de ejecución. Las historias de integración externa conservan su objetivo de negocio para próximas iteraciones.
