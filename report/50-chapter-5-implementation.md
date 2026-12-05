# Capítulo V: Product Implementation, Validation & Deployment

**Alcance de implementación y validación:** Las entregas documentadas se interpretan según el alcance actualizado de SumaqAgro: gestión de parcelas y campañas, monitoreo y asistencia agronómica, costos y punto de equilibrio, y calificación, certificación y trazabilidad de cosechas. La publicación de ofertas, el catálogo comercial, las propuestas de compra, la aceptación de ofertas, el registro de ventas y la liquidación comercial quedan fuera del producto. Los certificados y los reportes de costos respaldan decisiones y negociaciones externas. Las suscripciones y los pagos por el uso del servicio permanecen en el alcance del diseño; esta delimitación no modifica los estados de avance ni acredita funcionalidades adicionales a las evidencias presentadas.

## 5.1. Software Configuration Management

### 5.1.1. Software Development Environment Configuration

Para garantizar una colaboración fluida y estandarizada a lo largo del ciclo de vida del producto digital **SumaqAgro**, el equipo ha definido y configurado un entorno de desarrollo integrado. Este conjunto de herramientas abarca las seis categorías fundamentales exigidas por la metodología del proyecto: *Project Management*, *Requirements Management*, *Product UX/UI Design*, *Software Development*, *Software Deployment* y *Software Documentation*. A continuación, se detalla la caracterización técnica de cada herramienta utilizada, su propósito específico en el proyecto y las rutas oficiales de acceso o descarga.

---

#### 1. Project Management

##### **Jira Software**

