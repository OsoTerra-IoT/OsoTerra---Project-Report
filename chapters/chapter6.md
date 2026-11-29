<div style="page-break-before: always; break-before: page;"></div>

# Capítulo VI: Product Implementation, Validation & Deployment

## 6.1. Software Configuration Management

Esta sección fija las decisiones y convenciones que mantienen la consistencia de los productos de OsoSense durante todo su ciclo de vida: con qué herramientas trabaja el equipo, cómo se organiza el código en GitHub, cómo se escribe en cada lenguaje y cómo se despliega cada producto. Todo lo que se describe aquí se aplica desde el Sprint 1 y se puede verificar en los repositorios de la organización OsoTerra-IoT (<https://github.com/OsoTerra-IoT>).

### 6.1.1. Software Development Environment Configuration

El equipo usa solo las herramientas indicadas en el enunciado. La tabla agrupa cada producto por la actividad del ciclo de vida en la que se usa, con su propósito en el proyecto y la ruta de acceso (SaaS) o de descarga (software que se instala en la computadora de cada integrante).

**Project Management y Requirements Management**

| Producto | Propósito en el proyecto | Ruta |
|---|---|---|
| Trello<br><img src="../assets/tools/trello.png" alt="Logo de trello" width="44"> | Product Backlog, Sprint Backlog y tablero de tareas del sprint. | https://trello.com/b/adykOjs5/ososense-backlog |
| GitHub (organización y pull requests)<br><img src="../assets/tools/github.png" alt="Logo de github" width="44"> | Revisión de cambios, historial y *insights* de colaboración de cada repositorio. | https://github.com/OsoTerra-IoT |
| UXPressia | User Personas, Empathy Maps, Journey Maps e Impact Maps. | https://uxpressia.com |

**Product UX/UI Design**

| Producto | Propósito en el proyecto | Ruta |
|---|---|---|
| Figma<br><img src="../assets/tools/figma.png" alt="Logo de figma" width="44"> | Guía de estilo, wireframes, mock-ups, prototipos, arquitectura de información y diseño físico del dispositivo. | https://www.figma.com |
| FigJam | EventStorming, wireflows y user flows. | https://www.figma.com/figjam |
| Structurizr<br><img src="../assets/tools/structurizr.png" alt="Logo de structurizr" width="44"> | Diagramas C4 (Landscape, Context, Container y Deployment) a partir de Structurizr DSL. | https://structurizr.com |
| Wokwi<br><img src="../assets/tools/wokwi.png" alt="Logo de wokwi" width="44"> | Diseño y simulación del circuito del dispositivo IoT. | https://wokwi.com |

**Software Development**

| Producto | Propósito en el proyecto | Ruta |
|---|---|---|
| Git<br><img src="../assets/tools/git.png" alt="Logo de git" width="44"> | Control de versiones local. | https://git-scm.com/downloads |
| Visual Studio Code<br><img src="../assets/tools/visual-studio-code.png" alt="Logo de visual-studio-code" width="44"> | Edición del Landing Page, del informe en Markdown, del Edge Service y de la Embedded Application. | https://code.visualstudio.com/download |
| WebStorm<br><img src="../assets/tools/webstorm.png" alt="Logo de webstorm" width="44"> | Desarrollo de la Web App en Angular y TypeScript. | https://www.jetbrains.com/webstorm/download |
| IntelliJ IDEA<br><img src="../assets/tools/intellij-idea.png" alt="Logo de intellij-idea" width="44"> | Desarrollo del RESTful API con Java y Spring Boot. | https://www.jetbrains.com/idea/download |
| Android Studio<br><img src="../assets/tools/android-studio.png" alt="Logo de android-studio" width="44"> | Desarrollo de la Mobile App con Kotlin y Jetpack Compose. | https://developer.android.com/studio |
| Node.js 24 y npm<br><img src="../assets/tools/nodejs.png" alt="Logo de nodejs" width="44"> <img src="../assets/tools/npm.png" alt="Logo de npm" width="44"> | Ejecución y construcción de la Web App (Angular CLI). | https://nodejs.org/en/download |
| JDK 25 y Maven<br><img src="../assets/tools/java.png" alt="Logo de java" width="44"> <img src="../assets/tools/maven.png" alt="Logo de maven" width="44"> | Compilación y ejecución del RESTful API. | https://adoptium.net · https://maven.apache.org/download.cgi |
| PostgreSQL<br><img src="../assets/tools/postgresql.png" alt="Logo de postgresql" width="44"> | Base de datos del RESTful API en el entorno local. | https://www.postgresql.org/download |
| Python 3 con Flask, Peewee y SQLite<br><img src="../assets/tools/python.png" alt="Logo de python" width="44"> <img src="../assets/tools/flask.png" alt="Logo de flask" width="44"> <img src="../assets/tools/sqlite.png" alt="Logo de sqlite" width="44"> | Edge Service (desde el Sprint 2). | https://www.python.org/downloads |
| PlatformIO (extensión de VS Code, plataforma `espressif32` y framework Arduino)<br><img src="../assets/tools/platformio.png" alt="Logo de platformio" width="44"> | Compilación y carga de la Embedded Application en el ESP32 (desde el Sprint 2). | https://platformio.org/install/ide?install=vscode |

**Software Testing**

| Producto | Propósito en el proyecto | Ruta |
|---|---|---|
| Vitest (vía Angular CLI)<br><img src="../assets/tools/vitest.png" alt="Logo de vitest" width="44"> | Pruebas unitarias y de navegación de la Web App (`ng test`). | https://vitest.dev |
| JUnit 5 y Spring Boot Test<br><img src="../assets/tools/junit5.png" alt="Logo de junit5" width="44"> <img src="../assets/tools/spring-boot.png" alt="Logo de spring-boot" width="44"> | Pruebas unitarias y de integración del RESTful API. | https://junit.org/junit5 |
| Postman<br><img src="../assets/tools/postman.png" alt="Logo de postman" width="44"> | Pruebas manuales de los endpoints del RESTful API. | https://www.postman.com/downloads |
| pytest<br><img src="../assets/tools/pytest.png" alt="Logo de pytest" width="44"> | Pruebas unitarias y de los endpoints del Edge Service. | https://docs.pytest.org |
| Wokwi<br><img src="../assets/tools/wokwi.png" alt="Logo de wokwi" width="44"> | Simulación del firmware antes de cargarlo en el dispositivo. | https://wokwi.com |

**Software Deployment**

| Producto | Propósito en el proyecto | Ruta |
|---|---|---|
| GitHub Pages<br><img src="../assets/tools/github.png" alt="Logo de github" width="44"> | Publicación del Landing Page y de la Web App. | https://pages.github.com |
| GitHub Actions<br><img src="../assets/tools/github-actions.png" alt="Logo de github-actions" width="44"> | Construcción y publicación automática de la Web App al integrar cambios en `develop`. | https://github.com/features/actions |
| Firebase App Distribution<br><img src="../assets/tools/firebase.png" alt="Logo de firebase" width="44"> | Distribución de la Mobile App a dispositivos físicos de prueba. | https://firebase.google.com/products/app-distribution |

**Software Documentation**

| Producto | Propósito en el proyecto | Ruta |
|---|---|---|
| GitHub (Markdown)<br><img src="../assets/tools/github.png" alt="Logo de github" width="44"> <img src="../assets/tools/markdown.png" alt="Logo de markdown" width="44"> | Informe del proyecto; `README.md` es el archivo principal. | https://github.com/OsoTerra-IoT/OsoTerra---Project-Report |
| OpenAPI Specification vía Swagger<br><img src="../assets/tools/openapi.png" alt="Logo de openapi" width="44"> <img src="../assets/tools/swagger.png" alt="Logo de swagger" width="44"> | Documentación de los endpoints del RESTful API. | https://swagger.io/specification |
| Microsoft Stream / Clipchamp | Videos de exposición, del producto y de los prototipos. | https://clipchamp.com |

### 6.1.2. Source Code Management

El código de cada producto vive en su propio repositorio de GitHub, dentro de la organización OsoTerra-IoT. Los repositorios del Edge Service y de la Embedded Application se crearon en el Sprint 2, con su primera versión.

| Producto | Repositorio | Contenido |
|---|---|---|
| Landing Page | https://github.com/OsoTerra-IoT/OsoTerra---Landing-Page | Sitio estático en HTML5, CSS3 y JavaScript. |
| Web Services (RESTful API) | https://github.com/OsoTerra-IoT/OsoTerra---Backend | Proyecto Spring Boot con sus pruebas unitarias y de integración en `src/test`. |
| Frontend Web Application | https://github.com/OsoTerra-IoT/OsoTerra---Web-Application | Proyecto Angular con sus pruebas (`*.spec.ts`) y el flujo de despliegue en `.github/workflows`. |
| Mobile Application | https://github.com/OsoTerra-IoT/OsoTerra---Mobile-Application | Proyecto Android en Kotlin y Jetpack Compose. |
| Edge Service | https://github.com/OsoTerra-IoT/OsoTerra---Edge-Service | Servicio Python con Flask, Peewee y SQLite, con sus pruebas en `tests`. |
| Embedded Application | https://github.com/OsoTerra-IoT/OsoTerra---Embedded-Application | Proyecto PlatformIO para el ESP32 en C++ (framework Arduino), con el circuito de Wokwi (`diagram.json` y `wokwi.toml`). |
| Informe del proyecto | https://github.com/OsoTerra-IoT/OsoTerra---Project-Report | Capítulos en Markdown, imágenes y archivos fuente de los diagramas (Structurizr DSL y Wokwi). |

**GitFlow.** Todos los repositorios siguen el modelo *A successful Git branching model* de Vincent Driessen:

| Rama | Se crea desde | Se integra en | Uso |
|---|---|---|---|
| `main` | — | — | Versión publicada. Solo recibe *releases* y *hotfixes*. |
| `develop` | `main` | — | Integración del trabajo terminado; es la rama por defecto y la que se despliega en los entornos de prueba. |
| `feature/<descripcion-en-kebab-case>` | `develop` | `develop` | Una rama por feature o user story, por ejemplo `feature/webapp-cta-links` o `feature/github-pages-deploy`. |
| `release/<MAJOR.MINOR.PATCH>` | `develop` | `main` y `develop` | Preparación de una versión, por ejemplo `release/0.1.0`. Al cerrarla se etiqueta `v0.1.0` en `main`. |
| `hotfix/<descripcion-en-kebab-case>` | `main` | `main` y `develop` | Corrección urgente sobre la versión publicada. |

Reglas de trabajo:

- Las ramas de feature y de corrección se integran con *merge* sin *fast-forward* (`--no-ff`) o mediante pull request, para conservar en el historial qué commits pertenecen a cada feature.
- En el repositorio del informe, cada capítulo tiene su rama `feature/chapter-N` y cada sección se trabaja en una sub-rama que se integra en su capítulo; los capítulos se integran en `develop` al preparar una entrega.
- Los nombres de rama van en inglés y en *kebab-case*. Las ramas antiguas de la Mobile App con prefijo `feat/` se renombran a `feature/` a partir del Sprint 2.

**Semantic Versioning 2.0.0.** Cada *release* se nombra `MAJOR.MINOR.PATCH`: `PATCH` para correcciones compatibles, `MINOR` para funcionalidades nuevas compatibles y `MAJOR` para cambios incompatibles. Mientras los productos estén en construcción, las versiones se mantienen en `0.y.z`; la primera versión para usuarios reales será `1.0.0`. El informe sigue la misma regla: `release/0.1.0` corresponde a la entrega AV1.

**Conventional Commits.** Los mensajes de commit siguen la forma `tipo(alcance): descripción`, en inglés, en modo imperativo y en una sola línea de hasta 72 caracteres.

| Tipo | Cuándo se usa | Ejemplo real del proyecto |
|---|---|---|
| `feat` | Nueva funcionalidad. | `feat(cta): link plan and call-to-action buttons to web app sign-up` |
| `fix` | Corrección de un error. | `fix(layout): fit mobile top bar and cite each crop source in reports` |
| `docs` | Documentación e informe. | `docs(chapter-4): merge C4 views into a single OsoSense system` |
| `style` | Formato o estilos sin cambiar la lógica. | `style(a11y): raise contrast of primary and outline buttons` |
| `refactor` | Cambio de estructura sin cambiar el comportamiento. | `refactor: move password reset REST resources to iam package` |
| `test` | Pruebas nuevas o corregidas. | `test: move iam domain and application tests to iam package` |
| `ci` / `build` / `chore` | Integración continua, construcción y tareas de mantenimiento. | `ci(deploy): publish develop to GitHub Pages with SPA fallback` |

### 6.1.3. Source Code Style Guide & Conventions

Todos los nombres de variables, funciones, clases, archivos, ramas y commits se escriben en **inglés**. Los textos que ve el usuario no se escriben en el código: van en archivos de traducción (en_US y es_419), con el inglés como idioma por defecto.

| Lenguaje | Guía adoptada | Convenciones del proyecto |
|---|---|---|
| HTML5 | *Google HTML/CSS Style Guide* y *W3Schools HTML Style Guide and Coding Conventions* | Etiquetas y atributos en minúsculas, comillas dobles, sangría de 2 espacios, HTML semántico (`header`, `nav`, `main`, `section`, `footer`), `alt` en toda imagen y atributos ARIA en controles interactivos. |
| CSS3 | *Google HTML/CSS Style Guide* | Clases en *kebab-case*, colores y medidas como variables (`--os-primary-700`), sin estilos en línea salvo excepciones documentadas y respetando `prefers-reduced-motion`. |
| JavaScript | *Google JavaScript Style Guide* | `const` y `let` en lugar de `var`, funciones y variables en *camelCase*, un módulo por archivo en el Landing Page. |
| TypeScript | *Google TypeScript Style Guide* y *Angular Coding Style Guide* | Componentes *standalone*, archivos en *kebab-case* (`salinity-strip.ts`), clases en *PascalCase*, estado con *signals*, formato con Prettier y validación de traducciones con `npm run check:i18n`. |
| Java | *Google Java Style Guide* y documentación de *Spring Boot Features* | Paquetes por bounded context (`com.osoterra.ososense.iam`) con las capas `domain`, `application`, `infrastructure` e `interfaces`; clases en *PascalCase*, métodos en *camelCase*, constantes en *UPPER_SNAKE_CASE*; recursos REST en plural y en *kebab-case* (`/api/v1/soil-readings`). |
| Kotlin | *Kotlin Coding Conventions* y guías de Jetpack Compose | Funciones `@Composable` en *PascalCase*, un paquete por capa (`data`, `domain`, `ui`) y textos en `strings.xml` con versión en español. |
| C++ | *Google C++ Style Guide* | Constantes de pines en *UPPER_SNAKE_CASE* (`PIN_EC`), funciones en *camelCase* y un comentario por bloque de hardware. |
| Python | *PEP 8* | Módulos y funciones en *snake_case*, clases en *PascalCase*, modelos Peewee en singular. |
| Gherkin | *Gherkin Conventions for Readable Specifications* | Un archivo `.feature` por user story (`us-01-view-value-proposition.feature`), escenarios con *Given / When / Then* en inglés, un comportamiento por escenario y datos en tablas *Examples*. |

### 6.1.4. Software Deployment Configuration

Cada producto se construye y publica a partir de su repositorio. Al TB1 estaban desplegados el Landing Page y la Web App; en el Sprint 2 se desplegó el RESTful API en Railway y la Web App pasó a consumirlo, y al cierre del Sprint 3 el API pasó a Render. Los productos que todavía no están publicados tienen su configuración definida y se despliegan en los sprints siguientes.

**Landing Page** — publicado en https://osoterra-iot.github.io/OsoTerra---Landing-Page/

1. Integrar las ramas de feature en `develop` con `--no-ff`.
2. En el repositorio, *Settings → Pages*, usar como origen la rama `develop` y la carpeta raíz (`/`).
3. GitHub Pages publica el sitio en cada push a `develop`; el cambio se ve en uno o dos minutos.
4. Los botones de planes y el llamado final apuntan al registro de la Web App desplegada.

**Frontend Web Application** — publicada en https://osoterra-iot.github.io/OsoTerra---Web-Application/

1. El flujo `.github/workflows/deploy-pages.yml` se ejecuta en cada push a `develop` (o manualmente).
2. El trabajo *build* instala dependencias con `npm ci`, valida las traducciones con `npm run check:i18n` y construye con `ng build --base-href /OsoTerra---Web-Application/`.
3. Copia `index.html` como `404.html` para que las rutas internas de Angular funcionen al recargar la página, y sube la carpeta `dist/osoterra-web-app/browser` como artefacto.
4. El trabajo *deploy* publica el artefacto en el entorno `github-pages`, que solo acepta despliegues desde `main` y `develop`.
5. Además, el repositorio está conectado a Vercel (https://oso-terra-web-application.vercel.app): cada push a una rama genera un despliegue de vista previa y la rama de producción publica la URL principal.
6. La configuración por defecto (`environment.ts`) apunta al RESTful API desplegado: en Railway durante el Sprint 2 y en Render (https://ososense-backend.onrender.com/api/v1) desde el cierre del Sprint 3; `ng build --configuration local-api` usa `http://localhost:8080/api/v1` y `--configuration fake-api` mantiene los datos de demostración sin backend.

**Web Services (RESTful API)** — publicado en Render: https://ososense-backend.onrender.com (Swagger UI en `/swagger-ui.html`)

Desde el cierre del Sprint 3 el API se despliega en Render, porque Render no ofrece un entorno Java nativo y el API se publica como contenedor:

1. El `Dockerfile` del repositorio compila el API con Maven y JDK 21 y lo ejecuta en una imagen `eclipse-temurin:21-jre`, con un heap acotado para los 512 MB de la instancia gratuita.
2. El Render Blueprint (`render.yaml`) crea el servicio web `ososense-backend` y la base PostgreSQL `ososense-db`, pasa la base al API en `DATABASE_URL`, genera `JWT_SECRET` y `EDGE_API_KEY` y fija la zona horaria `America/Lima`.
3. Al iniciar, Flyway aplica las migraciones pendientes y springdoc publica la documentación OpenAPI agrupada por bounded context en `/v3/api-docs/{grupo}`.

En el Sprint 2 el API se desplegó en Railway con esta configuración:

1. En Railway, crear el proyecto con dos servicios: el repositorio `OsoTerra---Backend` y una base de datos PostgreSQL gestionada. Railway inyecta las variables `PGHOST`, `PGPORT`, `PGDATABASE`, `PGUSER`, `PGPASSWORD` y `DATABASE_URL`, que `application.yaml` lee sin cambios en el código.
2. Definir las variables propias del servicio: `JWT_SECRET`, `EDGE_API_KEY` (clave que envía el Edge Service en la cabecera `X-Edge-Api-Key`), `CORS_ALLOWED_ORIGINS` (opcional) y las del correo y de Stripe cuando se habiliten. Railway asigna el puerto en `PORT`.
3. Railway construye con Maven y Java 17 en cada push a la rama configurada; las pruebas se ejecutan antes en local con `./mvnw test` (PostgreSQL embebido).
4. Al iniciar, Flyway aplica las migraciones pendientes sobre la base de Railway y springdoc publica la documentación OpenAPI agrupada por bounded context en `/v3/api-docs/{grupo}`.
5. Railway registra cada despliegue en la pestaña *Deployments* del repositorio de GitHub, con el commit desplegado y su estado.

**Mobile Application** — distribución de prueba en el Sprint 2

1. Generar el APK de *release* firmado desde Android Studio (*Build → Generate Signed App Bundle / APK*).
2. Subirlo a Firebase App Distribution y agregar a los integrantes y usuarios de prueba.
3. Los usuarios de prueba instalan la app desde el enlace de invitación en su celular Android.

**Edge Service y Embedded Application** — Sprint 2

1. El Edge Service se instala en el gateway de la parcela con Python 3, sus dependencias (`flask`, `peewee`) y la base SQLite, y se inicia como servicio del sistema.
2. La Embedded Application se compila con PlatformIO (`pio run`) y se carga por USB en el ESP32 (`pio run -t upload`); antes se valida en la simulación de Wokwi con la extensión de VS Code, que usa el `wokwi.toml` y el `diagram.json` del repositorio. Los mismos archivos están en `assets/iot-device/wokwi` del informe.

El Deployment Diagram de la sección 4.1.3.4 muestra cómo se distribuyen estos contenedores entre la parcela, los dispositivos del usuario y el proveedor cloud.

<div align="center">
<img src="../assets/strategic-ddd/deployment-diagram.png" alt="Software Architecture Deployment Diagram de OsoSense" width="950">
<p><em>Figura 6.1. Software Architecture Deployment Diagram de OsoSense.</em></p>
</div>

## 6.2. Landing Page, Services & Applications Implementation

### 6.2.1. Sprint 1

#### 6.2.1.1. Sprint Planning 1

En el Sprint 1 el equipo construyó la primera versión de los productos que el TB1 exige desplegados: el Landing Page y la Web App. En paralelo avanzó el RESTful API con el bounded context de Identity and Access Management y un primer prototipo de la Mobile App. El sprint duró cuatro semanas, del 7 de septiembre al 4 de octubre de 2026, e incluyó la integración de las correcciones del AV1.

El Sprint Planning se hizo al inicio del sprint, con el Product Backlog de la sección 3.3 como base. Como es el primer sprint de implementación, no hay revisión ni retrospectiva de un sprint anterior; en su lugar se tomó como punto de partida lo entregado en el AV1.

| Sprint # | Sprint 1 |
|---|---|
| **Sprint Planning Background** | |
| Date | 2026-09-07 |
| Time | 08:00 PM |
| Location | Reunión virtual en Google Meet |
| Prepared By | Encalada Salazar, Alexis |
| Attendees (to planning meeting) | Barturen Panez, Iker Gabriel / Encalada Salazar, Alexis / Goñe Araccata, Esther Abigail / Ortiz Alarcon, Victor Nicolas / Salazar Caballero, Alvaro Fabrizzio / Santiago Peña, Andreow Jomark / Tumi Oliden, Manuel Ignacio |
| Sprint 0 Review Summary | No hubo un sprint de implementación previo. El punto de partida es el AV1: investigación de usuarios, User Stories con criterios de aceptación, Product Backlog priorizado y diseño estratégico y táctico del software. |
| Sprint 0 Retrospective Summary | En el AV1 el trabajo del informe se concentró en pocas personas. Para este sprint el equipo acordó un líder por producto, commits con Conventional Commits y revisión cruzada antes de integrar en `develop`. |
| **Sprint Goal & User Stories** | |
| Sprint 1 Goal | *Our focus is on* presentar OsoSense a los visitantes con un Landing Page claro y bilingüe; dar a productores y asesores técnicos una primera Web App para registrarse, iniciar sesión, ver el estado de salinidad de sus parcelas y registrar acciones correctivas; y dar a los developers los endpoints de autenticación del RESTful API. *We believe it delivers* confianza para decidir probar OsoSense a los visitantes, una forma rápida de saber qué parcela necesita atención a productores y asesores, y una base segura para construir las siguientes funcionalidades al equipo de desarrollo. *This will be confirmed when* el Landing Page y la Web App están publicados y un visitante llega desde un botón de planes hasta el registro en no más de dos clics, un productor identifica su parcela en riesgo desde el inicio sin abrir otra vista, y la Web App y la Mobile App pueden autenticar usuarios contra los endpoints de `/api/v1/auth`. |
| Sprint 1 Velocity | 60 Story Points |
| Sum of Story Points | 60 Story Points |

#### 6.2.1.2. Aspect Leaders and Collaborators

Los aspectos del Sprint 1 corresponden a los productos que se trabajaron: el Landing Page, la Web App (con una vista para cada rol), el RESTful API con Identity and Access Management, el prototipo de la Mobile App, y un aspecto transversal de diseño UX/UI y despliegue. Cada aspecto tiene un líder, que coordina las tareas y revisa lo que se integra, y colaboradores que toman tareas del mismo aspecto en el Sprint Backlog.

| Team Member (Last Name, First Name) | GitHub Username | Landing Page | Web App · Productor | Web App · Asesor | Web Services · IAM | Mobile App | UX/UI y despliegue |
|---|---|---|---|---|---|---|---|
| Barturen Panez, Iker Gabriel | krxxg04 | C | | | L | | C |
| Encalada Salazar, Alexis | Alexiz248 | | C | L | C | C | |
| Goñe Araccata, Esther Abigail | abigoe02 | L | | | | | C |
| Ortiz Alarcon, Victor Nicolas | Nico1234556 | C | | C | C | | |
| Salazar Caballero, Alvaro Fabrizzio | DymianUPC | | L | C | | | |
| Santiago Peña, Andreow Jomark | andrew65411 | C | C | C | | | L |
| Tumi Oliden, Manuel Ignacio | ManuelTumi2224 | | | | | L | C |

L: líder del aspecto. C: colaborador.

#### 6.2.1.3. Sprint Backlog 1

El objetivo del Sprint 1 es publicar la primera versión del Landing Page y de la Web App, con los endpoints de autenticación del RESTful API como base. Las User Stories se tomaron del inicio del Product Backlog (sección 3.3), respetando su orden por valor, hasta completar la velocidad acordada de 60 Story Points.

La figura muestra el tablero de Trello al cierre del sprint, con las User Stories del Sprint 1 en la lista *Done*. Tablero público: https://trello.com/b/adykOjs5/ososense-backlog

<div align="center">
<img src="../assets/sprint-1/trello-sprint-1.png" alt="Tablero de Trello con las User Stories del Sprint 1 en Done" width="800">
<p><em>Figura 6.2. Tablero del Sprint 1 en Trello.</em></p>
</div>

<table>
  <tr><th>Sprint #</th><th colspan="7">Sprint 1</th></tr>
  <tr><th colspan="2">User Story</th><th colspan="6">Work-Item / Task</th></tr>
  <tr><th>Story Id</th><th>Story Title</th><th>Task Id</th><th>Task Title</th><th>Task Description</th><th>Estimation (Hours)</th><th>Assigned To</th><th>Status (To-do / In-Process / To-Review / Done)</th></tr>
  <tr><td>US01</td><td>Ver propuesta de valor</td><td>T01</td><td>Hero del Landing Page</td><td>Maquetar el hero con carrusel, titular, bajada y botón principal.</td><td>4</td><td>Goñe Araccata, Esther Abigail</td><td>Done</td></tr>
  <tr><td>US04</td><td>Conocer problema de salinización</td><td>T02</td><td>Bloque de impacto</td><td>Implementar los tres datos de impacto y la tarjeta de historia.</td><td>3</td><td>Goñe Araccata, Esther Abigail</td><td>Done</td></tr>
  <tr><td>US02</td><td>Consultar beneficios para productores</td><td>T03</td><td>Bloque de beneficios</td><td>Implementar los beneficios para el productor en el bloque dividido.</td><td>2</td><td>Ortiz Alarcon, Victor Nicolas</td><td>Done</td></tr>
  <tr><td>US03</td><td>Consultar beneficios para asesores</td><td>T04</td><td>Bloque de capacidades</td><td>Implementar las cuatro capacidades con la foto del sensor.</td><td>2</td><td>Ortiz Alarcon, Victor Nicolas</td><td>Done</td></tr>
  <tr><td>US05</td><td>Consultar planes y precios</td><td>T05</td><td>Bloque de planes</td><td>Maquetar los tres planes con el plan recomendado destacado.</td><td>3</td><td>Goñe Araccata, Esther Abigail</td><td>Done</td></tr>
  <tr><td>US05</td><td>Consultar planes y precios</td><td>T06</td><td>Enlazar planes a la Web App</td><td>Llevar cada botón de plan al registro de la Web App desplegada.</td><td>1</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US07</td><td>Leer términos y condiciones</td><td>T07</td><td>Enlace a términos</td><td>Agregar el enlace a términos y condiciones en el pie de página.</td><td>1</td><td>Barturen Panez, Iker Gabriel</td><td>Done</td></tr>
  <tr><td>US06</td><td>Conocer al equipo</td><td>T08</td><td>Bloque del equipo</td><td>Implementar las tarjetas de los siete integrantes.</td><td>2</td><td>Goñe Araccata, Esther Abigail</td><td>Done</td></tr>
  <tr><td>US08</td><td>Cambiar idioma del sitio</td><td>T09</td><td>Traducción EN / ES</td><td>Implementar el cambio de idioma con los textos en en_US y es_419.</td><td>4</td><td>Goñe Araccata, Esther Abigail</td><td>Done</td></tr>
  <tr><td>US08</td><td>Cambiar idioma del sitio</td><td>T10</td><td>SEO, contraste y marca</td><td>Agregar meta tags, logo, favicon y contraste accesible en los botones.</td><td>3</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>TS01</td><td>Exponer endpoints de autenticación</td><td>T11</td><td>Modelo de dominio IAM</td><td>Implementar UserAccount, EmailAddress y AdvisoryLink con sus eventos.</td><td>6</td><td>Barturen Panez, Iker Gabriel</td><td>Done</td></tr>
  <tr><td>TS01</td><td>Exponer endpoints de autenticación</td><td>T12</td><td>Endpoints de autenticación</td><td>Exponer registro, inicio de sesión y restablecimiento de contraseña con JWT.</td><td>6</td><td>Barturen Panez, Iker Gabriel</td><td>Done</td></tr>
  <tr><td>TS01</td><td>Exponer endpoints de autenticación</td><td>T13</td><td>Pruebas del dominio IAM</td><td>Escribir las pruebas unitarias de UserAccount, EmailAddress y AdvisoryLink.</td><td>3</td><td>Ortiz Alarcon, Victor Nicolas</td><td>Done</td></tr>
  <tr><td>US09</td><td>Registrar cuenta de productor</td><td>T14</td><td>Registro por rol</td><td>Implementar la elección de rol y el formulario de registro de productor.</td><td>3</td><td>Encalada Salazar, Alexis</td><td>Done</td></tr>
  <tr><td>US10</td><td>Registrar cuenta de asesor</td><td>T15</td><td>Registro de asesor</td><td>Agregar el número de colegiatura CIP y su validación al registro.</td><td>2</td><td>Encalada Salazar, Alexis</td><td>Done</td></tr>
  <tr><td>US11</td><td>Iniciar sesión</td><td>T16</td><td>Inicio de sesión</td><td>Implementar el inicio de sesión, las cuentas de demostración y la protección de rutas.</td><td>4</td><td>Encalada Salazar, Alexis</td><td>Done</td></tr>
  <tr><td>US12</td><td>Recuperar contraseña</td><td>T17</td><td>Recuperación de contraseña</td><td>Implementar la solicitud y el restablecimiento con token de un solo uso.</td><td>3</td><td>Encalada Salazar, Alexis</td><td>Done</td></tr>
  <tr><td>US39</td><td>Ver tablero del productor</td><td>T18</td><td>Inicio del productor</td><td>Implementar el tablero con parcelas, alertas activas y dispositivos.</td><td>5</td><td>Salazar Caballero, Alvaro Fabrizzio</td><td>Done</td></tr>
  <tr><td>US27</td><td>Consultar estado de parcela</td><td>T19</td><td>Detalle de parcela</td><td>Mostrar la lectura actual, el nivel frente al umbral del cultivo y la tendencia.</td><td>5</td><td>Salazar Caballero, Alvaro Fabrizzio</td><td>Done</td></tr>
  <tr><td>US27</td><td>Consultar estado de parcela</td><td>T20</td><td>Cultivos con umbral</td><td>Cargar palto, uva de mesa y arándano con sus umbrales y fuentes.</td><td>2</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US37</td><td>Registrar acción correctiva</td><td>T21</td><td>Acciones correctivas</td><td>Registrar la acción de una alerta y actualizar el contador de alertas.</td><td>4</td><td>Encalada Salazar, Alexis</td><td>Done</td></tr>
  <tr><td>US43</td><td>Ver tablero multiparcela</td><td>T22</td><td>Inicio del asesor</td><td>Implementar el tablero que ordena las parcelas supervisadas por riesgo.</td><td>6</td><td>Encalada Salazar, Alexis</td><td>Done</td></tr>
  <tr><td>US43</td><td>Ver tablero multiparcela</td><td>T23</td><td>Guía de estilo y accesibilidad</td><td>Aplicar los tokens de la guía de estilo, íconos de línea y atributos ARIA.</td><td>4</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>—</td><td>Tarea técnica</td><td>T24</td><td>Despliegue continuo de la Web App</td><td>Configurar GitHub Actions y GitHub Pages para publicar <code>develop</code>.</td><td>2</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>—</td><td>Tarea técnica</td><td>T25</td><td>Prototipo de la Mobile App</td><td>Crear el proyecto Android con Jetpack Compose y las primeras vistas.</td><td>8</td><td>Tumi Oliden, Manuel Ignacio</td><td>Done</td></tr>
</table>

La suma de Story Points de las User Stories del sprint es 60: US01 (3), US04 (3), US02 (2), US03 (2), US05 (3), US07 (2), US06 (2), US08 (3), TS01 (5), US09 (3), US10 (3), US11 (3), US12 (3), US39 (5), US27 (5), US37 (5) y US43 (8).

#### 6.2.1.4. Development Evidence for Sprint Review

En el Sprint 1 se implementaron el Landing Page completo, la Web App con las vistas del productor y del asesor sobre datos de demostración, el bounded context de Identity and Access Management del RESTful API y un primer prototipo de la Mobile App. La Web App todavía no consume el RESTful API: usa un servicio con datos de demostración que tiene el mismo contrato que tendrán los endpoints, para integrarlos en el Sprint 2 sin cambiar las vistas.

La tabla reúne los commits de implementación de cada repositorio entre el 7 y el 28 de septiembre de 2026, sin contar los commits de *merge*.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| OsoTerra-IoT/OsoTerra---Landing-Page | feature/webapp-cta-links | b7426d5 | feat(cta): link plan and call-to-action buttons to web app sign-up | — | 28/09/2026 |
| OsoTerra-IoT/OsoTerra---Landing-Page | feature/seo-meta-tags | cdd3022 | feat(seo): add description, keywords, author and social meta tags | — | 23/09/2026 |
| OsoTerra-IoT/OsoTerra---Landing-Page | feature/accessible-button-contrast | 7e7680e | style(a11y): raise contrast of primary and outline buttons | — | 23/09/2026 |
| OsoTerra-IoT/OsoTerra---Landing-Page | feature/brand-logo | 45ec869 | feat(branding): add brand logo to header, footer and favicon | — | 23/09/2026 |
| OsoTerra-IoT/OsoTerra---Landing-Page | main | c6ca34a | Delete CNAME | — | 20/09/2026 |
| OsoTerra-IoT/OsoTerra---Landing-Page | main | 4ddfad8 | Create CNAME | — | 20/09/2026 |
| OsoTerra-IoT/OsoTerra---Landing-Page | main | e345926 | feat: add landing page | — | 20/09/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/minimal-redesign | a2d1aa8 | feat(ui): redesign sign-in, sidebar and home with salinity strips | — | 28/09/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/github-pages-deploy | 70ea60a | ci(deploy): publish develop to GitHub Pages with SPA fallback | — | 28/09/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | fix/mobile-topbar-and-sources | d140ca1 | fix(layout): fit mobile top bar and cite each crop source in reports | — | 24/09/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/demo-crops | a0622bc | feat(demo-data): use avocado, table grape and blueberry with sourced thresholds | — | 24/09/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/accessibility-forms | 0b2f463 | fix(a11y): sync filters and tabs with url and tune form fields | — | 24/09/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/ui-components | 5ce55da | feat(ui): switch to outlined icons and announce alert actions | — | 24/09/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/brand-identity | eaa8ed8 | feat(branding): replace placeholder mark with OsoSense logo and favicon | — | 24/09/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/style-guidelines-theme | 0b8c72a | style(theme): apply style guidelines tokens, typography and palette | — | 24/09/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | fix/material-icons-and-demo-advisor | 9774f8a | fix(auth): add material icons class and resolve demo login by role | The @fontsource stylesheet only ships the @font-face; without the .material-icons utility class every icon rendered as literal text. The Technical advisor demo … | 19/09/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/advisor-reports | ed3c57b | feat: add advisor settings page | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/advisor-reports | 444f3a5 | feat: add advisor subscription page | — | 11/09/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/advisor-reports | 6eff504 | feat: add reports with PDF export | — | 11/09/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/advisor-reports | 5e02e5f | feat: add calibration form and records | — | 11/09/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | main | d2db928 | feat: add clients directory | — | 11/09/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | main | 3c2c434 | feat: add plot comparison screen | — | 11/09/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | main | cddc39e | feat: add advisor alerts with corrective actions | — | 11/09/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | main | 5527db0 | feat: add advisor plot detail view | — | 09/09/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | main | e972a6e | feat: add supervised plots list with filters | — | 09/09/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | main | 6314e63 | Turn the empty advisor landing page into a portfolio view: four indicators (clients, supervised plots and area, active alerts, devices online) and a dense table that ranks every supervised plot by how close its latest reading sits to the crop threshold. | The table shows the client, crop, measured conductivity, the ECe threshold and the share of that threshold, so the advisor can triage without opening each plot.… | 09/09/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | main | f2e26d6 | feat(core): add second demo farmer and advisor client roster | The advisor supervises plots from two farms, but only one of the owners existed as a demo account, so client-facing screens could show an owner ID and nothing e… | 09/09/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | main | bea3ab9 | add workspace sidebar and navigation shell | Replace the minimal advisor toolbar with a full workspace shell: an advisor-only sidebar, quick plot search, active alert badge, breadcrumbs and sign out. The s… | 09/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | b2a9ef7 | refactor: move password reset REST resources and interfaces layer documentation to iam package | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | ce592fe | refactor: move user account and advisory link REST resources to iam package | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 2c36ac3 | refactor: move authentication REST resources to iam package | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 853d2cd | refactor: move advisory link controller and REST cross-cutting support to iam package | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 77c0669 | refactor: move authentication and user account controllers to iam package | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 29f8ea2 | refactor: remove obsolete identityaccess package after iam rename | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 84ef4f3 | refactor: move SMTP password reset notifier to iam package | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | f26b477 | refactor: move password hashing security to iam package | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | a8785e1 | refactor: move JWT authentication security to iam package | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | e3c187a | refactor: move password reset token JPA persistence to iam package | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 7270e2b | refactor: move advisory link JPA persistence to iam package | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | f7a72f0 | refactor: move user account JPA persistence to iam package | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | eab22c1 | refactor: move iam application layer package documentation | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 77ffb7a | refactor: move user account query service to iam package | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 92f353d | refactor: move revoke advisory link command service to iam package | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | c70c1df | refactor: move accept advisory link command service to iam package | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 95ea7a9 | refactor: move request advisory link command service to iam package | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 0bdb96c | refactor: move reset password command service to iam package | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 1c6a7e0 | refactor: move request password reset command service to iam package | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 2b7a3b3 | refactor: move authenticate user command service to iam package | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | ed67af8 | refactor: move register user command service to iam package | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | b7e0c15 | refactor: move query service contract to iam package | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | d5ea762 | refactor: move authentication and password domain contracts to iam package | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 9790fd2 | refactor: move advisory link domain contracts to iam package | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 05b647b | refactor: move iam repository interfaces to iam package | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | c05a0da | refactor: move iam domain exceptions and gateways to iam package | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 6968393 | refactor: move iam domain events to iam package | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 85419b4 | refactor: move iam domain model to iam package | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 90f7482 | feat: add database migrations and application configuration | — | 11/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 6d10546 | feat: add identity access REST resources and assemblers | — | 11/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | cb9f229 | feat: add identity access REST controllers | — | 11/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 82c170c | feat: add SMTP password reset notifier | — | 11/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 4508919 | feat: add JWT authentication and password hashing security | — | 11/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | b4acce4 | feat: add JPA persistence adapters for identity access | — | 11/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 9c86b0d | feat: implement identity access query service | — | 11/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 67ccb41 | feat: implement identity access command services | — | 11/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 1583444 | feat: add identity access domain service contracts | — | 11/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 24e235c | feat: add identity access repository interfaces | — | 11/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | d7ee512 | feat: add identity access domain exceptions and gateways | — | 11/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 25c9fc4 | feat: add identity access domain events | — | 11/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | a2254c4 | feat: add identity access domain model | — | 11/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | fac5a6c | chore: scaffold salinity alerting, soil monitoring and subscription billing bounded contexts | — | 11/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 3adee3a | chore: scaffold analytics reporting and farm management bounded contexts | — | 11/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 7c9ad66 | feat: add shared kernel DDD base classes | — | 11/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 91d7294 | feat: add Spring Boot application entry point | — | 11/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 33f6771 | chore: add gitignore and gitattributes | — | 11/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 8c25bdd | chore: add Maven wrapper and build configuration | — | 11/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | main | ae2f504 | Initial commit | — | 11/09/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | develop | 176aa29 | refactor: encabezado de perfil compacto para ver todo sin scroll | El encabezado pasa de un bloque centrado grande (avatar 96dp y tres líneas apiladas) a una fila compacta (avatar 64dp a la izquierda con nombre, correo y rol al | 11/09/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | develop | 3cf07df | fix: perfil desplazable para que no se corte el botón de cerrar sesión | La pantalla de perfil no tenía scroll y, al crecer la lista de opciones, el Spacer con weight empujaba el botón de cerrar sesión contra el borde inferior y lo d | 11/09/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | develop | a79676d | chore: usar el logo de OsoTerra como ícono de la app | Reemplaza el ícono adaptativo vectorial por el escudo del logo (oso y montañas) recortado del logotipo, con set completo de densidades (mdpi a xxxhdpi) e íconos | 11/09/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | develop | 44fbb71 | feat: tablero multiparcela del asesor (EP09) | US40: tablero con todas las parcelas supervisadas (productor, cultivo y categoría de salinidad). US41: ordenamiento por criticidad y filtros por productor y cul | 10/09/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | develop | b3360bb | feat: preferencias de notificación y estado de suscripción | US35: pantalla de preferencias de notificación (nivel mínimo de severidad y canales push/correo) persistida en DataStore. US15: pantalla de estado de suscripció | 10/09/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | develop | f43f26f | feat: gestión de dispositivos y calibración (EP05) | Implementa US23 (registro y vinculación de dispositivo a parcela), US24 (estado del dispositivo: en línea, batería baja, fuera de línea) y US25 (registro de cal | 10/09/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | develop | 1ca2f92 | Initial app design with mockups | — | 07/09/2026 |

#### 6.2.1.5. Testing Suite Evidence for Sprint Review

Las pruebas del Sprint 1 cubren el dominio de Identity and Access Management en el RESTful API y la autenticación, la protección de rutas y los datos de la Web App.

**RESTful API · pruebas unitarias (JUnit 5)** — repositorio https://github.com/OsoTerra-IoT/OsoTerra---Backend, carpeta `src/test`.

| Clase de prueba | Clase probada | Comportamientos verificados |
|---|---|---|
| `UserAccountTest` | `UserAccount` | Registro de un productor activo con el evento `UserRegistered`; rechazo de un asesor sin colegiatura y de un productor con colegiatura; verificación y cambio de contraseña; desactivación de la cuenta; limpieza de eventos pendientes. |
| `EmailAddressTest` | `EmailAddress` | Acepta un correo bien formado y lo normaliza a minúsculas; rechaza correos sin arroba o sin dominio. |
| `AdvisoryLinkTest` | `AdvisoryLink` | Solicitud pendiente sin eventos; rechazo de un asesor que se vincula consigo mismo; aceptación y revocación con sus eventos; errores al aceptar o revocar un vínculo que no está pendiente. |
| `OsosenseBackendApplicationTests` | Contexto de Spring | La aplicación inicia con su configuración. |

**Web App · pruebas unitarias y de navegación (Vitest vía Angular CLI)** — repositorio https://github.com/OsoTerra-IoT/OsoTerra---Web-Application, 32 pruebas que pasan con `ng test`.

| Archivo | Relación | Comportamientos verificados |
|---|---|---|
| `auth.service.spec.ts` | US09, US10, US11, US12 | Rechazo de credenciales inválidas; normalización del correo; colegiatura CIP obligatoria para asesores; correos duplicados; tokens de recuperación de un solo uso y vencidos. |
| `monitoring.service.spec.ts` | US27, US37, US43 | Aislamiento de los datos de cada productor; parcelas asignadas al asesor; validación de parcelas; registro de acciones correctivas y del contador de alertas. |
| `salinity-status.spec.ts` | US27 | Nivel de salinidad con texto; umbral del cultivo visible sin lectura; no comparar conductividad aparente con umbrales de ECe. |
| `app.spec.ts` | US11, US39, US43 | Redirección al inicio de sesión con la ruta de retorno; separación de rutas y menú por rol; cierre de sesión y cambio de idioma sin perder la sesión. |

**Pruebas de aceptación (BDD).** Los criterios de aceptación en Gherkin de la sección 3.1 son la base de los archivos `.feature`. Este es el archivo de la Technical Story del sprint:

```gherkin
Feature: TS01 Authentication endpoints
  As a developer
  I want authentication endpoints
  So that the web and mobile apps can sign users in securely

  Scenario: Valid sign-in
    Given a farmer account registered with "diego.ramos@example.com"
    When the developer sends POST "/api/v1/auth/signin" with valid credentials
    Then the response status is 200
    And the body contains a token and its expiration time

  Scenario: Invalid credentials
    Given a farmer account registered with "diego.ramos@example.com"
    When the developer sends POST "/api/v1/auth/signin" with a wrong password
    Then the response status is 401
    And the body contains an error message without internal details
```

En el Sprint 2 este archivo se automatizó con Cucumber (sección 6.2.2.5).

Commits relacionados con pruebas en el Sprint 1:

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| OsoTerra-IoT/OsoTerra---Web-Application | feature/advisor-reports | dbc04bd | test: update route tests and advisor docs | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 35dfd38 | test: move iam domain and application tests to iam package | — | 12/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | c5065cd | test: add identity access domain and application tests | — | 11/09/2026 |

#### 6.2.1.6. Execution Evidence for Sprint Review

Al cierre del Sprint 1 están publicados el Landing Page y la Web App. El visitante recorre el Landing Page en inglés o español y, desde los planes, llega al registro de la Web App. En la Web App, el productor y el asesor inician sesión con sus cuentas de demostración y cada uno ve su propio menú y sus vistas.

<div align="center">
<img src="../assets/sprint-1/landing-desplegada.png" alt="Landing Page publicado en GitHub Pages" width="800">
<p><em>Figura 6.3. Landing Page publicado.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-1/webapp-desplegada.png" alt="Inicio de sesión de la Web App publicada" width="800">
<p><em>Figura 6.4. Inicio de sesión de la Web App publicada.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-1/webapp-02-productor-inicio.png" alt="Inicio del productor en la Web App" width="800">
<p><em>Figura 6.5. Inicio del productor.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-1/webapp-04-detalle-parcela.png" alt="Detalle de parcela en la Web App" width="800">
<p><em>Figura 6.6. Detalle de parcela con la lectura y la tendencia.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-1/webapp-05-alertas.png" alt="Bandeja de alertas del productor" width="800">
<p><em>Figura 6.7. Bandeja de alertas y registro de acciones.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-1/webapp-07-asesor-inicio.png" alt="Inicio del asesor con parcelas ordenadas por riesgo" width="800">
<p><em>Figura 6.8. Inicio del asesor con las parcelas ordenadas por riesgo.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-1/webapp-08-asesor-comparar.png" alt="Comparación de parcelas del asesor" width="800">
<p><em>Figura 6.9. Comparación de parcelas.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-1/webapp-09-asesor-reportes.png" alt="Reportes del asesor" width="800">
<p><em>Figura 6.10. Reportes con exportación a PDF.</em></p>
</div>

Video de la navegación del Sprint 1: <https://upcedupe-my.sharepoint.com/:v:/g/personal/u202312629_upc_edu_pe/IQBW9pKD0m2aTYL4WPlSa8bFAei65ipPDVodq3Sx95FNhmE>

#### 6.2.1.7. Services Documentation Evidence for Sprint Review

El alcance comprometido del Sprint 1 para el RESTful API fueron los endpoints de Identity and Access Management (TS01). En la última semana del sprint el equipo también expuso los endpoints de los otros cinco bounded contexts y adelantó la documentación OpenAPI de la Technical Story TS04, generada con springdoc-openapi a partir de los controladores. El API todavía se ejecuta de forma local, por lo que la documentación se consulta en las URL locales:

- **Swagger UI:** `http://localhost:8080/swagger-ui.html`. El selector *Select a definition* muestra una definición por bounded context.
- **Especificación OpenAPI 3.1 por bounded context:** `http://localhost:8080/v3/api-docs/{grupo}`, con los grupos `iam`, `subscription-billing`, `farm-management`, `soil-monitoring`, `salinity-alerting` y `analytics-reporting`. El grupo `all` reúne todos los endpoints.

Todos los endpoints usan JSON y la ruta base `/api/v1`. Salvo los de `/api/v1/auth/**` y el webhook de pagos, exigen la cabecera `Authorization: Bearer <token>` con el JWT obtenido al iniciar sesión, y el usuario se identifica a partir de ese token y no de un parámetro. En Swagger UI el token se ingresa una sola vez con el botón *Authorize*. La documentación publicada en un entorno desplegado se agrega en el Sprint 2, junto con el despliegue del API.

Las tablas siguientes resumen las acciones de cada bounded context. Después de cada tabla se muestra su definición en Swagger UI.

**Identity and Access Management** (`/v3/api-docs/iam`)

| Endpoint | Acción | Verbo | Sintaxis de llamada | Parámetros | Respuesta |
|---|---|---|---|---|---|
| `/api/v1/auth/signup` | Registrar cuenta | POST | `POST /api/v1/auth/signup` | Cuerpo: `email`, `password` (mínimo 8), `firstName`, `lastName`, `role` (`FARMER` o `ADVISOR`), `professionalLicenseNumber` (obligatorio para asesores) | `201 Created` con la cuenta: `id`, `email`, `firstName`, `lastName`, `role`, `active`, `createdAt`. |
| `/api/v1/auth/signin` | Iniciar sesión | POST | `POST /api/v1/auth/signin` | Cuerpo: `email`, `password` | `200 OK` con `token` (JWT), `expiresAt` y los datos de la cuenta. |
| `/api/v1/auth/google` | Iniciar sesión con Google | POST | `POST /api/v1/auth/google` | Cuerpo: `idToken` (emitido por Google), `role`, `professionalLicenseNumber` (para asesores) | `200 OK` con `token` (JWT), `expiresAt` y los datos de la cuenta. |
| `/api/v1/auth/password-reset-requests` | Solicitar restablecimiento | POST | `POST /api/v1/auth/password-reset-requests` | Cuerpo: `email` | `202 Accepted`; si la cuenta existe, se envía el enlace por correo. |
| `/api/v1/auth/password-resets` | Restablecer contraseña | POST | `POST /api/v1/auth/password-resets` | Cuerpo: `token`, `newPassword` (mínimo 8) | `204 No Content`. |
| `/api/v1/users/me` | Consultar mi cuenta | GET | `GET /api/v1/users/me` | Cabecera `Authorization: Bearer <token>` | `200 OK` con los datos de la cuenta autenticada. |
| `/api/v1/advisory-links` | Solicitar vínculo de asesoría | POST | `POST /api/v1/advisory-links` | Cabecera con token del asesor; cuerpo: `farmerId` | `201 Created` con `id`, `advisorId`, `farmerId`, `status` (`PENDING`) y `requestedAt`. |
| `/api/v1/advisory-links/{id}/acceptance` | Aceptar vínculo | POST | `POST /api/v1/advisory-links/12/acceptance` | Ruta: `id`; cabecera con token del productor | `200 OK` con el vínculo en estado `ACCEPTED` y `respondedAt`. |
| `/api/v1/advisory-links/{id}/revocation` | Revocar vínculo | POST | `POST /api/v1/advisory-links/12/revocation` | Ruta: `id`; cabecera con token de una de las partes | `200 OK` con el vínculo en estado `REVOKED`. |

<div align="center">
<img src="../assets/swagger/swagger-iam.jpeg" alt="Swagger UI con la definición de Identity and Access Management" width="800">
<p><em>Figura 6.11. Definición de Identity and Access Management en Swagger UI: autenticación, inicio de sesión con Google, vínculos de asesoría y cuenta del usuario.</em></p>
</div>

Ejemplo de respuesta de `POST /api/v1/auth/signin` con datos de muestra:

```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9…",
  "expiresAt": "2026-10-04T20:00:00Z",
  "user": {
    "id": 1,
    "email": "diego.ramos@example.com",
    "firstName": "Diego",
    "lastName": "Ramos",
    "role": "FARMER",
    "professionalLicenseNumber": null,
    "active": true,
    "createdAt": "2026-09-12T10:15:00"
  }
}
```

**Subscription and Billing** (`/v3/api-docs/subscription-billing`)

| Endpoint | Acción | Verbo | Sintaxis de llamada | Parámetros | Respuesta |
|---|---|---|---|---|---|
| `/api/v1/subscription-plans` | Listar planes | GET | `GET /api/v1/subscription-plans` | — | `200 OK` con los planes activos: `id`, `name`, `priceAmount`, `priceCurrency`, `billingCycle`, `maxPlots`, `free`, `active`. |
| `/api/v1/subscriptions` | Solicitar suscripción | POST | `POST /api/v1/subscriptions` | Cuerpo: `subscriptionPlanId` | `201 Created` con `id`, `userAccountId`, `subscriptionPlanId`, `status`, `quotaTotal`, `quotaConsumed`, `periodStartDate` y `periodEndDate`. |
| `/api/v1/subscriptions/mine` | Consultar mis suscripciones | GET | `GET /api/v1/subscriptions/mine` | — | `200 OK` con la lista de suscripciones del usuario autenticado. |
| `/api/v1/subscriptions/{id}` | Consultar suscripción | GET | `GET /api/v1/subscriptions/5` | Ruta: `id` | `200 OK` con la suscripción. |
| `/api/v1/subscriptions/{id}/cancellation` | Cancelar suscripción | POST | `POST /api/v1/subscriptions/5/cancellation` | Ruta: `id` | `200 OK` con la suscripción y su nuevo `status`. |
| `/api/v1/payments/webhook` | Recibir evento de pago de Stripe | POST | `POST /api/v1/payments/webhook` | Cuerpo: evento de Stripe sin transformar; cabecera `Stripe-Signature` | `200 OK` sin cuerpo. Es el punto de integración con el servicio externo de pagos y no requiere JWT. |

<div align="center">
<img src="../assets/swagger/swagger-subscription-billing.jpeg" alt="Swagger UI con la definición de Subscription and Billing" width="800">
<p><em>Figura 6.12. Definición de Subscription and Billing en Swagger UI: suscripciones, planes y webhook de pagos.</em></p>
</div>

**Farm Management** (`/v3/api-docs/farm-management`)

| Endpoint | Acción | Verbo | Sintaxis de llamada | Parámetros | Respuesta |
|---|---|---|---|---|---|
| `/api/v1/farms` | Registrar finca | POST | `POST /api/v1/farms` | Cuerpo: `name`, `department`, `province`, `district` | `201 Created` con `id`, `ownerId`, `name`, `department`, `province`, `district` y `createdAt`. |
| `/api/v1/farms/mine` | Listar mis fincas | GET | `GET /api/v1/farms/mine` | — | `200 OK` con las fincas del usuario autenticado. |
| `/api/v1/farms/{id}` | Consultar finca | GET | `GET /api/v1/farms/3` | Ruta: `id` | `200 OK` con la finca. |
| `/api/v1/plots` | Registrar parcela | POST | `POST /api/v1/plots` | Cuerpo: `farmId`, `name`, `areaHectares`, `latitude`, `longitude` | `201 Created` con `id`, `farmId`, `cropId`, `name`, `areaHectares`, `latitude`, `longitude`, `active` y `createdAt`. |
| `/api/v1/plots` | Listar parcelas de una finca | GET | `GET /api/v1/plots?farmId=3` | Query: `farmId` | `200 OK` con las parcelas de la finca. |
| `/api/v1/plots/{id}` | Consultar parcela | GET | `GET /api/v1/plots/7` | Ruta: `id` | `200 OK` con la parcela. |
| `/api/v1/plots/{id}/crop` | Asignar cultivo | POST | `POST /api/v1/plots/7/crop` | Ruta: `id`; cuerpo: `cropId` | `200 OK` con la parcela y su `cropId` actualizado. |
| `/api/v1/plots/{id}/deactivation` | Desactivar parcela | POST | `POST /api/v1/plots/7/deactivation` | Ruta: `id` | `200 OK` con la parcela en `active: false`. |
| `/api/v1/devices` | Registrar dispositivo | POST | `POST /api/v1/devices` | Cuerpo: `activationCode` | `201 Created` con `id`, `plotId`, `activationCode`, `status`, `calibrationFactor`, `batteryLevel`, `firmwareVersion`, `readingIntervalMinutes` y `lastSeenAt`. |
| `/api/v1/devices/{id}/attachment` | Instalar dispositivo en parcela | POST | `POST /api/v1/devices/4/attachment` | Ruta: `id`; cuerpo: `plotId` | `200 OK` con el dispositivo asociado a la parcela. |
| `/api/v1/devices/{id}` | Consultar dispositivo | GET | `GET /api/v1/devices/4` | Ruta: `id` | `200 OK` con el dispositivo. |
| `/api/v1/crops` | Listar cultivos | GET | `GET /api/v1/crops` | — | `200 OK` con `id`, `commonName`, `scientificName`, `salinityThresholdDsM`, `saltToleranceClass` y `sourceReference` de cada cultivo. |
| `/api/v1/crops/{id}` | Consultar cultivo | GET | `GET /api/v1/crops/1` | Ruta: `id` | `200 OK` con el cultivo y su umbral de salinidad. |

<div align="center">
<img src="../assets/swagger/swagger-farm-management.jpeg" alt="Swagger UI con la definición de Farm Management" width="800">
<p><em>Figura 6.13. Definición de Farm Management en Swagger UI: parcelas, fincas, dispositivos y cultivos.</em></p>
</div>

**Soil Monitoring** (`/v3/api-docs/soil-monitoring`)

| Endpoint | Acción | Verbo | Sintaxis de llamada | Parámetros | Respuesta |
|---|---|---|---|---|---|
| `/api/v1/soil-readings/batches` | Ingerir lote de lecturas | POST | `POST /api/v1/soil-readings/batches` | Cuerpo: `deviceId` y `readings`, una lista con `rawConductivityDsM`, `compensatedConductivityDsM`, `compensationFactor`, `moisturePercentage`, `temperatureCelsius` y `capturedAt` | `201 Created` con `id`, `deviceId`, `status`, `submittedAt`, `acceptedCount` y `discardedCount`. |
| `/api/v1/soil-readings` | Listar lecturas de una parcela | GET | `GET /api/v1/soil-readings?plotId=7` | Query: `plotId` | `200 OK` con las lecturas: conductividad cruda y compensada, humedad, temperatura y `capturedAt`. |
| `/api/v1/calibration-records` | Registrar calibración | POST | `POST /api/v1/calibration-records` | Cuerpo: `deviceId`, `labConductivityDsM`, `samplingDate`, `laboratoryName`, `deviceReadingAtSampling` | `201 Created` con el registro y el `resultingFactor` calculado. |
| `/api/v1/calibration-records` | Listar calibraciones de un dispositivo | GET | `GET /api/v1/calibration-records?deviceId=4` | Query: `deviceId` | `200 OK` con el historial de calibraciones del dispositivo. |

<div align="center">
<img src="../assets/swagger/swagger-soil-monitoring.jpeg" alt="Swagger UI con la definición de Soil Monitoring" width="800">
<p><em>Figura 6.14. Definición de Soil Monitoring en Swagger UI: ingesta de telemetría, calibración y consulta de lecturas.</em></p>
</div>

**Salinity Alerting** (`/v3/api-docs/salinity-alerting`)

| Endpoint | Acción | Verbo | Sintaxis de llamada | Parámetros | Respuesta |
|---|---|---|---|---|---|
| `/api/v1/salinity-alerts` | Listar alertas de una parcela | GET | `GET /api/v1/salinity-alerts?plotId=7` | Query: `plotId` | `200 OK` con `id`, `plotId`, `observedConductivityDsM`, `appliedThresholdDsM`, `excessRatio`, `severity`, `status` y `generatedAt` de cada alerta. |
| `/api/v1/salinity-alerts/{id}` | Consultar alerta | GET | `GET /api/v1/salinity-alerts/21` | Ruta: `id` | `200 OK` con la alerta. |
| `/api/v1/salinity-alerts/{id}/acknowledgement` | Confirmar alerta | POST | `POST /api/v1/salinity-alerts/21/acknowledgement` | Ruta: `id` | `200 OK` con la alerta, `acknowledgedBy` y `acknowledgedAt`. |
| `/api/v1/salinity-alerts/{id}/corrective-actions` | Registrar acción correctiva | POST | `POST /api/v1/salinity-alerts/21/corrective-actions` | Ruta: `id`; cuerpo: `actionType`, `executedAt`, `notes` | `201 Created` con `id`, `salinityAlertId`, `actionType`, `executedAt`, `notes`, `registeredBy` y `registeredAt`. |
| `/api/v1/notification-preferences/mine` | Consultar mis preferencias de notificación | GET | `GET /api/v1/notification-preferences/mine` | — | `200 OK` con `minimumSeverity`, `channel`, `pushDeviceToken` y `preferredLanguage`. Si el usuario no las configuró, devuelve los valores por defecto. |
| `/api/v1/notification-preferences/mine` | Actualizar mis preferencias de notificación | PUT | `PUT /api/v1/notification-preferences/mine` | Cuerpo: `minimumSeverity`, `channel`, `pushDeviceToken` | `200 OK` con las preferencias guardadas. |

<div align="center">
<img src="../assets/swagger/swagger-salinity-alerting.jpeg" alt="Swagger UI con la definición de Salinity Alerting" width="800">
<p><em>Figura 6.15. Definición de Salinity Alerting en Swagger UI: alertas, acciones correctivas y preferencias de notificación.</em></p>
</div>

**Analytics and Reporting** (`/v3/api-docs/analytics-reporting`)

| Endpoint | Acción | Verbo | Sintaxis de llamada | Parámetros | Respuesta |
|---|---|---|---|---|---|
| `/api/v1/dashboard/plots/{plotId}` | Consultar tablero de una parcela | GET | `GET /api/v1/dashboard/plots/7` | Ruta: `plotId` | `200 OK` con `plotId`, `plotName`, `areaHectares`, `cropName` y `recentAlerts` (severidad, estado y fecha). |
| `/api/v1/salinity-trends` | Calcular tendencia de salinidad | POST | `POST /api/v1/salinity-trends` | Cuerpo: `plotId`, `periodStart`, `periodEnd` | `201 Created` con `id`, `plotId`, el periodo, `slopeDsMPerDay`, `direction`, `readingCount` y `computedAt`. |
| `/api/v1/salinity-trends` | Listar tendencias de una parcela | GET | `GET /api/v1/salinity-trends?plotId=7` | Query: `plotId` | `200 OK` con las tendencias calculadas para la parcela. |
| `/api/v1/plot-reports` | Generar reporte de parcela | POST | `POST /api/v1/plot-reports` | Cuerpo: `plotId`, `periodStart`, `periodEnd` | `201 Created` con `id`, `plotId`, `generatedBy`, el periodo y `generatedAt`. |
| `/api/v1/plot-reports` | Listar reportes de una parcela | GET | `GET /api/v1/plot-reports?plotId=7` | Query: `plotId` | `200 OK` con los reportes de la parcela. |
| `/api/v1/plot-reports/{id}/sections` | Consultar secciones del reporte | GET | `GET /api/v1/plot-reports/9/sections` | Ruta: `id` | `200 OK` con `id`, `title`, `sectionType`, `content` y `displayOrder` de cada sección. |
| `/api/v1/plot-reports/{id}/export` | Exportar reporte en PDF | GET | `GET /api/v1/plot-reports/9/export` | Ruta: `id` | `200 OK` con el archivo PDF (`application/pdf`). |
| `/api/v1/plot-comparisons` | Comparar parcelas | GET | `GET /api/v1/plot-comparisons?plotIds=7,8&periodStart=2026-09-01&periodEnd=2026-09-30` | Query: `plotIds` (de 2 a 4), `periodStart`, `periodEnd` | `200 OK` con una serie por parcela: `plotId`, `plotName` y `points` (`capturedAt`, `compensatedConductivityDsM`). |

<div align="center">
<img src="../assets/swagger/swagger-analytics-reporting.jpeg" alt="Swagger UI con la definición de Analytics and Reporting" width="800">
<p><em>Figura 6.16. Definición de Analytics and Reporting en Swagger UI: tendencias, reportes, comparación de parcelas y tablero.</em></p>
</div>

Repositorio del RESTful API: https://github.com/OsoTerra-IoT/OsoTerra---Backend.

Commits relacionados con la documentación de servicios en este sprint, integrados en `develop` mediante el pull request #3 (`5a30a2c`) desde la rama `feature/swagger-openapi-documentation`:

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| OsoTerra-IoT/OsoTerra---Backend | feature/swagger-openapi-documentation | fea3730 | build: add springdoc OpenAPI dependency | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/swagger-openapi-documentation | e8fc344 | feat: permit Swagger UI and OpenAPI docs routes | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/swagger-openapi-documentation | 43f4740 | feat: add OpenAPI configuration with JWT bearer scheme | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/swagger-openapi-documentation | a28d482 | feat: group OpenAPI documentation by bounded context | — | 30/09/2026 |

Los recursos REST de Identity and Access Management documentados provienen de los commits `2c36ac3` (autenticación), `ce592fe` (cuenta y vínculos de asesoría) y `b2a9ef7` (restablecimiento de contraseña).

#### 6.2.1.8. Software Deployment Evidence for Sprint Review

En el Sprint 1 se publicaron los dos productos que exige el TB1, sin crear cuentas nuevas ni usar un proveedor cloud: ambos se sirven desde GitHub Pages, dentro de la organización OsoTerra-IoT.

1. **Landing Page.** Se integraron en `develop` las ramas de logo, contraste y meta tags, y se configuró GitHub Pages para publicar desde `develop`. El sitio quedó en https://osoterra-iot.github.io/OsoTerra---Landing-Page/ con los botones de planes enlazados al registro de la Web App.
2. **Web App.** Se agregó el flujo `deploy-pages.yml` de GitHub Actions, se habilitó GitHub Pages con origen en Actions y se permitió desplegar desde `develop` en el entorno `github-pages`. La primera ejecución terminó en 47 segundos y publicó la Web App en https://osoterra-iot.github.io/OsoTerra---Web-Application/.

<div align="center">
<img src="../assets/sprint-1/actions-webapp.png" alt="Ejecuciones de GitHub Actions del repositorio de la Web App" width="800">
<p><em>Figura 6.17. Ejecución del flujo «Deploy to GitHub Pages» de la Web App.</em></p>
</div>

La figura muestra la ejecución del flujo de despliegue sobre `develop`, junto con las revisiones automáticas de código de las ramas de feature. Las Figuras 6.3 y 6.4 muestran los dos productos ya publicados. El RESTful API, la Mobile App con Firebase App Distribution, el Edge Service y la Embedded Application se despliegan desde el Sprint 2, con los pasos de la sección 6.1.4.

#### 6.2.1.9. Team Collaboration Insights during Sprint

El trabajo del Sprint 1 se organizó por producto, con un líder por repositorio. Las capturas muestran la actividad de cada repositorio en su rama `develop`.

<div align="center">
<img src="../assets/sprint-1/commits-webapp.png" alt="Historial de commits de la Web App" width="800">
<p><em>Figura 6.18. Commits de la Web App en develop.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-1/network-webapp.png" alt="Network graph de la Web App" width="800">
<p><em>Figura 6.19. Network graph de la Web App: ramas de feature integradas en develop.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-1/commits-landing.png" alt="Historial de commits del Landing Page" width="800">
<p><em>Figura 6.20. Commits del Landing Page en develop.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-1/commits-mobile.png" alt="Historial de commits de la Mobile App" width="800">
<p><em>Figura 6.21. Commits de la Mobile App en develop.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-1/contrib-report.png" alt="Contributors del repositorio del informe" width="800">
<p><em>Figura 6.22. Contribuciones al informe por integrante.</em></p>
</div>

| Integrante | Landing Page | Web App | RESTful API | Mobile App | Informe |
|---|---|---|---|---|---|
| Barturen Panez, Iker Gabriel (krxxg04) | | | 49 | | 64 |
| Encalada Salazar, Alexis (Alexiz248) | | 14 | 1 | 1 | 6 |
| Goñe Araccata, Esther Abigail (abigoe02) | 3 | | | | 12 |
| Ortiz Alarcon, Victor Nicolas (Nico1234556) | | | | | 15 |
| Salazar Caballero, Alvaro Fabrizzio (DymianUPC) | | 1 | | | 7 |
| Santiago Peña, Andreow Jomark (andrew65411) | 4 | 9 | | | 22 |
| Tumi Oliden, Manuel Ignacio (ManuelTumi2224) | | | | 7 | 9 |

*Número de commits sin contar merges, por repositorio, hasta el 28 de septiembre de 2026.*

**Interpretación del equipo.** Cada producto avanzó con un integrante que concentró la mayoría de los commits: Iker en el RESTful API, Alexis en la Web App, Abigail en el Landing Page y Manuel en la Mobile App. El informe es el repositorio con participación más repartida. La concentración aceleró el primer sprint, pero no cumple todavía con que todos los integrantes participen en cada producto. Para el Sprint 2 el equipo acuerda que los colaboradores de la matriz de liderazgo (sección 6.2.1.2) tomen tareas propias en cada repositorio, integren por pull request y que cada pull request sea revisado por otro integrante antes de entrar a `develop`.

### 6.2.2. Sprint 2

#### 6.2.2.1. Sprint Planning 2

En el Sprint 2 el equipo conectó los productos con el RESTful API real. El API se desplegó en Railway con PostgreSQL, la Web App y la Mobile App dejaron de usar datos de demostración para consumirlo, y se completaron los flujos de gestión de fincas y parcelas, vinculación de sensores, ingesta de lecturas desde el Edge Service, alertas por umbral y acciones correctivas. El sprint empezó el 5 de octubre de 2026, después de la entrega del TB1, y cierra con el AV2 en la semana 12; la evidencia de esta sección corresponde al avance al 18 de octubre de 2026, y al 22 de octubre para la primera versión del Edge Service y de la Embedded Application y para las pruebas de aceptación automatizadas.

El Sprint Planning tomó como base el Product Backlog de la sección 3.3, a partir de la primera User Story que no entró en el Sprint 1, y las conclusiones de la revisión y la retrospectiva del Sprint 1.

| Sprint # | Sprint 2 |
|---|---|
| **Sprint Planning Background** | |
| Date | 2026-10-05 |
| Time | 08:00 PM |
| Location | Reunión virtual en Google Meet |
| Prepared By | Santiago Peña, Andreow Jomark |
| Attendees (to planning meeting) | Barturen Panez, Iker Gabriel / Encalada Salazar, Alexis / Goñe Araccata, Esther Abigail / Ortiz Alarcon, Victor Nicolas / Salazar Caballero, Alvaro Fabrizzio / Santiago Peña, Andreow Jomark / Tumi Oliden, Manuel Ignacio |
| Sprint 1 Review Summary | Se publicaron el Landing Page y la Web App en GitHub Pages, con las vistas del productor y del asesor sobre datos de demostración, y el RESTful API expuso los endpoints de los seis bounded contexts en local. El profesor pidió en el TB1 usar el modelo oficial de carátula y enlaces con URL completa en el informe; ambas correcciones se integraron antes de iniciar el sprint. |
| Sprint 1 Retrospective Summary | La concentración de commits en un integrante por producto aceleró el primer sprint, pero no cumple con que todos participen en cada producto. Se acordó que los colaboradores de la matriz de liderazgo tomen tareas propias en cada repositorio, que todo cambio entre por pull request revisado por otro integrante y que la Web App deje de depender del servicio de demostración. |
| **Sprint Goal & User Stories** | |
| Sprint 2 Goal | *Our focus is on* llevar a productores y asesores técnicos de los datos de demostración a datos reales: registrar fincas y parcelas, vincular el sensor con su código de activación y recibir alertas cuando la salinidad supera el umbral del cultivo, con el RESTful API desplegado en la nube. *We believe it delivers* a los productores la certeza de que lo que ven corresponde a su parcela, a los asesores la supervisión de las parcelas de sus clientes y al equipo de desarrollo un contrato de API publicado para integrar el Edge Service. *This will be confirmed when* un productor registra una parcela, vincula su sensor y ve en la Web App y en la Mobile App la alerta generada por una lectura enviada por el Edge Service, registra una acción correctiva que resuelve la alerta, y la documentación OpenAPI del API desplegado responde en una URL pública. |
| Sprint 2 Velocity | 60 Story Points |
| Sum of Story Points | 60 Story Points |

#### 6.2.2.2. Aspect Leaders and Collaborators

En el Sprint 2 los aspectos pasan de las vistas de cada rol a las capas que integran la solución: el RESTful API con sus seis bounded contexts, la integración de la Web App con el API, la Mobile App, el despliegue en la nube, la primera versión del Edge Service y de la Embedded Application, y el Landing Page, que solo actualiza sus enlaces a la Web App.

| Team Member (Last Name, First Name) | GitHub Username | Web Services · Bounded Contexts | Web App · Integración con el API | Mobile App | Despliegue cloud | Edge Service · Embedded App | Landing Page |
|---|---|---|---|---|---|---|---|
| Barturen Panez, Iker Gabriel | krxxg04 | L | | | C | | |
| Encalada Salazar, Alexis | Alexiz248 | C | C | C | | | |
| Goñe Araccata, Esther Abigail | abigoe02 | | | | | | L |
| Ortiz Alarcon, Victor Nicolas | Nico1234556 | C | C | | | | |
| Salazar Caballero, Alvaro Fabrizzio | DymianUPC | | C | | | | C |
| Santiago Peña, Andreow Jomark | andrew65411 | C | L | C | L | L | C |
| Tumi Oliden, Manuel Ignacio | ManuelTumi2224 | | | L | | | |

L: líder del aspecto. C: colaborador.

#### 6.2.2.3. Sprint Backlog 2

El objetivo del Sprint 2 es que los productos trabajen con datos reales del RESTful API desplegado. Las User Stories y Technical Stories se tomaron del Product Backlog (sección 3.3) en su orden, desde TS02, hasta completar la velocidad de 60 Story Points. Las User Stories de suscripción, reportes, calibración y notificación móvil quedan para el Sprint 3.

El tablero del sprint está en el mismo tablero público de Trello del Sprint 1: https://trello.com/b/adykOjs5/ososense-backlog

La figura muestra el tablero al cierre del sprint: las User Stories y Technical Stories del Sprint 2 encabezan la lista *Done*, seguidas de las del Sprint 1. Las Technical Stories ya usan los IDs TS01 a TS10 de la sección 3.3.

<div align="center">
<img src="../assets/sprint-2/trello-sprint-2.png" alt="Tablero de Trello con las User Stories del Sprint 2 en Done" width="800">
<p><em>Figura 6.23. Tablero del Sprint 2 en Trello.</em></p>
</div>

<table>
  <tr><th>Sprint #</th><th colspan="7">Sprint 2</th></tr>
  <tr><th colspan="2">User Story</th><th colspan="6">Work-Item / Task</th></tr>
  <tr><th>Story Id</th><th>Story Title</th><th>Task Id</th><th>Task Title</th><th>Task Description</th><th>Estimation (Hours)</th><th>Assigned To</th><th>Status (To-do / In-Process / To-Review / Done)</th></tr>
  <tr><td>TS02</td><td>Exponer endpoints de parcelas</td><td>T26</td><td>Shared kernel por capas</td><td>Reorganizar el shared kernel en paquetes domain, application e interfaces y migrar los seis bounded contexts.</td><td>6</td><td>Barturen Panez, Iker Gabriel</td><td>Done</td></tr>
  <tr><td>TS02</td><td>Exponer endpoints de parcelas</td><td>T27</td><td>Editar fincas y parcelas</td><td>Exponer <code>PUT /farms/{id}</code> y <code>PUT /plots/{id}</code> con validación de propietario.</td><td>3</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US19</td><td>Registrar finca</td><td>T28</td><td>Fincas contra el API</td><td>Registrar y editar fincas desde la Web App con el cliente tipado del API.</td><td>3</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US20</td><td>Registrar parcela</td><td>T29</td><td>Parcelas contra el API</td><td>Registrar parcelas con área y coordenadas, y listar las de cada finca.</td><td>3</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US22</td><td>Consultar catálogo de cultivos</td><td>T30</td><td>Cultivos de la costa norte</td><td>Agregar palta y arándano al catálogo de cultivos con su umbral de ECe.</td><td>1</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US21</td><td>Asignar cultivo a parcela</td><td>T31</td><td>Cultivo de la parcela</td><td>Asignar el cultivo desde el formulario de parcela y mostrar su umbral.</td><td>2</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US23</td><td>Editar o dar de baja parcela</td><td>T32</td><td>Edición de parcela</td><td>Editar nombre, área, coordenadas y cultivo de una parcela existente.</td><td>2</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>TS06</td><td>Ingerir telemetría desde Edge</td><td>T33</td><td>Clave del Edge Service</td><td>Autenticar la ingesta de lotes de lecturas con la cabecera <code>X-Edge-Api-Key</code>.</td><td>3</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>TS06</td><td>Ingerir telemetría desde Edge</td><td>T34</td><td>Ingesta tolerante a fallos</td><td>Mantener la ingesta aunque falle el envío de la notificación de una alerta.</td><td>2</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US24</td><td>Vincular dispositivo a parcela</td><td>T35</td><td>Dispositivo de la parcela</td><td>Exponer <code>GET /devices?plotId=</code> para consultar el sensor instalado.</td><td>2</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US24</td><td>Vincular dispositivo a parcela</td><td>T36</td><td>Vincular sensor en la Web App</td><td>Formulario con el código de activación que registra el sensor y lo instala en la parcela.</td><td>4</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>TS03</td><td>Exponer endpoints de telemetría</td><td>T37</td><td>Clientes tipados del API</td><td>Crear los clientes y mapeadores de la Web App para los seis bounded contexts.</td><td>5</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>TS03</td><td>Exponer endpoints de telemetría</td><td>T38</td><td>Repositorios remotos móviles</td><td>Declarar los DTO y endpoints en Retrofit y consumirlos desde repositorios remotos en la Mobile App.</td><td>5</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US31</td><td>Generar alerta por umbral</td><td>T39</td><td>Endpoints de alertas</td><td>Exponer los endpoints REST de Salinity Alerting.</td><td>4</td><td>Barturen Panez, Iker Gabriel</td><td>Done</td></tr>
  <tr><td>US31</td><td>Generar alerta por umbral</td><td>T40</td><td>Alertas en la Web App y la Mobile App</td><td>Mostrar las alertas del API con la misma escala de severidad que los niveles de salinidad.</td><td>3</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US36</td><td>Reconocer alerta</td><td>T41</td><td>Reconocer alerta</td><td>Reconocer alertas desde ambas aplicaciones contra <code>POST /salinity-alerts/{id}/acknowledgement</code>.</td><td>1</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US13</td><td>Vincular asesor con productor</td><td>T42</td><td>Cuentas vinculadas</td><td>Exponer <code>GET /users/me/linked-accounts</code> y las fincas del productor vinculado para el asesor.</td><td>4</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US38</td><td>Configurar preferencias de notificación</td><td>T43</td><td>Preferencias en la Mobile App</td><td>Leer y guardar el nivel mínimo y los canales con <code>/notification-preferences/mine</code>.</td><td>3</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>TS04</td><td>Documentar servicios con OpenAPI</td><td>T44</td><td>OpenAPI por bounded context</td><td>Agrupar la documentación OpenAPI por bounded context con el esquema bearer JWT.</td><td>3</td><td>Barturen Panez, Iker Gabriel</td><td>Done</td></tr>
  <tr><td>—</td><td>Tarea técnica</td><td>T45</td><td>Despliegue en Railway</td><td>Configurar Railway con PostgreSQL, variables de entorno, Java 17 y CORS para las aplicaciones.</td><td>5</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>—</td><td>Tarea técnica</td><td>T46</td><td>Estados de carga y sesión</td><td>Mostrar carga, servidor no disponible y sesión expirada en la Web App y la Mobile App.</td><td>3</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>—</td><td>Tarea técnica</td><td>T47</td><td>Rediseño de la Mobile App</td><td>Aplicar la guía de estilo al arranque, inicio de sesión, inicio, alertas, detalle y perfil.</td><td>6</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>—</td><td>Tarea técnica</td><td>T48</td><td>Enlaces del Landing Page</td><td>Llevar los botones de planes e inicio de sesión a la Web App publicada en Vercel.</td><td>1</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>—</td><td>Tarea técnica</td><td>T49</td><td>Integrar ramas en develop</td><td>Revisar por pull request e integrar en <code>develop</code> las ramas del Sprint 2 de cada repositorio.</td><td>3</td><td>Barturen Panez, Iker Gabriel</td><td>Done</td></tr>
  <tr><td>—</td><td>Tarea técnica</td><td>T50</td><td>Edge Service v1</td><td>Recibir lecturas del dispositivo, validarlas (TS09), compensar la conductividad a 25 °C (TS08), guardarlas en SQLite y sincronizarlas por lotes con el RESTful API, también después de una caída de conexión.</td><td>8</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>—</td><td>Tarea técnica</td><td>T51</td><td>Embedded Application v1</td><td>Firmware del ESP32 con ModestIoT: lectura de conductividad, humedad y temperatura, envío al Edge Service y nivel de salinidad en el LED RGB.</td><td>8</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>—</td><td>Tarea técnica</td><td>T52</td><td>Pruebas de aceptación con Cucumber</td><td>Automatizar los archivos <code>.feature</code> de TS01, US24 y US31 con Cucumber y Steps en Java.</td><td>4</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
</table>

La suma de Story Points del sprint es 60: TS02 (5), US19 (3), US20 (5), US22 (3), US21 (5), US23 (3), TS06 (5), US24 (5), TS03 (5), US31 (8), US36 (2), US13 (5), US38 (3) y TS04 (3). Las tareas técnicas T50 a T52 no suman Story Points: entregan la primera versión del Edge Service y de la Embedded Application que pide esta entrega y automatizan las pruebas de aceptación.

#### 6.2.2.4. Development Evidence for Sprint Review

En el Sprint 2 el RESTful API reorganizó su shared kernel por capas y agregó los endpoints que necesitaban las aplicaciones; la Web App reemplazó el servicio de demostración por clientes tipados del API; la Mobile App pasó a consumir el API con repositorios remotos y se rediseñó con la guía de estilo; el Landing Page actualizó sus enlaces a la Web App; y se crearon los repositorios del Edge Service y de la Embedded Application con su primera versión. El trabajo se hizo en ramas `feature/*` y `fix/*` que se integran en `develop` por pull request.

La tabla reúne los commits de implementación de cada repositorio entre el 29 de septiembre y el 18 de octubre de 2026, sin contar los commits de *merge* ni los de pruebas, que están en la sección 6.2.2.5. Incluye los commits del 29 y 30 de septiembre, posteriores al corte de la sección 6.2.1.4, y los del 22 de octubre del Edge Service, la Embedded Application y la configuración de Cucumber en el RESTful API.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| OsoTerra-IoT/OsoTerra---Backend | feature/cucumber-acceptance-tests | 80298d3 | build(deps): add cucumber 8 with spring and junit platform suite | — | 22/10/2026 |
| OsoTerra-IoT/OsoTerra---Edge-Service | feature/edge-service-v1 | a389362 | docs(readme): describe edge service setup and reading lifecycle | — | 22/10/2026 |
| OsoTerra-IoT/OsoTerra---Edge-Service | feature/edge-service-v1 | a9f3e38 | feat(api): expose capture, sync and health endpoints | — | 22/10/2026 |
| OsoTerra-IoT/OsoTerra---Edge-Service | feature/edge-service-v1 | 3dadf8c | feat(monitoring): buffer readings and sync batches with the platform | — | 22/10/2026 |
| OsoTerra-IoT/OsoTerra---Edge-Service | feature/edge-service-v1 | d7cb159 | feat(monitoring): add reading validation and temperature compensation | — | 22/10/2026 |
| OsoTerra-IoT/OsoTerra---Edge-Service | feature/edge-service-v1 | b9a179c | feat(iam): register gateway devices and authenticate api keys | — | 22/10/2026 |
| OsoTerra-IoT/OsoTerra---Edge-Service | feature/edge-service-v1 | 25319bc | chore(setup): add project configuration and sqlite database | — | 22/10/2026 |
| OsoTerra-IoT/OsoTerra---Edge-Service | feature/edge-service-v1 | 6b08c51 | chore(repo): initialize edge service repository | — | 22/10/2026 |
| OsoTerra-IoT/OsoTerra---Embedded-Application | feature/real-board-calibration | ea10948 | docs(readme): explain real board wifi and moisture calibration | — | 22/10/2026 |
| OsoTerra-IoT/OsoTerra---Embedded-Application | feature/real-board-calibration | 6afe489 | feat(sensors): calibrate moisture between dry and wet readings | — | 22/10/2026 |
| OsoTerra-IoT/OsoTerra---Embedded-Application | feature/real-board-calibration | e677d12 | fix(wifi): scan every channel to join real routers | — | 22/10/2026 |
| OsoTerra-IoT/OsoTerra---Embedded-Application | feature/embedded-app-v1 | 69939f3 | docs(readme): describe circuit, design and behavior | — | 22/10/2026 |
| OsoTerra-IoT/OsoTerra---Embedded-Application | feature/embedded-app-v1 | aa777ff | feat(device): add sampling cycle, button events and pairing | — | 22/10/2026 |
| OsoTerra-IoT/OsoTerra---Embedded-Application | feature/embedded-app-v1 | 2bcc103 | feat(edge-client): send readings to the edge service | — | 22/10/2026 |
| OsoTerra-IoT/OsoTerra---Embedded-Application | feature/embedded-app-v1 | 97abe35 | feat(status-light): show salinity levels with rgb led patterns | — | 22/10/2026 |
| OsoTerra-IoT/OsoTerra---Embedded-Application | feature/embedded-app-v1 | b191f27 | feat(sensors): read soil ec, moisture and ds18b20 temperature | — | 22/10/2026 |
| OsoTerra-IoT/OsoTerra---Embedded-Application | feature/embedded-app-v1 | 13e67b3 | feat(modest-iot): add event, command, sensor and actuator framework | — | 22/10/2026 |
| OsoTerra-IoT/OsoTerra---Embedded-Application | feature/embedded-app-v1 | 0b93e41 | chore(setup): add platformio project and wokwi circuit | — | 22/10/2026 |
| OsoTerra-IoT/OsoTerra---Embedded-Application | feature/embedded-app-v1 | 06b0320 | chore(repo): initialize embedded application repository | — | 22/10/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/sprint-2-integration | 14216d2 | fix(security): accept plain-text JWT secrets of any length | — | 05/10/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/sprint-2-integration | cf1dd24 | feat(security): allow CORS for the apps and public catalog reads | — | 05/10/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/sprint-2-integration | b494100 | fix(deploy): read the platform DATABASE_URL as datasource settings | — | 05/10/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/sprint-2-integration | 6076ecb | fix(build): target Java 17 so Railway's default JDK compiles it | — | 05/10/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/sprint-2-integration | e89ffe4 | fix(deploy): read Railway port and PostgreSQL variables | — | 05/10/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/sprint-2-integration | 68d003c | fix(build): run Flyway migrations with the Boot 4 starter | — | 05/10/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | a28d482 | feat: group OpenAPI documentation by bounded context | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 43f4740 | feat: add OpenAPI configuration with JWT bearer scheme | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | e8fc344 | feat: permit Swagger UI and OpenAPI docs routes | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | fea3730 | build: add springdoc OpenAPI dependency | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 1b81668 | refactor: remove flat shared kernel classes replaced by layered packages | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 1ac06fa | refactor: move CurrentUserId resolver and web MVC configuration to layered shared packages | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 97d31cf | fix: rename Analytics and Reporting exception handler to avoid bean name collision | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | ed972fe | refactor: update Analytics and Reporting REST interfaces to layered shared kernel packages | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 9d588d8 | refactor: update Analytics and Reporting application services to layered shared kernel packages | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 2c4b2c6 | refactor: update Analytics and Reporting domain model to layered shared kernel packages | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 41a4b98 | fix: rename Salinity Alerting exception handler to avoid bean name collision | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | f874cf9 | refactor: update Salinity Alerting REST interfaces to layered shared kernel packages | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | c59cf7a | refactor: update Salinity Alerting application services to layered shared kernel packages | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | f70d118 | refactor: update Salinity Alerting domain model to layered shared kernel packages | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 65acac8 | refactor: update Salinity Alerting domain events to layered shared kernel packages | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 8086755 | fix: rename Soil Monitoring exception handler to avoid bean name collision | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | bdc05da | refactor: update Soil Monitoring application services to layered shared kernel packages | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | d5f9d8b | refactor: update Soil Monitoring domain model to layered shared kernel packages | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 6aa2ef0 | refactor: update Soil Monitoring domain events to layered shared kernel packages | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 5a7308f | fix: rename Farm Management exception handler to avoid bean name collision | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 7d7f6ed | refactor: update Farm Management REST interfaces to layered shared kernel packages | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 87d27fe | refactor: update Farm Management application services to layered shared kernel packages | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 9fd9b52 | refactor: update Farm Management domain model to layered shared kernel packages | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 165b184 | refactor: update Farm Management domain events to layered shared kernel packages | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 0e1f1c6 | fix: rename Subscription and Billing exception handler to avoid bean name collision | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | af9c904 | refactor: update Subscription and Billing REST interfaces to layered shared kernel packages | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 1997fbe | refactor: update Subscription and Billing application services to layered shared kernel packages | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 7948040 | refactor: update Subscription and Billing domain model to layered shared kernel packages | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 0329f2a | refactor: update Subscription and Billing domain events to layered shared kernel packages | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 0811b68 | refactor: update IAM REST interfaces to layered shared kernel packages | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | b9fcf36 | refactor: update IAM application services to layered shared kernel packages | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 4e81722 | refactor: update IAM domain model to layered shared kernel packages | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | b207998 | refactor: update IAM domain events and exceptions to layered shared kernel packages | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 37ba5e7 | refactor: add CurrentUserId annotation to shared interfaces rest package | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 2bb6e4c | refactor: add AggregateRoot to shared domain model package | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 718dac9 | refactor: add Identifier to shared domain model package | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 7722903 | refactor: add ValueObject to shared domain model package | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 48ba938 | refactor: add EntityNotFoundException to shared domain exceptions package | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 2f4cbb2 | refactor: add BusinessRuleViolationException to shared domain exceptions package | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 0f4cbe8 | refactor: add DomainException to shared domain exceptions package | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | adb6064 | refactor: add DomainEvent to shared domain events package | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 524256d | fix: permit error dispatch through the security filter chain | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | c7edda6 | fix: map report section content as a plain text column | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | f31d9e4 | build: remove spring-dotenv dependency | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 439f3bd | fix: load local .env file manually at application startup | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/web-app-support | 10a4280 | feat(farm-management): let owners update farms and plots | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/web-app-support | 19d8ba4 | feat(api-platform): answer 403 for forbidden domain operations | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/web-app-support | da50638 | feat(iam): list accounts linked by advisory links | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/web-app-support | 1ff8a80 | feat(salinity-alerting): list corrective actions of an alert | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/web-app-support | e6ce405 | feat(farm-management): let linked advisors list a farmer's farms | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/web-app-support | 067cb02 | feat(farm-management): seed avocado and blueberry in crop catalog | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/backend-integration | 1afe282 | docs(api-platform): hide current user id from swagger parameters | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/backend-integration | 31be0d9 | feat(farm-management): list the device installed in a plot | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/backend-integration | 0436f01 | refactor(api-platform): drop remaining duplicate exception handlers | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/backend-integration | 1aa2349 | feat(soil-monitoring): authenticate edge telemetry with api key | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/backend-integration | 3c898dd | fix(salinity-alerting): keep ingestion alive when notification fails | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/backend-integration | 0b2de03 | fix(analytics-reporting): map report section content as text column | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/backend-integration | d13e76b | refactor(api-platform): drop duplicate per-context exception handlers | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/api-platform | 313e968 | refactor(iam): reuse shared error body and answer 401 on bad credentials | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/api-platform | ef3d499 | feat(api-platform): add openapi, cors, json errors and user id resolver | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/api-platform | 91d06af | build(deps): add flyway starter, springdoc and embedded postgres | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | fix/action-date-timezone | a762e04 | fix(i18n): agree home headlines with plot and client counts | — | 18/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | fix/action-date-timezone | e242b8d | fix(i18n): show corrective action dates on their calendar day | — | 18/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/device-activation | d6f3e74 | feat(devices): link a sensor to a plot by its activation code | — | 16/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/device-activation | c3e42cf | feat(fake-api): answer device registration and plot attachment | — | 16/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/railway-api | 96b8cb0 | feat(data): handle loading, offline api and expired sessions | — | 16/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/railway-api | c4835e7 | feat(api): point the default build at the Railway backend | — | 16/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/fake-api | a749db2 | refactor(data): read session and monitoring data from the api | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/fake-api | 5e5a689 | feat(fake-api): answer the api contract in the browser with demo data | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/fake-api | 2bdb735 | feat(api): add typed clients for the OsoSense RESTful API | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/railway-api | 877937e | feat(alertas): registrar acciones y rediseñar alertas, detalle y perfil | — | 16/10/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/railway-api | a547157 | feat(api): usar el backend de Railway y cerrar la sesión vencida | — | 16/10/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/rediseno-inicio | 34e7184 | fix(mock): calcular el nivel de salinidad con la regla del backend | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/rediseno-inicio | ee8875c | feat(tablero): rediseñar el inicio del productor con franjas animadas | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/rediseno-inicio | 87a5efe | feat(login): rediseñar el inicio de sesión con panel de marca | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/rediseno-inicio | 0153f7e | feat(inicio): rediseñar la pantalla de arranque con animación de marca | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/rediseno-inicio | af162db | feat(ui): añadir franja de salinidad y corregir insets duplicados | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/rediseno-inicio | fba0bea | style(tema): aplicar la paleta y Plus Jakarta Sans de la guía de estilo | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/backend-api | eadd4b4 | docs(api): documentar el contrato real y el modo backend | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/backend-api | d08d53e | feat(di): alternar entre mock y backend real al compilar | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/backend-api | d45ccd0 | feat(repositorios): consumir el backend con repositorios remotos | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/backend-api | 90ecdd6 | feat(api): declarar DTO y endpoints del RESTful API de OsoSense | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Landing-Page | feature/vercel-web-app-links | 7d0e774 | feat(cta): link buttons and sign-in to the web app on Vercel | — | 05/10/2026 |

#### 6.2.2.5. Testing Suite Evidence for Sprint Review

En el Sprint 2 las pruebas pasan de verificar cada bounded context por separado a recorrer flujos completos contra una base PostgreSQL real. El RESTful API tiene 75 pruebas que pasan con `./mvnw test` (70 de JUnit y 5 escenarios de Cucumber), la Web App 37 con `ng test`, la Mobile App 5 con `./gradlew testDebugUnitTest` y el Edge Service 39 con `pytest`.

**RESTful API · pruebas unitarias y de integración (JUnit 5, Spring MockMvc y PostgreSQL embebido)** — repositorio https://github.com/OsoTerra-IoT/OsoTerra---Backend, rama `feature/sprint-2-integration`.

| Clase de prueba | Tipo | Comportamientos verificados |
|---|---|---|
| `MainFlowIntegrationTest` | Integración | Recorrido del productor de punta a punta: planes y cultivos públicos, `401` sin token, registro e inicio de sesión, finca, parcela con cultivo, registro e instalación del dispositivo, lote de lecturas del Edge con su clave, alerta generada, reconocimiento y acción correctiva. |
| `AdvisorFlowIntegrationTest` | Integración | El asesor vinculado solo lee las fincas de su productor; el catálogo incluye los cultivos de exportación de la costa norte. |
| `OsosenseBackendApplicationTests` | Integración | La aplicación inicia contra PostgreSQL embebido y aplica las migraciones de Flyway. |
| `PlatformDatabaseUrlTest` | Unitaria | Lectura de la variable `DATABASE_URL` que inyecta Railway. |
| `JwtTokenServiceKeyTest` | Unitaria | Secretos JWT en texto plano de cualquier longitud. |
| `UserAccountTest`, `EmailAddressTest`, `AdvisoryLinkTest` | Unitaria | Dominio de Identity and Access Management (17 pruebas). |
| `FarmTest`, `PlotTest`, `CropTest`, `DeviceTest`, `GeoCoordinatesTest` | Unitaria | Dominio de Farm Management (19 pruebas): coordenadas, cultivo asignado, instalación del dispositivo. |
| `SoilReadingTest`, `CalibrationRecordTest` | Unitaria | Dominio de Soil Monitoring: lecturas fuera de rango o con fecha futura y factor de calibración. |
| `SalinityAlertTest`, `NotificationPreferenceTest` | Unitaria | Dominio de Salinity Alerting: severidad por exceso sobre el umbral, reconocimiento y resolución, canal de notificación. |
| `SubscriptionTest`, `SalinityTrendTest` | Unitaria | Ciclo de la suscripción y cálculo de la tendencia de salinidad. |

**Web App · pruebas unitarias y de navegación (Vitest vía Angular CLI)** — repositorio https://github.com/OsoTerra-IoT/OsoTerra---Web-Application, rama `fix/action-date-timezone`. Desde el Sprint 2 las pruebas se ejecutan contra el fake API, que responde el mismo contrato del RESTful API.

| Archivo | Relación | Comportamientos verificados |
|---|---|---|
| `auth.service.spec.ts` | US09–US12 | Inicio de sesión, registro por rol, recuperación de contraseña y cierre de sesión contra el API. |
| `monitoring.service.spec.ts` | US19–US24, US36, US37 | Fincas y parcelas del usuario, vinculación del sensor por código de activación (código en uso, parcela que ya tiene sensor), reconocimiento y acciones correctivas. |
| `salinity-status.spec.ts` | US27 | Nivel de salinidad frente al umbral del cultivo. |
| `locale.service.spec.ts` | US37 | Una fecha sin hora (`yyyy-MM-dd`) se muestra en el mismo día calendario, sin desplazarse por la zona horaria. |
| `app.spec.ts` | US11, US39, US43 | Rutas y menú por rol, redirección al inicio de sesión. |

**Mobile App · pruebas unitarias (JUnit en la JVM)** — repositorio https://github.com/OsoTerra-IoT/OsoTerra---Mobile-Application, rama `feature/railway-api`. `RemoteSupportTest` verifica que la app calcula el nivel de salinidad con la misma regla que las alertas del Backend, la equivalencia de severidades, el formato de las fechas del API, la separación del nombre completo y el mapeo de las preferencias de notificación en ambos sentidos.

**Edge Service · pruebas unitarias y de API (pytest)** — repositorio https://github.com/OsoTerra-IoT/OsoTerra---Edge-Service, rama `feature/edge-service-v1`. El cliente del RESTful API se prueba con respuestas simuladas, así que las pruebas no necesitan red.

| Archivo | Relación | Comportamientos verificados |
|---|---|---|
| `test_domain.py` | TS08, TS09 | Rangos del sensor (conductividad 0–20 dS/m, humedad 0–100 %, temperatura −10 a 60 °C), fecha futura y factor de compensación a 25 °C con la calibración del dispositivo. |
| `test_platform_sync_client.py` | TS06 | Cuerpo del lote que espera `POST /api/v1/soil-readings/batches`, cabecera `X-Edge-Api-Key`, hora local o UTC y lectura de `2xx`, `400`, `401`, `404`, `5xx` y falta de red. |
| `test_soil_readings_api.py` | TS06, TS08, TS09 | Clave del dispositivo, lectura repetida, lectura sin temperatura que no se envía, lectura fuera de rango (`422`), envío inmediato, buffer sin conexión, envío en orden cronológico por lotes y descarte después del límite de errores del servidor. |

La Embedded Application se verifica compilando el firmware con PlatformIO para el ESP32 (`pio run`) y con la prueba de punta a punta de la sección 6.2.2.6.

**Pruebas de aceptación (BDD) con Cucumber.** Los archivos `.feature` de la sección 3.1 se automatizaron con Cucumber 8 y Steps en Java en la rama `feature/cucumber-acceptance-tests` del RESTful API. `RunCucumberTest` ejecuta los archivos de `src/test/resources/features` dentro de `./mvnw test`, con el mismo contexto de Spring y la misma base PostgreSQL embebida que las pruebas de integración. Los Steps llaman al API con MockMvc: `AuthenticationSteps` para TS01, `SensorAndAlertSteps` para US24 y US31, y `CommonSteps` para el código de respuesta. Resultado: 5 escenarios y 23 pasos aprobados. El archivo de TS01 es el de la sección 6.2.1.5; este es el de US24 y US31:

```gherkin
Feature: US24 and US31 Link a sensor and raise a salinity alert
  As a farmer
  I want to link my sensor to a plot and be alerted when salinity exceeds my crop threshold
  So that I can act before the harvest is affected

  Scenario: Sensor linked by its activation code
    Given a farmer with a plot of table grape
    When the farmer registers the device with activation code "OSO-3H8D-5T2W"
    And attaches it to the plot
    Then the device status is "ACTIVE" and it belongs to the plot

  Scenario: Reading above the crop threshold
    Given a farmer with a plot of table grape
    And the plot has an active device
    When the Edge Service sends a batch with a compensated conductivity of 2.4 dS/m
    And the request carries a valid "X-Edge-Api-Key"
    Then the batch is synchronized
    And an open salinity alert with severity "CRITICAL" exists for the plot

  Scenario: Batch without the Edge key
    Given a farmer with a plot of table grape
    And the plot has an active device
    When the Edge Service sends a batch with a compensated conductivity of 2.4 dS/m
    And the request carries no "X-Edge-Api-Key"
    Then the response status is 401
```

Cada escenario crea su propio productor y su propia parcela, así que los escenarios no dependen del orden en que se ejecutan.

Commits relacionados con pruebas en el Sprint 2:

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| OsoTerra-IoT/OsoTerra---Backend | develop | 9f06cec | test: update Analytics and Reporting domain tests to layered shared kernel packages | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | df035a4 | test: update Salinity Alerting domain tests to layered shared kernel packages | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 0d2bed8 | test: update Farm Management domain tests to layered shared kernel packages | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | f8ffa67 | test: update Subscription and Billing domain tests to layered shared kernel packages | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | develop | 66e1236 | test: update IAM domain tests to layered shared kernel packages | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/web-app-support | 9272ef7 | test(farm-management): cover farm and plot updates | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/web-app-support | 9226b05 | test(api-platform): cover advisor access and corrective actions | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/backend-integration | b3e759b | test(api-platform): cover farmer journey from sign-up to alert | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/api-platform | 4109915 | test(api-platform): load context against embedded postgres | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/fake-api | c87ab95 | test(data): run service and route specs against the fake api | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/backend-api | 744d520 | test(repositorios): cubrir reglas de salinidad y formato de fechas | — | 30/09/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | fix/action-date-timezone | e242b8d | fix(i18n): show corrective action dates on their calendar day | — | 18/10/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/cucumber-acceptance-tests | b853ff4 | test(acceptance): automate ts01 and us24-us31 features with cucumber | — | 22/10/2026 |
| OsoTerra-IoT/OsoTerra---Edge-Service | feature/edge-service-v1 | 586b0a7 | test(monitoring): cover domain, sync client and readings api | — | 22/10/2026 |

#### 6.2.2.6. Execution Evidence for Sprint Review

Al cierre de esta revisión el productor y el asesor trabajan con datos del RESTful API. Las capturas de la Web App muestran un recorrido completo con el backend en ejecución local y cuentas de prueba: el productor registra su finca y sus parcelas, vincula el sensor con el código de activación, el Edge Service envía las lecturas, aparece la alerta y el productor registra la acción correctiva. La Mobile App se probó con el mismo flujo en el emulador Android (Pixel 7).

El recorrido se volvió a tomar el 2 de noviembre de 2026 sobre la rama `develop` de los dos productos, de modo que las figuras muestran la versión que está desplegada: ya incluye las correcciones de la evaluación heurística de la sección 6.3.3 (una sola escala de severidad —En vigilancia, Alto y Muy alto—, «Marcar como atendida» en los dos productos, apertura en español y formulario de parcela sin cultivo preseleccionado) y el rediseño del inicio, que encabeza la pantalla con cuántas parcelas necesitan atención y la tendencia de la parcela más crítica. En el escenario de las capturas, el productor tiene tres parcelas: Lote Uva en Muy alto, Lote Palta en Alto y Lote Sur, la parcela a la que se vincula el sensor, que queda En vigilancia con su primera lectura.

<div align="center">
<img src="../assets/sprint-2/webapp-02-mis-parcelas.png" alt="Fincas y parcelas del productor en la Web App" width="800">
<p><em>Figura 6.24. Fincas y parcelas del productor registradas en el RESTful API: Lote Sur todavía sin lectura, porque aún no tiene sensor.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-2/webapp-03-vincular-sensor.png" alt="Formulario para vincular un sensor con su código de activación" width="800">
<p><em>Figura 6.25. Vinculación del sensor con su código de activación (US24).</em></p>
</div>

<div align="center">
<img src="../assets/sprint-2/webapp-04-sensor-vinculado.png" alt="Sensor vinculado a la parcela" width="800">
<p><em>Figura 6.26. Sensor vinculado y conectado a la parcela.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-2/webapp-05-inicio-con-alerta.png" alt="Inicio del productor con una parcela sobre el umbral" width="800">
<p><em>Figura 6.27. Inicio del productor después de la sincronización del Edge: 2 de sus 3 parcelas necesitan atención y Lote Uva está al 173 % del umbral de la uva.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-2/webapp-06-estado-parcela.png" alt="Estado actual de la parcela con humedad y temperatura" width="800">
<p><em>Figura 6.28. Estado actual de la parcela con la última lectura.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-2/webapp-08-alertas.png" alt="Bandeja de alertas con los niveles En vigilancia, Alto y Muy alto" width="800">
<p><em>Figura 6.29. Alertas generadas por el umbral del cultivo, en los tres niveles de severidad (US31).</em></p>
</div>

<div align="center">
<img src="../assets/sprint-2/webapp-09-accion-correctiva.png" alt="Registro de una acción correctiva" width="800">
<p><em>Figura 6.30. Registro de la acción correctiva de una alerta (US37).</em></p>
</div>

<div align="center">
<img src="../assets/sprint-2/webapp-10-alerta-resuelta.png" alt="Alerta resuelta con su acción registrada" width="800">
<p><em>Figura 6.31. Alerta resuelta con la acción registrada —lavado de sales— en el mismo día calendario.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-2/webapp-11-dispositivos.png" alt="Dispositivos del productor" width="800">
<p><em>Figura 6.32. Dispositivos del productor y su estado de conexión.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-2/webapp-12-inicio-asesor.png" alt="Inicio del asesor con las parcelas de su cliente por prioridad" width="800">
<p><em>Figura 6.33. Inicio del asesor vinculado: parcelas de su cliente ordenadas por prioridad (US13, US43).</em></p>
</div>

<div align="center">
<img src="../assets/sprint-2/mobile-01-detalle-parcela.png" alt="Detalle de parcela en la Mobile App" width="260">
<img src="../assets/sprint-2/mobile-02-alertas.png" alt="Alertas en la Mobile App" width="260">
<img src="../assets/sprint-2/mobile-03-accion-correctiva.png" alt="Registro de acción correctiva en la Mobile App" width="260">
<p><em>Figura 6.34. Mobile App: detalle de parcela, alertas y registro de la acción correctiva.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-2/mobile-04-preferencias-notificacion.png" alt="Preferencias de notificación en la Mobile App" width="260">
<img src="../assets/sprint-2/mobile-05-perfil.png" alt="Perfil en la Mobile App" width="260">
<p><em>Figura 6.35. Mobile App: preferencias de notificación (US38) y perfil con los datos de la sesión.</em></p>
</div>

**Contingencia por salinidad crítica en la Web App.** La Web App muestra la contingencia del dispositivo (la minibomba que lava el suelo, sección 5.6) con los escenarios de datos de prueba 7 y 8. En el escenario 7 el dispositivo ya aplicó dos de sus tres lavados: cada uno aparece como acción correctiva «Lavado de sales» con la etiqueta «Lavado automático», que la distingue de las acciones de una persona, y el detalle de la parcela muestra el panel «Contingencia de salinidad · Activa» con los lavados usados (2/3). En el escenario 8 los tres lavados se agotaron y la salinidad sigue en Muy alto, por lo que el panel se pone en rojo y pide que una persona revise la parcela. Son datos de prueba: el dispositivo todavía no envía sus lavados al RESTful API, así que no hay endpoints nuevos.

<div align="center">
<img src="../assets/sprint-2/webapp-lavado-automatico-alertas.png" alt="Alertas con las acciones de lavado automático" width="330">
<img src="../assets/sprint-2/webapp-lavado-automatico-parcela.png" alt="Detalle de parcela con la contingencia activa 2 de 3" width="330">
<p><em>Figura 6.36. Escenario 7 de la Web App: alerta con dos lavados automáticos y detalle de la parcela con la contingencia activa (2/3).</em></p>
</div>

<div align="center">
<img src="../assets/sprint-2/webapp-lavados-agotados-alertas.png" alt="Alertas con tres lavados automáticos" width="330">
<img src="../assets/sprint-2/webapp-lavados-agotados-parcela.png" alt="Detalle de parcela con los lavados agotados" width="330">
<p><em>Figura 6.37. Escenario 8 de la Web App: tres lavados automáticos usados, salinidad todavía Muy alta y aviso de que una persona debe actuar.</em></p>
</div>

**Correcciones y funciones agregadas al cierre del Sprint 2.** Después de la revisión del código se completaron los pendientes que no dependían de servicios externos. Todo está en la rama `develop` de cada repositorio y se verificó con las pruebas automáticas; no se probó contra el RESTful API de Railway ni en un emulador.

| Producto | Cambio | Verificación |
|---|---|---|
| RESTful API | El factor de calibración se guarda en el sensor al registrar una calibración. | 91 pruebas, entre unitarias, de integración y Cucumber |
| RESTful API | `quotaConsumed` es el número real de parcelas activas y crear una parcela por encima del límite del plan activo responde 409. | Incluido en las 91 pruebas |
| RESTful API | Una alerta reconocida pero sin resolver no genera otra de igual o menor severidad; si la severidad sube, sí. | Incluido en las 91 pruebas |
| Web App | Si una parcela falla, el tablero muestra las demás con un aviso; reconocer una alerta que falla muestra el error. | 120 pruebas, `ng build` y revisión de idiomas |
| Web App | Suscripción con planes, parcelas usadas, contratar, cambiar y cancelar; mensaje del límite al recibir el 409; menos peticiones al cargar (de 12 a 10 para el productor y de 18 a 6 al activar un sensor). | Incluido en las 120 pruebas |
| Mobile App | Los errores de red se ven con «Reintentar» en vez de una lista vacía; el asesor no ve acciones de escritura; el nombre del laboratorio y la lectura del sensor se editan al calibrar. | 51 pruebas y `assembleDebug` |
| Mobile App | Suscripción con planes, contratar, cambiar y cancelar, y mensaje del límite de parcelas. | Incluido en las 51 pruebas |

Quedan fuera, a propósito, el cobro con Stripe (un plan de pago queda «pendiente de pago» hasta que el RESTful API reciba el pago), la firma de release y Firebase App Distribution de la Mobile App, que necesitan credenciales del equipo y están descritos en su README.

**Recorrido del dispositivo al RESTful API.** El 22 de octubre se probó la cadena completa en local: el RESTful API de `develop` con PostgreSQL, el Edge Service en el puerto 5000 y lecturas del dispositivo `OS-014` con el mismo JSON que envía la Embedded Application (`deviceId`, `conductivityDsM`, `moisturePercent`, `temperatureCelsius`, cabecera `X-API-Key`). El sensor estaba vinculado a una parcela de palta, con umbral de 1,1 dS/m, de una cuenta de prueba creada solo en ese entorno.

| Lectura del dispositivo | Respuesta del Edge Service | Resultado en el RESTful API |
|---|---|---|
| 0,80 dS/m a 24,1 °C | `201`, conductividad compensada 0,815 dS/m, `SYNCHRONIZED` | Lectura guardada, sin alerta |
| 2,10 dS/m a 27,5 °C | `201`, conductividad compensada 2,0 dS/m, `SYNCHRONIZED` | Alerta `CRITICAL` (1,82 veces el umbral) |
| 1,30 dS/m sin temperatura | `201`, `UNCOMPENSATED`, no se envía (TS08) | — |
| 25 dS/m | `422`, `DISCARDED` por estar fuera de rango (TS09) | — |
| Clave del dispositivo inválida | `401` | — |
| 1,25 y 1,40 dS/m con el API detenido | `201`, `PENDING`; el Edge informa `platformReachable: false` | Al volver el API, el Edge envió las dos lecturas en un lote sin intervención: alertas `WATCH` y `WARNING` |

<div align="center">
<img src="../assets/sprint-2/edge-e2e-edge-readings.png" alt="Lecturas guardadas en el buffer del Edge Service con su estado de sincronización" width="700">
<p><em>Figura 6.38. Buffer del Edge Service: lecturas sincronizadas, sin compensar y descartadas, con el lote del API en el que llegó cada una.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-2/edge-e2e-edge-health.png" alt="Estado del Edge Service" width="700">
<p><em>Figura 6.39. Estado del Edge Service: conexión con el API y lecturas por estado.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-2/edge-e2e-backend-readings.png" alt="Lecturas recibidas por el RESTful API desde el Edge Service" width="700">
<p><em>Figura 6.40. Lecturas que el RESTful API recibió del Edge Service para la parcela, con la conductividad compensada.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-2/edge-e2e-backend-alert.png" alt="Alertas generadas en el RESTful API" width="700">
<p><em>Figura 6.41. Alertas generadas por las lecturas del Edge Service: crítica, vigilancia y advertencia.</em></p>
</div>

La Embedded Application usa el circuito de la sección 5.6: potenciómetros en GPIO 34 y 35 para la conductividad y la humedad (Wokwi no tiene esos sensores), DS18B20 en GPIO 4, LED RGB en GPIO 25, 26 y 27, botón en GPIO 14 y, como contingencia, un relé en GPIO 13 que enciende una minibomba para lavar el suelo cuando la salinidad sigue en Crítico (dos lecturas seguidas, hasta tres lavados, con espera entre uno y otro y sin lavar un suelo saturado). Sigue el estilo ModestIoT del curso: los sensores avisan al dispositivo con eventos y el dispositivo da órdenes al LED con comandos. Con la conductividad compensada que devuelve el Edge, el LED muestra el nivel con las mismas severidades que las alertas del API: verde por debajo del umbral, ámbar hasta 1,2 veces, naranja hasta 1,5 veces y rojo desde 1,5 veces. Una pulsación corta toma una lectura inmediata y una de tres segundos activa el emparejamiento. Para la placa real, la humedad se calibra con las lecturas del sensor capacitivo en aire seco y en agua (`MOISTURE_RAW_DRY` y `MOISTURE_RAW_WET`), y el Wi-Fi busca en todos los canales para conectarse a cualquier router de 2,4 GHz. El firmware se compila con PlatformIO y se simula con `diagram.json` y `wokwi.toml` del repositorio.

Video de la navegación del Sprint 2 (Web App y Mobile App): <https://upcedupe-my.sharepoint.com/:v:/g/personal/u202317362_upc_edu_pe/IQCjmT_XW8_3TJ8n2KqQJEs2AUHbcxg72bLeOYeLJPoGnIM?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=9le3YR>

#### 6.2.2.7. Services Documentation Evidence for Sprint Review

Desde el Sprint 2 la documentación OpenAPI se publica junto con el API desplegado:

- **Swagger UI:** https://osoterra-backend-production.up.railway.app/swagger-ui.html, con una definición por bounded context en *Select a definition*.
- **Especificación OpenAPI 3.1:** https://osoterra-backend-production.up.railway.app/v3/api-docs/all (52 operaciones) y `/v3/api-docs/{grupo}` para `iam`, `subscription-billing`, `farm-management`, `soil-monitoring`, `salinity-alerting` y `analytics-reporting`.

Las reglas de la sección 6.2.1.7 se mantienen: JSON, ruta base `/api/v1` y JWT en la cabecera `Authorization`. La tabla resume los endpoints que se agregaron o cambiaron en el Sprint 2; los demás siguen igual.

| Endpoint | Acción | Verbo | Sintaxis de llamada | Parámetros | Respuesta |
|---|---|---|---|---|---|
| `/api/v1/farms/{id}` | Editar finca | PUT | `PUT /api/v1/farms/3` | Ruta: `id`; cuerpo: `name`, `department`, `province`, `district` | `200 OK` con la finca actualizada; `403` si no es del usuario. |
| `/api/v1/plots/{id}` | Editar parcela | PUT | `PUT /api/v1/plots/7` | Ruta: `id`; cuerpo: `name`, `areaHectares`, `latitude`, `longitude` | `200 OK` con la parcela actualizada; `403` si no es del usuario. |
| `/api/v1/farms` | Listar fincas de un productor vinculado | GET | `GET /api/v1/farms?ownerId=1` | Consulta: `ownerId`; token de un asesor con vínculo aceptado | `200 OK` con la lista de fincas; `403` sin vínculo. |
| `/api/v1/devices` | Consultar el sensor de una parcela | GET | `GET /api/v1/devices?plotId=7` | Consulta: `plotId` | `200 OK` con la lista de dispositivos instalados en la parcela. |
| `/api/v1/users/me/linked-accounts` | Listar cuentas vinculadas | GET | `GET /api/v1/users/me/linked-accounts` | Token del productor o del asesor | `200 OK` con las cuentas de la otra parte de cada vínculo aceptado. |
| `/api/v1/salinity-alerts/{id}/corrective-actions` | Listar acciones de una alerta | GET | `GET /api/v1/salinity-alerts/21/corrective-actions` | Ruta: `id` | `200 OK` con `id`, `salinityAlertId`, `actionType`, `executedAt` y `notes` de cada acción. |
| `/api/v1/soil-readings/batches` | Ingerir lote de lecturas | POST | `POST /api/v1/soil-readings/batches` | Cabecera `X-Edge-Api-Key`; cuerpo: `deviceId` y `readings` | `201 Created` con `status` (`SYNCHRONIZED`), `acceptedCount` y `discardedCount`; `401` sin la clave del Edge. |

<div align="center">
<img src="../assets/sprint-2/swagger-railway-iam.png" alt="Swagger UI en Railway: Identity and Access Management" width="800">
<p><em>Figura 6.42. Swagger UI en Railway: Identity and Access Management, con <code>/users/me/linked-accounts</code>.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-2/swagger-railway-farm-management-1.png" alt="Swagger UI en Railway: Farm Management, endpoints de cultivos, dispositivos, fincas y parcelas" width="800">
<p><em>Figura 6.43. Swagger UI en Railway: Farm Management, con la edición de fincas y parcelas y la consulta de dispositivos por parcela (1 de 2).</em></p>
</div>

<div align="center">
<img src="../assets/sprint-2/swagger-railway-farm-management-2.png" alt="Swagger UI en Railway: Farm Management, esquemas" width="800">
<p><em>Figura 6.43. Swagger UI en Railway: Farm Management, esquemas de los recursos (2 de 2).</em></p>
</div>

<div align="center">
<img src="../assets/sprint-2/swagger-railway-soil-monitoring.png" alt="Swagger UI en Railway: Soil Monitoring" width="800">
<p><em>Figura 6.44. Swagger UI en Railway: Soil Monitoring, con la ingesta de lotes del Edge Service.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-2/swagger-railway-salinity-alerting.png" alt="Swagger UI en Railway: Salinity Alerting" width="800">
<p><em>Figura 6.45. Swagger UI en Railway: Salinity Alerting, con la consulta de acciones correctivas.</em></p>
</div>

El Edge Service expone su propia API REST en el gateway de la parcela, documentada en el README de su repositorio (https://github.com/OsoTerra-IoT/OsoTerra---Edge-Service):

| Endpoint | Acción | Verbo | Sintaxis de llamada | Parámetros | Respuesta |
|---|---|---|---|---|---|
| `/api/v1/soil-readings` | Recibir una lectura del dispositivo | POST | `POST /api/v1/soil-readings` | Cabecera `X-API-Key`; cuerpo: `deviceId`, `conductivityDsM`, `moisturePercent`, `temperatureCelsius` (opcional), `capturedAt` (opcional) | `201 Created` con la lectura compensada y su estado; `200` si se repite; `401` con clave inválida; `422` si está fuera de rango. |
| `/api/v1/soil-readings` | Consultar el buffer | GET | `GET /api/v1/soil-readings?status=PENDING&limit=50` | Consulta: `status`, `limit` | `200 OK` con las últimas lecturas guardadas. |
| `/api/v1/soil-readings/synchronizations` | Forzar una sincronización | POST | `POST /api/v1/soil-readings/synchronizations` | — | `200 OK` con lecturas enviadas, rechazadas, pendientes y descartadas. |
| `/api/v1/health` | Estado del gateway | GET | `GET /api/v1/health` | — | `200 OK` con `status`, `platformReachable` y lecturas por estado. |

Los endpoints nuevos provienen de los commits `10a4280` (edición de fincas y parcelas), `e6ce405` (fincas del productor vinculado), `31be0d9` (dispositivo de la parcela), `da50638` (cuentas vinculadas), `1ff8a80` (acciones de una alerta) y `1aa2349` (clave del Edge).

#### 6.2.2.8. Software Deployment Evidence for Sprint Review

En el Sprint 2 se desplegó el RESTful API, el primer producto que corre en un proveedor cloud. Se creó una cuenta en Railway vinculada a la organización OsoTerra-IoT de GitHub.

1. **Proyecto en Railway.** Se creó el proyecto con el servicio del repositorio `OsoTerra---Backend` y una base PostgreSQL gestionada en el entorno `production`.
2. **Ajustes para la plataforma.** La rama `fix/railway-deploy` adaptó el API a Railway: arranque de Flyway con Spring Boot 4 (`68d003c`), puerto y variables de PostgreSQL de Railway (`e89ffe4`), compilación con Java 17 (`6076ecb`), lectura de `DATABASE_URL` (`b494100`), CORS para las aplicaciones (`cf1dd24`) y secretos JWT de cualquier longitud (`14216d2`).
3. **Integración del contrato de las aplicaciones.** La rama `feature/sprint-2-integration` unió esos ajustes con los endpoints que usan la Web App y la Mobile App. Railway la desplegó al recibir el push en la rama configurada.
4. **Verificación.** Swagger UI responde `200`, el catálogo público devuelve 14 cultivos, `GET /users/me` sin token devuelve `401` en JSON y el origen de la Web App en Vercel pasa el control de CORS.

| Despliegue | Commit | Fecha | Estado |
|---|---|---|---|
| exquisite-serenity / production | `5a30a2c` | 05/10/2026 | Fallido: primer intento desde `develop`, antes de los ajustes para Railway |
| exquisite-serenity / production | `6076ecb` | 05/10/2026 | Reemplazado: compilación con Java 17 |
| exquisite-serenity / production | `cf1dd24` | 05/10/2026 | Reemplazado: CORS para las aplicaciones |
| exquisite-serenity / production | `14216d2` | 05/10/2026 | Reemplazado: secreto JWT de Railway |
| exquisite-serenity / production | `1c76580` | 16/10/2026 | Activo: contrato del Sprint 2 (52 operaciones) |

*Despliegues registrados por Railway en la pestaña Deployments del repositorio del Backend, consultados con la API de GitHub el 18/10/2026.*

<div align="center">
<img src="../assets/sprint-2/railway-api-crops.png" alt="Respuesta del endpoint público de cultivos en Railway" width="800">
<p><em>Figura 6.46. Respuesta de <code>GET /api/v1/crops</code> en el API desplegado en Railway.</em></p>
</div>

La Web App se publica en GitHub Pages desde `develop` (Figura 6.47) y en Vercel; cada push a una rama genera además un despliegue de vista previa en Vercel. La versión del Sprint 2, que consume el API de Railway, se publica en ambas URL al integrar su rama en `develop`. El Landing Page sigue en GitHub Pages con los enlaces a la Web App en Vercel (`7d0e774`).

<div align="center">
<img src="../assets/sprint-2/webapp-github-pages.png" alt="Web App publicada en GitHub Pages" width="800">
<p><em>Figura 6.47. Web App publicada en GitHub Pages.</em></p>
</div>

El Edge Service y la Embedded Application no se despliegan en la nube: el Edge Service corre en el gateway de la parcela (una Raspberry Pi o una PC) y la Embedded Application se carga en el ESP32. Sus repositorios se publicaron en la organización con `develop` como rama principal:

- **Edge Service:** https://github.com/OsoTerra-IoT/OsoTerra---Edge-Service. Se instala con `pip install -r requirements.txt` y se ejecuta con `python app.py`; la URL del API (`PLATFORM_BASE_URL`), la clave del Edge (`EDGE_API_KEY`) y los dispositivos del gateway (`EDGE_DEVICES`) se configuran con variables de entorno.
- **Embedded Application:** https://github.com/OsoTerra-IoT/OsoTerra---Embedded-Application. Se compila con `pio run` para la placa `esp32dev` (15 % de RAM y 86,9 % de flash, con la contingencia incluida) y se carga en el ESP32 o en el simulador Wokwi.

La Mobile App se distribuye con Firebase App Distribution, en el proyecto de Firebase `OsoTerra`, donde se registró la app Android `com.osoterra.mobile`. El workflow `Build APK` de la rama `ci/build-apk` del repositorio de la Mobile App compila en GitHub Actions el APK de release, reducido con R8 y firmado con la clave de depuración, y lo publica en la pre-release `v0.2.0-sprint2`. Ese APK (versión 0.1.0, 2,8 MB) se subió a App Distribution y se distribuyó al grupo de verificadores «Validacion Sprint 2» (Figura 6.48).

- **Vínculo de invitación para verificadores:** https://appdistribution.firebase.dev/i/1a614a42e8cc635c
- **APK en GitHub:** https://github.com/OsoTerra-IoT/OsoTerra---Mobile-Application/releases/tag/v0.2.0-sprint2

<div align="center">
<img src="../assets/sprint-2/firebase-app-distribution-osoterra.png" alt="Versión 0.1.0 de la Mobile App en Firebase App Distribution" width="800">
<p><em>Figura 6.48. Versión 0.1.0 de la Mobile App distribuida con Firebase App Distribution.</em></p>
</div>

#### 6.2.2.9. Team Collaboration Insights during Sprint

Las capturas muestran la actividad de los repositorios de producto durante el Sprint 2.

<div align="center">
<img src="../assets/sprint-2/commits-backend.png" alt="Commits del RESTful API en la rama del Sprint 2" width="800">
<p><em>Figura 6.49. Commits del RESTful API en <code>feature/sprint-2-integration</code>.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-2/network-backend.png" alt="Network graph del RESTful API" width="800">
<p><em>Figura 6.50. Network graph del RESTful API: ramas de despliegue e integración del Sprint 2.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-2/commits-webapp.png" alt="Commits de la Web App en la rama del Sprint 2" width="800">
<p><em>Figura 6.51. Commits de la Web App en las ramas del Sprint 2.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-2/network-webapp.png" alt="Network graph de la Web App" width="800">
<p><em>Figura 6.52. Network graph de la Web App.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-2/commits-mobile.png" alt="Commits de la Mobile App en la rama del Sprint 2" width="800">
<p><em>Figura 6.53. Commits de la Mobile App en <code>feature/railway-api</code>.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-2/contributors-backend.png" alt="Contributors del RESTful API" width="800">
<p><em>Figura 6.54. Contribuciones al RESTful API por integrante (GitHub Insights).</em></p>
</div>

| Integrante | Landing Page | Web App | RESTful API | Mobile App | Edge Service | Embedded App |
|---|---|---|---|---|---|---|
| Barturen Panez, Iker Gabriel (krxxg04) | | | | | | |
| Encalada Salazar, Alexis (Alexiz248) | | 5 | 4 | 5 | | 4 |
| Goñe Araccata, Esther Abigail (abigoe02) | 6 | | | | | |
| Ortiz Alarcon, Victor Nicolas (Nico1234556) | | | 15 | | | |
| Salazar Caballero, Alvaro Fabrizzio (DymianUPC) | | | | | | |
| Santiago Peña, Andreow Jomark (andrew65411) | 5 | 55 | 9 | 37 | 1 | 5 |
| Tumi Oliden, Manuel Ignacio (ManuelTumi2224) | | | | | | |

*Número de commits sin contar merges, por repositorio, del 29 de septiembre al 22 de octubre de 2026.*

**Interpretación del equipo.** Al 18 de octubre el Sprint 2 se apoya en dos integrantes: Iker reorganizó el shared kernel del RESTful API en todos los bounded contexts y Andreow integró las aplicaciones con el API, lo desplegó en Railway y, al 22 de octubre, creó la primera versión del Edge Service y de la Embedded Application y automatizó las pruebas de aceptación con Cucumber. El acuerdo de la retrospectiva del Sprint 1, que cada colaborador de la matriz tome tareas propias en cada repositorio, todavía no se refleja en los commits, y las ramas del sprint aún no pasan por pull request a `develop`. Para cerrar el sprint, el equipo reparte las tareas pendientes del aspecto de cada colaborador (sección 6.2.2.2), revisa por pull request las ramas `feature/sprint-2-integration`, `feature/railway-api` y `fix/action-date-timezone` antes de integrarlas en `develop`, y actualiza esta tabla con los commits de todos los integrantes.

### 6.2.3. Sprint 3

#### 6.2.3.1. Sprint Planning 3

El Sprint 3 es el último del proyecto y cierra con el TB2 en la semana 15. El equipo completa las User Stories del Product Backlog que quedaron fuera del Sprint 2 (suscripción, calibración con resultado de laboratorio, reportes y comparación de parcelas) y suma dos que salieron de las entrevistas de validación: la acción recomendada ante una alerta y compartir la alerta por WhatsApp. También aplica las recomendaciones de la sección 6.3.3 y publica la versión final de todos los productos.

El Sprint Planning tomó como base el Product Backlog de la sección 3.3, las conclusiones de la revisión y la retrospectiva del Sprint 2 y los hallazgos de las entrevistas de validación (sección 6.3.3).

| Sprint # | Sprint 3 |
|---|---|
| **Sprint Planning Background** | |
| Date | 2026-11-16 |
| Time | 08:00 PM |
| Location | Reunión virtual en Google Meet |
| Prepared By | Santiago Peña, Andreow Jomark |
| Attendees (to planning meeting) | Barturen Panez, Iker Gabriel / Encalada Salazar, Alexis / Goñe Araccata, Esther Abigail / Ortiz Alarcon, Victor Nicolas / Salazar Caballero, Alvaro Fabrizzio / Santiago Peña, Andreow Jomark / Tumi Oliden, Manuel Ignacio |
| Sprint 2 Review Summary | El RESTful API quedó desplegado en Railway con PostgreSQL, y la Web App y la Mobile App trabajan con datos reales: registro de fincas y parcelas, vinculación del sensor, alertas por umbral y acciones correctivas. Se publicaron la primera versión del Edge Service y de la Embedded Application, la Mobile App se distribuyó con Firebase App Distribution y se hicieron seis entrevistas de validación con productores y asesores (sección 6.3). |
| Sprint 2 Retrospective Summary | Los commits del sprint se concentraron en pocos integrantes y varias ramas se integraron en `develop` sin pull request. En la recta final del sprint más integrantes registraron trabajo propio (pruebas y documentación del contexto IAM, distribución del APK, relé de la minibomba y entrevistas de validación). Se acordó que cada integrante tome al menos una tarea del Sprint 3 en un repositorio, que todo cambio entre por pull request revisado por otro integrante y que las recomendaciones de las entrevistas entren al backlog del sprint. |
| **Sprint Goal & User Stories** | |
| Sprint 3 Goal | *Our focus is on* que productores y asesores técnicos completen el ciclo de OsoSense: contratar y administrar su plan, calibrar el sensor con un análisis de laboratorio, entender qué hacer ante una alerta y compartirla, y entregar reportes y comparaciones de parcelas. *We believe it delivers* a los productores una guía clara para actuar ante la salinidad sin dominar los términos técnicos, a los asesores las herramientas para respaldar sus recomendaciones con datos y al negocio el modelo de suscripción en funcionamiento. *This will be confirmed when* un productor contrata un plan, recibe una alerta con la acción recomendada y la comparte por WhatsApp, y un asesor calibra el sensor con un resultado de laboratorio y exporta en PDF el reporte de la parcela, todo en las versiones finales desplegadas de la Web App y la Mobile App. |
| Sprint 3 Velocity | 60 Story Points |
| Sum of Story Points | 95 Story Points (59 del compromiso inicial y 36 de las historias incorporadas al cierre del sprint) |

#### 6.2.3.2. Aspect Leaders and Collaborators

En el Sprint 3 se mantienen los aspectos del Sprint 2. Los líderes siguen a cargo de su aspecto y cada integrante figura al menos como colaborador de uno, con una tarea propia en el Sprint Backlog (sección 6.2.3.3).

| Team Member (Last Name, First Name) | GitHub Username | Web Services · Bounded Contexts | Web App | Mobile App | Despliegue cloud | Edge Service · Embedded App | Landing Page |
|---|---|---|---|---|---|---|---|
| Barturen Panez, Iker Gabriel | krxxg04 | L | | | C | | |
| Encalada Salazar, Alexis | Alexiz248 | | C | C | | C | |
| Goñe Araccata, Esther Abigail | abigoe02 | | | | | | L |
| Ortiz Alarcon, Victor Nicolas | Nico1234556 | C | C | | | | |
| Salazar Caballero, Alvaro Fabrizzio | DymianUPC | | C | | | | C |
| Santiago Peña, Andreow Jomark | andrew65411 | C | L | C | L | L | |
| Tumi Oliden, Manuel Ignacio | ManuelTumi2224 | | | L | | | |

L: líder del aspecto. C: colaborador.

#### 6.2.3.3. Sprint Backlog 3

El objetivo del Sprint 3 es completar el ciclo de uso de OsoSense con las User Stories pendientes del Product Backlog (sección 3.3) y las mejoras de la validación. Se tomaron, en el orden del Product Backlog, las User Stories de suscripción (US15, US17, US16 y US18), estado del dispositivo (US25), reportes (US40 y US41), calibración (US26 y US30) y comparación de parcelas (US45), y se adelantaron US33 y US34 porque las entrevistas de validación mostraron que el productor necesita saber qué hacer ante una alerta y coordinarla con su familia o su asesor (sección 6.3.3). Al cierre del sprint el equipo incorporó también las seis User Stories que quedaban en el Product Backlog: invitar a un familiar (US14), tendencia de salinidad (US29), notificación móvil (US32), datos meteorológicos (US42), filtros del tablero del asesor (US44) y mensajes del API en el idioma pedido (TS05), con las tareas T77 a T83. TS07 a TS10 ya se entregaron en el Sprint 2 con las tareas T50 y T51. Con ello el Product Backlog queda vacío.

El tablero del sprint está en el mismo tablero público de Trello de los sprints anteriores: https://trello.com/b/adykOjs5/ososense-backlog

<div align="center">
<img src="../assets/sprint-3/trello-sprint-3.png" alt="Tablero de Trello con las 55 User Stories y Technical Stories en Done y las listas Product Backlog, Sprint Backlog e In Progress vacías" width="800">
<p><em>Figura 6.55. Tablero de Trello al cierre del Sprint 3: las 55 historias del Product Backlog en Done y las listas Product Backlog, Sprint Backlog e In Progress vacías.</em></p>
</div>

<table>
  <tr><th>Sprint #</th><th colspan="7">Sprint 3</th></tr>
  <tr><th colspan="2">User Story</th><th colspan="6">Work-Item / Task</th></tr>
  <tr><th>Story Id</th><th>Story Title</th><th>Task Id</th><th>Task Title</th><th>Task Description</th><th>Estimation (Hours)</th><th>Assigned To</th><th>Status (To-do / In-Process / To-Review / Done)</th></tr>
  <tr><td>US15</td><td>Activar plan de suscripción</td><td>T53</td><td>Planes en la Web App</td><td>Mostrar los planes con su precio y número de parcelas, y contratar o cambiar el plan con confirmación.</td><td>5</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US15</td><td>Activar plan de suscripción</td><td>T54</td><td>Planes en la Mobile App</td><td>Contratar y cambiar el plan desde los repositorios remotos de la Mobile App.</td><td>4</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US17</td><td>Controlar límite de parcelas</td><td>T55</td><td>Límite del plan en el API</td><td>Rechazar con <code>409 Conflict</code> una parcela nueva que supera el plan y contar las parcelas usadas.</td><td>3</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US17</td><td>Controlar límite de parcelas</td><td>T56</td><td>Aviso del límite</td><td>Mostrar en la Web App y la Mobile App el límite del plan cuando el API rechaza la parcela.</td><td>2</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US16</td><td>Consultar estado de suscripción</td><td>T57</td><td>Panel de suscripción</td><td>Mostrar el plan vigente, su estado y las parcelas usadas frente al límite.</td><td>2</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US18</td><td>Cancelar suscripción</td><td>T58</td><td>Cancelar el plan</td><td>Cancelar la suscripción o la solicitud pendiente con confirmación en ambas aplicaciones.</td><td>2</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US25</td><td>Monitorear estado del dispositivo</td><td>T59</td><td>Última conexión del sensor</td><td>Registrar la hora de la última lectura recibida del Edge Service y marcar como inactivo el sensor que deja de reportar.</td><td>4</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US40</td><td>Generar reporte de parcela</td><td>T60</td><td>Reportes desde el API</td><td>Guardar en Analytics &amp; Reporting (<code>POST /plot-reports</code>) el reporte de cada parcela al exportar el PDF de la Web App, con el periodo de sus lecturas, y listar los reportes guardados.</td><td>5</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US41</td><td>Exportar reporte en PDF</td><td>T61</td><td>PDF del reporte</td><td>Descargar desde la Web App el PDF que genera el RESTful API para cada reporte guardado (<code>GET /plot-reports/{id}/export</code>).</td><td>3</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US26</td><td>Calibrar dispositivo</td><td>T62</td><td>Factor de calibración en el sensor</td><td>Guardar en el dispositivo el factor de calibración calculado para que se aplique a las lecturas siguientes.</td><td>3</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US26</td><td>Calibrar dispositivo</td><td>T63</td><td>Lectura más cercana al muestreo</td><td>Sugerir en la Mobile App la lectura del sensor más cercana a la fecha del muestreo de laboratorio.</td><td>2</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US30</td><td>Registrar resultado de laboratorio</td><td>T64</td><td>Datos del laboratorio</td><td>Registrar el nombre del laboratorio y el valor de ECe del análisis junto a la calibración.</td><td>2</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US45</td><td>Comparar parcelas</td><td>T65</td><td>Comparación desde el detalle</td><td>Abrir «Comparar parcelas» y «Calibración» desde el detalle de la parcela, con la parcela y su sensor ya elegidos (hallazgo 13 de la sección 6.3.3).</td><td>3</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US45</td><td>Comparar parcelas</td><td>T66</td><td>Comparación con el API</td><td>Comparar la evolución de varias parcelas con el endpoint de comparación de Analytics &amp; Reporting.</td><td>4</td><td>Barturen Panez, Iker Gabriel</td><td>Done</td></tr>
  <tr><td>US33</td><td>Consultar acción recomendada</td><td>T67</td><td>Acción recomendada en la Web App</td><td>Mostrar en cada alerta abierta la lectura en dS/m junto al umbral del cultivo y qué hacer según el nivel de salinidad.</td><td>3</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US33</td><td>Consultar acción recomendada</td><td>T68</td><td>Acción recomendada en la Mobile App</td><td>Mostrar la misma recomendación por nivel en las alertas de la Mobile App.</td><td>3</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US34</td><td>Compartir alerta por WhatsApp</td><td>T69</td><td>Compartir en la Web App</td><td>Enlace que abre WhatsApp con el resumen de la alerta y la acción recomendada, sin guardar números de teléfono.</td><td>2</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US34</td><td>Compartir alerta por WhatsApp</td><td>T70</td><td>Compartir en la Mobile App</td><td>Compartir la alerta con el menú nativo de Android, que incluye WhatsApp.</td><td>2</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>—</td><td>Tarea técnica</td><td>T71</td><td>Ubicación de la parcela</td><td>Agregar a la Mobile App el botón «Usar mi ubicación» del registro de la parcela, que la Web App ya ofrece (hallazgos 5 y 10 de la sección 6.3.3).</td><td>3</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>—</td><td>Tarea técnica</td><td>T72</td><td>Fuentes en el Landing Page</td><td>Citar la fuente de las cifras de salinización (ONERN, MIDAGRI y FAO), quitar el ahorro sin fuente, bajar la lectura de ejemplo a 1,8 dS/m y aclarar que el umbral se ajusta a cada cultivo (hallazgos 15 y 16).</td><td>2</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>—</td><td>Tarea técnica</td><td>T73</td><td>Relé de la minibomba</td><td>Llevar el relé de la minibomba de lavado al GPIO 18 del prototipo y agregar el modo de banco por USB.</td><td>3</td><td>Encalada Salazar, Alexis</td><td>Done</td></tr>
  <tr><td>—</td><td>Tarea técnica</td><td>T74</td><td>Compilación del APK</td><td>Workflow de GitHub Actions que compila el APK firmado y publica un pre-release.</td><td>3</td><td>Encalada Salazar, Alexis</td><td>Done</td></tr>
  <tr><td>—</td><td>Tarea técnica</td><td>T75</td><td>Documentación y pruebas de IAM</td><td>README del RESTful API y documentación y pruebas unitarias de los value objects del contexto IAM.</td><td>4</td><td>Ortiz Alarcon, Victor Nicolas</td><td>Done</td></tr>
  <tr><td>—</td><td>Tarea técnica</td><td>T76</td><td>Release final</td><td>Crear <code>release/0.4.0</code> en cada repositorio, subir la versión a 0.4.0, integrarla en <code>develop</code> y desplegar las versiones finales.</td><td>4</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US14</td><td>Invitar familiar a parcela</td><td>T77</td><td>Invitaciones familiares en el API</td><td>Invitar por correo, aceptar dentro de 7 días, revocar y dar al familiar acceso de solo lectura a las parcelas y alertas del productor.</td><td>6</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US14</td><td>Invitar familiar a parcela</td><td>T78</td><td>Mi familia en la Web App</td><td>Pantalla para invitar y revocar, aceptar invitaciones recibidas y ver en modo lectura las parcelas de la familia.</td><td>5</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US29</td><td>Visualizar tendencia de salinidad</td><td>T79</td><td>Tendencia con 30 lecturas</td><td>Clasificar la tendencia como ascendente, estable o descendente con al menos 30 lecturas y avisar cuando los datos no alcanzan.</td><td>3</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US32</td><td>Recibir notificación móvil</td><td>T80</td><td>Avisos en el teléfono</td><td>Notificación del sistema por cada alerta nueva para el productor y su asesor, con reintento cuando el teléfono recupera la conexión.</td><td>6</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US42</td><td>Correlacionar datos meteorológicos</td><td>T81</td><td>Precipitación en la serie histórica</td><td>Superponer la lluvia diaria de Open-Meteo sobre la conductividad de la parcela y avisar si el servicio no responde.</td><td>5</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>US44</td><td>Filtrar parcelas supervisadas</td><td>T82</td><td>Orden y filtros del asesor</td><td>Ordenar por nivel de salinidad y filtrar por nivel, cultivo o cliente, con aviso y opción de limpiar filtros cuando no hay resultados.</td><td>3</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
  <tr><td>TS05</td><td>Internacionalizar mensajes del API</td><td>T83</td><td>Mensajes del API en español e inglés</td><td>Devolver los mensajes de error en español con la cabecera <code>Accept-Language: es-419</code> y en inglés para idiomas no soportados.</td><td>4</td><td>Santiago Peña, Andreow Jomark</td><td>Done</td></tr>
</table>

La suma de Story Points del sprint es 95: US15 (8), US17 (3), US16 (3), US18 (3), US25 (5), US40 (8), US41 (5), US26 (8), US30 (3), US45 (5), US33 (5) y US34 (3), que forman el compromiso inicial de 59, más las seis historias del cierre: US14 (5), US29 (8), US32 (5), US42 (8), US44 (5) y TS05 (5). Las tareas técnicas T71 a T76 no suman Story Points: aplican las recomendaciones de la validación y preparan la versión final de los productos.

#### 6.2.3.4. Development Evidence for Sprint Review

En el Sprint 3 la Web App y la Mobile App completaron la suscripción con planes y límite de parcelas, la calibración con el resultado de laboratorio, la acción recomendada ante cada alerta y el botón para compartirla; la Web App agregó los accesos del asesor desde el detalle de la parcela y los reportes guardados en la plataforma; el RESTful API pasó a controlar el acceso por dueño en todos los endpoints, guardó el factor de calibración en el dispositivo, aplicó el límite de parcelas del plan y documentó el contexto IAM; la Embedded Application llevó el relé de la minibomba al GPIO 18 y agregó el modo de banco por USB; y el Landing Page citó la fuente de sus cifras. Todos los repositorios cerraron el sprint con la rama `release/0.4.0` integrada en `develop`.

La tabla reúne los commits de implementación de cada repositorio entre el 23 de octubre y el 29 de noviembre de 2026, posteriores al corte de la sección 6.2.2.4, sin contar los commits de *merge* ni los de pruebas, que están en la sección 6.2.3.5. La columna *Branch* indica la rama en la que se hizo cada commit antes de integrarse en `develop`.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| OsoTerra-IoT/OsoTerra---Backend | deploy/render | fc05b22 | fix(subscription): apply the free plan's plot limit without an active plan | — | 27/11/2026 |
| OsoTerra-IoT/OsoTerra---Backend | deploy/render | 17b95b8 | build(deploy): run the API on Lima time | — | 26/11/2026 |
| OsoTerra-IoT/OsoTerra---Backend | deploy/render | ba75af3 | build(deploy): build the container with JDK 21 | — | 26/11/2026 |
| OsoTerra-IoT/OsoTerra---Backend | deploy/render | 23d9f34 | build(deploy): add a Dockerfile and a Render Blueprint | — | 26/11/2026 |
| OsoTerra-IoT/OsoTerra---Backend | release/0.4.0 | 1821054 | chore(release): bump version to 0.4.0 | — | 23/11/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/iam-docs-and-tests | fa6e2a7 | docs(iam): document the lifecycle of AdvisoryLink | — | 13/11/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/iam-docs-and-tests | eed03e3 | docs(iam): document the credential and lifecycle methods of UserAccount | — | 13/11/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/iam-docs-and-tests | da0dcc2 | docs(iam): document the PasswordHash value object | — | 13/11/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/iam-docs-and-tests | 9ed188c | docs(iam): document the ProfessionalLicense value object | — | 13/11/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/iam-docs-and-tests | 6196f3b | docs(iam): document the PersonName value object | — | 13/11/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/iam-docs-and-tests | f659c50 | docs(iam): document the EmailAddress value object | — | 13/11/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/iam-docs-and-tests | 8bd7af3 | docs(readme): describe the test suites, deployment and git workflow | — | 13/11/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/iam-docs-and-tests | dded983 | chore(config): add EDGE_API_KEY and CORS_ALLOWED_ORIGINS to .env.example | — | 13/11/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/iam-docs-and-tests | 56abd99 | docs(readme): document the environment variables | — | 13/11/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/iam-docs-and-tests | 0724314 | docs(readme): explain how to run the API locally | — | 13/11/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/iam-docs-and-tests | e7b6898 | docs(readme): add the technology stack | — | 13/11/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/iam-docs-and-tests | acdc2a7 | docs(readme): list the bounded contexts and their packages | — | 13/11/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/iam-docs-and-tests | 6b6fff2 | docs(readme): describe the purpose of the OsoSense backend | — | 13/11/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/backend-pending-fixes | 657b344 | fix(salinity-alerting): keep an unresolved alert covering milder readings | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/backend-pending-fixes | d55f7cb | fix(subscription-billing): enforce the plan plot limit and count quota used | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/backend-pending-fixes | c848e77 | fix(soil-monitoring): store the calibration factor on the device | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/access-control | 0d8dc7d | fix(iam): answer password resets even when the email fails | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/access-control | bfc7e2d | feat(iam): invite farmers by email and list my advisory links | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/access-control | 933d7ae | fix(security): check farm ownership on every plot endpoint | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/access-control | 904cdc1 | fix(transactions): run every command service in a transaction | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/plot-comparison-api | 3cfd258 | feat(comparison): compare plot salinity through the analytics API | — | 29/11/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | develop | bd8d406 | fix(i18n): fetch each build's own translations | — | 27/11/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | develop | c6adba9 | fix(ui): reload a tab left open across a deploy, and speak of one plot in the singular | — | 27/11/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | develop | 7ff18f7 | fix(subscription): show the free plan's limit for accounts without a plan | — | 27/11/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | develop | c6b3684 | fix(ui): correct the issues found in the end-to-end review | — | 27/11/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | develop | 7559972 | chore(api): point the Web App at the Backend on Render | — | 26/11/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | release/0.4.0 | 30c1787 | chore(release): bump version to 0.4.0 | — | 23/11/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/reports-api | 0ffb0e2 | feat(reports): keep exported reports in the platform and download their PDF | — | 23/11/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/plot-shortcuts-and-location | 179501f | feat(advisor): open compare and calibration from the plot detail | — | 23/11/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/alert-guidance | 36f338a | feat(alerts): add recommended action and WhatsApp share to alerts | — | 23/11/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/subscription-and-performance | 8be974a | docs(readme): document subscriptions, Stripe scope and request counts | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/subscription-and-performance | 5490fba | feat(plots): show the plan limit when a new plot is refused with 409 | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/subscription-and-performance | 7c704a0 | feat(subscription): add the plans panel to the subscription screens | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/subscription-and-performance | c5cb6b9 | feat(subscription): add plans and subscription service with signals | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/subscription-and-performance | 1b0a3f3 | feat(fake-api): subscribe, cancel and enforce the plot limit with 409 | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/subscription-and-performance | 7ff87e1 | perf(monitoring): load plot data in parallel and skip farmer calibrations | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/contingency-demo | e8007bd | docs(readme): describe the contingency demo scenarios 7 and 8 | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/contingency-demo | 1e9bffc | feat(plots): show the pump contingency status in the plot detail | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/contingency-demo | beb5df0 | feat(alerts): tag automatic washes in the alert actions | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/contingency-demo | c501b5a | feat(demo): add scenarios 7 and 8 for the pump wash contingency | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/contingency-demo | 4716b2c | feat(contingency): detect automatic washes and the contingency state | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/contingency-demo | be754d5 | fix(alerts): load corrective actions of open alerts too | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/web-pending-fixes | aff8aeb | docs(validation): update with the real state of the web app | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/web-pending-fixes | a3a3ad6 | docs(readme): explain how to run, test, build and the fake API users | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/web-pending-fixes | 5b0121b | refactor(routes): drop unreachable advisor branch from the farmer shell | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/web-pending-fixes | 0d8f02c | fix(alerts): keep alert open and show error when acknowledge fails | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/web-pending-fixes | 0e213de | fix(monitoring): load each plot apart so one failure keeps the board | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/serene-band-design | 00a1313 | feat(i18n): show conductivity in dS/m with two decimals everywhere | — | 29/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/serene-band-design | d812715 | style(layout): fill grid rows and keep home readable at 200% text | — | 29/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/serene-band-design | a2f3dd0 | feat(home): say there are no alerts to resolve when none are open | — | 29/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/serene-band-design | 790e384 | perf(theme): provide outlined fields from lazy layouts | — | 29/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/serene-band-design | 2adb510 | style(plots): drop the repeated level pill from detail bands | — | 29/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/serene-band-design | a3324ef | style(pages): move page titles into the serene band | — | 29/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/serene-band-design | ee8ba53 | feat(home): show serene band, focus plot card and plot tiles | — | 29/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/serene-band-design | 7d755bb | style(theme): add Tierra Serena theme with bands and soft cards | — | 29/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/visual-dashboard-refresh | b9bf0f8 | feat(alerts): count alerts per level and drop page hints | — | 29/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/visual-dashboard-refresh | fbfbe58 | style(layout): widen pages to 1440 px and show key figures as tiles | — | 29/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/visual-dashboard-refresh | e6b342c | feat(dashboard): add ECe sparklines and an active alerts card | — | 29/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/interview-demo-scenarios | 7b6b128 | feat(demo): raise the worsening plot of scenario 5 to high | — | 29/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/interview-demo-scenarios | 0f28193 | fix(dashboard): invite a farmer without plots to register the first | — | 29/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/interview-demo-scenarios | 372df4e | feat(demo): add the scenario bar for usability interviews | — | 29/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/interview-demo-scenarios | 4a179ae | feat(demo): serve six interview scenarios from in-memory data | — | 29/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/interview-demo-scenarios | 4ddd958 | refactor(fake-api): extract the plan and crop catalog seed | — | 29/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/heuristic-fixes | 646d403 | fix(plot-form): focus the first field to fix when saving fails | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/heuristic-fixes | d545e44 | style(language-switcher): list Spanish first as the default language | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/heuristic-fixes | ff74be2 | fix(calibration): start the paired values empty instead of zero | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/heuristic-fixes | 834cff3 | fix(clients): hide the location separator when it is empty | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/heuristic-fixes | 669bfa4 | style(motion): reveal cards, show skeletons and guide empty states | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/heuristic-fixes | 1c21693 | feat(alerts): show alerts as cards with visible actions on mobile | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/heuristic-fixes | 157374d | feat(salinity): explain ECe and dS/m next to the salinity values | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/heuristic-fixes | 21f964d | fix(plot-form): require crop and location and offer the device location | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/heuristic-fixes | d84deab | fix(i18n): drop demo labels on api data and rewrite the terms | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/heuristic-fixes | b1c4615 | fix(alerts): name severities with the style guide salinity levels | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/heuristic-fixes | b01deb9 | fix(dashboard): count only high and critical plots in the headline | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/heuristic-fixes | 9caff7e | fix(i18n): open in Spanish and follow the lang link of the Landing | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/advisory-links | ad15e11 | feat(my-advisor): accept, decline and end advisory links as a farmer | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/advisory-links | edc6b89 | feat(clients): invite farmers by email and end their supervision | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/advisory-links | 200f991 | feat(advisory-links): keep the advisory links of the session in signals | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/advisory-links | 4614b2c | feat(fake-api): invite farmers by email and list my advisory links | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | develop | 6a80b29 | fix(subscription): apply the free plan's limit without an active plan in demo mode | — | 27/11/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | apk | 304264c | chore(apk): add the debug APK pointing at the Backend on Render | — | 26/11/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | develop | 958e73e | chore(api): point the Mobile App at the Backend on Render | — | 26/11/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | release/0.4.0 | 377ac1b | chore(release): subir la versión a 0.4.0 | — | 23/11/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/sprint-3-mobile | e6a7038 | feat(parcela): llenar las coordenadas con la ubicación del teléfono | — | 23/11/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/sprint-3-mobile | 87ea41a | feat(alertas): mostrar qué hacer y compartir la alerta | — | 23/11/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | ci/build-apk | e69696d | ci: build minified release APK signed with debug key for App Distribution | Updated workflow to build both debug and release APKs, and modified release notes. | 13/11/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | ci/build-apk | 84f15e2 | ci: use preinstalled Android SDK and JDK 21 in APK build | — | 13/11/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | ci/build-apk | 47f85c4 | ci: add workflow to build debug APK and publish pre-release | This workflow builds a debug APK for the OsoTerra Mobile app and publishes it as a pre-release on GitHub. | 13/11/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/subscription-and-calibration | d3d718d | docs(mobile): documentar suscripción, calibración y pasos de release | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/subscription-and-calibration | 92c9137 | chore(gitignore): ignorar keystores de firma | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/subscription-and-calibration | 2dfbe51 | fix(parcela): avisar cuando se supera el límite de parcelas del plan | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/subscription-and-calibration | 430a0a7 | feat(suscripcion): mostrar planes y confirmar contratación o cancelación | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/subscription-and-calibration | 8217d92 | feat(suscripcion): contratar, cambiar y cancelar plan en los repositorios | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/subscription-and-calibration | 187f7ea | feat(calibracion): sugerir la lectura del sensor más cercana al muestreo | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/contingency-demo | 16e0a9a | docs(mobile): documentar escenarios de contingencia en el README | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/contingency-demo | ce63189 | feat(parcela): mostrar estado de la contingencia en el detalle | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/contingency-demo | cd56aaf | feat(alertas): mostrar contingencia y etiqueta de lavado automático | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/contingency-demo | 9144108 | feat(demo): agregar escenarios de lavado automático y lavados agotados | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/contingency-demo | e176ab5 | feat(contingencia): agregar modelo de contingencia y acciones automáticas | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/mobile-pending-fixes | abd0377 | docs(mobile): actualizar README y contrato del API | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/mobile-pending-fixes | 1bbca74 | feat(calibracion): permitir escribir el nombre del laboratorio | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/mobile-pending-fixes | c70a186 | fix(roles): ocultar acciones de escritura al asesor | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/mobile-pending-fixes | 96b99d0 | fix(listas): mostrar error con reintento en lugar de lista vacía | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/diseno-banda-serena | 8da2f0a | style(pantallas): unificar login, asesor y formularios con el tema | — | 29/10/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/diseno-banda-serena | 3585990 | style(perfil): rediseñar perfil, avisos y detalle de parcela | — | 29/10/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/diseno-banda-serena | 819940f | feat(alertas): llevar alertas y navegación a la banda serena | — | 29/10/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/diseno-banda-serena | 6d9b34d | feat(inicio): rediseñar el inicio con banda serena y tarjeta urgente | — | 29/10/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/diseno-banda-serena | e62cf6c | style(tema): aplicar el tema Tierra Serena y las piezas de la banda | — | 29/10/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/interfaz-visual-compacta | 1ed4971 | refactor(ui): cambiar párrafos por íconos y números en las pantallas | — | 29/10/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/interfaz-visual-compacta | 2d740f8 | feat(ui): agregar mini gráfico de ECe y piezas compactas con íconos | — | 29/10/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/escenarios-demo-entrevistas | 1d84d67 | feat(demo): elegir escenarios 1 a 6 desde el login y el chip superior | — | 29/10/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/escenarios-demo-entrevistas | ec0f0d5 | feat(demo): agregar escenarios de prueba en memoria sin backend | — | 29/10/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/correcciones-heuristicas | bf57ead | style(ui): aplicar movimiento de la guía, shimmer y estados vacíos | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/correcciones-heuristicas | 080f7bf | feat(i18n): abrir en español y agregar los textos en inglés | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/correcciones-heuristicas | 435f88f | feat(salinidad): explicar ECe y dS/m con una ayuda breve | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/correcciones-heuristicas | b75c799 | feat(parcela): mostrar ejes, umbral y tabla en el gráfico de ECe | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/correcciones-heuristicas | e70ef4f | fix(tablero): contar solo parcelas en Alto o Muy alto en el titular | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/correcciones-heuristicas | 661b52e | feat(alertas): unificar severidades y niveles con la guía de estilo | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/android-7-calibration | 67ea049 | fix(dispositivos): evitar el cierre en Android 7 al abrir la calibración | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Embedded-Application | feature/board-wifi-edge | e81130c | feat(board): Wi-Fi build for the real prototype with salt simulation | — | 26/11/2026 |
| OsoTerra-IoT/OsoTerra---Embedded-Application | fix/wokwi-chip-memory | f76de27 | fix(wokwi): rebuild the custom chips so the simulator can load them | The chips built with zig asked for 257 memory pages (16 MB stack) and the Wokwi simulator refuses more than 64, so the simulation did not start. Rebuilt… | 12/11/2026 |
| OsoTerra-IoT/OsoTerra---Embedded-Application | feature/real-relay-bench | c13b320 | feat(contingency): drive the prototype's relay on GPIO 18 and add a USB bench build | The prototype's 5 V active-low relay stays on with 3.3 V on IN, so FlushPump floats the pin to release it. The relay moves to GPIO 18, where it is wired on… | 12/11/2026 |
| OsoTerra-IoT/OsoTerra---Embedded-Application | feature/salt-leaching-demo | ea5c3f4 | feat(pump): add the salt leaching pump on a relay and a USB bench mode | When the EC stays at the critical level the device drives a relay on GPIO 18 that runs a mini pump for a limited time and number of cycles, with or without… | 12/11/2026 |
| OsoTerra-IoT/OsoTerra---Embedded-Application | feature/wokwi-wash-model | 9850ed2 | feat(wokwi): make the sensor chips react to the wash pump | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Embedded-Application | feature/salinity-contingency | 7554360 | feat(contingency): wash the soil with a relay pump when salinity stays critical | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Embedded-Application | feature/wokwi-battery-wire | d18e76c | fix(wokwi): lay out the TP4056 pads like the real module | — | 29/10/2026 |
| OsoTerra-IoT/OsoTerra---Embedded-Application | feature/wokwi-battery-wire | 5df4b4f | fix(wokwi): match the battery negative wire color to the real assembly | — | 29/10/2026 |
| OsoTerra-IoT/OsoTerra---Embedded-Application | feature/wokwi-video-match | 689f54b | fix(wokwi): match the moisture signal wire color to the real assembly | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Edge-Service | chore/ignore-sqlite-wal | a189795 | chore(gitignore): ignore the SQLite shared-memory and WAL files | — | 15/11/2026 |
| OsoTerra-IoT/OsoTerra---Landing-Page | feature/landing-report-alignment | c9cf36c | fix(i18n): bump the language script version to refresh the cache | — | 29/11/2026 |
| OsoTerra-IoT/OsoTerra---Landing-Page | feature/landing-report-alignment | f71c2b2 | fix(faq): correct the offline, installation and battery answers | — | 29/11/2026 |
| OsoTerra-IoT/OsoTerra---Landing-Page | feature/landing-report-alignment | 834905e | fix(plans): use the reference prices and limits from the business model | — | 29/11/2026 |
| OsoTerra-IoT/OsoTerra---Landing-Page | feature/landing-report-alignment | 2342457 | fix(process): match the implementation steps to the report | — | 29/11/2026 |
| OsoTerra-IoT/OsoTerra---Landing-Page | feature/landing-report-alignment | 60cbed8 | fix(capabilities): describe the device, dashboard and advisor as documented | — | 29/11/2026 |
| OsoTerra-IoT/OsoTerra---Landing-Page | feature/landing-report-alignment | 33d3094 | fix(benefits): align alerts, savings and offline backup with the report | — | 29/11/2026 |
| OsoTerra-IoT/OsoTerra---Landing-Page | feature/landing-sources | caf2e05 | fix(problem): cite the sources of the salinity figures | — | 23/11/2026 |
| OsoTerra-IoT/OsoTerra---Landing-Page | feature/av2-videos | 8ac3f23 | feat(videos): embed the about-the-product and about-the-team videos | — | 15/11/2026 |
| OsoTerra-IoT/OsoTerra---Landing-Page | feature/web-app-language | 3f78500 | fix(footer): point help and solution links to their own content | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Landing-Page | feature/web-app-language | 408a2b4 | style(language-switcher): enlarge targets and darken the inactive option | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Landing-Page | feature/web-app-language | 3027fdf | feat(i18n): open in Spanish and pass the language to web app links | — | 24/10/2026 |

#### 6.2.3.5. Testing Suite Evidence for Sprint Review

En el Sprint 3 todas las suites se ejecutan sobre la rama `develop` con la versión 0.4.0. El RESTful API tiene 99 pruebas que pasan con `./mvnw test` (94 de JUnit y 5 escenarios de Cucumber), la Web App 127 en 22 archivos con `ng test`, la Mobile App 53 con `./gradlew testDebugUnitTest` y el Edge Service 39 con `pytest`. La Embedded Application se verifica compilando el firmware con `pio run` para la placa `esp32dev`.

**RESTful API · pruebas nuevas o ampliadas (JUnit 5, Spring MockMvc y PostgreSQL embebido)** — repositorio https://github.com/OsoTerra-IoT/OsoTerra---Backend, rama `develop`.

| Clase de prueba | Tipo | Comportamientos verificados |
|---|---|---|
| `AdvisorFlowIntegrationTest` | Integración | El asesor invita al productor por su correo, el productor acepta y solo entonces el asesor lee sus parcelas; un usuario sin vínculo recibe `403` (4 pruebas). |
| `PlotQuotaIntegrationTest` | Integración | Una parcela que supera el límite del plan se rechaza con `409` y la suscripción informa las parcelas usadas (US17, US16). |
| `CalibrationFactorIntegrationTest` | Integración | La calibración con el resultado de laboratorio guarda el factor en el dispositivo y se aplica a las lecturas siguientes (US26, US30). |
| `AlertRepeatIntegrationTest` | Integración | Una alerta abierta o reconocida cubre las lecturas más leves de la misma parcela y no se duplica. |
| `PasswordHashTest`, `PersonNameTest` | Unitaria | Value objects del contexto IAM: el hash de la contraseña nunca se imprime y el nombre de la persona se valida (8 pruebas). |
| `DeviceTest`, `SalinityAlertTest` | Unitaria | Factor de calibración y última conexión del dispositivo; severidad y cierre de la alerta (19 pruebas). |

**Web App · pruebas nuevas (Vitest vía Angular CLI)** — repositorio https://github.com/OsoTerra-IoT/OsoTerra---Web-Application, rama `develop`. Se ejecutan contra el fake API, que responde el mismo contrato del RESTful API.

| Archivo | Relación | Comportamientos verificados |
|---|---|---|
| `alert-guidance.spec.ts` | US33, US34 | La alerta muestra la lectura en dS/m junto al umbral y qué hacer según el nivel; el enlace abre WhatsApp en otra pestaña con el resumen de la alerta y sin número fijo. |
| `plot-shortcuts.spec.ts` | US45, US26 | El detalle de la parcela lleva a «Comparar parcelas» y a «Calibración» con la parcela y su sensor ya elegidos. |
| `comparison.spec.ts` | US45 (T66) | La comparación pide al endpoint `/plot-comparisons` de Analytics &amp; Reporting la serie de ECe de las parcelas elegidas y el API rechaza con `400` una comparación de una sola parcela. |
| `reports.spec.ts` | US40, US41 | El reporte de cada parcela queda guardado en Analytics &amp; Reporting, se lista en la pantalla y su PDF se descarga del API. |
| `subscription.spec.ts`, `subscription.service.spec.ts` | US15–US18 | Contratar, cambiar y cancelar el plan, y el aviso del límite cuando el API responde `409`. |
| `advisory-links.spec.ts`, `advisory-link.service.spec.ts` | US13 | El asesor invita por correo, cancela la invitación y el productor acepta o termina la supervisión. |
| `plot-form.spec.ts` | US20 | El formulario de parcela pide cultivo y ubicación, y ofrece «Usar mi ubicación». |
| `alerts-center.spec.ts`, `dashboard.spec.ts`, `plot-detail.spec.ts` | US31, US39 | Errores del API visibles sin perder el tablero y estado de la contingencia de lavado. |

**Mobile App · pruebas nuevas (JUnit en la JVM)** — repositorio https://github.com/OsoTerra-IoT/OsoTerra---Mobile-Application, rama `develop`.

| Clase de prueba | Relación | Comportamientos verificados |
|---|---|---|
| `SubscriptionTest` | US15–US18 | Planes, confirmación de la contratación o cancelación y límite de parcelas (10 pruebas). |
| `AlertGuidanceTest` | US33 | Cada nivel de alerta tiene su propia acción recomendada. |
| `PlotLocationTest` | T71 | Las coordenadas de «Usar mi ubicación» se guardan con seis decimales y punto decimal en cualquier idioma del teléfono. |
| `RoleTest`, `ErrorStatesTest`, `HeuristicFixesTest` | Validación | El asesor no ve acciones de escritura, los errores de red se muestran con reintento y las correcciones de la evaluación heurística (11 pruebas). |
| `DemoScenariosTest`, `BandaSerenaTest` | Entrevistas | Escenarios de datos de prueba para las entrevistas y piezas del diseño de la pantalla de inicio (22 pruebas). |

La tabla reúne los commits de pruebas del sprint.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| OsoTerra-IoT/OsoTerra---Backend | feature/iam-docs-and-tests | c27a9cb | test(iam): check that PasswordHash never prints the hash | — | 13/11/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/iam-docs-and-tests | c6c2ad8 | test(iam): cover the PersonName value object | — | 13/11/2026 |
| OsoTerra-IoT/OsoTerra---Backend | feature/access-control | a8f4f30 | test(integration): cover advisory invites and plot access | — | 24/10/2026 |
| OsoTerra-IoT/OsoTerra---Web-Application | feature/interview-demo-scenarios | bec801e | test(demo): cover demo activation and the six scenarios | — | 29/10/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/subscription-and-calibration | edc5629 | test(suscripcion): cubrir planes, confirmación y límite de parcelas | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/contingency-demo | ca61a57 | test(demo): cubrir escenarios de contingencia de salinidad | — | 08/11/2026 |
| OsoTerra-IoT/OsoTerra---Mobile-Application | feature/escenarios-demo-entrevistas | 0d76448 | test(demo): cubrir el proveedor de escenarios de prueba | — | 29/10/2026 |

#### 6.2.3.6. Execution Evidence for Sprint Review

Al cierre del Sprint 3 el productor contrata y administra su plan, ve qué hacer ante cada alerta y la comparte por WhatsApp, y registra parcelas con la ubicación de su teléfono; el asesor abre la comparación y la calibración desde el detalle de la parcela y guarda en la plataforma los reportes que entrega a su cliente. Las capturas se tomaron en la Web App de `develop` (versión 0.4.0) con las cuentas de demostración del productor y del asesor.

<div align="center">
<img src="../assets/sprint-3/webapp-s3-alertas-que-hacer.png" alt="Alerta con la lectura, la acción recomendada y el enlace para compartir por WhatsApp" width="800">
<p><em>Figura 6.56. Alerta Muy alta con la lectura en dS/m junto al umbral, «Qué hacer» y «Compartir por WhatsApp» (US33, US34).</em></p>
</div>

<div align="center">
<img src="../assets/sprint-3/webapp-s3-suscripcion.png" alt="Suscripción con el plan actual, las parcelas usadas y los planes disponibles" width="800">
<p><em>Figura 6.57. Suscripción del productor: plan vigente, parcelas usadas frente al límite y cambio o cancelación del plan (US15–US18).</em></p>
</div>

<div align="center">
<img src="../assets/sprint-3/webapp-s3-usar-mi-ubicacion.png" alt="Registro de parcela con el botón Usar mi ubicación" width="800">
<p><em>Figura 6.58. Registro de parcela con «Usar mi ubicación» para llenar la latitud y la longitud (hallazgos 5 y 10 de la sección 6.3.3).</em></p>
</div>

<div align="center">
<img src="../assets/sprint-3/webapp-s3-detalle-accesos.png" alt="Detalle de parcela del asesor con los accesos a comparar y calibrar" width="800">
<p><em>Figura 6.59. Detalle de la parcela para el asesor con los accesos a «Comparar parcelas» y «Calibración» (hallazgo 13 de la sección 6.3.3).</em></p>
</div>

<div align="center">
<img src="../assets/sprint-3/webapp-s3-comparar.png" alt="Comparación de dos parcelas con la parcela de origen ya elegida" width="800">
<p><em>Figura 6.60. Comparación de parcelas abierta desde el detalle: El Mirador viene elegida y se suma Campo Este (US45).</em></p>
</div>

<div align="center">
<img src="../assets/sprint-3/webapp-s3-calibracion.png" alt="Calibración con el sensor de la parcela ya elegido" width="800">
<p><em>Figura 6.61. Calibración abierta desde el detalle con el sensor de la parcela ya elegido (US26, US30).</em></p>
</div>

<div align="center">
<img src="../assets/sprint-3/webapp-s3-reportes-guardados.png" alt="Vista previa del reporte con los reportes guardados en la plataforma" width="800">
<p><em>Figura 6.62. Reporte de la parcela con la lista de reportes guardados en la plataforma y su PDF (US40, US41).</em></p>
</div>

<div align="center">
<img src="../assets/sprint-3/landing-s3-fuentes.png" alt="Sección de impacto del Landing Page con las fuentes de las cifras" width="800">
<p><em>Figura 6.63. Landing Page con la fuente de cada cifra de salinización: ONERN, MIDAGRI y FAO (hallazgos 15 y 16 de la sección 6.3.3).</em></p>
</div>

En el Sprint 3 también se ajustó el contenido del Landing Page en los beneficios, las capacidades, el proceso de implementación, los planes y las preguntas frecuentes.

<div align="center">
<img src="../assets/sprint-3/landing-s3-beneficios.png" alt="Beneficios del Landing Page con avisos en la web y la app, ahorro frente al laboratorio y respaldo sin internet" width="800">
<p><em>Figura 6.64. Beneficios del Landing Page: alertas en la web y la app que se comparten por WhatsApp, ahorro frente a un análisis de laboratorio y respaldo del gateway sin internet.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-3/landing-s3-capacidades.png" alt="Capacidades del Landing Page con telemetría, dispositivo, tablero y asesoría" width="800">
<p><em>Figura 6.65. Capacidades del Landing Page: telemetría cada 15 minutos, dispositivo con sonda de 150 mm y sellado IP65, franja de salinidad con reportes en PDF y asesoría con calibración.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-3/landing-s3-proceso.png" alt="Proceso de implementación del Landing Page en cuatro pasos" width="800">
<p><em>Figura 6.66. Proceso de implementación del Landing Page: registro de la parcela, instalación con el código del dispositivo, umbral por cultivo y acción ante cada alerta.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-3/landing-s3-planes.png" alt="Planes Piloto, Productor y Asesor Pro del Landing Page con sus precios" width="800">
<p><em>Figura 6.67. Planes del Landing Page: Piloto (S/ 0, una parcela), Productor (S/ 15 por parcela al mes) y Asesor Pro (S/ 89 al mes, hasta 15 parcelas), con el kit OsoSense de S/ 390 aparte.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-3/landing-s3-faq.png" alt="Preguntas frecuentes del Landing Page con las respuestas abiertas" width="800">
<p><em>Figura 6.68. Preguntas frecuentes del Landing Page con las respuestas sobre la señal, la instalación, la batería y el uso de la plataforma.</em></p>
</div>

La Mobile App de la versión 0.4.0 incluye «Qué hacer», «Compartir alerta» con el menú de Android y «Usar mi ubicación» en el registro de la parcela.

En un teléfono Android, con una cuenta de productor, la Mobile App inicia sesión, muestra en el inicio el estado de la parcela y reúne en el perfil las fincas, los dispositivos, el catálogo de cultivos, las preferencias de notificación y la suscripción (Figura 6.69). Las preferencias fijan desde qué nivel de salinidad llegan los avisos y por qué canal, el catálogo muestra el umbral de ECe de cada cultivo y la lista de dispositivos indica el estado del sensor OS-014, su último reporte y el acceso a la calibración (Figura 6.70).

<div align="center">
<img src="../assets/sprint-3/mobile-s3-01-inicio-sesion.png" alt="Inicio de sesión de la Mobile App en un teléfono Android" width="260">
<img src="../assets/sprint-3/mobile-s3-02-inicio.png" alt="Inicio de la Mobile App con el estado de la parcela" width="260">
<img src="../assets/sprint-3/mobile-s3-03-perfil.png" alt="Perfil del productor en la Mobile App" width="260">
<p><em>Figura 6.69. Mobile App en un teléfono Android: inicio de sesión, inicio con el estado de la parcela y perfil del productor.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-3/mobile-s3-04-notificaciones.png" alt="Preferencias de notificación en la Mobile App" width="260">
<img src="../assets/sprint-3/mobile-s3-05-catalogo-cultivos.png" alt="Catálogo de cultivos con su umbral de ECe en la Mobile App" width="260">
<img src="../assets/sprint-3/mobile-s3-06-dispositivos.png" alt="Lista de dispositivos con el sensor OS-014 en la Mobile App" width="260">
<p><em>Figura 6.70. Mobile App en un teléfono Android: preferencias de notificación, catálogo de cultivos con su umbral de ECe y sensor OS-014 con su último reporte y el acceso a «Calibrar».</em></p>
</div>

Las Figuras 6.71 a 6.74 muestran el diseño de las pantallas de la Mobile App 0.4.0 que cubren las User Stories del Sprint 3. Se construyeron a partir del código de la aplicación (textos, colores de la guía de estilo de la sección 5.1 y planes del RESTful API), sin emulador, con datos de ejemplo de una parcela de palta con su sensor OS-014.

<div align="center">
<img src="../assets/sprint-3/mobile-s3-07-alerta-que-hacer.png" alt="Alerta con Qué hacer y Compartir alerta" width="220">
<img src="../assets/sprint-3/mobile-s3-08-compartir-whatsapp.png" alt="Menú de compartir de Android con WhatsApp" width="220">
<img src="../assets/sprint-3/mobile-s3-09-usar-mi-ubicacion.png" alt="Nueva parcela con Usar mi ubicación" width="220">
<p><em>Figura 6.71. Mobile App: alerta con «Qué hacer» y «Compartir alerta» (US33, US34), menú de compartir de Android con WhatsApp y registro de parcela con «Usar mi ubicación» (T71).</em></p>
</div>

<div align="center">
<img src="../assets/sprint-3/mobile-s3-10-suscripcion-limite.png" alt="Mi suscripción con el límite de parcelas alcanzado" width="220">
<img src="../assets/sprint-3/mobile-s3-11-confirmar-plan.png" alt="Confirmación para cambiar al plan Basic" width="220">
<img src="../assets/sprint-3/mobile-s3-12-cancelar-solicitud.png" alt="Plan pendiente de pago y cancelación de la solicitud" width="220">
<p><em>Figura 6.72. Mobile App: suscripción con el límite de parcelas alcanzado (US16, US17), confirmación del cambio de plan (US15) y cancelación de la solicitud pendiente (US18).</em></p>
</div>

<div align="center">
<img src="../assets/sprint-3/mobile-s3-13-detalle-tendencia.png" alt="Detalle de parcela con la tendencia de salinidad" width="220">
<img src="../assets/sprint-3/mobile-s3-14-estado-dispositivos.png" alt="Estado de los dispositivos" width="220">
<p><em>Figura 6.73. Mobile App: detalle de la parcela con la tendencia de la ECe frente al umbral del cultivo (US29) y estado de los dispositivos con su último reporte y su última calibración (US25).</em></p>
</div>

<div align="center">
<img src="../assets/sprint-3/mobile-s3-15-calibrar-laboratorio.png" alt="Calibración con el resultado de laboratorio" width="220">
<img src="../assets/sprint-3/mobile-s3-16-registrar-accion.png" alt="Registro de la acción ante una alerta" width="220">
<p><em>Figura 6.74. Mobile App: calibración del sensor con el resultado de laboratorio (US26, US30) y registro de la acción correctiva que resuelve la alerta.</em></p>
</div>

Video de la navegación del Sprint 3 (Web App y Mobile App 0.4.0): <https://upcedupe-my.sharepoint.com/:v:/g/personal/u202317362_upc_edu_pe/IQB_FRT6vWu9TrvB8KY5omtwATwSNQHWnlaTCD7RESxtEo4?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=Q7U2at>

**Historias incorporadas al cierre del Sprint 3**

- **US14 · Invitar familiar a parcela.** En la Web App, el productor abre «Mi familia», escribe el correo de un familiar y ve cada invitación con su estado y su vencimiento; puede revocarla. El familiar acepta la invitación desde su cuenta y ve «Parcelas de mi familia» en modo lectura, con las lecturas y las alertas, sin poder registrar acciones ni editar. Una invitación con más de siete días ya no se puede aceptar y la aplicación pide solicitar una nueva.
- **US29 · Visualizar tendencia de salinidad.** Con al menos 30 lecturas en el periodo, la vista del asesor muestra la línea de tendencia y la clasifica como ascendente, estable o descendente; con menos lecturas informa que los datos no alcanzan para una tendencia confiable.
- **US32 · Recibir notificación móvil.** La Mobile App revisa las alertas en segundo plano y muestra una notificación del sistema por cada alerta nueva, con el nivel, la parcela, la ECe y «Qué hacer»; al tocarla abre la pestaña Alertas. El asesor vinculado también la recibe. Si el teléfono no tiene conexión, la alerta queda en el centro de alertas y la revisión se repite cuando vuelve la conexión.
- **US42 · Correlacionar datos meteorológicos.** En la serie histórica de una parcela con coordenadas, la Web App superpone la precipitación diaria de Open-Meteo sobre la conductividad eléctrica. Si el servicio externo no responde, muestra las lecturas propias y un aviso de que la información meteorológica no está disponible.
- **US44 · Filtrar parcelas supervisadas.** El tablero del asesor ordena por nivel de salinidad, con las parcelas críticas primero, y filtra por nivel, cultivo o cliente; si un filtro no encuentra parcelas, lo indica y ofrece limpiar los filtros.
- **TS05 · Internacionalizar mensajes del API.** El RESTful API responde sus mensajes de error en español cuando la petición trae `Accept-Language: es-419` y en inglés cuando el idioma no está soportado.

#### 6.2.3.7. Services Documentation Evidence for Sprint Review

La documentación OpenAPI sigue publicada con el RESTful API, que desde el cierre del Sprint 3 corre en Render (Swagger UI en https://ososense-backend.onrender.com/swagger-ui.html y especificación en `/v3/api-docs/all`), con una definición por bounded context. Las reglas de la sección 6.2.1.7 se mantienen: JSON, ruta base `/api/v1` y JWT en la cabecera `Authorization`. La tabla resume los endpoints que se agregaron, cambiaron o empezaron a usar las aplicaciones en el Sprint 3.

| Endpoint | Acción | Verbo | Sintaxis de llamada | Parámetros | Respuesta |
|---|---|---|---|---|---|
| `/api/v1/advisory-links` | Invitar a un productor | POST | `POST /api/v1/advisory-links` | Cuerpo: `farmerEmail` o `farmerId` | `201 Created` con el vínculo pendiente, los nombres y los correos del asesor y del productor. |
| `/api/v1/advisory-links/mine` | Consultar mis vínculos | GET | `GET /api/v1/advisory-links/mine` | — | `200 OK` con los vínculos pendientes y aceptados del usuario, del más reciente al más antiguo. |
| `/api/v1/plots` | Registrar parcela | POST | `POST /api/v1/plots` | Cuerpo: `farmId`, `name`, `areaHectares`, `latitude`, `longitude` | `201 Created`; `409 Conflict` si el productor ya usó todas las parcelas de su plan. |
| `/api/v1/subscriptions/mine` | Consultar mis suscripciones | GET | `GET /api/v1/subscriptions/mine` | — | `200 OK`; `quotaConsumed` cuenta las parcelas activas del usuario. |
| `/api/v1/calibration-records` | Registrar calibración | POST | `POST /api/v1/calibration-records` | Cuerpo: `deviceId`, lectura del sensor, ECe y nombre del laboratorio | `201 Created`; el factor de calibración queda guardado en el dispositivo. |
| `/api/v1/plot-reports` | Guardar reporte de parcela | POST | `POST /api/v1/plot-reports` | Cuerpo: `plotId`, `periodStart`, `periodEnd` | `201 Created` con `id`, `plotId`, `generatedBy`, el periodo y `generatedAt`. |
| `/api/v1/plot-reports` | Listar reportes de una parcela | GET | `GET /api/v1/plot-reports?plotId=4` | Consulta: `plotId` | `200 OK` con los reportes de la parcela. |
| `/api/v1/plot-reports/{id}/export` | Descargar el PDF del reporte | GET | `GET /api/v1/plot-reports/12/export` | Ruta: `id` | `200 OK` con el documento `application/pdf`. |
| `/api/v1/family-invitations` | Invitar a un familiar (US14) | POST | `POST /api/v1/family-invitations` | Cuerpo `inviteeEmail` | `201` con la invitación (`PENDING`, vence en 7 días) |
| `/api/v1/family-invitations` | Listar invitaciones enviadas y recibidas (US14) | GET | `GET /api/v1/family-invitations` | — | `200` con la lista de invitaciones |
| `/api/v1/family-invitations/{id}/acceptance` | Aceptar una invitación (US14) | POST | `POST /api/v1/family-invitations/7/acceptance` | `id` en la ruta | `200` (`ACCEPTED`); `409` si no está pendiente; `410` si venció; `403` si no es el invitado |
| `/api/v1/family-invitations/{id}` | Revocar una invitación (US14) | DELETE | `DELETE /api/v1/family-invitations/7` | `id` en la ruta | `204` (`REVOKED`) y se retira el acceso |
| `/api/v1/shared-plots` | Parcelas compartidas con el familiar (US14) | GET | `GET /api/v1/shared-plots` | — | `200` con las parcelas en modo lectura |
| Todos los endpoints | Mensajes en el idioma pedido (TS05) | — | Cabecera `Accept-Language: es-419` | `Accept-Language` | Mensajes de error en español; en inglés si el idioma no está soportado |

Desde el Sprint 3 todos los endpoints de fincas, parcelas, dispositivos, lecturas, alertas, suscripciones y reportes responden `403 Forbidden` cuando el recurso no es del usuario ni de un productor que aceptó su vínculo de asesoría.

La definición *All modules* reúne los endpoints de los seis bounded contexts sobre el servidor de Render (Figura 6.75), y la definición *Analytics and Reporting* agrupa los que el Sprint 3 empezó a usar para la comparación de parcelas y los reportes guardados (Figura 6.76).

<div align="center">
<img src="../assets/sprint-3/swagger-render-all-modules.png" alt="Swagger UI del RESTful API en Render con la definición All modules" width="800">
<p><em>Figura 6.75. Swagger UI del RESTful API desplegado en Render (https://ososense-backend.onrender.com/swagger-ui.html), con la definición All modules.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-3/swagger-render-analytics-reporting.png" alt="Swagger UI del RESTful API en Render con la definición Analytics and Reporting" width="800">
<p><em>Figura 6.76. Swagger UI del RESTful API desplegado en Render, con la definición Analytics and Reporting: tablero, comparación de parcelas, reportes y tendencias de salinidad.</em></p>
</div>

#### 6.2.3.8. Software Deployment Evidence for Sprint Review

El Sprint 3 cierra con la versión 0.4.0 de todos los productos, siguiendo GitFlow:

1. **Rama de release.** Se creó `release/0.4.0` desde `develop` en los seis repositorios de producto (Figura 6.77).
2. **Versión.** El RESTful API (`pom.xml`, commit `1821054`), la Web App (`package.json`, commit `30c1787`) y la Mobile App (`versionName` 0.4.0 y `versionCode` 4, commit `377ac1b`) suben su versión a 0.4.0. El Edge Service, la Embedded Application y el Landing Page no llevan número de versión en su código.
3. **Verificación.** Antes de integrar se ejecutaron las suites de la sección 6.2.3.5 y se compiló el firmware (15 % de RAM y 86,9 % de flash).
4. **Integración.** `release/0.4.0` se integró en `develop` con *merge* sin *fast-forward*: RESTful API `7792910`, Web App `e9f7ab9` y Mobile App `58682a0`. En el Edge Service, la Embedded Application y el Landing Page la release coincide con `develop`.

<div align="center">
<img src="../assets/sprint-3/release-branches-backend.png" alt="Ramas del RESTful API con release/0.4.0 junto a develop" width="800">
<p><em>Figura 6.77. Ramas del RESTful API en GitHub: <code>release/0.4.0</code> integrada en <code>develop</code>.</em></p>
</div>

5. **Despliegue del RESTful API en Render.** El despliegue de Railway del Sprint 2 dejó de estar activo el 05/11/2026; su último despliegue (`dcec068`, 25/10/2026) era anterior a la release 0.4.0. Por eso el RESTful API se desplegó en Render con el pull request #5 del repositorio del Backend (`deploy/render`), integrado en `develop` el 27/11/2026 (`0b073e8`). La rama agrega un `Dockerfile` con JDK 21 y un Render Blueprint (`render.yaml`) que crea el servicio web y su base PostgreSQL, genera `JWT_SECRET` y `EDGE_API_KEY` y fija la hora de Lima (`23d9f34`, `ba75af3`, `17b95b8`). El despliegue incluye la release 0.4.0 (`7792910`) y la corrección del límite del plan gratuito (`fc05b22`). En Render, el proyecto tiene el servicio web `ososense-backend` (Docker) y la base `ososense-db` (PostgreSQL 18), ambos en la región Virginia (Figura 6.78); el servicio está en vivo con el commit `fc05b22` de la rama `deploy/render`, el último de sus cuatro despliegues (Figura 6.79).
6. **Aplicaciones conectadas a Render.** La Web App (`7559972`) y la Mobile App (`958e73e`) cambiaron la URL del API a https://ososense-backend.onrender.com/api/v1. El APK de la Mobile App que apunta a Render se publicó en la rama `apk` del repositorio (`304264c`).
7. **Cierre de ramas.** Con todo integrado en `develop`, el 29/11/2026 se eliminaron de los siete repositorios las ramas ya fusionadas (`feature/*`, `fix/*`, `chore/*`, `ci/*`, `deploy/*` y `release/0.4.0`). Quedan `main`, `develop`, la rama `apk` de la Mobile App y las `release/0.3.0` de la Web App y la Mobile App, que tienen commits propios del AV2.

| Producto | Plataforma | Commit | Fecha | Estado |
|---|---|---|---|---|
| RESTful API | Render (`ososense-backend`) | `fc05b22` | 27/11/2026 | Activo: versión 0.4.0 en https://ososense-backend.onrender.com |
| Web App | Vercel (Production) | `bd8d406` | 27/11/2026 | Activo: versión 0.4.0 conectada al API en Render |
| Web App | GitHub Pages | `bd8d406` | 27/11/2026 | Activo: versión 0.4.0 conectada al API en Render |
| Landing Page | GitHub Pages | `535a777` | 29/11/2026 | Activo: fuentes de las cifras y contenido alineado con el informe (beneficios, capacidades, proceso, planes y preguntas frecuentes) |
| Mobile App | GitHub (rama `apk`, archivo `ososense-app-movil.apk`) | `304264c` | 26/11/2026 | Activo: APK de la versión 0.4.0 conectado al API en Render |

*Despliegues de la Web App y del Landing Page registrados en la pestaña Deployments de cada repositorio, consultados con la API de GitHub el 29/11/2026. Despliegue del RESTful API según la consola de Render (Figuras 6.78 y 6.79); la fecha es la del commit desplegado. La documentación del API desplegado se muestra en las Figuras 6.75 y 6.76.*

<div align="center">
<img src="../assets/sprint-3/render-services.png" alt="Servicios de OsoSense en la consola de Render" width="800">
<p><em>Figura 6.78. Servicios de OsoSense en Render: <code>ososense-backend</code> desplegado con Docker y la base <code>ososense-db</code> en PostgreSQL 18.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-3/render-deploys.png" alt="Despliegues del servicio ososense-backend en Render" width="800">
<p><em>Figura 6.79. Despliegues del servicio <code>ososense-backend</code> en Render: en vivo con el commit <code>fc05b22</code> de la rama <code>deploy/render</code>.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-3/webapp-vercel.png" alt="Web App 0.4.0 publicada en Vercel" width="800">
<p><em>Figura 6.80. Web App 0.4.0 publicada en Vercel: https://oso-terra-web-application.vercel.app/</em></p>
</div>

El Edge Service y la Embedded Application siguen sin desplegarse en la nube: el Edge Service corre en el gateway de la parcela y la Embedded Application se carga en el ESP32, ambos desde la rama `develop` de su repositorio.

#### 6.2.3.9. Team Collaboration Insights during Sprint

Las capturas muestran los commits de `develop` en los repositorios de producto con más actividad del Sprint 3.

<div align="center">
<img src="../assets/sprint-3/commits-backend.png" alt="Commits del RESTful API en develop" width="800">
<p><em>Figura 6.81. Commits del RESTful API en <code>develop</code>, con la integración de <code>release/0.4.0</code>.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-3/commits-webapp.png" alt="Commits de la Web App en develop" width="800">
<p><em>Figura 6.82. Commits de la Web App en <code>develop</code>: acción recomendada, accesos del asesor, reportes guardados y release 0.4.0.</em></p>
</div>

<div align="center">
<img src="../assets/sprint-3/commits-mobile.png" alt="Commits de la Mobile App en develop" width="800">
<p><em>Figura 6.83. Commits de la Mobile App en <code>develop</code>.</em></p>
</div>

| Integrante | Landing Page | Web App | RESTful API | Mobile App | Edge Service | Embedded App |
|---|---|---|---|---|---|---|
| Barturen Panez, Iker Gabriel (krxxg04) | | | | | | |
| Encalada Salazar, Alexis (Alexiz248) | | | | 3 | | 3 |
| Goñe Araccata, Esther Abigail (abigoe02) | | | | | | |
| Ortiz Alarcon, Victor Nicolas (Nico1234556) | | | 15 | | | |
| Salazar Caballero, Alvaro Fabrizzio (DymianUPC) | | | | | | |
| Santiago Peña, Andreow Jomark (andrew65411) | 5 | 54 | 9 | 37 | 1 | 5 |
| Tumi Oliden, Manuel Ignacio (ManuelTumi2224) | | | | | | |

*Número de commits sin contar merges, por repositorio, del 23 de octubre al 29 de noviembre de 2026.*

**Interpretación del equipo.** En el Sprint 3 más integrantes registraron trabajo propio en los productos: Victor documentó y probó el contexto IAM del RESTful API y lo integró por pull request (#4), Alexis llevó el relé de la minibomba al GPIO 18, creó el workflow que compila el APK, desplegó el RESTful API en Render y corrigió la Web App y la Mobile App tras la revisión de punta a punta, y Abigail alineó el contenido del Landing Page con el informe. Aun así, la mayor parte de los commits de la Web App y la Mobile App sigue concentrada en un integrante, e Iker, Alvaro y Manuel aportaron en el informe, las entrevistas de validación y los videos, pero no en los repositorios de producto en este periodo. La lección para el cierre del proyecto es repartir desde el Sprint Planning tareas pequeñas de código por integrante y revisarlas por pull request, para que la colaboración se refleje en cada repositorio.

## 6.3. Validation Interviews

### 6.3.1. Diseño de Entrevistas

Las entrevistas de validación comprueban si los dos segmentos objetivo entienden el Landing Page y si pueden completar con la Web App y la Mobile App las tareas que motivaron OsoSense: saber cómo está la parcela, atender una alerta, registrar una parcela con su sensor y, en el caso de los asesores, priorizar visitas. A diferencia de las entrevistas de la sección 2.2, aquí el participante usa los productos publicados y el equipo observa lo que hace, no solo lo que dice.

Cada sesión dura entre 25 y 35 minutos, se graba en video con el consentimiento del participante y sigue el mismo orden: presentación y consentimiento (2 min), recorrido libre del Landing Page (5 min), tareas guiadas en la Web App y la Mobile App con la técnica de pensar en voz alta (15–20 min) y preguntas de cierre (5 min). El moderador lee cada tarea sin indicar dónde está la opción y anota si el participante la completa sin ayuda, con ayuda o no la completa, el tiempo que le toma y los comentarios espontáneos. Se usan cuentas de prueba con datos de una finca de la costa norte para que todos los participantes vean el mismo escenario. Se hacen entre tres y cinco entrevistas por segmento.

**Segmento 1: pequeños y medianos productores agropecuarios**

| Producto | Elementos a validar | Tarea que se pide al participante | Se completa cuando |
|---|---|---|---|
| Landing Page | Hero, bloque del problema de salinización, beneficios para el productor, planes y precios | «Cuénteme qué hace este producto y si le serviría en su campo.» Luego: «¿Cuánto le costaría monitorear dos parcelas?» | Explica el propósito con sus palabras e identifica el plan y su precio. |
| Landing Page → Web App | Botón de plan y registro | «Cree una cuenta de productor.» | Llega al registro de la Web App en dos clics o menos. |
| Web App (UF1) | Inicio con franjas de salinidad, detalle de parcela | «¿Alguna de sus parcelas necesita atención hoy? ¿Por qué?» | Identifica la parcela sobre el umbral sin abrir otra vista y explica el nivel. |
| Web App (UF3) | Registro de finca y parcela, cultivo, vincular sensor | «Registre una parcela nueva de uva y conecte el sensor con el código de la etiqueta.» | La parcela queda con su cultivo y el sensor vinculado. |
| Web App (UF2) | Bandeja de alertas, reconocer, registrar acción | «Le llegó una alerta. Indique que ya la vio y anote lo que hizo en el campo.» | La alerta queda resuelta con la acción registrada. |
| Web App | Mi asesor, solicitudes de vínculo | «Un ingeniero le pidió acceso a sus parcelas. Acéptelo.» | La solicitud pasa a asesor aceptado. |
| Mobile App (UF7, UF8) | Inicio, alertas, hoja de acción correctiva, preferencias de notificación | «Revise en el celular la misma alerta y elija recibir avisos solo cuando sea crítica.» | Registra la acción y guarda la preferencia. |

**Segmento 2: ingenieros agrónomos y asesores técnicos agrícolas**

| Producto | Elementos a validar | Tarea que se pide al participante | Se completa cuando |
|---|---|---|---|
| Landing Page | Capacidades para asesores, foto del sensor, planes | «¿Qué le ofrece esta plataforma para su trabajo con clientes?» | Nombra al menos dos capacidades (tablero multiparcela, reportes, calibración). |
| Web App (UF4) | Inicio del asesor por prioridad, comparación de parcelas | «¿Qué parcela visitaría primero esta semana y por qué?» | Elige la parcela con mayor porcentaje del umbral y lo justifica con el dato. |
| Web App (UF5) | Calibración con el resultado de laboratorio | «Registre el resultado de laboratorio de 2,1 dS/m y aplique la calibración.» | El factor queda aplicado al dispositivo. |
| Web App (UF6) | Reporte de parcela y exportación a PDF | «Prepare el reporte del último mes para su cliente.» | Exporta el PDF del periodo. |
| Web App | Mis clientes, invitación por correo | «Invite a este productor a darle acceso a sus parcelas.» (se le da el correo) | La invitación aparece como pendiente. |
| Web App (UF4) | Comparación de parcelas | «Compare las dos parcelas de sus clientes y dígame cuál empeora.» | Abre la comparación de ambas parcelas y lee la tendencia. |
| Mobile App | Alertas del asesor | «En el celular, revise las alertas de sus clientes y reconozca la más grave.» | La alerta crítica queda reconocida. |

**Preguntas de cierre (ambos segmentos).** ¿Qué fue lo más fácil y lo más difícil? ¿Hubo alguna palabra o número que no entendió? ¿Confiaría en la alerta para decidir un riego o una visita? ¿Qué le falta para usarlo cada semana? Del 1 al 5, ¿qué tan probable es que lo recomiende a otro productor o asesor?

Las observaciones de cada sesión se registran en la sección 6.3.2 y los problemas encontrados se clasifican con el formato de evaluación heurística del Anexo D en la sección 6.3.3.

### 6.3.2. Registro de Entrevistas

En esta sección se registran las sesiones de validación con los participantes de cada segmento. Cada registro indica los datos del participante, una captura del video, el enlace al video de la sesión con el minuto en que inicia y su duración, y un resumen de sus apreciaciones sobre las tareas de la sección 6.3.1. Se hicieron seis sesiones en pantalla compartida: tres con asesores técnicos del segmento 2, Daniela Gómez, Yeira Momán, que ya había participado en las entrevistas de la sección 2.2, y Paul Espinoza, y tres con participantes del segmento 1, Isabel Rodríguez, Carlos Mendoza y Andrea Guillén. En cinco de ellas el entrevistador recorrió el Landing Page con el participante y en cuatro se pasó además a la Web App con una cuenta de demostración; la sesión con Yeira validó solo el Landing Page y la de Andrea, solo la Web App.

<table>
  <thead>
    <tr>
      <th>Segmento objetivo</th>
      <th>Datos</th>
      <th>Resumen</th>
      <th>Video</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Ingenieros agrónomos y asesores técnicos agrícolas</strong></td>
      <td><strong>Entrevista 1</strong><br><br><strong>Entrevistada:</strong> Daniela Araceli Gómez Flores<br><strong>Edad:</strong> 20 años<br><strong>Distrito:</strong> Cercado de Lima, Lima<br><strong>Entrevistadora:</strong> Goñe Araccata, Esther Abigail<br><br><strong>Perfil:</strong> Asesora técnica agrícola que trabaja en Lima y que cada cierto tiempo viaja a provincia para revisar el suelo de las parcelas de su familia<br><br><strong>Productos validados:</strong> Landing Page y Web App<br><br><strong>Screenshot:</strong><br><img src="https://i.imgur.com/KO2RTNP.png" alt="Screenshot entrevista de validación Daniela Gómez" width="180"></td>
      <td><strong>Desarrollo de la sesión:</strong> La entrevistadora le explicó que OsoSense es un sensor que se entierra en la parcela, mide cuánta sal tiene el suelo y envía las lecturas a una web y a una app que avisan cuando la salinidad se acerca al límite que tolera el cultivo. Luego recorrió con ella el Landing Page en pantalla compartida, pasando por el problema de la salinidad en la costa, las capacidades, el proceso de implementación y los planes, y se detuvo en el plan Asesor Pro, que permite manejar varias parcelas, guardar el historial, exportar reportes en PDF y Excel y tener sesiones con especialistas de suelo. Después entró a la Web App con una cuenta de asesor de demostración con lecturas de un mes, mostró las parcelas de los clientes y envió desde «Mis clientes» una invitación por correo a un productor, que quedó pendiente hasta que él la acepte. También le mostró las opciones de alertas, comparación de parcelas, reportes, suscripción y configuración.<br><br><strong>Tarea del Landing Page («¿Qué le ofrece esta plataforma para su trabajo con clientes?»):</strong> Daniela dijo que lo que más le serviría es el tablero, porque podría ver juntas todas las parcelas de sus clientes y saber cuál revisar sin ir a cada una, y los reportes en PDF, porque podría entregárselos directo a sus clientes. Nombró dos capacidades (tablero de varias parcelas y reportes), por lo que la tarea se cumple según el criterio de la sección 6.3.1, aunque respondió después de la explicación de la entrevistadora.<br><br><strong>Web App:</strong> La invitación a un productor la hizo la entrevistadora como demostración, así que esa tarea no se evaluó con la participante. Sobre la invitación, Daniela comentó que le serviría para que su familia le dé acceso y revisar todo desde Lima.<br><br><strong>Preguntas de cierre:</strong> Lo más fácil para ella fue ver qué parcela necesita atención, porque se nota de inmediato, y lo más difícil al inicio fue entender el porcentaje del límite, aunque con la explicación lo entendió. Dijo que usaría la plataforma para las parcelas de su familia porque le ahorraría muchos viajes, y le puso 4 de 5 a la probabilidad de recomendarla.</td>
      <td><strong>URL:</strong> <a href="https://drive.google.com/file/d/1lEMf80ey7TfIp927UJLACbmxCZkRZ6OK/view?usp=sharing">https://drive.google.com/file/d/1lEMf80ey7TfIp927UJLACbmxCZkRZ6OK/view?usp=sharing</a><br><strong>Inicio:</strong> 0:00 <br><strong>Duración:</strong> 5:11</td>
    </tr>
    <tr>
      <td><strong>Pequeños y medianos productores agropecuarios</strong></td>
      <td><strong>Entrevista 2</strong><br><br><strong>Entrevistada:</strong> Isabel Milagros Rodríguez Durand<br><strong>Edad:</strong> 24 años<br><strong>Distrito:</strong> San Miguel, Lima<br><strong>Entrevistador:</strong> Tumi Oliden, Manuel Ignacio<br><br><strong>Perfil:</strong> Trabajadora interesada en iniciarse en el cultivo y en llevar el control de sus propios lotes<br><br><strong>Productos validados:</strong> Landing Page y Web App<br><br><strong>Screenshot:</strong><br><img src="https://i.imgur.com/OvZEVxd.png" alt="Screenshot entrevista de validación Isabel Rodríguez" width="180"></td>
      <td><strong>Desarrollo de la sesión:</strong> El entrevistador presentó OsoSense como una aplicación para monitorear la salinidad del suelo y seguir los cambios en las parcelas, mostró brevemente el Landing Page y entró a la Web App con una cuenta de productor de demostración. En el inicio le mostró que dos de las cuatro parcelas necesitaban atención, las cinco alertas activas y los dispositivos conectados, y le explicó que la alerta se envía cuando la salinidad pasa el umbral del cultivo e indica en qué lote ocurre. Luego le mostró las alertas por nivel (muy alto, alto y en vigilancia), las opciones de marcar como atendida y registrar una acción como lavado de sales, ajuste de riego o mejora del drenaje, la pantalla de dispositivos con la conductividad, la humedad y la temperatura del suelo, el rol del asesor como especialista vinculado al productor, el cambio de idioma y los planes de suscripción.<br><br><strong>Apreciaciones:</strong> En esta sesión el entrevistador demostró las funciones y no le pidió a la participante que completara las tareas de la sección 6.3.1, así que no se evalúan. Isabel dijo que le gusta cómo se ve la aplicación y que la información le parece completa y acertada. Como mejora propuso un visor tipo Google Maps con la ubicación de todas sus parcelas y la distancia entre ellas, con un color verde o rojo según el estado del suelo. Dijo que una cámara para ver los cultivos no le parece necesaria, porque los gráficos y los avisos ya dan la información. También observó que la ubicación de la parcela en latitud y longitud no es muy amigable. Considera que le resultaría fácil usar la Web App, incluso para alguien que recién empieza a controlar sus lotes o cultivos.</td>
      <td><strong>URL:</strong> <a href="https://drive.google.com/file/d/19m4aDfCJFDas19-RQ1M87-EyEN5GWdxS/view?usp=sharing">https://drive.google.com/file/d/19m4aDfCJFDas19-RQ1M87-EyEN5GWdxS/view?usp=sharing</a><br><strong>Inicio:</strong> 0:00<br><strong>Duración:</strong> 6:44</td>
    </tr>
    <tr>
      <td><strong>Pequeños y medianos productores agropecuarios</strong></td>
      <td><strong>Entrevista 3</strong><br><br><strong>Entrevistado:</strong> Carlos Mendoza<br><strong>Edad:</strong> 27 años<br><strong>Distrito:</strong> Lima<br><strong>Entrevistador:</strong> Ortiz Alarcon, Victor Nicolas<br><br><strong>Perfil:</strong> Productor cuya familia se dedica a la agricultura<br><br><strong>Productos validados:</strong> Landing Page y Web App<br><br><strong>Screenshot:</strong><br><img src="https://i.imgur.com/Pv2Rlkp.png" alt="Screenshot entrevista de validación Carlos Mendoza" width="180"></td>
      <td><strong>Desarrollo de la sesión:</strong> Antes de empezar, el entrevistador le aclaró que se evaluaba la plataforma y no a él, y Carlos aceptó que se grabaran la pantalla y el audio. El entrevistador recorrió el Landing Page poco a poco, como si Carlos hubiera llegado desde Google, y luego entró a la Web App con una cuenta de productor de demostración, donde le planteó las tareas una por una.<br><br><strong>Tarea del Landing Page («Cuénteme qué hace este producto y si le serviría en su campo» y «¿Cuánto le costaría monitorear dos parcelas?»):</strong> Carlos explicó que es una plataforma con sensores colocados en la tierra que miden la salinidad en tiempo real y avisan antes de que el daño llegue a la raíz, y dijo que le serviría bastante. Para dos parcelas eligió el plan Productor de S/ 99 al mes, así que identificó el plan y su precio. Para empezar a usar el sistema señaló el botón verde «Comenzar ahora». Las dos tareas se cumplen según el criterio de la sección 6.3.1.<br><br><strong>Web App (UF1, «¿Alguna de sus parcelas necesita atención hoy? ¿Por qué?»):</strong> Desde el inicio identificó la parcela Sector Norte porque estaba marcada en rojo y su lectura pasaba el límite del cultivo de uva, sin abrir otra vista. La tarea se cumple.<br><br><strong>Web App (UF3, registrar una parcela de uva y vincular el sensor):</strong> Con la guía del entrevistador registraron la parcela «Lote 3» de uva con su latitud, longitud y superficie, y vincularon el sensor con el código de activación. La parcela quedó con su cultivo y el sensor vinculado, aunque la completó con ayuda.<br><br><strong>Web App (UF2, atender una alerta):</strong> Ante la alerta, Carlos dijo que la marcaría como atendida y registraría como acción un riego de lavado para drenar las sales.<br><br><strong>Web App (aceptar la solicitud de un asesor):</strong> Aceptó la solicitud y Diego Torres quedó vinculado como su asesor técnico. La tarea se cumple.<br><br><strong>Preguntas de cierre:</strong> Lo más sencillo para él fueron los colores, porque el rojo le dice de inmediato si su campo está bien. Lo más difícil fueron las siglas de las unidades de conductividad eléctrica, que le parecen complicadas para quien no conoce de agronomía, aunque con la explicación del umbral las entendió. Para usar la plataforma todas las semanas pidió que las alertas críticas le lleguen como mensaje al celular, porque así estaría más pendiente. Le puso 5 de 5 a la probabilidad de recomendarla, porque considera que la salinidad es un problema importante en la costa y la herramienta es práctica y necesaria.</td>
      <td><strong>URL:</strong> <a href="https://drive.google.com/file/d/1TqwJD7HG8DM7pwtQsQb5Gbt7e8LqB9is/view?usp=sharing">https://drive.google.com/file/d/1TqwJD7HG8DM7pwtQsQb5Gbt7e8LqB9is/view?usp=sharing</a><br><strong>Inicio:</strong> 0:00<br><strong>Duración:</strong> 5:24</td>
    </tr>
    <tr>
      <td><strong>Ingenieros agrónomos y asesores técnicos agrícolas</strong></td>
      <td><strong>Entrevista 4</strong><br><br><strong>Entrevistada:</strong> Yeira Momán<br><strong>Edad:</strong> 30 años<br><strong>Distrito:</strong> Pueblo Libre, Lima<br><strong>Entrevistador:</strong> Barturen Panez, Iker Gabriel<br><br><strong>Perfil:</strong> Ingeniera agrónoma que asesora a productores de las zonas agrícolas de la costa; participó en la entrevista 1 del segmento 2 de la sección 2.2.2<br><br><strong>Producto validado:</strong> Landing Page<br><br><strong>Screenshot:</strong><br><img src="https://i.imgur.com/frdxNjY.png" alt="Screenshot entrevista de validación Yeira Momán" width="180"></td>
      <td><strong>Desarrollo de la sesión:</strong> El entrevistador recorrió con Yeira el Landing Page publicado en pantalla compartida. Le explicó que OsoSense es un sensor que se entierra en la parcela, mide la conductividad eléctrica del suelo y envía las lecturas a una plataforma que avisa cuando la salinidad se acerca al umbral del cultivo. Luego mostró los datos del impacto de la salinidad en la costa y las capacidades: telemetría continua, sensores no destructivos, asesoría de especialistas y tablero agronómico móvil. También le presentó los planes Piloto, Productor y Asesor Pro, este último con sensores ilimitados en varias parcelas, historial multianual, exportación de informes en PDF y Excel y sesiones con especialistas en suelos, además de las preguntas frecuentes, el equipo y el pie de página. Por último, desde el llamado final del Landing Page, le mostró el formulario para crear la cuenta de asesor técnico, que pide nombre, apellido, correo, contraseña, departamento, provincia y número de colegiatura.<br><br><strong>Tarea del Landing Page («¿Qué le ofrece esta plataforma para su trabajo con clientes?»):</strong> Yeira dijo que lo principal para ella es ver en un solo tablero todas las parcelas de sus clientes, porque su trabajo sería más organizado y no tendría que ir a cada una. También valoró poder sacar reportes para entregárselos a sus clientes y calibrar el sensor con un análisis de laboratorio. Esto último fue lo que más destacó, porque no confía en un sensor si no lo contrasta. Nombró tres capacidades (tablero de varias parcelas, reportes y calibración), por lo que la tarea se cumple según el criterio de la sección 6.3.1, aunque respondió después de la explicación del entrevistador y no tras un recorrido libre.<br><br><strong>Relación con el needfinding:</strong> Sus apreciaciones coinciden con lo que dijo en la sección 2.2.2: el tablero de varias parcelas responde a su frustración por el tiempo que pierde yendo de un productor a otro, y la calibración responde a su costumbre de contrastar el medidor portátil con el análisis de laboratorio.</td>
      <td><strong>URL:</strong> <a href="https://drive.google.com/file/d/1c_BWiLS9_wiZU3QShDwSsJmHPCl5EDXR/view?usp=sharing">https://drive.google.com/file/d/1c_BWiLS9_wiZU3QShDwSsJmHPCl5EDXR/view?usp=sharing</a><br><strong>Inicio:</strong> 0:00 <br><strong>Duración:</strong> 4:36</td>
    </tr>
    <tr>
      <td><strong>Ingenieros agrónomos y asesores técnicos agrícolas</strong></td>
      <td><strong>Entrevista 5</strong><br><br><strong>Entrevistado:</strong> Paul Espinoza<br><strong>Edad:</strong> 34 años<br><strong>Distrito:</strong> Lince, Lima<br><strong>Entrevistador:</strong> Encalada Salazar, Alexis<br><br><strong>Perfil:</strong> Asesor técnico agrícola que atiende a nueve productores, unas 180 hectáreas en el valle del Chira (Piura), con uva de mesa, palto, arándano y limón<br><br><strong>Productos validados:</strong> Landing Page y Web App<br><br><strong>Screenshot:</strong><br><img src="https://i.imgur.com/LEaDBNr.png" alt="Screenshot entrevista de validación Paul Espinoza" width="180"></td>
      <td><strong>Desarrollo de la sesión:</strong> El entrevistador presentó OsoSense como un sistema de sensores IoT para monitorear la salinidad del suelo, aclaró que se evaluaba el producto y no al participante, y Paul aceptó que se grabara la sesión. Antes de pasar a los productos le preguntó por su trabajo. Paul contó que hace dos meses un productor de uva le mandó por WhatsApp fotos de bordes quemados y de un sector que no brotaba parejo; el laboratorio le devolvió una CE de 3,8 dS/m, el problema llevaba tres o cuatro semanas y lo corrigió subiendo la lámina de lavado y bajando el potasio del fertirriego. Manda análisis de pasta saturada dos veces por campaña, cada uno cuesta entre S/ 80 y S/ 120 y demora de 7 a 10 días. Decide la lámina de lavado con el último análisis, la CE del agua de riego, el tipo de suelo y lo que ve en campo, y reporta a sus clientes por WhatsApp con fotos y audios y con un informe mensual en PDF armado en Word con tablas de Excel, que le toma de dos a tres horas por cliente. Ya había probado sondas de humedad importadas: le gustó tener el dato continuo, pero no el precio, que la plataforma estuviera solo en inglés y que no permitiera calibrar la CE, y el productor nunca la revisó. Luego el entrevistador recorrió el Landing Page (hero, impacto de la salinidad, capacidades, proceso de implementación, planes y preguntas frecuentes) y entró a la Web App con una cuenta de asesor de demostración, donde le planteó las tareas y al final le mostró el resto de pantallas: inicio, parcelas, alertas, dispositivos, Mi Asesor, suscripción y configuración.<br><br><strong>Tarea del Landing Page («¿Qué le ofrece esta plataforma para su trabajo con clientes?»):</strong> Paul explicó que es un sistema de sensores que mide la salinidad del suelo y manda alertas, pensado para productores y para asesores como él. Le dio confianza que las lecturas sean cada 15 minutos y en dos profundidades, porque le deja ver si la sal baja con el lavado, y el respaldo offline de 60 días, porque en varios fundos la señal es mala. Eligió el plan Asesor Pro porque lo que más le importa es tener varias parcelas en un solo lugar y los reportes en PDF. Nombró dos capacidades (tablero de varias parcelas y reportes), por lo que la tarea se cumple según el criterio de la sección 6.3.1. También hizo observaciones: las 300 000 ha afectadas le parecen creíbles porque vio cifras parecidas del INIA y la ANA, pero pondría la fuente; el 40 % de pérdida solo se da en casos graves, así que lo escribiría como «hasta 40 % en casos severos»; del 25 % de ahorro no le queda claro frente a qué se compara ni si lo respalda un piloto; el umbral de 4,0 dS/m es muy alto para palto, uva o arándano, que se afectan desde 1 a 1,5 dS/m, por lo que debería poder configurarse por cultivo; no confiaría en la lectura sin calibrarla con laboratorio y la tomaría como tendencia, no como valor absoluto; y las alertas por WhatsApp le sirven más al productor, mientras que a él le serviría un resumen diario. Sobre el precio, al inicio lo pagaría él y luego lo incluiría en sus honorarios; le parecería barato menos de S/ 150, justo entre S/ 200 y S/ 250 y caro más de S/ 300 a S/ 350, y pidió que los sensores se cobren aparte porque son el costo más grande. La conexión con ERP casi no la usaría.<br><br><strong>Web App (UF4, «¿Qué parcela visitaría primero esta semana y por qué?»):</strong> Eligió la parcela que aparece primero en la lista, la de mayor porcentaje del umbral, y lo justificó con que su tendencia va subiendo. La tarea se cumple. Pidió ver también el valor en dS/m al lado del porcentaje.<br><br><strong>Web App (detalle de la parcela):</strong> Explicó que la conductividad viene subiendo en los últimos días, sobre todo en la capa superficial, y lo atribuyó a falta de lavado o a un agua de riego más salina. Para decidir un lavado le faltaron la CE del agua de riego y la lámina aplicada. La pérdida de rendimiento estimada con Maas y Hoffman le pareció útil como referencia, pero frente al cliente la presentaría como estimación y solo después de calibrar.<br><br><strong>Web App (atender una alerta crítica):</strong> Dijo que las severidades se distinguen bien por color y como acción recomendó aumentar la lámina de lavado en 15 % durante siete días, suspender el potasio y medir la CE del agua de riego. Valoró que la acción quede en el historial del cliente para cuando le pregunten qué se hizo.<br><br><strong>Web App (UF4, comparación de parcelas):</strong> Hubo una confusión con el guion, porque Paul pensó que el entrevistador seguiría mostrando pantallas y no sabía qué pregunta tocaba, y se aclaró después de unos dos minutos. Luego dijo que compararía dos lotes de uva con distintos sistemas de riego o fuentes de agua, por ejemplo pozo contra canal. El límite de dos a cuatro parcelas le pareció suficiente y el cambio en el periodo le resultó claro, aunque le gustaría poder elegir las fechas. La tarea se cumple con ayuda.<br><br><strong>Tareas no evaluadas:</strong> La calibración con el resultado de laboratorio (UF5), la exportación del reporte en PDF (UF6), la invitación a un productor y la revisión de alertas en la Mobile App no se pidieron en esta sesión; en su lugar el entrevistador hizo un recorrido por las pantallas de la Web App.<br><br><strong>Preguntas de cierre:</strong> Le puso 4 de 5 a la facilidad de uso, porque la Web App le pareció clara y rápida, pero le quitó un punto porque no encontró de inmediato la calibración ni la comparación de parcelas. Lo más útil para su trabajo fue la priorización por riesgo y los reportes, y lo menos útil, la API para ERP. Si la aplicación desapareciera, extrañaría saber qué parcela atender primero sin esperar al laboratorio. La recomendaría primero a su cliente productor de uva, porque ya tuvo problemas de salinidad y entiende el valor. Aceptó hacer un piloto de 14 días en la segunda quincena de diciembre en el fundo Santa Rosa, en Sullana, en un lote de uva de cinco hectáreas, y ofreció el contacto de una colega asesora de arándanos.</td>
      <td><strong>URL:</strong> <a href="https://drive.google.com/file/d/1aDhK6LMAslyAf4FfT2cZEBH9fEUfHSSo/view?usp=sharing">https://drive.google.com/file/d/1aDhK6LMAslyAf4FfT2cZEBH9fEUfHSSo/view?usp=sharing</a><br><strong>Inicio:</strong> 0:00<br><strong>Duración:</strong> 16:40</td>
    </tr>
    <tr>
      <td><strong>Pequeños y medianos productores agropecuarios</strong></td>
      <td><strong>Entrevista 6</strong><br><br><strong>Entrevistada:</strong> Andrea Guillén<br><strong>Edad:</strong> 28 años<br><strong>Distrito:</strong> San Miguel, Lima<br><strong>Entrevistador:</strong> Santiago Peña, Andreow Jomark<br><br><strong>Perfil:</strong> Participante del segmento de pequeños y medianos productores agropecuarios; la sesión se hizo con la cuenta de asesor de demostración de la Web App<br><br><strong>Producto validado:</strong> Web App<br><br><strong>Screenshot:</strong><br><img src="https://i.imgur.com/AAGtjgH.png" alt="Screenshot entrevista de validación Andrea Guillén" width="180"></td>
      <td><strong>Desarrollo de la sesión:</strong> El entrevistador agradeció a Andrea por participar y le mostró en pantalla compartida la Web App con una cuenta de asesor de demostración. En el inicio le explicó que una de las tres parcelas de sus dos clientes necesitaba visita, porque el Lote Uva llegó a 2,60 dS/m, el 173 % de su umbral de 1,50 dS/m, y que la acción sugerida era aumentar el riego para lavar las sales antes de que se pierda el cultivo. Luego le mostró las alertas, la sección «Mis clientes» con los clientes activos, la superficie supervisada y sus alertas, la calibración del dispositivo, que contrasta la conductividad que marca el sensor con la del laboratorio, y los reportes, donde exportó a PDF el reporte del Lote Uva y aclaró que es un reporte simple porque el producto sigue en desarrollo. Por último le mostró las parcelas supervisadas (un lote de palta y uno de uva, con solo el de uva en riesgo, todos los sensores conectados y la ubicación de cada parcela).<br><br><strong>Apreciaciones:</strong> Andrea solo intervino para decir que la aplicación le parecía muy interesante. Todas las acciones las hizo el entrevistador como demostración, así que no se le pidieron las tareas de la sección 6.3.1 para productores (explicar el producto y el precio de dos parcelas en el Landing Page, crear una cuenta, revisar si alguna parcela necesita atención, registrar una parcela con su sensor, atender una alerta y aceptar la solicitud de un asesor) ni las preguntas de cierre. Además, la demostración se hizo con la cuenta de asesor y no con la de productor, que es la que corresponde a su segmento. Por eso esta sesión no permite medir si la participante completa las tareas por su cuenta y sirve solo como evidencia de la reacción inicial a la Web App.</td>
      <td><strong>URL:</strong> <a href="https://drive.google.com/file/d/1BtiR-Fx1-r49A1-sZF6LRvbvul-5ZJGY/view?usp=sharing">https://drive.google.com/file/d/1BtiR-Fx1-r49A1-sZF6LRvbvul-5ZJGY/view?usp=sharing</a><br><strong>Inicio:</strong> 0:00<br><strong>Duración:</strong> 2:11</td>
    </tr>
  </tbody>
</table>

### 6.3.3. Evaluaciones según heurísticas

El enunciado pide evaluar las sesiones de validación con heurísticas de usabilidad, arquitectura de información y diseño inclusivo. Como el equipo no cuenta con otro grupo que lo audite y las entrevistas de la sección 6.3.2 todavía no se habían realizado cuando se hizo la inspección, la primera parte de esta evaluación es una inspección interna del propio equipo, sin participantes externos: el equipo recorrió los productos con las tareas P-T1 a P-T5 y A-T1 a A-T6 de la sección 6.3.1 el 24 de octubre de 2026, en el Landing Page publicado (<https://osoterra-iot.github.io/OsoTerra---Landing-Page/>) y en la Web App de `develop` ejecutada en local contra el RESTful API de `develop` con PostgreSQL y datos de prueba de la release 0.3.0 del informe. La Mobile App se revisó con las capturas que tenía ese día, porque en esta inspección no se ejecutó en un emulador; las figuras de esta sección las conservan, mientras que las Figuras 6.34 y 6.35 de la sección 6.2.2.6 ya muestran la versión corregida. El contraste se midió con los estilos calculados del navegador (fórmula de WCAG 2.1) y los tamaños con las dimensiones reales de cada elemento.

**UX Heuristics & Principles Evaluation**

**Usability – Inclusive Design – Information Architecture**

| | |
|---|---|
| CARRERA | Ingeniería de Software |
| CURSO | Desarrollo de Soluciones IoT |
| SECCIÓN | NRC 8735 |
| PROFESORES | León Baca, Marco Antonio |
| AUDITOR | Oso Terra |
| CLIENTE(S) | Oso Terra (autoevaluación del equipo) |

**SITE o APP A EVALUAR:**

OsoSense Landing Page, Web App y Mobile App

**TAREAS A EVALUAR:**

El alcance de esta evaluación incluye la revisión de la usabilidad de las siguientes tareas:

1. P-T1. Entender qué hace OsoSense y cuánto cuesta monitorear dos parcelas (Landing Page).
2. P-T2. Crear una cuenta de productor desde el Landing Page y registrar una parcela con su cultivo y su sensor (Web App).
3. P-T3. Saber si alguna parcela necesita atención y atender una alerta: reconocerla y registrar la acción correctiva (Web App).
4. P-T4. Aceptar la solicitud de un asesor (Web App).
5. P-T5. Revisar la alerta en el celular y recibir avisos solo cuando sea crítica (Mobile App).
6. A-T1. Identificar qué ofrece la plataforma al asesor (Landing Page).
7. A-T2. Invitar a un productor por correo (Web App).
8. A-T3. Registrar un resultado de laboratorio y calibrar el sensor (Web App).
9. A-T4. Preparar el reporte del último mes para un cliente (Web App).
10. A-T5. Decidir qué parcela visitar primero y comparar parcelas (Web App).
11. A-T6. Revisar y reconocer en el celular la alerta más grave de sus clientes (Mobile App).

No están incluidas en esta versión de la evaluación las siguientes tareas:

1. Suscripción y pago de planes.
2. Inicio de sesión con Google.
3. Recepción de notificaciones push en el celular.
4. Recuperación de contraseña por correo.
5. Instalación física del dispositivo IoT en campo.

**ESCALA DE SEVERIDAD:**

Los errores serán puntuados tomando en cuenta la siguiente escala de severidad

| Nivel | Descripción |
|---|---|
| 1 | Problema superficial: puede ser fácilmente superado por el usuario o ocurre con muy poca frecuencia. No necesita ser arreglado a no ser que exista disponibilidad de tiempo. |
| 2 | Problema menor: puede ocurrir un poco más frecuentemente o es un poco más difícil de superar para el usuario. Se le debería asignar una prioridad baja para resolverlo de cara al siguiente release. |
| 3 | Problema mayor: ocurre frecuentemente o los usuarios no son capaces de resolverlo. Es importante que sea corregido y se le debe asignar una prioridad alta. |
| 4 | Problema muy grave: un error de gran impacto que impide al usuario continuar con el uso de la herramienta. Es imperativo que sea corregido antes del lanzamiento. |

**TABLA RESUMEN:**

| # | Problema | Escala de severidad | Heurística/Principio violada(o) |
|---|---|---|---|
| 1 | El inicio dice que todas las parcelas necesitan atención, aunque una aparece en «Nivel normal» (Web App) | 3 | Usability: Visibilidad del estado del sistema |
| 2 | Datos reales marcados como «Datos de demostración» y términos que dicen que la cuenta se borra al recargar (Web App) | 3 | Information Architecture: Is it credible? |
| 3 | El Landing Page y la Web App abren en inglés, y el selector de idioma es pequeño y de bajo contraste (Landing Page, Web App) | 3 | Inclusive Design: Considera la situación |
| 4 | Niveles de severidad con nombres distintos en la Web App y la Mobile App (Web App, Mobile App) | 3 | Usability: Consistencia y estándares |
| 5 | El formulario de parcela pide latitud y longitud y guarda la parcela en 0, 0 con el cultivo «Cebada» por defecto (Web App) | 3 | Usability: Prevención de errores |
| 6 | Siglas CE, ECe y CEe y la unidad dS/m sin explicación (Landing Page, Web App, Mobile App) | 2 | Usability: Relación entre el sistema y el mundo real |
| 7 | «Contact», «Support» e «Installation guides» llevan a secciones sin ese contenido (Landing Page) | 2 | Information Architecture: Is it findable? |
| 8 | En el ancho de un celular, la tabla de alertas oculta las acciones (Web App) | 2 | Inclusive Design: Prioriza el contenido |
| 9 | El gráfico «Conductividad en el tiempo» no tiene valores ni fechas en los ejes (Mobile App) | 2 | Inclusive Design: Proporciona experiencias comparables |

**DESCRIPCIÓN DE PROBLEMAS:**

**PROBLEMA #1:** El inicio dice que todas las parcelas necesitan atención, aunque una aparece en «Nivel normal»

**Severidad:** 3
**Heurística violada:** Usabilidad - Visibilidad del estado del sistema
**Problema:**

En la tarea P-T1 el titular del inicio del productor dice «2 de tus 2 parcelas necesitan atención», pero debajo el Lote Palta aparece con «Nivel normal» al 82 % de su umbral (0,9 de 1,1 dS/m). El titular cuenta toda parcela que llega al 80 % del umbral, mientras la franja la muestra como normal. Lo mismo ocurre en el inicio del asesor (tarea A-T5): «3 de 3 parcelas de tus 2 clientes necesitan una visita», con una de ellas en «Nivel normal». El mensaje principal de la pantalla contradice el estado que se ve debajo y lleva a revisar o visitar una parcela que no lo necesita.

<div align="center">
<img src="../assets/validation/heuristica-1.png" alt="Inicio del productor con el titular de dos parcelas que necesitan atención y el Lote Palta en nivel normal" width="700">
<p><em>Figura 6.84. Problema 1: el titular cuenta como «necesita atención» una parcela en «Nivel normal».</em></p>
</div>

**Recomendación:**

Usar la misma regla en el titular y en las franjas. Contar como «necesita atención» solo las parcelas en vigilancia o en un nivel mayor; si se quiere avisar del 80 %, mostrar esa parcela como «cerca del umbral» en la franja y en el titular (por ejemplo, «1 parcela necesita atención y 1 está cerca del umbral»).

**PROBLEMA #2:** Datos reales marcados como «Datos de demostración»

**Severidad:** 3
**Heurística violada:** Information Architecture - Is it credible?
**Problema:**

Con la Web App conectada al RESTful API y con cuentas reales, «Mis clientes» (tarea A-T2) muestra la etiqueta «Datos de demostración»; la vista previa de «Reportes» (tarea A-T4) termina con «Datos de demostración.»; y «Calibración» (tarea A-T3) dice «Este prototipo solo registra un desplazamiento de un punto». Los «Términos y condiciones», que el productor acepta al crear su cuenta en la tarea P-T2, dicen que «las cuentas y los cambios existen solo durante esta sesión del navegador y se eliminan al recargar» y piden usar información ficticia. Eso es falso en esta versión, porque los datos se guardan en la base de datos. Un asesor que entrega el reporte a su cliente o un productor que lee los términos no puede confiar en lo que registra.

<div align="center">
<img src="../assets/validation/heuristica-2.png" alt="Etiqueta Datos de demostración en Mis clientes, términos y condiciones de prototipo y nota del reporte" width="700">
<p><em>Figura 6.85. Problema 2: etiqueta de «Mis clientes», términos y condiciones y nota final de la vista previa del reporte.</em></p>
</div>

**Recomendación:**

Mostrar las etiquetas y las notas de demostración solo cuando la Web App usa el fake API (la configuración `useFakeApi` ya existe y el inicio del asesor ya la usa). Reemplazar el texto de los términos por términos reales de uso y de tratamiento de datos, y quitar de «Calibración» las palabras «prototipo» y «desplazamiento» en favor de una explicación sencilla de lo que guarda.

**PROBLEMA #3:** El Landing Page y la Web App abren en inglés

**Severidad:** 3
**Heurística violada:** Inclusive Design - Considera la situación
**Problema:**

Los dos segmentos son productores y asesores de la costa norte del Perú, pero en la primera visita (tareas P-T1 y A-T1) el Landing Page carga en inglés («Living soil, secure harvest», `lang="en"`) y la Web App también inicia en inglés («2 of your 2 plots need attention»). La elección de idioma del Landing Page no pasa a la Web App, que guarda su propio idioma. En el Landing Page el selector «EN | ES» mide 22 × 28 px por opción y la opción inactiva «ES» tiene un contraste de 2,54:1 (gris `#9CA3AF` sobre blanco, texto de 12 px), por debajo del 4,5:1 que pide WCAG 2.1 AA. Un productor con poca costumbre de usar la web puede no encontrar cómo pasar a español.

<div align="center">
<img src="../assets/validation/heuristica-3.png" alt="Encabezado del Landing Page en inglés con el selector EN ES y el inicio de la Web App en inglés" width="700">
<p><em>Figura 6.86. Problema 3: Landing Page (arriba) y Web App (abajo) en su primera carga.</em></p>
</div>

**Recomendación:**

Abrir ambos productos en español por defecto, o según el idioma del navegador, y dejar el inglés como alternativa. Pasar el idioma elegido en el Landing Page a la Web App (por ejemplo, con un parámetro de idioma en los enlaces de registro e inicio de sesión). Agrandar el selector a un área táctil de al menos 44 × 44 px y oscurecer la opción inactiva hasta un contraste de 4,5:1.

**PROBLEMA #4:** Niveles de severidad con nombres distintos en la Web App y la Mobile App

**Severidad:** 3
**Heurística violada:** Usabilidad - Consistencia y estándares
**Problema:**

La Web App clasifica las alertas como «Crítica», «Advertencia» y «Vigilancia», y las parcelas como «Nivel muy alto», «Nivel en vigilancia» y «Nivel normal». La Mobile App usa «Media», «Alta» y «Crítica» en la alerta y en las preferencias de notificación, y en el detalle de la misma parcela muestra «Advertencia». Además, la acción de reconocer se llama «Reconocer» en la Web App y «Marcar como atendida» en la Mobile App. En la tarea P-T5 («recibir avisos solo cuando sea crítica») y en la A-T6 el usuario tiene que traducir entre dos escalas para saber qué alerta es la más grave y qué avisos va a recibir.

<div align="center">
<img src="../assets/validation/heuristica-4.png" alt="Alerta Alta y preferencias Media Alta Crítica en la Mobile App frente a las tarjetas Crítica Advertencia Vigilancia de la Web App" width="700">
<p><em>Figura 6.87. Problema 4: escala de la Mobile App (arriba) y de la Web App (abajo).</em></p>
</div>

**Recomendación:**

Definir una sola escala de severidad y un solo verbo para reconocer una alerta en la guía de estilo (sección 5.1) y usar las mismas claves de traducción en la Web App y la Mobile App, con el mismo color e icono para cada nivel.

**PROBLEMA #5:** El formulario de parcela pide coordenadas y guarda valores por defecto sin avisar

**Severidad:** 3
**Heurística violada:** Usabilidad - Prevención de errores
**Problema:**

En la tarea P-T2, «Agregar parcela» pide «Latitud (-90 a 90)» y «Longitud (-180 a 180)» como números, con 0 escrito en ambos campos, y el cultivo viene elegido como «Cebada». Al escribir solo el nombre y guardar, la parcela se creó sin ningún aviso con «Cebada · 1 ha» y en las coordenadas 0, 0, un punto en el océano Atlántico. Un productor no conoce las coordenadas de su lote y puede quedarse con un cultivo equivocado, lo que cambia el umbral con el que se calculan sus alertas.

<div align="center">
<img src="../assets/validation/heuristica-5.png" alt="Formulario Agregar parcela con latitud y longitud en cero y cultivo Cebada elegido por defecto" width="700">
<p><em>Figura 6.88. Problema 5: formulario «Agregar parcela» con sus valores iniciales.</em></p>
</div>

**Recomendación:**

Dejar el cultivo sin elegir y obligar a seleccionarlo. Reemplazar los campos de coordenadas por un mapa o por el botón «Usar mi ubicación», y no aceptar 0, 0 como ubicación válida. Mostrar antes de guardar un resumen con el cultivo y su umbral de salinidad.

**PROBLEMA #6:** Siglas y unidad de salinidad sin explicación

**Severidad:** 2
**Heurística violada:** Usabilidad - Relación entre el sistema y el mundo real
**Problema:**

La salinidad aparece con tres siglas distintas: «CEe 4.0 dS/m» en el Landing Page, «ECe» en el texto en inglés del mismo Landing Page, «CE» en el inicio de la Web App («Cada franja muestra la CE actual…») y en la Mobile App, y «ECe de laboratorio» en «Calibración». La unidad dS/m aparece en todas las vistas, pero ninguna explica qué significa ni qué valor es alto para un cultivo; el significado de ECe solo está en los términos y condiciones. En las tareas P-T1 y P-T3 el productor ve un número y una unidad que no forman parte de su lenguaje.

<div align="center">
<img src="../assets/validation/heuristica-6.png" alt="Etiqueta CEe 4.0 dS/m del Landing Page, formulario de calibración con ECe de laboratorio y texto CE del inicio" width="700">
<p><em>Figura 6.89. Problema 6: siglas de salinidad en el Landing Page, en «Calibración» y en el inicio de la Web App.</em></p>
</div>

**Recomendación:**

Usar una sola sigla en español, CE (conductividad eléctrica), con un icono de ayuda junto a la unidad que explique en una frase qué mide y desde qué valor afecta al cultivo. Reservar «CEe de laboratorio» para la vista del asesor y explicarla en la misma pantalla.

**PROBLEMA #7:** Enlaces de contacto y ayuda que no llevan a ese contenido

**Severidad:** 2
**Heurística violada:** Information Architecture - Is it findable?
**Problema:**

En el Landing Page, «Contact» del menú y «Support» del pie de página llevan a la sección `#contacto`, que solo tiene el botón «Get started» y ningún correo, teléfono ni formulario. «Installation guides» lleva al proceso de implementación, que no tiene guías, e «IoT monitoring», «Soil sensors», «Mobile dashboard» y «Agronomic support» llevan todos a la misma sección `#capacidades`. En el código del Landing Page no hay ningún enlace `mailto:`, `tel:` ni de WhatsApp. Un asesor que quiere preguntar antes de registrarse (tarea A-T1) no encuentra cómo comunicarse con el equipo.

<div align="center">
<img src="../assets/validation/heuristica-7.png" alt="Pie de página del Landing Page con los enlaces Contact, Installation guides y Support" width="700">
<p><em>Figura 6.90. Problema 7: pie de página del Landing Page.</em></p>
</div>

**Recomendación:**

Agregar a la sección de contacto un correo y un número de WhatsApp de OsoTerra, o un formulario, y quitar del pie de página los enlaces que no tienen contenido propio, o hacer que cada uno lleve al bloque exacto que nombra.

**PROBLEMA #8:** En el ancho de un celular, la tabla de alertas oculta las acciones

**Severidad:** 2
**Heurística violada:** Inclusive Design - Prioriza el contenido
**Problema:**

Con la Web App en un ancho de 390 px (tarea P-T3 desde el navegador del celular), la «Bandeja de alertas de salinidad» conserva su tabla de seis columnas: la fecha se parte en varias líneas y las columnas de conductividad y de acciones («Reconocer» y «Registrar acción») quedan fuera de la pantalla. Antes de la tabla, los tres filtros ocupan casi toda la primera pantalla. Para atender la alerta hay que descubrir que la tabla se desplaza hacia la derecha.

<div align="center">
<img src="../assets/validation/heuristica-8.png" alt="Tabla de alertas de la Web App en un ancho de 390 px con las columnas de acciones fuera de la pantalla" width="390">
<p><em>Figura 6.91. Problema 8: bandeja de alertas de la Web App en el ancho de un celular.</em></p>
</div>

**Recomendación:**

En anchos menores de 600 px, mostrar cada alerta como una tarjeta con la parcela, la severidad, el valor y los dos botones visibles, como en la Mobile App, y agrupar los filtros en un solo botón «Filtrar».

**PROBLEMA #9:** El gráfico de conductividad no tiene valores ni fechas en los ejes

**Severidad:** 2
**Heurística violada:** Inclusive Design - Proporciona experiencias comparables
**Problema:**

En el detalle de parcela de la Mobile App (tareas P-T5 y A-T6), «Conductividad en el tiempo» muestra una línea y el umbral punteado, pero sin valores en el eje vertical, sin fechas en el eje horizontal y sin una tabla o texto con los datos. Solo se entiende si la línea sube o baja, no cuánto ni desde cuándo, y una persona que usa un lector de pantalla no recibe ninguna información del gráfico. La Web App sí ofrece «Ver tabla de datos» en su gráfico de tendencias.

<div align="center">
<img src="../assets/validation/heuristica-9.png" alt="Gráfico Conductividad en el tiempo de la Mobile App sin valores en los ejes" width="540">
<p><em>Figura 6.92. Problema 9: gráfico de conductividad del detalle de parcela en la Mobile App.</em></p>
</div>

**Recomendación:**

Agregar valores en dS/m en el eje vertical y fechas en el horizontal, marcar el valor del último punto y ofrecer, como en la Web App, una lista de lecturas que el lector de pantalla pueda leer.

**Resultado de la evaluación.** Se encontraron nueve problemas: cinco de severidad 3 y cuatro de severidad 2; ninguno impide terminar las tareas. Los cinco de severidad 3 ya se corrigieron dentro del mismo Sprint 2, antes de las entrevistas con participantes de los segmentos: se unificaron la regla de atención y la escala de severidad entre productos (En vigilancia, Alto y Muy alto, con «Marcar como atendida» en los dos), se quitaron los textos de demostración de la versión conectada al RESTful API, los dos productos abren en español y el formulario de parcela ya no trae un cultivo preseleccionado. Las figuras de la sección 6.2.2.6, tomadas el 2 de noviembre de 2026, muestran los productos con esas correcciones aplicadas; las figuras de esta sección conservan el estado en el que se detectó cada problema. Los hallazgos de las entrevistas de la sección 6.3.2 se presentan a continuación.

**Hallazgos de las entrevistas de validación.** Las seis sesiones de la sección 6.3.2 se revisaron con la misma escala de severidad y las mismas heurísticas. En cuatro sesiones los participantes resolvieron tareas de la sección 6.3.1: las entrevistas 1, 3, 4 y 5. En las entrevistas 2 y 6 el entrevistador hizo una demostración y no pidió las tareas. Por eso, de esas dos sesiones solo se toman los comentarios de los participantes. Las tareas de la Mobile App (P-T5 y A-T6) no se evaluaron en ninguna sesión.

| Tarea | Sesiones | Resultado |
|---|---|---|
| P-T1 y A-T1. Entender qué ofrece OsoSense y su precio (Landing Page) | Entrevistas 1, 3, 4 y 5 | Se cumple en las cuatro. En las entrevistas 1 y 4 la respuesta llegó después de la explicación del entrevistador |
| P-T3. Saber si una parcela necesita atención y atender la alerta (Web App) | Entrevista 3 | Se cumple. El participante reconoce la parcela por el color rojo sin abrir otra vista |
| P-T2. Registrar una parcela con su cultivo y su sensor (Web App) | Entrevista 3 | Se cumple con ayuda del entrevistador |
| P-T4. Aceptar la solicitud de un asesor (Web App) | Entrevista 3 | Se cumple |
| A-T5. Decidir qué parcela visitar primero y comparar parcelas (Web App) | Entrevista 5 | La priorización se cumple. La comparación se cumple con ayuda |

En las preguntas de cierre, los participantes de las entrevistas 1, 3 y 5 le dieron 4, 5 y 4 de 5 a la probabilidad de recomendar la plataforma o a su facilidad de uso. Los diez hallazgos siguientes completan la tabla resumen. Los números 10 a 19 siguen la numeración de los problemas de la inspección interna.

| # | Hallazgo | Sesión | Escala de severidad | Heurística/Principio violada(o) | Relación con la inspección |
|---|---|---|---|---|---|
| 10 | El registro de una parcela necesitó ayuda y la ubicación en latitud y longitud no resulta amigable (Web App) | Entrevistas 2 y 3 | 3 | Usability: Prevención de errores | Confirma el problema 5 |
| 11 | El porcentaje del umbral cuesta al inicio y el participante pide ver el valor en dS/m junto al porcentaje (Web App) | Entrevistas 1 y 5 | 2 | Usability: Relación entre el sistema y el mundo real | Amplía el problema 6 |
| 12 | Las siglas de conductividad eléctrica resultan complicadas para quien no es agrónomo (Web App) | Entrevista 3 | 2 | Usability: Relación entre el sistema y el mundo real | Confirma el problema 6 |
| 13 | La calibración y la comparación de parcelas no se encuentran de inmediato (Web App) | Entrevista 5 | 2 | Information Architecture: Is it findable? | Nuevo |
| 14 | El detalle de la parcela no muestra la CE del agua de riego ni la lámina aplicada, que el asesor usa para decidir un lavado (Web App) | Entrevista 5 | 2 | Information Architecture: Is it useful? | Nuevo |
| 15 | Las cifras de impacto (300 000 ha, 40 % de pérdida y 25 % de ahorro) no indican su fuente ni su alcance (Landing Page) | Entrevista 5 | 2 | Information Architecture: Is it credible? | Nuevo |
| 16 | El umbral de 4,0 dS/m del Landing Page es alto para palto, uva y arándano, que se afectan desde 1 a 1,5 dS/m (Landing Page) | Entrevista 5 | 2 | Information Architecture: Is it credible? | Nuevo |
| 17 | Las alertas críticas no llegan como mensaje al celular del productor, y el asesor no recibe un resumen diario (Web App, Mobile App) | Entrevistas 3 y 5 | 2 | Usability: Flexibilidad y eficiencia de uso | Nuevo |
| 18 | La comparación de parcelas no permite elegir las fechas del periodo (Web App) | Entrevista 5 | 1 | Usability: Flexibilidad y eficiencia de uso | Nuevo |
| 19 | No hay un mapa con todas las parcelas y su estado por color (Web App) | Entrevista 2 | 1 | Usability: Reconocimiento antes que recuerdo | Nuevo |

**Recomendaciones para el Sprint 3.**
- **Problemas 10 y 5:** reemplazar los campos de coordenadas por un mapa o por el botón «Usar mi ubicación», y guiar el registro de la parcela en pasos.
- **Problemas 11, 12 y 6:** mostrar el valor en dS/m junto al porcentaje del umbral, y explicar CE y dS/m con un icono de ayuda.
- **Problema 13:** dar acceso a «Calibración» y a «Comparar parcelas» desde el detalle de la parcela.
- **Problema 14:** agregar al detalle de la parcela la CE del agua de riego y la lámina aplicada como datos opcionales del asesor.
- **Problemas 15 y 16:** citar la fuente de las cifras del Landing Page (INIA, ANA). Escribir «hasta 40 % en casos severos» y explicar que el umbral se configura por cultivo.
- **Problema 17:** evaluar avisos de alertas críticas por mensaje para el productor y un resumen diario para el asesor.
- **Problemas 18 y 19:** se registran como mejoras de baja prioridad.

## 6.4. Video About-the-Product

En este video se presenta OsoSense y sus productos.

[![Video About-the-Product de OsoSense](https://img.youtube.com/vi/w_x2wuk9YDg/hqdefault.jpg)](https://youtu.be/w_x2wuk9YDg?si=iqBps8AFJMKfx_5J)

Enlace: <https://youtu.be/w_x2wuk9YDg?si=iqBps8AFJMKfx_5J>

Duración: 0:51
