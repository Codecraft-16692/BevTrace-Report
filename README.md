<div align="center">

![LogoUPC](report/assets/logos/UPC-logo.png)
# Universidad Peruana de Ciencias Aplicadas
## Facultad de Ingeniería
## Carrera de Ingeniería de Software

**Curso:** 1ASI0729 Desarrollo de Aplicaciones Open Source  
**NRC:** 16692

---

# Informe del Trabajo Final

**Docente:** Velásquez Núñez, Ángel Augusto 
**Equipo:** Codecraft  
**Proyecto:** BevTrace

### Integrantes

| Código     | Apellidos y Nombres                |
|:-----------|:-----------------------------------|
| u202113229 | Castillo Yataco, Mauricio Sebastian|
| U202324461 | Lucas Córdova, Alvar               |
| U202411222 | Ochoa Prado, Enrique Augusto       |
| U20241E096 | Rojas Huaranga, Diego Rances       |
| U20221C554 | Villanueva Rodríguez, Giuseppe Adrián |

**Período:** 2026-20  
**Fecha:** Noviembre 2026

</div>

<div style="page-break-after: always;"></div>

## Registro de Versiones del Informe

| Versión | Fecha | Autor | Descripción de modificación |
| :--- | :--- | :--- | :--- |
| 0.1.0 | 28/08/26 | Castillo Yataco, Mauricio Sebastian | Creación del repositorio y estructura inicial del informe |
| 0.2.0 | 29/08/26 | Ochoa Prado, Enrique Augusto | Capítulo II: análisis competitivo, diseño de entrevistas y Ubiquitous Language |
| 0.3.0 | 30/08/26 | Heredia Hoyos, Danitza Ivonne | Needfinding: entrevistas, user personas, empathy maps y journey maps |
| 0.4.0 | 02/09/26 | Castillo Yataco, Mauricio Sebastian | Capítulo III: product backlog, user stories, épicas e impact map |
| 0.5.0 | 05/09/26 | Heredia Hoyos, Danitza Ivonne | Big Picture EventStorming con capturas del tablero colaborativo |
| 0.6.0 | 08/09/26 | Ochoa Prado, Enrique Augusto | Registro del Student Outcome con códigos de estudiante |
| 1.0.0 | 09/09/26 | Castillo Yataco, Mauricio Sebastian | Primer release de la versión del informe (AV1) |
| 1.1.0 | 05/10/26 | Ochoa Prado, Enrique Augusto | Sección 4.4: wireflows y user flows por user goal, alineados a las rutas del frontend Angular |
| 1.2.0 | 05/10/26 | Heredia Hoyos, Danitza Ivonne | Sección 4.3: Landing Page UI Design y wireframes de la landing de BevTrace |
| 1.3.0 | 06/10/26 | Ochoa Prado, Enrique Augusto | Capítulo V: integración del contenido del Sprint 2 en la estructura de front-matter del informe |
| 1.4.0 | 06/10/26 | Castillo Yataco, Mauricio Sebastian | Sección 5.1: Software Configuration Management actualizado (entornos, repositorios, Jira y convenciones de código) |
| 1.5.0 | 07/10/26 | Heredia Hoyos, Danitza Ivonne | Sección 5.2.1: registro del Sprint 1 (Landing Page de BevTrace) y actualización del control de versiones |
| 1.6.0 | 07/10/26 | Ochoa Prado, Enrique Augusto | Student Outcome: entradas TB1 de cada integrante por bounded context y conclusiones del parcial, en ambos criterios |
| 1.7.0 | 08/10/26 | Ochoa Prado, Enrique Augusto | Sección 5.2.2.8: Team Collaboration Insights con las métricas de colaboración del repositorio del Sprint 2 |
| 1.8.0 | 08/10/26 | Castillo Yataco, Mauricio Sebastian | Sección 5.2.2: Sprint 2 completa (planning, LACX, sprint backlog con Jira, evidencias de desarrollo, ejecución, servicios y despliegue) |
| 1.9.0 | 08/10/26 | Ochoa Prado, Enrique Augusto | Conclusiones y recomendaciones correspondientes a la entrega TB1 |
| 2.0.0 | 08/10/26 | Ochoa Prado, Enrique Augusto | Entrega de la segunda versión del informe (TB1) |
| 2.0.1 | 04/11/26 | Castillo Yataco, Mauricio Sebastian | Capítulo IV: actualización de las imágenes de los diagramas de contenedores y componentes |
| 2.1.0 | 10/11/26 | Ochoa Prado, Enrique Augusto | Corrección de los datos del curso 1ASI0729 en la carátula y los anexos, y sincronización del Student Outcome 3 con el contenido del README |
| 2.2.0 | 10/11/26 | Ochoa Prado, Enrique Augusto | Sección 5.2.3 Sprint 3: Sprint Planning 3, Aspect Leaders and Collaborators, Sprint Backlog 3 y evidencias de desarrollo, ejecución, documentación de servicios, despliegue y colaboración |
| 2.3.0 | 14/11/26 | Ochoa Prado, Enrique Augusto | Evidencias de despliegue en Vercel (5.2.3.7), sección 5.1.4, estructura de 5.4 y Video About-the-Team, bibliografía del Sprint 3, índice completo y corrección de enlaces a los repositorios |
| 2.4.0 | 14/11/26 | Castillo Yataco, Mauricio Sebastian | Sección 5.3: diseño de entrevistas de validación, registro de entrevistas y evaluación según heurísticas de BevTrace Web |
| 2.5.0 | 14/11/26 | Ochoa Prado, Enrique Augusto | Títulos alineados a la plantilla del informe, entradas AV2 del Student Outcome y registro de la entrega AV2 en el README |
| 2.6.0 | 14/11/26 | Ochoa Prado, Enrique Augusto | Sección 5.4 Video About-the-Product con descripción, captura y enlaces, y tablero del Sprint 3 en Jira en la sección 5.2.3.3 |
| 2.7.0 | 14/11/26 | Ochoa Prado, Enrique Augusto | Sección 5.2.3: endpoints con nombres de recurso en plural en la documentación de servicios (88 endpoints), nuevas capturas de registrations y tokens, y commits de la rama feat/rest-resource-naming en las evidencias de desarrollo |
| 2.7.1 | 14/11/26 | Ochoa Prado, Enrique Augusto | Carátula: facultad y fecha de la entrega AV2 |
| 2.7.2 | 14/11/26 | Ochoa Prado, Enrique Augusto | Carátula, perfiles del equipo y Sprint 3 actualizados con los integrantes actuales |
| 2.8.0 | 15/11/26 | Ochoa Prado, Enrique Augusto | Sección Video About-the-Team con resumen, secuencia de contenido, cuadro representativo y enlaces |
| 2.9.0 | 15/11/26 | Ochoa Prado, Enrique Augusto | Student Outcome: entradas AV2 de Castillo Yataco, Mauricio Sebastian y conclusiones AV2 del equipo en ambos criterios |
| 2.10.0 | 15/11/26 | Ochoa Prado, Enrique Augusto | Anexo A: enlace al video de exposición del AV2 |
| 2.11.0 | 15/11/26 | Ochoa Prado, Enrique Augusto | Capítulo 5.3.2: datos, fechas y resúmenes de las entrevistas de validación E1 |
| 2.11.1 | 15/11/26 | Ochoa Prado, Enrique Augusto | Capítulo 5.3.2: se retiran las filas de entrevistas E2 no realizadas |
| 2.12.0 | 15/11/26 | Ochoa Prado, Enrique Augusto | Conclusiones y recomendaciones actualizadas con los resultados del Sprint 3, las entrevistas de validación y la evaluación heurística |
| 3.0.0 | 15/11/26 | Ochoa Prado, Enrique Augusto | Entrega de la tercera versión del informe (AV2) |
| 3.0.1 | 15/11/26 | Ochoa Prado, Enrique Augusto | Student Outcome: cierre de la tabla y párrafo introductorio según el Anexo A del enunciado |
| 3.1.0 | 26/11/26 | Ochoa Prado, Enrique Augusto | Sección 4.8.1: diagramas de base de datos sin llaves foráneas entre Bounded Contexts |
| 3.1.1 | 26/11/26 | Ochoa Prado, Enrique Augusto | Sección 4.8.1: diagramas de base de datos separados para los Bounded Contexts IAM y Subscription |
| 3.2.0 | 27/11/26 | Ochoa Prado, Enrique Augusto | Sección 5.2.3.3: Sprint Backlog 3 con tareas de ingeniería estimadas entre 4 y 8 horas |
| 3.3.0 | 27/11/26 | Ochoa Prado, Enrique Augusto | Sección 5.2.2.3: Sprint Backlog 2 con tareas de ingeniería estimadas entre 4 y 8 horas |
| 3.3.1 | 01/12/26 | Ochoa Prado, Enrique Augusto | Sección 4.6.3: la Landing Page muestra un correo de contacto y no se comunica con la API Application |
| 3.4.0 | 01/12/26 | Ochoa Prado, Enrique Augusto | Sección 4.6.3: contenedores y tecnologías alineados con el container diagram (Web Service, Angular 22, Java 27 con Spring Boot 4.1.2 y Spring Data JPA) |
| 3.5.0 | 01/12/26 | Ochoa Prado, Enrique Augusto | Sección 4.6.4: descripción de los componentes de la BevTrace API y del BevTrace Web Client según los component diagrams |
| 3.6.0 | 01/12/26 | Ochoa Prado, Enrique Augusto | Portada, README y sección 1.1.2: incorporación de Alvar Lucas Córdova, Giuseppe Adrián Villanueva Rodríguez y Diego Rances Rojas Huaranga al equipo |
| 3.6.1 | 01/12/26 | Ochoa Prado, Enrique Augusto | Sección 2.2: corrección de los nombres de los entrevistados Cristopher Vilchez y Franco Gabriel Huang Liu y del distrito San Miguel |
| 3.7.0 | 02/12/26 | Ochoa Prado, Enrique Augusto | Sección 5.2.4.1: Sprint Planning 4 con el Sprint Goal del Sprint 4 |
| 3.8.0 | 02/12/26 | Ochoa Prado, Enrique Augusto | Sección 5.2.4: introducción, Aspect Leaders and Collaborators, Sprint Backlog 4, evidencias de desarrollo, ejecución, documentación de servicios y despliegue, y Team Collaboration Insights del Sprint 4 |
| 3.8.1 | 02/12/26 | Ochoa Prado, Enrique Augusto | Sección 5.2.2.5: enlace del video de navegación del Sprint 2 |
| 3.9.0 | 02/12/26 | Ochoa Prado, Enrique Augusto | Sección 5.2.4.2: usuarios de GitHub de Alvar Lucas Córdova y Diego Rances Rojas Huaranga; Student Outcome: filas del TB2 para los cinco integrantes |
| 3.10.0 | 02/12/26 | Ochoa Prado, Enrique Augusto | Sección 5.2.4: tareas T420 y T421 finalizadas, commits del 02/12/2026 y evidencias actualizadas de la Landing Page |
| 3.11.0 | 02/12/26 | Ochoa Prado, Enrique Augusto | Introducciones de las secciones 2.3, 2.3.1, 2.3.3, 2.3.4, Capítulo III, 3.1, 4.6, 4.7 y 4.8; tabla única de Epics y Stories en 3.1; Business Goals en 3.2; enlace y captura de Jira en 3.3; SEO Tags y Meta Tags del Landing Page y la Web Application en 4.2.3; tabla de contenido en el README y registro de versiones en orden cronológico |
| 3.12.0 | 02/12/26 | Lucas Córdova, Alvar | Capítulo I: revisión de Startup Profile, problemática, alcance, Lean UX y segmentos objetivo; README: índice navegable y referencias a las secciones vigentes. |
| 3.13.0 | 02/12/26 | Lucas Córdova, Alvar | Capítulo II: guía de entrevistas, registro de evidencias, análisis estadístico de las seis entrevistas y Ubiquitous Language contrastado con el código; Capítulo IV: introducción y alcance de diseño y prototipado; Capítulo V: recuperación del Sprint 1; conclusiones del Sprint 4 y requisito de evidencia TB2 en anexos. |
| 3.14.0 | 02/12/26 | Lucas Córdova, Alvar | Integración de las correcciones de develop; User Task Matrix comparativa; ampliación del Sprint 1 con evidencia histórica y limitaciones; actualización del índice, registro de versiones y sincronización del README. |
| 3.15.0 | 02/12/26 | Lucas Córdova, Alvar | Student Outcome: formato de tres columnas y aportes del TB2 vinculados a evidencias; Project Report Collaboration Insights y Sprint 4: contribuciones de los integrantes contrastadas con el historial de repositorios. |
| 3.16.0 | 02/12/26 | Lucas Córdova, Alvar | Capítulo II: análisis competitivo y estrategias fundamentadas en fuentes oficiales y capacidades implementadas; Capítulo III: revisión de 50 User Stories y 12 Technical Stories, criterios corregidos y trazabilidad con el código. |
| 3.17.0 | 02/12/26 | Lucas Córdova, Alvar | Capítulos IV y V: evolución del modelo a ocho contextos funcionales, revisión estática de heurísticas, ajuste de la descripción About-the-Product, conclusiones contrastadas con Lean UX y ampliación de bibliografía; sincronización del README. |
| 3.18.0 | 02/12/26 | Ochoa Prado, Enrique Augusto | Video About-the-Team: versión del TB2 con resumen del proceso de trabajo, secuencia de testimonios, portada y enlaces de Microsoft Stream y YouTube |
| 3.19.0 | 02/12/26 | Ochoa Prado, Enrique Augusto | Sección 5.2.4.3: enlace del tablero del Sprint 4 en Jira; Sección 4.7: alineación con los ocho Bounded Contexts; Student Outcome, 1.2, 2.1, 2.5, 3.1, 5.3 y conclusiones: redacción directa de aportes, implementación y hallazgos |
| 3.20.0 | 02/12/26 | Ochoa Prado, Enrique Augusto | Sección 3.3: captura del Product Backlog en Jira; Sección 5.1: versiones de Java 27 y Spring Boot 4.1.2 de los Web Services |
| 3.21.0 | 02/12/26 | Ochoa Prado, Enrique Augusto | Anexo A: enlace del video de exposición del TB2 |
| 3.22.0 | 02/12/26 | Ochoa Prado, Enrique Augusto | Sección 5.2.4.8 y Project Report Collaboration Insights: capturas de GitHub Insights del TB2 y registro de las entrevistas de validación de Diego Rojas |


