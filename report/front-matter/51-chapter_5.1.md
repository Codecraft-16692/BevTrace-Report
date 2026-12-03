# Capítulo V: Product Implementation, Validation & Deployment

## 5.1. Software Configuration Management.

En esta sección se describen y explican las desiciones, convenciones y herramientas utilizadas por el equipo CodeCraft para la gestion, implementación y despliegue de BevTrace.

El proyecto desarrollo tres artefactos cómo solución a la problematica: Landing Page, FrontEnd Web Application y BackEnd Web Services.

### 5.1.1. Software Development Environment Configuration.

En este segmento se presentara las herramientas utilizadas en el ciclo de vida del proyecto BevTrace.


|        Actividad     |     Herramienta/Guía   |    Proposito  |  Tipo de acceso/Ruta (links)   | 
|:---: |:---: |:--: |:--: | 
|Gestión de proyecto|Jira|Organizar y dar seguimiento a las tareas asignadas|[Jira][1]|
|Gestión de requerimientos|Gherkin Conventions|Definir criterios de aceptación y validación para los user stories|[Guía Gherkin][2]|
|Producto UI/UX|Figma|Diseño de interfaces (wireframes y mockups) y prototipos|[Figma][3]|
|Landing Page|Visual Studio Code|Edición y desarrollo del código de las pantallas|[VS Code][4]|
|Control de versiones|Git|Gestión de versiones del código de la Landing Page, FrontEnd y BackEnd|[Git][5]|
|Despliegue|Vercel|Publicación de la Landing Page y de la Frontend Web Application|[Vercel](https://vercel.com/)|
|Despliegue|Railway|Publicación de los Web Services y de la base de datos MySQL|[Railway](https://railway.com/)|
|Event Storming|Miro|Colaboración y modelado de los procesos involucrados en los Bounded Context|[Miro][7]|
|Diagramas|PlantUML|Generación de diagramas UML requeridos de la aplicación|[PlantUML][8]|


### 5.1.2. Source Code Management.

Para el manejo del codigo fuente de BevTrace se organiza en repositorios independientes que facilita la gestión, revisión y el despliegue de los diferentes artefactos del proyecto.

|     Artefacto     |     URL del Repositorio  |   
|:---: |:---: | 
| Proyect Report  | [https://github.com/Codecraft-16692/BevTrace-Report] |
| Landing Page  | [https://github.com/Codecraft-16692/BevTrace-LandingPage] |
| FrontEnd Web Application  | [https://github.com/Codecraft-16692/BevTrace-FrontEnd] |
| BackEnd Web Services  | [https://github.com/Codecraft-16692/BevTrace-BackEnd] |

##### GitFlow WorFlow

Se implemento GitFlow cómo flujo de trabajo para organizar el desarrollo de los artefactos por funcionalidades, mantener una separación del codigo para evitar errores y mantener ramas de desarrollos especificas para cada módulo o bounded context

###### Ramas principales

1.  main: Rama pincipal para versiones estables y desplegables de los artefactos
2.  develop: Rama de integración utilizada para consolidar las funcionalidades o cambios previos a la versión final del producto

###### Ramas de soporte

1.  feature/*:  Rama creada a partir del develop para poder implementar nuevas funcionalidades.

Convención: `feature/<nombre-corto-descriptivo>`
Ejemplo: `feature/inventory`

2.  docs/*: Ramas creadas para los cambios relacionados a la documentación del proyecto.

Convención: ` docs/<parte-del-documento>`  
Ejemplo: `docs/sources`

3.  fix/*: Ramas utilizadas para corregir errores criticos en los artefactos.

Convención:  `hotfix/<descripción-corta>`
Ejemplo: `hotfix/fix-item-validation`

##### Semantic Versioning

Se aplica Semantic Versioning 2.0.0, con el formato:

- **MAJOR**: Cambios incompatibles con las versiones anteriores del artefacto.
- **MINOR**: Nuevas funcionalidades compatibles con versiones anteriores del artefacto.
- **PATCH**: Correcciones menores y ajustes sin afectar funcionalidades del artefacto.

Ejemplo de versión: `v1.3.2`

##### Conventional Commits

La organización utilizó la especificación de los Conventional Commits para mantener un orden y claridad en los mensajes de cada commit realizado por los integrantes. En este caso la estructura general de cada commit seria la siguiente: ` tipo(enfoque opcional): <descripción> `

Ejemplos de los commits utilizados

-  **chore: setup initial folder structure and empty markdown files**
-  **docs(chap-5): added headers for Chapter 5**
-  **fix(chap 1-2): fix merging problems for Chapter 1 and 2**


### 5.1.3. Source Code Style Guide & Conventions.

En esta sección se describen las convenciones de estilo y nomenclatura adoptadas para los lenguajes y frameworks utilizados en BevTrace.

|Tecnología o Lenguaje|Guía de estilo|
|:----|:----|
| HTML/CSS|[Google HTML/CSS Style Guide][html-css]|
| JavaScript|[Google JavaScript Style Guide][js]|
| TypeScript|[Google TypeScript Style Guide][ts]|
|Angular |[Angular Style Guide][angular]|
| Java|[Google Java Style Guide][java]|
|Spring Boot |[Spring Boot Documentation][spring]|
|Gherkin |[Gherkin Reference][gherkin]|

##### Nomenclatura general

| Elemento | Convención | Ejemplo |
|:----|:----|:----|
| Clases Java/TypeScript | PascalCase | `BatchCommandServiceImpl`, `EquipmentApiEndpoint` |
| Interfaces TypeScript | PascalCase | `SignInRequest`, `CreateBatchCommand` |
| Métodos y funciones | camelCase | `getBatchById()`, `registerEquipment()` |
| Variables | camelCase | `laboratoryId`, `selectedPlanCode` |
| Constantes | SCREAMING_SNAKE_CASE | `API_BASE_URL`, `DEFAULT_LANGUAGE` |
| Archivos Angular | kebab-case | `billing-summary.ts`, `equipment-detail.html` |
| Clases CSS | kebab-case | `.summary-card`, `.toolbar-actions` |
| Endpoints REST | kebab-case plural | `/api/v1/batches`, `/api/v1/equipments` |


**Convenciones frontend**

- Uso de Angular standalone components.
- Separación por bounded context dentro de `src/app`.
- Organización por capas: domain, application, infrastructure y presentation.
- Uso de stores y signals para gestión de estado.
- Uso de servicios/endpoints para encapsular comunicación HTTP.
- Uso de archivos de traducción para soporte bilingüe ES/EN.
- Uso de nombres en inglés para componentes, entidades, comandos y recursos.

**Convenciones backend**

- Organización por bounded context dentro del paquete `platform`.
- Uso de capas domain, application, infrastructure e interfaces.
- Uso de REST controllers dentro de `interfaces.rest`.
- Uso de resources y assemblers para transformar datos de entrada y salida.
- Uso de command services y query services para separar casos de uso.
- Uso de repositorios como puertos de persistencia del dominio.
- Uso de entidades JPA, assemblers y adapters dentro de infrastructure.
- Uso de endpoints REST con recursos en plural y parámetros de recurso por path.
- Uso de Javadoc para clases públicas relevantes.


### 5.1.4. Software Deployment Configuration.

En esta sección se especifica la configuración y los pasos necesarios para desplegar cada uno de los productos digitales de BevTrace a partir de sus repositorios en la organización de GitHub del equipo.

|     Producto     |     Repositorio     |   Plataforma de despliegue   |   URL de producción   |
|:---: |:---: |:---: |:---: |
| Landing Page | [BevTrace-LandingPage](https://github.com/Codecraft-16692/BevTrace-LandingPage) | Vercel | [bev-trace-landing-page.vercel.app](https://bev-trace-landing-page.vercel.app) |
| Frontend Web Application | [BevTrace-FrontEnd](https://github.com/Codecraft-16692/BevTrace-FrontEnd) | Vercel | [bev-trace-front-end.vercel.app](https://bev-trace-front-end.vercel.app) |
| Web Services | [BevTrace-BackEnd](https://github.com/Codecraft-16692/BevTrace-BackEnd) | Railway | [bevtrace-backend-production-fcb0f88f.up.railway.app/api/v1](https://bevtrace-backend-production-fcb0f88f.up.railway.app/api/v1) |

##### Landing Page

La Landing Page es un sitio estático compuesto por `index.html` y las carpetas `css`, `js`, `assets` y `legal`, por lo que no requiere un paso de compilación.

1. En Vercel, crear un nuevo proyecto e importar el repositorio `Codecraft-16692/BevTrace-LandingPage` desde GitHub.
2. Mantener la rama `main` como rama de producción y publicar el contenido desde la raíz del repositorio.
3. Con la integración de GitHub, cada push a `main` genera un despliegue en el entorno Production, registrado en la sección Deployments del repositorio.

##### Frontend Web Application

La Frontend Web Application es una aplicación Angular que consume los Web Services desplegados en Railway.

1. Definir en `src/environments/environment.ts` la propiedad `serverBasePath` con la URL de producción de los Web Services.
2. En Vercel, crear un nuevo proyecto e importar el repositorio `Codecraft-16692/BevTrace-FrontEnd` desde GitHub.
3. Configurar el proyecto como aplicación Angular, con el comando de compilación `npm run build` (`ng build`).
4. Mantener la rama `main` como rama de producción. Cada push a `main` genera un despliegue en el entorno Production y cada push a otras ramas o Pull Requests genera un despliegue en el entorno Preview.
5. Agregar el dominio de producción en la variable `CORS_ORIGINS` de los Web Services para permitir las solicitudes desde la aplicación.

##### Web Services

Los Web Services son una aplicación Spring Boot 4.1.2 con Java 27 que utiliza una base de datos MySQL y se despliega mediante el `Dockerfile` multi-etapa del repositorio.

1. En Railway, crear un nuevo proyecto y agregar un servicio conectado al repositorio `Codecraft-16692/BevTrace-BackEnd`, rama `main`, con despliegue automático en cada push.
2. Railway construye la imagen a partir del `Dockerfile`: la etapa de build compila el proyecto con Maven y JDK 21, y la etapa de ejecución corre el archivo `.jar` con JRE 21 en el puerto 8080.
3. Agregar al proyecto un servicio de base de datos MySQL.
4. Configurar las variables de entorno del servicio de Web Services:

| Variable | Valor |
|:--- |:--- |
| `SPRING_PROFILES_ACTIVE` | `prod` |
| `DATABASE_URL`, `DATABASE_PORT`, `DATABASE_NAME`, `DATABASE_USER`, `DATABASE_PASSWORD` | Referencias a las variables del servicio MySQL |
| `JWT_SECRET` | Secreto para firmar los tokens JWT, de al menos 32 caracteres |
| `CORS_ORIGINS` | Dominio de producción de la Frontend Web Application |
| `SWAGGER_ENABLED` | `true`, para exponer Swagger UI |
| `SERVER_FORWARD_HEADERS_STRATEGY` | `framework`, para que Swagger UI use el esquema HTTPS del dominio público |

5. Generar un dominio público asociado al puerto 8080.
6. Cargar los roles iniciales (`ROLE_ADMIN`, `ROLE_LOGISTICS_MANAGER` y `ROLE_WAREHOUSE_OPERATOR`) en la tabla `roles`, necesarios para el registro de usuarios.
7. Verificar el despliegue con el endpoint `/actuator/health` y con Swagger UI.