* **Propósito en el proyecto:** Gestión centralizada del Product Backlog, planificación y seguimiento de los Sprints, asignación de tareas (*work-items*), control de velocidad del equipo y visualización del flujo de trabajo en tableros Kanban/Scrum.
* **Ruta de Referencia:** [https://www.atlassian.com/software/jira](https://www.atlassian.com/software/jira)

![Jira Software](assets/img/chapter-5/img-jira.png)

---

#### 2. Requirements Management

##### **UXPressia**

* **Propósito en el proyecto:** Modelado y documentación visual de los artefactos de investigación del usuario. Se utiliza para la elaboración de los *User Personas* (productores agrícolas, directivos de cooperativa y asesores agrónomos), *Empathy Maps*, *User Journey Maps* e *Impact Mapping*.
* **Ruta de Referencia:** [https://uxpressia.com](https://uxpressia.com)

![UXPressia](assets/img/chapter-5/img-uxpressia.png)

##### **Miro**

* **Propósito en el proyecto:** Facilitar las sesiones de modelado colaborativo de dominio en tiempo real. Permite la construcción del *Big Picture Event Storming* y el *Design-Level Event Storming*, mapeando eventos de dominio, comandos, agregados y *Bounded Contexts*.
* **Ruta de Referencia:** [https://miro.com](https://miro.com)

![Miro](assets/img/chapter-5/img-miro.png)

---

#### 3. Product UX/UI Design

##### **Figma**

* **Propósito en el proyecto:** Diseño de la arquitectura de información y experiencia de usuario. Permite la creación de la guía de estilos visuales (*Style Guide*), los *wireframes* de baja fidelidad, los *mockups* de alta fidelidad, los *wireflows* navegables y el prototipo interactivo de la Landing Page y la aplicación web.
* **Ruta de Referencia:** [https://www.figma.com](https://www.figma.com)

![Figma](assets/img/chapter-5/img-figma.png)

---

#### 4. Software Development

##### **GitHub**

* **Propósito en el proyecto:** Gestión de control de versiones distribuido (SCM), alojamiento del repositorio central del proyecto, revisión colaborativa de código mediante *Pull Requests*, integración del modelo de ramificación GitFlow y auditoría de *commits*.
* **Ruta de Referencia:** [https://github.com](https://github.com)

![GitHub](assets/img/chapter-5/img-github.png)

##### **IntelliJ IDEA**

* **Propósito en el proyecto:** Entorno de Desarrollo Integrado (IDE) principal para la programación del backend. Se utiliza para la construcción de los servicios Web RESTful utilizando Java 27, Spring Boot Framework, Spring Data JPA y Spring Security.
* **Ruta de Descarga:** [https://www.jetbrains.com/idea/download](https://www.jetbrains.com/idea/download)

![IntelliJ IDEA](assets/img/chapter-5/img-intellij-idea.png)

##### **WebStorm**

* **Propósito en el proyecto:** IDE especializado para la implementación del frontend de la plataforma web. Proporciona soporte avanzado para TypeScript, Angular Framework, HTML5, CSS3/SASS y herramientas de depuración de código en el navegador.
* **Ruta de Descarga:** [https://www.jetbrains.com/webstorm](https://www.jetbrains.com/webstorm)

![WebStorm](assets/img/chapter-5/img-webstorm.png)

##### **DataGrip**

* **Propósito en el proyecto:** Entorno de desarrollo para bases de datos relacionales utilizado para la administración, modelado Entidad-Relación, gestión de esquemas y ejecución de consultas sobre el motor de base de datos MySQL.
* **Ruta de Descarga:** [https://www.jetbrains.com/datagrip](https://www.jetbrains.com/datagrip)

![DataGrip](assets/img/chapter-5/img-datagrip.png)

##### **Postman**

* **Propósito en el proyecto:** Cliente API HTTP para la prueba, validación y documentación de las peticiones (`GET`, `POST`, `PUT`, `DELETE`) hacia los endpoints RESTful del backend, permitiendo verificar los códigos de estado HTTP y los objetos JSON de respuesta.
* **Ruta de Descarga:** [https://www.postman.com/downloads](https://www.postman.com/downloads)

![Postman](assets/img/chapter-5/img-postman.png)

#### 5. Software Deployment


##### **Cloudflare Pages / GitHub Pages**
* **Propósito en el proyecto:** Plataformas de alojamiento en la nube para el despliegue continuo (*Continuous Deployment*) automatizado del frontend estático de la Landing Page, garantizando alta disponibilidad a través de la red Edge global de servidores, certificado SSL/TLS (HTTPS) de renovación automática y tiempos de respuesta optimizados.
* **Ruta de Referencia:** [https://pages.cloudflare.com](https://pages.cloudflare.com) / [https://pages.github.com](https://pages.github.com)

![Cloudflare Pages](assets/img/chapter-5/img-cloudflare.png)

![GitHub Pages](assets/img/chapter-5/img-github-pages.png)

##### **Firebase**
- **Propósito en el proyecto:** Firebase Hosting alojó la Web Application de Angular en los Sprints 2 y 3.
- **Ruta de Referencia:** [https://firebase.google.com](https://firebase.google.com)

![Firebase](assets/img/chapter-5/img-firebase.png)

##### **Render**
- **Propósito en el proyecto:** Render alojó la Fake REST API del Sprint 2 y los servicios REST en Spring Boot del Sprint 3. En esta segunda etapa se aprovisionó por separado un servidor MySQL en Microsoft Azure.
- **Ruta de Referencia:** [https://render.com](https://render.com)

![Render](assets/img/chapter-5/img-render.png)

---

#### 6. Software Documentation

##### **Swagger UI**

* **Propósito en el proyecto:** Generación automática de la documentación interactiva de la API RESTful. Permite a los desarrolladores explorar los endpoints, probar llamadas HTTP directamente desde el navegador y consultar los esquemas de petición y respuesta JSON.
* **Ruta de Referencia:** [https://swagger.io/tools/swagger-ui](https://swagger.io/tools/swagger-ui)

![Swagger UI](assets/img/chapter-5/img-swagger.png)

##### **Structurizr**

* **Propósito en el proyecto:** Herramienta para el diagramado y documentación de la arquitectura de software bajo el estándar **C4 Model** (Contexto, Contenedores y Componentes), utilizando Structurizr DSL para mantener la arquitectura como código (*Architecture as Code*).
* **Ruta de Referencia:** [https://structurizr.com](https://structurizr.com)

![Structurizr](assets/img/chapter-5/img-structurizr.png)

### 5.1.2. Source Code Management

Para garantizar la integridad del código fuente, el trabajo colaborativo eficiente y la trazabilidad inmutable del desarrollo de **SumaqAgro**, el equipo utiliza **Git** como sistema de control de versiones distribuido, alojado de forma centralizada en la plataforma **GitHub**.

A continuación, se especifican la estructura de la organización en GitHub, las URLs de los repositorios de cada producto digital, el flujo de trabajo con **GitFlow**, el esquema de versionado semántico (**Semantic Versioning**) y el estándar de mensajes mediante **Conventional Commits**.

![GitFlow](assets/img/chapter-5/img-git-flow.png)

---

#### 1. Organización y Repositorios en GitHub

Todos los componentes de software y la documentación del proyecto están agrupados bajo una organización pública en GitHub. Se ha asignado un repositorio independiente para cada producto digital de la solución, incluyendo las suites de pruebas unitarias e integración en el caso de los servicios web:

* **Organización Oficial en GitHub:** <https://github.com/dymbia-opensource>


* **Repositorio del Landing Page (Sitio Web Estático):** <https://github.com/dymbia-opensource/sumaqAgro-landing-page>


* **Repositorio de Web Services (RESTful API backend):**  *Próximamente*


* **Repositorio de Frontend Web Application:**  *Próximamente*


* **Repositorio del Informe del Proyecto (Project Report):**  <https://github.com/dymbia-opensource/sumaqAgro-report>


---

#### 2. Estrategia de Ramificación - GitFlow Workflow

El equipo ha adoptado **GitFlow** como modelo y flujo de trabajo estructurado para la gestión de ramas (*branches*). Este enfoque garantiza la separación entre el código estable listo para producción y el desarrollo activo de nuevas funcionalidades.

#### Ramas Principales (*Main Branches*)
1. `main` **(Producción):**  
   Contiene exclusivamente código de producción estable y libre de errores. Cada confirmación en esta rama representa un despliegue oficial (*release*) firmado con una etiqueta de versión semántica (*tag*).
2. `develop` **(Integración / Staging):**  
   Sirve como la rama principal de integración continua. Agrupa los avances terminados y revisados de las distintas funcionalidades antes de ser empaquetados para una nueva versión de producción.

#### Ramas de Soporte (*Supporting Branches*)
* **Ramas de Funcionalidad (`feature/*`):**  
  Se crean exclusivamente a partir de `develop` para construir un módulo, historia de usuario o componente específico. Una vez completada y revisada la funcionalidad, se integra de regreso a `develop` mediante un *Pull Request*.
* **Ramas de Preparación de Lanzamiento (`release/*`):**  
  Se derivan de `develop` cuando las historias de un Sprint están listas para producción. Permiten realizar ajustes menores de configuración, documentación y pruebas finales sin congelar el desarrollo activo en `develop`. Al finalizar, se fusiona hacia `main` y `develop`.
* **Ramas de Corrección Urgente (`hotfix/*`):**  
  Se crean directamente a partir de `main` para solucionar fallos críticos detectados en el entorno de producción en vivo. Una vez corregido el problema, la rama se integra tanto a `main` como a `develop` para mantener la sincronización.

---

#### 3. Convenciones para el Nombrado de Ramas

Para mantener una nomenclatura consistente y trazable entre los tableros de gestión y los repositorios de GitHub, se han definido las siguientes reglas estandarizadas:

* **Feature branches:** `feature/<numero-tarea>-<descripcion-corta>`  
  *Ejemplo:* `feature/10-satellite-ndvi-map`
* **Release branches:** `release/v<version-semantica>`  
  *Ejemplo:* `release/v1.0.0`
* **Hotfix branches:** `hotfix/<numero-incidencia>-<descripcion-corta>`  
  *Ejemplo:* `hotfix/401-jwt-expired-token`

---

#### 4. Versionado Semántico (Semantic Versioning 2.0.0)

Para el etiquetado (*tagging*) de lanzamientos oficiales en la rama `main`, el proyecto adopta la norma **Semantic Versioning 2.0.0**, utilizando el formato estructurado **`MAJOR.MINOR.PATCH`**:

* **MAJOR (Incremento de versión mayor):** Cambios incompatibles en la API RESTful o reestructuraciones arquitectónicas mayores. *(Ejemplo: `v1.0.0` → `v2.0.0`)*
* **MINOR (Incremento de versión menor):** Adición de nuevas historias de usuario o módulos funcionales compatibles con las versiones anteriores. *(Ejemplo: `v1.0.0` → `v1.1.0`)*
* **PATCH (Incremento de parche):** Correcciones de errores (*bug fixes*) o parches de seguridad menores retrocompatibles. *(Ejemplo: `v1.0.1` → `v1.0.2`)*

---

#### 5. Estándar de Mensajes de Commit - Conventional Commits

El equipo aplica estrictamente la especificación **Conventional Commits** para la redacción de mensajes de confirmación de cambios (*commits*). La sintaxis adoptada sigue la estructura:

`tipo(alcance): descripción corta en presente e imperativo`

#### Tipos de Commits Permitidos (`type`):
* `feat`: Nueva funcionalidad implementada para el usuario final.
* `fix`: Corrección de un fallo o error en el código.
* `docs`: Modificaciones exclusivas en documentación (archivos Markdown, comentarios, Swagger).
* `style`: Cambios de formato, identación o reglas de estilo CSS/HTML sin alterar la lógica.
* `refactor`: Reestructuración de código que no corrige errores ni añade características.
* `test`: Adición o corrección de pruebas unitarias o de integración.
* `chore`: Tareas de mantenimiento, actualización de dependencias o scripts de compilación.


### 5.1.3. Source Code Style Guide & Conventions

Para mantener un código fuente legible, mantenible, uniforme y alineado con los estándares internacionales de ingeniería de software, el equipo de desarrollo ha adoptado guías oficiales de estilo y convenciones de codificación para cada lenguaje y tecnología utilizada en la solución **SumaqAgro** (HTML5, CSS3, JavaScript, TypeScript, Angular, Java y Spring Boot), así como las especificaciones de comportamiento en Gherkin.

#### Regla General de Nomenclatura en Inglés
En cumplimiento estricto de las normas del proyecto y los estándares globales de software, **todas las identificaciones de elementos de código** (nombres de archivos, clases, interfaces, métodos, funciones, variables, constantes, parámetros, llaves de objetos JSON, rutas de endpoints REST y comentarios técnicos) **se redactan obligatoriamente en idioma inglés**. Los textos explicativos y la documentación del informe se mantienen en español.

A continuación, se detallan las guías de estilo adoptadas y sus reglas específicas:

---

#### 1. Guía de Estilo para HTML5, CSS3 / SASS y JavaScript (Landing Page & Web App)

#### Normas de Referencia
Se adoptan la **HTML Style Guide and Coding Conventions**, la **Google HTML/CSS Style Guide** y la **Google JavaScript Style Guide** (ES6+).

#### Convenciones HTML5
* **Etiquetas y Atributos:** Todas las etiquetas, elementos y atributos HTML deben escribirse estrictamente en minúsculas (`lowercase`).  
  *Ejemplo correcto:* `<input type="email" id="user-email" class="form-control" name="userEmail" />`
* **HTML5 Semántico:** Es obligatorio el uso de etiquetas semánticas (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`) en lugar de contenedores genéricos `<div>` para estructurar la maquetación, garantizando la accesibilidad y optimización SEO.
* **Comillas en Atributos:** Todos los valores de los atributos deben delimitarse mediante comillas dobles (`"`).
* **Accesibilidad (WCAG 2.1):** Todas las imágenes y elementos multimedia deben incluir obligatoriamente el atributo `alt` declarativo en inglés (ej. `alt="Satellite NDVI spectral map"`).
* **Indentación:** Se establece una indentación consistente de 2 espacios por cada nivel jerárquico de anidamiento HTML, evitando el uso de tabuladores.

#### Convenciones CSS3 / SASS
* **Nomenclatura BEM (Block Element Modifier):** Para la organización de clases CSS y evitar colisiones de estilos, se aplica la convención BEM con identificadores en inglés:
  * `Block`: Representa la entidad principal independiente (ej. `.card`, `.navbar`).
  * `Element`: Componente dependiente del bloque (ej. `.card__title`, `.navbar__item`).
  * `Modifier`: Variante de estado o apariencia (ej. `.card__button--accent`, `.navbar__link--active`).
* **Propiedades CSS Ordenadas:** Las declaraciones dentro de una regla CSS deben ordenarse siguiendo la estructura:
  1. Posicionamiento (`position`, `top`, `z-index`).
  2. Modelo de Caja (`display`, `flex`, `grid`, `width`, `padding`, `margin`).
  3. Tipografía (`font-family`, `font-size`, `color`, `text-align`).
  4. Visuales y Efectos (`background-color`, `border`, `box-shadow`, `opacity`).
* **Uso de Variables:** Se centralizan los colores corporativos, tipografías y espaciados mediante variables CSS/SASS (`:root` o `_variables.scss`), prohibiendo el uso de colores en formato hexadecimal directamente en las hojas de estilo de los componentes.

#### Convenciones JavaScript (Vanilla JS para scripts dinámicos en la Landing Page)
* **Variables y Funciones:** Se redactan en `camelCase` e idioma inglés. Se exige el uso de `const` para valores inmutables y `let` para variables mutables, quedando estrictamente prohibido el uso de `var`.
* **Manipulación de DOM:** Se promueve el uso de métodos modernos de la API DOM (`document.querySelector`, `addEventListener`) con nombres de handlers descriptivos en inglés (ej. `handleLanguageToggle`, `initHeroSlider`).

---

#### 2. Guía de Estilo para TypeScript y Angular Framework (Frontend Web Application)

#### Normas de Referencia
Se adopta la **Official Angular Coding Style Guide** en conjunto con la **Google TypeScript Style Guide**.

#### Convenciones para el Nombrado de Archivos
Todos los nombres de archivos en el proyecto Angular deben utilizar `kebab-case` en inglés y especificar el tipo de artefacto como sufijo antes de la extensión:
* **Componentes:** `name.component.ts` *(Ejemplo: `parcel-monitoring.component.ts`)*
* **Servicios:** `name.service.ts` *(Ejemplo: `satellite-data.service.ts`)*
* **Modelos / Interfaces:** `name.model.ts` *(Ejemplo: `crop-evaluation.model.ts`)*
* **Módulos / Rutas:** `name.routes.ts` *(Ejemplo: `app.routes.ts`)*

#### Convenciones de Nombres en Código
* **Clases, Interfaces y Decoradores:** Se redactan en `PascalCase` e inglés.  
  *Ejemplo:* `export class ParcelDetailComponent implements OnInit`
* **Variables, Métodos y Propiedades:** Se redactan en `camelCase` e inglés.  
  *Ejemplo:* `currentNdviScore: number = 0.78;`
* **Constantes Globales:** Se redactan en `UPPER_SNAKE_CASE` e inglés.  
  *Ejemplo:* `export const DEFAULT_LANGUAGE = 'en';`

#### Reglas de Calidad TypeScript
* **Tipado Estricto (Strict Mode):** Se habilita la propiedad `"strict": true` en el archivo `tsconfig.json`. Queda expresamente prohibido el uso del tipo implícito o explícito `any`; todo dato debe contar con un tipo explícito o una interfaz bien definida.
* **Inyección de Dependencias:** Se promueve el uso de la función `inject()` de Angular en lugar de la inyección por constructor para mantener la concisión.
* **Manejo de Reactividad (RxJS):** La desuscripción de `Observables` debe manejarse mediante la tubería `async` en las plantillas HTML o mediante el operador `takeUntilDestroyed()` para prevenir fugas de memoria (*memory leaks*).

---

#### 3. Guía de Estilo para Java 27 y Spring Boot (Backend RESTful API)

#### Normas de Referencia
Se adopta la **Google Java Style Guide** complementada con las convenciones oficiales del **Spring Boot Features / Standards**.

#### Estructura de Paquetes
La estructura del paquete base sigue la nomenclatura de dominio inverso en minúsculas y sin guiones, con identificadores en inglés:  
`com.dymbia.sumaqagro.<bounded-context>.<layer>`

*Ejemplo de capas:*
* `com.dymbia.sumaqagro.monitoring.domain.model`
* `com.dymbia.sumaqagro.monitoring.infrastructure.persistence`
* `com.dymbia.sumaqagro.monitoring.interfaces.rest`

#### Convenciones de Nombres
* **Clases e Interfaces:** Se redactan en `PascalCase` e inglés utilizando sustantivos claros y descriptivos.  
  *Ejemplos:* `CropParcel`, `ParcelRepository`, `CalculateBreakEvenUseCase`.
* **Métodos y Variables de Instancia:** Se redactan en `camelCase` e inglés utilizando verbos o frases verbales para los métodos.  
  *Ejemplos:* `calculateNdviAverage()`, `totalCostPerHectare`.
* **Constantes:** Se definen como `public static final` y se redactan en `UPPER_SNAKE_CASE` e inglés.  
  *Ejemplo:* `public static final int MAX_PARCEL_HECTARES = 500;`

#### Estándares de Ingeniería Backend y REST API
* **Formato de Código:** Indentación obligatoria de 4 espacios (configurada en IntelliJ IDEA). No se permiten comodines (`*`) en las sentencias `import` (ej. importar `java.util.List` explícitamente en lugar de `java.util.*`).
* **Uso de DTOs (Data Transfer Objects):** La capa REST no debe exponer directamente entidades `@Entity` de JPA. Se exige el uso de patrones DTO (`Record` en Java 27) para las peticiones (`RequestDTO`) y respuestas (`ResponseDTO`).
* **Anotaciones Lombok:** Se requiere el uso de `@Getter`, `@Setter`, `@Builder` y `@RequiredArgsConstructor` para reducir la verbosidad de métodos accesores y constructores.
* **Diseño de Endpoints RESTful:**
  * URIs en minúsculas, plurales, en idioma inglés y versionadas: `/api/v1/parcels`, `/api/v1/certificates`.
  * Verbos HTTP adecuados: `GET` (lectura), `POST` (creación), `PUT` (actualización completa), `DELETE` (eliminación).
* **Manejo Global de Excepciones:** Se implementa la anotación `@RestControllerAdvice` para capturar excepciones de negocio y retornar respuestas estructuradas bajo el estándar RFC 7807 (*Problem Details for HTTP APIs*) con el código de estado HTTP correspondiente.

---

#### 4. Convenciones Gherkin para Especificaciones Legibles (BDD Acceptance Criteria)

#### Norma de Referencia
Se adopta la convención **Gherkin Conventions for Readable Specifications** para la especificación de los Criterios de Aceptación de las Historias de Usuario bajo el enfoque BDD (*Behavior-Driven Development*).

#### Reglas de Redacción de Escenarios
* **Estructura Declarativa:** Los escenarios deben redactarse con una sintaxis orientada al comportamiento del usuario (*behavior-driven*) y no a los detalles técnicos de la interfaz gráfica (evitar expresiones como "hacer clic en el botón X").
* **Palabras Clave Estándar:** Cada escenario debe articularse estrictamente con los conectores BDD en español:
  * **`Dado que` (`Given`):** Establece las precondiciones y el contexto inicial del sistema.
  * **`Cuando` (`When`):** Describe la acción o evento desencadenante ejecutado por el actor.
  * **`Entonces` (`Then`):** Especifica el resultado esperado, la respuesta del sistema o el cambio de estado observable.
* **Atomicidad y Claridad:** Cada escenario debe probar una única regla de negocio o flujo alternativo (un escenario por cada caso de éxito o fallo principal).

---

### 5.1.4. Software Deployment Configuration

En esta sección se especifica la arquitectura y los procedimientos de despliegue continuo (*Continuous Deployment - CD*) e integración desde GitHub para los productos digitales que integran la solución **SumaqAgro**.



#### 5.1.4.1\. Landing Page — Cloudflare Pages

El Landing Page funciona como el portal público de presentación e ingreso a la solución. Su código fuente es un sitio web estático responsivo alojado en el repositorio público de GitHub y publicado en entorno de producción mediante la plataforma **Cloudflare Pages** (contando con **GitHub Pages** como entorno de respaldo y redundancia).

#### Guía Paso a Paso del Despliegue

##### Paso 1: Acceso al panel de administración de Workers & Pages

Se ingresa a la consola de administración de Cloudflare en la sección *Workers & Pages*, donde se visualiza el panel principal de control del proyecto, junto con las métricas de solicitudes y estado del servicio.

![Paso 1](assets/img/chapter-5/deployment-configuration/step-1.png)

##### Paso 2: Inicio del asistente de creación de aplicación

En la cabecera superior del panel de *Workers & Pages*, se selecciona el botón principal **"Create application"** para iniciar el flujo de aprovisionamiento de un nuevo sitio o servicio estático en la nube.

![Paso 2](assets/img/chapter-5/deployment-configuration/step-2.png)

##### Paso 3: Selección del método de integración con repositorio (GitHub)

Dentro de la pantalla de opciones *Make something new*, se elige el método **"Continue with GitHub"**. Esto permite establecer una conexión directa mediante *webhooks* con el repositorio de control de versiones para habilitar la compilación e integración continua (CI/CD).

![Paso 3](assets/img/chapter-5/deployment-configuration/step-3.png)

##### Paso 4: Autenticación y autorización de la organización en GitHub

Se autoriza a la plataforma Cloudflare Pages para acceder a la organización pública de GitHub, otorgando permisos de lectura sobre el código fuente para sincronizar las confirmaciones de cambios (*commits*).

![Paso 4](assets/img/chapter-5/deployment-configuration/step-4.png)

##### Paso 5: Selección del repositorio del Landing Page

En el listado de repositorios vinculados de la organización, se selecciona el proyecto correspondiente al sitio estático: `sumaqAgro-landing-page`. Se confirma la elección presionando el botón **"Begin setup"**.

![Paso 5](assets/img/chapter-5/deployment-configuration/step-5.png)

##### Paso 6: Configuración de parámetros de build y rama de producción

Se configuran los ajustes fundamentales del despliegue:

* **Project name:** `sumaqagro-landing-page`
* **Production branch:** `main` *(rama protegida de producción bajo GitFlow)*
* **Framework preset:** `None` / `Static HTML`
* **Build command:** *(Vacío para sitio estático directo)*
* **Build output directory:** `/` *(directorio raíz)*

Se finaliza la configuración haciendo clic en **"Save and Deploy"**.

![Paso 6](assets/img/chapter-5/deployment-configuration/step-6.png)

##### Paso 7: Ejecución del pipeline de compilación y distribución Edge

Cloudflare Pages inicia automáticamente el pipeline de entrega continua: clona el código fuente desde GitHub, valida la estructura de archivos estáticos (HTML/CSS/JS/Assets) y distribuye los artefactos en los más de 300 centros de datos de su red Edge global.

![Paso 7](assets/img/chapter-5/deployment-configuration/step-7.png)

##### Paso 8: Confirmación de despliegue exitoso y dominio público HTTPS

Finalmente, se completa el proceso de publicación en producción de forma satisfactoria. Cloudflare genera la URL pública de acceso (`sumaqagro-landing-page.pages.dev`) con certificado SSL/TLS de encriptación automático, forzando la navegación segura mediante `HTTPS://`.

![Paso 8](assets/img/chapter-5/deployment-configuration/step-8.png)

* **URL Oficial de Producción:** [https://sumaqagro-landing-page.pages.dev](https://sumaqagro-landing-page.pages.dev)

#### 5.1.4.2\. Web Application y servicios REST - Firebase Hosting y Railway

Para la TB2, el equipo mantuvo el Website en Cloudflare Pages y publicó la compilación de Angular en **Firebase Hosting**. El backend en Spring Boot y la base de datos **MySQL** se alojaron como servicios del mismo proyecto en **Railway**. AWS fue el entorno previsto al inicio del sprint. La evidencia del entorno utilizado para la entrega se presenta en la sección 5.2.4.7.

| Componente | Servicio para TB2 | Configuración |
| --- | --- | --- |
| Web Application | **Firebase Hosting** | Publica la compilación de Angular desde `dist/sumaqAgro-appweb/browser`. La configuración de Hosting reescribe las rutas de la aplicación a `index.html`. La compilación de producción apunta a la API de Railway por HTTPS. |
| RESTful Web Services | **Railway** | Ejecuta SumaqAgro Platform en Spring Boot y expone la API por HTTPS. La URL pública se usa como servidor en la documentación OpenAPI. |
| Base de datos | **MySQL en Railway** | Persiste los datos que administra el backend. Spring Boot establece la conexión JDBC mediante los parámetros configurados en el entorno del servicio. |

## 5.2. Landing Page, Services & Applications Implementation

En esta sección se detalla el proceso de planificación, desarrollo, pruebas, documentación, despliegue y colaboración en equipo para los productos digitales de la plataforma **SumaqAgro**, organizados modularmente por Sprints.

### 5.2.1. Sprint 1

El **Sprint 1** constituye la primera iteración de desarrollo del proyecto, teniendo como objetivo central la construcción, maquetación, optimización y despliegue en entorno de producción de la primera versión del **Landing Page** de **SumaqAgro**, sirviendo como portal público de presentación e ingreso a la solución.
#### 5.2.1.1. Sprint Planning 1

En esta sección se especifican los aspectos principales de la reunión de planificación del **Sprint 1** (*Sprint Planning Meeting*) realizada por el equipo de la startup **Dymbia** para la plataforma **SumaqAgro**. El objetivo central de esta primera iteración es la maquetación, desarrollo, internacionalización y despliegue en entorno de producción de la primera versión del **Landing Page** de SumaqAgro en **Cloudflare Pages**.

| Sprint # | Sprint 1                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| :--- |:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Sprint Planning Background** |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Date | 2026-09-02                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Time | 11:30 AM                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Location | Discord                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Prepared By | Tejada Pumacayo, Yamil Jared                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Attendees (to planning meeting) | Tejada Pumacayo, Yamil Jared / Duarte Ruffner, Drago Derick / Sanca Condori, Miguel / Solorzano Sullca, Benjamin / Vargas Enriquez, Jose Carlos                                                                                                                                                                                                                                                                                                                                                                                                            |
| Sprint 0 Review Summary | N/A (Primer Sprint de implementación del proyecto. No existen iteraciones ni entregables previos).                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Sprint 0 Retrospective Summary | N/A (Primer Sprint de implementación del proyecto. No existen retrospectivas previas).                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| **Sprint Goal & User Stories** |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Sprint 1 Goal | Our focus is on delivering an accessible, responsive, and deployed Landing Page for SumaqAgro to present our value proposition, subscription plans, team profiles, and legal policies to Peruvian agricultural producers and cooperative managers. We believe it delivers brand clarity, trust, and early user interest to our target audience. This will be confirmed when visitors can smoothly navigate all portal sections, select language preferences (Spanish/English), view our product solutions, and access the live portal on Cloudflare Pages. |
| Sprint 1 Velocity | 16 Story Points                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Sum of Story Points | 16 Story Points|

#### 5.2.1.2. Aspect Leaders and Collaborators

En esta sección se presenta el artefacto **Leadership-and-Collaboration Matrix (LACX)** de acuerdo con las especificaciones de la metodología del curso y la rúbrica del proyecto para el **Sprint 1**.

El objetivo de esta matriz es brindar mayor claridad, responsabilidad directa y efectividad en la comunicación interna del equipo de la startup **Dymbia** durante el desarrollo del **Landing Page** de la solución **SumaqAgro**. En este Sprint 1, los aspectos considerados corresponden a los subconjuntos del alcance funcional y técnico necesarios para la maquetación, internacionalización, estilizado, estructuración de contenido y despliegue automatizado del portal estático.

Bajo este modelo, cada integrante del equipo asume el rol de **Aspect Leader (L)** sobre un aspecto técnico o funcional específico, siendo responsable de coordinar la calidad, arquitectura y cumplimiento del componente, mientras actúa como **Collaborator (C)** en los demás aspectos desarrollados por sus compañeros.

---

##### Leadership-and-Collaboration Matrix (LACX) — Sprint 1

| Team Member (Last Name, First Name) | GitHub Username | Aspect 1: Semántica HTML5 & SEO (US-01, US-04) | Aspect 2: Módulos & Políticas Legales (US-06, US-09) | Aspect 3: Internacionalización i18n & JS (US-03, US-08) | Aspect 4: Componentes UI & CSS3/SASS (US-01, US-07) | Aspect 5: Despliegue CI/CD Cloudflare (US-02, Deploy) |
| :--- |:---------------:|:----------------------------------------------:| :---: | :---: |:---------------------------------------------------:|:-----------------------------------------------------:|
| **Duarte Ruffner, Drago Derick** |   `Drago0724`   |                     **C**                      | **C** | **C** |                        **L**                        |                         **C**                         |
| **Sanca Condori, Miguel** |  `MiguelSanca`  |                     **C**                      | **L** | **C** |                        **C**                        |                         **C**                         |
| **Solorzano Sullca, Benjamin** |   `benjass2`    |                     **C**                      | **C** | **L** |                        **C**                        |                         **C**                         |
| **Vargas Enriquez, Jose Carlos** | `JoseAngelKyo`  |                     **C**                      | **C** | **C** |                        **C**                        |                         **L**                         |
| **Tejada Pumacayo, Yamil Jared** |  `YamilTejada`  |                     **L**                      | **C** | **C** |                        **C**                        |                         **C**                         |

*Leyenda: **L** = Leader (Líder del Aspecto Técnico) | **C** = Collaborator (Colaborador en el Desarrollo)*


#### 5.2.1.3. Sprint Backlog 1

En esta sección se detalla el **Sprint Backlog** correspondiente al **Sprint 1**. El objetivo principal de esta iteración fue la maquetación, desarrollo, internacionalización y despliegue del Landing Page de SumaqAgro. A continuación, se presenta la evidencia del tablero de control utilizado para el seguimiento de las historias de usuario y tareas técnicas durante el sprint.

**Tablero de Control del Sprint (Jira Software):**

![Enlace al tablero de Jira de Dymbia](assets/img/chapter-5/sprint-1/sprint-11.png)
![Enlace al tablero de Jira de Dymbia](assets/img/chapter-5/sprint-1/sprint-1.png)


**URL Público del Tablero:**
[https://sumaq-agro.atlassian.net/…/boards/2/backlog…](https://sumaq-agro.atlassian.net/jira/software/c/projects/DSB/boards/2/backlog?epics=visible)

##### Tabla de Descomposición de Historias de Usuario y Tareas Técnicas (Sprint Backlog 1)

| User Story ID | User Story Title | Task ID | Task Title                                    | Task Description                                                                                                           | Estimation (Hours) | Assigned To | Status |
| :---: | :--- | :---: |:----------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------| :---: | :--- | :---: |
| **US-01** | Presentación de la propuesta de valor | **TSK-01** | Maquetación HTML5 de la Hero Section          | Crear la estructura semántica `<header>` y `<main>` con los titulares principales de propuesta de valor.                   | 4 h | Tejada Pumacayo, Yamil Jared | **Done** |
| **US-01** | Presentación de la propuesta de valor | **TSK-02** | Estilizado CSS3/SASS de botones CTA           | Diseñar e implementar los estilos responsivos BEM para los botones de llamada a la acción hacia registro.                  | 4 h | Duarte Ruffner, Drago Derick | **Done** |
| **US-01** | Presentación de la propuesta de valor | **TSK-03** | Optimización de assets visuales               | Comprimir y adaptar a formato WebP las imágenes de fondo y elementos gráficos de la Hero Section para mejorar rendimiento. | 2 h | Tejada Pumacayo, Yamil Jared | **Done** |
| **US-02** | Navegación por secciones del sitio | **TSK-04** | Menú de navegación responsivo                 | Implementar la barra de navegación fija `<nav>` y el menú hamburguesa adaptativo para dispositivos móviles.                | 4 h | Vargas Enriquez, Jose Carlos | **Done** |
| **US-02** | Navegación por secciones del sitio | **TSK-05** | Desplazamiento suave (Smooth Scroll)          | Programar en JavaScript vanilla la navegación fluida con desplazamiento suave hacia las anclas de cada sección.            | 3 h | Vargas Enriquez, Jose Carlos | **Done** |
| **US-03** | Selección e intercambio de idioma | **TSK-06** | Diccionarios i18n JSON                        | Crear los archivos `es.json` y `en.json` con las claves de traducción para todos los textos del portal.                    | 4 h | Solorzano Sullca, Benjamin | **Done** |
| **US-03** | Selección e intercambio de idioma | **TSK-07** | Lógica JS de alternancia de idioma            | Desarrollar el selector dinámico de idioma y almacenar la preferencia del usuario en el `localStorage`.                    | 4 h | Solorzano Sullca, Benjamin | **Done** |
| **US-04** | Presentación de la startup y equipo fundador | **TSK-08** | Sección "About Us" y tarjetas de equipo       | Maquetar la sección institucional con las tarjetas de presentación de los 5 fundadores de la startup Dymbia.               | 4 h | Tejada Pumacayo, Yamil Jared | **Done** |
| **US-04** | Presentación de la startup y equipo fundador | **TSK-09** | Enlaces sociales e iconografía                | Integrar hipervínculos hacia perfiles profesionales (LinkedIn, GitHub) y optimizar avatares gráficos.                      | 3 h | Tejada Pumacayo, Yamil Jared | **Done** |
| **US-06** | Consulta de módulos y soluciones tecnológicas | **TSK-10** | Grid responsivo de soluciones                 | Estructurar el catálogo de los 4 módulos funcionales principales (Satélites, Costos, Calidad, Prescripciones).             | 5 h | Sanca Condori, Miguel | **Done** |
| **US-06** | Consulta de módulos y soluciones tecnológicas | **TSK-11** | Iconografía SVG y valor agronómico            | Insertar íconos vectoriales SVG y redactar las fichas técnicas del beneficio agronómico de cada solución.                  | 3 h | Sanca Condori, Miguel | **Done** |
| **US-07** | Consulta de planes de suscripción y facturación | **TSK-12** | Tabla comparativa de precios                  | Diseñar e implementar la tabla de planes comerciales (Semilla, Cooperativa Pro, Asesor Técnico).                           | 6 h | Duarte Ruffner, Drago Derick | **Done** |
| **US-07** | Consulta de planes de suscripción y facturación | **TSK-13** | Destacado de plan y captura de leads          | Maquetar la tarjeta destacada del plan recomendado y configurar el formulario de contacto para clientes.                   | 4 h | Duarte Ruffner, Drago Derick | **Done** |
| **US-08** | Visualización de métricas de impacto y testimonios | **TSK-14** | Contadores de impacto dinámicos               | Diseñar la sección de métricas proyectadas (hectáreas monitoreadas, retención MAU y reducción de mermas).                  | 4 h | Solorzano Sullca, Benjamin | **Done** |
| **US-08** | Visualización de métricas de impacto y testimonios | **TSK-15** | Testimonios agrícolas                         | Implementar el componente interactivo de testimonios de productores y líderes de cooperativas.                             | 4 h | Solorzano Sullca, Benjamin | **Done** |
| **US-09** | Consulta de términos de servicio y políticas legales | **TSK-16** | Maquetación de Términos de Servicio           | Estructurar la vista legal detallando las cláusulas de uso de la plataforma vinculadas desde el pie de página (Footer).    | 3 h | Sanca Condori, Miguel | **Done** |
| **US-09** | Consulta de términos de servicio y políticas legales | **TSK-17** | Política de Privacidad y Tratamiento de Datos | Maquetar el documento legal específico sobre la confidencialidad y protección de datos agrícolas.                          | 2 h | Sanca Condori, Miguel | **Done** |
| **US-09** | Consulta de términos de servicio y políticas legales | **TSK-18** | Banner interactivo de Cookies                 | Implementar una página de consentimiento de cookies para cumplir con los estándares de navegación.                         | 2 h | Sanca Condori, Miguel | **Done** |


#### 5.2.1.4. Development Evidence for Sprint Review

En esta sección se explican y presentan los avances en la implementación con relación a los productos de la solución según el alcance del **Sprint 1**. Durante esta iteración, el esfuerzo del equipo Dymbia se centró exclusivamente en el desarrollo de la interfaz web estática y el despliegue a producción del **Landing Page** de SumaqAgro.

Para garantizar la trazabilidad y la calidad del código, el equipo ha seguido un flujo de trabajo colaborativo basado en **GitFlow**, empleando ramas `feature/*` para el desarrollo de cada historia de usuario y consolidando las entregas hacia la rama `develop` y finalmente a `main`. Asimismo, todos los registros de control de versiones cumplen estrictamente con el estándar **Conventional Commits** y han sido documentados en inglés.

A continuación, se detalla la evidencia de los commits integrados en el repositorio correspondiente a la Landing Page durante el Sprint 1:

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Dymbia/sumaqagro-landing` | `feature/us-02-site-navigation` | `16753b7` | `chore(repo): initialize landing page repository` | `---` | 14/09/2026 |
| `Dymbia/sumaqagro-landing` | `feature/us-02-site-navigation` | `0ab8382` | `feat(us-02): implement header navigation markup and layout styling` | `---` | 15/09/2026 |
| `Dymbia/sumaqagro-landing` | `feature/landing-skeleton` | `8e9b238` | `feat(landing): update navigation header and add content sections` | `---` | 18/09/2026 |
| `Dymbia/sumaqagro-landing` | `feature/assets-images` | `ec2e8e7` | `feat(images): add landing page images and media resources` | `---` | 18/09/2026 |
| `Dymbia/sumaqagro-landing` | `feature/assets-icons` | `a0033bb` | `feat(icons): add various SVG icons for navigation and UI elements` | `---` | 18/09/2026 |
| `Dymbia/sumaqagro-landing` | `feature/legal-pages` | `5e66c8e` | `feat(terms): add terms of service and conditions page` | `---` | 18/09/2026 |
| `Dymbia/sumaqagro-landing` | `feature/legal-pages` | `4b4a947` | `feat(privacy): add privacy policy and data compliance page` | `---` | 18/09/2026 |
| `Dymbia/sumaqagro-landing` | `feature/legal-pages` | `5a250cd` | `feat(cookies): add cookie policy and preference settings page` | `---` | 19/09/2026 |
| `Dymbia/sumaqagro-landing` | `feature/update-team-info` | `c1cd51a` | `feat(team): update team member details and images` | `---` | 19/09/2026 |
| `Dymbia/sumaqagro-landing` | `feature/i18n-interactivity` | `1907e04` | `feat(i18n): add Spanish translation dictionary` | `---` | 19/09/2026 |
| `Dymbia/sumaqagro-landing` | `feature/i18n-interactivity` | `b1baced` | `feat(i18n): add English translation dictionary` | `---` | 19/09/2026 |
| `Dymbia/sumaqagro-landing` | `feature/i18n-interactivity` | `c795b6d` | `feat(i18n): implement language switching and persistence` | `---` | 19/09/2026 |
| `Dymbia/sumaqagro-landing` | `feature/i18n-interactivity` | `e397a88` | `feat(i18n): add language toggle interaction` | `---` | 19/09/2026 |
| `Dymbia/sumaqagro-landing` | `feature/i18n-interactivity` | `caafd1e` | `feat(pricing): implement billing period switch` | `---` | 19/09/2026 |
| `Dymbia/sumaqagro-landing` | `feature/landing-styles` | `a4f0ef3` | `refactor(styles): remove unused header and navigation styles` | `---` | 19/09/2026 |
| `Dymbia/sumaqagro-landing` | `feature/landing-styles` | `8f70567` | `feat(styles): add new header, navigation, hero, about, and team styles` | `---` | 19/09/2026 |
| `Dymbia/sumaqagro-landing` | `feature/landing-styles` | `80f233e` | `feat(styles): add audience and solutions sections with responsive grid layouts` | `---` | 19/09/2026 |
| `Dymbia/sumaqagro-landing` | `feature/landing-styles` | `f8091bc` | `feat(styles): add pricing and impact sections` | `---` | 19/09/2026 |
| `Dymbia/sumaqagro-landing` | `feature/landing-styles` | `98a05ac` | `feat(styles): add testimonials, CTA, footer, and responsive design` | `---` | 19/09/2026 |
| `Dymbia/sumaqagro-landing` | `feature/landing-styles` | `9dcf91f` | `feat(styles): add billing toggle switcher and legal header styles` | `---` | 19/09/2026 |
| `Dymbia/sumaqagro-landing` | `feature/update-team-info` | `8c80a65` | `feat(team): update team member names and change language to Spanish` | `---` | 19/09/2026 |
| `Dymbia/sumaqagro-landing` | `feature/update-footer-and-photo` | `5bb1380` | `style(footer): update footer colors` | `---` | 19/09/2026 |
| `Dymbia/sumaqagro-landing` | `feature/update-footer-and-photo` | `b4749ab` | `feat(branding): add favicon to landing page` | `---` | 19/09/2026 |
| `Dymbia/sumaqagro-landing` | `feature/update-footer-and-photo` | `083f106` | `feat(landing): update head element with seo meta tags and og properties` | `---` | 19/09/2026 |
| `Dymbia/sumaqagro-landing` | `feature/update-footer-and-photo` | `99d7b88` | `fix(i18n): fix pricing period translation logic and sync with billing toggle` | `---` | 19/09/2026 |
| `Dymbia/sumaqagro-landing` | `release/v1.0.0` | `f9fb74d` | `Merge branch 'release/v1.0.0' into main` | `---` | 19/09/2026 |



#### 5.2.1.5. Execution Evidence for Sprint Review

En esta sección se presenta la evidencia visual y funcional de los productos de software desarrollados y desplegados durante el **Sprint 1**. El equipo Dymbia logró construir exitosamente la primera versión del **Landing Page** de SumaqAgro, cumpliendo con los criterios de aceptación establecidos, aplicando un diseño responsivo adaptable a múltiples dispositivos (Desktop y Mobile), e integrando soporte de internacionalización (i18n) para los idiomas español e inglés.

A continuación, se adjuntan las capturas de pantalla de las vistas principales implementadas, demostrando la alta fidelidad de la interfaz construida respecto a los *mock-ups* originales definidos en la etapa de diseño:

**Evidencia Visual: Capturas de Pantalla (Desktop y Mobile)**

**Desktop View:**

![landinpage-1](assets/img/chapter-5/landing-page/landingpage-1.png)
![landinpage-2](assets/img/chapter-5/landing-page/landingpage-2.png)
![landinpage-4](assets/img/chapter-5/landing-page/landingpage-4.png)
![landinpage-5](assets/img/chapter-5/landing-page/landingpage-5.png)
![landinpage-6](assets/img/chapter-5/landing-page/landingpage-6.png)
![landinpage-7](assets/img/chapter-5/landing-page/landingpage-7.png)
![landinpage-8](assets/img/chapter-5/landing-page/landingpage-8.png)
![landinpage-3](assets/img/chapter-5/landing-page/landingpage-3.png)
![landinpage-9](assets/img/chapter-5/landing-page/landingpage-9.png)

**Mobile View:**

![mobile-1](assets/img/chapter-5/landing-page/mobile-1.png)
![mobile-2](assets/img/chapter-5/landing-page/mobile-2.png)
![mobile-3](assets/img/chapter-5/landing-page/mobile-3.png)
![mobile-4](assets/img/chapter-5/landing-page/mobile-4.png)
![mobile-5](assets/img/chapter-5/landing-page/mobile-5.png)
![mobile-6](assets/img/chapter-5/landing-page/mobile-6.png)
![mobile-7](assets/img/chapter-5/landing-page/mobile-7.png)
![mobile-8](assets/img/chapter-5/landing-page/mobile-8.png)
![mobile-9](assets/img/chapter-5/landing-page/mobile-9.png)


**Evidencia Funcional: Video Demostrativo de Navegación**
Para evidenciar el correcto comportamiento de los componentes interactivos, el menú de navegación fijo (*sticky navbar*), el desplazamiento suave (*smooth scroll*) hacia las anclas de las secciones y el intercambio dinámico de idioma, se ha registrado la navegación real del producto operando en su entorno de producción.

* **Vista Previa del Video:**
  ![Captura del Video Demostrativo de Navegación](assets/img/chapter-5/video-preview-landing-page.png)

* **Enlace de Reproducción (Microsoft Stream):**
  <https://goo.su/pK90M9>

---

#### 5.2.1.6. Services Documentation Evidence for Sprint Review

Durante el presente Sprint no se elaboró documentación de servicios web específicos, debido a que el alcance y los esfuerzos del equipo se concentraron de manera exclusiva en el diseño, desarrollo y despliegue continuo del Landing Page institucional.

---

#### 5.2.1.7. Software Deployment Evidence for Sprint Review

Para este sprint se realizó el despliegue de la **Landing Page**.

**1. Despliegue en Producción mediante Cloudflare Pages (Landing Pages)**

Tal como se detalló anteriormente en la sección **5.1.4. Software Deployment Configuration**, el despliegue principal de la Landing Page se ejecutó a través de **Cloudflare Pages**, garantizando una canalización de entrega continua automatizada (*Continuous Deployment*).

A través de la integración mediante *webhooks* con el repositorio en GitHub, cada actualización o *commit* verificado en la rama principal (`main`) dispara de forma automática la compilación y distribución del portal en la red global *Edge* de Cloudflare. Este proceso asegura un entorno de despliegue ágil, con alta disponibilidad y acceso inmediato bajo protocolo seguro `HTTPS`.

![Cloudflare Pages](assets/img/chapter-5/deployment-configuration/step-8.png)



**2. Despliegue mediante GitHub Pages (Landing Page)**

A pesar de que el despliegue principal se gestionó a través de Cloudflare Pages, se configuró adicionalmente el despliegue de la landing page en GitHub Pages con el propósito de contar con un entorno alternativo de respaldo y validación continua. La evidencia del proceso es la siguiente:

*   **Paso 1 (Preparación):** Se accedió a la configuración del repositorio (`Settings` > `Pages`) para establecer la fuente de publicación.

![Paso 1](assets/img/chapter-5/deployment-configuration/gitpages-1.png)

*   **Paso 2 (Configuración):** En la sección *Build and deployment*, se seleccionó la rama `main` y la carpeta raíz `/ (root)` como origen del código.

![Paso 2](assets/img/chapter-5/deployment-configuration/gitpages-2.png)

*   **Paso 3 (Publicación):** El sistema finalizó el proceso de compilación con éxito, confirmando el despliegue con el mensaje *"Your site is live"* y otorgando la URL pública.

![Paso 3](assets/img/chapter-5/deployment-configuration/gitpages-3.png)




---

##### Enlaces Oficiales del Landing Page

| Recurso / Plataforma | Descripción | Dirección / Enlace Oficial                                                                                                                                                                               |
| :--- | :--- |:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Repositorio GitHub** | Código fuente del sitio estático (HTML5, CSS3, JavaScript) | [https://dymbia-opensource.github.io/sumaqAgro-landing-page](https://dymbia-opensource.github.io/sumaqAgro-landing-page)                                                                                 |
| **Cloudflare Pages** | Portal oficial publicado y activo en producción | [https://sumaqagro-landing-page.pages.dev](https://sumaqagro-landing-page.pages.dev)                                                                                                                     |


---

#### 5.2.1.8. Team Collaboration Insights during Sprint

Durante la ejecución de este Sprint, se emplearon las analíticas de **GitHub Insights** para auditar y monitorear la dinámica colaborativa del equipo **Dymbia**. Se registró una participación equitativa y constante de todos los integrantes en sus roles asignados, destacando un enfoque ágil basado en la revisión cruzada de código. Aunque las modificaciones en la Landing Page se concentraron en ajustes menores de contenido, diseño e internacionalización, la comunicación fluida, el alineamiento en las ceremonias y la retroalimentación constructiva permitieron mantener un flujo de trabajo altamente eficiente, garantizando la integración continua y el cumplimiento oportuno de los entregables del Sprint.

![Insights](assets/img/chapter-5/sprint-1/insigths.png)

---

### 5.2.2. Sprint 2

El **Sprint 2** representa la transición de la Landing Page hacia el MVP frontend de **SumaqAgro**, implementado en **Angular 22** (Angular 18+), con **Angular Material**, **Leaflet.js**, **Angular Signals** y una API de prueba con **json-server**. Se mantiene la organización en cuatro capas: *domain/model*, *application*, *infrastructure* y *presentation*. El alcance revisado comprende consulta de parcelas e índices registrados, alertas regionales almacenadas, reportes textuales, bandeja, inspecciones y recetas consultables. 


#### 5.2.2.1. Sprint Planning 2

En esta sección se conserva la planificación original del **Sprint 2**, realizada el 2 de octubre de 2026, y se ajusta su contenido a las seis Historias de Usuario revisadas del **EPIC-06 (Salud del Cultivo)**: US-44, US-45, US-48, US-49, US-50 y US-51. 

| Sprint # | Sprint 2                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ------ |-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Sprint Planning Background** |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Date | 2026-10-02                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Time | 10:00 AM                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Location | Discord / GitHub                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Prepared By | Tejada Pumacayo, Yamil Jared                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Attendees (to planning meeting) | Tejada Pumacayo, Yamil Jared / Duarte Ruffner, Drago Derick / Sanca Condori, Miguel / Solorzano Sullca, Benjamin / Vargas Enriquez, Jose Carlos                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Sprint 1 Review Summary | Se completó y desplegó exitosamente la versión v1.0.0 del Landing Page en Cloudflare Pages (16 SP), validando la propuesta de valor, planes comerciales, perfiles de los fundadores y políticas legales.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Sprint 1 Retrospective Summary | Se identificó la necesidad de definir anticipadamente las entidades TypeScript de dominio (DDD) y los contratos mock en `json-server` para acelerar la construcción paralela de componentes Standalone en Angular.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| **Sprint Goal & User Stories** |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Sprint 2 Goal | Our focus is on enabling farmers and agricultural advisors to follow a pest incident from reporting to inspection and prescription. We believe it delivers clearer communication and a shared record of technical assistance to farmers and agricultural advisors. This will be confirmed when, using demonstration data, a farmer can submit and consult a pest report, an advisor can complete its field inspection and issue a prescription, and the farmer can consult that prescription in the application. |
| Sprint 2 Velocity | 32 Story Points                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Sum of Story Points | 32 Story Points                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |

---


#### 5.2.2.2. Aspect Leaders and Collaborators

En esta sección se presenta la matriz **Leadership-and-Collaboration Matrix (LACX)** correspondiente al **Sprint 2**, conservando la asignación de líderes y colaboradores proporcionada por el equipo y ajustando los cinco aspectos técnicos al alcance frontend revisado.

Bajo este modelo, cada integrante tiene una responsabilidad prevista como **Aspect Leader (L)** y participa como **Collaborator (C)** en los demás aspectos. La matriz representa la distribución de planificación; la contribución efectiva debe respaldarse con commits, revisiones y acuerdos del equipo.

##### Leadership-and-Collaboration Matrix (LACX) — Sprint 2

| Team Member (Last Name, First Name) | GitHub Username | Aspect 1: Domain Models & Validation (US-48, US-50, US-51) | Aspect 2: Leaflet Plot Viewer & PNG Report (US-44) | Aspect 3: Signal Store & Fake REST API Integration (US-45, US-49) | Aspect 4: Reports, Inspections & Prescription Forms UI (US-48, US-50, US-51) | Aspect 5: i18n & Angular Standalone Routing (US-44, US-45, US-49) |
| ------ |---------------| ------ | ------ | ------ | ------ | ------ |
| **Duarte Ruffner, Drago Derick** | `Drago0724`     | **L** | **C** | **C** | **C** | **C** |
| **Sanca Condori, Miguel** | `MiguelSanca`   | **C** | **C** | **L** | **C** | **C** |
| **Solorzano Sullca, Benjamin** | `benjass2`      | **C** | **C** | **C** | **L** | **C** |
| **Vargas Enriquez, Jose Carlos** | `JoseAngelKyo`  | **C** | **C** | **C** | **C** | **L** |
| **Tejada Pumacayo, Yamil Jared** | `YamilTejada`   | **C** | **L** | **C** | **C** | **C** |

***Leyenda: L = Leader (Líder del Aspecto Técnico) | C = Collaborator (Colaborador en el Desarrollo)***

---


#### 5.2.2.3. Sprint Backlog 2

En esta sección se detalla la descomposición técnica de las seis historias revisadas del **EPIC-06** en **23 tareas**. Se conservan los IDs, responsables y estimaciones del documento original: **88 horas históricas**, sujetas a revisión para el alcance ajustado. Los títulos y descripciones se actualizaron el 9 de octubre de 2026; no se presentan como acuerdos retrospectivos de la reunión original. El estado **Implementado** indica soporte existente en el código y no equivale automáticamente a **Done** ni a aceptación de la historia; **Parcial**, **Pendiente** y **Pendiente de validación** identifican el trabajo restante. Antes del cierre deben prepararse alertas demo, corregirse las relaciones de parcelas y socios y documentarse el circuito productor–ingeniero–productor. US-16 queda fuera de esta revisión.

| User Story ID | User Story Title                                          | Task ID    | Task Title                                     | Task Description                                                                                                  | Estimation (Hours) | Assigned To                  | Status   |
| ------------- | --------------------------------------------------------- | ---------- | ---------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ------------------ | ---------------------------- | -------- |
| **US-44** | Consulta geográfica de parcelas e índices NDVI y NDWI | **TSK-01** | Inicialización del visor Leaflet | Integrar Leaflet y sus tipados; inicializar y destruir el mapa en el ciclo de vida del componente. | 4 h | Tejada Pumacayo, Yamil Jared | Implementado |
| **US-44** | Consulta geográfica de parcelas e índices NDVI y NDWI | **TSK-02** | Polígono registrado y selección de parcela | Dibujar los límites existentes, ajustar el encuadre y mantener la selección compartida sin crear geometrías ficticias. | 4 h | Tejada Pumacayo, Yamil Jared | Implementado |
| **US-44** | Consulta geográfica de parcelas e índices NDVI y NDWI | **TSK-03** | Selector de índice y fondo del mapa | Alternar NDVI/NDWI para el color del contorno y Satélite híbrido/Mapa para el fondo, sin afirmar que son mapas de calor. | 4 h | Tejada Pumacayo, Yamil Jared | Implementado |
| **US-44** | Consulta geográfica de parcelas e índices NDVI y NDWI | **TSK-04** | Panel de observación y ficha PNG | Mostrar fecha, índices, área de estrés y recomendación; gestionar ausencia/error y descargar una ficha PNG solo con datos válidos. | 3 h | Tejada Pumacayo, Yamil Jared | Implementado |
| **US-45** | Consulta de alertas agroclimáticas registradas por región | **TSK-05** | Modelo de alerta agroclimática | Definir AgroclimaticAlert con región, severidad, fecha, fuente, título y descripción; validar sus datos. | 3 h | Duarte Ruffner, Drago Derick | Implementado |
| **US-45** | Consulta de alertas agroclimáticas registradas por región | **TSK-06** | Endpoint, assembler y consulta por región | Consultar agroclimatic-alerts mediante HttpClient y transformar las respuestas para la parcela seleccionada. | 3 h | Sanca Condori, Miguel | Implementado |
| **US-45** | Consulta de alertas agroclimáticas registradas por región | **TSK-07** | Tarjetas regionales y estados de consulta | Mostrar alertas con distinción de severidad y separar carga, lista vacía y fallo de consulta. | 4 h | Sanca Condori, Miguel | Implementado |
| **US-45** | Consulta de alertas agroclimáticas registradas por región | **TSK-08** | Datos y demostración de alertas regionales | Preparar alertas simuladas para regiones de parcelas demo y documentar cambio de región, lista vacía y error. | 3 h | Sanca Condori, Miguel | Pendiente |
| **US-48** | Registro de reportes textuales de plagas o enfermedades | **TSK-09** | Modelo y comando de reporte textual | Definir PestReport y RecordPestReportCommand para parcela, productor, descripción y severidad; estado inicial Pendiente. | 4 h | Duarte Ruffner, Drago Derick | Implementado |
| **US-48** | Registro de reportes textuales de plagas o enfermedades | **TSK-10** | Formulario reactivo de reporte | Seleccionar parcela propia e ingresar descripción y severidad; validar longitud mínima y bloquear envíos inválidos o repetidos. | 5 h | Solorzano Sullca, Benjamin | Implementado |
| **US-48** | Registro de reportes textuales de plagas o enfermedades | **TSK-11** | Confirmación y reinicio del formulario | Mostrar confirmación tras el POST exitoso, ofrecer acceso a la bandeja y reiniciar el estado de envío sin errores rojos residuales. | 4 h | Solorzano Sullca, Benjamin | Implementado |
| **US-48** | Registro de reportes textuales de plagas o enfermedades | **TSK-12** | Conservación de datos tras error | Conservar los campos si falla el guardado y permitir reintentar, sin anunciar persistencia offline ni sincronización automática. | 4 h | Solorzano Sullca, Benjamin | Implementado |
| **US-49** | Consulta y gestión básica de la Bandeja de Plagas | **TSK-13** | Estado reactivo y ámbito de reportes | Gestionar la bandeja con Signals y limitar registros a parcelas disponibles para la sesión demo; cancelar lecturas obsoletas. | 4 h | Sanca Condori, Miguel | Implementado |
| **US-49** | Consulta y gestión básica de la Bandeja de Plagas | **TSK-14** | Bandeja sencilla con tarjetas | Mostrar parcela, descripción, severidad y estado; ordenar por ID descendente y ofrecer navegación a reportes, inspecciones y recetas. | 4 h | Sanca Condori, Miguel | Implementado |
| **US-49** | Consulta y gestión básica de la Bandeja de Plagas | **TSK-15** | Eliminación confirmada y retroalimentación | Permitir al productor eliminar reportes propios pendientes sin visitas ni recetas; conservar registros si cancela o falla la API. | 4 h | Vargas Enriquez, Jose Carlos | Implementado |
| **US-50** | Programación y registro de inspecciones de campo | **TSK-16** | Modelo y validaciones de inspección | Definir FieldInspection con estados Programada/Completada, fecha, notas e identidad del inspector; controlar fecha y duplicados. | 3 h | Duarte Ruffner, Drago Derick | Implementado |
| **US-50** | Programación y registro de inspecciones de campo | **TSK-17** | Formulario y listado de visitas | Programar una visita con fecha y hora futuras mediante datetime-local; mostrar las visitas y acceso a la bandeja. | 4 h | Solorzano Sullca, Benjamin | Implementado |
| **US-50** | Programación y registro de inspecciones de campo | **TSK-18** | Finalización y sincronización de inspección | Guardar resultados, marcar visita Completada y reporte Inspeccionado; ofrecer reintento de sincronización si falla el segundo guardado. | 3 h | Vargas Enriquez, Jose Carlos | Implementado |
| **US-51** | Emisión y consulta de recetas agronómicas | **TSK-19** | Modelo de receta agronómica | Definir TechnicalPrescription e IssueTechnicalPrescriptionCommand con reporte, emisor, producto, instrucciones y fecha. | 4 h | Duarte Ruffner, Drago Derick | Implementado |
| **US-51** | Emisión y consulta de recetas agronómicas | **TSK-20** | Formulario y guardado de receta | Registrar producto, dosis, instrucciones y fecha válida únicamente para reportes inspeccionados y el emisor disponible en sesión. | 5 h | Solorzano Sullca, Benjamin | Implementado |
| **US-51** | Emisión y consulta de recetas agronómicas | **TSK-21** | Consulta del historial de recetas | Mostrar las recetas del ámbito disponible con producto, reporte, emisor, fecha e instrucciones y retorno a la bandeja. | 3 h | Solorzano Sullca, Benjamin | Implementado |
| **US-51** | Emisión y consulta de recetas agronómicas | **TSK-22** | Demostración integrada de asistencia técnica | Verificar con datos coherentes el circuito productor–ingeniero: reporte, visita, resultados y receta visible para el productor. | 4 h | Solorzano Sullca, Benjamin | Pendiente de validación |
| **US-51** | Emisión y consulta de recetas agronómicas | **TSK-23** | Rutas, traducciones y datos relacionados | Mantener rutas y diccionarios ES/EN; preparar relaciones consistentes entre parcelas, socios, ingeniero, reportes, visitas y recetas. | 5 h | Vargas Enriquez, Jose Carlos | Parcial |

#### 5.2.2.4. Development Evidence for Sprint Review

En esta sección se explican y presentan los avances en la implementación con relación a los productos de la solución según el alcance del **Sprint 2**. Durante esta iteración, el esfuerzo del equipo Dymbia se centró en el desarrollo de la **Web Application** de SumaqAgro en Angular, sus contextos funcionales y la integración con una API de prueba.

Para garantizar la trazabilidad y la calidad del código, el equipo ha seguido un flujo de trabajo colaborativo basado en **GitFlow**, empleando ramas `feature/*` para el desarrollo de cada historia de usuario y consolidando las entregas hacia la rama `develop` y finalmente a `main`. Asimismo, los mensajes de los commits se conservan literalmente como están registrados en Git, incluyendo los commits de integración de ramas.

A continuación, se detalla la evidencia de los commits integrados en el repositorio de la Web Application durante el Sprint 2, seleccionando 50 de los 165 commits ordenándolos desde la fecha más antigua hasta la más reciente:

Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `dymbia-opensource/sumaqAgro-appweb` | `develop` | `2ba53bf` | chore: initial project setup with angular cli | --- | 05/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/add-angular-material` | `3c0ff51` | chore: add angular material dependency and global theme | --- | 05/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/configure-environments` | `99e867e` | chore: add environment files for api configuration | --- | 05/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/configure-i18n-http` | `3db6099` | feat(i18n): configure http client and ngx-translate with en/es resources | --- | 05/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/fake-api` | `335cd2a` | chore: add json-server fake api with field management data | --- | 05/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/shared-base` | `87573c0` | feat(shared): add base resource, response and assembler contracts | --- | 05/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/shared-base` | `7988165` | feat(shared): add generic crud base api endpoint | --- | 05/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/shared-presentation` | `2c246ff` | feat(shared): use layout as app shell and add root routes | --- | 05/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/field-management-domain` | `fbdbfdb` | feat(field-management): add field plot, crop campaign, campaign ledger and expense entry entities | --- | 06/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/field-management-application` | `069824d` | feat(field-management): add field management store with plot, campaign and ledger state | --- | 06/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/field-management-presentation` | `e6e224d` | feat(field-management): add my plot dashboard with spend and breakeven cards and cost chart | --- | 06/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/crop-health-domain` | `fd8d1df` | feat(entities): add domain entities for agroclimatic alerts, climate forecasts, field inspections, pest reports, and satellite observations | --- | 06/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/crop-health-domain` | `77522fd` | feat(entities): add TechnicalPrescription entity for agronomist's pest treatment prescriptions | --- | 06/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/crop-health-domain` | `3bfabee` | feat(commands): add RecordPestReportCommand to handle pest report submissions | --- | 06/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/crop-health-domain` | `15525d5` | feat(commands): add ScheduleFieldInspectionCommand to schedule agronomist visits for pest issues | --- | 06/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/crop-health-domain` | `7112c03` | feat(commands): add IssueTechnicalPrescriptionCommand and RecordClimateForecastCommand for pest treatment prescriptions and climate predictions | --- | 06/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/crop-health-infrastructure` | `4824b8a` | feat(responses): add response interfaces for agroclimatic alerts, climate forecasts, field inspections, pest reports, satellite observations, and technical prescriptions | --- | 07/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/crop-health-infrastructure` | `67fe690` | feat(assemblers): add assemblers for agroclimatic alerts, climate forecasts, field inspections, pest reports, satellite observations, and technical prescriptions | --- | 07/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/crop-health-infrastructure` | `d4b8f8e` | feat(endpoints): add HTTP endpoints for agroclimatic alerts, climate forecasts, field inspections, pest reports, satellite observations, and technical prescriptions | --- | 07/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/crop-health-application` | `90a387a` | feat(application): implement CropHealthStore and CropHealthApi for managing crop health data | --- | 07/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/crop-health-presentation` | `fe4ef72` | feat(view): add Crop Health monitoring view with satellite observations and diagnostics | --- | 07/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/crop-health-presentation` | `329a634` | feat(view): add Agroclimatic Alerts view for displaying active weather and environmental alerts | --- | 07/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/crop-health-presentation` | `d272ef4` | feat(view): add Pest Report Form for submitting pest and disease observations | --- | 07/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/crop-health-presentation` | `8ff9dd1` | feat(view): add Diagnosis Inbox view for managing pest and disease reports | --- | 07/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/crop-health-presentation` | `e06d364` | feat(view): add Prescription Form for issuing agrochemical prescriptions | --- | 07/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/crop-health-presentation` | `d40b79b` | feat(view): add Prescriptions View for displaying issued agrochemical prescriptions | --- | 07/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/crop-health-presentation` | `1729451` | feat(view): integrate Leaflet map for crop health visualization | --- | 07/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/profiles-context` | `dfe32bd` | feat(profiles): configure routes, fake api, and i18n support | --- | 07/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/deployment-firebase` | `089c425` | chore: point production environment to the fake api on render | --- | 08/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/deployment-firebase` | `0959f0b` | chore: add firebase hosting configuration and deployment guide | --- | 08/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/harvest-certification-domain-infrastructure` | `6cd5e07` | feat(harvest): add command interfaces and entities for managing harvest batches and quality certificates | --- | 08/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/harvest-certification-application` | `4162ed1` | feat(harvest): implement HarvestCertificationStore for managing batches and certificates | --- | 08/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/harvest-certification-presentation` | `3e2c19b` | feat(harvest): add harvest certificates view component with template and styles | --- | 08/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/harvest-certification-presentation` | `745c890` | feat(harvest): add public traceability view component with template, styles, and logic | --- | 08/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/update-field-management` | `9861be8` | feat(field-management): add registered plots, plot registration and boundary map views | --- | 08/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/update-shared` | `5549584` | refactor(shared): split translations by bounded context, translate the paginator and default to english | --- | 08/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/demo-user-session` | `0e081f1` | fix: use the demo access user instead of a fixed environment user | --- | 08/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/crop-health-improvements` | `cbd2a34` | "fix(crop-health): correct map initialization" | --- | 08/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/crop-health-improvements` | `47d379d` | fix(crop-health): replace fabricated fallback data with explicit states | --- | 08/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/crop-health-improvements` | `5424302` | fix(server): reconcile demo data and add crop health collections | --- | 08/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/crop-health-improvements` | `97975de` | feat(crop-health): connect reports inspections and prescriptions to API | --- | 08/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/crop-health-improvements` | `ed1b66e` | feat(crop-health): enhance demo user roles and add field inspection features | --- | 08/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/crop-health-improvements` | `8533b6f` | feat(crop-health): enhance plot dashboard with satellite observation data and NDVI chart | --- | 08/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/crop-health-improvements` | `ffe9936` | feat(crop-health): add plot boundary features and enhance map display options | --- | 08/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/crop-health-improvements` | `ea59d1f` | feat(crop-health): add report deletion functionality and enhance image download feature | --- | 08/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/crop-health-improvements` | `84a9bde` | feat(crop-health): remove report download functionality and update README for image download changes | --- | 08/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/default-language-en` | `6703ec1` | feat(crop-health): update report label logic and simplify language switcher functionality | --- | 08/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/demo-access-set-english` | `1c240ec` | feat(demo-access): update text to English for demo access page | --- | 08/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/field-management-components` | `d661d15` | feat(field-management): add campaign finances and field expense views with their routes | --- | 09/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `main` | `277ea58` | Merge branch 'release/v1.0.0' into main | --- | 09/10/2026


#### 5.2.2.5. Execution Evidence for Sprint Review


En esta sección se presentan las evidencias de ejecución de la Web Application de SumaqAgro desarrollada durante el Sprint 2. Las capturas muestran las interfaces y los flujos de uso de la aplicación en un entorno local, utilizando datos de demostración.

Las evidencias se organizan en tres segmentos según el perfil del usuario: agricultor independiente, director de cooperativa e ingeniero agrónomo. A continuación, se documenta el primer segmento, correspondiente al agricultor independiente.

---

##### 1. Agricultor independiente

El perfil del agricultor independiente, representado por Guillermo, reúne las interfaces para consultar el estado de sus cultivos, revisar los gastos de campaña, gestionar sus parcelas y acceder a la asistencia agronómica. Las capturas presentan la navegación de la aplicación con el idioma inglés seleccionado.

###### 1.1. Dashboard principal — Mi parcela

La pantalla My Plot presenta un resumen de la parcela seleccionada y de su campaña agrícola. Se muestran el índice NDVI registrado, la inversión acumulada y el precio de equilibrio por saco. Además, incluye un gráfico de evolución del vigor vegetal y la distribución de costos entre insumos, mano de obra y transporte.

En la evidencia se observa la parcela de demostración de Ayacucho, con un NDVI de 0.76, una inversión de S/ 4,870.00 y un punto de equilibrio de S/ 16.23 por saco.

![Dashboard principal — Mi parcela](assets/img/chapter-5/app-angular/img-1.1.png)

###### 1.2. Salud del cultivo — Parcela de Apurímac

La pantalla Crop Health muestra los límites de la parcela de Apurímac sobre un mapa con fondo satelital. El usuario dispone de un selector de parcela, controles de zoom y opciones para alternar entre NDVI y NDWI, así como entre las vistas de satélite híbrido y mapa.

El panel lateral presenta la fecha de captura y los valores de demostración: NDVI de 0.58, NDWI de 0.18 y 0.9 hectáreas de estrés registrado. También se muestran una recomendación y los botones para consultar al asesor y descargar una ficha en formato PNG. El texto de la interfaz aclara que el color del polígono identifica el índice seleccionado y no representa un mapa de calor calculado.

![Salud del cultivo — Parcela de Apurímac](assets/img/chapter-5/app-angular/img-1.2.png)

###### 1.3. Gastos de campaña y precio de equilibrio

La pantalla My Expenses and Earnings organiza los gastos de la campaña por categorías y presenta una tabla con la fecha, el tipo de gasto, la descripción, la cantidad, el precio unitario y el total de cada registro. El nombre de la pantalla se conserva para identificar la evidencia; el alcance documentado comprende gastos y punto de equilibrio, sin registro de ventas ni cálculo de ganancias netas por liquidación comercial.

Para la parcela de Apurímac se muestra una inversión de S/ 4,670.00, distribuida en S/ 3,000.00 de insumos, S/ 1,320.00 de mano de obra y S/ 350.00 de transporte. El panel de equilibrio presenta un rendimiento esperado de 280 sacos y un precio mínimo calculado de S/ 16.68 por saco. La interfaz incluye las acciones para registrar gastos y actualizar el rendimiento esperado.

![Gastos de campaña y precio de equilibrio](assets/img/chapter-5/app-angular/img-1.3.png)

###### 1.4. Bandeja de reportes de plagas

La pantalla Diagnosis Inbox presenta los reportes asociados a las parcelas del agricultor. Cada tarjeta identifica la parcela, el número del reporte, su estado, la descripción de los síntomas y la severidad.

La captura muestra el reporte #1 de la parcela de Apurímac, con estado Pending y severidad Low. También se observan las acciones para agregar un reporte, eliminar el registro y acceder a las inspecciones de campo o al historial de recetas.

![Bandeja de reportes de plagas](assets/img/chapter-5/app-angular/img-1.4.png)

###### 1.5. Consulta de certificados de cosecha

La pantalla Official Quality and Origin Certificates presenta un certificado asociado al lote BATCH-2026-08. La tarjeta muestra el cultivo, el predio de origen, la fecha de emisión y la distribución de la clasificación técnica de la cosecha.

La interfaz ofrece las opciones para mostrar el código QR al comprador, descargar el certificado en PDF y consultar su registro web. Esta captura documenta la presentación del certificado y sus acciones disponibles. La consulta pública respalda la verificación de calidad y origen; la negociación y la compraventa se realizan fuera de SumaqAgro.

![Consulta de certificados de cosecha](assets/img/chapter-5/app-angular/img-1.5.png)

###### 1.6. Consulta de alertas agrícolas

La pantalla Agricultural Alerts permite seleccionar una parcela y consultar las alertas correspondientes a su región. En la captura se encuentra seleccionada la parcela de Ayacucho y se presenta el mensaje “No alerts are recorded for this region”.

Esta evidencia muestra el estado de la interfaz cuando no existen alertas registradas para la región consultada.

![Consulta de alertas agrícolas](assets/img/chapter-5/app-angular/img-1.6.png)

###### 1.7. Configuración de la cuenta

La pantalla Account Settings and Farmer Support presenta los datos de contacto del agricultor, mediante campos de teléfono y correo electrónico, junto con el botón Save.

La sección de seguridad muestra los campos de contraseña deshabilitados y un mensaje que indica que el cambio de contraseña estará disponible cuando se incorpore la autenticación de la plataforma.

![Configuración de la cuenta](assets/img/chapter-5/app-angular/img-1.7.png)

###### 1.8. Consulta de parcelas registradas

La pantalla My Registered Plots presenta las parcelas del agricultor mediante tarjetas con su nombre, cultivo, superficie, ubicación y acceso al monitoreo.

En la evidencia se muestran las parcelas de demostración de Ayacucho y Apurímac, además de Parcela San Jerónimo – Lote 1, con superficies de 4.83, 4.82 y 2.81 hectáreas, respectivamente. La interfaz también informa cuántos espacios de la cuota del Plan Semilla se han utilizado.

![Consulta de parcelas registradas](assets/img/chapter-5/app-angular/img-1.8.png)

###### 1.9. Registro de una nueva parcela — Datos del cultivo

El primer paso del registro presenta un formulario para ingresar el nombre de la parcela, el tipo y la variedad del cultivo, la región o valle, la fecha estimada de siembra, el rendimiento esperado y el área declarada.

La captura muestra el registro de Parcela San Jerónimo – Lote 1, con cultivo Papa Canchán, ubicación en Apurímac – Valle de Chumbao, rendimiento esperado de 450 sacos y área declarada de 1.5 hectáreas. El botón Next permite continuar hacia la delimitación del terreno.

![Registro de una nueva parcela — Datos del cultivo](assets/img/chapter-5/app-angular/img-1.9.png)

###### 1.10. Delimitación geográfica y cálculo de superficie

El segundo paso presenta un mapa para marcar los vértices del terreno. El panel lateral muestra las coordenadas registradas, el estado del polígono y la superficie calculada.

En la captura se observa un perímetro cerrado de cuatro vértices y un área calculada de 2.81 hectáreas, diferenciada del área declarada de 1.5 hectáreas. La interfaz incluye controles para deshacer el último punto, limpiar el mapa y guardar la parcela, además de opciones para ingresar coordenadas o solicitar la ubicación GPS del dispositivo.

![Delimitación geográfica y cálculo de superficie](assets/img/chapter-5/app-angular/img-1.10.png)

###### 1.11. Confirmación del registro de parcela

Tras guardar la delimitación, la aplicación presenta el cuadro de confirmación “Plot Saved Successfully!”. Este resume el nombre de la parcela, el cultivo, el área calculada y los espacios utilizados del plan.

La evidencia muestra la parcela San Jerónimo – Lote 1, con cultivo Papa Canchán y superficie de 2.81 hectáreas. El diálogo ofrece accesos para consultar la salud del cultivo o regresar a la gestión de parcelas. El indicador de sincronización satelital forma parte de la presentación de la demo.

![Confirmación del registro de parcela](assets/img/chapter-5/app-angular/img-1.11.png)

###### 1.12. Salud del cultivo — Selección de NDWI

La última captura muestra la parcela de Ayacucho con la opción NDWI seleccionada. El límite de la parcela se presenta en azul sobre el fondo satelital, mientras el panel lateral conserva los valores registrados: NDVI de 0.76, NDWI de 0.42 y 0.3 hectáreas de estrés registrado.

Esta evidencia documenta la selección del índice NDWI y la consulta de los datos simulados de la parcela, junto con las acciones de consulta al asesor y descarga de la ficha PNG.

![Salud del cultivo — Selección de NDWI](assets/img/chapter-5/app-angular/img-1.12.png)


---

##### 2. Director de cooperativa

El perfil del director de cooperativa, representado por Cristian Santana, presenta una interfaz orientada a la supervisión de socios, parcelas, costos y calidad de la producción. Este segmento continúa en desarrollo; la evidencia documenta el avance de su panel y las opciones de navegación disponibles.

###### 2.1. Panel de control de la cooperativa

La pantalla Panel de Control – Cooperativa Agraria Valle del Mantaro muestra un resumen de 3 socios activos y 7.8 hectáreas bajo monitoreo. Incluye tarjetas de acopio total, estado vegetativo y costo promedio por hectárea, junto con accesos al padrón de socios, mapa de riesgo y matriz de costos.

En la captura se presenta un acopio de 19.4 toneladas, frente a una meta de 210 toneladas, y un costo promedio de S/ 2,432.05 por hectárea. También se observa un espacio para la tendencia temporal del NDVI, todavía sin una serie dibujada, y un resumen de calidad de 4 lotes evaluados.

El menú lateral organiza los accesos a padrón, salud de parcelas, costos, certificados, alertas y reportes de plagas. Los indicadores corresponden al entorno de demostración; la integración y validación de los flujos de este perfil siguen en desarrollo.

![Panel de control de la cooperativa](assets/img/chapter-5/app-angular/img-2.1.png)

---

##### 3. Ingeniero agrónomo

El perfil del ingeniero agrónomo, representado por Ing. Juan A. Morales, presenta una interfaz orientada a la atención de reportes de plagas, inspecciones de campo y prescripciones técnicas. Este segmento continúa en desarrollo; la captura muestra su navegación y el estado inicial de la bandeja de atención.

###### 3.1. Bandeja de diagnóstico

La pantalla Diagnosis Inbox presenta la bandeja de reportes del ingeniero agrónomo. En la evidencia se muestra el mensaje “No reports”, correspondiente al estado de la interfaz cuando no hay reportes disponibles para mostrar.

La pantalla incluye accesos a Field Inspections y Prescription History. El menú lateral reúne las opciones de reportes de plagas, inspecciones, prescripciones técnicas, salud del cultivo y alertas agrícolas.

Esta captura documenta la estructura del perfil y su estado vacío. La evidencia de atención de casos, registro de inspecciones y emisión de prescripciones se incorporará conforme avance el desarrollo.

![Bandeja de diagnóstico](assets/img/chapter-5/app-angular/img-3.1.png)

##### Evidencia Funcional: Video Demostrativo de Navegación

Para evidenciar el funcionamiento de la Web Application de SumaqAgro, se presenta un video demostrativo de la navegación entre las vistas de Angular y la interacción con los componentes de la aplicación. El recorrido muestra el dashboard del agricultor independiente, la gestión y delimitación de parcelas, la consulta de indicadores NDVI/NDWI, los gastos de campaña y la bandeja de reportes de plagas. También presenta el cambio de idioma y los avances de las interfaces del director de cooperativa y del ingeniero agrónomo.

* **Vista Previa del Video:**

![Vista Previa del Video Demostrativo](assets/img/chapter-5/img-about-the-product-app.png)

* **Enlace de Reproducción (Microsoft Stream):** [https://upcedupe-my.sharepoint.com/…/stream.aspx…](https://upcedupe-my.sharepoint.com/personal/u202422128_upc_edu_pe/_layouts/15/stream.aspx?id=%2Fpersonal%2Fu202422128%5Fupc%5Fedu%5Fpe%2FDocuments%2FRecording%2D20261009%5F092557%2Ewebm&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0&ga=1&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2E418bacb5%2D22ff%2D4d75%2Daa54%2Db24e02149c8b)


#### 5.2.2.6. Services Documentation Evidence for Sprint Review

En esta sección se presenta la documentación de los servicios utilizados por la Web Application de **SumaqAgro** durante el **Sprint 2**. Para esta iteración se empleó una **Fake REST API implementada con `json-server`**, que administra los datos de demostración almacenados en `server/db.json`.

La aplicación Angular consume estos servicios mediante `HttpClient` y las clases de la capa **infrastructure** de cada Bounded Context. Esta integración permite desarrollar las operaciones de consulta, registro, actualización y eliminación de información mientras se prepara el backend definitivo en **Spring Boot**.

##### Configuración y ejecución del servicio

La Fake REST API se inicia mediante el comando definido en `package.json`:

```bash
npm run api
```

Este comando ejecuta:

```bash
json-server --watch server/db.json --routes server/routes.json --port 3000
```

El archivo `server/routes.json` establece el prefijo de acceso a los recursos:

```json
{
  "/api/v1/*": "/$1"
}
```

Las direcciones de conexión configuradas en el proyecto son:

| Entorno | URL base | Archivo de configuración |
| :--- | :--- | :--- |
| Desarrollo local | `http://localhost:3000/api/v1` | `src/environments/environment.development.ts` |
| Producción | `https://sumaqagro-fake-api.onrender.com/api/v1` | `src/environments/environment.ts` |

La aplicación Angular se ejecuta en una terminal independiente mediante `npm start`.

##### Documentación de endpoints

Los endpoints se organizan según los Bounded Contexts del proyecto. Las rutas indicadas son relativas a la URL base y los métodos corresponden a las operaciones expuestas por las fachadas de infraestructura del frontend.

| Bounded Context | Endpoint | Métodos HTTP | Descripción |
| :--- | :--- | :--- | :--- |
| Profiles | `/profiles` | GET, PUT | Consulta y actualización del perfil del agricultor. |
| Profiles | `/cooperatives` | GET, PUT | Consulta y actualización de la cooperativa. |
| Profiles | `/cooperative-members` | GET | Consulta de socios de una cooperativa. |
| Profiles | `/cooperative-dashboards` | GET | Consulta de los datos del panel institucional. |
| Profiles | `/agronomist-assignments` | GET, POST, PUT, DELETE | Consulta y gestión de asignaciones de ingenieros agrónomos. |
| Field Management | `/field-plots` | GET, POST, PUT, DELETE | Consulta, registro, actualización y eliminación de parcelas. |
| Field Management | `/crop-campaigns` | GET, POST, PUT | Consulta, registro y actualización de campañas agrícolas. |
| Field Management | `/campaign-ledgers` | GET, POST, PUT | Consulta, registro y actualización del libro de gastos de una campaña. |
| Crop Health | `/satellite-observations` | GET | Consulta de observaciones e indicadores registrados por parcela. |
| Crop Health | `/agroclimatic-alerts` | GET | Consulta de alertas agroclimáticas por región. |
| Crop Health | `/climate-forecasts` | GET | Consulta de pronósticos climáticos por región. |
| Crop Health | `/pest-reports` | GET, POST, PUT, DELETE | Consulta, registro, actualización y eliminación de reportes de plagas. |
| Crop Health | `/field-inspections` | GET, POST, PUT | Consulta, programación y actualización de inspecciones de campo. |
| Crop Health | `/technical-prescriptions` | GET, POST | Consulta y emisión de prescripciones técnicas. |
| Harvest Certification | `/harvest-batches` | GET, POST, PUT | Consulta, registro y actualización de lotes de cosecha. |
| Harvest Certification | `/quality-certificates` | GET, POST | Consulta y emisión de certificados de calidad, incluyendo búsqueda por token. |

Las operaciones sobre registros individuales utilizan el identificador del recurso en la ruta, por ejemplo, `PUT /api/v1/pest-reports/{id}` y `DELETE /api/v1/pest-reports/{id}`.

La trazabilidad pública se construye en Angular mediante la consulta del certificado por su token y del lote de cosecha asociado. En la implementación actual no se utiliza una colección independiente `/public-traceability` en `server/db.json`.

##### Consultas mediante parámetros

El frontend utiliza parámetros de consulta para recuperar los registros asociados a un propietario, parcela, campaña, región o reporte.

| Petición | Descripción |
| :--- | :--- |
| `GET /api/v1/field-plots?ownerUserId=1` | Consulta las parcelas de un propietario. |
| `GET /api/v1/crop-campaigns?plotId=1` | Consulta las campañas de una parcela. |
| `GET /api/v1/campaign-ledgers?campaignId=1` | Consulta el libro de gastos de una campaña. |
| `GET /api/v1/satellite-observations?plotId=1` | Consulta las observaciones registradas de una parcela. |
| `GET /api/v1/pest-reports?plotId=1` | Consulta los reportes de plagas de una parcela. |
| `GET /api/v1/agroclimatic-alerts?region=Ayacucho` | Consulta las alertas registradas para Ayacucho. |
| `GET /api/v1/field-inspections?reportId=1` | Consulta las inspecciones asociadas a un reporte. |
| `GET /api/v1/technical-prescriptions?reportId=1` | Consulta las prescripciones asociadas a un reporte. |

##### Estructura de los datos intercambiados

Los recursos se intercambian en formato **JSON**. Las consultas a colecciones retornan arreglos, mientras que la consulta mediante `/{id}` retorna un objeto individual. Cuando una consulta no contiene registros, la API retorna un arreglo vacío `[]`.

El siguiente objeto corresponde a un registro de demostración existente en la colección `satellite-observations` de `server/db.json`:

```json
{
  "id": 1,
  "plotId": 1,
  "date": "2026-09-12T10:00:00Z",
  "ndviMean": 0.74,
  "ndwiMean": 0.65,
  "surfaceTempKelvin": 295.15,
  "cloudCoveragePercent": 5,
  "stressAreaHectares": 0.4,
  "recommendation": "Check the area for signs of the onset of wilting."
}
```

Este registro relaciona una observación con una parcela e incluye la fecha de captura, los indicadores NDVI y NDWI, la temperatura superficial, la cobertura nubosa, el área de estrés y una recomendación.

Los valores son datos simulados para la demostración. En el archivo revisado, las colecciones `agroclimatic-alerts`, `climate-forecasts`, `field-inspections` y `technical-prescriptions` se encuentran vacías.

##### Integración con el frontend Angular

El archivo `app.config.ts` habilita la comunicación HTTP mediante `provideHttpClient(withFetch())`. Las fachadas `ProfilesApi`, `FieldManagementApi`, `CropHealthApi` y `HarvestCertificationApi` agrupan las operaciones de acceso a datos de sus respectivos contextos.

La clase compartida `BaseApiEndpoint` implementa las operaciones generales de consulta, creación, actualización y eliminación. Los **assemblers** convierten los recursos JSON recibidos en entidades de dominio y transforman las entidades en recursos para enviarlos a la API.

Por ejemplo, el método `CropHealthApi.getObservationsByPlot(plotId)` delega la consulta al endpoint de observaciones satelitales. Este envía una petición GET con el parámetro `plotId` y transforma los registros recibidos en entidades `SatelliteObservation`.

La documentación presentada corresponde a la configuración y los contratos implementados en el proyecto para la Fake REST API del Sprint 2.

---

#### 5.2.2.7. Software Deployment Evidence for Sprint Review

Durante el **Sprint 2**, el equipo **Dymbia** realizó la configuración y publicación de la **Web Application de SumaqAgro** en **Firebase Hosting** y de la **Fake REST API** en **Render**. Estas actividades permitieron disponer de un entorno publicado para presentar las funcionalidades desarrolladas y consumir los datos de demostración.

El proceso incluyó la configuración de los recursos en ambos proveedores, la vinculación del proyecto con GitHub, la definición de los comandos de compilación y ejecución, y la configuración de la conexión entre el frontend y la API.

El alcance de despliegue de esta iteración comprende la **Web Application** y la **Fake REST API**. La Landing Page corresponde al Sprint 1, mientras que el backend definitivo en Spring Boot se desarrollará en una iteración posterior.

##### Despliegue de la Web Application en Firebase Hosting

Se configuró el proyecto **`sumaqagro-appweb`** en Firebase y se habilitó **Firebase Hosting** para publicar los archivos generados por Angular.

La vinculación del proyecto local se encuentra definida en `.firebaserc`. Por su parte, `firebase.json` establece el directorio de publicación `dist/sumaqAgro-appweb/browser` y una redirección hacia `index.html`, necesaria para que Angular gestione sus rutas internas al ingresar directamente a una vista o recargar la página.

El procedimiento de despliegue documentado en el repositorio utiliza **Firebase CLI**. La preparación del entorno requiere instalar la herramienta y autenticar una cuenta con acceso al proyecto:

```bash
npm install -g firebase-tools
firebase login
```

Posteriormente, la aplicación se compila y publica mediante:

```bash
npm run build
firebase deploy --only hosting
```

La Web Application dispone de los siguientes dominios:

| Tipo | Dirección |
| :--- | :--- |
| Dominio principal | <https://sumaqagro-appweb.web.app> |
| Dominio alternativo | <https://sumaqagro-appweb.firebaseapp.com> |

###### Evidencia de publicación en Firebase Hosting

La captura del panel de Firebase Hosting muestra el proyecto `sumaqagro-appweb`, sus dominios y el historial de versiones publicadas. Se observan publicaciones realizadas el **8 y 9 de octubre de 2026**, con la versión **`4e43fc`** identificada como la versión actual en la evidencia.

![Firebase](assets/img/chapter-5/sprint-2/firebase-angular.jpeg)

##### Despliegue de la Fake REST API en Render

Se configuró un **Web Service** denominado **`sumaqAgro-fake-api`** en Render, utilizando el entorno de ejecución **Node** y una instancia gratuita.

El servicio se vinculó con el repositorio **`dymbia-opensource/sumaqAgro-appweb`** y la rama **`develop`**. La configuración documentada en el proyecto es la siguiente:

| Parámetro | Configuración |
| :--- | :--- |
| Tipo de servicio | Web Service |
| Nombre | `sumaqAgro-fake-api` |
| Repositorio | `dymbia-opensource/sumaqAgro-appweb` |
| Rama | `develop` |
| Entorno de ejecución | Node |
| Comando de instalación | `npm install --include=dev` |
| Comando de inicio | `npx json-server server/db.json --routes server/routes.json --host 0.0.0.0 --port $PORT` |
| Tipo de instancia | Free |
| Actualización | Auto-Deploy |

El comando de inicio utiliza el puerto asignado por Render y permite atender peticiones externas. La Fake REST API administra los datos de `server/db.json` y utiliza `server/routes.json` para exponer los recursos bajo el prefijo `/api/v1`.

La URL base configurada para el servicio es:

**<https://sumaqagro-fake-api.onrender.com/api/v1/db>**

![fake-api](assets/img/chapter-5/sprint-2/img-fake-api.png)

###### Evidencia de publicación en Render

La captura presenta el servicio en estado **Live**, vinculado a la rama `develop` y al commit **`227c66d`**. El historial muestra despliegues activados mediante **Auto-Deploy**, asociados a la integración de funcionalidades en el repositorio.

Esta evidencia permite observar la automatización del despliegue de la Fake REST API a partir de las actualizaciones de la rama configurada.

![Render](assets/img/chapter-5/sprint-2/render-angular.jpeg)

##### Integración del frontend con la API publicada

El archivo `src/environments/environment.ts` establece la dirección utilizada por Angular para consumir la Fake REST API en producción:

```typescript
platformProviderApiBaseUrl: 
  'https://sumaqagro-fake-api.onrender.com/api/v1'
``` 

Esta configuración conecta la Web Application alojada en **Firebase Hosting** con el servicio publicado en **Render**. Para el desarrollo local, `environment.development.ts` utiliza la dirección `http://localhost:3000/api/v1`.

La publicación del frontend se realiza mediante Firebase CLI, mientras que la actualización de la Fake REST API se automatiza mediante la integración de Render con GitHub.

---


#### 5.2.2.8. Team Collaboration Insights during Sprint

En esta sección se describe la colaboración del equipo **Dymbia** durante la implementación de la **Web Application de SumaqAgro** correspondiente al **Sprint 2**. Se presentan las evidencias de participación mediante el historial de commits y los analíticos de contribución disponibles en GitHub.

Las actividades se distribuyeron entre la configuración de Angular, los componentes compartidos, el modelado de entidades, la integración con la Fake REST API y el desarrollo de las interfaces de los Bounded Contexts **Profiles**, **Field Management**, **Crop Health** y **Harvest Certification**.

El trabajo se organizó mediante ramas `feature/*`, cuyas implementaciones se integraron en `develop`. Posteriormente, la versión del producto se consolidó en `main` mediante la integración de la rama `release/v1.0.0`. Este flujo permitió desarrollar funcionalidades en paralelo y mantener la trazabilidad de las entregas.

##### Analíticos de participación del equipo

En la imagen se evidencia las contribuciones registradas por cada integrante. Esta evidencia se utiliza para identificar la participación del equipo en la implementación y complementar la distribución de responsabilidades definida en la matriz Leadership-and-Collaboration Matrix del sprint.

![Insights → Contributors](assets/img/chapter-5/sprint-2/img-collaboration.png)


### 5.2.3. Sprint 3
  
El **Sprint 3** marca el inicio del desarrollo de los **RESTful Web Services** de **SumaqAgro**, construidos con **Java 27**, **Spring Boot**, **Spring Data JPA**, **MySQL** y documentados con **SpringDoc OpenAPI / Swagger UI**. El backend se organiza por *Bounded Contexts* (**IAM**, **Profiles**, **Subscriptions**, **Farming**, **Crop** y **Certification**) y, dentro de cada uno, en las capas *domain*, *application*, *infrastructure* e *interfaces*, siguiendo los patrones tácticos de Domain-Driven Design: agregados, *value objects*, comandos, consultas, eventos de dominio, puertos de repositorio y fachadas de contexto (ACL). En paralelo, la **Web Application** en Angular evolucionó hacia su segunda versión con los flujos de autenticación, suscripción, perfil y cooperativa, y la **Landing Page** se reestructuró en su tercera versión. El sprint abarca las semanas 9 a 12 del ciclo y culmina con la entrega AV2.

#### 5.2.3.1. Sprint Planning 3

En esta sección se especifican los aspectos principales de la reunión de planificación del **Sprint 3** (*Sprint Planning Meeting*) del equipo **Dymbia**. La reunión se realizó al inicio de la iteración registrada en Jira (19 de octubre al 13 de noviembre de 2026) y en ella se incorporaron al equipo **Salcedo Muñoz, Andy Alfredo Hipolito** y **Yarleque Ruiz, Cristina Marcela**. El equipo revisó los resultados del Sprint 2, acordó las mejoras de su forma de trabajo y seleccionó del Product Backlog las historias de usuario y técnicas necesarias para reemplazar la Fake REST API por un backend propio con persistencia real.

| Sprint # | Sprint 3 |
| :--- | :--- |
| **Sprint Planning Background** | |
| Date | 2026-10-19 |
| Time | 10:00 AM |
| Location | Discord / GitHub / Jira Software |
| Prepared By | Sanca Condori, Miguel |
| Attendees (to planning meeting) | Salcedo Muñoz, Andy Alfredo Hipolito / Sanca Condori, Miguel / Solorzano Sullca, Benjamin / Tejada Pumacayo, Yamil Jared / Yarleque Ruiz, Cristina Marcela |
| Sprint 2 Review Summary | Se publicó la primera versión de la Web Application en Angular (`v1.0.0`, y su *patch* `v1.0.1` con el CHANGELOG y la guía de contribución) en Firebase Hosting, conectada a una Fake REST API (`json-server`) desplegada en Render. Asimismo, se publicó la nueva versión de la Landing Page (`v2.0.0` y `v2.0.1`) con las secciones reorganizadas, contenido i18n en español e inglés y la sección del video About-the-Team. Se demostraron los flujos de Crop Health (visor Leaflet con NDVI/NDWI, alertas regionales, reportes de plagas, bandeja, inspecciones y recetas agronómicas) y las vistas iniciales de Field Management, Profiles y Harvest Certification. Quedaron pendientes la preparación de alertas demo por región (TSK-08), la validación integrada del circuito productor–ingeniero (TSK-22) y la consistencia de los datos relacionados (TSK-23). |
| Sprint 2 Retrospective Summary | El equipo valoró la organización por Bounded Contexts y el uso de GitFlow con Conventional Commits. Como oportunidades de mejora se identificó que la Fake REST API no permite validar reglas de negocio ni seguridad, que los datos demo entre contextos eran inconsistentes y que la integración de ramas se concentró al final del sprint. Se acordó: (1) modelar primero el dominio de cada contexto en el backend antes de exponer endpoints, (2) separar el modelo de dominio de las entidades de persistencia JPA mediante puertos de repositorio, (3) integrar a `develop` cada funcionalidad terminada sin esperar al cierre y (4) asignar a cada nuevo integrante un Bounded Context completo para acelerar su incorporación. |
| **Sprint Goal & User Stories** | |
| Sprint 3 Goal | Our focus is on enabling producers and cooperative managers to register and retrieve their agricultural records, including plots, crop campaigns, cooperative members and harvest batches. We believe it delivers continuity in farm and cooperative management by allowing users to maintain and revisit their registered information. This will be confirmed when registered users can sign in, record the information associated with their role, and retrieve those records after signing out and signing in again. |
| Sprint 3 Velocity | 111 Story Points |
| Sum of Story Points | 111 Story Points |

A continuación, se detallan las historias de usuario y técnicas comprometidas en el Sprint 3, tal como fueron registradas en el tablero de Jira, agrupadas por el Bounded Context que las implementa:

| Bounded Context | Story ID | Título | Story Points |
| :--- | :---: | :--- | :---: |
| IAM | **US-10** | Registro de usuario en la plataforma (Sign Up) | 3 |
| IAM | **US-11** | Inicio de sesión seguro (Sign In) | 3 |
| IAM | **US-14** | Cierre de sesión seguro (Sign Out) | 2 |
| IAM | **TS-02** | Servicio de autenticación JWT y Spring Security | 8 |
| Subscriptions | **US-12** | Consulta de catálogo de planes durante Onboarding | 2 |
| Subscriptions | **US-22** | Control de cuota de parcelas según el plan | 2 |
| Profiles | **US-16** | Actualización de perfil y datos de contacto | 3 |
| Profiles | **US-17** | Registro e institucionalización de Cooperativa | 5 |
| Profiles | **US-18** | Adición de socios al padrón de la cooperativa | 5 |
| Profiles | **US-21** | Consulta del padrón de socios y sus parcelas | 3 |
| Farming | **US-29** | Delimitación de polígono mediante coordenadas GPS | 8 |
| Farming | **US-32** | Apertura de nueva campaña agrícola | 3 |
| Farming | **US-33** | Seleccionar tipo de cultivo (Papa / Café) | 3 |
| Farming | **US-34** | Especificación de variedad de semilla utilizada | 3 |
| Farming | **US-37** | Registro de egresos en insumos y fertilizantes | 3 |
| Farming | **US-38** | Registro de egresos en jornales y mano de obra | 3 |
| Farming | **US-39** | Registro de egresos en transporte y flete rural | 3 |
| Crop | **TS-01** | Integración con API externa de AgroMonitoring | 8 |
| Crop | **US-42** | Programación de consulta de telemetría satelital | 5 |
| Crop | **US-43** | Ingesta de imágenes satelitales y descarte por nubes | 5 |
| Crop | **US-45** | Consulta de alertas agroclimáticas registradas por región | 5 |
| Crop | **US-48** | Registro de reportes textuales de plagas o enfermedades | 5 |
| Crop | **US-52** | Confirmación de aplicación de tratamiento fitosanitario | 3 |
| Certification | **US-54** | Registro de lote de cosecha ingresado a acopio | 3 |
| Certification | **US-56** | Extracción y registro de muestra representativa | 3 |
| Certification | **US-59** | Asignación de score de calidad global del lote | 5 |
| Transversal | **TS-06** | Documentación de API RESTful con OpenAPI y Swagger UI | 5 |
| Transversal | **US-05** | Demostración del producto mediante video | 2 |
| **Total** | | | **111** |

Asimismo, el equipo acordó las versiones que cada producto debe alcanzar al cierre del Sprint 3, aplicando **Semantic Versioning 2.0.0** y publicándolas mediante ramas `release/*` integradas en `main`:

| Producto | Repositorio | Versión al cierre del Sprint 2 | Versión objetivo del Sprint 3 |
| :--- | :--- | :---: | :---: |
| Report | `dymbia-opensource/sumaqAgro-report` | 2.0.0 | 3.0.0 |
| Landing Page (Website) | `dymbia-opensource/sumaqAgro-landing-page` | 2.0.1 | 3.0.0 |
| Web Application | `dymbia-opensource/sumaqAgro-appweb` | 1.0.1 | 2.0.0 |
| RESTful Web Services | `dymbia-opensource/sumaqAgro-backend` | — | 1.0.0 |

---

#### 5.2.3.2. Aspect Leaders and Collaborators

En esta sección se presenta la matriz **Leadership-and-Collaboration Matrix (LACX)** correspondiente al **Sprint 3**. Dado que el alcance de esta iteración se centra en los RESTful Web Services, los aspectos considerados corresponden a los **Bounded Contexts** del backend, junto con su contraparte en la Web Application. Esta organización permite que cada integrante asuma la responsabilidad completa de un contexto (dominio, persistencia, servicios de aplicación, endpoints REST y documentación OpenAPI), lo cual también facilitó la incorporación de los dos nuevos integrantes del equipo.

Los aspectos considerados en el Sprint 3 son los siguientes:

* **Aspect 1 — IAM & Subscriptions:** registro e inicio de sesión con JWT, protección de rutas con Spring Security, catálogo de planes y suscripción (US-10, US-11, US-14, US-12, TS-02).
* **Aspect 2 — Farming & Shared Kernel:** parcelas, linderos GPS, cuota de parcelas, campañas agrícolas y egresos, además del *shared kernel* (manejo de errores, patrón `Result`, auditoría JPA, configuración e internacionalización de mensajes) (US-22, US-29, US-32, US-33, US-34, US-37, US-38, US-39).
* **Aspect 3 — Crop & AgroMonitoring:** observaciones satelitales, integración con AgroMonitoring, alertas agroclimáticas, reportes de plagas, inspecciones y recetas técnicas (TS-01, US-42, US-43, US-45, US-48, US-52).
* **Aspect 4 — Profiles & Cooperatives:** perfiles de usuario, cooperativas, padrón de socios, asignación de agrónomos y fachada del contexto para otros Bounded Contexts (US-16, US-17, US-18, US-21).
* **Aspect 5 — Certification:** lotes de cosecha, pesaje, muestreo, calificación de calidad, certificados y trazabilidad pública (US-54, US-56, US-59).

La documentación OpenAPI (TS-06) y el video demostrativo (US-05) son responsabilidad compartida: cada líder documenta en Swagger UI los endpoints de su aspecto.

##### Leadership-and-Collaboration Matrix (LACX) — Sprint 3

| Team Member (Last Name, First Name) | GitHub Username | Aspect 1: IAM & Subscriptions | Aspect 2: Farming & Shared Kernel | Aspect 3: Crop & AgroMonitoring | Aspect 4: Profiles & Cooperatives | Aspect 5: Certification |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Salcedo Muñoz, Andy Alfredo Hipolito** | `Andy777sdw` | **C** | **C** | **C** | **C** | **L** |
| **Sanca Condori, Miguel** | `MiguelSanca` | **C** | **L** | **C** | **C** | **C** |
| **Solorzano Sullca, Benjamin** | `benjass2` | **L** | **C** | **C** | **C** | **C** |
| **Tejada Pumacayo, Yamil Jared** | `YamilTejada` | **C** | **C** | **L** | **C** | **C** |
| **Yarleque Ruiz, Cristina Marcela** | `Cris06luna` | **C** | **C** | **C** | **L** | **C** |

*Leyenda: **L** = Leader (Líder del Aspecto Técnico) | **C** = Collaborator (Colaborador en el Desarrollo)*

---

#### 5.2.3.3. Sprint Backlog 3

El objetivo principal del **Sprint 3** es construir y documentar la primera versión de los RESTful Web Services de SumaqAgro con persistencia en MySQL y autenticación JWT, y adaptar la Web Application a los nuevos flujos de autenticación, suscripción, perfil y cooperativa. Las historias seleccionadas se descompusieron en **52 tareas** (201 horas), complementadas con **3 tareas transversales** (12 horas), sumando una estimación total de **213 horas**. El seguimiento se realizó en el tablero de Jira Software del proyecto.

**URL Público del Tablero:**
[https://sumaq-agro.atlassian.net/…/boards/2](https://sumaq-agro.atlassian.net/jira/software/c/projects/DSB/boards/2)

El estado de cada tarea refleja el avance registrado en los repositorios al cierre del sprint: **Done** indica que la funcionalidad está integrada en la rama `develop`; **To-Review** indica que la funcionalidad está publicada en su rama `feature/*` y pendiente de revisión e integración; **In-Process** indica trabajo iniciado sin rama publicada completa; y **To-do** indica trabajo aún no iniciado.

| Sprint # | Sprint 3 | | | | | | |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- | :---: |
| **Story Id** | **Story Title** | **Task Id** | **Task Title** | **Task Description** | **Estimation (Hours)** | **Assigned To** | **Status** |
| **TS-02** | Servicio de autenticación JWT y Spring Security | **TSK-01** | Configuración base del backend | Crear el proyecto Spring Boot, organizar las dependencias Maven y centralizar las versiones. | 3 h | Solorzano Sullca, Benjamin | Done |
| **TS-02** | Servicio de autenticación JWT y Spring Security | **TSK-02** | Modelo de usuario y roles | Modelar el agregado `User`, la entidad `Role` y sus repositorios; sembrar los roles soportados al iniciar. | 5 h | Solorzano Sullca, Benjamin | Done |
| **TS-02** | Servicio de autenticación JWT y Spring Security | **TSK-03** | Protección de rutas con JWT | Implementar el servicio de tokens JWT y el filtro *bearer* de Spring Security para proteger los endpoints. | 5 h | Solorzano Sullca, Benjamin | Done |
| **US-10** | Registro de usuario en la plataforma (Sign Up) | **TSK-04** | Endpoint de registro | Implementar el comando de registro con contraseña cifrada (BCrypt), crear el perfil inicial y exponer `POST /api/v1/users`. | 4 h | Solorzano Sullca, Benjamin | Done |
| **US-10** | Registro de usuario en la plataforma (Sign Up) | **TSK-05** | Vista de registro en la Web App | Construir el formulario de registro con nombres del perfil, confirmación de contraseña y traducciones. | 4 h | Solorzano Sullca, Benjamin | Done |
| **US-11** | Inicio de sesión seguro (Sign In) | **TSK-06** | Endpoint de inicio de sesión | Implementar el comando de inicio de sesión y exponer `POST /api/v1/tokens` que devuelve el token JWT. | 3 h | Solorzano Sullca, Benjamin | Done |
| **US-11** | Inicio de sesión seguro (Sign In) | **TSK-07** | Sesión y guards en la Web App | Implementar el store de autenticación, el interceptor HTTP, los *guards* de sesión y rol y la vista de inicio de sesión. | 5 h | Solorzano Sullca, Benjamin | Done |
| **US-14** | Cierre de sesión seguro (Sign Out) | **TSK-08** | Cierre de sesión | Separar el cierre de sesión del estado del layout, invalidar sesiones expiradas o rechazadas y limpiar el almacenamiento local. | 2 h | Solorzano Sullca, Benjamin | Done |
| **US-12** | Consulta de catálogo de planes durante Onboarding | **TSK-09** | Modelo de suscripciones en la Web App | Definir las entidades `Plan`, `Subscription` y `Payment`, sus comandos, *assemblers*, endpoints y el store de suscripciones. | 6 h | Yarleque Ruiz, Cristina Marcela | Done |
| **US-12** | Consulta de catálogo de planes durante Onboarding | **TSK-10** | Vistas de catálogo y checkout | Construir el catálogo de planes, el flujo de selección y pago y el historial de facturación. | 5 h | Salcedo Muñoz, Andy Alfredo Hipolito | Done |
| **US-12** | Consulta de catálogo de planes durante Onboarding | **TSK-11** | Catálogo de planes en el backend | Modelar `Plan`, `Subscription` y `SubscriptionPeriod`, sembrar los planes y exponer el catálogo, la suscripción vigente y el checkout. | 5 h | Solorzano Sullca, Benjamin | To-Review |
| **US-22** | Control de cuota de parcelas según el plan | **TSK-12** | Validación de cuota en el backend | Rechazar el registro de parcelas cuando el propietario alcanza la cuota de su plan. | 2 h | Sanca Condori, Miguel | Done |
| **US-22** | Control de cuota de parcelas según el plan | **TSK-13** | Cuota activa en la Web App | Usar la cuota de la suscripción activa al registrar parcelas y restringir el acceso sin suscripción vigente. | 3 h | Solorzano Sullca, Benjamin | Done |
| **US-16** | Actualización de perfil y datos de contacto | **TSK-14** | Agregado y persistencia de perfiles | Definir los *value objects* y el agregado `Profile` con su repositorio y persistencia JPA. | 5 h | Yarleque Ruiz, Cristina Marcela | Done |
| **US-16** | Actualización de perfil y datos de contacto | **TSK-15** | Endpoints de perfil | Exponer `GET` y `PUT /api/v1/profiles/user/{userId}` con sus recursos y *assemblers*. | 3 h | Yarleque Ruiz, Cristina Marcela | Done |
| **US-16** | Actualización de perfil y datos de contacto | **TSK-16** | Edición de cuenta en la Web App | Permitir la edición en línea de los datos personales y de contacto del productor, con pruebas unitarias. | 3 h | Solorzano Sullca, Benjamin | Done |
| **US-17** | Registro e institucionalización de Cooperativa | **TSK-17** | Agregado Cooperative | Modelar el agregado `Cooperative` con socios e invitaciones y su repositorio. | 4 h | Yarleque Ruiz, Cristina Marcela | Done |
| **US-17** | Registro e institucionalización de Cooperativa | **TSK-18** | Endpoint de cooperativas | Exponer `POST /api/v1/cooperatives` con sus recursos de solicitud y respuesta. | 3 h | Yarleque Ruiz, Cristina Marcela | Done |
| **US-17** | Registro e institucionalización de Cooperativa | **TSK-19** | Flujo de registro de cooperativa | Construir en la Web App el flujo de registro de la cooperativa con validaciones. | 3 h | Solorzano Sullca, Benjamin | Done |
| **US-18** | Adición de socios al padrón de la cooperativa | **TSK-20** | Endpoints de socios e invitaciones | Exponer `POST /api/v1/cooperatives/{cooperativeId}/members` y `/invitations`. | 4 h | Yarleque Ruiz, Cristina Marcela | Done |
| **US-18** | Adición de socios al padrón de la cooperativa | **TSK-21** | Registro de socios en la Web App | Registrar socios, editar sus datos y vincular cuentas demo de productores. | 4 h | Solorzano Sullca, Benjamin | Done |
| **US-21** | Consulta del padrón de socios y sus parcelas | **TSK-22** | Asignación de agrónomos y fachada | Implementar `AgronomistAssignment`, sus endpoints y la fachada `ProfilesContextFacade` para otros contextos. | 5 h | Yarleque Ruiz, Cristina Marcela | Done |
| **US-21** | Consulta del padrón de socios y sus parcelas | **TSK-23** | Expedientes de socios | Mostrar expedientes navegables de socios con parcelas vinculadas, certificados e historial de acopio. | 4 h | Solorzano Sullca, Benjamin | Done |
| **US-21** | Consulta del padrón de socios y sus parcelas | **TSK-24** | Consulta del directorio en el backend | Exponer la consulta del directorio consolidado de socios y parcelas de una cooperativa. | 3 h | Yarleque Ruiz, Cristina Marcela | To-do |
| **US-29** | Delimitación de polígono mediante coordenadas GPS | **TSK-25** | Agregado FieldPlot | Modelar `FieldPlot` y `PlotStatus`, sus consultas, servicios y `POST`/`GET /api/v1/field-plots`. | 5 h | Sanca Condori, Miguel | Done |
| **US-29** | Delimitación de polígono mediante coordenadas GPS | **TSK-26** | Linderos GPS | Definir `GeoCoordinate` y `PlotBoundary`, calcular el área y exponer `PUT /api/v1/field-plots/{fieldPlotId}/boundary`. | 5 h | Sanca Condori, Miguel | Done |
| **US-29** | Delimitación de polígono mediante coordenadas GPS | **TSK-27** | Línea base de suelo | Registrar textura y línea base de suelo de la parcela mediante `PUT /api/v1/field-plots/{fieldPlotId}/soil-baseline`. | 3 h | Sanca Condori, Miguel | Done |
| **US-32** | Apertura de nueva campaña agrícola | **TSK-28** | Agregado CropCampaign | Modelar `CropCampaign` con fecha de siembra y cierre, su repositorio y adaptador JPA que publica eventos. | 4 h | Sanca Condori, Miguel | Done |
| **US-32** | Apertura de nueva campaña agrícola | **TSK-29** | Endpoints de campañas | Exponer `POST /api/v1/crop-campaigns`, consultas, cierres y campañas por parcela validando una sola campaña en curso. | 4 h | Sanca Condori, Miguel | Done |
| **US-33** | Seleccionar tipo de cultivo (Papa / Café) | **TSK-30** | Tipo de cultivo | Definir `CropType` y permitir seleccionarlo mediante `PATCH /api/v1/crop-campaigns/{cropCampaignId}`. | 2 h | Sanca Condori, Miguel | Done |
| **US-34** | Especificación de variedad de semilla utilizada | **TSK-31** | Variedad de semilla | Definir `SeedVariety` con su convertidor y permitir especificarla en la campaña en curso. | 2 h | Sanca Condori, Miguel | Done |
| **US-37** | Registro de egresos en insumos y fertilizantes | **TSK-32** | Libro de campaña en el backend | Modelar `CampaignLedger` y `ExpenseEntry` con su persistencia. | 5 h | Sanca Condori, Miguel | To-do |
| **US-38** | Registro de egresos en jornales y mano de obra | **TSK-33** | Endpoint de egresos por categoría | Exponer el registro de egresos por categoría (insumos, mano de obra y transporte) en la campaña. | 4 h | Sanca Condori, Miguel | To-do |
| **US-39** | Registro de egresos en transporte y flete rural | **TSK-34** | Costos de campaña en la Web App | Calcular costos de campaña y precio de equilibrio desde las entidades y el store. | 3 h | Sanca Condori, Miguel | Done |
| **TS-01** | Integración con API externa de AgroMonitoring | **TSK-35** | Registro de polígonos en AgroMonitoring | Implementar el servicio de monitoreo que registra en AgroMonitoring el polígono delimitado y lo vincula a la parcela. | 5 h | Sanca Condori, Miguel | Done |
| **TS-01** | Integración con API externa de AgroMonitoring | **TSK-36** | Importación de imágenes satelitales | Implementar `AgroMonitoringSatelliteImagery` y el comando de importación de observaciones. | 5 h | Tejada Pumacayo, Yamil Jared | To-Review |
| **US-42** | Programación de consulta de telemetría satelital | **TSK-37** | Consulta programada | Programar la consulta periódica de nuevas imágenes para las parcelas vinculadas. | 3 h | Tejada Pumacayo, Yamil Jared | To-do |
| **US-43** | Ingesta de imágenes satelitales y descarte por nubes | **TSK-38** | Agregado SatelliteObservation | Modelar la observación con `NDVI`, `NDWI` y `Percentage`, su persistencia y `GET` de observaciones. | 5 h | Tejada Pumacayo, Yamil Jared | Done |
| **US-43** | Ingesta de imágenes satelitales y descarte por nubes | **TSK-39** | Descarte por nubosidad | Evitar importaciones duplicadas mediante clave de importación y descartar imágenes con nubosidad alta. | 3 h | Tejada Pumacayo, Yamil Jared | To-Review |
| **US-45** | Consulta de alertas agroclimáticas registradas por región | **TSK-40** | Alertas y pronósticos | Implementar `AgroclimaticAlert` y `ClimateForecast` con persistencia y consulta por región. | 5 h | Tejada Pumacayo, Yamil Jared | Done |
| **US-45** | Consulta de alertas agroclimáticas registradas por región | **TSK-41** | Boletines regionales | Publicar y consultar boletines regionales mediante `/api/v1/regional-bulletins`. | 4 h | Tejada Pumacayo, Yamil Jared | Done |
| **US-48** | Registro de reportes textuales de plagas o enfermedades | **TSK-42** | Agregado PestReport | Modelar el reporte con transiciones de estado, excepciones, evento `PestReportRecordedEvent` y persistencia. | 4 h | Tejada Pumacayo, Yamil Jared | Done |
| **US-48** | Registro de reportes textuales de plagas o enfermedades | **TSK-43** | Endpoints de reportes | Exponer `POST`, `GET` y `DELETE /api/v1/pest-reports`. | 3 h | Tejada Pumacayo, Yamil Jared | Done |
| **US-52** | Confirmación de aplicación de tratamiento fitosanitario | **TSK-44** | Inspecciones de campo | Programar y completar inspecciones mediante `/api/v1/field-inspections`. | 4 h | Tejada Pumacayo, Yamil Jared | Done |
| **US-52** | Confirmación de aplicación de tratamiento fitosanitario | **TSK-45** | Recetas y confirmación de aplicación | Emitir recetas técnicas y confirmar su aplicación con `PATCH /api/v1/technical-prescriptions/{id}/application`. | 4 h | Tejada Pumacayo, Yamil Jared | Done |
| **US-54** | Registro de lote de cosecha ingresado a acopio | **TSK-46** | Agregado HarvestBatch | Modelar el lote, su pesaje, persistencia y adaptador JPA que publica eventos. | 5 h | Salcedo Muñoz, Andy Alfredo Hipolito | To-Review |
| **US-54** | Registro de lote de cosecha ingresado a acopio | **TSK-47** | Endpoints de lotes | Exponer `HarvestBatchesController` para registrar y consultar lotes. | 3 h | Salcedo Muñoz, Andy Alfredo Hipolito | To-Review |
| **US-56** | Extracción y registro de muestra representativa | **TSK-48** | Registro de muestra | Implementar el comando de muestreo del lote y su validación. | 3 h | Salcedo Muñoz, Andy Alfredo Hipolito | To-Review |
| **US-59** | Asignación de score de calidad global del lote | **TSK-49** | Calificación de calidad | Implementar la graduación de papa y la catación de café, el evento `BatchGradedEvent` y su manejador. | 4 h | Salcedo Muñoz, Andy Alfredo Hipolito | To-Review |
| **US-59** | Asignación de score de calidad global del lote | **TSK-50** | Certificados y trazabilidad | Implementar `QualityCertificate`, la generación de PDF/QR y la consulta pública de trazabilidad. | 5 h | Salcedo Muñoz, Andy Alfredo Hipolito | To-Review |
| **TS-06** | Documentación de API RESTful con OpenAPI y Swagger UI | **TSK-51** | Documentación OpenAPI | Configurar SpringDoc OpenAPI y documentar los endpoints de cada contexto con anotaciones de Swagger. | 4 h | Tejada Pumacayo, Yamil Jared | Done |
| **US-05** | Demostración del producto mediante video | **TSK-52** | Video demostrativo | Grabar y editar el video de demostración de los flujos implementados en el sprint. | 2 h | Sanca Condori, Miguel | To-do |

Adicionalmente, se registraron tareas transversales que no dependen de una historia en particular, pero que son necesarias para satisfacer restricciones generales del backend:

| Task Id | Task Title | Task Description | Estimation (Hours) | Assigned To | Status |
| :---: | :--- | :--- | :---: | :--- | :---: |
| **TSK-T1** | Shared kernel | Implementar el patrón `Result`, el manejo estructurado de errores, el *exception handler* global, los *assemblers* de `ProblemDetail`, la auditoría JPA y la estrategia de nombres en *snake case* con tablas en plural. | 6 h | Sanca Condori, Miguel | Done |
| **TSK-T2** | Configuración por entornos e i18n | Definir las propiedades por entorno y los mensajes de error en inglés y español. | 2 h | Sanca Condori, Miguel | Done |
| **TSK-T3** | Separación dominio–persistencia | Separar los agregados de las entidades JPA mediante puertos de repositorio y publicador de eventos de dominio. | 4 h | Sanca Condori, Miguel | Done |

---

#### 5.2.3.4. Development Evidence for Sprint Review

En esta sección se presentan los avances de implementación del **Sprint 3**. El esfuerzo principal se concentró en el nuevo repositorio de **RESTful Web Services** (`sumaqAgro-backend`), que al cierre del sprint expone en `develop` los endpoints de los contextos **IAM**, **Profiles**, **Farming** y **Crop**, documentados con Swagger UI. Los contextos **Certification** y **Subscriptions** y la importación desde AgroMonitoring se encuentran en sus ramas `feature/*`, pendientes de revisión e integración. En la **Web Application** (`sumaqAgro-appweb`) se implementaron los flujos de autenticación, suscripción, cuenta de usuario y cooperativa, que aún consumen la Fake REST API y se conectarán a los Web Services en la siguiente iteración. En la **Landing Page** (`sumaqAgro-landing-page`) se publicaron los *releases* `v3.0.0`, `v3.1.0` y `v3.2.0`, que reestructuran el proyecto con *partials* reutilizables para el encabezado y el pie de página, extraen los íconos SVG a archivos dedicados e incorporan a los nuevos integrantes del equipo.

El equipo trabajó bajo **GitFlow**: cada funcionalidad se desarrolló en una rama `feature/<bounded-context>-<funcionalidad>` creada desde `develop` y se integró nuevamente en `develop` mediante *merge*. Todos los mensajes siguen el estándar **Conventional Commits** en inglés, con el *scope* del Bounded Context o agregado modificado. Los mensajes se conservan literalmente como están registrados en Git.

En el repositorio de RESTful Web Services se registraron **264 commits** durante el sprint; a continuación se presenta una selección de **58 commits** representativos de todos los integrantes, ordenados desde el más antiguo hasta el más reciente:

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `dymbia-opensource/sumaqAgro-backend` | `main` | `f1b07d0` | `chore: initialize SumaqAgro Spring Boot backend project` | --- | 25/10/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/project-setup` | `bd5fda9` | `chore(deps): organize Maven dependencies and centralize version properties` | --- | 26/10/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/shared` | `35ac3d6` | `feat(shared): add JPA auditing support` | --- | 26/10/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/shared` | `762fe97` | `feat(shared): implement generic Result pattern` | --- | 26/10/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/shared` | `154b9fc` | `feat(shared): add centralized REST exception handling` | --- | 26/10/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/project-configurations` | `c475d53` | `feat(pom): update project version and dependencies, add license and developer info` | --- | 29/10/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/project-configurations` | `160dd16` | `feat(configuration): add environment-specific properties` | --- | 29/10/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/project-configurations` | `0342029` | `feat(configuration): add error messages for en and es` | --- | 29/10/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/crop-health-domain-value-objects` | `176fed6` | `feat(crop-health): add NDVI and NDWI value objects with validation` | --- | 29/10/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/field-management-plots` | `5e0da0c` | `feat(field-plot): add FieldPlot aggregate` | --- | 29/10/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/crop-health-domain-aggregates` | `f0d10c2` | `feat(crop-health): add PestReport aggregate with validation and status management` | --- | 29/10/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/field-management-plots` | `0343163` | `feat(field-plot): implement FieldPlotsController for managing field plots` | --- | 31/10/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/farming-context-rename` | `28662cb` | `refactor(farming): rename fieldmanagement package to farming` | --- | 03/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/farming-crop-campaigns` | `da2fc77` | `feat(farming): add CropCampaign aggregate and Start crop campaign command` | --- | 03/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/shared-persistence` | `ed3dc04` | `feat(shared): add domain aggregate root without persistence concerns` | --- | 05/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/shared-persistence` | `1f95d91` | `feat(shared): add map, flatMap, mapError and recover to Result` | --- | 05/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/shared-persistence` | `14e6848` | `feat(shared): add problem detail and response entity assemblers` | --- | 05/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/iam-authentication` | `43db509` | `feat(iam): define supported roles and role domain entity.` | --- | 05/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/iam-authentication` | `442ed25` | `feat(iam): add JPA persistence for users and role assignments` | --- | 05/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/profiles-context` | `0f7ac4c` | `feat(profiles): add value objects for Profiles context` | --- | 06/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/profiles-context` | `ee21ef0` | `feat(profiles): add Profile aggregate, command and event from domain model` | --- | 06/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/farming-persistence` | `0262429` | `refactor(field-plot): separate domain aggregate from JPA persistence` | --- | 06/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/profiles-context` | `85e93e8` | `feat(profiles): add Cooperative aggregate with members and invitations` | --- | 06/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/iam-authentication` | `de1a26a` | `feat(iam): add BCrypt password hashing` | --- | 06/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/iam-authentication` | `4c970b0` | `feat(iam): add JWT token service` | --- | 06/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/profiles-agronomist-assignment` | `a9105dd` | `feat(profiles): add queries and repository for AgronomistAssignment` | --- | 06/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/iam-authentication` | `9a92595` | `feat(iam): implement user sign-in command` | --- | 06/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/iam-authentication` | `29d88a3` | `feat(iam): expose sign-in through the tokens endpoint` | --- | 06/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/iam-authentication` | `a9f341d` | `feat(iam): expose registration through the users endpoint` | --- | 06/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/iam-authentication` | `fba225d` | `feat(iam): secure API routes with bearer JWT authentication` | --- | 06/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/farming-crop-campaign` | `362918a` | `feat(crop-campaign): add crop campaigns controller` | --- | 07/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/harvest-certification` | `ab32cc5` | `feat(certification): add HarvestBatch aggregate` | --- | 07/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/harvest-certification` | `0c16c26` | `feat(certification): add register, weigh, sample, grade potato and cup coffee commands` | --- | 07/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/crop-pest-report` | `e41ebfe` | `feat(pest-report): add PestReport aggregate with state transitions and reconstitution` | --- | 07/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/harvest-certification` | `12bf3ec` | `feat(certification): add HarvestBatchesController` | --- | 07/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/harvest-certification` | `e26d164` | `feat(certification): add PublicTraceabilityController` | --- | 07/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/profiles-agronomist-assignment` | `1527e9f` | `feat(profiles): implement REST endpoints for user profiles` | --- | 08/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/crop-pest-report` | `a7eac6b` | `feat(pest-report): implement PestReportsController for managing pest report operations` | --- | 08/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/crop-field-inspection` | `53da853` | `feat(field-inspection): implement FieldInspection aggregate for scheduling and completing inspections` | --- | 08/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/profiles-rest-endpoints` | `80fc2f5` | `feat(profiles): add REST controller for Cooperative operations` | --- | 08/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/profiles-context-facade` | `e5ccf02` | `feat(profiles): implement ProfilesContextFacadeImpl for ACL integration` | --- | 08/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/farming-plot-boundary` | `769b44e` | `feat(farming): add endpoint to delineate the plot boundary` | --- | 09/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/crop-field-inspection` | `d05320f` | `feat(field-inspection): implement REST controller for scheduling, retrieving, and completing field inspections` | --- | 09/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/farming-plot-boundary` | `0a285c5` | `feat(farming): link delineated polygons to AgroMonitoring` | --- | 09/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/crop-technical-prescription` | `5c721a5` | `feat(crop): add TechnicalPrescription aggregate to manage pest report prescriptions` | --- | 10/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/crop-technical-prescription` | `2983457` | `feat(crop): add REST controller for managing technical prescriptions` | --- | 10/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/subscription-management` | `8f3f412` | `feat(subscriptions): add PlanCode enum to represent commercial plans` | --- | 10/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/subscription-management` | `99eb238` | `feat(subscriptions): expose the plan catalog` | --- | 10/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/harvest-certification` | `49c0d02` | `refactor(certification): extract value objects from aggregates and commands` | --- | 10/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/subscription-management` | `7fce7c0` | `feat(subscriptions): add checkout and restore the plan repository port` | --- | 10/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/crop-satelite-observation` | `c1a8e9b` | `feat(satellite-observation): add REST controller and assembler for satellite observation queries` | --- | 10/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/crop-climate-forecast` | `7c71ee1` | `feat(climate-forecast): add REST controller for retrieving climate forecasts by region` | --- | 11/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/crop-agroclimatic-alert` | `29a8584` | `feat(agroclimatic-alert): add REST controller and resource for querying agroclimatic alerts` | --- | 11/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/crop-regional-bulletin` | `147733b` | `feat(regional-bulletin): add REST controller for publishing and querying regional bulletins` | --- | 11/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/crop-agromonitoring-satellite` | `f8f37d6` | `feat(agromonitoring-satellite): implement import functionality for satellite observations` | --- | 12/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/crop-agromonitoring-satellite` | `2647bfc` | `feat(agromonitoring-satellite): enhance API documentation with Swagger annotations for import and retrieval operations` | --- | 12/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/farming-endpoints-upgrade` | `9ec3139` | `refactor(crop-campaign): replace field PUT endpoints with PATCH` | --- | 13/11/2026 |
| `dymbia-opensource/sumaqAgro-backend` | `feature/farming-soil-baseline` | `b6a5139` | `feat(field-plot): add endpoint to record the soil baseline` | --- | 13/11/2026 |

En el repositorio de la Web Application se registraron **165 commits** durante el sprint; a continuación se presenta una selección de **25 commits** representativos, ordenados desde el más antiguo hasta el más reciente:

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/seed-plan-plot-limit` | `1b0f7f8` | `feat(field-management): enhance plot registration and quota management with new UI components and improved error handling` | --- | 21/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/iam-domain` | `459f40b` | `feat(iam): define user roles and user entity` | --- | 26/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/iam-bounded-context` | `deaf27a` | `feat(iam): add authentication endpoints and API facadeb v` | --- | 27/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/iam-bounded-context` | `efae2c8` | `feat(iam): add sign-in view with validation and translations` | --- | 27/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/iam-bounded-context` | `34157f0` | `feat(iam): add sign-up view and authentication navigation` | --- | 27/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/field-management-upgrade` | `4926780` | `refactor(field-management): calculate campaign costs and breakeven price in the store` | --- | 27/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/iam-session` | `81c5d7f` | `feat(iam): add expiring mock session storage` | --- | 27/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/subscriptions-domain` | `eb1dcf3` | `feat(subscriptions): add Plan domain entity with pricing logic` | --- | 29/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/subscriptions-infrastructure` | `20bcdbd` | `feat(subscriptions): add plans and subscriptions edndpoints for HTTP requests` | --- | 30/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/subscriptions-store` | `029f938` | `feat(subscriptions): add subscriptions store` | --- | 30/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/subscriptions-paid-plans` | `c844e85` | `refactor(subscriptions): remove free plan from the domain` | --- | 30/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/iam-refactor` | `5f7d4a5` | `refactor(iam): separate sign-out from layout state` | --- | 30/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/iam-registration-ui` | `a76f986` | `feat(iam): collect profile names during registration` | --- | 30/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/profiles-account-help` | `1dfc2d9` | `feat(profiles): support updating farmer personal and contact details` | --- | 30/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/subscriptions-presentation` | `a7a432b` | `feat(subscriptions): add plans catalog with plan cards and translations` | --- | 30/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/subscriptions-presentation` | `ef74e8c` | `feat(subscriptions): add checkout view and plan selection flow` | --- | 30/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/subscriptions-presentation` | `441fa2b` | `feat(subscriptions): add billing history and cancellation view` | --- | 30/10/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/crop-health-improvements` | `75f2fa4` | `feat(advisory-directory): add AdvisoryDirectory and PlotDirectory services for managing advisor and plot data` | --- | 03/11/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/subscription-flow` | `cb09049` | `feat(subscriptions): gate workspace access on subscription validity` | --- | 10/11/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/subscription-flow` | `75402fb` | `feat(field-management): use the active subscription plot quota` | --- | 10/11/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/subscription-onboarding-flow` | `4628aa3` | `feat(iam): add language switching and refine sign-in and sign-up forms` | --- | 11/11/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/ui-improvements` | `92be170` | `feat(crop-health): reorganize the advisor consultation view` | --- | 12/11/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/ui-and-validation-issues` | `6550606` | `feat(profiles): add cooperative registration flow` | --- | 13/11/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/ui-and-validation-issues` | `26953cf` | `feat(profiles): add cooperative member registration and dossier` | --- | 13/11/2026 |
| `dymbia-opensource/sumaqAgro-appweb` | `feature/ui-and-validation-issues` | `5faa8f3` | `feat(profiles): add navigable cooperative member dossiers` | --- | 13/11/2026 |

En el repositorio de la Landing Page se registraron **17 commits** y tres *releases* durante el sprint; a continuación se presenta una selección representativa, ordenada desde el más antiguo hasta el más reciente:

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `dymbia-opensource/sumaqAgro-landing-page` | `main` | `5d7739f` | `Merge branch 'release/v3.0.0' into main` | --- | 26/10/2026 |
| `dymbia-opensource/sumaqAgro-landing-page` | `feature/project-structure-cleanup` | `5208c8e` | `feat(partials): refactor header and footer and add them to a partials folder` | --- | 02/11/2026 |
| `dymbia-opensource/sumaqAgro-landing-page` | `feature/project-structure-cleanup` | `1bbc4a0` | `refactor(assets): extract inline SVGs into dedicated files` | --- | 02/11/2026 |
| `dymbia-opensource/sumaqAgro-landing-page` | `feature/project-structure-cleanup` | `35d2b06` | `docs(readme): translate to English and update project structure` | --- | 02/11/2026 |
| `dymbia-opensource/sumaqAgro-landing-page` | `main` | `8da070b` | `Merge branch 'release/v3.1.0' into main` | --- | 02/11/2026 |
| `dymbia-opensource/sumaqAgro-landing-page` | `feature/restructured-files` | `67e598c` | `refactor(website): update file paths for scripts and legal pages` | --- | 03/11/2026 |
| `dymbia-opensource/sumaqAgro-landing-page` | `feature/restructured-files` | `27ef427` | `feat(team): add new team members and update existing profiles` | --- | 03/11/2026 |
| `dymbia-opensource/sumaqAgro-landing-page` | `feature/restructured-files` | `8d7c6a2` | `fix(landing): center team cards and keep FAQ closed by default` | --- | 04/11/2026 |
| `dymbia-opensource/sumaqAgro-landing-page` | `feature/restructured-files` | `afb1a1e` | `fix(landing): improve subscription CTA copy` | --- | 04/11/2026 |
| `dymbia-opensource/sumaqAgro-landing-page` | `feature/update-information` | `374d350` | `chore(team): update Andy Salcedo's role to Software Developer` | --- | 10/11/2026 |
| `dymbia-opensource/sumaqAgro-landing-page` | `main` | `752c5f9` | `Merge branch 'release/v3.2.0' into main` | --- | 10/11/2026 |

---

#### 5.2.3.5. Execution Evidence for Sprint Review

Durante el Sprint 3 se actualizó la Landing Page y se desarrollaron en la Web Application los flujos de ingreso, registro por rol, suscripciones y gestión de cooperativas. En paralelo, el equipo implementó los servicios Spring Boot para sustituir la API simulada del Sprint 2. Las capturas de esta sección muestran las vistas públicas que se pudieron comprobar en Cloudflare Pages y Firebase Hosting.

##### Landing Page

La pantalla de inicio presenta la propuesta de valor de SumaqAgro para productores de papa y café. Desde **View plans** se consulta el catálogo, y **Sign In** abre el acceso a la aplicación web. La versión publicada muestra tres planes, para agricultores independientes, cooperativas y asesores técnicos. Los botones de selección de plan preparan un correo de consulta.

La portada presenta la propuesta de SumaqAgro y ofrece acceso a los planes y a la demostración.

![img-1.png](assets/img/chapter-5/sprint-3/landing/img-1.png)

La vista previa del panel acompaña una explicación de los riesgos agrícolas, los costos y la falta de trazabilidad.

![img-2.png](assets/img/chapter-5/sprint-3/landing/img-2.png)

Cuatro herramientas reúnen el monitoreo satelital, el registro de costos, la certificación y las alertas.

![img-3.png](assets/img/chapter-5/sprint-3/landing/img-3.png)

La sección explica el uso de SumaqAgro en tres pasos e incluye un video demostrativo.

![img-4.png](assets/img/chapter-5/sprint-3/landing/img-4.png)

Las pestañas presentan a los agricultores independientes, las cooperativas y los asesores técnicos.

![img-5.png](assets/img/chapter-5/sprint-3/landing/img-5.png)

El catálogo compara los tres planes y permite alternar entre facturación mensual y anual.

![img-6.png](assets/img/chapter-5/sprint-3/landing/img-6.png)

La sección reúne las metas de impacto del proyecto y los testimonios publicados.

![img-7.png](assets/img/chapter-5/sprint-3/landing/img-7.png)

La presentación de Dymbia reúne su misión, su visión y los perfiles del equipo.

![img-8.png](assets/img/chapter-5/sprint-3/landing/img-8.png)

El espacio para conocer a Dymbia aparece junto a las preguntas frecuentes sobre el producto.

![img-9.png](assets/img/chapter-5/sprint-3/landing/img-9.png)

El llamado a la acción sugiere un plan según el perfil y el pie de página reúne los enlaces de contacto y soporte.

![img-10.png](assets/img/chapter-5/sprint-3/landing/img-10.png)

##### Web Application

El enlace de acceso de la Landing Page lleva a la pantalla de **inicio de sesión**, que ofrece ingreso con correo y contraseña y acceso al registro. En **Create your account**, el visitante puede seleccionar su rol de agricultor, directivo de cooperativa o asesor técnico. Las capturas corresponden a la navegación pública hasta los formularios, antes del envío de datos.

Formulario de inicio de sesión con correo y contraseña.

![img-1.png](assets/img/chapter-5/sprint-3/app-web/img-1.png)

Bandeja de diagnóstico para consultar reportes de plagas.

![img-2.png](assets/img/chapter-5/sprint-3/app-web/img-2.png)

Formulario de registro de una cooperativa.

![img-3.png](assets/img/chapter-5/sprint-3/app-web/img-3.png)

Suscripción al plan Cooperativa Pro e historial de pagos.

![img-4.png](assets/img/chapter-5/sprint-3/app-web/img-4.png)

Vista general del mapa satelital de salud del cultivo.

![img-5.png](assets/img/chapter-5/sprint-3/app-web/img-5.png)

Panel del agricultor con indicadores del cultivo y costos de producción.

![img-6.png](assets/img/chapter-5/sprint-3/app-web/img-6.png)

Vista satelital con el lindero de la parcela seleccionada.

![img-7.png](assets/img/chapter-5/sprint-3/app-web/img-7.png)

Listado de parcelas registradas y espacios disponibles del plan.

![img-8.png](assets/img/chapter-5/sprint-3/app-web/img-8.png)

Listado de campañas agrícolas y su estado.

![img-9.png](assets/img/chapter-5/sprint-3/app-web/img-9.png)

Vista de consulta al asesor y seguimiento de reportes de plagas.

![img-10.png](assets/img/chapter-5/sprint-3/app-web/img-10.png)

Sección de certificados oficiales por lote de cosecha.

![img-11.png](assets/img/chapter-5/sprint-3/app-web/img-11.png)

Vista de alertas, pronósticos y boletines por región.

![img-12.png](assets/img/chapter-5/sprint-3/app-web/img-12.png)

Configuración de la cuenta del agricultor con datos de contacto, seguridad y preferencias.

![img-13.png](assets/img/chapter-5/sprint-3/app-web/img-13.png)

Suscripción al plan Semilla e historial de pagos.

![img-14.png](assets/img/chapter-5/sprint-3/app-web/img-14.png)


##### Video de navegación

El recorrido parte de la Landing Page, muestra el catálogo de planes y continúa en la aplicación con el ingreso y la selección de rol. Para el tramo autenticado, la grabación debe mostrar un flujo completo con una cuenta de demostración, por ejemplo, el registro y la consulta posterior de una parcela o de un socio de cooperativa.

**Link del video:** [https://upcedupe-my.sharepoint.com/:v:/…?e=jj700l](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241h037_upc_edu_pe/IQCmtfzEPNwiRo3btCozGMBOAYPF8UJ4bKKLMGtK0Mrk-WE?e=jj700l)

---

#### 5.2.3.6. Services Documentation Evidence for Sprint Review

Los RESTful Web Services incorporan SpringDoc OpenAPI para exponer los contratos HTTP y consultarlos desde Swagger UI. La tabla recoge las operaciones principales del sprint, contrastadas con los controladores y recursos del backend. Los fragmentos JSON son ejemplos abreviados con datos ficticios. La columna de entrada identifica parámetros de ruta, filtros de consulta y campos principales del cuerpo. El esquema completo de cada recurso se consulta en OpenAPI.

![img-swagger.png](assets/img/chapter-5/sprint-3/swagger-img.png)

- **Repositorio de Web Services** <https://github.com/dymbia-opensource/sumaq-agro-platform>
- **Documentación del entorno configurado** <https://sumaq-agro-platform.onrender.com/swagger-ui/index.html> y <https://sumaq-agro-platform.onrender.com/v3/api-docs>.
- **Documentación para ejecución local** <http://localhost:8080/swagger-ui/index.html> y <http://localhost:8080/v3/api-docs>.

##### Operaciones por Bounded Context

Las rutas de la tabla son relativas a `/api/v1`. Las operaciones protegidas usan el encabezado `Authorization: Bearer <token>`, obtenido mediante `POST /tokens`. Los cuerpos de las solicitudes se envían en JSON.

| Contexto y acción | Verbo y ruta | Entrada | Ejemplo de respuesta |
| :--- | :--- | :--- | :--- |
| IAM · Registrar cuenta | `POST /users` | `email`, `password`, `roles` y `profile` con nombres y apellidos | `201` con la cuenta creada, por ejemplo `{"id":10,"roles":["ROLE_FARMER"]}`. |
| IAM · Iniciar sesión | `POST /tokens` | `email` y `password` | `200` con el usuario y su JWT, por ejemplo `{"id":10,"token":"<jwt>"}`. |
| Subscriptions · Consultar catálogo | `GET /plans` | Sin parámetros | `200` con planes, por ejemplo `[{"code":"SEED","monthlyPrice":49,"currency":"PEN"}]`. |
| Subscriptions · Consultar suscripción | `GET /subscriptions/me` | Cuenta autenticada | `200` con la suscripción, por ejemplo `{"planCode":"SEED","status":"ACTIVE"}`, o `204` si no existe. |
| Subscriptions · Registrar checkout | `POST /subscriptions/me/checkout` | `planCode`, `billingCycle` y `simulatedOutcome` opcional | `201` con el pago de demostración, por ejemplo `{"status":"COMPLETED","amount":49}`. El pago es simulado. |
| Subscriptions · Consultar pagos | `GET /subscriptions/me/payments` | Cuenta autenticada | `200` con el historial, por ejemplo `[]` para una cuenta sin pagos. |
| Subscriptions · Cancelar suscripción | `POST /subscriptions/me/cancel` | Cuenta autenticada | `200` con la suscripción actualizada, por ejemplo `{"id":5,"status":"CANCELLED"}`. |
| Profiles · Buscar perfil | `GET /profiles?userId=10` | `userId` como filtro | `200` con perfiles, por ejemplo `[{"id":7,"userId":10}]`. |
| Profiles · Consultar perfil | `GET /profiles/{profileId}` | `profileId` en la ruta | `200` con el perfil, por ejemplo `{"id":7,"firstName":"Ana"}`. |
| Profiles · Actualizar perfil | `PUT /profiles/{profileId}` | `profileId` y cuerpo con datos personales o de contacto | `200` con el perfil actualizado, por ejemplo `{"id":7,"firstName":"Ana"}`. |
| Profiles · Registrar cooperativa | `POST /cooperatives` | `ruc`, `businessName`, `region`, `managerUserId` y datos institucionales | `201` con la cooperativa creada, por ejemplo `{"id":4,"businessName":"Cooperativa Demo"}`. |
| Profiles · Agregar socio | `POST /cooperatives/{cooperativeId}/members` | `cooperativeId` y datos de identificación del socio | `201` con el socio registrado, por ejemplo `{"id":9,"cooperativeId":4}`. |
| Profiles · Consultar cooperativas | `GET /cooperatives?directorUserId=10` | Filtro opcional `directorUserId` | `200` con la lista, por ejemplo `[{"id":4,"managerUserId":10}]`. |
| Profiles · Consultar padrón | `GET /cooperatives/{cooperativeId}/members` | `cooperativeId` en la ruta | `200` con los socios, por ejemplo `[]` para una cooperativa sin socios. |
| Profiles · Consultar asignaciones | `GET /agronomist-assignments?plotId=8` | Filtros opcionales `plotId`, `agronomistUserId`, `producerUserId` y `cooperativeId` | `200` con las asignaciones que coinciden, por ejemplo `[]` si la parcela todavía no tiene asesor. |
| Farming · Registrar parcela | `POST /field-plots` | `ownerUserId`, `name`, `region`, `areaHectares` y referencias cooperativas si aplican | `201` con la parcela creada, por ejemplo `{"id":8,"name":"Parcela Demo"}`. |
| Farming · Listar parcelas del titular | `GET /field-plots?ownerUserId=10` | `ownerUserId` | `200` con las parcelas, por ejemplo `[{"id":8,"ownerUserId":10}]`. |
| Farming · Consultar parcela | `GET /field-plots/{fieldPlotId}` | `fieldPlotId` en la ruta | `200` con los datos de la parcela, por ejemplo `{"id":8,"areaHectares":1.2}`. |
| Farming · Delimitar parcela | `PUT /field-plots/{fieldPlotId}/polygon` | `fieldPlotId` y lista `coordinates` | `200` con la parcela y su lindero. Cada elemento de `boundary` contiene `latitude` y `longitude`. |
| Farming · Abrir campaña | `POST /crop-campaigns` | `fieldPlotId`, `season`, `cropType`, `seedVariety`, `customSeedVariety` y `sowingDate` | `201` con la campaña creada, por ejemplo `{"id":12,"fieldPlotId":8}`. |
| Farming · Listar campañas de una parcela | `GET /field-plots/{fieldPlotId}/crop-campaigns` | `fieldPlotId` en la ruta | `200` con las campañas, por ejemplo `[{"id":12,"fieldPlotId":8}]`. |
| Crop · Consultar observaciones | `GET /satellite-observations?plotId=8` | `plotId` | `200` con observaciones registradas, por ejemplo `[{"plotId":8,"ndviMean":0.58,"ndwiMean":0.18}]`. |
| Crop · Consultar alertas | `GET /agroclimatic-alerts?region=Apurimac` | `region` | `200` con alertas de la región, por ejemplo `[]` cuando no hay registros. |
| Crop · Registrar reporte de plaga | `POST /pest-reports` | `plotId`, `reporterId`, `description` y `severity` | `201` con el reporte, por ejemplo `{"id":21,"plotId":8,"status":"PENDING"}`. |
| Crop · Consultar reportes | `GET /pest-reports?plotId=8` | `plotId` | `200` con los reportes de la parcela, por ejemplo `[{"id":21,"plotId":8}]`. |
| Crop · Eliminar reporte | `DELETE /pest-reports/{pestReportId}` | `pestReportId` en la ruta | `200` con un mensaje en el campo `message` cuando se elimina el reporte. |
| Crop · Programar inspección | `POST /field-inspections` | `pestReportId`, `agronomistId` y `scheduledAt` | `201` con la inspección creada, por ejemplo `{"id":22,"pestReportId":21}`. |
| Crop · Completar inspección | `PATCH /field-inspections/{fieldInspectionId}/completion` | `fieldInspectionId` y cuerpo con `findings` | `200` con la inspección actualizada, por ejemplo `{"id":22,"findings":"Manchas en cinco plantas"}`. |
| Crop · Emitir receta técnica | `POST /technical-prescriptions` | `pestReportId`, `agronomistId`, `product`, `dosage`, `instructions` y `applicationDate` | `201` con la receta registrada, por ejemplo `{"id":23,"pestReportId":21}`. |
| Certification · Registrar lote | `POST /harvest-batches` | `batchCode`, `cooperativeId`, `memberId`, `plotId`, `cropType` y `harvestedOn` | `201` con el lote, por ejemplo `{"id":30,"batchCode":"LOTE-DEMO","status":"PENDING"}`. |
| Certification · Registrar pesaje | `POST /harvest-batches/{harvestBatchId}/weight` | `harvestBatchId`, `grossWeightKg` y `tareKg` | `200` con el lote actualizado, por ejemplo `{"id":30,"netWeightKg":95}`. |
| Certification · Emitir certificado | `POST /quality-certificates` | Cuerpo con `certificateNumber`, `harvestBatchId` e `issuedByUserId` | `201` con el certificado y su huella, por ejemplo `{"certificateNumber":"CERT-DEMO","certificateHash":"…"}`. |
| Certification · Verificar trazabilidad | `GET /public/traceability?number=CERT-DEMO&hash=<hash>` | Número y huella del certificado | `200` con el resultado de la verificación, por ejemplo `{"certificateNumber":"CERT-DEMO","authentic":true}`. |

Los contratos se contrastaron con el código disponible para la revisión de AV2. Parte de las operaciones de Subscriptions y Certification se desarrolló en ramas del sprint y su integración en `develop` aparece después del corte del 13 de noviembre. La tabla documenta su implementación en el código y su disponibilidad pública queda por validar.

##### Interacción con Swagger UI

Se probó la operación `POST /api/v1/tokens` en Swagger UI con una cuenta de demostración. El servicio respondió con el código HTTP `200` y generó un token JWT, lo que confirma el funcionamiento del endpoint de autenticación. Por seguridad, la captura oculta el correo, la contraseña y el valor del token.
![img-swagger-token.png](assets/img/chapter-5/sprint-3/swagger-token.png)

##### Commits relacionados con la documentación de servicios

| Commit | Fecha | Evidencia |
| :--- | :--- | :--- |
| [https://github.com/…/commit/29d88a3](https://github.com/dymbia-opensource/sumaq-agro-platform/commit/29d88a3) | 06/11/2026 | Incorpora el controlador REST para la emisión del token de sesión. |
| [https://github.com/…/commit/a9f341d](https://github.com/dymbia-opensource/sumaq-agro-platform/commit/a9f341d) | 06/11/2026 | Incorpora el controlador REST de registro de cuentas. |
| [https://github.com/…/commit/1527e9f](https://github.com/dymbia-opensource/sumaq-agro-platform/commit/1527e9f) | 08/11/2026 | Incorpora los endpoints REST de perfiles. |
| [https://github.com/…/commit/2647bfc](https://github.com/dymbia-opensource/sumaq-agro-platform/commit/2647bfc) | 12/11/2026 | Añade anotaciones Swagger para las operaciones de importación y consulta satelital en la rama `feature/crop-agromonitoring-satellite`. |

---

#### 5.2.3.7. Software Deployment Evidence for Sprint Review

La entrega de AV2 comprende tres productos digitales y una base de datos MySQL. Se comprobó el acceso público a la Landing Page y a la pantalla de ingreso de la Web Application. El despliegue de los RESTful Web Services en Render aparece como exitoso y el endpoint de autenticación respondió con HTTP `200` en Swagger UI. La conexión entre los servicios web y la base de datos de Azure no se verificó.

##### Landing Page en Cloudflare Pages

1. Se reorganizó el sitio estático bajo el directorio `public/`, con sus páginas legales, estilos, scripts y recursos.
2. La versión [https://github.com/…/tree/v3.2.0](https://github.com/dymbia-opensource/sumaq-agro-website/tree/v3.2.0) se integró en `main` mediante el commit [https://github.com/…/commit/752c5f9](https://github.com/dymbia-opensource/sumaq-agro-website/commit/752c5f9).
3. Se comprobó el acceso al sitio publicado y el destino de **Sign In**, que conduce a Firebase Hosting. La captura del panel muestra un despliegue de producción desde `main`, con el commit `9635011`, procedente de `release/v3.0.1`; por ello, no acredita por sí sola el despliegue de `v3.2.0`.
   ![img-cloudflare.png](assets/img/chapter-5/sprint-3/despliegue/img-cloudflare.png)
##### Web Application en Firebase Hosting

1. El proyecto `sumaqagro-appweb` está vinculado mediante `.firebaserc`. La compilación con `npm run build` genera el contenido en `dist/sumaqAgro-appweb/browser`, directorio indicado en `firebase.json`.
2. La publicación usa `firebase deploy --only hosting`. Firebase redirige las rutas internas a `index.html`, de modo que Angular resuelva enlaces como `/demo-access`.
3. Se comprobó la ruta publicada de acceso y su redirección al formulario de inicio de sesión. El commit [https://github.com/…/commit/e70e5ff](https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/e70e5ff) configura el backend de Render en la rama `feature/update-frontend`; la captura de Firebase Hosting no permite confirmar si esa versión está desplegada.
   ![img-firebase.png](assets/img/chapter-5/sprint-3/despliegue/img-firebase.png)


##### RESTful Web Services en Render

1. El commit [https://github.com/…/commit/6526e03](https://github.com/dymbia-opensource/sumaq-agro-platform/commit/6526e03), del 14 de noviembre, incorpora el `Dockerfile` de Render. La primera etapa ejecuta Maven para generar `platform-1.0.0.jar`. La segunda ejecuta el artefacto con `SERVER_PORT=10000`.
2. Para usar la conexión MySQL de producción se debe activar el perfil con `SPRING_PROFILES_ACTIVE=prod`. Este perfil lee las variables de entorno de la base de datos, JWT, CORS y AgroMonitoring. `FRONTEND_ORIGIN` debe coincidir con el origen publicado de Firebase.
3. El panel de Render muestra un despliegue exitoso desde el commit `2bfab12` y los registros indican que el servicio quedó disponible. Además, `POST /api/v1/tokens` respondió con HTTP `200` en Swagger UI, como se evidencia en la sección 5.2.3.6.
   ![img-rende.png](assets/img/chapter-5/sprint-3/despliegue/img-rende.png)

##### Base de datos en Microsoft Azure

El servidor flexible de Azure Database for MySQL aparece en estado `Ready` y tiene habilitado el acceso público mediante direcciones IP permitidas. La captura documenta la configuración del servicio de base de datos; por sí sola, no confirma que el backend desplegado se haya conectado correctamente.
![img-microsoft-azure.png](assets/img/chapter-5/sprint-3/despliegue/img-microsoft-azure.png)

##### Rutas de acceso del entorno AV2

| Componente | Ruta |
| :--- | :--- |
| Landing Page | <https://sumaqagro-landing-page.pages.dev/> |
| Web Application | <https://sumaqagro-appweb.web.app/demo-access> |
| RESTful Web Services (Render / Swagger UI) | <https://sumaq-agro-platform.onrender.com/swagger-ui/index.html> |
| Base de datos (Azure MySQL) | `sumaqagro-mysql.mysql.database.azure.com:3306` |

---

#### 5.2.3.8. Team Collaboration Insights during Sprint

El equipo organizó la implementación de los servicios por Bounded Context, según la matriz LACX de la sección 5.2.3.2. El trabajo en la aplicación web incluyó autenticación, cambios de perfil, suscripciones, cooperativas y ajustes en los flujos de Crop. La Landing Page concentró cambios de estructura, componentes compartidos y contenido del equipo. Los historiales de GitHub permiten seguir esos cambios por producto y los gráficos de **Insights → Contributors** muestran la actividad de la rama predeterminada.

| Integrante | Landing Page | Web Application | Web Services |
| :--- | ---: | ---: | ---: |
| Benjamin Solorzano | 17 | 98 | 41 |
| Miguel Sanca | 0 | 24 | 80 |
| Yamil Tejada | 0 | 11 | 83 |
| Andy Salcedo | 0 | 5 | 23 |
| Cristina Yarleque | 0 | 27 | 55 |
| **Total** | **17** | **165** | **282** |

Los datos de la tabla se obtuvieron con `git shortlog` sobre `origin/develop`, contando los commits que no son *merge commits* y cuya fecha está entre el 19 de octubre y el 13 de noviembre de 2026. El conteo refleja actividad registrada en Git; no mide por sí solo el esfuerzo ni la calidad del trabajo.
##### Landing Page


Se reorganizaron las vistas y los recursos compartidos de la Landing Page, y se actualizaron los perfiles del equipo.
![img-landing-git.png](assets/img/chapter-5/sprint-3/img-landing-git.png)
##### Web Application

En la aplicación web se trabajó en los formularios de acceso, las suscripciones y las vistas de cooperativa. También se hicieron cambios para preparar su conexión con los servicios Spring Boot.
![img-app-git.png](assets/img/chapter-5/sprint-3/img-app-git.png)
##### RESTful Web Services

En los servicios web se avanzó en los Bounded Contexts IAM, Farming, Crop, Profiles, Certification y Subscriptions, incluida la integración satelital. La matriz LACX y las evidencias de desarrollo de la sección 5.2.3.4 muestran cómo se organizó ese trabajo.
![img-backend-git.png](assets/img/chapter-5/sprint-3/img-backend-git.png)

### 5.2.4. Sprint 4

#### 5.2.4.1. Sprint Planning 4

El **Sprint 4** comprende el periodo del **16 de noviembre al 4 de diciembre de 2026**, según la planificación registrada en Jira. El equipo **Dymbia** concentra esta iteración en los flujos de suscripción, gestión de socios y asesores, costos de campaña, monitoreo y certificación de cosechas para la entrega **TB2**. Participan **Olivares Lao, Gustavo Alonso; Sanca Condori, Miguel; Tejada Pumacayo, Yamil Jared; Torres Huaman, Alexis Calin; y Yarleque Ruiz, Cristina Marcela**.

| Sprint # | Sprint 4 |
| :--- | :--- |
| **Sprint Planning Background** | |
| Date | 2026-11-16 |
| Time | 01:00 PM (hora de inicio del sprint registrada en Jira, hora de Lima) |
| Location | Jira Software / GitHub |
| Prepared By | Tejada Pumacayo, Yamil Jared |
| Attendees (to planning meeting) | Olivares Lao, Gustavo Alonso / Sanca Condori, Miguel / Tejada Pumacayo, Yamil Jared / Torres Huaman, Alexis Calin / Yarleque Ruiz, Cristina Marcela |
| Sprint 3 Review Summary | Se desarrolló la primera base de los RESTful Web Services con autenticación, perfiles, cooperativas, parcelas, campañas y operaciones de Crop y Certification, junto con su documentación OpenAPI. La Web Application incorporó los flujos de acceso, suscripción y gestión de cooperativas, y se actualizó la Landing Page. Para la siguiente iteración se requiere consolidar la conexión de las vistas con los servicios persistentes y continuar las historias pendientes de los sprints anteriores. |
| Sprint 3 Retrospective Summary | La revisión del trabajo anterior identificó diferencias entre los estados de las tareas, la integración de las ramas y las funcionalidades disponibles en la aplicación. Para el Sprint 4 se prioriza coordinar los contratos entre frontend y backend, mantener los mismos identificadores y criterios de aceptación en Jira y el informe, y revisar los recorridos completos antes de cerrar las historias. La distribución por aspectos mantiene la responsabilidad de cada funcionalidad desde sus reglas de dominio hasta su uso en la Web Application. |
| **Sprint Goal & User Stories** | |
| Sprint 4 Goal | Our focus is on enabling subscribed farmers and cooperative managers to manage campaign costs and obtain verifiable harvest quality certificates. We believe it delivers clearer production cost information to farmers and documented evidence of harvest quality to cooperative managers, supporting negotiations outside the platform. This will be confirmed when a user can activate a subscription after an approved payment, a farmer can record campaign expenses, calculate the break-even price and download a financial report, and a cooperative manager can issue a PDF quality certificate whose QR code opens its public verification. |
| Sprint 4 Velocity | 128 Story Points planificados |
| Sum of Story Points | 128 Story Points |

El alcance seleccionado en Jira comprende **27 historias: 23 User Stories y 4 Technical Stories**. Incluye la continuidad de **US-05, US-24, US-21, US-37, US-38 y US-42**, que quedaron pendientes de iteraciones anteriores y conservan sus identificadores. La siguiente tabla utiliza los títulos y estimaciones del Product Backlog del Capítulo III.

| Aspecto | Story ID | Título | Story Points |
| :--- | :---: | :--- | :---: |
| IAM | **US-13** | Recuperación de contraseña olvidada | 3 |
| IAM | **US-15** | Configuración de verificación de dos factores (2FA) | 5 |
| Subscriptions | **US-23** | Selección de plan y ciclo de facturación | 3 |
| Subscriptions | **US-24** | Procesamiento de pagos mediante Mercado Pago | 5 |
| Subscriptions | **US-25** | Activación o renovación de membresía y límites del plan | 3 |
| Subscriptions | **US-26** | Cancelación de renovación y consulta de vigencia | 2 |
| Subscriptions | **US-27** | Historial de facturación y descarga de comprobantes | 3 |
| Subscriptions | **TS-07** | Integración con Mercado Pago Checkout Pro y conciliación de pagos | 8 |
| Profiles | **US-19** | Invitación y vinculación de asesores agrónomos por correo | 3 |
| Profiles | **US-20** | Asignación y reasignación de agrónomos a parcelas de socios | 5 |
| Profiles | **US-21** | Consulta del padrón de socios y sus parcelas | 3 |
| Farming | **US-31** | Registro de línea base de análisis de suelo | 3 |
| Farming | **US-35** | Cierre y congelamiento de campaña agrícola | 3 |
| Farming | **US-37** | Registro de egresos en insumos y fertilizantes | 3 |
| Farming | **US-38** | Registro de egresos en jornales y mano de obra | 3 |
| Farming | **US-40** | Estimación de rendimiento y cálculo de punto de equilibrio | 8 |
| Farming | **US-41** | Exportación de reporte financiero de campaña | 3 |
| Farming | **TS-03** | Endpoints del libro financiero para rendimiento y punto de equilibrio | 8 |
| Farming | **TS-05** | Persistencia en localStorage y sincronización individual de gastos | 8 |
| Crop | **US-42** | Programación de consulta de telemetría satelital | 5 |
| Crop | **US-46** | Generación de alertas por pronóstico meteorológico importado | 5 |
| Crop | **US-47** | Envío de alertas agroclimáticas por correo mediante Brevo | 8 |
| Crop | **US-53** | Publicación y consulta de boletines regionales en la aplicación | 5 |
| Certification | **US-60** | Emisión y descarga de certificado de calidad en PDF con hash SHA-256 | 8 |
| Certification | **US-61** | Generación de QR de trazabilidad incorporado en el certificado PDF | 5 |
| Certification | **TS-04** | Endpoints de emisión de certificados y descarga de PDF con QR | 8 |
| Landing Page | **US-05** | Demostración del producto mediante video | 2 |
| **Total** | | | **128** |

El trabajo se organiza alrededor de los recorridos de los tres segmentos: el productor registra sus gastos y consulta el punto de equilibrio; el directivo gestiona socios y asesores y emite certificados; y el agrónomo consulta las parcelas a su cargo y publica recomendaciones regionales. Los pagos se integran mediante **Mercado Pago Checkout Pro**, los correos mediante **Brevo** y las observaciones y pronósticos mediante **AgroMonitoring**. La Web Application consume los contratos del backend para cada recorrido, mientras que la Landing Page presenta el producto y su video demostrativo.

---

#### 5.2.4.2. Aspect Leaders and Collaborators

Para el **Sprint 4**, la matriz **Leadership-and-Collaboration Matrix (LACX)** distribuye el trabajo por Bounded Context y sus vistas en la Web Application. Cada líder coordina las reglas de negocio, los servicios, los endpoints y su integración con el frontend. Los colaboradores apoyan la revisión de contratos y los recorridos que requieren información de otros contextos.

Los aspectos de esta iteración son los siguientes:

* **Aspect 1 — IAM:** recuperación de contraseña y configuración de verificación de dos factores (US-13 y US-15). Lidera **Miguel Sanca**.
* **Aspect 2 — Subscriptions & Mercado Pago:** selección del plan y ciclo, checkout, confirmación y conciliación del pago, activación o renovación, límites del plan, cancelación de renovación e historial de facturación (US-23, US-24, US-25, US-26, US-27 y TS-07). Lidera **Gustavo Olivares**.
* **Aspect 3 — Farming & Shared Kernel:** análisis de suelo, cierre de campañas, registro de gastos, rendimiento, punto de equilibrio, reporte financiero y sincronización individual de gastos registrados en localStorage (US-31, US-35, US-37, US-38, US-40, US-41, TS-03 y TS-05). Lidera **Miguel Sanca**.
* **Aspect 4 — Crop & AgroMonitoring:** consulta de telemetría satelital, alertas a partir del pronóstico importado, correos de alertas mediante Brevo y boletines regionales dentro de la aplicación (US-42, US-46, US-47 y US-53). Lidera **Yamil Tejada**.
* **Aspect 5 — Profiles & Cooperatives:** invitación y vinculación de agrónomos por correo, asignación y reasignación a parcelas, y consulta del padrón de socios y sus parcelas (US-19, US-20 y US-21). Lidera **Cristina Yarleque**.
* **Aspect 6 — Certification:** emisión y descarga de certificados PDF con hash SHA-256 y QR para su verificación pública (US-60, US-61 y TS-04). Lidera **Alexis Torres**.

La demostración del producto en la Landing Page (US-05) es una responsabilidad compartida: cada líder aporta el recorrido de su aspecto para el video. La revisión de los flujos completos, la documentación de los endpoints y las evidencias de despliegue también se coordinan entre los responsables de backend y frontend.

##### Leadership-and-Collaboration Matrix (LACX) — Sprint 4

| Team Member (Last Name, First Name) | GitHub Username | Aspect 1: IAM | Aspect 2: Subscriptions & Mercado Pago | Aspect 3: Farming & Shared Kernel | Aspect 4: Crop & AgroMonitoring | Aspect 5: Profiles & Cooperatives | Aspect 6: Certification |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Olivares Lao, Gustavo Alonso** | <https://github.com/GeGuMaGu25> | **C** | **L** | **C** | **C** | **C** | **C** |
| **Sanca Condori, Miguel** | <https://github.com/MiguelSanca> | **L** | **C** | **L** | **C** | **C** | **C** |
| **Tejada Pumacayo, Yamil Jared** | <https://github.com/YamilTejada> | **C** | **C** | **C** | **L** | **C** | **C** |
| **Torres Huaman, Alexis Calin** | <https://github.com/ALEXIS-TORRES-1301> | **C** | **C** | **C** | **C** | **C** | **L** |
| **Yarleque Ruiz, Cristina Marcela** | <https://github.com/Cris06luna> | **C** | **C** | **C** | **C** | **L** | **C** |

*Leyenda: **L** = Leader (Líder del Aspecto Técnico); **C** = Collaborator (Colaborador en el Desarrollo).*

---

#### 5.2.4.3. Sprint Backlog 4

El Sprint Backlog 4 descompone las **27 historias seleccionadas en 54 tareas**, con una estimación de **218 horas**. Las tareas se distribuyen según la matriz LACX de la sección 5.2.4.2: Miguel asume IAM y Farming; Gustavo, Subscriptions; Cristina, Profiles; Yamil, Crop; y Alexis, Certification. El video del producto se coordina entre los responsables de los distintos recorridos.

El seguimiento de las historias se realiza en el tablero Jira de SumaqAgro. Las historias trasladadas desde sprints anteriores mantienen su identificador; los códigos `TSK-S4-xx` identifican su desglose de tareas en este informe.

El estado técnico se presenta con corte al **3 de diciembre de 2026**. **Done** indica que la tarea está implementada y su validación ha sido confirmada por el equipo; **To-do** identifica trabajo o comprobaciones pendientes. Las horas son estimaciones de planificación y no representan tiempo registrado de ejecución.

| Sprint # | Sprint 4 | | | | | | |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- | :---: |
| **Story Id** | **Story Title** | **Task Id** | **Task Title** | **Task Description** | **Estimation (Hours)** | **Assigned To** | **Status** |
| **US-13** | Recuperación de contraseña olvidada | **TSK-S4-01** | Recuperación de contraseña | Generar y almacenar el hash del token temporal, enviar el enlace por correo y restablecer la contraseña mediante los endpoints de recuperación. | 5 h | Sanca Condori, Miguel | Done |
| **US-13** | Recuperación de contraseña olvidada | **TSK-S4-02** | Vigencia y recorrido de recuperación | Validar el recorrido de recuperación desde el correo hasta el nuevo inicio de sesión, con un token de vigencia de 30 minutos y rechazo de enlaces vencidos o ya utilizados. | 3 h | Sanca Condori, Miguel | Done |
| **US-15** | Configuración de verificación de dos factores (2FA) | **TSK-S4-03** | Configuración de segundo factor | Implementar el alta del segundo factor y la confirmación del código de vinculación conforme a los criterios de la historia. | 6 h | Sanca Condori, Miguel | To-do |
| **US-15** | Configuración de verificación de dos factores (2FA) | **TSK-S4-04** | Verificación durante el acceso | Integrar el desafío de segundo factor en el inicio de sesión y comprobar el rechazo de códigos incorrectos. | 5 h | Sanca Condori, Miguel | To-do |
| **US-23** | Selección de plan y ciclo de facturación | **TSK-S4-05** | Selección de plan y ciclo | Conectar el catálogo con los planes compatibles con el rol y calcular la tarifa según el ciclo seleccionado. | 3 h | Olivares Lao, Gustavo Alonso | Done |
| **US-23** | Selección de plan y ciclo de facturación | **TSK-S4-06** | Apertura del checkout | Solicitar la sesión de pago al backend y abrir Mercado Pago en otra pestaña, conservando la referencia de la operación. | 4 h | Olivares Lao, Gustavo Alonso | Done |
| **US-24** | Procesamiento de pagos mediante Mercado Pago | **TSK-S4-07** | Registro del estado del pago | Consultar el pago en Mercado Pago y representar los resultados aprobado, rechazado y pendiente sin activar una suscripción por el solo retorno del navegador. | 5 h | Olivares Lao, Gustavo Alonso | Done |
| **US-24** | Procesamiento de pagos mediante Mercado Pago | **TSK-S4-08** | Resultado de pago en la Web App | Mostrar el resultado y conciliar el pago desde la pestaña original antes de dirigir al usuario a su espacio de trabajo. | 4 h | Olivares Lao, Gustavo Alonso | Done |
| **US-25** | Activación o renovación de membresía y límites del plan | **TSK-S4-09** | Activación y renovación | Aplicar el pago confirmado a la suscripción, establecer su periodo y evitar que el mismo pago se aplique dos veces. | 5 h | Olivares Lao, Gustavo Alonso | Done |
| **US-25** | Activación o renovación de membresía y límites del plan | **TSK-S4-10** | Límites del plan activo | Actualizar la suscripción consultada por el frontend y utilizar su cuota en el registro de parcelas. | 3 h | Olivares Lao, Gustavo Alonso | Done |
| **US-26** | Cancelación de renovación y consulta de vigencia | **TSK-S4-11** | Cancelación de renovación | Registrar la cancelación de la renovación conservando la fecha de término del periodo pagado. | 3 h | Olivares Lao, Gustavo Alonso | Done |
| **US-26** | Cancelación de renovación y consulta de vigencia | **TSK-S4-12** | Consulta de vigencia | Mostrar la confirmación de cancelación y la fecha de acceso, y comprobar la vigencia de la suscripción por fecha. | 3 h | Olivares Lao, Gustavo Alonso | Done |
| **US-27** | Historial de facturación y descarga de comprobantes | **TSK-S4-13** | Historial de pagos | Consultar y mostrar los pagos del usuario con referencia, fecha, monto y estado. | 3 h | Olivares Lao, Gustavo Alonso | Done |
| **US-27** | Historial de facturación y descarga de comprobantes | **TSK-S4-14** | Descarga del recibo | Generar en la Web App un recibo PDF a partir de un pago completado y descargarlo desde el historial. | 3 h | Olivares Lao, Gustavo Alonso | Done |
| **TS-07** | Integración con Mercado Pago Checkout Pro y conciliación de pagos | **TSK-S4-15** | Adaptador de Mercado Pago | Crear la preferencia de Checkout Pro mediante el puerto de pagos y las credenciales configuradas en el servidor. | 5 h | Olivares Lao, Gustavo Alonso | Done |
| **TS-07** | Integración con Mercado Pago Checkout Pro y conciliación de pagos | **TSK-S4-16** | Confirmación y conciliación | Consultar el pago al proveedor desde la confirmación, conciliación o notificación y validar propietario, referencia, monto y moneda antes de aplicarlo. | 6 h | Olivares Lao, Gustavo Alonso | Done |
| **US-19** | Invitación y vinculación de asesores agrónomos por correo | **TSK-S4-17** | Invitación por correo | Persistir la invitación y enviar el enlace con Brevo; vincular inmediatamente al agrónomo con cuenta existente y aceptar la invitación al registrarse una cuenta nueva con ese correo. | 5 h | Yarleque Ruiz, Cristina Marcela | Done |
| **US-19** | Invitación y vinculación de asesores agrónomos por correo | **TSK-S4-18** | Equipo técnico en la Web App | Mostrar invitaciones pendientes y aceptadas, registrar nuevas invitaciones y presentar al asesor vinculado al equipo técnico. | 4 h | Yarleque Ruiz, Cristina Marcela | Done |
| **US-20** | Asignación y reasignación de agrónomos a parcelas de socios | **TSK-S4-19** | Asignación y reasignación | Asignar y reemplazar al agrónomo responsable de una parcela, validando que pertenezca al equipo técnico y que el directivo gestione la cooperativa. | 5 h | Yarleque Ruiz, Cristina Marcela | Done |
| **US-20** | Asignación y reasignación de agrónomos a parcelas de socios | **TSK-S4-20** | Selección del asesor en la Web App | Cargar los asesores disponibles y enviar la asignación o reasignación desde la parcela del socio. | 3 h | Yarleque Ruiz, Cristina Marcela | Done |
| **US-21** | Consulta del padrón de socios y sus parcelas | **TSK-S4-21** | Padrón y parcelas vinculadas | Consultar los socios de la cooperativa y recuperar las parcelas de las cuentas de productores vinculadas. | 4 h | Yarleque Ruiz, Cristina Marcela | Done |
| **US-21** | Consulta del padrón de socios y sus parcelas | **TSK-S4-22** | Búsqueda y filtro del padrón | Permitir búsqueda por nombre o DNI, filtro por estado y consulta de las parcelas del socio seleccionado. | 4 h | Yarleque Ruiz, Cristina Marcela | Done |
| **US-31** | Registro de línea base de análisis de suelo | **TSK-S4-23** | Registro de línea base | Guardar pH, textura y materia orgánica mediante el formulario de suelo y PUT /api/v1/field-plots/{fieldPlotId}/soil-baseline, con validación de los valores. | 4 h | Sanca Condori, Miguel | Done |
| **US-31** | Registro de línea base de análisis de suelo | **TSK-S4-24** | Recomendaciones de suelo | Mostrar la recomendación de encalado cuando el pH esté por debajo del umbral del cultivo y el aviso de materia orgánica baja en la ficha de la parcela. | 3 h | Sanca Condori, Miguel | Done |
| **US-35** | Cierre y congelamiento de campaña agrícola | **TSK-S4-25** | Cierre de campaña | Cerrar la campaña mediante POST /api/v1/crop-campaigns/{cropCampaignId}/closures y publicar el evento de cierre. | 3 h | Sanca Condori, Miguel | Done |
| **US-35** | Cierre y congelamiento de campaña agrícola | **TSK-S4-26** | Congelamiento del libro | Procesar el cierre para congelar el libro financiero y rechazar nuevos movimientos cuando ya está cerrado. | 4 h | Sanca Condori, Miguel | Done |
| **US-37** | Registro de egresos en insumos y fertilizantes | **TSK-S4-27** | Persistencia de egresos | Registrar los egresos de insumos y fertilizantes en el libro de campaña con categoría, importe, fecha y descripción. | 5 h | Sanca Condori, Miguel | Done |
| **US-37** | Registro de egresos en insumos y fertilizantes | **TSK-S4-28** | Formulario de insumos | Enviar los gastos de insumos desde la Web App y actualizar los movimientos y el total de inversión del libro. | 3 h | Sanca Condori, Miguel | Done |
| **US-38** | Registro de egresos en jornales y mano de obra | **TSK-S4-29** | Egresos de mano de obra | Registrar gastos de jornales y mano de obra en la categoría LABOR del libro financiero. | 4 h | Sanca Condori, Miguel | Done |
| **US-38** | Registro de egresos en jornales y mano de obra | **TSK-S4-30** | Formulario de jornales | Conectar el registro de mano de obra con los servicios del libro y reflejar el gasto en el resumen de costos. | 3 h | Sanca Condori, Miguel | Done |
| **US-40** | Estimación de rendimiento y cálculo de punto de equilibrio | **TSK-S4-31** | Rendimiento y punto de equilibrio | Calcular el precio de equilibrio a partir del total de costos y el rendimiento registrado, validando los datos necesarios. | 5 h | Sanca Condori, Miguel | Done |
| **US-40** | Estimación de rendimiento y cálculo de punto de equilibrio | **TSK-S4-32** | Consulta del resultado financiero | Mostrar inversión, rendimiento y precio de equilibrio en las vistas de finanzas con los datos del libro de campaña. | 4 h | Sanca Condori, Miguel | Done |
| **US-41** | Exportación de reporte financiero de campaña | **TSK-S4-33** | Reporte financiero PDF | Construir y descargar el PDF con desglose por categoría, inversión y punto de equilibrio desde los datos del libro. | 4 h | Sanca Condori, Miguel | Done |
| **US-41** | Exportación de reporte financiero de campaña | **TSK-S4-34** | Contenido institucional y exportación | Completar el encabezado con RUC, asociación y sello de campaña previsto en los criterios, y la exportación Excel incluida en la descripción de la historia. | 5 h | Sanca Condori, Miguel | To-do |
| **TS-03** | Endpoints del libro financiero para rendimiento y punto de equilibrio | **TSK-S4-35** | Endpoints del libro financiero | Exponer la consulta por libro y por campaña y el registro de egresos con sus recursos y transformaciones. | 5 h | Sanca Condori, Miguel | Done |
| **TS-03** | Endpoints del libro financiero para rendimiento y punto de equilibrio | **TSK-S4-36** | Endpoint de rendimiento | Procesar PUT /api/v1/campaign-ledgers/{campaignLedgerId}/yield-estimate y devolver el libro actualizado con la información necesaria para el punto de equilibrio. | 4 h | Sanca Condori, Miguel | Done |
| **TS-05** | Persistencia en localStorage y sincronización individual de gastos | **TSK-S4-37** | Cola local de gastos | Conservar los gastos sin conexión en localStorage y mostrar las operaciones pendientes de envío en la Web App. | 4 h | Sanca Condori, Miguel | Done |
| **TS-05** | Persistencia en localStorage y sincronización individual de gastos | **TSK-S4-38** | Sincronización y duplicados | Enviar cada gasto pendiente al recuperar conexión, retirar los envíos exitosos y utilizar clientSyncId para evitar registros duplicados en el backend. | 5 h | Sanca Condori, Miguel | Done |
| **US-42** | Programación de consulta de telemetría satelital | **TSK-S4-39** | Consulta satelital programada | Implementar la ejecución periódica de consultas para los polígonos vinculados, según la frecuencia definida en los criterios de aceptación. | 5 h | Tejada Pumacayo, Yamil Jared | To-do |
| **US-42** | Programación de consulta de telemetría satelital | **TSK-S4-40** | Control de cuota de consultas | Implementar la cola o limitación de solicitudes al proveedor y comprobar que la ejecución programada respete su umbral de llamadas. | 4 h | Tejada Pumacayo, Yamil Jared | To-do |
| **US-46** | Generación de alertas por pronóstico meteorológico importado | **TSK-S4-41** | Importación del pronóstico | Obtener y persistir el pronóstico de AgroMonitoring para el polígono de la parcela mediante POST /api/v1/climate-forecasts/imports. | 5 h | Tejada Pumacayo, Yamil Jared | Done |
| **US-46** | Generación de alertas por pronóstico meteorológico importado | **TSK-S4-42** | Generación de alertas regionales | Evaluar el pronóstico importado para generar alertas de heladas y estrés hídrico, y mostrar su región, severidad y vigencia en la aplicación. | 5 h | Tejada Pumacayo, Yamil Jared | Done |
| **US-47** | Envío de alertas agroclimáticas por correo mediante Brevo | **TSK-S4-43** | Destinatarios de alertas | Procesar el evento de alerta y seleccionar a los productores con parcelas en la región cuando la severidad sea HIGH o CRITICAL. | 4 h | Tejada Pumacayo, Yamil Jared | Done |
| **US-47** | Envío de alertas agroclimáticas por correo mediante Brevo | **TSK-S4-44** | Envío de correo con Brevo | Enviar el correo de alerta mediante el puerto EmailSender y el adaptador Brevo con la configuración del servidor. | 4 h | Tejada Pumacayo, Yamil Jared | Done |
| **US-53** | Publicación y consulta de boletines regionales en la aplicación | **TSK-S4-45** | Publicación de boletines | Registrar el boletín regional mediante sus comandos, servicios y endpoints para su consulta en la aplicación. | 4 h | Tejada Pumacayo, Yamil Jared | Done |
| **US-53** | Publicación y consulta de boletines regionales en la aplicación | **TSK-S4-46** | Consulta regional en la Web App | Mostrar los boletines disponibles para la región y su contenido desde las vistas de asesoría. | 3 h | Tejada Pumacayo, Yamil Jared | Done |
| **US-60** | Emisión y descarga de certificado de calidad en PDF con hash SHA-256 | **TSK-S4-47** | Emisión del certificado | Emitir el certificado de calidad del lote con número, fecha, identificador del emisor y hash SHA-256 del documento. | 5 h | Torres Huaman, Alexis Calin | Done |
| **US-60** | Emisión y descarga de certificado de calidad en PDF con hash SHA-256 | **TSK-S4-48** | Descarga del certificado PDF | Recuperar el documento por identificador y descargarlo desde la Web App con la información de calidad del lote. | 4 h | Torres Huaman, Alexis Calin | Done |
| **US-61** | Generación de QR de trazabilidad incorporado en el certificado PDF | **TSK-S4-49** | QR dentro del certificado | Construir el QR con la ruta pública de verificación e incorporarlo al PDF del certificado. | 4 h | Torres Huaman, Alexis Calin | Done |
| **US-61** | Generación de QR de trazabilidad incorporado en el certificado PDF | **TSK-S4-50** | Verificación pública | Resolver la consulta pública del certificado y presentar sus datos y estado en la página de verificación de la Web App. | 4 h | Torres Huaman, Alexis Calin | Done |
| **TS-04** | Endpoints de emisión de certificados y descarga de PDF con QR | **TSK-S4-51** | Operación de emisión | Procesar POST /api/v1/quality-certificates, validar el emisor y el lote y registrar el certificado emitido. | 4 h | Torres Huaman, Alexis Calin | Done |
| **TS-04** | Endpoints de emisión de certificados y descarga de PDF con QR | **TSK-S4-52** | Operación de descarga | Servir GET /api/v1/quality-certificates/{qualityCertificateId}/document con el documento PDF del certificado solicitado. | 4 h | Torres Huaman, Alexis Calin | Done |
| **US-05** | Demostración del producto mediante video | **TSK-S4-53** | Video en la Landing Page | Configurar el identificador QbSAPVPGZsU y su miniatura en la sección de demostración, conservando la carga del reproductor al pulsar el botón. | 2 h | Tejada Pumacayo, Yamil Jared | Done |
| **US-05** | Demostración del producto mediante video | **TSK-S4-54** | Validación de reproducción | Comprobar la reproducción del video en el sitio publicado y su disponibilidad para visitantes sin iniciar sesión. | 1 h | Tejada Pumacayo, Yamil Jared | Done |

**Total estimado: 218 horas para 54 tareas.** Los **128 Story Points** de la planificación corresponden a las historias; las horas detallan la estimación de sus tareas y no implican una conversión entre ambas unidades.

---


#### 5.2.4.4. Development Evidence for Sprint Review

Durante el Sprint 4, el trabajo en los tres productos se concentró en conectar el acceso desde el Website con los recorridos de la Web Application y la API REST. Los principales cambios abarcaron el registro de gastos y rendimientos de campaña, la conciliación de suscripciones con Mercado Pago, la gestión de socios y asesores, el monitoreo satelital y la verificación pública de certificados.

Las tablas muestran commits representativos de implementación, integración, pruebas y configuración incorporados a `develop` entre el 16 de noviembre y el 4 de diciembre de 2026. La columna Branch identifica la rama que incorporó el cambio a `develop`, según el historial de fusiones. Las fechas corresponden al registro de cada commit en hora de Lima. El símbolo — indica que el mensaje del commit carece de cuerpo.

##### Website

Los botones del catálogo de planes se actualizaron para dirigir al visitante al inicio de sesión de SumaqAgro.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| --- | --- | --- | --- | --- | --- |
| dymbia-opensource/sumaq-agro-website | `feature/plan-cta-login` | [`c295489`](https://github.com/dymbia-opensource/sumaq-agro-website/commit/c29548997e34f8c787e98e4139930ce81e2a6d4a) | feat(pricing): update plan contact links to redirect users to sign-in page | — | 2026-11-24 |

##### Web Application

La aplicación Angular incorporó la recuperación de contraseña, el registro de gastos y rendimientos mediante el libro de campaña y el flujo de pago con Mercado Pago. También se integraron la búsqueda de socios por correo, la gestión del equipo técnico y la visualización de imágenes satelitales. Se ajustaron los recorridos de certificación, se migraron las pruebas a Karma y Jasmine y se configuró el consumo de la API en Railway.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| --- | --- | --- | --- | --- | --- |
| dymbia-opensource/sumaq-agro-web-app | `feature/iam-platform-alignment` | [`0ce8be0`](https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/0ce8be02cb473f0fcf1840daf601630612d0081b) | feat(password-recovery): implement password recovery and reset API endpoints | — | 2026-11-22 |
| dymbia-opensource/sumaq-agro-web-app | `feature/farming-campaign-ledger` | [`407861e`](https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/407861efc1744482da23f6ce4532aada1b84016f) | feat(farming): record expenses and yields through the campaign ledger endpoints | — | 2026-11-22 |
| dymbia-opensource/sumaq-agro-web-app | `feature/farming-campaign-ledger` | [`4820c72`](https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/4820c72f8fa4c04c898ed7150276f30f13e1bb2f) | feat(crop): add forecast import functionality and improve UI elements | — | 2026-11-22 |
| dymbia-opensource/sumaq-agro-web-app | `feature/platform-changed-endpoints` | [`d8fba58`](https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/d8fba58170c3c79628e2be12c5b85f0e12f048a5) | fix(certification): update document retrieval and download methods to use ID | — | 2026-11-22 |
| dymbia-opensource/sumaq-agro-web-app | `feature/subscriptions-mercado-pago` | [`88558dd`](https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/88558ddb0557d9bb53a9e575da7c9ffe1bc3b3e7) | feat(subscriptions): pay with Mercado Pago and show the payment result page | — | 2026-11-23 |
| dymbia-opensource/sumaq-agro-web-app | `feature/cooperative-onboarding` | [`9d9abb0`](https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/9d9abb001fdf8b1fb37ca166a74eec88d4e1f81d) | feat(profiles): look up producers by email and link member accounts | — | 2026-11-23 |
| dymbia-opensource/sumaq-agro-web-app | `feature/cooperative-onboarding` | [`a101576`](https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/a1015766000d58d16f4db1087af1240853d39a4f) | feat(profiles): implement technical team management and invitation system | — | 2026-11-23 |
| dymbia-opensource/sumaq-agro-web-app | `feature/ui-review-fixes` | [`d4449a5`](https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/d4449a583c74c90d3cb30cf1ec304cf73c15d124) | feat(certificates): add loading indicator and improve quality category translation | — | 2026-11-23 |
| dymbia-opensource/sumaq-agro-web-app | `feature/automatic-satellite-observation-import` | [`8aa6aa9`](https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/8aa6aa97591fd252f8df2b0b12b2f07fce205431) | feat(crop): implement request for latest satellite observation import | — | 2026-11-26 |
| dymbia-opensource/sumaq-agro-web-app | `feature/satellite-index-imagery` | [`e1b8667`](https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/e1b86672d0dcea5fee42c6a4981e31b938ff72f8) | feat(crop): add satellite imagery store for managing imagery data and loading logic | — | 2026-11-26 |
| dymbia-opensource/sumaq-agro-web-app | `feature/satellite-index-imagery` | [`57f40f8`](https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/57f40f885f2e94e65673d8ae328e4940fb62920d) | feat(crop): enhance satellite imagery controls and error handling | — | 2026-11-26 |
| dymbia-opensource/sumaq-agro-web-app | `feature/public-verification-footer` | [`35d2016`](https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/35d201674ec214ed91ad9fb045eb7e16e48fc0f2) | feat(certification): show legal footer on the public certificate verification page | — | 2026-11-28 |
| dymbia-opensource/sumaq-agro-web-app | `feature/karma-jasmine-tests` | [`bc642f6`](https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/bc642f6b76bbc1059052e533371982c90d19f389) | build: replace vitest with karma and jasmine as in the reference app | — | 2026-11-28 |
| dymbia-opensource/sumaq-agro-web-app | `feature/update-endpoints` | [`c18a0b0`](https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/c18a0b0015ce03bfeb546e9c5afa7f6c3c152379) | fix(password-recovery): update endpoint URLs for password recovery requests | — | 2026-11-28 |
| dymbia-opensource/sumaq-agro-web-app | `feature/certification-verification-title` | [`d8ab265`](https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/d8ab265272e08d49ed7170cd97a6761afeacd25d) | fix(certification): keep the verification page title lines from overlapping | — | 2026-11-29 |
| dymbia-opensource/sumaq-agro-web-app | `feature/align-api-routes` | [`8cf6628`](https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/8cf6628ba527c072f80aec1dc10d3b29a81ab6ef) | fix(subscriptions): reconcile checkout payments and open the dashboard | — | 2026-11-30 |
| dymbia-opensource/sumaq-agro-web-app | `feature/update-data-agronomist` | [`b0ac8bd`](https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/b0ac8bdf46f6ec9f0fc2d97b3cb9cdf2ccae94fc) | feat(profiles): add sector field to farmer profile and update validation logic | — | 2026-12-02 |
| dymbia-opensource/sumaq-agro-web-app | `feature/update-data-agronomist` | [`8ba3558`](https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/8ba355853acbe9515db7aed4a1a53c7a1eba764a) | feat(profiles): add profile completion dialog for plot registration | — | 2026-12-02 |
| dymbia-opensource/sumaq-agro-web-app | `feature/update-footer` | [`b5cc66c`](https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/b5cc66c8c116a790be6e10b03a00c0406941f588) | feat(footer): enhance footer with API documentation links and integration details | — | 2026-12-03 |
| dymbia-opensource/sumaq-agro-web-app | `feature/config-railway-api` | [`dbe0b0b`](https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/dbe0b0b7ca6ddcf7be433ef69e9ca52bd57827e6) | fix(environment): update API base URL and add documentation link | — | 2026-12-03 |
| dymbia-opensource/sumaq-agro-web-app | `feature/flat-layer-folders` | [`616a3c0`](https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/616a3c07db065539de93e7f8978e65cfd0794b7d) | refactor: flatten domain and infrastructure folders and move routes to presentation | Follow the layout of the reference application: domain/model and infrastructure without subfolders, *-api-endpoint.ts, *-assembler.ts and *-response.ts file names, and &lt;context&gt;.routes.ts inside presentation. | 2026-12-03 |
| dymbia-opensource/sumaq-agro-web-app | `feature/stores-through-api` | [`8ebd40a`](https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/8ebd40ae3bf58e948aa1bac1c23155ae7d08b806) | refactor(farming): reach the offline queue and cost reports through the farming api | — | 2026-12-03 |
| dymbia-opensource/sumaq-agro-web-app | `feature/cooperative-members-template` | [`9d0c97b`](https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/9d0c97bc1602265433eeaea630f28d4e62ef8cf1) | fix(profiles): remove unneeded optional chaining on cooperative members | — | 2026-12-04 |

##### Web Services

El backend de Spring Boot añadió las operaciones y la persistencia del libro de campaña, la confirmación y conciliación de pagos y la gestión de invitaciones a asesores. También se incorporaron la importación de pronósticos y observaciones satelitales, las alertas por correo con Brevo y el enlace del QR de certificados a la vista pública de verificación.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
| --- | --- | --- | --- | --- | --- |
| dymbia-opensource/sumaq-agro-platform | `feature/faming-crop-campaign` | [`c257634`](https://github.com/dymbia-opensource/sumaq-agro-platform/commit/c257634ca3533274d6c3e524a191ba7f5e6bbe9f) | feat(crop-campaign): add CropCampaignId record and ExpenseCategory enum for cost ledger management | — | 2026-11-17 |
| dymbia-opensource/sumaq-agro-platform | `feature/farming-aggregates-alignment` | [`9364474`](https://github.com/dymbia-opensource/sumaq-agro-platform/commit/93644740c8cb585ddb9fd4ad3245423135136986) | refactor(farming): store the soil baseline as an embeddable and rename persistence converters | — | 2026-11-20 |
| dymbia-opensource/sumaq-agro-platform | `feature/farming-campaign-ledger` | [`1c08efa`](https://github.com/dymbia-opensource/sumaq-agro-platform/commit/1c08efad40549fecf8523dfb8602b72b402e50b3) | feat(campaign-ledger): add unit tests for Campaign Ledger | — | 2026-11-20 |
| dymbia-opensource/sumaq-agro-platform | `feature/farming-campaign-ledger` | [`03c2581`](https://github.com/dymbia-opensource/sumaq-agro-platform/commit/03c2581098857e17556014d9e2f226560668c34a) | feat(campaign-ledger): add campaign ledger REST endpoints | — | 2026-11-22 |
| dymbia-opensource/sumaq-agro-platform | `feature/farming-campaign-ledger` | [`464479a`](https://github.com/dymbia-opensource/sumaq-agro-platform/commit/464479a8373a4ef12c8efcca0d16c139f92f34a9) | feat(campaign-ledger): add command, query services and campaign event handlers | — | 2026-11-22 |
| dymbia-opensource/sumaq-agro-platform | `feature/crop-agromonitoring-weather` | [`a0f0bf0`](https://github.com/dymbia-opensource/sumaq-agro-platform/commit/a0f0bf0cef67b6bb069e16ac72f19fdf1438c034) | feat(crop): import climate forecasts and issue frost and water stress alerts | — | 2026-11-22 |
| dymbia-opensource/sumaq-agro-platform | `feature/subscriptions-mercadopago` | [`5ea4388`](https://github.com/dymbia-opensource/sumaq-agro-platform/commit/5ea43881e45a3ae7bebd91445a691cf1d5cc217a) | feat(subscriptions): pay plans with Mercado Pago and confirm payments | — | 2026-11-22 |
| dymbia-opensource/sumaq-agro-platform | `feature/profiles-brevo-invitation` | [`9bd20b4`](https://github.com/dymbia-opensource/sumaq-agro-platform/commit/9bd20b4de4ac05742d5cba0697edb6c0c8ede0aa) | feat(profiles): send the agronomist invitation email with Brevo | — | 2026-11-22 |
| dymbia-opensource/sumaq-agro-platform | `feature/crop-email-alerts` | [`eafb866`](https://github.com/dymbia-opensource/sumaq-agro-platform/commit/eafb8661bda4c72edf2feaff7a4b03b8d41cf23a) | feat(crop): email serious agroclimatic alerts to the producers of the region | — | 2026-11-22 |
| dymbia-opensource/sumaq-agro-platform | `feature/notifications-brevo-only` | [`74e1655`](https://github.com/dymbia-opensource/sumaq-agro-platform/commit/74e1655a496d20ec99e173ac91b872987e33ad7d) | refactor(notifications): remove Twilio and keep alerts by email with Brevo | — | 2026-11-22 |
| dymbia-opensource/sumaq-agro-platform | `feature/cooperative-onboarding` | [`153d7b4`](https://github.com/dymbia-opensource/sumaq-agro-platform/commit/153d7b46ea8b28506ca3ed3874af02fb0e681362) | feat(profiles): link members by email, list the technical team and look up producers for the director | — | 2026-11-23 |
| dymbia-opensource/sumaq-agro-platform | `feature/cooperative-onboarding` | [`6265274`](https://github.com/dymbia-opensource/sumaq-agro-platform/commit/62652741bc8bc223050f7bc7a95205cd511eb0c8) | feat(profiles): implement acceptance of agronomist invitations to join cooperative teams | — | 2026-11-23 |
| dymbia-opensource/sumaq-agro-platform | `feature/api-hardening` | [`9d0de73`](https://github.com/dymbia-opensource/sumaq-agro-platform/commit/9d0de737db93c46d6439b63c011660d818c8cd7c) | fix(api): secure the director endpoints, hide private profile data and document every endpoint in Swagger | — | 2026-11-24 |
| dymbia-opensource/sumaq-agro-platform | `feature/automatic-satellite-observation-import` | [`1671961`](https://github.com/dymbia-opensource/sumaq-agro-platform/commit/16719617097b17bd0133bbcef87cdc27cbc5ad24) | feat(crop): add endpoint to import the latest satellite observation for a plot | — | 2026-11-26 |
| dymbia-opensource/sumaq-agro-platform | `feature/satellite-index-imagery` | [`e87358c`](https://github.com/dymbia-opensource/sumaq-agro-platform/commit/e87358c720c66b958a4de27d9472b06efba90963) | feat(crop): implement controller and resource for satellite observation imagery retrieval | — | 2026-11-26 |
| dymbia-opensource/sumaq-agro-platform | `feature/field-plot-polygon-integration-event` | [`2b2d381`](https://github.com/dymbia-opensource/sumaq-agro-platform/commit/2b2d3819d918bb3b11da8dc1fb23fbaf1cf1002a) | feat(farming): publish the field plot polygon linked integration event | Farming translates its FieldPlotPolygonLinkedEvent into a public integration event in interfaces/events, as the reference platform does with ProfileCreatedIntegrationEvent. | 2026-11-28 |
| dymbia-opensource/sumaq-agro-platform | `feature/password-recovery-command-service` | [`00face9`](https://github.com/dymbia-opensource/sumaq-agro-platform/commit/00face98559cf96748b80694aa05acd3ae3be529) | refactor(iam): move password recovery logic into its command service implementation | — | 2026-11-28 |
| dymbia-opensource/sumaq-agro-platform | `feature/update-endpoints` | [`d124394`](https://github.com/dymbia-opensource/sumaq-agro-platform/commit/d12439455e03747fbba05a4881077245ad5e65b7) | fix(endpoint): rename password recovery paths | — | 2026-11-28 |
| dymbia-opensource/sumaq-agro-platform | `feature/password-recovery-command-service` | [`266f90b`](https://github.com/dymbia-opensource/sumaq-agro-platform/commit/266f90beeec543ee56a71106d4265266dac7df1f) | test(iam): cover the password recovery command service | — | 2026-11-28 |
| dymbia-opensource/sumaq-agro-platform | `feature/certification-public-verification-page` | [`68c94a2`](https://github.com/dymbia-opensource/sumaq-agro-platform/commit/68c94a27639ebd23926e53c9485ad986dfbcb63e) | fix(certification): open the web application verification page from the certificate QR | — | 2026-11-29 |
| dymbia-opensource/sumaq-agro-platform | `feature/align-adrs` | [`83e2d49`](https://github.com/dymbia-opensource/sumaq-agro-platform/commit/83e2d498182ef065fd62e44e8ef29d80f579794c) | feat(api): standardize expense, import, and simulated payment routes | — | 2026-11-30 |
| dymbia-opensource/sumaq-agro-platform | `feature/align-adrs` | [`905931b`](https://github.com/dymbia-opensource/sumaq-agro-platform/commit/905931b4831db39b6b6e36cbee28087234408391) | feat(payment): add reconcile checkout command and implementation | — | 2026-11-30 |
| dymbia-opensource/sumaq-agro-platform | `feature/update-data-agronomist` | [`f699093`](https://github.com/dymbia-opensource/sumaq-agro-platform/commit/f69909392bf9cd7d9def76a906ba3fff195a6c7d) | feat(cooperatives): include sector information in cooperative member details | — | 2026-12-02 |
| dymbia-opensource/sumaq-agro-platform | `feature/update-subscriptions` | [`58d76b1`](https://github.com/dymbia-opensource/sumaq-agro-platform/commit/58d76b1892293bed149b52799b22653be2c04a54) | feat(subscriptions): update authentication principal handling in checkout and payment routes | — | 2026-12-02 |

#### 5.2.4.5. Execution Evidence for Sprint Review

Durante el **Sprint 4** se avanzó en la integración de la Web Application con los servicios del backend para gestionar suscripciones, socios y asesores, gastos de campaña y seguimiento agronómico. En el recorrido del agricultor se muestran los egresos registrados y el cálculo del punto de equilibrio; en el del directivo, la vinculación de socios y agrónomos y la preparación de lotes; y en el del asesor, la consulta de parcelas asignadas, reportes e inspecciones. La Landing Page incorporó la demostración del producto y la actualización de los integrantes del equipo.

**Video de navegación del Sprint 4**

El video presenta los recorridos de la Web Application para agricultores, directivos de cooperativas y asesores agronómicos.

![Video de navegación de SumaqAgro — Sprint 4](assets/img/chapter-5/sprint-4/img-navigation-sprint-4.png)

**Link del video:** [https://upcedupe-my.sharepoint.com/:v:/…?e=jj700l](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241h037_upc_edu_pe/IQCmtfzEPNwiRo3btCozGMBOAYPF8UJ4bKKLMGtK0Mrk-WE?e=jj700l)

##### Landing Page

En este sprint se incorporó el video **About-the-Product** en la sección de demostración y se actualizó la presentación del equipo con **Alexis Torres** y **Gustavo Olivares**. La Landing Page reúne la propuesta de valor, las soluciones, los planes y la información de Dymbia. También incluye el espacio **About-the-Team**, que en la captura presentada muestra el aviso de próxima disponibilidad.

###### 1. Inicio y propuesta de valor

La portada presenta SumaqAgro como una herramienta para monitorear cultivos de papa y café, conocer sus costos y documentar la calidad de la cosecha. Incluye accesos a los planes, la demostración del producto y el inicio de sesión, junto con el selector de idioma.

![img-1.png](assets/img/chapter-5/sprint-4/landing-page-evidence/img-1.png)

###### 2. Presentación de la plataforma y del problema

Se muestra una vista de referencia del panel agrícola y se explican los problemas que aborda el producto: detección tardía de riesgos, gastos dispersos y falta de registros de calidad. Las cifras del sector se presentan acompañadas de sus fuentes.

![img-2.png](assets/img/chapter-5/sprint-4/landing-page-evidence/img-2.png)

###### 3. Soluciones para cada segmento

La sección organiza la oferta en cuatro herramientas: monitoreo de vigor y humedad, contabilidad de costos, certificación de cosechas y atención agronómica. Los controles superiores permiten seleccionar el contenido para agricultores, cooperativas o asesores.

![img-3.png](assets/img/chapter-5/sprint-4/landing-page-evidence/img-3.png)

###### 4. Explicación del uso de SumaqAgro

El recorrido se resume en tres pasos: registrar la parcela, consultar la información satelital y utilizar los costos y certificados para tomar decisiones. Una imagen de la vista de salud del cultivo acompaña la explicación y permite reconocer la interfaz de la aplicación.

![img-4.png](assets/img/chapter-5/sprint-4/landing-page-evidence/img-4.png)

###### 5. Video About-the-Product

Se incorporó el video **About-the-Product** para presentar el funcionamiento de SumaqAgro, desde el registro de una parcela hasta la emisión de un certificado. La sección muestra la miniatura y el botón que permite iniciar la reproducción dentro de la Landing Page, como parte de la **US-05**.

![img-5.png](assets/img/chapter-5/sprint-4/landing-page-evidence/img-5.png)

###### 6. Presentación de los segmentos objetivo

La sección «¿A quién ayudamos?» distingue a agricultores independientes, cooperativas y asociaciones, y asesores técnicos. La captura muestra el contenido de cooperativas, centrado en compartir información de productores y cosechas, junto con los controles de selección y pausa de la presentación.

![img-6.png](assets/img/chapter-5/sprint-4/landing-page-evidence/img-6.png)

###### 7. Planes y modalidades de suscripción

Se presentan los planes Semilla, Cooperativa Pro y Asesor Técnico con sus precios, límites y herramientas incluidas. El visitante puede comparar las opciones mensuales y anuales y dispone de un botón de elección para continuar con la contratación en la aplicación.

![img-7.png](assets/img/chapter-5/sprint-4/landing-page-evidence/img-7.png)

###### 8. Metas de impacto y testimonios

La página reúne las metas de reducción de pérdidas, ahorro de tiempo y ampliación de la supervisión agrícola, junto con las tarjetas de testimonios. Esta sección comunica los beneficios esperados del producto; las cifras se presentan como metas y no como resultados medidos durante el sprint.

![img-8.png](assets/img/chapter-5/sprint-4/landing-page-evidence/img-8.png)

###### 9. Presentación de Dymbia y actualización del equipo

Se presenta la misión y visión de Dymbia y se actualizaron las tarjetas del equipo para incluir a **Alexis Torres** y **Gustavo Olivares**, junto con **Yamil Tejada**, **Miguel Sanca** y **Cristina Yarleque**. Las tarjetas muestran la fotografía, el nombre, el rol y el acceso a GitHub de cada integrante.

![img-9.png](assets/img/chapter-5/sprint-4/landing-page-evidence/img-9.png)

###### 10. Espacio About-the-Team y preguntas frecuentes

El bloque «Conoce a Dymbia» está destinado al video **About-the-Team**, sobre los integrantes y la construcción de SumaqAgro. En esta captura aparece el aviso «Video disponible pronto». Debajo se muestran las preguntas frecuentes sobre sensores, conectividad, cultivos, información satelital, planes y privacidad.

![img-10.png](assets/img/chapter-5/sprint-4/landing-page-evidence/img-10.png)

###### 11. Selección de perfil y enlaces de cierre

El cierre permite elegir entre agricultor, cooperativa y asesor, y muestra el plan correspondiente; en la captura está seleccionado el Plan Semilla. El pie de página reúne accesos al producto, información del equipo, soporte, redes y políticas de términos de servicio, privacidad y cookies.

![img-11.png](assets/img/chapter-5/sprint-4/landing-page-evidence/img-11.png)


##### Web Application

##### 1. Farmer

Las capturas presentan el recorrido del agricultor en la Web Application: registro de parcelas, consulta del cultivo, seguimiento de campañas y gastos, atención agronómica y gestión de su cuenta y suscripción.

###### 1.1. Consulta de alertas agroclimáticas

El agricultor selecciona la Parcela El Mirador y consulta la información de su región, Lurín. La pantalla muestra que no hay alertas, pronósticos ni boletines registrados y ofrece la opción de importar el pronóstico de cinco días.

![img-1-agricultural-alerts.png](assets/img/chapter-5/sprint-4/app-web-evidence/1-farmer/img-1-agricultural-alerts.png)

###### 1.2. Bandeja de consultas al asesor

La vista reúne los reportes de plagas y permite filtrarlos por parcela, severidad y estado, además de acceder a inspecciones y recetas técnicas. En la captura no hay casos registrados y se informa que la parcela todavía no tiene un asesor asignado.

![img-1-consult-the-advisor.png](assets/img/chapter-5/sprint-4/app-web-evidence/1-farmer/img-1-consult-the-advisor.png)

###### 1.3. Salud del cultivo y observación satelital

Se muestra el polígono de la parcela sobre el mapa, con NDVI seleccionado y controles de capa y opacidad. El panel presenta NDVI 0.21, NDWI 0.06 y una captura de Landsat 8 de abril de 2022; el aviso de nubosidad de 99.9 % indica que estos valores deben interpretarse con cautela.

![img-1-crop-health.png](assets/img/chapter-5/sprint-4/app-web-evidence/1-farmer/img-1-crop-health.png)

###### 1.4. Consulta de la campaña agrícola

La campaña 2026-II de papa Canchán aparece en curso con tres gastos registrados y una inversión de S/ 9,300.00. Se muestran el rendimiento, el costo por hectárea y el precio de equilibrio, junto con las opciones de editar, exportar el reporte y cerrar la campaña.

![img-1-my-campaigns.png](assets/img/chapter-5/sprint-4/app-web-evidence/1-farmer/img-1-my-campaigns.png)

###### 1.5. Gastos registrados por categoría

El libro financiero presenta S/ 2,000.00 en insumos, S/ 7,200.00 en mano de obra y S/ 100.00 en transporte, que suman S/ 9,300.00. La tabla detalla cada movimiento y permite filtrar por categoría; a la derecha se encuentra el campo de rendimiento esperado para calcular el punto de equilibrio.

![img-1-my-expenses-and-earnings.png](assets/img/chapter-5/sprint-4/app-web-evidence/1-farmer/img-1-my-expenses-and-earnings.png)

###### 1.6. Suscripción activa e historial de pagos

La cuenta muestra el Plan Semilla activo, con facturación mensual de S/ 49.00 y una cuota de cuatro parcelas. Se visualizan las fechas del periodo, un pago con estado completado y el acceso a su recibo, además de las opciones de cambiar de plan y cancelar la renovación.

![img-1-my-subscription.png](assets/img/chapter-5/sprint-4/app-web-evidence/1-farmer/img-1-my-subscription.png)

###### 1.7. Datos iniciales para registrar una parcela

El primer paso del registro recoge el nombre de la parcela, cultivo, variedad, región, fecha estimada de siembra y área declarada. La captura muestra los datos de El Mirador con papa Canchán y el botón para continuar a la delimitación del terreno en el mapa.

![img-1-register-plot.png](assets/img/chapter-5/sprint-4/app-web-evidence/1-farmer/img-1-register-plot.png)

###### 1.8. Configuración de la cuenta y ayuda

La cuenta del agricultor reúne sus datos personales y de contacto, con acceso a la edición del perfil y al flujo de recuperación de contraseña. También permite seleccionar el idioma de la aplicación y acceder a los manuales de ayuda.

![img-1-settings-and-help.png](assets/img/chapter-5/sprint-4/app-web-evidence/1-farmer/img-1-settings-and-help.png)

###### 1.9. Formulario de reporte de plagas

El agricultor prepara un reporte para la Parcela El Mirador, describe la presencia de plagas y selecciona severidad alta. El formulario presenta el botón de envío y el acceso a la bandeja de reportes para continuar el seguimiento del caso.

![img-2-consult-the-advisor.png](assets/img/chapter-5/sprint-4/app-web-evidence/1-farmer/img-2-consult-the-advisor.png)

###### 1.10. Reporte de costos y estimación de ganancia

El reporte muestra un punto de equilibrio de S/ 93.00 por saco y un costo de S/ 6,038.96 por hectárea. Con un precio ofrecido de S/ 107.00 y un rendimiento de 100 sacos, la pantalla estima una ganancia de S/ 1,400.00 y ofrece la exportación del reporte.

![img-2-my-expenses-and-earnings.png](assets/img/chapter-5/sprint-4/app-web-evidence/1-farmer/img-2-my-expenses-and-earnings.png)

###### 1.11. Cálculo del punto de equilibrio

Tras registrar un rendimiento esperado de 100 sacos, la vista de gastos muestra un precio mínimo de S/ 93.00 por saco para recuperar la inversión de S/ 9,300.00. El resultado aparece junto al detalle de los tres egresos de la campaña.

![img-2-register-plot.png](assets/img/chapter-5/sprint-4/app-web-evidence/1-farmer/img-2-register-plot.png)

###### 1.12. Panel principal del agricultor

El panel de El Mirador reúne el NDVI registrado, la inversión de S/ 9,300.00 y el punto de equilibrio de S/ 93.00 por saco. Incluye accesos al mapa, las campañas y los gastos, y un gráfico de distribución de costos; el espacio del historial NDVI muestra su estado sin datos de evolución.

![img-main-screen.png](assets/img/chapter-5/sprint-4/app-web-evidence/1-farmer/img-main-screen.png)

##### 2. Cooperative director

Las capturas muestran la gestión de la cooperativa desde la cuenta del directivo: registro institucional, incorporación de socios y agrónomos, consulta de parcelas, coordinación de inspecciones, suscripción y preparación de lotes de cosecha.

###### 2.1. Registro de la cooperativa

El directivo completa el nombre legal, el RUC y la región de la organización. La captura presenta los datos de Corp Lima y el botón para registrar la cooperativa desde su cuenta.

![img-1.png](assets/img/chapter-5/sprint-4/app-web-evidence/2-cooperative/img-1.png)

###### 2.2. Registro de un socio mediante su correo

El directivo busca una cuenta de productor por correo y la aplicación recupera sus datos para incorporarla al padrón. En el formulario se confirma que la cuenta fue encontrada y se muestra el sector que acompañará el registro del socio.

![img-2.png](assets/img/chapter-5/sprint-4/app-web-evidence/2-cooperative/img-2.png)

###### 2.3. Expediente del socio y sus parcelas

El expediente muestra al socio activo, su DNI, sector y la Parcela El Mirador vinculada a su cuenta. En este punto la parcela todavía no tiene asesor; el control de asignación permanece deshabilitado y se indica que debe incorporarse un agrónomo desde la configuración del equipo técnico.

![img-3.png](assets/img/chapter-5/sprint-4/app-web-evidence/2-cooperative/img-3.png)

###### 2.4. Preparación de una inspección de campo

La pantalla permite seleccionar un reporte de plagas relacionado con El Mirador e ingresar la fecha y hora de visita. La captura muestra el formulario preparado para programar la inspección y el listado todavía sin inspecciones.

![img-4.png](assets/img/chapter-5/sprint-4/app-web-evidence/2-cooperative/img-4.png)

###### 2.5. Incorporación de un agrónomo al equipo técnico

La configuración muestra a Alexandro Caceres dentro del equipo técnico y confirma que se incorporó por contar con una cuenta existente. También se presenta el formulario de invitación por correo y la explicación del registro para agrónomos nuevos.

![img-5.png](assets/img/chapter-5/sprint-4/app-web-evidence/2-cooperative/img-5.png)

###### 2.6. Suscripción de la cooperativa

La cuenta presenta Cooperativa Pro activa, con tarifa mensual de S/ 189.00 y cuota de 50 parcelas. El historial muestra un pago completado con referencia de demostración y acceso al comprobante, junto con las opciones de cambiar el plan y cancelar la renovación.

![img-6.png](assets/img/chapter-5/sprint-4/app-web-evidence/2-cooperative/img-6.png)

###### 2.7. Formulario de registro de un lote de cosecha

El directivo prepara el lote 114, seleccionando al socio productor, la Parcela El Mirador, el cultivo de papa andina y la fecha de cosecha. La pantalla ofrece la opción de guardar el lote para iniciar su seguimiento de calidad; el listado aún aparece sin lotes.

![img-7.png](assets/img/chapter-5/sprint-4/app-web-evidence/2-cooperative/img-7.png)

###### 2.8. Selección del agrónomo para una parcela

Tras incorporar al asesor al equipo técnico, el expediente permite seleccionar a Alexandro Caceres para la Parcela El Mirador. El botón de asignación está habilitado, mientras la tarjeta todavía indica que la parcela no tiene asesor asignado.

![img-8.png](assets/img/chapter-5/sprint-4/app-web-evidence/2-cooperative/img-8.png)

###### 2.9. Confirmación de la inspección programada

La aplicación confirma que la inspección se programó correctamente y presenta el registro asociado a la Parcela El Mirador. La tarjeta muestra el estado «Programada», la fecha y hora de visita y el agrónomo Alexandro Caceres como responsable.

![img-9.png](assets/img/chapter-5/sprint-4/app-web-evidence/2-cooperative/img-9.png)

###### 2.10. Panel principal de la cooperativa

El panel de Corp Lima resume un socio activo y un agrónomo con parcelas asignadas. Desde las tarjetas se puede acceder al padrón y a la configuración, mientras el menú reúne las consultas de cultivo, certificados, alertas y reportes de plagas.

![img-main-screen.png](assets/img/chapter-5/sprint-4/app-web-evidence/2-cooperative/img-main-screen.png)

##### 3. Agronomic advisor

Las capturas del asesor agronómico presentan la atención de los reportes de plagas, las parcelas asignadas, la consulta satelital y regional, y el seguimiento de las inspecciones. También muestran la administración del perfil y la suscripción del asesor.

###### 3.1. Revisión de reportes de plagas

El asesor consulta el reporte de la Parcela El Mirador enviado por el productor Yamil Tejada. La tarjeta muestra el estado pendiente, severidad alta y la descripción del problema, con accesos al seguimiento del caso y a la programación de una inspección.

![img-1.png](assets/img/chapter-5/sprint-4/app-web-evidence/3-agronomic/img-1.png)

###### 3.2. Consulta satelital de la parcela asignada

El asesor visualiza el polígono de El Mirador y puede alternar entre NDVI y NDWI y ajustar la opacidad de la capa. La captura presenta una observación de Landsat 8 de abril de 2022, con NDVI 0.21 y NDWI 0.06, acompañada del aviso de nubosidad elevada.

![img-2.png](assets/img/chapter-5/sprint-4/app-web-evidence/3-agronomic/img-2.png)

###### 3.3. Alertas regionales y formulario de boletines

La vista permite consultar la información agroclimática de Lurín y preparar un boletín con título y contenido. En la captura no hay alertas, pronósticos ni boletines registrados; el botón de publicación permanece deshabilitado mientras el formulario está vacío.

![img-3.png](assets/img/chapter-5/sprint-4/app-web-evidence/3-agronomic/img-3.png)

###### 3.4. Parcelas asignadas al asesor

El Mirador aparece vinculado activamente al agrónomo, con el nombre del productor y un caso pendiente de atención. Desde la tarjeta se puede abrir la consulta de casos o acceder al monitoreo del cultivo.

![img-4.png](assets/img/chapter-5/sprint-4/app-web-evidence/3-agronomic/img-4.png)

###### 3.5. Perfil y datos de contacto del agrónomo

La sección muestra la cuenta de Alexandro Caceres con el rol de asesor agronómico y sus datos personales y de contacto. Incluye accesos para editar la cuenta, solicitar el cambio de contraseña y seleccionar el idioma de la aplicación.

![img-5.png](assets/img/chapter-5/sprint-4/app-web-evidence/3-agronomic/img-5.png)

###### 3.6. Suscripción del asesor técnico

La cuenta presenta el Plan Asesor Técnico activo, con tarifa mensual de S/ 89.00 y las fechas del periodo contratado. El historial muestra un pago completado con referencia de demostración y acceso al recibo, además de las opciones de cambiar de plan o cancelar la renovación.

![img-6.png](assets/img/chapter-5/sprint-4/app-web-evidence/3-agronomic/img-6.png)

###### 3.7. Seguimiento de la inspección y registro de hallazgos

El asesor consulta la inspección programada para El Mirador, con su fecha de visita y responsable. La tarjeta incluye un campo para registrar los hallazgos, con un mínimo de diez caracteres, y el botón para completar la visita; en la captura la inspección todavía figura como programada.

![img-7.png](assets/img/chapter-5/sprint-4/app-web-evidence/3-agronomic/img-7.png)

#### 5.2.4.6. Services Documentation Evidence for Sprint Review

Durante el Sprint 4, se documentaron operaciones REST de recuperación de contraseña, gestión de cooperativas y asesores, suscripciones y pagos, libro financiero, alertas agroclimáticas y certificación de cosechas. El backend de SumaqAgro se implementa en Java con Spring Boot. La especificación OpenAPI se consulta mediante Swagger UI.

- **Swagger UI del backend desplegado en Railway** — <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html>
- **Especificación OpenAPI en Railway** — <https://sumaq-agro-platform-production.up.railway.app/v3/api-docs>
- **Swagger UI local** — <http://localhost:8080/swagger-ui/index.html>
- **Especificación OpenAPI local** — <http://localhost:8080/v3/api-docs>
- **Repositorio de Web Services** — <https://github.com/dymbia-opensource/sumaq-agro-platform>

##### Operaciones documentadas por bounded context

Las rutas son relativas a `/api/v1`. Por ejemplo, para consultar un libro de campaña se llama a `GET http://localhost:8080/api/v1/crop-campaigns/12/campaign-ledger`. Las operaciones protegidas requieren un token Bearer y los cuerpos indicados como JSON se envían con `Content-Type: application/json`. Los ejemplos se abrevian y usan datos ficticios. La especificación contiene los esquemas completos.

###### IAM

| Historia | Acción | Método y ruta | Entrada | Ejemplo abreviado de respuesta | Documentación |
| --- | --- | --- | --- | --- | --- |
| US-13 | Solicitar recuperación | `POST /authentication/password-recovery/requests` | JSON con `email`. | `202 Accepted`, sin cuerpo. La solicitud fue aceptada. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Password%20Recovery/requestReset> |
| US-13 | Restablecer contraseña | `POST /authentication/password-recovery/resets` | JSON con `token` y `newPassword`. | `204 No Content`. El cambio se completó. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Password%20Recovery/resetPassword> |

###### Profiles

| Historia | Acción | Método y ruta | Entrada | Ejemplo abreviado de respuesta | Documentación |
| --- | --- | --- | --- | --- | --- |
| US-19 | Invitar asesor | `POST /cooperatives/{cooperativeId}/invitations` | `cooperativeId` en ruta y JSON con `email`. | `201 Created`, `{"id":1}`. Identifica la invitación registrada. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Cooperatives/inviteAgronomist> |
| US-19 | Consultar invitaciones | `GET /cooperatives/{cooperativeId}/invitations` | `cooperativeId` en ruta. | `200 OK`, `[]` si no hay invitaciones. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Cooperatives/getInvitations> |
| US-20 | Asignar asesor | `POST /agronomist-assignments` | JSON con `cooperativeId`, `agronomistUserId` y `plotId`. | `201 Created`, `{"id":1,"plotId":8}`. Identifica la asignación y su parcela. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Agronomist%20Assignments/assignAgronomistToPlot> |
| US-20 | Reasignar asesor | `POST /agronomist-assignments/{assignmentId}/reassignments` | `assignmentId` en ruta y JSON con `agronomistUserId`. | `200 OK`, `{"id":1,"agronomistUserId":12}`. Identifica al asesor asignado. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Agronomist%20Assignments/reassignAgronomist> |
| US-20 | Consultar asignaciones | `GET /agronomist-assignments` | Filtros opcionales `cooperativeId`, `producerUserId`, `agronomistUserId` y `plotId`. | `200 OK`, `[]` si no hay coincidencias. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Agronomist%20Assignments/getAssignments> |
| US-21 | Consultar padrón | `GET /cooperatives/{cooperativeId}/members` | `cooperativeId` en ruta. | `200 OK`, `[{"id":1,"cooperativeId":4}]`. Lista los socios de la cooperativa. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Cooperatives/getMembers> |
| US-21 | Vincular cuenta de un socio | `PUT /cooperatives/{cooperativeId}/members/{memberId}/account` | `cooperativeId` y `memberId` en ruta, JSON con `email`. | `200 OK`, `{"id":1,"userId":10}`. Identifica la cuenta vinculada. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Cooperatives/linkMemberAccount> |

###### Subscriptions

| Historia | Acción | Método y ruta | Entrada | Ejemplo abreviado de respuesta | Documentación |
| --- | --- | --- | --- | --- | --- |
| US-23 | Consultar planes | `GET /plans` | Sin parámetros. | `200 OK`, `[{"code":"SEED","currency":"PEN"}]`. Muestra el código y la moneda del plan. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Plans/getAllPlans> |
| US-23, US-24, TS-07 | Crear checkout | `POST /subscriptions/me/checkout-sessions` | JSON con `planCode` y `billingCycle`. | `201 Created`, `{"reference":"demo-01","currency":"PEN"}`. La respuesta también incluye la URL de checkout. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Subscriptions/startPaymentCheckout> |
| US-24, US-25, TS-07 | Conciliar pago | `POST /subscriptions/me/payment-reconciliations` | JSON con `reference`. | `200 OK`, `{"reference":"demo-01","currency":"PEN"}`. Devuelve el estado del pago asociado a la referencia. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Subscriptions/reconcilePayment> |
| US-24, US-25, TS-07 | Confirmar pago | `POST /subscriptions/me/payment-confirmations` | JSON con `paymentId`. | `200 OK`, `{"reference":"demo-01","currency":"PEN"}`. Devuelve el pago consultado al proveedor. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Subscriptions/confirmPayment> |
| US-24, TS-07 | Recibir notificación del proveedor | `POST /payment-notifications` | Consulta con `type=payment` y `data.id`, o JSON de notificación de Mercado Pago. | `200 OK`, sin cuerpo. Acusa recibo de la notificación. La activación se comprueba consultando la suscripción. | <https://github.com/dymbia-opensource/sumaq-agro-platform/blob/develop/src/main/java/com/dymbia/sumaqagro/platform/subscriptions/interfaces/rest/PaymentNotificationsController.java> |
| US-25, US-26 | Consultar vigencia | `GET /subscriptions/me` | Sesión de la cuenta. | `200 OK`, `{"planCode":"SEED"}` con datos del plan y vigencia, o `204` si no hay suscripción. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Subscriptions/getMySubscription> |
| US-26 | Cancelar renovación | `POST /subscriptions/me/cancellation` | Sesión de la cuenta. | `200 OK`, `{"planCode":"SEED"}`. Devuelve la suscripción actualizada. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Subscriptions/cancelMySubscription> |
| US-27 | Consultar historial de pagos | `GET /subscriptions/me/payments` | Sesión de la cuenta. | `200 OK`, `[]` cuando la cuenta todavía no tiene pagos. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Subscriptions/getMyPayments> |

###### Farming

| Historia | Acción | Método y ruta | Entrada | Ejemplo abreviado de respuesta | Documentación |
| --- | --- | --- | --- | --- | --- |
| US-31 | Registrar línea base del suelo | `PUT /field-plots/{fieldPlotId}/soil-baseline` | `fieldPlotId` en ruta. JSON con `ph`, `texture`, `organicMatterPercentage` y `recordedAt`. | `200 OK`, `{"id":8,"soilBaseline":{"ph":6.5}}`. La parcela incluye su línea base. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Field%20Plots/recordSoilBaseline> |
| US-35 | Cerrar campaña | `POST /crop-campaigns/{cropCampaignId}/closures` | `cropCampaignId` en ruta. | `200 OK` con un objeto `message` que confirma el cierre. Un `409` indica un conflicto de estado. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Crop%20Campaigns/closeCropCampaign> |
| US-37, US-38, TS-05 | Registrar o sincronizar un egreso | `POST /campaign-ledgers/{campaignLedgerId}/expenses` | `campaignLedgerId` en ruta. JSON con `category`, `expenseDate`, `clientSyncId` para sincronización y los campos según categoría, como `inputName`, `quantity`, `unitPrice` o `activity`, `workers`, `days`, `dailyWage`. | `201 Created`, `{"id":1,"currency":"PEN","totalInvestment":150}`. Devuelve el libro con el total actualizado. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Campaign%20Ledgers/recordExpense> |
| US-40, TS-03 | Guardar estimación de rendimiento | `PUT /campaign-ledgers/{campaignLedgerId}/yield-estimate` | `campaignLedgerId` en ruta y JSON con `expectedYield` y `actualYield` según corresponda. | `200 OK`, `{"expectedYield":120,"breakevenPrice":37.5}`. Devuelve la estimación y el punto de equilibrio. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Campaign%20Ledgers/estimateCampaignYield> |
| US-40, TS-03 | Consultar libro por campaña | `GET /crop-campaigns/{cropCampaignId}/campaign-ledger` | `cropCampaignId` en ruta. | `200 OK`, `{"id":1,"cropCampaignId":12,"currency":"PEN"}`. Identifica el libro de la campaña. Devuelve `404` si no existe. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Campaign%20Ledgers/getCampaignLedgerByCropCampaignId> |
| US-40, TS-03 | Consultar libro por ID | `GET /campaign-ledgers/{campaignLedgerId}` | `campaignLedgerId` en ruta. | `200 OK`, `{"id":1,"totalInvestment":4500,"breakevenPrice":37.5}`. Permite consultar los costos y el punto de equilibrio. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Campaign%20Ledgers/getCampaignLedgerById> |

###### Crop

| Historia | Acción | Método y ruta | Entrada | Ejemplo abreviado de respuesta | Documentación |
| --- | --- | --- | --- | --- | --- |
| US-46, US-47 | Importar pronóstico | `POST /climate-forecasts/imports` | JSON con `plotId`. | `200 OK`, `[{"region":"Junín","temperatureCelsius":4}]`. Devuelve pronósticos para la región evaluada. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Climate%20Forecasts/importClimateForecast> |
| US-46 | Consultar pronósticos | `GET /climate-forecasts` | `region` en la consulta. | `200 OK`, `[]` si no hay pronósticos registrados para la región. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Climate%20Forecasts/getClimateForecastsByRegion> |
| US-46, US-47 | Consultar alertas | `GET /agroclimatic-alerts` | `region` en la consulta. | `200 OK`, `[{"id":1,"region":"Junín","severity":"HIGH"}]`. Muestra la severidad de la alerta registrada. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Agroclimatic%20Alerts/getAgroclimaticAlertsByRegion> |
| US-53 | Publicar boletín regional | `POST /regional-bulletins` | JSON con `agronomistId`, `region`, `title` y `content`. | `201 Created`, `{"id":1,"region":"Junín"}`. Identifica el boletín publicado. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Regional%20Bulletins/publishRegionalBulletin> |
| US-53 | Consultar boletines regionales | `GET /regional-bulletins` | `region` en la consulta. | `200 OK`, `[]` cuando no hay boletines publicados para esa región. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Regional%20Bulletins/getRegionalBulletinsByRegion> |

###### Certification

| Historia | Acción | Método y ruta | Entrada | Ejemplo abreviado de respuesta | Documentación |
| --- | --- | --- | --- | --- | --- |
| US-60, TS-04 | Emitir certificado | `POST /quality-certificates` | JSON con `certificateNumber`, `harvestBatchId` e `issuedByUserId`. | `201 Created`, `{"id":1,"certificateNumber":"DEMO-001"}`. Identifica el certificado emitido. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Quality%20Certificates/issueQualityCertificate> |
| US-60, TS-04 | Consultar certificado por número | `GET /quality-certificates` | `certificateNumber` en la consulta. | `200 OK`, `{"certificateNumber":"DEMO-001","status":"ACTIVE"}`. Devuelve los datos del certificado buscado. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Quality%20Certificates/getQualityCertificateByNumber> |
| US-60, US-61, TS-04 | Descargar PDF con QR | `GET /quality-certificates/{qualityCertificateId}/document` | `qualityCertificateId` en la ruta. | `200 OK`, respuesta `application/pdf` con el certificado y su QR de trazabilidad. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Quality%20Certificates/download> |
| US-61 | Verificar trazabilidad pública | `GET /public/traceability` | `number` y `hash` en la consulta. | `200 OK`, `{"certificateNumber":"DEMO-001","authentic":true}`. Indica que el certificado de prueba es auténtico. | <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html#/Public%20Traceability/verify> |

La sincronización local de **TS-05** envía los egresos individualmente al mismo endpoint de registro. El envío de las alertas por Brevo de **US-47** se activa desde el backend al generarse una alerta que corresponde notificar. El webhook de **TS-07** se documenta con el controlador de Spring Boot. La especificación local consultada no lo muestra.

##### Cambios de contrato y commits del sprint

Las rutas de recuperación pasaron de `/request` y `/reset` a `/requests` y `/resets`. La cancelación usa `/subscriptions/me/cancellation`. La descarga de certificados incorpora `qualityCertificateId` en la ruta y la reasignación de un asesor pasa a `POST /agronomist-assignments/{assignmentId}/reassignments`.

| Commit | Evidencia en el repositorio |
| --- | --- |
| <https://github.com/dymbia-opensource/sumaq-agro-platform/commit/9324cc2> | Documentación OpenAPI de operaciones y recursos de Farming. |
| <https://github.com/dymbia-opensource/sumaq-agro-platform/commit/9d0de73> | Documentación de operaciones en Swagger y ajustes de acceso. |
| <https://github.com/dymbia-opensource/sumaq-agro-platform/commit/570f162> | Ajuste de nombres de rutas y subrecursos REST. |
| <https://github.com/dymbia-opensource/sumaq-agro-platform/commit/bd6ae90> | Ajuste de métodos HTTP para operaciones de actualización y acciones. |
| <https://github.com/dymbia-opensource/sumaq-agro-platform/commit/d124394> | Actualización de las rutas de recuperación de contraseña. |
| <https://github.com/dymbia-opensource/sumaq-agro-platform/commit/83e2d49> | Estandarización de rutas de egresos, importaciones y pagos simulados. |

En la especificación local, Swagger enumera `200` para solicitar y restablecer la contraseña y para emitir un certificado. Los controladores de `develop` implementan respectivamente `202`, `204` y `201`, que son los códigos consignados en la tabla.

##### Evidencia de ejecución en Swagger UI

![Vista general de Swagger UI de SumaqAgro](assets/img/chapter-5/sprint-4/services-documentation/swagger-overview.png)

La vista general muestra la API `sumaqagro-backend` en Swagger UI y los grupos de operaciones visibles en la captura, como Users, Harvest Batches y Pest Reports.

![Respuesta del libro financiero de la campaña 1 en Swagger UI](assets/img/chapter-5/sprint-4/services-documentation/swagger-campaign-ledger-response.png)

Se ejecutó `GET /api/v1/crop-campaigns/1/campaign-ledger` en el entorno local. El servidor devolvió `200 OK` con el libro de la campaña, los egresos registrados y un total de inversión de **S/ 965**. En esta ejecución, la respuesta muestra un rendimiento esperado de `0`, un rendimiento real sin valor y un precio de equilibrio de `0`.

![Respuesta de la verificación pública del certificado de calidad en Swagger UI](assets/img/chapter-5/sprint-4/services-documentation/swagger-public-traceability-response.png)

Se ejecutó `GET /api/v1/public/traceability` con el número de certificado `12564` y su hash. El servidor respondió con `200 OK`, `status: ACTIVE` y `authentic: true`. La respuesta identificó el lote `2777` de papa andina de la Parcela Los Sauces, en Junín.


#### 5.2.4.7. Software Deployment Evidence for Sprint Review

Durante el Sprint 4 se publicó el frontend en Firebase Hosting y se configuraron los servicios de Spring Boot y MySQL en Railway. El Website mantuvo su publicación en Cloudflare Pages y sirve como punto de entrada a la aplicación.

| Producto o servicio | Plataforma | Acceso |
| --- | --- | --- |
| Website | Cloudflare Pages | <https://sumaqagro-landing-page.pages.dev/> |
| Web Application | Firebase Hosting | <https://sumaqagro-appweb.web.app/> |
| RESTful Web Services | Railway | API: <https://sumaq-agro-platform-production.up.railway.app/api/v1> · Swagger UI: <https://sumaq-agro-platform-production.up.railway.app/swagger-ui/index.html> |
| Base de datos | MySQL en Railway | Conexión JDBC desde el backend. |

##### Website en Cloudflare Pages

El sitio público sirve los archivos estáticos y enlaza al acceso de la aplicación alojada en Firebase. La configuración de Cloudflare Pages está descrita en la sección 5.1.4.1.

<!--
![Despliegue de producción del Website en Cloudflare Pages](assets/img/chapter-5/sprint-4/deployment-evidence/cloudflare-pages-deployment.png)
-->

##### Web Application en Firebase Hosting

Se publicó la compilación de Angular en el proyecto `sumaqagro-appweb`. El panel de Hosting muestra la revisión activa y los dominios asignados. El navegador descarga allí los archivos de la aplicación, que envía sus solicitudes a la API de Railway por HTTPS.

![Versión publicada y dominios de la Web Application en Firebase Hosting](assets/img/chapter-5/sprint-4/deployment-evidence/firebase-hosting-release.png)

##### Web Services y MySQL en Railway

En el entorno `production` del proyecto `sumaq-agro` se configuraron los servicios `sumaq-agro-platform` y `MySQL`. La vista **Deployments** identifica como activo y exitoso el despliegue del backend procedente de GitHub. La vista **Architecture** muestra ambos servicios en línea. La vista **Database → Data** muestra las tablas de la aplicación, entre ellas `field_plots`, `crop_campaigns` y `expense_entries`.

![Despliegue activo del backend en Railway](assets/img/chapter-5/sprint-4/deployment-evidence/railway-backend-deployment.png)

![Servicios del backend y MySQL en línea en Railway](assets/img/chapter-5/sprint-4/deployment-evidence/railway-architecture.png)

![Tablas de SumaqAgro en MySQL de Railway](assets/img/chapter-5/sprint-4/deployment-evidence/railway-mysql-tables.png)

##### Verificación de la persistencia

Queda pendiente adjuntar la evidencia de una operación de escritura y lectura en el entorno publicado. La prueba consiste en registrar un gasto de ejemplo en el libro de campaña desde la Web Application y volver a consultarlo después de recargar, con la sincronización en línea confirmada.

<!--
![Gasto de prueba consultado después de recargar la aplicación publicada](assets/img/chapter-5/sprint-4/deployment-evidence/campaign-expense-persistence.png)
-->

#### 5.2.4.8. Team Collaboration Insights during Sprint

En el **Sprint 4**, el equipo actualizó los enlaces de acceso del WebSite y coordinó cambios en la Web Application y los Web Services para registrar gastos y rendimientos, consultar imágenes satelitales y verificar certificados. En el libro de campaña, por ejemplo, ambos trabajos se complementaron: los servicios incorporaron las operaciones de registro y consulta, y la aplicación las conectó con las vistas que usa el agricultor.

El equipo también actualizó el informe con la documentación de los servicios, las evidencias de los recorridos de la aplicación y los resultados de la validación.

##### Aportes del equipo

La tabla resume los commits registrados por cada integrante para la revisión del **Sprint 4**. Incluye cambios de código, pruebas, configuración y documentación. El conteo excluye los commits de fusión.

| Integrante | WebSite | Web Application | Web Services | Informe | Total |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Gustavo Alonso Olivares Lao | 0 | 25 | 24 | 0 | 49 |
| Miguel Sanca Condori | 1 | 53 | 65 | 12 | 131 |
| Yamil Jared Tejada Pumacayo | 0 | 22 | 17 | 23 | 62 |
| Alexis Calin Torres Huaman | 0 | 1 | 2 | 0 | 3 |
| Cristina Marcela Yarleque Ruiz | 0 | 0 | 0 | 7 | 7 |
| **Total del equipo** | **1** | **101** | **108** | **42** | **252** |

En GitHub, algunos aportes aparecen con el nombre de usuario de su autor. Gustavo figura como `GeGuMaGu25` y Cristina como `Cris06luna`.

##### WebSite

Repositorio del WebSite. <https://github.com/dymbia-opensource/sumaq-agro-website>

**Miguel Sanca** actualizó los enlaces de las tarjetas de planes para llevar al usuario a la pantalla de inicio de sesión de SumaqAgro. El cambio se integró mediante la rama `feature/plan-cta-login`. <https://github.com/dymbia-opensource/sumaq-agro-website/commit/c29548997e34f8c787e98e4139930ce81e2a6d4a>

- Historial de commits. <https://github.com/dymbia-opensource/sumaq-agro-website/commits/develop/>
- GitHub Insights, vista Contributors. <https://github.com/dymbia-opensource/sumaq-agro-website/graphs/contributors>

![GitHub Insights Contributors del WebSite durante el Sprint 4](assets/img/chapter-5/sprint-4/collaboration/website-contributors.png)

![Historial de commits de develop del WebSite durante el Sprint 4](assets/img/chapter-5/sprint-4/collaboration/website-commits.png)

##### Web Application

- **Gustavo Olivares** configuró Angular ESLint, migró las pruebas a Karma y Jasmine e incorporó el pie de página con enlaces legales en los recorridos de autenticación, suscripción y verificación pública. <https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/bc642f6b76bbc1059052e533371982c90d19f389>
- **Miguel Sanca** conectó el registro de gastos y rendimientos con el libro de campaña, incorporó la gestión de invitaciones del equipo técnico y ajustó el retorno de Mercado Pago para conciliar el pago y abrir el panel. <https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/407861efc1744482da23f6ce4532aada1b84016f> · <https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/a1015766000d58d16f4db1087af1240853d39a4f> · <https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/8cf6628ba527c072f80aec1dc10d3b29a81ab6ef>
- **Yamil Tejada** implementó la carga de imágenes satelitales y actualizó las rutas que consume la aplicación para recuperar la contraseña. <https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/e1b86672d0dcea5fee42c6a4981e31b938ff72f8> · <https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/c18a0b0015ce03bfeb546e9c5afa7f6c3c152379>
- **Alexis Torres** corrigió la superposición del título en la vista pública de verificación del certificado. <https://github.com/dymbia-opensource/sumaq-agro-web-app/commit/d8ab265272e08d49ed7170cd97a6761afeacd25d>

- Historial de commits. <https://github.com/dymbia-opensource/sumaq-agro-web-app/commits/develop/>
- GitHub Insights, vista Contributors. <https://github.com/dymbia-opensource/sumaq-agro-web-app/graphs/contributors>


![GitHub Insights Contributors de Web Application durante el Sprint 4](assets/img/chapter-5/sprint-4/collaboration/web-app-contributors.png)

![Historial de commits de develop de Web Application durante el Sprint 4](assets/img/chapter-5/sprint-4/collaboration/web-app-commits.png)


##### RESTful Web Services

- **Gustavo Olivares** añadió pruebas para la emisión de tokens y la recuperación de contraseña, y publicó el evento de integración que comunica a Crop la vinculación del polígono de una parcela en Farming. <https://github.com/dymbia-opensource/sumaq-agro-platform/commit/56367bed93075e1db383ed50938f2acadf42713a> · <https://github.com/dymbia-opensource/sumaq-agro-platform/commit/2b2d3819d918bb3b11da8dc1fb23fbaf1cf1002a>
- **Miguel Sanca** implementó los endpoints del libro de campaña y la conciliación del checkout. También actualizó la documentación OpenAPI y los controles de acceso de los endpoints del directivo. <https://github.com/dymbia-opensource/sumaq-agro-platform/commit/03c2581098857e17556014d9e2f226560668c34a> · <https://github.com/dymbia-opensource/sumaq-agro-platform/commit/905931b4831db39b6b6e36cbee28087234408391> · <https://github.com/dymbia-opensource/sumaq-agro-platform/commit/9d0de737db93c46d6439b63c011660d818c8cd7c>
- **Yamil Tejada** implementó la consulta de imágenes satelitales y añadió el sector a los datos de los socios que devuelve el servicio de cooperativas. <https://github.com/dymbia-opensource/sumaq-agro-platform/commit/e87358c720c66b958a4de27d9472b06efba90963> · <https://github.com/dymbia-opensource/sumaq-agro-platform/commit/f69909392bf9cd7d9def76a906ba3fff195a6c7d>
- **Alexis Torres** configuró el origen de la URL pública mediante una variable de entorno y actualizó el QR del certificado para que abra la pantalla de verificación de la Web Application. <https://github.com/dymbia-opensource/sumaq-agro-platform/commit/d322a77d316ed6bb16df794d85c77d64ff7c3f6f> · <https://github.com/dymbia-opensource/sumaq-agro-platform/commit/68c94a27639ebd23926e53c9485ad986dfbcb63e>

- Historial de commits. <https://github.com/dymbia-opensource/sumaq-agro-platform/commits/develop/>
- GitHub Insights, vista Contributors. <https://github.com/dymbia-opensource/sumaq-agro-platform/graphs/contributors>

![GitHub Insights Contributors de RESTful Web Services durante el Sprint 4](assets/img/chapter-5/sprint-4/collaboration/web-services-contributors.png)

![Historial de commits de develop de RESTful Web Services durante el Sprint 4](assets/img/chapter-5/sprint-4/collaboration/web-services-commits.png)

##### Informe del proyecto

El equipo registró **42 commits** en el informe durante el Sprint 4. El historial también incluye un commit de apoyo a la compilación con Mermaid, atribuido a la cuenta externa al equipo `Drago0724`. <https://github.com/dymbia-opensource/sumaq-agro-report/commit/a89bbde105878980ff6c6bd124798cde919b98aa>

- **Miguel Sanca** documentó la arquitectura, actualizó el diseño de base de datos y añadió la documentación de los servicios REST del Sprint 4. <https://github.com/dymbia-opensource/sumaq-agro-report/commit/4b37b40b234b0344ef05b7c0e337b97c5fcfbbda> · <https://github.com/dymbia-opensource/sumaq-agro-report/commit/e0c9bbda5df9dd4cd9621d07b64b00441f662d7e> · <https://github.com/dymbia-opensource/sumaq-agro-report/commit/d2b8e7f70b1a362afd82f3981c616f5d35a5fd19>
- **Yamil Tejada** documentó la planificación del Sprint 4 y añadió descripciones, imágenes y un video de navegación de la Web Application. <https://github.com/dymbia-opensource/sumaq-agro-report/commit/b7694d0e4b6dd06c6cf254571138a15520a75209> · <https://github.com/dymbia-opensource/sumaq-agro-report/commit/742c1a58e2f4c7c1e6f4b4ed66aafa9c4f70128c> · <https://github.com/dymbia-opensource/sumaq-agro-report/commit/6392bfdf564879579e3b8de93d2333370f515215>
- **Cristina Yarleque** realizó **siete commits**. Documentó la evaluación heurística de SumaqAgro, actualizó las entrevistas de validación y sus enlaces a videos, e incorporó capturas como evidencia en el capítulo 5. <https://github.com/dymbia-opensource/sumaq-agro-report/commit/116f2151c08ff358f6e6f902da693d3ba8ca5aaf> · <https://github.com/dymbia-opensource/sumaq-agro-report/commit/16be3b87023ece69cd529670921bad7a531a89f6> · <https://github.com/dymbia-opensource/sumaq-agro-report/commit/e28a0fa2d1f6c89a40acad8c2ae55eb48f842c93>

- Historial de commits. <https://github.com/dymbia-opensource/sumaq-agro-report/commits/develop/>
- GitHub Insights, vista Contributors. <https://github.com/dymbia-opensource/sumaq-agro-report/graphs/contributors>

![GitHub Insights Contributors del informe de SumaqAgro](assets/img/chapter-5/sprint-4/collaboration/report-contributors.png)

![Historial de commits de develop del informe durante el Sprint 4](assets/img/chapter-5/sprint-4/collaboration/report-commits.png)

## 5.3. Validation Interviews

### 5.3.1. Diseño de Entrevistas

Las entrevistas tienen como propósito recopilar información cualitativa sobre las experiencias, necesidades y percepciones de los usuarios potenciales de SumaqAgro. Para ello, las entrevistas se estructuraron en cuatro bloques principales: perfil y contexto, orientado a conocer las características y actividades de los entrevistados; 
expectativas del producto, enfocado en identificar los beneficios esperados; evaluación del prototipo, destinado a conocer la percepción de los usuarios sobre las funcionalidades y su facilidad de uso; y cierre, que permite recoger opiniones finales y sugerencias de mejora.

### Preguntas para el Segmento: Agricultores independientes

**Perfil y contexto**

1. ¿Cuántos años lleva trabajando en la agricultura y qué cultivos produce actualmente?
2. ¿Cómo registra actualmente los gastos de fertilizantes, semillas, jornales y otros insumos?
3. ¿Qué dificultades encuentra al consultar información sobre el estado de sus cultivos cuando trabaja en sus parcelas?

**Expectativas del producto**

4. ¿Qué beneficios esperaría obtener de una plataforma que permita monitorear sus cultivos mediante imágenes satelitales?
5. ¿Qué tan útil sería para usted conocer los costos reales de producción de cada parcela antes de vender su cosecha?
6. ¿Considera importante recibir alertas sobre posibles amenazas climáticas o fitosanitarias? ¿Por qué?

**Evaluación del prototipo**

7. Después de observar el módulo de monitoreo satelital, ¿qué tan fácil le resultó interpretar la información sobre el estado de sus cultivos?
8. ¿Qué tan sencillo le resultó registrar los costos de producción y consultar los resultados por parcela?
9. ¿Qué información o funcionalidad le resultó más difícil de comprender durante la demostración?

**Cierre**

10. ¿Utilizaría SumaqAgro para gestionar sus actividades agrícolas? ¿Qué condiciones necesitaría para incorporarla a su trabajo?
11. ¿Qué cambios o funcionalidades adicionales recomendaría para mejorar la plataforma?

### Preguntas para el Segmento: Directivos de cooperativas agrícolas

**Perfil y contexto**

1. ¿Cuál es su cargo y cuántos productores o socios tiene actualmente bajo su responsabilidad?
2. ¿Cómo gestionan actualmente los registros de producción, calidad y procedencia de los productos agrícolas?
3. ¿Cuáles son las principales dificultades que enfrenta durante los procesos de control de calidad y certificación?

**Expectativas del producto**

4. ¿Qué beneficios esperaría obtener de una plataforma que centralice la información agrícola de los productores asociados?
5. ¿Qué tan importante sería disponer de registros digitales para verificar la trazabilidad y procedencia de cada lote?
6. ¿Qué información considera indispensable para evaluar la calidad de los productos antes de su comercialización?

**Evaluación del prototipo**

7. Después de observar el módulo de gestión y certificación, ¿qué tan fácil le resultó consultar la información de los productores y sus parcelas?
8. ¿Considera que los certificados digitales permitirían mejorar la organización y disponibilidad de la documentación durante las auditorías? ¿Por qué?
9. ¿Qué tan útil considera disponer de información centralizada sobre la calidad y trazabilidad de los lotes?

**Cierre**

10. ¿Consideraría implementar SumaqAgro en su cooperativa? ¿Qué factores influirían en esa decisión?
11. ¿Qué mejoras considera necesarias para que la plataforma responda a las necesidades administrativas y comerciales de su organización?

### Preguntas para el Segmento: Ingenieros agrónomos y asesores técnicos

**Perfil y contexto**

1. ¿Cuántos años de experiencia tiene como ingeniero agrónomo o asesor técnico?
2. ¿Cuántos agricultores y parcelas supervisa aproximadamente durante un mes?
3. ¿Qué herramientas utiliza actualmente para registrar sus visitas técnicas, diagnósticos y recomendaciones?

**Expectativas del producto**

4. ¿Qué beneficios esperaría obtener de una herramienta que permita monitorear parcelas mediante información satelital?
5. ¿Qué información considera necesaria para identificar oportunamente posibles afectaciones en los cultivos?
6. ¿Qué tan importante sería contar con registros digitales de las visitas técnicas y recomendaciones realizadas a cada productor?

**Evaluación del prototipo**

7. Después de observar el módulo de monitoreo, ¿qué tan útil considera la información satelital para complementar sus evaluaciones de campo?
8. ¿Qué tan sencillo le resultó localizar parcelas y consultar su información geográfica?
9. ¿Considera que los registros e informes digitales facilitan el seguimiento de sus recomendaciones técnicas? ¿Por qué?

**Cierre**

10. ¿Incorporaría SumaqAgro como herramienta de apoyo en sus actividades de asesoría agrícola? ¿Por qué?
11. ¿Qué mejoras recomendaría para facilitar el trabajo de los asesores técnicos?

### 5.3.2. Registro de Entrevistas

Las entrevistas de validación se llevaron a cabo con seis usuarios, dos por cada uno de los tres segmentos objetivo. El registro incluye información de los entrevistados, capturas de video y el análisis de sus respuestas.

Link de las entrevistas: <https://tinyurl.com/svt4dhct>

Enlace directo en Microsoft Stream: [https://upcedupe-my.sharepoint.com/:v:/…?e=fqgrEb](https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241f859_upc_edu_pe/IQCz4eMNTPGrSKh3Ney3ffn4Aa681I6M-RU6GS_-rwUFCgw?e=fqgrEb&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

### Entrevista 1 – Agricultor de papa (Segmento 1)

| Campo | Información                     |
|---|---------------------------------|
| Nombre completo | Mateo                           |
| Edad | 32                              |
| Distrito | Comas                           |
| Ocupación | Agricultor de papa              |
| Fecha de entrevista | 14/11/2026                      |
| Duración | 09:07                           |
| URL del video (Microsoft Stream) | <https://tinyurl.com/svt4dhct> |
| Minutaje | 00:00 – 09:07                   |

#### Captura de la entrevista

![Mateo](assets/img/chapter-5/validation-interviews/validación-1.png)

#### Resumen de Respuestas

Mateo es un agricultor dedicado principalmente al cultivo de papa. Durante la entrevista, explicó que organiza sus actividades agrícolas de manera manual, planificando la siembra según la disponibilidad de semillas, los recursos que necesita y las personas que pueden ayudarlo en las labores del campo. Respecto al seguimiento de sus cultivos, comentó que cuando observa alguna anomalía, como manchas en las hojas, suele tomar fotografías y consultar primero con algún vecino y posteriormente con un técnico. Asimismo, señaló que lleva el control de sus gastos en un cuaderno, donde registra las fechas y los pagos realizados; sin embargo, en ocasiones olvida anotar algunos jornales y recién calcula el gasto total cuando llega el momento de vender su producción.

Al conocer SumaqAgro, identificó que la plataforma podría servirle para revisar sus parcelas y llevar un control de sus gastos. Durante la demostración, comprendió el funcionamiento general del mapa y el registro de parcelas, aunque manifestó algunas dudas respecto a los números que aparecen en la información geográfica. Indicó que necesitaría explicaciones más sencillas que le permitan interpretar estos datos y saber si es conveniente visitar una parcela, así como identificar qué aspectos debería revisar durante su recorrido. También mostró interés en conocer los costos de la plataforma, especialmente si resultan accesibles para un agricultor que trabaja de manera independiente.

Respecto al sistema de alertas agrícolas, Mateo manifestó que antes de tomar alguna decisión revisaría si el aviso corresponde a su zona y si continúa vigente. Además, consideró importante que las alertas incluyan recomendaciones sobre las acciones que debería realizar y el tiempo durante el cual debe mantenerse atento a una posible afectación del cultivo. En cuanto al módulo de gastos y ganancias, valoró la posibilidad de registrar las compras y consultar posteriormente información como el producto adquirido, el monto pagado, la fecha y el nombre de la campaña, ya que estos datos le permitirían evitar confusiones cuando administra varias campañas agrícolas.

Finalmente, manifestó que utilizaría principalmente el módulo de registro de gastos durante su próxima campaña, destacando la importancia de poder registrar los pagos realizados a los trabajadores directamente desde la parcela, incluso cuando no disponga de conexión a internet. Consideró que esta funcionalidad evitaría que olvide registrar algunos gastos al regresar a casa. Entre sus principales recomendaciones, propuso mejorar la comprensión del mapa mediante pequeñas explicaciones que permitan interpretar los números y la información presentada. 

---

### Entrevista 2 – Ingeniero agrónomo / Asesor técnico (Segmento 3)

| Campo                            | Información                                       |
|----------------------------------|---------------------------------------------------|
| Nombre completo                  | Jeff                                              |
| Edad                             | 30                                                |
| Distrito                         | Ica (Santiago)                                    |
| Ocupación                        | Ingeniero agrónomo y asesor técnico independiente |
| Fecha de entrevista              | 14/11/2026                                        |
| Duración                         | 05:15                                             |
| URL del video (Microsoft Stream) | <https://tinyurl.com/svt4dhct>                    |
| Minutaje                         | 09:07 - 14:22                                     |

#### Captura de la entrevista

![Jeff](assets/img/chapter-5/validation-interviews/validacion-2.png)

#### Resumen de Respuestas

El entrevistado cuenta con tres años de experiencia como ingeniero agrónomo. Durante su primer año trabajó en una agroexportadora en Ica y, desde 2024, se desempeña como asesor técnico independiente, brindando apoyo a pequeños productores y a una cooperativa dedicada al cultivo de papa y quinua. Actualmente, atiende aproximadamente entre 15 y 20 productores y supervisa alrededor de 25 parcelas mensualmente. Durante la entrevista, explicó que una de sus principales dificultades es la distancia entre los terrenos agrícolas, lo que limita la cantidad de visitas que puede realizar diariamente. Asimismo, señaló que utiliza un cuaderno de campo y archivos de Excel para registrar sus actividades, mientras que las fotografías y recomendaciones técnicas las comparte mediante WhatsApp. Esta distribución de información dificulta recuperar los antecedentes de las visitas y consultar recomendaciones realizadas meses atrás.

Respecto al monitoreo de las parcelas mediante información satelital, manifestó que sería beneficioso contar con herramientas que le permitan identificar cuáles presentan una disminución en sus indicadores de vegetación y, de esta manera, priorizar sus visitas técnicas. Considera importante disponer de información histórica sobre el comportamiento de los cultivos, así como datos de humedad, temperatura y etapa de desarrollo, debido a que estos factores permiten interpretar mejor las posibles afectaciones agrícolas. Sin embargo, aclaró que la información satelital debe utilizarse como complemento de las evaluaciones de campo y no como un diagnóstico definitivo, ya que la identificación de plagas y enfermedades requiere una inspección directa de los cultivos.

Asimismo, destacó que contar con un historial digital de visitas técnicas, diagnósticos y recomendaciones sería incluso más importante que el propio monitoreo satelital. Considera que centralizar los reportes de los productores, las inspecciones realizadas y las recomendaciones permitiría evaluar si las indicaciones proporcionadas han dado resultados y disponer de evidencia ante posibles pérdidas de cultivos. Durante la evaluación del prototipo, valoró positivamente la visualización de las curvas de comportamiento de los indicadores satelitales, en lugar de mostrar únicamente un dato del día. También consideró sencillo localizar las parcelas y consultar su información geográfica, aunque mencionó que inicialmente no comprendió que el productor era quien debía delimitar su parcela. Por ello, sugirió incorporar una vista general con todas las parcelas organizadas por zonas, ya que esta distribución se ajustaría mejor a su manera de planificar las visitas.

Finalmente, manifestó su disposición a incorporar SumaqAgro como herramienta de apoyo en sus actividades de asesoría agrícola, indicando que aprobaría su implementación junto con la cooperativa y que podría beneficiar inicialmente a unos 12 productores, principalmente por la posibilidad de consultar historiales y organizar las visitas técnicas. No obstante, expresó su preocupación por la adopción de la plataforma, debido a que si los agricultores no registran sus parcelas ni sus reportes, la información disponible para los asesores sería limitada.

---

### Entrevista 3 - Directivo de Cooperativa Agrícola (Segmento 2)

| **Dato**                | **Información**                                        |
|-------------------------|--------------------------------------------------------|
| **Nombre Completo**     | Diego                                                  |
| **Edad**                | 30 años                                                |
| **Distrito**            | Surco                                                  |
| **Ocupación**           | Coordinador de operaciones de una cooperativa agrícola |
| **Fecha de Entrevista** | 14/11/2026                                             |
| **Duración**            | 06:05                                                  |
| **URL del video**       | <https://tinyurl.com/svt4dhct>                         |
| **Timing**              | 14:22 - 20:25                                          |

**Screenshot del video:**

![Diego](assets/img/chapter-5/validation-interviews/validación-3.png)

**Resumen de Respuestas:**

Diego, de 30 años, se desempeña como coordinador de operaciones de una cooperativa agrícola que cuenta aproximadamente con 45 productores asociados, dedicados principalmente al cultivo de papa y café. Durante la entrevista, explicó que actualmente la gestión de los registros de producción, calidad y procedencia se realiza mediante archivos de Excel y documentos físicos. Esta forma de trabajo presenta algunas dificultades, especialmente cuando la información proporcionada por los agricultores está incompleta o cuando necesitan consultar nuevamente los datos de un productor.

Asimismo, señaló que una de sus principales dificultades se encuentra en la organización de la información durante los procesos de control de calidad y certificación. Debido a que los registros se encuentran distribuidos en diferentes archivos, resulta complicado consultar los datos de manera rápida y preparar la documentación necesaria para las auditorías. Frente a esta situación, manifestó que una plataforma como SumaqAgro sería beneficiosa para centralizar la información agrícola, facilitar el seguimiento de los productores y reducir el tiempo dedicado a las tareas administrativas.

Respecto a la trazabilidad, Diego considera fundamental disponer de registros digitales que permitan identificar la procedencia de cada lote y conocer información como el productor responsable, la parcela de origen, la fecha de cosecha, la cantidad recibida y las características de calidad. Tras observar el prototipo, valoró positivamente el módulo de gestión y certificación, destacando que la información se encuentra organizada y resulta sencilla de consultar. También consideró que los certificados digitales facilitarían la disponibilidad de documentos durante las auditorías y mejorarían el control de los productos recibidos.

Finalmente, manifestó su interés en implementar SumaqAgro en su cooperativa, siempre que la plataforma sea fácil de utilizar, funcione correctamente y tenga costos accesibles. Entre sus principales recomendaciones, propuso incorporar opciones para generar reportes de producción y calidad, exportar información a Excel y consultar rápidamente los registros de cada productor. Estas observaciones reflejan su interés en contar con una herramienta que optimice las actividades operativas y facilite la gestión de información dentro de la cooperativa.

---

### Entrevista 4 - Directiva de Cooperativa Agrícola (Segmento 2)

| **Dato**                | **Información**                            |
|-------------------------|--------------------------------------------|
| **Nombre Completo**     | Camila                                     |
| **Edad**                | 32 años                                    |
| **Distrito**            | Chorrillos                                 |
| **Ocupación**           | Administradora de una cooperativa agrícola |
| **Fecha de Entrevista** | 14/11/2026                                 |
| **Duración**            | 04:55                                      |
| **URL del video**       | <https://tinyurl.com/svt4dhct>             |
| **Timing**              | 20:25 - 25:20                              |

**Screenshot del video:**

![Camila](assets/img/chapter-5/validation-interviews/validación-4.png)

**Resumen de Respuestas:**

Camila, de 32 años, se desempeña como administradora de una cooperativa agrícola que cuenta aproximadamente con 80 productores asociados, dedicados principalmente a los cultivos de café y papa. Durante la entrevista, explicó que sus responsabilidades incluyen organizar la documentación, supervisar los registros de los productores y apoyar en los procesos de comercialización. Actualmente, la cooperativa utiliza archivos de Excel y documentos físicos para gestionar la información de producción, calidad y procedencia. Sin embargo, indicó que cada área maneja sus propios archivos, lo que dificulta encontrar información específica y mantener los registros actualizados.

En relación con los procesos de control de calidad y certificación, identificó como principal dificultad la recopilación de documentación, debido a que algunos productores entregan información fuera de tiempo o mantienen registros desactualizados. Esta situación puede generar retrasos en los procesos de certificación y en la preparación de documentos solicitados por los compradores. Por ello, considera que SumaqAgro podría contribuir a mejorar la organización de la cooperativa mediante la centralización de los datos y el acceso a información actualizada de cada productor.

Respecto a la trazabilidad, destacó la importancia de contar con registros digitales que permitan verificar la procedencia de los lotes y brindar mayor confianza a los compradores. También señaló que sería necesario disponer de información como el productor, la ubicación de la parcela, el tipo de cultivo, la fecha de cosecha, la cantidad producida y los resultados de las evaluaciones de calidad. Después de observar el módulo de gestión y certificación, manifestó que la interfaz le pareció fácil de comprender y que los certificados digitales representarían una mejora importante para acceder a la documentación durante las auditorías, evitando la pérdida de documentos físicos.

Finalmente, Camila expresó su interés en implementar SumaqAgro, ya que considera que responde a varias necesidades administrativas de su organización. No obstante, señaló que antes de adoptarla evaluaría aspectos como la facilidad de uso, el costo del servicio, la seguridad de la información y el ahorro de tiempo que podría generar. Entre sus recomendaciones, propuso incorporar reportes automáticos, opciones para descargar certificados, un historial de cada productor y notificaciones que permitan identificar registros pendientes de actualización o fechas importantes relacionadas con las certificaciones.

---

### Entrevista 5 – Ingeniero agrónomo / Asesor técnico (Segmento 3)

| Campo                            | Información                     |
|----------------------------------|---------------------------------|
| Nombre completo                  | Valeria Sanches                 |
| Edad                             | 31 años                         |
| Distrito                         | Yanahuara                       |
| Ocupación                        | Asesor técnico independiente    |
| Fecha de entrevista              | 14/11/2026                      |
| Duración                         | 06:20                           |
| URL del video (Microsoft Stream) | <https://tinyurl.com/svt4dhct>  |
| Minutaje                         | 25:20 – 31:40                   |

#### Captura de la entrevista

![Valeria](assets/img/chapter-5/validation-interviews/validacion-5.png)

#### Resumen de Respuestas

Valeria, de 31 años, es ingeniera agrónoma y asesora técnica en Arequipa, con aproximadamente 2 años de experiencia en asistencia técnica agrícola y seguimiento de cultivos. Durante la entrevista, explicó que actualmente atiende alrededor de 4 agricultores y supervisa aproximadamente 12 parcelas al mes. Para registrar las visitas técnicas, observaciones y recomendaciones utiliza principalmente archivos de Excel y WhatsApp. Sin embargo, esta forma de trabajo presenta dificultades al momento de organizar la información y recuperar registros anteriores, debido a que se encuentran distribuidos en diferentes archivos y conversaciones.

Asimismo, señaló que una de sus principales necesidades es mejorar la planificación de las visitas técnicas y el seguimiento de los cultivos. Frente a esta situación, considera que una plataforma como SumaqAgro sería beneficiosa, ya que permitiría consultar información satelital antes de visitar las parcelas, identificar aquellas que requieren mayor atención y organizar mejor sus recorridos. También destacó la importancia de contar con indicadores como el NDVI, información sobre humedad, fechas de observación y antecedentes del cultivo, complementando estos datos con las observaciones realizadas directamente en campo.

Respecto a la evaluación del prototipo, Valeria consideró muy útil el módulo de monitoreo, ya que permite obtener una referencia del estado de los cultivos e identificar posibles zonas problemáticas. También valoró positivamente la distribución de la pantalla y la facilidad para localizar parcelas mediante el buscador y las opciones de parcelas asignadas. Asimismo, destacó la importancia de contar con registros digitales de inspecciones y recomendaciones técnicas relacionados con cada parcela, pues facilitarían la consulta de antecedentes y el seguimiento de los problemas identificados en visitas anteriores.

Finalmente, manifestó su disposición para utilizar SumaqAgro en sus actividades profesionales, siempre que la información se encuentre actualizada, sea fácil de consultar y la plataforma funcione correctamente. Entre sus principales recomendaciones, propuso mejorar las explicaciones de los indicadores satelitales, mostrar claramente cuándo una parcela no dispone de información y facilitar la consulta de todas las parcelas asignadas al asesor. Además, sugirió incorporar un historial de visitas técnicas y permitir guardar inspecciones y recomendaciones sin conexión a internet para sincronizarlas posteriormente. Estas observaciones reflejan su interés en contar con una herramienta que facilite el seguimiento agrícola y optimice el trabajo de los asesores técnicos.

---

### Entrevista 6 – Productor agrícola (Segmento 1)

| Campo                            | Información                     |
|----------------------------------|---------------------------------|
| Nombre completo                  | Juan José Razuri                |
| Edad                             | 38 años                         |
| Distrito                         | Huanuco                         |
| Ocupación                        | Productor agrícola              |
| Fecha de entrevista              | 25/11/2026                      |
| Duración                         | 6:59                            |
| URL del video (Microsoft Stream) | <https://tinyurl.com/svt4dhct>  |
| Minutaje                         | 31:40 - 38:39                   |

#### Captura de la entrevista

![Juan](assets/img/chapter-5/validation-interviews/validacion-6.png)

#### Resumen de Respuestas

Juan José cuenta con aproximadamente 20 años de experiencia en la agricultura y actualmente se dedica principalmente al cultivo de papa y otros productos según la temporada. Registra manualmente sus gastos de producción en cuadernos, incluyendo semillas, fertilizantes, jornales y otros insumos, lo que en ocasiones dificulta llevar un control exacto de sus inversiones. Asimismo, señala que necesita recorrer físicamente sus parcelas para conocer el estado de sus cultivos e identificar posibles problemas.

Considera que SumaqAgro sería una herramienta útil porque le permitiría monitorear sus cultivos mediante imágenes satelitales, controlar los costos reales de producción por parcela y recibir alertas anticipadas sobre amenazas climáticas o fitosanitarias. Durante la evaluación del prototipo, encontró que el registro de costos era sencillo y práctico; sin embargo, tuvo algunas dificultades para interpretar los indicadores del monitoreo satelital, por lo que recomendó incorporar explicaciones más claras. Finalmente, manifestó su disposición a utilizar la plataforma, siempre que sea fácil de manejar, proporcione información confiable y permita acceder desde un celular.

### 5.3.3. Evaluaciones según heurísticas

La evaluación según heurísticas se realizó a partir de las sesiones de validación de SumaqAgro con los tres segmentos de usuarios: agricultores, directivos de cooperativas y asesores técnicos. Se revisaron sus comentarios durante la interacción con el prototipo, considerando aspectos relacionados con la usabilidad, la arquitectura de información y el diseño inclusivo (Inclusive Design). El objetivo fue identificar dificultades que pudieran afectar la comprensión y utilización de la plataforma, así como reconocer los aspectos que tuvieron una valoración positiva.

#### Información general

| Campo                    | Información                                                                                                               |
|--------------------------|---------------------------------------------------------------------------------------------------------------------------|
| **Carrera**              | Ingeniería de Software                                                                                                    |
| **Curso**                | Desarrollo de Aplicaciones Open Source                                                                                    |
| **Sección**              | 7742                                                                                                                      |
| **Profesores**           | Ángel Augusto Velasquez Nuñez                                                                                             |
| **Auditor**              | El equipo Dymbia                                                                                                          |
| **Clientes**             | Mateo y Juan José Razuri (agricultores); Diego y Camila (directivos de cooperativas); Jeff y Valeria (asesores técnicos). |

#### SITE o APP A EVALUAR

SumaqAgro – Web Application

#### Tareas a evaluar

El alcance de esta evaluación comprende la revisión de la experiencia de los usuarios durante las sesiones de validación del prototipo de SumaqAgro. Se consideraron las siguientes tareas:

1.  Revisar el monitoreo satelital de una parcela e interpretar el estado del cultivo.
2.  Localizar parcelas en el mapa y consultar su información geográfica.
3.  Registrar costos de producción y consultar resultados por parcela.
4.  Revisar alertas agrícolas.
5.  Consultar la información de productores y sus parcelas en el módulo de gestión y certificación.
6.  Valorar los certificados digitales para la documentación de auditorías.
7.  Consultar la información centralizada de calidad y trazabilidad de lote.
8.  Visualizar la evolución histórica de los indicadores satelitales de una parcela.
9.  Valorar los registros e informes digitales para el seguimiento de visitas técnicas y recomendaciones.

No está incluida en esta versión de la evaluación la siguiente tarea:

Consulta al asesor y envío de foto de plaga

#### Escala de severidad

Los problemas identificados serán puntuados tomando en cuenta la siguiente escala de severidad:

| Nivel | Descripción |
|---|---|
| **1** | Problema superficial: puede ser fácilmente superado por el usuario u ocurre con muy poca frecuencia. No necesita ser corregido, a menos que exista disponibilidad de tiempo. |
| **2** | Problema menor: puede ocurrir con mayor frecuencia o representa cierta dificultad para el usuario. Se le debería asignar una prioridad baja para resolverlo en el siguiente release. |
| **3** | Problema mayor: ocurre frecuentemente o los usuarios no son capaces de resolverlo. Es importante corregirlo y asignarle una prioridad alta. |
| **4** | Problema muy grave: tiene un gran impacto e impide al usuario continuar utilizando la herramienta. Es indispensable corregirlo antes del lanzamiento. |

#### Tabla resumen

A partir de las observaciones de los entrevistados durante la evaluación del prototipo, se identificaron cuatro problemas relacionados con la interpretación de los indicadores satelitales, la información de las alertas, el acceso al historial de asesoría y la exportación de reportes para cooperativas.

| #  | Problema                                                                                                                             | Escala de severidad | Heurística/Principio violado                             |
|----|--------------------------------------------------------------------------------------------------------------------------------------|:-------------------:|----------------------------------------------------------|
| 1  | Los indicadores satelitales y los datos del mapa se muestran sin una explicación en lenguaje sencillo que permita decidir qué hacer. |          3          | Usability: Coincidencia entre el sistema y el mundo real |
| 2  | Las alertas agrícolas no indican vigencia, zona de afectación ni tiempo de atención recomendado                                      |          2          | Usability: Visibilidad del estado del sistema            |
| 3  | El historial de visitas técnicas, diagnósticos y recomendaciones por parcela no resulta evidente para el asesor                      |          3          | Usability: Reconocer antes que recordar                  |
| 4  | La cooperativa no cuenta con reportes de producción y calidad ni con exportación a Excel                                             |          2          | Usability: Flexibilidad y eficiencia de uso              |

#### Descripción de problemas

**PROBLEMA 1: Los indicadores satelitales y los datos del mapa se muestran sin una explicación en lenguaje sencillo que permita decidir qué hacer**

Severidad: 3

Heurística Violada:Usability - Coincidencia entre el sistema y el mundo real

Problema:

Tres de los seis entrevistados (50 %), pertenecientes a los Segmentos 1 y 3, manifestaron dificultades para interpretar la información satelital. Mateo (Segmento 1) comprendió el funcionamiento general del mapa y del registro de parcelas, pero tuvo dudas sobre los números que aparecen en la información geográfica y señaló que necesita explicaciones más sencillas para saber si conviene visitar una parcela y qué aspectos revisar durante el recorrido. Juan José (Segmento 1) indicó que al inicio le costó comprender algunos indicadores del monitoreo satelital porque no está acostumbrado a interpretar ese tipo de información, y sugirió incluir pequeñas explicaciones. Valeria (Segmento 3), si bien considera muy útil la información satelital, recomendó mejorar las explicaciones de los indicadores. Los indicadores se presentan con terminología técnica y valores numéricos, lo que dificulta la toma de decisiones de usuarios con poca experiencia tecnológica.

![1](assets/img/chapter-5/heuristics/heuristic-1.png)

Recomendación:

Agregar a cada indicador (NDVI, humedad) un texto breve de ayuda contextual (tooltip o ícono de información) con una definición en lenguaje cotidiano. Mostrar siempre el estado cualitativo (Óptimo, Bajo Control, Alerta) junto al valor numérico, acompañado de una acción sugerida (por ejemplo, Se recomienda visitar la parcela y revisar el estado de las hojas).

---

**PROBLEMA 2: Las alertas agrícolas no indican vigencia, zona de afectación ni tiempo de atención recomendado**

Severidad:2

Heurística Violada:Usabilidad – Visibilidad del estado del sistema

Problema:

Mateo (Segmento 1) indicó que, antes de tomar una decisión, revisaría si el aviso corresponde a su zona y si continúa vigente, y consideró importante que las alertas incluyan recomendaciones sobre las acciones a realizar y el tiempo durante el cual debe mantenerse atento a una posible afectación del cultivo. Juan José (Segmento 1) añadió que las alertas deben ser fáciles de entender. 


![2](assets/img/chapter-5/heuristics/heuristic-2.png)

Recomendación:

Incluir en cada alerta la zona afectada, la fecha y hora de emisión, la vigencia (o fecha estimada de fin), el estado (vigente / finalizada) y el tiempo de atención recomendado, junto con las medidas a seguir redactadas en lenguaje sencillo.

---

**PROBLEMA 3: El historial de visitas técnicas, diagnósticos y recomendaciones por parcela no resulta evidente para el asesor**

Severidad: 3

Heurística Violada: Usability - Reconocer antes que recordar

Problema:

Los dos asesores entrevistados (Segmento 3) coincidieron en la necesidad de contar con un historial de visitas técnicas. Jeff señaló que dispone hoy de un cuaderno de campo, archivos de Excel y fotografías enviadas por WhatsApp, lo que dificulta recuperar antecedentes y recomendaciones de meses anteriores, y consideró que este historial sería incluso más importante que el monitoreo satelital, pues permitiría evaluar si las recomendaciones dieron resultado y disponer de evidencia ante pérdidas de cultivo. 

Valeria recomendó incorporar un historial de visitas técnicas y que los registros estén relacionados con cada parcela, para conocer qué problemas se identificaron antes y qué acciones se recomendaron. 
Esta necesidad se expresó como recomendación de mejora, por lo que indica que el historial no resultó evidente durante la sesión.

![3](assets/img/chapter-5/heuristics/heuristic-3.png)

Recomendación:

Incorporar en el detalle de cada parcela una línea de tiempo con las visitas, diagnósticos y recomendaciones del asesor, con acceso desde la vista de monitoreo, de modo que el asesor reconozca los antecedentes sin tener que recordarlos o buscarlos en otros medios. Incluir en el historial un indicador del resultado de cada recomendación (aplicada / sin seguimiento).

---

**PROBLEMA 4: La cooperativa no cuenta con reportes de producción y calidad ni con exportación a Excel**

Severidad: 2

Heurística violada: Usabilidad – Flexibilidad y eficiencia de uso

Problema:

Los dos entrevistados del Segmento 2 coinciden en la necesidad de generar reportes y obtener la información fuera de la plataforma. Diego solicitó reportes de producción y calidad, exportar información a Excel y consultar rápidamente los registros de cada productor. Camila solicitó la generación automática de reportes, la descarga de certificados y la consulta del historial de cada productor. Actualmente ambos gestionan la información con archivos de Excel y documentos físicos, por lo que la exportación a Excel evita la doble digitación. 

![4](assets/img/chapter-5/heuristics/heuristic-4.png)

Recomendación:

Incorporar en las vistas de productores, lotes y certificados un menú de exportación (PDF y Excel) y un reporte consolidado de producción y calidad por campaña, filtrable por productor y por lote, respetando la nomenclatura del Lenguaje Ubicuo del proyecto.

---

## 5.4. Video About-the-Product

El video "About the Product" presenta la propuesta de valor de SumaqAgro, el problema que resuelve y cómo funciona la plataforma para sus tres segmentos objetivo: pequeños y medianos agricultores independientes, directivos de cooperativas agrarias e ingenieros agrónomos y asesores técnicos. Está dirigido a los visitantes del Landing Page, que desean conocer el modelo de negocio y las características del producto, y a los usuarios de la aplicación, que desean realizar tareas de monitoreo, costos y certificación. El tono es cercano, claro y confiable, consistente con el del producto.

#### Información General del Video

| Campo | Detalle |
| :--- | :--- |
| **Título del Video** | SumaqAgro: Accessible Precision Agriculture for Potato and Coffee Farmers |
| **Nombre del archivo** | upc-pre-202620-1ASI0729-2620-7742-dymbia-about-the-product-sprint-3.mp4 |
| **Duración** | 1 minuto 45 segundos |
| **Fecha de Grabación** | 15/11/2026 |
| **URL YouTube** | [https://youtu.be/QbSAPVPGZsU](https://youtu.be/QbSAPVPGZsU) |
| **URL Microsoft Stream** | [https://upcedupe-my.sharepoint.com/…/AccessDenied.aspx…](https://upcedupe-my.sharepoint.com/personal/u20241e417_upc_edu_pe/_layouts/15/AccessDenied.aspx?Source=https%3A%2F%2Fupcedupe-my.sharepoint.com%2Fpersonal%2Fu20241e417_upc_edu_pe%2Fdocuments%2Fvideo+project+5.mp4%3Fweb%3D1&correlation=d6324fa2-10ee-e000-3696-d4d5f11b65eb&Type=item&name=4d49010d-13d2-4a1e-99b9-1143a1033fdc&listItemId=144&listItemUniqueId=83413582-5dac-44f5-9849-855dd2146e07&allowautoredirecttosource=true) |

**Screenshot del video:**

[![Screenshot del Video About-the-Product de SumaqAgro](assets/img/chapter-5/about-product.png)](https://youtu.be/QbSAPVPGZsU)

#### Contenido del Video

El video está estructurado en las siguientes secciones:

1. **Introducción (0:00 - 0:20):** Presentación de la startup Dymbia y de la problemática del agro peruano: pérdidas de cosecha por heladas, sequías y plagas detectadas tarde, y costos de producción que no se registran.
2. **Propuesta de Solución (0:20 - 0:44):** Presentación de SumaqAgro como una plataforma web de agricultura de precisión, basada en datos satelitales abiertos y sin sensores ni hardware en campo, junto con sus cuatro soluciones y los planes Semilla, Cooperativa Pro y Asesor Técnico.
3. **Funcionalidades Principales (0:44 - 1:16):** Escenas de interacción con la aplicación:
   * Registro y delimitación de parcelas en el mapa.
   * Monitoreo de la salud del cultivo con los índices NDVI y NDWI.
   * Registro de gastos de campaña y cálculo del precio de equilibrio por saco.
   * Reportes de plagas, inspecciones y recetas técnicas.
   * Certificados digitales de calidad y origen con código QR.
4. **Testimonios (1:16 - 1:40):** Opiniones de usuarios que participaron en las entrevistas de validación, una por cada segmento objetivo: agricultor independiente, director de cooperativa e ingeniero agrónomo y asesor técnico.
5. **Llamada a la Acción (1:40 - 1:45):** Invitación a visitar el Landing Page de SumaqAgro y conocer sus planes.

#### Incrustación en el Landing Page

El video "About the Product" está incrustado en el Landing Page, en la sección de Soluciones, lo que permite que los visitantes vean una introducción visual de SumaqAgro antes de consultar los planes de suscripción o contactarnos.

**URL del Landing Page donde está el video:** [https://sumaqagro-landing-page.pages.dev/#solutions](https://sumaqagro-landing-page.pages.dev/#solutions)
