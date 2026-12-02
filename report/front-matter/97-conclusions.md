# Conclusiones

## Conclusiones y recomendaciones.

### Resultados del ciclo de desarrollo

- Las seis entrevistas de descubrimiento permitieron identificar necesidades de dos segmentos: los jefes y gerentes requieren información consolidada para supervisar la distribución, mientras que los operarios y supervisores necesitan registrar y verificar mercancía con menos retrabajo. Las experiencias reportadas sobre discrepancias, tiempos de despacho y reportes fundamentan el Problem Statement y las decisiones de diseño, sin representar una estimación estadística del mercado.
- El análisis competitivo muestra coincidencias y complementariedades con Verial, Webfleet y SAP EWM. El enfoque de BevTrace consiste en relacionar la operación del almacén con el despacho, la trazabilidad y las incidencias en una experiencia orientada al sector de bebidas. La diferenciación comercial debe verificarse en pilotos, con costos y resultados comparables.
- El Sprint 1 estableció la presencia web inicial y comunicó la propuesta de valor. El Sprint 2 desarrolló la experiencia de aplicación y sus flujos mediante datos de una Mock API. El Sprint 3 integró los Web Services con MySQL y autenticación JWT, trasladando las reglas de negocio y persistencia al backend. El Sprint 4 refinó el catálogo ordenable, el registro de cuentas, los permisos, las rutas semánticas, Swagger, ACL Facades, la compilación y la presentación comercial y legal.
- El modelo pasó de seis contextos logísticos identificados mediante Event Storming a ocho contextos funcionales implementados al incorporar IAM y Subscription. Shared reúne componentes técnicos transversales. Esta organización favorece que cada módulo mantenga responsabilidades explícitas y colabore con los otros mediante interfaces, facades y eventos. Los diagramas iniciales documentan una etapa del diseño y deben mantenerse trazables a la evolución del código.
- La versión de cierre utiliza Angular 22 y Java 27 con Spring Boot 4.1.2. Los repositorios y las evidencias del Capítulo V registran la organización de los servicios REST, el uso de JWT, los adaptadores JPA y la implementación de módulos de logística. La ingesta de telemetría y el pago comercial se demuestran con datos y operaciones simulados, no como instalaciones físicas ni transacciones reales.
- La revisión de User Stories y Technical Stories identifica correspondencia entre los principales flujos y el código. Las condiciones de rendimiento, cobertura completa de casos alternativos, exportaciones e integraciones externas requieren comprobaciones independientes. En particular, un evento de dominio interno de entrega no equivale a la integración HTTP mediante webhook de TS03.
- El equipo consolidó la documentación y la trazabilidad del trabajo mediante GitFlow, Conventional Commits, Pull Requests, matrices de colaboración y versiones acumulativas. Las contribuciones se relacionan con los commits y registros de participación disponibles; la comunicación oral se complementa con las demostraciones y testimonios registrados.

### Contrastación del Lean UX Process

Los supuestos de fragmentación de información, dificultad de conciliación, necesidad de visibilidad y facilidad de adopción encuentran respaldo exploratorio en los registros de descubrimiento. La validación de la propuesta cuenta con una entrevista registrada por segmento en la sección 5.3.2. María López expresó una percepción favorable sobre distribución, lotes y mermas; Lorenzo Soto manifestó una percepción general neutral. Por ello, el contraste de hipótesis diferencia la disponibilidad de una solución, la percepción de usuarios y la comprobación de los umbrales de éxito.

| Hipótesis | Criterio de éxito definido en 1.2.2.3 | Resultado documentado y conclusión |
|---|---|---|
| H1 — Inventario / activación | Al menos 70 % identifica una discrepancia y completa la tarea sin ayuda. | La aplicación dispone de conciliación y gestión de diferencias; la participante de almacén valora funciones de lotes y mermas. La percepción es favorable, pero no existe una medición de la tarea sin ayuda que permita confirmar el umbral. |
| H2 — Despachos / activación | Al menos 70 % programa y consulta un despacho sin ayuda. | La aplicación permite programar, asignar, validar y registrar la salida. La valoración positiva de distribución proviene de almacén y el gerente reporta una percepción neutral. Se requiere medir la tarea con responsables logísticos. |
| H3 — Trazabilidad / uso recurrente | Al menos 80 % identifica estado y checkpoints. | Se dispone de expedientes, mapa esquemático y detalle de checkpoints; el registro de validación no aporta una tasa de aciertos del escenario. La hipótesis permanece abierta a medición. |
| H4 — Telemetría / uso recurrente | Al menos 80 % interpreta correctamente el evento de conectividad en un escenario simulado. | Se dispone de dispositivos, lecturas y periodos de desconexión, con una oportunidad de mejorar el formato temporal. Debe medirse la comprensión del escenario simulado; la integración física corresponde a una etapa posterior. |
| H5 — Incidencias / retención | Al menos 80 % identifica la incidencia y la información necesaria según sus permisos. | Se dispone de reglas, incidencias, reconocimiento, acciones correctivas y notificaciones internas. El registro actual no proporciona la proporción de aciertos ni evidencia de retención comercial. |
| H6 — Analítica / conversión | Al menos 80 % identifica e interpreta los indicadores solicitados. | Se dispone de indicadores y reportes; la percepción neutral del gerente aconseja profundizar en utilidad y claridad. Se requiere una tarea específica de interpretación y una medición de conversión comercial separada. |