<div style="page-break-after: always;"></div>

## Project Report Collaboration Insights


**URL del repositorio del informe:** https://github.com/Codecraft-16692/BevTrace-Report

<div align="center">
  <img src="report/assets/Collab_insight_av1.png" width="700">
</div>

<p align="center"><i>Insights de colaboración del equipo CodeCraft en el repositorio del informe para la entrega AV1.</i></p>

<div align="center">
  <img src="report/assets/Collab_insight_av2.png" width="700">
</div>

<p align="center"><i>Insights de colaboración del equipo CodeCraft en el repositorio del informe para la entrega AV2.</i></p>

<div align="center">
  <img src="report/assets/Collab_insight_tb2.png" width="700">
</div>

<p align="center"><i>Insights de colaboración del equipo CodeCraft en el repositorio del informe para la entrega TB2.</i></p>

### TB2 — Colaboración y trazabilidad del informe

Durante el TB2 (26/11/2026–02/12/2026), el equipo refinó las entregas anteriores y documentó las mejoras del Sprint 4. El historial de los cuatro repositorios permite distinguir los cambios de implementación de los cambios del informe. Los siguientes commits son referencias representativas de los aportes, no una medición de esfuerzo basada únicamente en cantidad de commits.

| Integrante | Actividades documentadas | Evidencias |
|---|---|---|
| Castillo Yataco, Mauricio Sebastian | Modernización del framework y entorno de compilación; actualización de los diagramas C4, del prototipo, del equipo en la home y de los enlaces de validación. | [C4](https://github.com/Codecraft-16692/BevTrace-Report/commit/a8487258), [prototipo](https://github.com/Codecraft-16692/BevTrace-Report/commit/b1c28870), [validación](https://github.com/Codecraft-16692/BevTrace-Report/commit/d25005b8), [backend](https://github.com/Codecraft-16692/BevTrace-BackEnd/commit/5f720b6f), [frontend](https://github.com/Codecraft-16692/BevTrace-FrontEnd/commit/27c2f239). |
| Lucas Córdova, Alvar | Revisión de Lean UX, entrevistas, lenguaje del dominio, matriz de tareas, Sprint 1, conclusiones, índice y registro; integración del informe. | [PR #47](https://github.com/Codecraft-16692/BevTrace-Report/pull/47), [análisis de entrevistas](https://github.com/Codecraft-16692/BevTrace-Report/commit/51b296d), [Ubiquitous Language](https://github.com/Codecraft-16692/BevTrace-Report/commit/b3ed9f9), [Sprint 1](https://github.com/Codecraft-16692/BevTrace-Report/commit/131b3fb). |
| Ochoa Prado, Enrique Augusto | Planificación y documentación del Sprint 4, backlog, evidencia de servicios, ajustes de estructura y SEO; registro de usuarios, permisos, footer y refinamientos de Landing Page. | [PR #46](https://github.com/Codecraft-16692/BevTrace-Report/pull/46), [Sprint Goal](https://github.com/Codecraft-16692/BevTrace-Report/commit/a7e6beb7), [registro REST](https://github.com/Codecraft-16692/BevTrace-BackEnd/commit/cef7ac56), [footer](https://github.com/Codecraft-16692/BevTrace-FrontEnd/commit/d830b304), [CTA](https://github.com/Codecraft-16692/BevTrace-LandingPage/commit/2a5bce61). |
| Rojas Huaranga, Diego Rances | Realización y registro de las entrevistas de validación de la sección 5.3, con los datos de los entrevistados, los resúmenes y los enlaces a los videos. | [Entrevista E2](https://github.com/Codecraft-16692/BevTrace-Report/commit/0098cac07f2312cd1737a6e9505ff511e23d734b), [registro de entrevistas](https://github.com/Codecraft-16692/BevTrace-Report/commit/7a358c045d9d35485ab9c47fa39e1e7008a35710), [resúmenes y enlaces](https://github.com/Codecraft-16692/BevTrace-Report/commit/6061ae50f960daa7416f127a8dc5b0821db1c571) |
| Villanueva Rodríguez, Giuseppe Adrián | Mejora de los enlaces de entrevistas; rutas semánticas, Swagger, ACL, Maven Wrapper, ordenamiento del catálogo, íconos y menú móvil. | [Entrevistas](https://github.com/Codecraft-16692/BevTrace-Report/commit/6640546e), [API](https://github.com/Codecraft-16692/BevTrace-BackEnd/commit/652ec741), [ACL](https://github.com/Codecraft-16692/BevTrace-BackEnd/commit/f39c7f3a), [inventario](https://github.com/Codecraft-16692/BevTrace-FrontEnd/commit/ec94fa37), [Landing Page](https://github.com/Codecraft-16692/BevTrace-LandingPage/commit/5e280ef6). |

**Historial de colaboración:** [Report](https://github.com/Codecraft-16692/BevTrace-Report/commits/develop/) · [Backend](https://github.com/Codecraft-16692/BevTrace-BackEnd/commits/develop/) · [Frontend](https://github.com/Codecraft-16692/BevTrace-FrontEnd/commits/develop/) · [Landing Page](https://github.com/Codecraft-16692/BevTrace-LandingPage/commits/develop/).

Los registros y Pull Requests permiten revisar las modificaciones de cada artefacto, así como la integración de las correcciones de manera colaborativa. Las capturas de Contributors corresponden a los registros de GitHub del periodo de entrega.


<div style="page-break-after: always;"></div>

## Contenido

---

- [Registro de Versiones del Informe](report/front-matter/02-version-control.md)
- [Project Report Collaboration Insights](report/front-matter/03-project-report-collaboration-insights.md)
- [Student Outcome](report/front-matter/05-StudentOutcome.md)

---

## Capítulo I: Introducción
- [1.1. Startup Profile](report/front-matter/11-chapter_1.1.md)
  - [1.1.1. Descripción de la Startup](report/front-matter/11-chapter_1.1.md#111-descripción-de-la-startup)
  - [1.1.2. Perfiles de integrantes del equipo](report/front-matter/11-chapter_1.1.md#112-perfiles-de-integrantes-del-equipo)
- [1.2. Solution Profile](report/front-matter/12-chapter_1.2.md)
  - [1.2.1. Antecedentes y problemática](report/front-matter/12-chapter_1.2.md#121-antecedentes-y-problemática)
  - [1.2.2. Lean UX Process](report/front-matter/12-chapter_1.2.md#122-lean-ux-process)
    - [1.2.2.1. Lean UX Problem Statements](report/front-matter/12-chapter_1.2.md#1221-lean-ux-problem-statements)
    - [1.2.2.2. Lean UX Assumptions](report/front-matter/12-chapter_1.2.md#1222-lean-ux-assumptions)
    - [1.2.2.3. Lean UX Hypothesis Statements](report/front-matter/12-chapter_1.2.md#1223-lean-ux-hypothesis-statements)
    - [1.2.2.4. Lean UX Canvas](report/front-matter/12-chapter_1.2.md#1224-lean-ux-canvas)
- [1.3. Segmentos objetivo](report/front-matter/13-chapter_1.3.md)

---

## Capítulo II: Requirements Elicitation & Analysis
- [2.1. Competidores](report/front-matter/21-chapter_2.1.md)
  - [2.1.1. Análisis competitivo](report/front-matter/21-chapter_2.1.md#211-análisis-competitivo)
  - [2.1.2. Estrategias y tácticas frente a competidores](report/front-matter/21-chapter_2.1.md#212-estrategias-y-tácticas-frente-a-competidores)
- [2.2. Entrevistas](report/front-matter/22-chapter_2.2.md)
  - [2.2.1. Diseño de entrevistas](report/front-matter/22-chapter_2.2.md#221-diseño-de-entrevistas)
  - [2.2.2. Registro de entrevistas](report/front-matter/22-chapter_2.2.md#222-registro-de-entrevistas)
  - [2.2.3. Análisis de entrevistas](report/front-matter/22-chapter_2.2.md#223-análisis-de-entrevistas)
- [2.3. Needfinding](report/front-matter/23-chapter_2.3.md)
  - [2.3.1. User Personas](report/front-matter/23-chapter_2.3.md#231-user-personas)
  - [2.3.2. User Task Matrix](report/front-matter/23-chapter_2.3.md#232-user-task-matrix)
  - [2.3.3. User Journey Mapping](report/front-matter/23-chapter_2.3.md#233-user-journey-mapping)
  - [2.3.4. Empathy Mapping](report/front-matter/23-chapter_2.3.md#234-empathy-mapping)
- [2.4. Big Picture Event Storming](report/front-matter/24-chapter_2.4.md)
- [2.5. Ubiquitous Language](report/front-matter/25-chapter_2.5.md)

---

## Capítulo III: Requirements Specification
- [3.1. User Stories](report/front-matter/31-chapter_3.1.md)
- [3.2. Impact Mapping](report/front-matter/32-chapter_3.2.md)
- [3.3. Product Backlog](report/front-matter/33-chapter_3.3.md)

---

## Capítulo IV: Product Design
- [4.1. Style Guidelines](report/front-matter/41-chapter_4.1.md)
  - [4.1.1. General Style Guidelines](report/front-matter/41-chapter_4.1.md#411-general-style-guidelines)
  - [4.1.2. Web Style Guidelines](report/front-matter/41-chapter_4.1.md#412-web-style-guidelines)
- [4.2. Information Architecture](report/front-matter/42-chapter_4.2.md)
  - [4.2.1. Organization Systems](report/front-matter/42-chapter_4.2.md#421-organization-systems)
  - [4.2.2. Labeling Systems](report/front-matter/42-chapter_4.2.md#422-labeling-systems)
  - [4.2.3. SEO Tags and Meta Tags](report/front-matter/42-chapter_4.2.md#423-seo-tags-and-meta-tags)
  - [4.2.4. Searching Systems](report/front-matter/42-chapter_4.2.md#424-searching-systems)
  - [4.2.5. Navigation Systems](report/front-matter/42-chapter_4.2.md#425-navigation-systems)
- [4.3. Landing Page UI Design](report/front-matter/43-chapter_4.3.md)
  - [4.3.1. Landing Page Wireframe](report/front-matter/43-chapter_4.3.md#431-landing-page-wireframe)
  - [4.3.2. Landing Page Mock-up](report/front-matter/43-chapter_4.3.md#432-landing-page-mock-up)
- [4.4. Web Applications UX/UI Design](report/front-matter/44-chapter_4.4.md)
  - [4.4.1. Web Applications Wireframes](report/front-matter/44-chapter_4.4.md#441-web-applications-wireframes)
  - [4.4.2. Web Applications Wireflow Diagrams](report/front-matter/44-chapter_4.4.md#442-web-applications-wireflow-diagrams)
  - [4.4.3. Web Applications Mock-ups](report/front-matter/44-chapter_4.4.md#443-web-applications-mock-ups)
  - [4.4.4. Web Applications User Flow Diagrams](report/front-matter/44-chapter_4.4.md#444-web-applications-user-flow-diagrams)
- [4.5. Web Applications Prototyping](report/front-matter/45-chapter_4.5.md)
- [4.6. Domain-Driven Software Architecture](report/front-matter/46-chapter_4.6.md)
  - [4.6.1. Design-Level Event Storming](report/front-matter/46-chapter_4.6.md#461-design-level-event-storming)
  - [4.6.2. Software Architecture Context Diagram](report/front-matter/46-chapter_4.6.md#462-software-architecture-context-diagram)
  - [4.6.3. Software Architecture Container Diagrams](report/front-matter/46-chapter_4.6.md#463-software-architecture-container-diagrams)
  - [4.6.4. Software Architecture Components Diagrams](report/front-matter/46-chapter_4.6.md#464-software-architecture-components-diagrams)
- [4.7. Software Object-Oriented Design](report/front-matter/47-chapter_4.7.md)
  - [4.7.1. Class Diagrams](report/front-matter/47-chapter_4.7.md#471-class-diagrams)
- [4.8. Database Design](report/front-matter/48-chapter_4.8.md)
  - [4.8.1. Database Diagrams](report/front-matter/48-chapter_4.8.md#481-database-diagrams)

---

## Capítulo V: Product Implementation, Validation & Deployment
- [5.1. Software Configuration Management](report/front-matter/51-chapter_5.1.md)
  - [5.1.1. Software Development Environment Configuration](report/front-matter/51-chapter_5.1.md#511-software-development-environment-configuration)
  - [5.1.2. Source Code Management](report/front-matter/51-chapter_5.1.md#512-source-code-management)
  - [5.1.3. Source Code Style Guide & Conventions](report/front-matter/51-chapter_5.1.md#513-source-code-style-guide--conventions)
  - [5.1.4. Software Deployment Configuration](report/front-matter/51-chapter_5.1.md#514-software-deployment-configuration)
- [5.2. Landing Page, Services & Applications Implementation](report/front-matter/52-chapter_5.2.md)
  - [5.2.1. Sprint 1](report/front-matter/52-chapter_5.2.md#521-sprint-1)
    - [5.2.1.1. Sprint Planning 1](report/front-matter/52-chapter_5.2.md#5211-sprint-planning-1)
    - [5.2.1.2. Aspect Leaders and Collaborators](report/front-matter/52-chapter_5.2.md#5212-aspect-leaders-and-collaborators)
    - [5.2.1.3. Sprint Backlog 1](report/front-matter/52-chapter_5.2.md#5213-sprint-backlog-1)
    - [5.2.1.4. Development Evidence for Sprint Review](report/front-matter/52-chapter_5.2.md#5214-development-evidence-for-sprint-review)
    - [5.2.1.5. Execution Evidence for Sprint Review](report/front-matter/52-chapter_5.2.md#5215-execution-evidence-for-sprint-review)
    - [5.2.1.6. Services Documentation Evidence for Sprint Review](report/front-matter/52-chapter_5.2.md#5216-services-documentation-evidence-for-sprint-review)
    - [5.2.1.7. Software Deployment Evidence for Sprint Review](report/front-matter/52-chapter_5.2.md#5217-software-deployment-evidence-for-sprint-review)
    - [5.2.1.8. Team Collaboration Insights during Sprint](report/front-matter/52-chapter_5.2.md#5218-team-collaboration-insights-during-sprint)
  - [5.2.2. Sprint 2](report/front-matter/52-chapter_5.2.md#522-sprint-2)
    - [5.2.2.1. Sprint Planning 2](report/front-matter/52-chapter_5.2.md#5221-sprint-planning-2)
    - [5.2.2.2. Aspect Leaders and Collaborators](report/front-matter/52-chapter_5.2.md#5222-aspect-leaders-and-collaborators)
    - [5.2.2.3. Sprint Backlog 2](report/front-matter/52-chapter_5.2.md#5223-sprint-backlog-2)
    - [5.2.2.4. Development Evidence for Sprint Review](report/front-matter/52-chapter_5.2.md#5224-development-evidence-for-sprint-review)
    - [5.2.2.5. Execution Evidence for Sprint Review](report/front-matter/52-chapter_5.2.md#5225-execution-evidence-for-sprint-review)
    - [5.2.2.6. Services Documentation Evidence for Sprint Review](report/front-matter/52-chapter_5.2.md#5226-services-documentation-evidence-for-sprint-review)
    - [5.2.2.7. Software Deployment Evidence for Sprint Review](report/front-matter/52-chapter_5.2.md#5227-software-deployment-evidence-for-sprint-review)
    - [5.2.2.8. Team Collaboration Insights during Sprint](report/front-matter/52-chapter_5.2.md#5228-team-collaboration-insights-during-sprint)
  - [5.2.3. Sprint 3](report/front-matter/52-chapter_5.2.md#523-sprint-3)
    - [5.2.3.1. Sprint Planning 3](report/front-matter/52-chapter_5.2.md#5231-sprint-planning-3)
    - [5.2.3.2. Aspect Leaders and Collaborators](report/front-matter/52-chapter_5.2.md#5232-aspect-leaders-and-collaborators)
    - [5.2.3.3. Sprint Backlog 3](report/front-matter/52-chapter_5.2.md#5233-sprint-backlog-3)
    - [5.2.3.4. Development Evidence for Sprint Review](report/front-matter/52-chapter_5.2.md#5234-development-evidence-for-sprint-review)
    - [5.2.3.5. Execution Evidence for Sprint Review](report/front-matter/52-chapter_5.2.md#5235-execution-evidence-for-sprint-review)
    - [5.2.3.6. Services Documentation Evidence for Sprint Review](report/front-matter/52-chapter_5.2.md#5236-services-documentation-evidence-for-sprint-review)
    - [5.2.3.7. Software Deployment Evidence for Sprint Review](report/front-matter/52-chapter_5.2.md#5237-software-deployment-evidence-for-sprint-review)
    - [5.2.3.8. Team Collaboration Insights during Sprint](report/front-matter/52-chapter_5.2.md#5238-team-collaboration-insights-during-sprint)
  - [5.2.4. Sprint 4](report/front-matter/52-chapter_5.2.md#524-sprint-4)
    - [5.2.4.1. Sprint Planning 4](report/front-matter/52-chapter_5.2.md#5241-sprint-planning-4)
    - [5.2.4.2. Aspect Leaders and Collaborators](report/front-matter/52-chapter_5.2.md#5242-aspect-leaders-and-collaborators)
    - [5.2.4.3. Sprint Backlog 4](report/front-matter/52-chapter_5.2.md#5243-sprint-backlog-4)
    - [5.2.4.4. Development Evidence for Sprint Review](report/front-matter/52-chapter_5.2.md#5244-development-evidence-for-sprint-review)
    - [5.2.4.5. Execution Evidence for Sprint Review](report/front-matter/52-chapter_5.2.md#5245-execution-evidence-for-sprint-review)
    - [5.2.4.6. Services Documentation Evidence for Sprint Review](report/front-matter/52-chapter_5.2.md#5246-services-documentation-evidence-for-sprint-review)
    - [5.2.4.7. Software Deployment Evidence for Sprint Review](report/front-matter/52-chapter_5.2.md#5247-software-deployment-evidence-for-sprint-review)
    - [5.2.4.8. Team Collaboration Insights during Sprint](report/front-matter/52-chapter_5.2.md#5248-team-collaboration-insights-during-sprint)
- [5.3. Validation Interviews](report/front-matter/53-chapter_5.3.md)
  - [5.3.1. Diseño de Entrevistas](report/front-matter/53-chapter_5.3.md#531-diseño-de-entrevistas)
  - [5.3.2. Registro de Entrevistas](report/front-matter/53-chapter_5.3.md#532-registro-de-entrevistas)
  - [5.3.3. Evaluaciones según heurísticas](report/front-matter/53-chapter_5.3.md#533-evaluaciones-según-heurísticas)
- [5.4. Video About-the-Product](report/front-matter/54-chapter_5.4.md)

---

## Cierre
- [Conclusiones](report/front-matter/97-conclusions.md)
  - [Conclusiones y recomendaciones](report/front-matter/97-conclusions.md#conclusiones-y-recomendaciones)
  - [Video About-the-Team](report/front-matter/97-conclusions.md#video-about-the-team)
- [Bibliografía](report/front-matter/98-bibliographic_references.md)
- [Anexos](report/front-matter/99-annexes.md)

<div style="page-break-after: always;"></div>

## Contenido Student Outcome

El curso contribuye al cumplimiento del Student Outcome ABET:
ABET – EAC - Student Outcome 3

Criterio: Capacidad de comunicarse efectivamente con un rango de audiencias.
En el siguiente cuadro se describe las acciones realizadas y enunciados de conclusiones por parte del grupo, que permiten sustentar el haber alcanzado el logro del ABET – EAC - Student Outcome 3.

<table>
  <thead><tr><th>Criterio específico</th><th>Acciones realizadas</th><th>Conclusiones</th></tr></thead>
  <tbody>
    <tr><td>Comunica oralmente con efectividad a diferentes rangos de audiencia.</td><td><strong>Castillo Yataco, Mauricio Sebastian</strong><br><b>AV1:</b> Desarrollo del Capitulo 1 y 2 y Diagramas de clase y base de datos<br><br><b>TB1:</b> Lideré el diseño UX/UI de BevTrace y la implementación del bounded context de Inventory Management (registro de lotes, mermas y conciliación de inventario), además de la elaboración de wireframes y mockups.<br><br><b>AV2:</b> Elaboré el video About-the-Product de BevTrace, presentando con un tono promocional el problema del segmento, el modelo de negocio por suscripción y las principales funciones de la plataforma para clientes potenciales. En mi testimonio del video About-the-Team expliqué el concepto de BevTrace, mis aportes en la Frontend Web Application y en los Web Services, y lo aprendido durante su desarrollo. Grabé las lecciones 3, 4 y 5 del curso de Fundamentos de Java, explicando estructuras de control, métodos e introducción a la programación orientada a objetos a estudiantes de secundaria.<br><br><b>TB2:</b> Organiz&#243; material de prototipado y actualiz&#243; los registros de las entrevistas de validaci&#243;n, actividades que sirven de apoyo para explicar los flujos de BevTrace y la retroalimentaci&#243;n de usuarios. Evidencias: commits b1c28870 y d25005b8 del informe. Explic&#243; estos resultados en su testimonio del video About-the-Team.<br><br><hr><br><strong>Lucas C&#243;rdova, Alvar</strong><br><b>TB2:</b> Prepar&#243; la explicaci&#243;n de la problem&#225;tica, los resultados de las entrevistas, la matriz de tareas y el alcance del Sprint 1, organizando el contenido para su sustentaci&#243;n ante una audiencia acad&#233;mica. Evidencia: PR #47 y sus commits. Adem&#225;s, elabor&#243; el video de navegaci&#243;n del Sprint 4.<br><br><hr><br><strong>Ochoa Prado, Enrique Augusto</strong><br><b>AV1:</b> Desarrollo del capitulo 4<br><br><b>TB1:</b> Lideré la implementación del frontend Angular por bounded contexts, la elaboración de los wireflows y user flows por objetivo de usuario y la coordinación del equipo.<br><br><b>AV2:</b> Coordiné con Mauricio el despliegue de los Web Services en Railway y la conexión de la aplicación web con la API real, incluyendo las variables de entorno y los orígenes permitidos para el frontend. Comuniqué al equipo el ajuste de permisos por rol en la salida de despachos y en el registro de mermas detectado durante las pruebas en producción. Grabé las lecciones 1, 2 y 6 del curso de Fundamentos de Java, explicando conceptos de programación, errores comunes y buenas prácticas con ejemplos simples para estudiantes de secundaria sin experiencia previa.<br><br><b>TB2:</b> Formul&#243; el Sprint Goal, organiz&#243; las evidencias de ejecuci&#243;n y document&#243; las operaciones y servicios REST para explicar a una audiencia acad&#233;mica el alcance del incremento. Evidencias: commits a7e6beb7, cc033b2d y ec8c9c80 del informe. Estos artefactos sirven de apoyo a la sustentaci&#243;n oral del TB2.<br><br><hr><br><strong>Rojas Huaranga, Diego Rances</strong><br><b>TB2:</b> Apoy&#243; las actividades de entrevistas, seg&#250;n el registro del equipo en la secci&#243;n 5.2.4.8. Realiz&#243; entrevistas de validaci&#243;n con usuarios de los segmentos objetivo y present&#243; su aporte en su testimonio del video About-the-Team.<br><br><hr><br><strong>Villanueva Rodr&#237;guez, Giuseppe Adri&#225;n</strong><br><b>TB2:</b> Organiz&#243; los enlaces y recursos de entrevistas y refin&#243; la documentaci&#243;n de Swagger, preparando material que facilita explicar a usuarios y desarrolladores la navegaci&#243;n y el consumo de los servicios. Evidencias: 6640546e y 52689178 del informe, 652ec741 del backend. Present&#243; su aporte en su testimonio del video About-the-Team.<br><br><hr><br><strong>Heredia Hoyos, Danitza Ivonne (participación histórica, entregas anteriores)</strong><br><b>AV1:</b> Desarrollo del Capitulo 1 y revisión de preguntas de las entrevistas y capitulo 4<br><br><b>TB1:</b> Lideré el Event Storming a nivel de diseño y la implementación del bounded context de Incident & Alert Management, y participé en la recolección de requerimientos mediante entrevistas.</td><td><b>AV1:</b> El equipo evidenció una comunicación oral efectiva al sustentar los capítulos que cada integrante desarrolló, logrando explicar con claridad tanto los fundamentos del negocio (Startup Profile, análisis de requisitos) como las decisiones técnicas derivadas de ellos (diagramas de clases, base de datos, diseño de producto). La distribución de capítulos entre los integrantes permitió que cada uno dominara su segmento y lo comunicara de forma coherente ante la audiencia, evidenciando comprensión real del contenido más allá de una simple lectura del informe.<br><br><b>TB1:</b> Durante la exposición del TB1, cada integrante explicó de forma oral el bounded context a su cargo (inventario, despachos, trazabilidad, telemetría, incidencias, analítica, IAM y suscripción), sus decisiones de diseño y la arquitectura por contextos del frontend Angular, comunicando con claridad el flujo de atención completo de BevTrace ante la audiencia.<br><br><b>AV2:</b> En el AV2 el equipo comunicó de forma oral sus resultados a audiencias distintas: a clientes potenciales mediante el video About-the-Product, a la comunidad académica mediante los testimonios del video About-the-Team, y a estudiantes de secundaria sin experiencia en programación mediante las lecciones en video del curso de Fundamentos de Java, adaptando el lenguaje y los ejemplos a cada audiencia.<br><br><b>TB2:</b> En el TB2 el equipo prepar&#243; material para comunicar el problema y los flujos de negocio a usuarios y las decisiones de implementaci&#243;n a una audiencia acad&#233;mica. Los registros de entrevistas, las evidencias de ejecuci&#243;n y la documentaci&#243;n de servicios permiten orientar la explicaci&#243;n a cada audiencia.</td></tr>
    <tr><td>Comunica por escrito con efectividad a diferentes rangos de audiencia.</td><td><strong>Castillo Yataco, Mauricio Sebastian</strong><br><b>AV1:</b> Desarrollo del Capitulo 1 y 2 y Diagramas de clase y base de datos<br><br><b>TB1:</b> Lideré el diseño UX/UI de BevTrace y la implementación del bounded context de Inventory Management (registro de lotes, mermas y conciliación de inventario), además de la elaboración de wireframes y mockups.<br><br><b>AV2:</b> Documenté los Web Services en el repositorio con el README, la arquitectura, la especificación de la API, el context map y los diagramas de clases y de base de datos de los contextos a mi cargo. Redacté en el informe la sección 5.3 Validation Interviews, con el diseño de las entrevistas, su registro y la evaluación según heurísticas de BevTrace Web, y actualicé los diagramas de contenedores y componentes del Capítulo IV. Redacté los textos bilingües de la nueva Landing Page junto con sus páginas de términos y condiciones y de política de privacidad, y el README del curso de Java con el resumen y la secuencia de lecciones. Revisé e integré mediante Pull Requests las ramas feature de cada bounded context de los Web Services y los releases de la Web Application, y registré con Conventional Commits la integración del frontend Angular con los Web Services.<br><br><b>TB2:</b> Actualiz&#243; los diagramas C4 y la documentaci&#243;n del prototipo (a8487258, eedabe8a, b1c28870), refin&#243; los registros de validaci&#243;n (d25005b8), moderniz&#243; las tecnolog&#237;as del backend y frontend (5f720b6f, 27c2f239) y actualiz&#243; la presentaci&#243;n del equipo en la aplicaci&#243;n (2fc02c68). Utiliz&#243; diagramas, c&#243;digo y documentaci&#243;n para comunicar decisiones t&#233;cnicas y resultados a sus compa&#241;eros.<br><br><hr><br><strong>Lucas C&#243;rdova, Alvar</strong><br><b>TB2:</b> Revis&#243; y redact&#243; el Startup Profile, la problem&#225;tica, Lean UX, segmentos objetivo, an&#225;lisis de entrevistas, Ubiquitous Language, User Task Matrix, Sprint 1 y conclusiones; integr&#243; las correcciones del equipo y sincroniz&#243; el &#237;ndice y el registro de versiones. Evidencias: PR #47, 1b955c7, 51b296d, b3ed9f9, 21b84ac, 131b3fb, 889b65e y 0baccdb.<br><br><hr><br><strong>Ochoa Prado, Enrique Augusto</strong><br><b>AV1:</b> Desarrollo del capitulo 4 y figma<br><br><b>TB1:</b> Lideré la implementación del frontend Angular por bounded contexts, la elaboración de los wireflows y user flows por objetivo de usuario y la coordinación del equipo.<br><br><b>AV2:</b> Implementé y documenté los bounded contexts de Telemetry y Traceability en los Web Services, con sus diagramas de clases y de base de datos en el repositorio. Documenté en el informe la sección 5.2.3 del Sprint 3 (planificación, backlog y evidencias de desarrollo, ejecución, servicios con Swagger y despliegue en Railway y Vercel) y la configuración de despliegue de la sección 5.1.4. Describí en los Pull Requests del frontend las correcciones de permisos por rol y la integración con la API desplegada. Corregí el informe en base a la revisión de entregas anteriores: datos del curso en la carátula y los anexos, índice completo, bibliografía y títulos alineados a la plantilla. Redacté en el README del curso de Java la secuencia de lecciones con sus videos y prácticas para estudiantes de secundaria.<br><br><b>TB2:</b> Document&#243; Sprint 4, backlog, evidencia de implementaci&#243;n y servicios, SEO, &#237;ndice, Impact Mapping y criterios de la plantilla (a7e6beb7, 4bb9e08c, ec8c9c80, 79e31db3, a8615346); refin&#243; el registro REST y permisos (cef7ac56, f7810fdd), footer (d830b304) y CTA/perfil administrador (2a5bce61, cbf759b6). Comunic&#243; cambios mediante Conventional Commits, PR y documentaci&#243;n t&#233;cnica.<br><br><hr><br><strong>Rojas Huaranga, Diego Rances</strong><br><b>TB2:</b> Actualiz&#243; en la secci&#243;n 5.3 el registro de las entrevistas de validaci&#243;n, con los datos de los entrevistados, los res&#250;menes y los enlaces a los videos (7a358c0, 6061ae5, d7a07f7, 5798e46).<br><br><hr><br><strong>Villanueva Rodr&#237;guez, Giuseppe Adri&#225;n</strong><br><b>TB2:</b> Refin&#243; rutas REST y Swagger, facades ACL y Maven Wrapper (652ec741, f39c7f3a, d7ea53fc, 8e64cdd8); adapt&#243; las rutas del cliente y ordenamiento de inventario (edddb642, ec94fa37, 7efc4e7a), el men&#250; m&#243;vil y la secci&#243;n del equipo (5e280ef6, ca0b813f), y mejor&#243; el registro de entrevistas (6640546e, 52689178). Document&#243; los cambios mediante commits y Pull Requests.<br><br><hr><br><strong>Heredia Hoyos, Danitza Ivonne (participación histórica, entregas anteriores)</strong><br><b>AV1:</b> Desarrollo del Capitulo 1 y revisión de preguntas de las entrevistas y capitulo 4<br><br><b>TB1:</b> Lideré el Event Storming a nivel de diseño y la implementación del bounded context de Incident & Alert Management, y participé en la recolección de requerimientos mediante entrevistas.</td><td><b>AV1:</b> El equipo demostró capacidad de comunicación escrita efectiva mediante la redacción estructurada y consistente de los cinco capítulos del informe. La revisión cruzada de capítulos y preguntas de entrevista contribuyó a mantener coherencia terminológica y de formato en todo el documento, mientras que el uso de recursos complementarios (diagramas de clases, base de datos y prototipos en Figma) reforzó la claridad y comprensión del contenido escrito para distintos tipos de lector.<br><br><b>TB1:</b> En el TB1 la comunicación escrita se mantuvo mediante la documentación por bounded contexts (wireflows, user flows y reportes de evidencia), la redacción de issues y pull requests bajo Conventional Commits, y la actualización del informe, manteniendo consistencia terminológica y de formato en todo el documento.<br><br><b>AV2:</b> En el AV2 la comunicación escrita se dirigió a desarrolladores, mediante la documentación de los Web Services con OpenAPI, los diagramas y los README de los repositorios; a la audiencia académica, mediante las secciones del Sprint 3, la validación con usuarios y los videos del informe; y a clientes potenciales, mediante los textos bilingües de la Landing Page y sus páginas legales, manteniendo Conventional Commits y Pull Requests como registro escrito del trabajo del equipo.<br><br><b>TB2:</b> En el TB2 el equipo document&#243; de manera acumulativa la revisi&#243;n del producto, la arquitectura, las historias, las necesidades identificadas y los refinamientos del Sprint 4. El historial de cambios permite relacionar los aportes escritos con artefactos espec&#237;ficos. El empleo de lenguaje del dominio, diagramas, documentaci&#243;n REST y registros de colaboraci&#243;n facilita transmitir informaci&#243;n tanto a usuarios como a integrantes t&#233;cnicos del proyecto.</td></tr>
  </tbody>
</table>