Las metas de activación, recurrencia, retención y conversión son resultados de negocio que necesitan medición a lo largo del tiempo. De igual forma, las metas SMART del Impact Mapping (retención del 85 %, reducción del 30 % de errores, trazabilidad del 95 % de despachos y mermas inferiores al 2 %) representan objetivos del primer año, no resultados obtenidos durante los sprints. La evidencia del proyecto respalda la existencia de una solución demostrable y la pertinencia de los problemas explorados; la eficacia cuantitativa se evaluará con una línea base y escenarios comparables.

### Recomendaciones.

- Priorizar la visibilidad de la suscripción vigente y mejorar la conexión entre la advertencia y el detalle de discrepancias. Formatear duraciones de desconexión, reforzar la representación accesible de checkpoints y añadir el nombre del producto al historial de mermas. La revisión de la sección 5.3.3 reconoce las mejoras parciales ya identificadas en el código.
- Ampliar la validación con representantes de ambos segmentos conforme al Statement; registrar para cada tarea su éxito, tiempo, errores, necesidad de ayuda y comentarios. Comparar los resultados con los criterios H1–H6 antes de concluir que se alcanzaron los porcentajes de éxito.
- Consolidar el producto para pilotos de distribución: comprobar reglas de inventario, reservas, cancelaciones, permisos, pagos simulados y cierre de entregas con casos positivos y negativos. Incorporar pruebas de dominio, integración y UI a CI/CD, y conservar sus resultados junto a cada release.
- Evaluar el webhook TS03, las integraciones con sistemas comerciales, la ingesta de telemetría de dispositivos reales y la protección de datos operativos; considerar GS1 para la interoperabilidad de identificadores y eventos de trazabilidad. Priorizar según el valor y costo medido en cada piloto.
- Medir resultados comerciales mediante una línea base: discrepancias por operación, tiempos de preparación y despacho, porcentaje de expedientes completos, tasa de mermas, activación y retención. Utilizar definiciones consistentes y periodos comparables.
- Mantener las imágenes de arquitectura, User Stories, documentación de OpenAPI, despliegue, registro de versiones y evidencias de colaboración sincronizadas con el código. Consolidar las evidencias audiovisuales en el formato solicitado para la entrega y verificar sus permisos de acceso.

## Video About-the-Team.

<p align="justify">
El Video About-the-Team presenta al equipo CodeCraft y el trabajo realizado en el desarrollo de BevTrace. El video inicia con una portada del equipo y escenas de operaciones de almacén que contextualizan el problema logístico que aborda el producto. A continuación, cada integrante brinda su testimonio ante cámara.
</p>

<p align="justify">
Mauricio Castillo resume el concepto de BevTrace, describe sus aportes tanto en la Frontend Web Application como en los Web Services, y finaliza explicando lo que aprendió al desarrollar BevTrace y cómo lo ha implementado y lo seguirá implementando. Enrique Ochoa describe su trabajo en los bounded contexts de Telemetry y Traceability, en Angular y en Spring Boot, el despliegue de los Web Services en Railway, la documentación del Sprint 3 en el informe y las lecciones que preparó para el curso de Java; luego explica cómo el proyecto le permitió comunicarse de forma oral y escrita con distintas audiencias, y las competencias que desarrolló en diseño orientado al dominio, servicios RESTful con seguridad JWT, despliegue en la nube y trabajo colaborativo con GitFlow.
</p>

| Sección | Inicio (hh:mm:ss) |
|:---|:---:|
| Introducción | 00:00:07 |
| Testimonio de Castillo Yataco, Mauricio Sebastian | 00:00:30 |
| Testimonio de Ochoa Prado, Enrique Augusto | 00:01:25 |
| Cierre | 00:02:39 |

<div align="center">
  <img src="../assets/about-the-team.png" alt="Video About-the-Team" width="90%">
  <p><em>Figura: Video About-the-Team del equipo CodeCraft</em></p>
</div>

| Plataforma | Enlace | Duración |
|:---|:---|:---:|
| Microsoft Stream | [Ver video en Microsoft Stream](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202411222_upc_edu_pe/IQCLLyXpAWxoQ7I5Sm77bKbzAamY75xbwK79PrkNYgiEvtw?e=Zfh0AS) | 2:51 |
| YouTube, incrustado en la Landing Page | [Ver video en YouTube](https://youtu.be/MKmzsqJC4GI) | 2:51 |
