# Capítulo V: Product Implementation, Validation & Deployment


En este capítulo el equipo documenta el proceso de implementación, configuración, despliegue y validación de los productos digitales de Avisum. Para la entrega AV1, el alcance cubre la configuración del entorno de trabajo del equipo y el Sprint 1, correspondiente a la primera versión desplegada del Landing Page.


## 5.1. Software Configuration Management

En esta sección se documentan las decisiones y convenciones adoptadas por el equipo para mantener la consistencia del proyecto durante su ciclo de vida.

### 5.1.1. Software Development Environment Configuration

| Producto | Propósito de uso | Ruta de referencia / descarga |
|---|---|---|
| WebStorm 2024.1+ | IDE principal para desarrollo Angular/TypeScript | https://www.jetbrains.com/webstorm/ |
| Node.js 18.19+ / 20.9+ | Entorno de ejecución de JavaScript | https://nodejs.org |
| npm 9+ | Gestor de paquetes | Incluido con Node.js |
| Angular CLI 18.2 | Scaffolding y build tooling del Landing Page | https://angular.io/cli |
| Angular 18 (standalone components) | Framework de construcción del Landing Page | https://angular.io |
| Tailwind CSS v4 (`@tailwindcss/postcss`) | Sistema de utilidades de estilos | https://tailwindcss.com |
| TypeScript 5.5 | Lenguaje de programación del Landing Page | https://www.typescriptlang.org |
| Prettier 3.7 | Formateo automático de código (`npm run format`) | https://prettier.io |
| GitHub | Control de versiones y colaboración | > **PENDIENTE:** URL del repositorio |
| Trello / Jira / YouTrack | Gestión del Product Backlog y Sprint Backlog | > **PENDIENTE:** URL del board |
| Figma / UXPressia | Diseño UX/UI (ya referenciado en Cap. IV) | Ver Cap. IV |


- **Consistencia arquitectónica:** el Landing Page se organiza bajo una estructura de capas inspirada en Domain-Driven Design (`domain → application ← infrastructure`, consumida por `presentation`), con la regla de dependencia `presentation → application → domain ← infrastructure`. Esto permite que el equipo aplique el mismo lenguaje arquitectónico que se documentará para la Web Application (Cap. 4.6), facilitando la curva de aprendizaje interna.
- **Reemplazo de fuente de datos sin fricción:** el contenido del Landing Page hoy proviene de un repositorio en memoria (`InMemoryLandingContentRepository`) que implementa el puerto `LandingContentRepository` del dominio; el equipo puede sustituirlo en el futuro por un repositorio conectado a una API real sin modificar el dominio ni la presentación.
- **El artefacto final sí es estático:** `npm run build:prod` genera un `dist/avisum-landing` compuesto enteramente por HTML, CSS y JavaScript compilado — sin necesidad de un servidor Node en producción — por lo que el despliegue cumple con la naturaleza de "sitio web estático" exigida en el enunciado, aunque el proceso de autoría difiera de HTML/CSS/JS puro.

Esta decisión se documenta de forma transparente como una desviación deliberada, sujeta a la validación del docente durante la sustentación de AV1.


### 5.1.2. Source Code Management

El equipo utiliza GitHub como plataforma de control de versiones, aplicando GitFlow como workflow de branching.

| Repositorio | URL |
|---|---|
| Landing Page (`avisum-landing`) | https://github.com/G3-Avisum-OpenSource/avisum-landing.git |

**Convenciones de branches:**

| Branch | Convención de nombre | Ejemplo |
|---|---|---|
| Principal | `main` | `main` |
| Desarrollo | `develop` | `develop` |
| Feature |  | |
| Release |  | |
| Hotfix |  |  |

**Conventional Commits:** se aplican los tipos estándar (`feat:`, `fix:`, `docs:`, `style:`, `refactor:`, `chore:`, `test:`), redactados en inglés y en modo imperativo (p. ej. `feat: add hero section with live monitoring widget`).



### 5.1.3. Source Code Style Guide & Coding Conventions

- **Angular / TypeScript:** se sigue el [Angular coding style guide](https://angular.io/guide/styleguide) y el [Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html). Todo el código (variables, clases, componentes, archivos) se nombra en inglés.
- **Formateo automático:** Prettier, ejecutado vía `npm run format` sobre `src/**/*.{ts,html,scss}`, garantiza un estilo consistente sin intervención manual.
- **Nomenclatura de archivos:** kebab-case para archivos (`hero.component.ts`), PascalCase para clases e interfaces (`LandingContentService`), camelCase para métodos y propiedades.
- **Organización por capas (DDD):** cada feature del Landing Page (por ahora, `landing/`) se organiza en cuatro carpetas:

  ```
  landing/
  ├── domain/            Modelos y contratos (LandingContentRepository), sin dependencias externas
  ├── application/        Casos de uso (LandingContentService)
  ├── infrastructure/      Implementaciones concretas (InMemoryLandingContentRepository)
  └── presentation/        Componentes y páginas Angular (navbar, hero, stats-section, etc.)
  ```

  Esta separación evita que el dominio conozca detalles de Angular o de la fuente de datos concreta, y es consistente con el vocabulario de Bounded Contexts que el equipo usará en el diseño de la Web Application (ver Cap. 4.6).


## 5.2. Landing Page, Services & Applications Implementation

#### 5.2.1. Sprint 1

##### 5.2.1.1. Sprint Planning 1

Para este primer Sprint, el equipo estableció como objetivo principal la implementación y despliegue de la primera versión de la Landing Page del sistema Avisum.

| Campo | Detalle |
|-------|---------|
| Sprint # | Sprint 1 |
| Date | 2026-04-10 |
| Time | 08:00 PM |
| Location | Reunión virtual vía Google Meet |
| Prepared By | Blancas Chavez, Carlos |
| Attendees | Portal Inga, Waldo Alonso / Diego Llamozas / Blancas Chavez, Carlos / Reyes, Joaquin / Rodrigo Miraval |
| Sprint N-1 Review Summary | Al ser el primer Sprint del proyecto, no existe un Sprint anterior que revisar. Se inicia desde cero con la implementación del producto. |
| Sprint N-1 Retrospective Summary | Al ser el primer Sprint, no existe retrospectiva previa. El equipo acordó mantener comunicación constante y respetar los tiempos establecidos. |
| Sprint 1 Goal | Our focus is on developing and deploying the first version of the Avisum Landing Page, aimed at communicating the value proposition of improving security in public transportation. We believe it delivers a clear understanding of the system's benefits (driver verification, panic button, and passenger monitoring) to potential clients. This will be confirmed when the Landing Page is accessible, includes all key sections, and allows smooth navigation for users. |
| Sprint N Velocity | 10 |
| Sum of Story Points | 10 |

##### 5.2.1.2. Aspect Leaders and Collaborators

| Team Member | GitHub Username | Configuración del Repositorio y CI/CD (L/C) | Estructura Base del Landing Page (L/C) | Funcionalidades Interactivas (L/C) | Corrección de Contenido (L/C) |
|------------|-----------------|---------------------------------------------|----------------------------------------|-----------------------------------|-------------------------------|
| Portal Inga, Waldo Alonso | apiw-07 | L | C | C | C |
| Llamozas Diaz, Edson Diego | DiegoLlamozas | C | C | C | L |
| Blancas Chavez, Carlos | CarlosBlancas969 | C | L | L | C |
| Reyes, Joaquin | JoakoRM | C | C | C | L |
|  | RodMiraval | C | C | C | L |

##### 5.2.1.3. Sprint Backlog 1

El objetivo principal de este Sprint fue implementar y desplegar la primera versión de la Landing Page del sistema Avisum.

| Sprint # | Sprint 1 | | | | | | |
|----------|----------|-|-|-|-|-|-|
| **User Story** | | **Work-item / Task** | | | | | |
| Id | Title | Id | Title | Description | Estimation | Assigned To | Status |
| US-08 | Visualizar información del servicio | T-01 | Configuración inicial del repositorio | Crear repositorio en GitHub, inicializar proyecto con HTML/CSS/JS y configurar archivos base (.gitignore, README). | 2 | Waldo Portal | Done |
| US-08 | Visualizar información del servicio | T-02 | Configurar despliegue | Configurar Vercel para publicar la Landing Page. | 3 | Carlos Blancas | Done |
| US-08 | Visualizar información del servicio | T-03 | Desarrollo estructura base | Implementar secciones principales: hero, problemática, propuesta, beneficios y footer. | 4 | Carlos Blancas | Done |
| US-08 | Visualizar información del servicio | T-04 | Implementar funcionalidades del sistema | Mostrar funcionalidades clave: QR, botón de pánico y conteo de pasajeros. | 3 | Carlos Blancas | Done |
| US-08 | Visualizar información del servicio | T-05 | Implementar navegación | Permitir navegación entre secciones (scroll y menú). | 2 | Joaquin Reyes | Done |
| US-08 | Visualizar información del servicio | T-06 | Integración de contenido | Redactar contenido basado en problemática y solución Avisum. | 2 | Llamozas Diaz, Edson Diego | Done |
| US-08 | Visualizar información del servicio | T-07 | Revisión y validación | Corrección de errores, ortografía y pruebas de navegación. | 2 | [RodMiraval] | Done |

#### 5.2.1.4. Development Evidence for Sprint Review

Esta sección detalla los pasos necesarios para desplegar de forma satisfactoria los productos digitales que componen la solución:

**1\. Landing Page \- HTML, CSS y TypeScript**

Para que nuestra landing page esté disponible para todos nuestros usuarios, la publicamos como un sitio web utilizando la plataforma de GitHub. El proceso se llevó a cabo de la siguiente manera:

Registro en GitHub Creamos una cuenta en GitHub para poder gestionar los repositorios del proyecto y almacenar el código de la Landing Page de Avisum

#### 5.2.1.5. Execution Evidence for Sprint Review

Durante el Sprint 1 se implementó y desplegó la primera versión del Landing Page de Avisum, cubriendo las siguientes vistas:

**Sección Hero y navegación principal**
<!-- IMAGEN HERO SECTION -->
<img src="imgs/landing-hero.png">

La vista de entrada presenta el navbar con acceso a las secciones "Características", "Cómo Funciona", "Estadística" y "Apoyo" (US21), junto con el mensaje principal de propuesta de valor ("Cortamos la amenaza antes de que suba") y una descripción del servicio orientada a ambos frentes del negocio: verificación de identidad, botón de pánico y seguimiento GPS de flota (US08, US38). Se incluye además un mockup del panel "Central de Operaciones" que anticipa visualmente el panel de monitoreo descrito en el Impact Map (Cap. 3.2).


**Sección de estadísticas de impacto**
<!-- IMAGEN ESTADISTICAS -->
<img src="imgs/landing-stats.png">

Se presentan tres cifras destacadas (rutas monitoreadas, conductores protegidos, reducción de incidentes reportados), correspondientes a US18. *Pendiente de definición:* dado que Avisum aún no opera comercialmente, el equipo debe decidir si estas cifras se presentan como métricas objetivo/proyectadas (con el rótulo correspondiente) o si se sustituyen por las estadísticas de la problemática ya documentadas en el Cap. 1.2.1 (p. ej. los datos de la PNP y el Ministerio Público), para mantener coherencia y transparencia con el resto del informe.

**Sección "Tres capas de defensa operativa"**
<!-- IMAGEN FEATURES -->
<img src="imgs/landing-features.png">

Se listan las funcionalidades del sistema (US09): Verificación de Identidad, Alerta de Pánico en Tiempo Real, Seguimiento GPS de la Flota, Conteo de Pasajeros, y Alertas Inteligentes. *Nota de consistencia:* "reconocimiento facial" (mencionado en la descripción de Verificación de Identidad) y "Conteo de Pasajeros" no cuentan aún con User Stories propias en el Product Backlog (Cap. 3.1); se recomienda añadirlas o ajustar la copy para que el informe y el producto cuenten la misma historia ante el jurado.

**Sección "Cómo funciona"**
<!-- IMAGEN HOW IT WORKS -->
<img src="imgs/landing-how-it-works.png">

Se presenta el flujo operativo en cuatro pasos (inicio de turno verificado, monitoreo constante, alerta inmediata, intervención y coordinación), reforzando la comprensión de la propuesta de valor (US08/US38) mediante una narrativa secuencial del servicio.

**Sección de cierre (CTA) y footer**
<!-- IMAGEN CTA Y FOOTER -->
<img src="imgs/landing-cta-footer.png">

Incluye un llamado a la acción ("Solicita una auditoría de seguridad para tu flota") orientado al segmento de empresas, con dos botones ("Solicitar Demo", "Hablar con Operaciones"), y el footer con enlaces de navegación repetidos. *Pendiente:* el enunciado exige un call-to-action por cada segmento objetivo, redirigiendo a la vista correspondiente en la Web Application. Actualmente solo existe un CTA orientado a empresas; falta un CTA equivalente para el segmento de conductores (p. ej. "Regístrate como conductor"). Dado que la Web Application se implementa recién en TB1, se puede dejar el enlace apuntando a un ancla temporal o página "próximamente", documentando la limitación.

##### 5.2.1.6. Services Documentation Evidence for Sprint Review

Durante el Sprint 1, el alcance de implementación se limitó exclusivamente al Landing Page estático. No se desarrollaron ni desplegaron Web Services (RESTful API) en esta iteración, por lo que no aplicadocumentación de endpoints para este Sprint. La documentación de servicios web se incorporará a partir del Sprint 2, conforme a lo planificado en el Product Backlog.

##### 5.2.1.7. Software Deployment Evidence for Sprint Review

Las principales funcionalidades implementadas durante este sprint abarcan desde la estructura básica de navegación hasta características avanzadas de experiencia de usuario. Se estableció una arquitectura sólida que incluye la implementación de componentes reutilizables, un sistema de enrutamiento eficiente, y la integración de estilos globales que reflejan la identidad visual de SafeBus definida previamente en las guías de estilo.
El trabajo de desarrollo se organizó siguiendo las mejores prácticas de versionado con Git Flow, donde cada funcionalidad fue desarrollada en ramas específicas y posteriormente integrada a través de pull requests debidamente revisados. Esto garantizó la calidad del código y la colaboración efectiva entre los miembros del equipo de UrbanGuard, cada uno especializado en diferentes aspectos del desarrollo front-end.
Adicionalmente, se implementaron mejoras significativas en diseño responsive para asegurar una experiencia óptima en diferentes dispositivos, optimizaciones de rendimiento para cargas rápidas de página, y consideraciones de accesibilidad web siguiendo estándares WCAG para garantizar que la plataforma sea inclusiva para todos los operadores de transporte, conductores y usuarios potenciales de SafeBus.

1. Primera funcionalidad: Sección Hero con título principal, estadísticas de impacto (340+ Rutas monitoreadas en Lima y Callao, +1000 conductores protegidos, 68% Reduccion de incidentes reportados) y llamada a la acción.
2. Segunda funcionalidad: Sección de características con las 6 funcionalidades del sistema (Verificación QR, Botón de Pánico, Conteo de Pasajeros, Monitoreo Real, Alertas Inteligentes, Soporte 24/7).
3. Tercera funcionalidad: Sección ¿Cómo funciona SafeBus? con los 4 pasos del flujo operativo (Inicio de Turno, Monitoreo Constante, Alerta Inmediata, Intervención).
Otras mejoras: Banda de estadísticas, sección CTA de auditoría de seguridad, footer con información de UrbanGuard, ajustes de diseño responsive y optimización de rendimiento.
Durante el Sprint 1 se realizó el despliegue de la Landing Page de SafeBus utilizando dos plataformas de hosting: GitHub Pages y Vercel. La lading page fue desarrollado con **React + Vite** y el código fuente se encuentra alojado en el repositorio público de la organización UrbanGuard en GitHub.
---

### Despliegue en GitHub Pages

1. Se creó el repositorio público en la organización de GitHub del equipo UrbanGuard y se subió el código fuente de la landing page construida con React + Vite.
2. Se accedió a la sección **Settings** del repositorio. Dentro de **Pages**, se seleccionó la rama `main` como origen de publicación y se guardaron los cambios para activar la publicación automática.
3. Se configuró el archivo `vite.config.js` con el parámetro `base: '/avisum-landing/'` para que las rutas de los assets funcionen correctamente bajo el subdominio de GitHub Pages.
4. Se creó el archivo de workflow `.github/workflows/deploy.yml` para automatizar el build y despliegue mediante GitHub Actions cada vez que se realice un push a la rama `main`.
5. Una vez activado el despliegue, GitHub Pages generó la URL pública del sitio desde donde cualquier usuario puede acceder a la landing page de SafeBus sin necesidad de credenciales.

---

### Despliegue en Vercel

1. Se vinculó el repositorio de GitHub con una cuenta de Vercel mediante la integración oficial de GitHub en la plataforma.
2. Vercel detectó automáticamente el framework Angular y configuró el build sin necesidad de parámetros adicionales.
3. Se generó la URL pública del sitio:

   > **https://lading-page-six-psi.vercel.app/**


4. Vercel realiza redeploy automático cada vez que se hace un push a la rama `main`, garantizando que la versión publicada siempre refleje el estado más reciente del repositorio.

##### 5.2.1.8. Team Collaboration Insights during Sprint

Durante el Sprint 1, todos los miembros del equipo participaron activamente en la implementación del Landing Page, evidenciando a traves de los commits registrados en el repositorio `informe-del-proyecto`. El trabajo se distribuyó de manera colaborativa: Fernando Espiritu lideró la configuración del repositorio y el pipeline de despliegue; Carlos Blancas y Leonardo Delgado se encargaron del desarrollo de funcionalidades interactivas y animaciones; Boris Alvarado e Ivonne Ibañez contribuyeron con correcciones de contenido y en la estructura base de la página.

El equipo aplicó GitFlow como estrategia de control de versiones, trabajando en la rama `develop` y realizando la integración a `main` mediante Pull Requests revisados y aprobados por otros miembros. Se realizaron un total de 4 Pull Requests durante el Sprint.
<!-- IMAGEN COMMITS SPRINT 1 -->
<img src="imgs/commits_sprint1.png">


------

##### 5.2. Sprint 2

##### 5.2.2.1.Sprint Planning 2.

---
| Campo | Detalle |
|---|---|
| Sprint # | Sprint 2 |
| Date | 2026-10-07 |
| Time | 07:00 PM |
| Location | Reunión virtual vía Meet |
| Prepared By | Reyes Muñoz, Joaquin Leonardo |
| Attendees | Portal Inga, Waldo Alonso / Diego Llamozas / Blancas Chavez, Carlos / Reyes, Joaquin / Rodrigo Miraval |
| Sprint 1 Review Summary | Durante el Sprint 1 se logró implementar exitosamente la primera versión funcional de la plataforma UrbanGuard, incluyendo autenticación del conductor, monitoreo básico y visualización inicial del sistema. El equipo cumplió los objetivos planteados y consolidó la estructura principal del proyecto. |
| Sprint 1 Retrospective Summary | En la retrospectiva del Sprint 1, el equipo identificó como fortalezas la buena comunicación, la correcta distribución de tareas y el trabajo colaborativo mediante GitHub. Como mejora, se acordó optimizar la integración de componentes y realizar validaciones más frecuentes antes de los merges. |
| Sprint 2 Goal | Our focus for Sprint 2 is implementing and integrating the core operational functionalities of UrbanGuard, including emergency alerts, real-time monitoring, passenger tracking, driver validation, and administrative dashboards. We believe this sprint will strengthen the platform’s operational flow and improve the monitoring experience for transport management personnel. This will be confirmed when all modules are functional, interconnected, and accessible through the application dashboard. |
| Sprint 2 Velocity | 24 |
| Sum of Story Points | 24 |


##### 5.2.2.2. Aspect Leaders and Collaborators

| Team Member | GitHub Username | Authentication | Emergency Alerts | Monitoring & Tracking | Driver Management | Dashboard & Reports |
|---|---|---|---|---|---|---|
| Blancas Chavez, Carlos | CarlosBlancas969 | L | C | L | C | C |
| Miraval Pomalaya, Rodrigo Jesus | RodMiraval | C | C | L | L | C |
| Llamozas Diaz, Edson Diego | DiegoLlamozas | C | C | C | C | L |
| Reyes Muñoz, Joaquin Leonardo| JoakoRM | C | L | C | C | L |
| Portal Inga, Waldo Alonso | apiw-07 | C | L | C | C | L |

----

##### 5.2.2.3. Sprint Backlog 2

El objetivo del Sprint 2 fue implementar e integrar las funcionalidades principales de Avisum, incluyendo verificación del conductor, gestión de turnos, alertas de emergencia, monitoreo de flota y herramientas administrativas, separando el acceso del conductor y del administrador y simulando el backend con una API REST falsa (json-server).

| User Story ID | Título de la historia | Task ID | Tarea | Descripción | Estimación (horas) | Responsable propuesto | Estado |
|---|---|---|---|---|---|---|---|
| US01, US14, US22 | Verificar identidad y autorización del conductor | T-01 | Implementar acceso del conductor | Validar el código (sin distinguir mayúsculas ni espacios) contra la API simulada, mostrar los errores "Código inválido" y "Conductor no autorizado" y bloquear el ingreso de conductores desactivados. | 10 | Waldo Portal | Done |
| US51 | Verificar identidad mediante QR o código manual | T-02 | Implementar pantalla de verificación QR | Crear la interfaz de escaneo simulado y la alternativa de ingreso manual del código. La lectura real con la cámara queda pendiente. | 6 | Rodrigo Miraval | Done |
| US02, US11 | Registrar inicio de turno | T-03 | Registrar acceso autorizado e inicio de turno | Mostrar la confirmación de acceso y guardar el turno (POST /shifts) asociado al conductor y su unidad en la API simulada. | 8 | Edson Diego Llamozas | Done |
| US26 | Consultar estado del servicio | T-04 | Implementar dashboard del conductor | Presentar el estado del turno, el tiempo transcurrido, la ruta y las cifras simuladas de distancia, pasajeros y recaudación. | 8 | Waldo Portal | Done |
| US03, US05, US12, US42 | Activar alerta de pánico y registrar su ubicación | T-05 | Implementar botón de pánico | Registrar una alerta crítica con la unidad y sus coordenadas en la API (POST /alerts) y mostrar la confirmación al conductor. | 10 | Carlos Blancas | Done |
| US04, US40, US54 | Recepción, clasificación y resolución de alertas | T-06 | Implementar atención de alertas en la central | Mostrar las alertas recibidas con su gravedad, permitir resolverlas y sincronizar los cambios en vivo entre pestañas del mismo navegador. | 10 | Joaquin Reyes | Done |
| US06, US07, US27, US28, US43 | Estado y ubicación de la flota | T-07 | Implementar monitoreo operacional | Integrar el mapa y la visualización de unidades activas, inactivas y en alerta en el centro de control. | 10 | Rodrigo Miraval | Done |
| US47, US48, US64, US65, US66, US67, US68 | Gestión de conductores | T-08 | Implementar gestión de conductores | Crear las opciones de búsqueda, registro, edición, desactivación, reactivación y eliminación sobre la API simulada, con validaciones de formulario (DNI, placa y ruta). | 10 | Edson Diego Llamozas | Done |
| US15, US69, US70, US71 | Asignación de unidades | T-09 | Implementar asignación de unidades | Mostrar las unidades con su estado en vivo y permitir reasignar conductores y rutas, guardando los cambios en la API simulada. | 8 | Carlos Blancas | Done |
| US23, US33, US56, US57 | Notificación a destinatarios y confirmación de recepción | T-10 | Implementar gestión de notificaciones | Administrar destinatarios (activar, agregar y eliminar) y mostrar el registro de entregas con confirmación simulada por tiempo. | 8 | Joaquin Reyes | Done |
| US58, US59 | Historial de turnos en vivo | T-11 | Implementar historial de turnos | Mostrar el tablero de conductores actualizado cada segundo y los turnos anteriores, con filtros por conductor y estado y un resumen de totales. | 8 | Rodrigo Miraval | Done |
| US34, US35, US44, US62, US63 | Métricas y comparación entre unidades | T-12 | Implementar panel de métricas | Calcular indicadores reales, el tiempo promedio de respuesta, las alertas por tipo y las comparaciones de kilómetros, pasajeros y recaudación. | 6 | Edson Diego Llamozas | Done |
| US25, US52 | Registrar cierre de turno y reporte | T-13 | Implementar cierre y reporte del servicio | Guardar la finalización del turno (PATCH /shifts/{id}/end) y presentar un reporte con duración, recorrido, pasajeros, recaudación y línea de tiempo. | 6 | Carlos Blancas | Done |
| US16, US55 | Consultar historial de emergencias | T-14 | Implementar consulta de alertas registradas | Mostrar las alertas anteriores del servicio, con su gravedad y estado, y el resumen por tipo. | 6 | Joaquin Reyes | Done |
| US01, US02, US03, US25, US26 | Flujo operativo del conductor | T-15 | Validar integración del flujo | Revisar el recorrido de verificación, inicio de turno, dashboard, alerta y cierre, dentro del entorno de demostración. | 6 | Waldo Portal | Done |
| US60 | Visualizar mi ubicación en el mapa | T-16 | Implementar mapa del conductor | Mostrar la posición de la unidad del conductor sobre el mapa, con su tiempo y distancia, actualizada en tiempo real. | 5 | Rodrigo Miraval | Done |
| US61 | Monitorear el conteo de pasajeros a bordo | T-17 | Implementar conteo de pasajeros | Presentar los pasajeros a bordo, los que abordaron y bajaron, la ocupación y la alerta de anomalía. Las cifras son simuladas. | 5 | Waldo Portal | Done |
| US53 | Consultar perfil del conductor | T-18 | Implementar perfil del conductor | Crear el carnet digital del conductor con sus datos y el estado de su turno en vivo. | 4 | Carlos Blancas | Done |
| US50, US72, US73, US74 | Control de acceso por rol | T-19 | Implementar acceso del administrador y separación de roles | Crear el acceso de administrador por código, proteger las rutas de cada rol, quitar los enlaces cruzados y habilitar el cierre de sesión. | 8 | Carlos Blancas | Done |
| US10, US13, US19, US20, US31, US32, US75, US76, US77, US78 | API REST simulada | T-20 | Configurar la API falsa con json-server | Crear la carpeta `server` con `db.json` y `server.js`, con los endpoints de conductores, unidades, alertas y turnos que consume el frontend. | 12 | Carlos Blancas | Done |
| — | Despliegue del Sprint 2 | T-21 | Desplegar la aplicación en Vercel | Preparar el build de producción, la configuración de rutas (`vercel.json`) y la API simulada del navegador, y publicar desde GitHub. | 4 | Carlos Blancas | Done |


---

##### 5.2.2.4. Development Evidence for Sprint Review


###### Introducción

Durante el Sprint 2, el equipo implementó el frontend de la Web Application de Avisum en Angular 18 (standalone components), cubriendo las funcionalidades núcleo del sistema: verificación de identidad del conductor, alerta de pánico, monitoreo de flota en tiempo real, gestión de conductores y paneles diferenciados por rol (conductor y administrador). La aplicación se organizó por Bounded Contexts —`iam`, `users`, `monitoring`, `alert-management`, `camera`, `profile`— replicando la misma estructura de capas adoptada para el Landing Page en el Sprint 1 (`domain → application ← infrastructure`, consumida por `presentation`), lo que permitió mantener la coherencia arquitectónica entre ambos productos digitales y facilitar la incorporación de los Web Services en el Sprint 3.

Como el backend real (RESTful API en Spring Boot) se implementa recién en el Sprint 3, el equipo construyó una **API falsa** con `json-server` (`server/db.json`) y un `fake-api.interceptor.ts` en `shared/infrastructure`, que simula los endpoints RESTful diseñados en el Capítulo IV sin modificar el dominio ni la capa de presentación de la aplicación. La sincronización en vivo entre la vista del conductor y la del administrador se logró mediante `BroadcastChannel`, funcional entre pestañas del mismo navegador.

El desarrollo se organizó aplicando GitFlow: el trabajo se realizó sobre la rama `develop`, con una rama de correcciones (`fix/sprint2-review-fixes`) creada a partir de la revisión interna del Sprint, e integrada a `main` mediante Pull Requests revisados. Se aplicaron **Conventional Commits** en las correcciones finales del Sprint (`fix(conductor):`, `docs:`); el equipo reconoce como oportunidad de mejora extender la convención a la totalidad de los commits desde el Sprint 3 en adelante.

###### Tabla de commits del Sprint 2

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
|---|---|---|---|---|---|
| `G3-Avisum-OpenSource/avisum-frontend` | `main` | `2d769ab` | Merge pull request #2 from G3-Avisum-OpenSource/develop | Develop | 2026-10-08 |
| `G3-Avisum-OpenSource/avisum-frontend` | `develop` | `e88ed29` | Merge pull request #1 from G3-Avisum-OpenSource/fix/sprint2-review-fixes | Fix/sprint2 review fixes | 2026-10-08 |
| `G3-Avisum-OpenSource/avisum-frontend` | `fix/sprint2-review-fixes` | `0d0095c` | fix(conductor): display shift revenue in Peruvian soles | — | 2026-10-08 |
| `G3-Avisum-OpenSource/avisum-frontend` | `fix/sprint2-review-fixes` | `55f8c8e` | docs: add class-level TSDoc to core services and views | — | 2026-10-08 |
| `G3-Avisum-OpenSource/avisum-frontend` | `fix/sprint2-review-fixes` | `e2457e7` | fix(conductor): set default GPS coordinates to Lima Metropolitana | — | 2026-10-08 |
| `G3-Avisum-OpenSource/avisum-frontend` | `develop` | `bbe5a87` | Update conductor-layout.ts | — | 2026-10-07 |
| `G3-Avisum-OpenSource/avisum-frontend` | `develop` | `0346009` | Update page-not-found.ts | — | 2026-10-07 |
| `G3-Avisum-OpenSource/avisum-frontend` | `develop` | `657daab` | Update api-console.ts | — | 2026-10-07 |
| `G3-Avisum-OpenSource/avisum-frontend` | `develop` | `f948e7a` | Update shift-history.ts | — | 2026-10-06 |
| `G3-Avisum-OpenSource/avisum-frontend` | `develop` | `cdf8565` | Update shifts-response.ts | — | 2026-10-06 |
| `G3-Avisum-OpenSource/avisum-frontend` | `develop` | `bffef8f` | Update README.md | — | 2026-10-06 |
| `G3-Avisum-OpenSource/avisum-frontend` | `main` | `673a2cb` | Initial commit | — | 2026-10-06 |

###### Relación de commits con los Bounded Contexts implementados

A continuación se relaciona cada commit con el Bounded Context o módulo del frontend sobre el que impacta, evidenciando la trazabilidad entre el trabajo de implementación y la arquitectura definida en el Capítulo IV:

| Bounded Context (Cap. IV) | Módulo en `src/app/` | Commits asociados | User Stories cubiertas |
|---|---|---|---|
| Identity & Access Management | `iam/` | `0346009`, `673a2cb` | US01, US14, US22 |
| Driver Management | `users/` | `cdf8565`, `f948e7a` | US14, US47, US48 |
| Emergency & Alert Management | `alert-management/` | `e2457e7`, `0d0095c`, `bbe5a87` | US03, US04, US05, US16, US23, US33, US34, US40, US42 |
| Fleet & Real-Time Monitoring | `monitoring/`, `shared/fleet-tracking.service.ts` | `f948e7a`, `657daab` | US06, US07, US26, US27, US28, US35, US43, US44 |
| Driver Profile (fuera del backlog) | `profile/` | `55f8c8e` | US01 |
| QR Scanner (soporte a verificación) | `camera/` | `0346009` | US01 |



Los commits `2d769ab` y `e88ed29` corresponden a merges de Pull Requests y no introducen cambios funcionales por sí mismos, pero se incluyen como evidencia de la aplicación de GitFlow y del flujo de revisión por pares durante el Sprint.

###### Notas de cierre

- La totalidad de los commits del Sprint 2 se registraron entre el 6 y el 8 de octubre de 2026, coincidiendo con la ventana de trabajo planificada en el Sprint Planning 2 (fecha del planning: 2026-10-07).
- La corrección de los mensajes de commit para alinearlos al estándar de Conventional Commits queda registrada como acción de mejora para el Sprint 3, junto con la incorporación de pruebas unitarias y de integración al repositorio de Web Services (ver 5.2.3.4).
- La evidencia de colaboración por autor (gráficos de commits de JoakoRM, DiegoLlamozas y CarlosBlancas969) se detalla y analiza en la sección 5.2.2.8. Team Collaboration Insights during Sprint.

----

##### 5.2.2.5. Execution Evidence for Sprint Review

Durante el Sprint 2 se implementó el frontend de la Web Application de Avisum en Angular, consumiendo una API falsa construida con **json-server** (`server/db.json`) en lugar de un backend real. La aplicación quedó dividida en **dos áreas separadas por rol**, cada una con su propio acceso por código y su propia navegación: el área del **conductor** y el área del **administrador**. Un conductor no puede abrir pantallas de administración, ni un administrador las del conductor, aunque escriba la dirección directamente: el sistema lo redirige a su inicio de sesión (US73).

| Área | Pantalla | Ruta | User Stories relacionadas |
|---|---|---|---|
| Conductor | Verificación de identidad (código) | `/conductor/login` | US01, US14, US22 |
| Conductor | Verificación por QR | `/conductor/qr-scanner` | US51 |
| Conductor | Acceso autorizado | `/conductor/access-authorized` | US02 |
| Conductor | Dashboard del servicio | `/conductor/dashboard` | US26, US25 |
| Conductor | Mapa de la unidad | `/conductor/view-map` | US60 |
| Conductor | Conteo de pasajeros | `/conductor/passengers` | US61 |
| Conductor | Registro de alertas | `/conductor/alert-logs` | US55 |
| Conductor | Alerta de pánico | `/conductor/panic-alert` | US03, US05, US40, US42 |
| Conductor | Reporte de turno finalizado | `/conductor/service-summary` | US25, US52 |
| Conductor | Perfil del conductor | `/conductor/profile` | US53 |
| Administrador | Acceso de administrador | `/admin/login` | US72, US73 |
| Administrador | Centro de control | `/admin/control-center` | US04, US06, US07, US16, US27, US28, US43, US54 |
| Administrador | Gestión de conductores | `/admin/drivers` | US14, US47, US48, US64, US65, US66, US67, US68 |
| Administrador | Asignación de unidades | `/admin/units` | US15, US69, US70, US71 |
| Administrador | Notificaciones | `/admin/notifications` | US23, US33, US56, US57 |
| Administrador | Historial de turnos | `/admin/shifts` | US58, US59 |
| Administrador | Métricas | `/admin/impact` | US34, US35, US44, US62, US63 |
| Ambas | Cerrar sesión (menú lateral) | — | US74 |

----

**Acceso del conductor: verificación de identidad**
<!-- IMAGEN CONDUCTOR LOGIN -->
<img src="imgs/s2-conductor-login.png">

El conductor inicia su jornada ingresando su código de empleado (por ejemplo `EMP-001`). El sistema acepta el código en mayúsculas o minúsculas y con el prefijo `QR-`, lo consulta en la API y, si existe y está activo, lo lleva a la pantalla de acceso autorizado (US01). Los tres mensajes de error se muestran de forma independiente: *Código inválido* cuando el código no existe, y *Conductor no autorizado* cuando el conductor fue desactivado por el administrador (US14). El mensaje *Conflicto de vehículo* está maquetado, pero no tiene una regla de negocio asociada todavía.

---

**Verificación por QR**
<!-- IMAGEN CONDUCTOR QR -->
<img src="imgs/s2-conductor-qr.png">

Pantalla alternativa de verificación con un recuadro de escaneo y un campo para ingresar el código manualmente. El escaneo es una **simulación**: a los pocos segundos se selecciona un conductor registrado, y la lectura real con la cámara no está implementada.

---

**Acceso autorizado e inicio de turno**
<!-- IMAGEN ACCESO AUTORIZADO -->
<img src="imgs/s2-acceso-autorizado.png">

Al validar la identidad, el sistema registra el inicio del turno en la API (`POST /shifts`) asociando al conductor con su unidad (US02), y el conductor continúa al dashboard. Si alguien entra al dashboard sin un turno activo, el sistema lo devuelve al inicio de sesión.

----

**Dashboard del servicio**
<!-- IMAGEN CONDUCTOR DASHBOARD -->
<img src="imgs/s2-conductor-dashboard.png">

-----

**Perfil del conductor**
<!-- IMAGEN CONDUCTOR PERFIL -->
<img src="imgs/s2-conductor-perfil.png">

Pantalla adicional, no incluida en el Product Backlog, que presenta un carnet digital con los datos del conductor (nombre, código, DNI y unidad asignada) junto al estado de su turno actual en vivo. Se documenta como mejora de experiencia de usuario.

----

**Mapa del Conductor**
<!-- IMAGEN CONDUCTOR MAPA -->
<img src="imgs/mapa-conductor.png">

Muestra en tiempo real el avance del turno: tiempo transcurrido, distancia recorrida, pasajeros y recaudación, junto con la ruta operada, el estado del sistema y un mapa (US26). La barra superior indica la placa real de la unidad del conductor. Desde aquí el conductor puede activar el botón de pánico o finalizar el servicio, como tambien se puede observar el mapa en tiempo real del conductor. Las cifras de distancia, pasajeros y recaudación son **simuladas** por el frontend.

---

**Conteo de Pasajeros**

<img src="imgs/conteo-pasajeros.png">

Muestra el conteo de pasajeros tanto a los que estan subiendo y bajando como los que estan actualmente en el bus.

----

**Alerta de pánico**

<img src="imgs/s2-alerta-panico.png">

El botón de pánico genera una alerta crítica asociada a la unidad y a las coordenadas del momento (US03, US42), la guarda en la API (`POST /alerts`) y muestra al conductor la confirmación con el estado de la central. La alerta aparece de inmediato en el Centro de control del administrador, sin recargar, incluso si está abierta en otra pestaña del mismo navegador.

----
**Alert Logs**

<img src="imgs/alert-logs.png">

Muestra el resumen del viaje del conductor y cuantas alertas de panico envio al centro de operaciones

---

**Reporte de turno finalizado**

<img src="imgs/s2-reporte-turno.png">

Al finalizar el servicio, el sistema cierra el turno en la API (`PATCH /shifts/:id/end`) y ofrece *Ver reporte* o *Salir* (US25). El reporte resume el conductor, la unidad, la ruta, la distancia con su velocidad promedio, el tiempo total, los pasajeros, la recaudación con el monto por pasajero, la línea de tiempo del turno y el protocolo de cierre.

----

**Acceso del administrador**

<img src="imgs/s2-admin-login.png">

El administrador ingresa con su propio código (`ADMIN-001`) desde una dirección distinta a la del conductor. Existe una sola cuenta de administrador fija; no hay gestión de administradores. La validación es del lado del frontend y sirve para separar los roles en esta etapa, pero no constituye seguridad real: con un backend definitivo, el servidor debe validar el rol en cada petición.


---

**Centro de control**

<img src="imgs/s2-admin-centro-control.png">

Panel principal del administrador. Muestra los indicadores de unidades activas, alertas activas y pasajeros a bordo, un mapa operacional con la posición de cada unidad (US07, US43, US28), el estado de cada una (activa, en alerta, inactiva) (US06, US27) y la lista de alertas recientes con su nivel de gravedad (US40, US04, US16). Desde la lista, el administrador resuelve las alertas, y la unidad vuelve a su estado normal.

----

**Gestión de conductores**

<img src="imgs/s2-admin-conductores.png">

<img src="imgs/nuevo-conductor.png">

CRUD completo de conductores sobre la API: crear, editar, desactivar, reactivar y eliminar, con ventanas de confirmación y validación en línea (DNI de 8 dígitos único, placa con formato `ABC-1234` única, ruta obligatoria). Al crear un conductor, el servidor le asigna su código de acceso automáticamente (`EMP-006`, `EMP-007`, ...), que no se reutiliza si luego se elimina. Un conductor desactivado deja de poder iniciar sesión (US14, US47, US48 a nivel de API).

----
**Asignación de unidades**

<img src="imgs/s2-admin-unidades.png">

Muestra cada unidad con su estado en vivo, su conductor, su ruta, los pasajeros y la velocidad. El botón *Reasignar* permite cambiar el conductor de la unidad (los dos conductores intercambian de unidad) y su ruta (US15). Los cambios se guardan en la API.

---
**Notificaciones**

<img src="imgs/s2-admin-notificaciones.png">

El administrador gestiona los destinatarios de las alertas (policía, operaciones, empresa, gestión): puede activarlos o desactivarlos, agregar nuevos y eliminarlos. Cada alerta guarda a qué destinatarios activos se notificó (US33), y el registro de entregas muestra, por alerta, el estado de la entrega a cada destinatario (US23). El paso de *pendiente* a *entregada* es **simulado** por tiempo; no hay envío real de mensajes.

----
**Historial de turnos**

<img src="imgs/s2-admin-historial-turnos.png">

Tablero con una fila por conductor que se actualiza cada segundo. Cuando un conductor inicia sesión desde otra pestaña, su fila pasa a *En ruta* con sus cifras reales, y a *Finalizado* cuando termina su turno. Los conductores sin sesión abierta muestran un estado simulado (en ruta, finalizado o no laborable) para efectos de la demostración. Debajo se listan los *turnos anteriores* guardados en la API, con filtros por conductor y por estado y una franja de totales (US26).

-----
**Métricas**

<img src="imgs/s2-admin-metricas.png">

Indicadores calculados con los datos del sistema: conductores activos, unidades en ruta, alertas activas, alertas resueltas, turnos finalizados y **tiempo de respuesta promedio**, medido desde que se genera una alerta hasta que el administrador la resuelve (US34, US35). Incluye una comparación entre unidades por kilómetros, pasajeros o recaudación (US44) y un gráfico de alertas por tipo. El tiempo de respuesta permite contrastar la *Hypothesis Statement 2* (primera atención en menos de 2 minutos).

----
**Reproducción de la demostración**

Para ejecutar la aplicación con la API falsa:

```bash
npm install
npm run server    # API falsa en http://localhost:3000/api/v1 (base de datos: server/db.json)
npm start         # aplicación en http://localhost:4200
```

| Rol | Dirección | Código de acceso |
|---|---|---|
| Conductor | `/conductor/login` | `EMP-001` a `EMP-005` |
| Administrador | `/admin/login` | `ADMIN-001` |

Para ver la sincronización en vivo, se abren dos pestañas del mismo navegador: el conductor en una y el administrador en la otra. Al activar el pánico en la primera, la alerta aparece en la segunda.

**Alcance y limitaciones del Sprint 2**

- Los datos persisten en `server/db.json` mediante json-server (servicios REST simulados). La documentación detallada de los endpoints se presenta en la sección 5.2.2.6.
- La sincronización en vivo entre conductor y administrador usa `BroadcastChannel`, por lo que funciona entre pestañas del **mismo navegador**; entre dos computadoras requeriría consulta periódica a la API o WebSockets con un backend real.
- *Pendiente:* la lectura real del código QR con la cámara (hoy es una simulación).
- *Pendiente:* las User Stories US17 (detección de unidad sin señal), US24 (reintento de envío de alertas), US36 (desvío de ruta), US39 (una sola unidad por conductor activo) y US41 (escalamiento de alertas no atendidas) no están implementadas en esta iteración.
- Los destinatarios de notificaciones se guardan en el navegador y no en la API.
- La distancia, los pasajeros y la recaudación del turno son simulados por el frontend.

---

##### 5.2.2.6. Services Documentation Evidence for Sprint Review

Durante el Sprint 2 no se desarrolló el RESTful API definitivo con Spring Boot, dado que el alcance del sprint estuvo centrado en el frontend de Avisum. En su lugar, el equipo construyó una **API REST simulada con json-server**, que se encuentra en la carpeta `server` del repositorio y que representa el comportamiento esperado del futuro backend:

| Archivo | Función |
|---|---|
| `server/db.json` | Base de datos de la API: conductores (`employees`), unidades (`bus-units`), alertas (`alerts`) y turnos (`shifts`). |
| `server/server.js` | Servidor json-server. Resuelve las operaciones estándar de cada recurso (listar, consultar, crear, modificar y eliminar) y define los endpoints propios del negocio (validación por código, fin de turno, resolución de alertas, ubicación de unidades). |

Para ejecutarla, desde la raíz del proyecto:

```bash
npm run server   # API disponible en http://localhost:3000/api/v1
```

**URL base:** `http://localhost:3000/api/v1`

En la versión desplegada en Vercel no se ejecuta json-server (la plataforma solo sirve archivos estáticos). En su lugar, una copia de la API dentro del navegador (`src/app/shared/infrastructure/fake-api`) responde con las mismas rutas y los mismos formatos descritos a continuación.

###### Recursos y endpoints

**Conductores (`/employees`)**

| Endpoint | Verb HTTP | Descripción | User Stories | Códigos de respuesta |
|---|---|---|---|---|
| `/employees` | GET | Retorna la lista de conductores registrados para la gestión administrativa. | US64 | 200 |
| `/employees/code/{código}` | GET | Valida la identidad del conductor por su código de empleado (acepta minúsculas y el prefijo `QR-`). | US01, US10, US14, US22 | 200, 404 (código inexistente), 403 (conductor desactivado) |
| `/employees` | POST | Registra un conductor. El servidor asigna el `id` y el código `EMP-###`, sin reutilizar los de conductores eliminados. | US65, US75 | 201 |
| `/employees/{id}` | PATCH | Actualiza datos del conductor (nombres, DNI, placa) o su estado (`ACTIVE` / `INACTIVE`). | US47, US48, US66, US67, US70 | 200, 404 |
| `/employees/{id}` | DELETE | Elimina un conductor. | US68, US77 | 200, 404 |

**Unidades (`/bus-units`)**

| Endpoint | Verb HTTP | Descripción | User Stories | Códigos de respuesta |
|---|---|---|---|---|
| `/bus-units` | GET | Retorna las unidades con su placa, ruta, ubicación y estado. | US27, US32 | 200 |
| `/bus-units/{id}` | GET | Retorna el detalle de una unidad. | US20 | 200, 404 |
| `/bus-units` | POST | Registra una unidad. El servidor asigna el `id`, sin reutilizar los eliminados. | US76 | 201 |
| `/bus-units/{id}` | PATCH | Actualiza la ruta, la placa o el estado de una unidad. | US13, US71 | 200, 404 |
| `/bus-units/{id}/location` | PATCH | Actualiza la ubicación en vivo de la unidad. | US07, US43 | 200, 404 |
| `/bus-units/{id}` | DELETE | Elimina una unidad. | US68, US77 | 200, 404 |

**Alertas (`/alerts`)**

| Endpoint | Verb HTTP | Descripción | User Stories | Códigos de respuesta |
|---|---|---|---|---|
| `/alerts` | GET | Retorna las alertas registradas. | US05, US16 | 200 |
| `/alerts` | POST | Registra una alerta enviada por el conductor, con su tipo y coordenadas. Se crea como no resuelta y con la fecha del servidor. | US03, US12, US42 | 201 |
| `/alerts/{id}/resolve` | PATCH | Marca la alerta como resuelta desde el panel del administrador. | US54, US78 | 200, 404 |

**Turnos (`/shifts`)**

| Endpoint | Verb HTTP | Descripción | User Stories | Códigos de respuesta |
|---|---|---|---|---|
| `/shifts` | GET | Retorna el historial de turnos. | US19, US58 | 200 |
| `/shifts/employee/{id}` | GET | Retorna los turnos de un conductor. | US19 | 200 |
| `/shifts/bus-unit/{id}/active` | GET | Retorna el turno activo de una unidad. | US39 | 200, 404 |
| `/shifts` | POST | Registra el inicio de servicio del conductor validado y lo asocia a una unidad y a su ruta. | US02, US11 | 201 |
| `/shifts/{id}/end` | PATCH | Cierra el turno con sus cifras finales y registra la hora de fin. | US25, US31 | 200, 404 |

**Recursos reservados:** `/drivers`, `/sensors` y `/passenger-counts` existen en la base de datos como colecciones vacías, previstas para los siguientes sprints. El conteo de pasajeros de esta versión es simulado por el frontend.

###### Ejemplos de uso

**Validar un conductor** · `GET /employees/code/EMP-001` → `200 OK`

```json
{
  "id": 1,
  "employeeCode": "EMP-001",
  "firstName": "Carlos Franco",
  "lastName": "Blancas Chavez",
  "fullName": "Carlos Franco Blancas Chavez",
  "dni": "00000001",
  "plateNumber": "ABC-1234",
  "status": "ACTIVE"
}
```

Con un código inexistente responde `404`; con un conductor desactivado, `403`:

```json
{ "message": "Empleado desactivado" }
```

**Registrar un conductor** · `POST /employees` → `201 Created`

```json
{
  "firstName": "Hugo",
  "lastName": "Mori",
  "fullName": "Hugo Mori",
  "dni": "10000009",
  "plateNumber": "HUG-123",
  "status": "ACTIVE"
}
```

Respuesta (el servidor agrega `id` y `employeeCode`):

```json
{
  "firstName": "Hugo",
  "lastName": "Mori",
  "fullName": "Hugo Mori",
  "dni": "10000009",
  "plateNumber": "HUG-123",
  "status": "ACTIVE",
  "id": 6,
  "employeeCode": "EMP-006"
}
```

**Desactivar a un conductor** · `PATCH /employees/6` → `200 OK`

```json
{ "status": "INACTIVE" }
```

**Registrar una unidad** · `POST /bus-units` → `201 Created`

```json
{
  "plateNumber": "HUG-123",
  "route": "R-07",
  "currentLatitude": -12.0464,
  "currentLongitude": -77.0428,
  "status": "ACTIVE"
}
```

**Actualizar la ubicación de una unidad** · `PATCH /bus-units/1/location` → `200 OK`

```json
{ "latitude": -12.0431, "longitude": -77.0282 }
```

**Registrar una alerta de pánico** · `POST /alerts` → `201 Created`

```json
{
  "employeeId": 1,
  "busUnitId": 1,
  "alertType": "PÁNICO",
  "description": "Alerta PÁNICO generada en unidad ABC-1234",
  "latitude": -12.0414,
  "longitude": -77.0253
}
```

Respuesta:

```json
{
  "id": 1,
  "employeeId": 1,
  "busUnitId": 1,
  "alertType": "PÁNICO",
  "description": "Alerta PÁNICO generada en unidad ABC-1234",
  "latitude": -12.0414,
  "longitude": -77.0253,
  "resolved": false,
  "createdAt": "2026-10-06T21:09:59.533Z"
}
```

**Resolver una alerta** · `PATCH /alerts/1/resolve` → `200 OK`, con la alerta devuelta con `"resolved": true`.

**Iniciar un turno** · `POST /shifts` → `201 Created`

```json
{
  "employeeId": 1,
  "busUnitId": 1,
  "routeOrigin": "Terminal Norte",
  "routeDestination": "Estación Central"
}
```

Respuesta (el servidor completa la ruta de la unidad, las cifras en cero y la hora de inicio):

```json
{
  "id": 5,
  "employeeId": 1,
  "busUnitId": 1,
  "routeName": "R-42",
  "routeOrigin": "Terminal Norte",
  "routeDestination": "Estación Central",
  "distanceKm": 0,
  "durationSeconds": 0,
  "passengerCount": 0,
  "fareCollected": 0,
  "status": "ACTIVE",
  "startedAt": "2026-10-06T21:57:18.230Z",
  "endedAt": null
}
```

**Finalizar un turno** · `PATCH /shifts/5/end` → `200 OK`

```json
{
  "distanceKm": 1.194,
  "durationSeconds": 398,
  "passengerCount": 28,
  "fareCollected": 30.54
}
```

El turno regresa con `"status": "FINISHED"` y la hora de fin en `endedAt`.

###### Funcionalidades que no usan la API

| Funcionalidad | Dónde se resuelve | Razón |
|---|---|---|
| Acceso del administrador (`ADMIN-001`) | Frontend | Es una única cuenta fija. Con un backend definitivo, la validación del rol debe hacerla el servidor (US50, US73). |
| Destinatarios de notificaciones | Navegador | Se guardan localmente; aún no existe el recurso en la API. |
| Métricas y tiempo de respuesta | Frontend | Se calculan a partir de las alertas y los turnos; el endpoint de métricas (US49) queda pendiente. |
| Sincronización en vivo entre pestañas | Navegador (`BroadcastChannel`) | Sustituye lo que en un backend real harían WebSockets o consultas periódicas. |

Estos endpoints sirvieron como contrato entre el frontend y el futuro backend. La implementación formal del RESTful API con Spring Boot se abordará en el Sprint 3, manteniendo como base los recursos y los formatos definidos aquí para conductores, unidades, alertas y turnos.

----

##### 5.2.2.7. Software Deployment Evidence for Sprint Review

Durante el Sprint 2 se desplegó la **Web Application de Avisum** (Angular 22) en la plataforma **Vercel**, con despliegue automático desde un repositorio de GitHub. El código se subió al repositorio con **GitHub Desktop**.

| Producto | Plataforma de despliegue | URL pública | Repositorio |
|---|---|---|---|
| Web Application (Angular) | Vercel | >Conductor: https://avisum-front.vercel.app/conductor/login , >Administrador: https://avisum-front.vercel.app/admin/login | >  URL del repositorio en GitHub : https://github.com/orgs/G3-Avisum-OpenSource/repositories |

###### Entornos de ejecución

La aplicación se comporta igual en los dos entornos; lo único que cambia es quién responde a la API.

| Entorno | Cómo se ejecuta | Quién responde a la API | Dónde viven los datos |
|---|---|---|---|
| Desarrollo (local) | `npm run server` y `npm start` | **json-server** (`server/server.js`) en `http://localhost:3000/api/v1` | `server/db.json` |
| Producción (Vercel) | Build estático de Angular | Una copia de la API dentro del navegador (`src/app/shared/infrastructure/fake-api`), con las mismas rutas y respuestas que json-server | Almacenamiento local del navegador de cada visitante |

Vercel solo sirve archivos estáticos, por lo que **json-server no se despliega**. El build de producción usa `src/environments/environment.ts` (con `useFakeApi: true`), y el de desarrollo reemplaza ese archivo por `environment.development.ts`, que apunta a json-server (configurado con `fileReplacements` en `angular.json`).

###### Paso 1. Preparación del proyecto


1. Se comprobó que el build de producción compila sin errores:

```bash
npm run build
```

2. Se creó el archivo `vercel.json` en la raíz del proyecto. Sin él, recargar la página en una ruta distinta a la principal (por ejemplo, `/admin/drivers`) produce un error 404, porque Angular resuelve las rutas en el navegador:

```json
{
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

3. Se ajustó en `angular.json` el presupuesto de estilos por componente (`anyComponentStyle`) de 8 kB a 16 kB, porque varias pantallas tienen estilos más extensos que el límite por defecto.
4. Se dejó `server/db.json` con los datos iniciales (5 conductores con sus unidades, 4 turnos de ejemplo y sin alertas), para que quien ejecute `npm run server` parta de un estado limpio.
5. Se verificó que el archivo `.gitignore` excluya `node_modules`, `dist` y `.angular/cache`, de modo que no se suban al repositorio.

###### Paso 2. Subida del código a GitHub con GitHub Desktop

1. En GitHub Desktop se agregó la carpeta del proyecto con **File → Add local repository…** y se creó el repositorio local (*create a repository*).
2. Se revisó la lista de cambios para confirmar que no aparecieran `node_modules` ni `.angular`, y que sí estuvieran `package-lock.json`, `server/server.js`, `server/db.json` y `vercel.json`.
3. Se registró el commit en la rama principal (`main`), siguiendo la convención de *Conventional Commits* del equipo (sección 5.1.2):

```
feat: add admin and driver areas with json-server fake API
```

4. Con **Publish repository** se publicó el repositorio en GitHub.
<!-- IMAGEN GITHUB -->
<img src="imgs/s2-deploy-github-desktop.png">

###### Paso 3. Despliegue en Vercel

1. Se inició sesión en Vercel con la cuenta de GitHub (**Continue with GitHub**).
2. Con **Add New → Project** se importó el repositorio de Avisum.
3. Vercel detectó automáticamente el framework **Angular**, y se dejaron los comandos de instalación y de build por defecto.
4. Se configuró la versión de **Node.js en 24.x**, porque Angular 22 requiere Node 22.22.3 o superior, o 24.15 o superior.
5. Se ejecutó **Deploy**. Vercel construyó el proyecto y generó la URL pública de la aplicación.

<img src="imgs/s2-deploy-vercel-import.png">

<img src="imgs/s2-deploy-vercel-exito.png">

----

###### Paso 4. Despliegue continuo

Cada vez que se hace un commit y un *push* a la rama principal desde GitHub Desktop, Vercel detecta el cambio, vuelve a construir el proyecto y publica la nueva versión sin pasos manuales. Así, la versión publicada siempre refleja el estado más reciente del repositorio.

###### Paso 5. Verificación posterior al despliegue

Con la aplicación publicada se realizó la siguiente prueba de humo:

- [ ] `/conductor/login` carga y permite ingresar con `EMP-001`.
- [ ] El conductor llega al dashboard y su cronómetro de turno avanza.
- [ ] `/admin/login` carga y permite ingresar con `ADMIN-001`.
- [ ] Al recargar la página (F5) estando en `/admin/drivers`, no aparece un error 404.
- [ ] Un conductor que intenta abrir `/admin/drivers` es redirigido a su inicio de sesión (y viceversa).
- [ ] En dos pestañas del mismo navegador, la alerta de pánico del conductor aparece en el Centro de control del administrador.
- [ ] El administrador puede crear un conductor nuevo y este puede iniciar sesión con el código asignado.
- [ ] El mapa y los íconos cargan correctamente.


<img src="imgs/s2-deploy-app-online.png">
<img src="imgs/s2-deploy-app-online1.png">

###### Limitaciones del despliegue

- En Vercel los datos se guardan en el navegador de cada visitante: lo que un usuario crea no lo ve otro, y cada visitante parte de los datos iniciales.
- La sincronización en vivo entre las pestañas del conductor y del administrador funciona dentro del **mismo navegador**.
- Para demostrar la API falsa con json-server hay que ejecutar el proyecto en local (`npm run server` y `npm start`), como se indica en la sección 5.2.2.5.
- La separación entre administrador y conductor se controla desde el frontend; con un backend definitivo, la validación del rol debe hacerla el servidor.



##### 5.2.2.8.Team Collaboration Insights during Sprint.    

Durante la elaboración de la tb1, el equipo estructuró la elaboración del informe mediante una distribución de tareas por secciones. Esta organización permitió trabajar simultáneamente en actividades de la spint 2, todos los integrantes contribuyeron activamente al proceso, realizando aportes constantes que favorecieron la coherencia y alineación entre las diferentes secciones del documento

<img src="imgs/tb1-evidence-commit.png">

---

#### 5.2.3. Sprint 3

El Sprint 3 se centró en el **backend de Avisum**: un RESTful API con **Spring Boot** y **Java 21**, organizado por *bounded contexts* y con persistencia en **MySQL**. El API reemplaza a la API simulada con json-server del Sprint 2 y conserva los mismos recursos y formatos de respuesta (conductores, unidades, turnos y alertas). La conexión del frontend con este backend se realiza en el Sprint 4.

##### 5.2.3.1. Sprint Planning 3

| Campo | Detalle |
|---|---|
| Sprint # | Sprint 3 |
| Date | > 2026-11-01 |
| Time | > 09:00 PM |
| Location | > Reunión virtual vía Meet |
| Prepared By | > 	Reyes Muñoz, Joaquin Leonardo|
| Attendees | Blancas Chavez, Carlos / Llamozas Diaz, Edson Diego / Miraval Pomalaya, Rodrigo Jesus / Portal Inga, Waldo Alonso / Reyes Muñoz, Joaquin Leonardo |
| Sprint N-1 Review Summary | En el Sprint 2 se implementó el frontend de la Web Application en Angular, con áreas separadas para conductor y administrador, consumiendo una API simulada con json-server. De las 78 User Stories del backlog se trabajaron 62 (52 implementadas y 10 parciales). Quedaron pendientes US17, US24, US36, US39, US41 y US49, y varias reglas que en el frontend eran simuladas (validación de roles, notificaciones y métricas) para resolverlas en el backend real. |
| Sprint N-1 Retrospective Summary | > Durante el Sprint 2 se logró construir la interfaz web completa en Angular con separación funcional para conductores y administradores. Sin embargo, el equipo identificó limitaciones críticas al depender de datos simulados con `json-server`, lo que impidió validar reglas de negocio reales, persistencia segura, control estricto de roles y unicidad de registros en el servidor. Como mejora principal para el Sprint 3, el equipo acordó migrar hacia un backend real en Spring Boot con base de datos MySQL estructurado por *bounded contexts*, estandarizar los contratos REST y definir validaciones centralizadas desde el inicio del sprint. |
| Sprint 3 Goal | Our focus is on developing the Avisum RESTful backend with Spring Boot and MySQL, organized by bounded contexts (identity and shifts, emergency management, and fleet monitoring). We believe it delivers persistent storage and enforced business rules for drivers, units, shifts and alerts, replacing the simulated API used in Sprint 2. This will be confirmed when every endpoint can be exercised through Swagger UI, returns the expected status codes, and the resulting data is stored and visible in MySQL. |
| Sprint N Velocity | 95 |
| Sum of Story Points | 95 |

**User Stories comprometidas en el Sprint 3 (25 historias, 95 puntos):**

| Epic | User Stories |
|---|---|
| EPAV01 Verificación de identidad y gestión de turnos | US01, US02, US14, US25, US39 |
| EPAV02 Gestión de emergencias | US03, US05, US16, US34, US42 |
| EPAV03 Monitoreo de flota y métricas | — (se retoman en el Sprint 4) |
| EPAV05 API RESTful del sistema | US10, US11, US12, US13, US19, US20, US31, US32, US47, US48, US75, US76, US77, US78 |
| EPAV06 Administración de conductores y unidades | US15 |


##### 5.2.3.2. Aspect Leaders and Collaborators


| Team Member | GitHub Username | Configuración del proyecto y MySQL (L/C) | BC Fleet (L/C) | BC Identity y turnos (L/C) | BC Emergency (L/C) | Pruebas y documentación (L/C) |
|---|---|---|---|---|---|---|
| Blancas Chavez, Carlos | CarlosBlancas969 | > **L** | > **L** | > **L** | > **L** | > **L** |
| Llamozas Diaz, Edson Diego | DiegoLlamozas | > **C** | > **C** | > **C** | > **C** | > **C** |
| Miraval Pomalaya, Rodrigo Jesus | RodMiraval | > **C** | > **C** | > **C** | > **C** | > **C** |
| Portal Inga, Waldo Alonso | apiw-07 | > **C** | > **C** | > **C** | > **C** | > **C** |
| Reyes Muñoz, Joaquin Leonardo | JoakoRM | > **C** | > **C** | > **C** | > **C** | > **C** |

*(L = Leader, C = Collaborator. Completar según quién lideró y quién colaboró en cada aspecto.)*

##### 5.2.3.3. Sprint Backlog 3

El objetivo del Sprint 3 fue implementar el RESTful API de Avisum con Spring Boot y MySQL, con sus reglas de negocio, validaciones, manejo de errores y documentación OpenAPI, y comprobar su funcionamiento con pruebas sobre Swagger UI y MySQL Workbench.

| User Story ID | Título de la historia | Task ID | Tarea | Descripción | Estimación (horas) | Responsable propuesto | Estado |
|---|---|---|---|---|---|---|---|
| — | Configuración inicial | T-01 | Crear el proyecto Spring Boot | Generar el proyecto con Spring Initializr (Java 21, Maven, Spring Web, Spring Data JPA, Validation y MySQL Driver) y agregar springdoc-openapi para Swagger UI. | 3 | Blancas Chavez, Carlos | Done |
| — | Configuración inicial | T-02 | Configurar MySQL y la conexión | Crear la base de datos `avisum`, el usuario del proyecto y la configuración de `application.properties` (conexión, JPA y variables de entorno para las credenciales). | 3 | Blancas Chavez, Carlos | Done |
| — | Arquitectura | T-03 | Definir la estructura por bounded contexts | Organizar el código en `identity`, `emergency`, `fleet` y `shared`, con las capas `domain`, `application`, `infrastructure` e `interfaces`. | 2 | Blancas Chavez, Carlos | Done |
| US13, US20, US32, US76 | Gestión de unidades | T-04 | Implementar el BC Fleet | Crear la entidad `BusUnit`, su repositorio, servicio y controlador: listar, consultar, registrar, modificar, actualizar ubicación y eliminar unidades, con placa única. | 8 | Blancas Chavez, Carlos | Done |
| US01, US10, US14, US15, US47, US48, US75, US77 | Gestión de conductores | T-05 | Implementar el BC Identity: conductores | Crear la entidad `Employee` con código `EMP-###` asignado por el servidor, validación por código (404 y 403), alta, edición, desactivación lógica y eliminación, con DNI único. | 10 | Blancas Chavez, Carlos | Done |
| US02, US11, US19, US25, US31, US39 | Gestión de turnos | T-06 | Implementar el BC Identity: turnos | Crear la entidad `Shift` con inicio y cierre de turno, consulta de turnos por conductor y por unidad activa, y la regla de un solo turno activo por conductor. | 10 | Blancas Chavez, Carlos | Done |
| US03, US05, US12, US16, US34, US42, US78 | Gestión de emergencias | T-07 | Implementar el BC Emergency | Crear la entidad `Alert` con tipo, ubicación, hora de creación y de resolución; registrar alertas (exigiendo turno activo), listarlas y resolverlas. | 8 | Blancas Chavez, Carlos | Done |
| US01 a US78 (transversal) | Calidad de la API | T-08 | Implementar validaciones y manejo de errores | Validar los datos de entrada con Bean Validation y convertir las excepciones del negocio en respuestas HTTP 400, 403, 404 y 409 con el formato `{ "message": "..." }`. | 4 | Blancas Chavez, Carlos | Done |
| — | Datos iniciales | T-09 | Cargar datos de ejemplo | Crear `DataSeeder`, que inserta 5 conductores, 5 unidades y 4 turnos de ejemplo cuando las tablas están vacías. | 2 | Blancas Chavez, Carlos | Done |
| — | Preparación del Sprint 4 | T-10 | Configurar CORS | Permitir las llamadas desde el frontend (local y Vercel) mediante una propiedad de configuración. | 1 | Blancas Chavez, Carlos | Done |
| US10 a US13, US19, US20, US31, US32, US47, US48, US75 a US78 | Documentación del API | T-11 | Documentar el API con OpenAPI | Exponer la documentación interactiva con Swagger UI y el contrato en `/v3/api-docs`. | 2 | Blancas Chavez, Carlos | Done |
| US01 a US78 (transversal) | Verificación | T-12 | Probar los endpoints y la base de datos | Ejecutar las pruebas sobre Swagger UI (casos de éxito y de error) y comprobar los registros en MySQL Workbench. | 6 | Blancas Chavez, Carlos | Por verificar |
| — | Documentación del sprint | T-13 | Documentar el Sprint 3 | Redactar las secciones del informe con las evidencias de desarrollo, ejecución, servicios y despliegue. | 4 | Blancas Chavez, Carlos | Por verificar |


**Historias que no entraron en el Sprint 3** y pasan al Sprint 4 o posteriores:

| Pendiente | User Stories | Detalle |
|---|---|---|
| Autenticación y roles en el servidor | US22, US50, US72, US73 | Hoy el acceso del administrador y la separación de roles se controlan en el frontend. |
| Notificaciones | US23, US33, US56, US57 | Los destinatarios de alertas todavía no se guardan en el backend. |
| Métricas | US35, US44, US49, US62, US63 | El endpoint de métricas no existe aún; se calculan en el frontend. |
| Reglas de alertas | US17, US24, US36, US41 | Detección de unidad sin señal, reintento, desvío de ruta y escalamiento. |
| Integración con el frontend | Todas las del frontend | Se conecta en el Sprint 4. |

##### 5.2.3.4. Development Evidence for Sprint Review

###### Tecnologías utilizadas

| Componente | Tecnología / versión |
|---|---|
| Lenguaje | Java 21 |
| Framework | Spring Boot 4.1.2 (Spring Web, Spring Data JPA, Bean Validation) |
| ORM | Hibernate ORM 7.4 |
| Servidor web | Apache Tomcat 11 (embebido) |
| Base de datos | MySQL 8.0 |
| Documentación del API | springdoc-openapi (Swagger UI, OpenAPI 3.1) |
| Gestor de dependencias | Maven (Maven Wrapper del proyecto) |
| IDE | IntelliJ IDEA |
| Herramientas de verificación | Swagger UI y MySQL Workbench |
| Control de versiones | Git y GitHub (GitHub Desktop) |

###### Arquitectura

El código sigue la organización por *bounded contexts* definida en el diseño del informe (sección 4.7). Cada contexto tiene sus propias capas y los contextos se comunican entre sí **a través de servicios de la capa de aplicación**, nunca con relaciones directas entre entidades: los turnos y las alertas guardan el identificador del conductor y de la unidad.

```
pe.edu.upc.avisum
├── AvisumApplication.java
├── shared/                         transversal
│   ├── config/                     CorsConfig, DataSeeder
│   ├── exception/                  NotFound/Forbidden/Conflict + ApiExceptionHandler
│   └── interfaces/rest/            PlaceholderController
├── fleet/                          BC Monitoreo de flota
│   ├── domain/model/               BusUnit, BusUnitStatus
│   ├── application/                BusUnitService
│   ├── infrastructure/persistence/ BusUnitRepository
│   └── interfaces/rest/            BusUnitController + Request/Resource
├── identity/                       BC Identidad y turnos
│   ├── domain/model/               Employee, EmployeeStatus, Shift, ShiftStatus
│   ├── application/                EmployeeService, ShiftService
│   ├── infrastructure/persistence/ EmployeeRepository, ShiftRepository
│   └── interfaces/rest/            EmployeeController, ShiftController + Request/Resource
└── emergency/                      BC Gestión de emergencias
    ├── domain/model/               Alert
    ├── application/                AlertService
    ├── infrastructure/persistence/ AlertRepository
    └── interfaces/rest/            AlertController + Request/Resource
```

<img src="imgs/s3-estructura-proyecto.png">

Dependencias entre contextos (en una sola dirección, sin ciclos):

```
emergency  ──▶  identity  ──▶  fleet
```
###### Dependencias y configuración

<img src="imgs/s3-pom-dependencias.png">

<img src="imgs/s3-application-properties.png">

La conexión a MySQL se configura en `application.properties`. El usuario y la contraseña se pueden sustituir con las variables de entorno `DB_USER` y `DB_PASSWORD`, para no dejar credenciales fijas en el repositorio. Hibernate crea y actualiza las tablas automáticamente (`ddl-auto=update`).

###### Modelo de datos

El modelo implementado es una versión inicial del diseño de la sección 4.8: usa identificadores numéricos autogenerados y cuatro tablas, una por agregado principal.

| Tabla | Columnas principales | Contexto |
|---|---|---|
| `employees` | `id`, `employee_code` (único), `first_name`, `last_name`, `full_name`, `dni` (único), `plate_number`, `status` (`ACTIVE` / `INACTIVE`) | Identidad |
| `bus_units` | `id`, `plate_number` (único), `route`, `current_latitude`, `current_longitude`, `status` (`ACTIVE` / `INACTIVE`) | Flota |
| `shifts` | `id`, `employee_id`, `bus_unit_id`, `route_name`, `route_origin`, `route_destination`, `distance_km`, `duration_seconds`, `passenger_count`, `fare_collected`, `status` (`ACTIVE` / `FINISHED`), `started_at`, `ended_at` | Identidad y turnos |
| `alerts` | `id`, `employee_id`, `bus_unit_id`, `alert_type`, `description`, `latitude`, `longitude`, `resolved`, `created_at`, `resolved_at` | Emergencias |

`shifts` y `alerts` se relacionan con `employees` y `bus_units` por `employee_id` y `bus_unit_id`, como referencias entre agregados de distintos contextos. La placa de un conductor no es única en `employees`, porque al reasignar unidades dos conductores intercambian de placa.

###### Reglas de negocio implementadas

| Regla | Clase | User Story |
|---|---|---|
| El código de empleado se normaliza (mayúsculas, sin espacios, sin el prefijo `QR-`). Si no existe responde 404, y si el conductor está desactivado, 403. | `EmployeeService.validateByCode` | US01, US10, US14 |
| El código `EMP-###` lo asigna el servidor a partir del id, y no se reutiliza al eliminar conductores. | `EmployeeService.create` | US75 |
| El DNI de los conductores y la placa de las unidades son únicos (409 si se repiten). | `EmployeeService`, `BusUnitService` | US47, US76 |
| Iniciar un turno exige un conductor activo y una unidad existente. | `ShiftService.start` | US02, US11 |
| Un conductor no puede tener dos turnos activos: al iniciar uno nuevo se cierra el anterior. | `ShiftService.start` | US39 |
| Una alerta exige un conductor, una unidad y un turno activo (409 si no lo hay). | `AlertService.create` | US03, US12 |
| Al resolver una alerta se guarda la hora de resolución, que permite medir el tiempo de respuesta. | `Alert.resolve` | US34, US78 |
| El cierre de un turno guarda sus cifras finales y es idempotente. | `ShiftService.end` | US25, US31 |

Fragmento de la regla US39 (un solo turno activo por conductor):

```java
@Transactional
public Shift start(Long employeeId, Long busUnitId, String origin, String destination) {
    Employee employee = employees.get(employeeId);
    if (employee.getStatus() != EmployeeStatus.ACTIVE) {
        throw new ForbiddenException("Empleado desactivado");
    }
    BusUnit unit = units.get(busUnitId);

    repository.findByEmployeeIdAndStatus(employeeId, ShiftStatus.ACTIVE)
            .forEach(Shift::closeAutomatically);

    return repository.save(Shift.start(employeeId, busUnitId, unit.getRoute(), origin, destination));
}
```
###### Manejo de errores

Todas las respuestas de error tienen el formato `{ "message": "..." }`.

| Código | Cuándo ocurre |
|---|---|
| 400 | Datos inválidos (por ejemplo, un DNI que no tiene 8 dígitos) o cuerpo mal formado. |
| 403 | Conductor desactivado. |
| 404 | Recurso inexistente. |
| 409 | Dato único repetido (DNI o placa) o alerta sin turno activo. |


---
##### 5.2.3.5. Execution Evidence for Sprint Review

###### Ejecución del backend

Con MySQL encendido, desde la raíz del proyecto:

```bash
./mvnw spring-boot:run
```

El puerto del servidor se define con `server.port` en `application.properties` (9090 en esta ejecución). Al terminar el arranque, la consola muestra `Started AvisumApplication`.

<img src="imgs/s3-consola-arranque.png">

Al arrancar, Hibernate crea las tablas y `DataSeeder` inserta los datos de ejemplo. Se pueden comprobar en MySQL Workbench:

<img src="imgs/s3-mysql-tablas.png">

<img src="imgs/s3-mysql-datos-iniciales.png">

| Tabla | Filas iniciales |
|---|---|
| `employees` | 5 (`EMP-001` a `EMP-005`) |
| `bus_units` | 5 |
| `shifts` | 4 (todos `FINISHED`) |
| `alerts` | 0 |

###### Documentación interactiva

El API se documenta y se prueba desde Swagger UI, en `http://localhost:9090/swagger-ui/index.html`. El contrato OpenAPI está en `http://localhost:9090/v3/api-docs`.

<img src="imgs/s3-swagger-general.png">

###### Pruebas de los endpoints

Cada prueba se ejecutó con *Try it out → Execute* en Swagger UI, y se verificó el resultado en MySQL Workbench. Los cuerpos de las solicitudes se encuentran en la sección 5.2.3.6.

| # | Prueba | Resultado esperado | User Stories |
|---|---|---|---|
| 1 | `GET /api/v1/employees` | **200 OK**, lista de 5 conductores | US10 |
| 2 | `GET /api/v1/employees/code/emp-001` | **200 OK**, datos del conductor; acepta códigos en minúsculas | US01, US10 |
| 3 | `GET /api/v1/employees/code/EMP-999` | **404 Not Found**, `"Empleado no encontrado"` | US01 |
| 4 | `POST /api/v1/bus-units` (placa `TST-001`) | **201 Created**, unidad creada correctamente | US76 |
| 5 | `POST /api/v1/employees` | **201 Created**, recibe el código `EMP-006` | US75 |
| 6 | `POST /api/v1/employees` con el mismo DNI | **409 Conflict**, no se permite duplicar el DNI | US47 |
| 7 | `PATCH /api/v1/employees/6` con `{"status":"INACTIVE"}` y luego `GET /api/v1/employees/code/emp-006` | **200 OK** al actualizar y luego **403 Forbidden** al consultar el empleado inactivo | US14, US48 |
| 8 | `POST /api/v1/shifts` | **201 Created**, turno creado con estado `ACTIVE` y ruta de la unidad asignada | US02, US11 |
| 9 | `POST /api/v1/alerts` con conductor que tiene un turno activo | **201 Created**, alerta creada con `resolved: false` | US03, US12, US42 |
| 10 | `PATCH /api/v1/alerts/{id}/resolve` | **200 OK**, alerta actualizada con `resolved: true` y `resolvedAt` | US34, US78 |
| 11 | `POST /api/v1/alerts` con conductor sin turno activo | **409 Conflict**, `"El conductor no tiene un turno activo"` | US03 |
| 12 | `PATCH /api/v1/shifts/{id}/end` | **200 OK**, turno actualizado a `FINISHED` con `endedAt` registrado | US25, US31 |
| 13 | `PATCH /api/v1/bus-units/1/location` | **200 OK**, ubicación de la unidad actualizada correctamente | US13 |
| 14 | `GET /api/v1/shifts` | **200 OK**, historial de turnos | US19 |
| 15 | `DELETE /api/v1/employees/6` y `DELETE /api/v1/bus-units/6` | **200 OK**, registros eliminados correctamente | US77 |


## Evidencias:

- 1.  `GET /api/v1/employees`
<img src="imgs/s3-test-01-listar-conductores.png">

- 2.  `GET /api/v1/employees/code/emp-001`
<img src="imgs/s3-test-02-validar-codigo.png">

-3. `GET /api/v1/employees/code/EMP-999`
<img src="imgs/s3-test-03-codigo-inexistente.png">

-4. `POST /api/v1/bus-units`
<img src="imgs/s3-test-04-crear-unidad.png">

-5. `POST /api/v1/employees`
<img src="imgs/s3-test-05-crear-conductor.png">

-6. `POST /api/v1/employees`
<img src="imgs/s3-test-06-dni-duplicado.png">

-7. `PATCH /api/v1/employees/6`
<img src="imgs/s3-test-07-conductor-desactivado.png">

-8. `POST /api/v1/shifts`
<img src="imgs/s3-test-08-iniciar-turno.png">

-9.  `POST /api/v1/alerts`
<img src="imgs/s3-test-09-crear-alerta.png">

-10. `PATCH /api/v1/alerts/{id}/resolve`
<img src="imgs/s3-test-10-resolver-alerta.png">

-11.  `POST /api/v1/alerts`
<img src="imgs/s3-test-11-alerta-sin-turno.png">

-12. `PATCH /api/v1/shifts/{id}/end`
<img src="imgs/s3-test-12-finalizar-turno.png">

-13. `PATCH /api/v1/bus-units/1/location`
<img src="imgs/s3-test-13-ubicacion-unidad.png">

-14. `GET /api/v1/shifts`
<img src="imgs/s3-test-14-historial-turnos.png">

-15. `DELETE /api/v1/employees/6`
<img src="imgs/s3-test-15-eliminar.png">


###### Verificación en la base de datos

Los datos creados desde el API quedan guardados en MySQL. Por ejemplo, el conductor registrado en la prueba 5 aparece en la tabla `employees`:

<img src="imgs/s3-mysql-persistencia.png">

Las tablas se relacionan por sus identificadores. Esta consulta muestra cada turno con su conductor y su unidad:

```sql
SELECT s.id, e.employee_code, e.full_name, b.plate_number, s.status, s.started_at, s.ended_at
FROM shifts s
JOIN employees e ON e.id = s.employee_id
JOIN bus_units b ON b.id = s.bus_unit_id
ORDER BY s.id;
```

<img src="imgs/s3-mysql-join-turnos.png">

El tiempo de respuesta ante una alerta (US34) se calcula con las horas de creación y de resolución:

```sql
SELECT id, alert_type, created_at, resolved_at,
       TIMESTAMPDIFF(SECOND, created_at, resolved_at) AS segundos_de_respuesta
FROM alerts
WHERE resolved = 1;
```

<img src="imgs/s3-mysql-tiempo-respuesta.png">

###### Diagrama de la base de datos

Generado con MySQL Workbench (*Database → Reverse Engineer*) a partir del esquema `avisum`.

<img src="imgs/s3-mysql-diagrama.png">

##### 5.2.3.6. Services Documentation Evidence for Sprint Review

**URL base:** `http://localhost:9090/api/v1`

**Documentación interactiva:** `http://localhost:9090/swagger-ui/index.html`

Formato de errores en todos los endpoints: `{ "message": "descripción del error" }`.

###### Conductores (`/employees`)

<img src="imgs/s3-swagger-employees.png">

| Endpoint | Verb HTTP | Descripción | User Stories | Respuestas |
|---|---|---|---|---|
| `/employees` | GET | Lista los conductores registrados. | US10 | 200 |
| `/employees/{id}` | GET | Consulta un conductor por su id. | US10 | 200, 404 |
| `/employees/code/{code}` | GET | Valida la identidad del conductor por su código. Acepta minúsculas y el prefijo `QR-`. | US01, US10, US14 | 200, 404 (inexistente), 403 (desactivado) |
| `/employees` | POST | Registra un conductor. El servidor asigna el id y el código `EMP-###`. | US75 | 201, 400, 409 (DNI repetido) |
| `/employees/{id}` | PATCH | Actualiza los datos o el estado (`ACTIVE` / `INACTIVE`) del conductor. | US47, US48 | 200, 400, 404, 409 |
| `/employees/{id}` | DELETE | Elimina un conductor. | US77 | 200, 404 |


**Registrar un conductor** · `POST /api/v1/employees`

```json
{
  "firstName": "Hugo",
  "lastName": "Mori",
  "dni": "10000009",
  "plateNumber": "TST-001"
}
```

Respuesta `201 Created`:

```json
{
  "id": 6,
  "employeeCode": "EMP-006",
  "firstName": "Hugo",
  "lastName": "Mori",
  "fullName": "Hugo Mori",
  "dni": "10000009",
  "plateNumber": "TST-001",
  "status": "ACTIVE"
}
```

**Desactivar un conductor** · `PATCH /api/v1/employees/6`

```json
{ "status": "INACTIVE" }
```

Después, `GET /api/v1/employees/code/emp-006` responde `403` con `{ "message": "Empleado desactivado" }`.

###### Unidades (`/bus-units`)

<img src="imgs/s3-swagger-bus-units.png">

| Endpoint | Verb HTTP | Descripción | User Stories | Respuestas |
|---|---|---|---|---|
| `/bus-units` | GET | Lista las unidades con su ruta, ubicación y estado. | US32 | 200 |
| `/bus-units/{id}` | GET | Consulta una unidad. | US20 | 200, 404 |
| `/bus-units` | POST | Registra una unidad. | US76 | 201, 400, 409 (placa repetida) |
| `/bus-units/{id}` | PATCH | Modifica la placa, la ruta o el estado de la unidad. | US13 | 200, 404, 409 |
| `/bus-units/{id}/location` | PATCH | Actualiza la ubicación en vivo de la unidad. | US13 | 200, 400, 404 |
| `/bus-units/{id}` | DELETE | Elimina una unidad. | US77 | 200, 404 |

**Registrar una unidad** · `POST /api/v1/bus-units`

```json
{ "plateNumber": "TST-001", "route": "R-07" }
```

Respuesta `201 Created`:

```json
{
  "id": 6,
  "plateNumber": "TST-001",
  "route": "R-07",
  "currentLatitude": -12.0464,
  "currentLongitude": -77.0428,
  "status": "ACTIVE"
}
```

**Actualizar la ubicación** · `PATCH /api/v1/bus-units/1/location`

```json
{ "latitude": -12.05, "longitude": -77.04 }
```

###### Turnos (`/shifts`)

<img src="imgs/s3-swagger-shifts.png">

| Endpoint | Verb HTTP | Descripción | User Stories | Respuestas |
|---|---|---|---|---|
| `/shifts` | GET | Lista el historial de turnos. | US19 | 200 |
| `/shifts/employee/{employeeId}` | GET | Lista los turnos de un conductor. | US19 | 200 |
| `/shifts/bus-unit/{busUnitId}/active` | GET | Consulta el turno activo de una unidad. | US39 | 200, 404 |
| `/shifts` | POST | Inicia el turno de un conductor en una unidad. Cierra el turno activo anterior del conductor, si lo había. | US02, US11, US39 | 201, 400, 403 (conductor desactivado), 404 |
| `/shifts/{id}/end` | PATCH | Cierra el turno con sus cifras finales. | US25, US31 | 200, 400, 404 |


**Iniciar un turno** · `POST /api/v1/shifts`

```json
{
  "employeeId": 1,
  "busUnitId": 1,
  "routeOrigin": "Terminal Norte",
  "routeDestination": "Estación Central"
}
```

Respuesta `201 Created` (el servidor completa la ruta de la unidad, las cifras en cero y la hora de inicio):

```json
{
  "id": 5,
  "employeeId": 1,
  "busUnitId": 1,
  "routeName": "R-42",
  "routeOrigin": "Terminal Norte",
  "routeDestination": "Estación Central",
  "distanceKm": 0.0,
  "durationSeconds": 0,
  "passengerCount": 0,
  "fareCollected": 0.0,
  "status": "ACTIVE",
  "startedAt": "2026-11-06T14:20:11.532Z",
  "endedAt": null
}
```

**Finalizar un turno** · `PATCH /api/v1/shifts/5/end`

```json
{
  "distanceKm": 1.5,
  "durationSeconds": 120,
  "passengerCount": 8,
  "fareCollected": 11.5
}
```

El turno regresa con `"status": "FINISHED"` y la hora de fin en `endedAt`.


###### Alertas (`/alerts`)

<img src="imgs/s3-swagger-alerts.png">

| Endpoint | Verb HTTP | Descripción | User Stories | Respuestas |
|---|---|---|---|---|
| `/alerts` | GET | Lista las alertas registradas. | US05, US16 | 200 |
| `/alerts` | POST | Registra una alerta de un conductor, con su tipo y coordenadas. Exige un turno activo. | US03, US12, US42 | 201, 400, 404, 409 (sin turno activo) |
| `/alerts/{id}/resolve` | PATCH | Marca la alerta como resuelta y registra la hora de resolución. | US34, US78 | 200, 404 |


**Registrar una alerta** · `POST /api/v1/alerts`

```json
{
  "employeeId": 1,
  "busUnitId": 1,
  "alertType": "PÁNICO",
  "description": "Alerta de prueba",
  "latitude": -12.0414,
  "longitude": -77.0253
}
```

Respuesta `201 Created`:

```json
{
  "id": 1,
  "employeeId": 1,
  "busUnitId": 1,
  "alertType": "PÁNICO",
  "description": "Alerta de prueba",
  "latitude": -12.0414,
  "longitude": -77.0253,
  "resolved": false,
  "createdAt": "2026-11-06T14:21:03.118Z",
  "resolvedAt": null
}
```

###### Recursos reservados

`GET /drivers`, `GET /sensors` y `GET /passenger-counts` responden una lista vacía. Están reservados para los siguientes sprints.

###### Funcionalidades todavía no cubiertas por el API

| Funcionalidad | User Stories | Estado |
|---|---|---|
| Autenticación y validación de roles en el servidor | US22, US50, US72, US73 | Pendiente (hoy se controla en el frontend) |
| Destinatarios de notificaciones | US23, US33, US56, US57 | Pendiente |
| Endpoint de métricas | US35, US44, US49, US62, US63 | Pendiente |
| Detección de unidad sin señal, desvío de ruta, reintento y escalamiento de alertas | US17, US24, US36, US41 | Pendiente |


---
##### 5.2.3.7. Software Deployment Evidence for Sprint Review

Durante el Sprint 3 el backend se desarrolló y se probó en un entorno local (MySQL y Spring Boot en la misma máquina) y después se desplegó en la nube: el código se publicó en GitHub, la base de datos se creó en TiDB Cloud y el servicio se publicó en Render mediante Docker. El 10/11/2026 el despliegue quedó en estado **Live** y el API respondió con datos reales almacenados en la nube.

| Producto | Entorno | URL / Repositorio |
|---|---|---|
| Backend (Spring Boot, Java 21) | Render, Web Service con Docker, plan Free (Oregon) | `https://avisum-api.onrender.com` |
| Documentación del API | Swagger UI | `https://avisum-api.onrender.com/swagger-ui.html` |
| Base de datos (MySQL compatible) | TiDB Cloud Starter, AWS N. Virginia, esquema `avisum` | — |
| Código fuente | GitHub, organización `G3-Avisum-OpenSource` | `https://github.com/G3-Avisum-OpenSource/avisum-backend` |
| Base de datos local | MySQL 8.0, `localhost:3306`, esquema `avisum` | — |

###### Paso 1. Preparación de la base de datos local

En MySQL Workbench se creó el esquema del proyecto:

```sql
CREATE DATABASE IF NOT EXISTS avisum
  CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Las tablas no se crean manualmente: Hibernate las genera al arrancar la aplicación (`spring.jpa.hibernate.ddl-auto=update`).

###### Paso 2. Configuración de las credenciales

La conexión a la base de datos se lee de variables de entorno, de modo que no queda ninguna contraseña escrita en el repositorio. Si la variable no existe, se usa el valor por defecto para el entorno local.

```properties
server.port=${PORT:9090}
spring.datasource.url=${DB_URL:jdbc:mysql://localhost:3306/avisum?createDatabaseIfNotExist=true&serverTimezone=UTC}
spring.datasource.username=${DB_USERNAME:root}
spring.datasource.password=${DB_PASSWORD:}
```

El puerto también se toma de la variable `PORT`, que Render asigna automáticamente.

###### Paso 3. Subida del código a GitHub

1. Se agregó la carpeta del proyecto en GitHub Desktop y se creó el repositorio en la organización `G3-Avisum-OpenSource`.
2. Se revisó la lista de cambios para confirmar que no se subieran la carpeta `target`, archivos del IDE ni la contraseña de la base de datos.
3. Se registró el commit `Add backend source code` y se envió con **Push origin**.

<img src="imgs/s3-deploy-repo-github.png">

###### Paso 4. Creación de la base de datos en la nube (TiDB Cloud)

Se eligió TiDB Cloud porque es compatible con MySQL, por lo que el backend no requirió cambios de código, y su plan Starter no solicita tarjeta de crédito. Render no ofrece MySQL propio.

| Parámetro | Valor |
|---|---|
| Plan | Starter (gratuito) |
| Compatibilidad | MySQL Compatible |
| Proveedor / región | AWS, N. Virginia (`us-east-1`) |
| Límite de gasto mensual | $0 |
| Conexión | Endpoint público, puerto 4000, TLS obligatorio |

<img src="imgs/s3-deploy-tidb-crear.png">

Cuando el clúster pasó a estado **Active**, se obtuvieron los datos de conexión desde **Connect** y se generó una contraseña.

<img src="imgs/s3-deploy-tidb-activo.png">

<img src="imgs/s3-deploy-tidb-connect.png">

Desde el **SQL Editor** de TiDB se creó el esquema del proyecto:

```sql
CREATE DATABASE avisum;
```

<img src="imgs/s3-deploy-tidb-bd.png">

###### Paso 5. Contenedor Docker del backend

Render compila el proyecto con el siguiente `Dockerfile`, que usa dos etapas: una para compilar con Maven y otra, más liviana, para ejecutar el JAR.

```dockerfile
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY . .
RUN mvn clean package -DskipTests

FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
ENTRYPOINT ["java","-jar","app.jar"]
```

###### Paso 6. Creación del Web Service en Render

Se creó un Web Service conectado al repositorio `avisum-backend` con la siguiente configuración:

| Campo | Valor |
|---|---|
| Nombre | `avisum-api` |
| Lenguaje | Docker |
| Rama | `main` |
| Región | Oregon (US West) |
| Plan | Free (0.1 CPU, 512 MB de RAM) |

<img src="imgs/s3-deploy-render-config.png">

###### Paso 7. Variables de entorno

Las credenciales se configuraron como variables de entorno en Render, sin escribirlas en el código.

| Variable | Valor |
|---|---|
| `DB_URL` | `jdbc:mysql://<host-de-tidb>:4000/avisum?sslMode=VERIFY_IDENTITY` |
| `DB_USERNAME` | Usuario del clúster de TiDB |
| `DB_PASSWORD` | Contraseña del clúster de TiDB |
| `JAVA_TOOL_OPTIONS` | `-Xmx300m -XX:+UseSerialGC` |

`JAVA_TOOL_OPTIONS` limita la memoria de la JVM para que la aplicación arranque dentro de los 512 MB del plan gratuito. `sslMode=VERIFY_IDENTITY` es necesario porque TiDB exige conexiones cifradas.

<img src="imgs/s3-deploy-render-env.png">

###### Paso 8. Incidente durante el despliegue y solución

El primer despliegue falló durante la compilación con Maven. El log indicaba que el plugin `maven-resources-plugin` no pudo procesar `application.properties` por un error `MalformedInputException`. La causa fue que el archivo contenía caracteres con tilde (en los comentarios) que no estaban guardados en UTF-8. Se corrigió reemplazándolos por caracteres sin tilde, se confirmó el cambio en GitHub y se lanzó un nuevo despliegue desde Render con **Deploy latest commit**.

<img src="imgs/s3-deploy-render-error.png">

###### Paso 9. Resultado del despliegue

El segundo despliegue terminó correctamente. El log muestra que Hibernate inicializó la conexión con TiDB y que Spring Boot arrancó (`Started AvisumApplication`).

| Dato | Valor |
|---|---|
| Estado | Deploy succeeded, Live |
| Fecha | 10/11/2026, 15:05 (GMT-5) |
| Duración | 2 min 51 s |
| URL pública | `https://avisum-api.onrender.com` |

<img src="imgs/s3-deploy-render-live.png">

###### Paso 10. Verificación posterior

- [x] El servicio arranca y el log muestra `Started AvisumApplication`.
- [x] Swagger UI carga en `/swagger-ui.html`.
- [x] `GET /api/v1/employees` devuelve los conductores de ejemplo con código 200.
- [x] Los datos devueltos por el API coinciden con la tabla `employees` en TiDB Cloud.

<img src="imgs/s3-deploy-swagger-get.png">

Consulta ejecutada en el SQL Editor de TiDB para contrastar los datos:

```sql
USE avisum;
SELECT * FROM employees;
```

<img src="imgs/s3-deploy-tidb-select.png">

###### Consideraciones del despliegue

- En el plan gratuito de Render el servicio se suspende tras un período de inactividad, por lo que la primera petición puede tardar hasta un minuto.
- El plan Starter de TiDB tiene una cuota gratuita mensual; con el límite de gasto en $0 la base se limita al agotarla, sin generar cobros.
- Pendiente: apuntar el frontend a `https://avisum-api.onrender.com` y actualizar el monitor de disponibilidad (sección 7.4) a la nueva URL.

#### Estado del Product Backlog al cierre del Sprint 3

| Estado | Cantidad | User Stories |
|---|---|---|
| Implementadas en el backend (Sprint 3) | 25 | US01, US02, US03, US05, US10, US11, US12, US13, US14, US15, US16, US19, US20, US25, US31, US32, US34, US39, US42, US47, US48, US75, US76, US77, US78 |
| Pendientes de backend | 17 | US17, US22, US23, US24, US33, US35, US36, US41, US44, US49, US50, US56, US57, US62, US63, US72, US73 |
| Dependientes del frontend (Sprint 4) | — | Las historias de las pantallas que consumen el API |

##### 5.2.3.8. Team Collaboration Insights during Sprint

Durante el Sprint 3, el equipo trabajó en el repositorio del backend con GitHub.

| Integrante | GitHub Username | Contribución en el Sprint 3 |
|---|---|---|
| Blancas Chavez, Carlos | CarlosBlancas969 | Creación y configuración del proyecto Spring Boot, conexión con la base de datos y estructura por bounded contexts · Configuración de CORS y documentación OpenAPI con Swagger UI · Publicación del código en GitHub, creación de la base de datos en TiDB Cloud y despliegue del backend en Render con Docker · Verificación del API y documentación de las evidencias del sprint |
| Llamozas Diaz, Edson Diego | DiegoLlamozas | Colaboración en el BC Emergency: registro, listado y resolución de alertas de pánico · Validación de la regla que exige un turno activo para emitir una alerta · Pruebas de los endpoints de alertas desde Swagger UI |
| Miraval Pomalaya, Rodrigo Jesus | RodMiraval | Colaboración en el BC Identity: gestión de conductores con código de empleado, DNI único, alta, edición y desactivación lógica · Validaciones de entrada y manejo de errores del API (400, 403, 404 y 409) · Documentación de los endpoints de conductores |
| Portal Inga, Waldo Alonso | apiw-07 | Colaboración en el BC Identity: inicio y cierre de turnos, consulta de turnos por conductor y regla de un solo turno activo · Carga de datos de ejemplo (DataSeeder) con conductores, unidades y turnos · Verificación de los datos almacenados en la base de datos |
| Reyes Muñoz, Joaquin Leonardo | JoakoRM | Colaboración en el BC Fleet: gestión de unidades (listar, consultar, registrar, modificar, actualizar ubicación y eliminar) con placa única · Pruebas de los endpoints de unidades desde Swagger UI · Preparación del Sprint Planning 3 y revisión de las evidencias |

<img src="imgs/av2-evidence-commit.png">

--

# 5.2.4. Sprint 4: 

## 5.2.4.1. Sprint Planning 4

### Información general

| Dato | Detalle |
|---|---|
| Proyecto | Avisum: sistema de seguridad para conductores de transporte público |
| Curso | Open Source |
| Equipo | Carlos Blancas, Rodrigo Miraval, Edson Llamozas, Joaquín Reyes y Waldo Portal |
| Periodo | 23/11/26 al 2/12/26 |
| Objetivo del sprint | Conectar el frontend Angular con el backend Spring Boot real, desplegar el sistema completo en la nube y notificar por correo a cada conductor registrado. |

### Objetivo y planificación

La meta del Sprint 4 fue permitir que un administrador registrara a un conductor desde la aplicación web publicada, que el conductor recibiera un correo con su código de acceso y que pudiera iniciar sesión e iniciar su turno utilizando el backend real.

Hasta el Sprint 3, el frontend funcionaba con una API falsa (`json-server`) y con una copia dentro del navegador en la versión desplegada en Vercel. Durante este sprint se trabajó para eliminar esa dependencia y conectar el frontend con una base de datos real, de modo que la información pudiera compartirse entre administradores y conductores.

### Resultado del sprint

**Resultado: cumplido.** El registro de conductores, el envío del correo de bienvenida, la conexión con la base de datos en TiDB Cloud y el despliegue del frontend y del backend quedaron funcionando en producción mediante Vercel, Render y TiDB Cloud.

### Historias de usuario cubiertas

| Historia de usuario | Descripción | Implementación |
|---|---|---|
| US01, US10, US14 | Validación de identidad del conductor por su código | `GET /api/v1/employees/code/{code}` |
| US02, US11 | Inicio de servicio (turno) | `POST /api/v1/shifts` |
| US39 | Un conductor no puede tener dos turnos activos | Regla implementada en `ShiftService` |
| US25, US31 | Fin de servicio con cifras finales | `PATCH /api/v1/shifts/{id}/end` |
| US03, US05, US12, US42 | Registro de alerta de pánico, que exige un turno activo | `POST /api/v1/alerts` |
| US34, US54, US78 | Resolución de alertas y tiempo de respuesta | `PATCH /api/v1/alerts/{id}/resolve` |
| Mejora del Sprint 4 | Alta de conductor con correo de bienvenida | `POST /api/v1/employees` |

---

## 5.2.4.2. Aspect Leaders and Collaborators

En este apartado se identifican los integrantes responsables de cada aspecto del sprint y quienes colaboraron en su desarrollo.

| Aspecto | Líder o responsable | Colaboradores | Actividad realizada |
|---|---|---|---|
| Integración del frontend con el backend | Carlos Blancas | Rodrigo Miraval, Joaquín Reyes | Conexión de Angular con los endpoints reales y desactivación de la API falsa. |
| Desarrollo del backend | Carlos Blancas | Edson Llamozas | Registro de conductores con correo, validaciones, asignación de códigos y envío de correos. |
| Base de datos | Edson Llamozas | Carlos Blancas | Configuración de MySQL en local y TiDB Cloud en producción. |
| Documentación de servicios | Waldo Portal | Carlos Blancas | Documentación de los endpoints mediante Swagger. |
| Despliegue | Carlos Blancas | Joaquín Reyes | Despliegue del backend en Render y del frontend en Vercel. |
| Pruebas | Rodrigo Miraval | Waldo Portal, Joaquín Reyes | Verificación del flujo de registro, inicio de sesión, turnos y alertas en producción. |

---

##### 5.2.4.3. Sprint Backlog 4

El objetivo del Sprint 4 fue conectar el frontend Angular con el RESTful API real, desplegar el sistema completo en la nube (Vercel, Render y TiDB Cloud) y notificar por correo a cada conductor registrado, comprobando el flujo completo en producción.

| User Story ID | Título de la historia | Task ID | Tarea | Descripción | Estimación (horas) | Responsable propuesto | Estado |
|---|---|---|---|---|---|---|---|
| — | Configuración de entornos | T-01 | Separar la configuración de desarrollo y producción | Crear `environment.development.ts` (API local en el puerto 9090) y `environment.ts` (API en Render), con `useFakeApi: false` en ambos para dejar de usar `json-server`. | 2 | Blancas Chavez, Carlos; Reyes, Joaquín | Done |
| US01, US10, US14, US51 | Verificación de identidad | T-02 | Conectar el inicio de sesión del conductor con la API | Validar el código con `GET /employees/code/{código}` y mostrar los errores 404 (código inválido) y 403 (conductor desactivado). | 3 | Miraval, Rodrigo; Blancas Chavez, Carlos | Done |
| US15, US64, US65, US66, US67, US68 | Administración de conductores | T-03 | Conectar la gestión de conductores con la API | Listar, registrar, editar, desactivar, reactivar y eliminar conductores con los endpoints de `/employees`. | 5 | Blancas Chavez, Carlos; Reyes, Joaquín | Done |
| US65, US66, US79 | Correo de bienvenida | T-04 | Agregar el campo correo al conductor | Agregar `email` a la entidad `Employee`, a los DTO con validación `@Email` y al formulario de conductores del frontend. | 3 | Blancas Chavez, Carlos; Llamozas, Edson | Done |
| US79 | Correo de bienvenida | T-05 | Enviar el correo de bienvenida | Crear `EmailService`, que envía por la API HTTP de Brevo el código `EMP-###`, la placa y el enlace de la aplicación; el envío es asíncrono (`@Async`) y no revierte el alta si falla. | 5 | Blancas Chavez, Carlos; Llamozas, Edson | Done |
| US65, US68, US75 | Códigos de conductor | T-06 | Asignar el menor código `EMP-###` libre | Calcular el código a partir de los existentes en lugar del id autoincremental (TiDB Cloud reserva ids por bloques y generó `EMP-30002`); reutiliza los códigos de conductores eliminados. | 3 | Blancas Chavez, Carlos; Llamozas, Edson | Done |
| US02, US11, US25, US26, US31, US39 | Gestión de turnos | T-07 | Conectar los turnos con la API | Iniciar el turno con `POST /shifts` y cerrarlo con `PATCH /shifts/{id}/end`, con las cifras finales. | 4 | Miraval, Rodrigo; Reyes, Joaquín | Done |
| US03, US05, US12, US34, US42, US54, US78 | Gestión de emergencias | T-08 | Conectar las alertas con la API | Registrar el pánico con `POST /alerts` (exige turno activo) y resolverlo con `PATCH /alerts/{id}/resolve`. | 4 | Blancas Chavez, Carlos; Miraval, Rodrigo | Done |
| US06, US07, US13, US20, US32 | Monitoreo de flota | T-09 | Conectar las unidades y su ubicación con la API | Leer las unidades con `GET /bus-units` y actualizar su posición con `PATCH /bus-units/{id}/location`. | 3 | Reyes, Joaquín; Miraval, Rodrigo | Done |
| — | Base de datos de producción | T-10 | Configurar TiDB Cloud | Crear el cluster `avisum` y conectar el backend con `DB_URL`, `DB_USERNAME` y `DB_PASSWORD`, manteniendo MySQL en local. | 2 | Llamozas, Edson; Blancas Chavez, Carlos | Done |
| — | Configuración segura | T-11 | Pasar la configuración sensible a variables de entorno | Definir `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, `CORS_ORIGINS`, `BREVO_API_KEY` y `APP_URL` en Render, sin claves en el repositorio. | 2 | Blancas Chavez, Carlos; Llamozas, Edson | Done |
| — | Despliegue | T-12 | Desplegar el backend en Render | Publicar el API con Docker y autorizar la IP del servidor en Brevo; el API queda en `https://avisum-api.onrender.com`. | 3 | Blancas Chavez, Carlos; Reyes, Joaquín | Done |
| — | Despliegue | T-13 | Desplegar el frontend en Vercel | Publicar la aplicación apuntando al API de Render; queda en `https://avisum-front.vercel.app`. | 2 | Reyes, Joaquín; Blancas Chavez, Carlos | Done |
| US10 a US13, US19, US20, US31, US32, US47, US48, US75 a US79 | Documentación del API | T-14 | Documentar el API desplegado con OpenAPI | Mantener la documentación interactiva con Swagger UI en `https://avisum-api.onrender.com/swagger-ui.html`, incluyendo el campo `email` del conductor. | 2 | Portal, Waldo; Blancas Chavez, Carlos | Done |
| US01 a US79 (transversal) | Verificación | T-15 | Probar el flujo completo en producción | Verificar el registro de conductores, el correo, el inicio de sesión, el turno y las alertas, y comprobar los registros en TiDB Cloud (incluye las pruebas del Sprint 3 que quedaron por verificar). | 6 | Miraval, Rodrigo; Portal, Waldo; Reyes, Joaquín | Por verificar |
| — | Documentación del sprint | T-16 | Documentar el Sprint 4 y cerrar la documentación del Sprint 3 | Redactar las secciones del informe con las evidencias de desarrollo, ejecución, servicios y despliegue. | 4 | Portal, Waldo; Blancas Chavez, Carlos | Por verificar |

---

## 5.2.4.4. Development Evidence for Sprint Review

En esta sección se presentan las funcionalidades y los cambios de desarrollo implementados durante el Sprint 4.

### 1. Integración del frontend con el backend real

Se eliminó la dependencia de la API falsa (`json-server`) y se configuró el frontend Angular para consumir los servicios REST del backend Spring Boot.

La configuración se separó según el entorno:

| Archivo | Uso | URL de la API |
|---|---|---|
| `src/environments/environment.development.ts` | Desarrollo con `npm start` | `http://localhost:9090/api/v1` |
| `src/environments/environment.ts` | Producción en Vercel | `https://avisum-api.onrender.com/api/v1` |

En ambos entornos, la propiedad `useFakeApi` quedó configurada en `false`.

### 2. Registro de conductores con correo electrónico

Se incorporó el campo de correo electrónico al formulario de registro de conductores. El backend valida el formato del correo y permite registrar al conductor junto con la información correspondiente.

**Evidencia visual:**

<img src="imgs/S42.png">


<img src="imgs/S43.png">

### 3. Servicio de correo de bienvenida

Se implementó el envío de un correo de bienvenida mediante la API HTTP de Brevo. El proceso se ejecuta de forma asíncrona para que el registro del conductor no tenga que esperar la respuesta del servicio de correo.

El correo contiene:

- Nombre completo del conductor.
- Código de acceso asignado (`EMP-###`).
- Placa de la unidad asignada.
- Enlace a la aplicación.

**Evidencia visual:**

<img src="imgs/S44.png">

### 4. Asignación del código de conductor

Se corrigió la generación de códigos de conductor. Inicialmente, el código se construía a partir del identificador autoincremental de la base de datos. Sin embargo, TiDB Cloud reserva identificadores por bloques, por lo que el primer conductor nuevo recibió `EMP-30002` en lugar de `EMP-006`.

Como solución, el servidor consulta los códigos existentes y asigna el menor número disponible.

| Situación | Resultado |
|---|---|
| Existen EMP-001 a EMP-005 y se crea un conductor nuevo. | `EMP-006` |
| Se registra otro conductor. | `EMP-007` |
| Se elimina EMP-006 y se registra otro conductor. | Se reutiliza `EMP-006`. |

### 5. Organización del backend

El backend mantiene una organización por contextos, siguiendo un estilo DDD. Cada contexto contempla las capas `domain`, `application`, `infrastructure` e `interfaces`.

| Contexto | Responsabilidad |
|---|---|
| `identity` | Conductores (empleados) y turnos. |
| `emergency` | Alertas de pánico. |
| `fleet` | Unidades de bus y su ubicación. |
| `shared` | Configuración, excepciones y controladores comunes. |

**Evidencia visual:**

<img src="imgs/S45.png">

---
## 5.2.4.5. Execution Evidence for Sprint Review

En esta sección se muestran las pruebas realizadas para comprobar que las funcionalidades del sprint trabajan correctamente.

### Plan de pruebas y resultados

| # | Prueba | Resultado esperado | Estado |
|---|---|---|---|
| 1 | Abrir `/api/v1/employees` en el backend desplegado. | Responde una lista en formato JSON. | Verificado |
| 2 | Crear un conductor con correo desde el panel de administración. | Aparece en la lista con su código `EMP-###`. | Verificado |
| 3 | Revisar la bandeja del correo ingresado. | Llega el correo de bienvenida. | Verificado |
| 4 | Crear un conductor con correo inválido. | El formulario rechaza el dato. | Pendiente de verificar |
| 5 | Crear un conductor sin correo. | Se registra sin enviar correo y sin generar un error. | Pendiente de verificar |
| 6 | Eliminar un conductor y registrar otro. | El nuevo conductor reutiliza el código libre. | Pendiente de verificar |
| 7 | Iniciar sesión como conductor con el código recibido. | El acceso se realiza correctamente. | Pendiente de verificar |
| 8 | Iniciar un turno y enviar una alerta de pánico. | La alerta aparece en el panel de administración. | Pendiente de verificar |
| 9 | Registrar una alerta de pánico sin turno activo. | El backend rechaza la operación. | Pendiente de verificar |
| 10 | Verificar los datos en la base de datos. | Los registros coinciden con lo mostrado en la aplicación web. | Pendiente de verificar |

### Flujo funcional del sprint

1. El administrador registra un conductor desde la aplicación web.
2. El backend almacena sus datos y le asigna un código `EMP-###`.
3. El sistema envía el correo de bienvenida mediante Brevo.
4. El conductor recibe su código de acceso y los datos de su unidad asignada.
5. El conductor inicia sesión utilizando el código recibido.
6. El conductor inicia su turno.
7. El conductor puede registrar una alerta de pánico durante un turno activo.
8. La alerta se refleja en el panel de administración.

**Evidencias visuales:**

-  CONDUCTOR REGISTRADO
  <img src="imgs/S46.png">
  
-  INICIO DE SESIÓN DEL CONDUCTOR

  <img src="imgs/S47.png">
  
- ALERTA EN EL PANEL DE ADMINISTRACIÓN DEL NUEVO CONDUCTOR

<img src="imgs/S48.png">

- REGISTROS EN LA BASE DE DATOS

<img src="imgs/S49.png">
---

## 5.2.4.6. Services Documentation Evidence for Sprint Review

La documentación de los servicios del backend se encuentra disponible mediante Swagger. Esta herramienta permite consultar los endpoints, sus operaciones, parámetros y respuestas.

### Endpoints principales

| Recurso | Operaciones disponibles |
|---|---|
| `/api/v1/employees` | Listar, crear, consultar por ID, actualizar, eliminar y validar por código (`/code/{code}`). |
| `/api/v1/shifts` | Iniciar turno, finalizar turno (`/{id}/end`), consultar turnos por conductor y consultar turno activo por unidad. |
| `/api/v1/alerts` | Registrar alerta, listar alertas y resolverlas (`/{id}/resolve`). |
| `/api/v1/bus-units` | Listar, crear, consultar, actualizar, actualizar ubicación (`/{id}/location`) y eliminar unidades. |

El detalle de las rutas, parámetros y respuestas se encuentra en la documentación interactiva de Swagger.

**Enlace de documentación:**

- Swagger: https://avisum-api.onrender.com/swagger-ui.html

**Evidencia visual:**

- [INSERTAR CAPTURA DE SWAGGER CON LOS ENDPOINTS DOCUMENTADOS]
- [INSERTAR CAPTURA DE UN ENDPOINT EJECUTADO Y SU RESPUESTA]

---
#### 5.2.4.7. Software Deployment Evidence for Sprint Review

Durante el Sprint 4 se desplegaron los componentes principales de Avisum para permitir que el sistema funcionara en un entorno de producción.

##### Arquitectura del despliegue

La solución utiliza Angular para el frontend, Spring Boot para el backend, TiDB Cloud como base de datos y Brevo para el envío de correos electrónicos.

```text
 ┌──────────────┐       HTTPS       ┌──────────────────┐
 │  Navegador   │ ────────────────► │  Vercel          │
 │  (usuario)   │                   │  Angular 22      │
 └──────────────┘                   └────────┬─────────┘
                                             │ API REST
                                             ▼
                                    ┌──────────────────┐
                                    │  Render          │
                                    │  Spring Boot 4   │
                                    │  Java 21         │
                                    └───────┬──────────┘
                                            │
                          ┌─────────────────┴─────────────────┐
                          ▼                                   ▼
                 ┌────────────────┐                  ┌────────────────┐
                 │ TiDB Cloud     │                  │ Brevo          │
                 │ (MySQL)        │                  │ API de correo  │
                 └────────────────┘                  └────────────────┘
```

##### Servicios desplegados

| Componente | Plataforma | Enlace |
|---|---|---|
| Frontend | Vercel | https://avisum-front.vercel.app |
| Backend | Render | https://avisum-api.onrender.com/api/v1 |
| Documentación API | Swagger | https://avisum-api.onrender.com/swagger-ui.html |
| Base de datos | TiDB Cloud | Consola privada de TiDB Cloud (acceso restringido al equipo) |


##### Configuración de despliegue

Se utilizaron variables de entorno para mantener la configuración sensible fuera del código fuente y del repositorio.

| Variable | Obligatoria | Descripción | Valor por defecto |
|---|---|---|---|
| `DB_URL` | Producción | URL JDBC de la base de datos. | MySQL local, base `avisum`. |
| `DB_USERNAME` | Producción | Usuario de la base de datos. | `root`. |
| `DB_PASSWORD` | Sí | Clave de la base de datos. | Vacío. |
| `CORS_ORIGINS` | Producción | Dominios del frontend permitidos. | `localhost:4200` y `*.vercel.app`. |
| `BREVO_API_KEY` | Para enviar correos | Clave de la API de Brevo. | Vacío (no envía). |
| `BREVO_SENDER_EMAIL` | No | Correo remitente verificado en Brevo. | Cuenta de Avisum. |
| `APP_URL` | No | URL del frontend que aparece en el correo. | URL de Vercel. |
| `PORT` | No | Puerto del servidor. | `9090`. |

##### Evidencias del despliegue

<img src="imgs/backend-desplegado.png">

<img src="imgs/frontend_desplegado.png">

<img src="imgs/database_desplegada.jpeg">

<img src="imgs/s41.png">


##### Enlaces de los repositorios

| Recurso | URL |
|---|---|
| Repositorio backend | https://github.com/G3-Avisum-OpenSource/avisum-backend |
| Repositorio frontend | https://github.com/G3-Avisum-OpenSource/Avisum-Frontend-main |

##### Consideraciones del entorno de producción

El backend se encuentra desplegado en el plan gratuito de Render. Cuando el servicio permanece inactivo durante un tiempo, puede suspenderse; por ello, la primera petición posterior a ese periodo puede tardar hasta un minuto en responder.

#### 5.2.4.8. Team Collaboration Insights during Sprint

##### Coordinación y colaboración

Durante el Sprint 4, el equipo trabajó de forma coordinada mediante los repositorios de GitHub del backend y del frontend. Cada integrante aportó cambios sobre la misma rama principal, por lo que antes de subir sus avances fue necesario integrar el trabajo de los demás. Un ejemplo ocurrió al publicar los cambios del frontend: el repositorio ya contenía modificaciones de otros integrantes en 15 archivos (entre ellos la autenticación, la alerta de pánico y el panel del conductor), y se integraron mediante `git pull` sin conflictos antes de volver a subir.

El trabajo se repartió entre las áreas de frontend (Carlos Blancas, Rodrigo Miraval, Joaquín Reyes), backend y base de datos (Carlos Blancas, Edson Llamozas), documentación de servicios (Waldo Portal), despliegue (Carlos Blancas, Joaquín Reyes) y pruebas (Rodrigo Miraval, Waldo Portal). Las decisiones técnicas más importantes, como reemplazar Gmail SMTP por la API HTTP de Brevo o asignar el menor código `EMP-###` disponible, surgieron al encontrar problemas reales durante el despliegue y se documentaron en las secciones anteriores.

##### Problemas encontrados y soluciones aplicadas

| Problema encontrado | Causa identificada | Solución aplicada |
|---|---|---|
| El correo no se enviaba desde Render. | Render bloquea los puertos SMTP en el plan gratuito. | Se reemplazó Gmail SMTP por la API HTTP de Brevo. |
| Brevo bloqueó las peticiones del servidor. | Brevo detectó una dirección IP nueva, correspondiente a Render. | Se autorizó la IP en la sección Security, Authorised IPs de Brevo. |
| Error de compilación en Render: `MalformedInputException`. | `application.properties` tenía caracteres con una codificación distinta de UTF-8. | Se ajustaron los comentarios y se guardó el archivo en UTF-8. |
| Error de compilación local: `release version 5 not supported`. | El módulo tenía configurado un nivel de lenguaje 1.5. | Se configuró Java 21 en el proyecto y en el `pom.xml`. |
| Código de conductor `EMP-30002`. | TiDB Cloud reserva identificadores por bloques. | Se modificó la lógica para asignar el menor código disponible. |
| El push al repositorio del backend apuntaba a un repositorio inexistente. | El remoto tenía configurado un nombre antiguo (`avisum-back`). | Se corrigió el remoto a `avisum-backend`. |
| El frontend no permitía subir cambios. | El repositorio remoto ya tenía commits de otros integrantes. | Se ejecutó `git pull` para integrar los cambios antes del `git push`. |
| Primera petición lenta en producción. | El plan gratuito de Render suspende el servicio por inactividad. | Se documentó esta limitación y se consideró utilizar un monitor de disponibilidad. |

##### Decisiones técnicas tomadas en equipo

| Decisión | Motivo |
|---|---|
| Utilizar la API HTTP de Brevo en lugar de Gmail SMTP. | Render bloquea los puertos SMTP 25, 465 y 587 en el plan gratuito. |
| Ejecutar el envío del correo de manera asíncrona mediante `@Async`. | Evitar que el registro del conductor espere la respuesta del servidor de correo. |
| Mantener el registro del conductor aunque falle el envío del correo. | El error de correo no debe revertir el alta del conductor y queda registrado en el log. |
| Guardar las claves mediante variables de entorno. | Evitar exponer información sensible en el repositorio. |
| Permitir que el correo sea opcional. | El conductor puede registrarse aunque no se ingrese un correo o no exista una clave de Brevo configurada. |

<img src="UrbanGuard/Resources/imgs/tb2-evidence-commit.png">

##### Reflexiones del equipo

**Aspectos positivos:**

- Se logró integrar el frontend con el backend real y dejar de depender de datos simulados.
- Se conectó la aplicación con una base de datos utilizada en producción.
- Se completó el flujo de registro de conductores y envío de correos.
- Se desplegaron el frontend y el backend en plataformas independientes.

**Aspectos por mejorar:**

- Reforzar la autenticación del conductor, ya que el acceso depende únicamente de su código.
- Proteger la ruta `/conductor/dashboard` para permitir el acceso solo a conductores autenticados.
- Incorporar pruebas automatizadas de integración con una base de datos de prueba.
- Mejorar el monitoreo de disponibilidad del backend.
- Rotar las claves de desarrollo (base de datos y Brevo) antes de la entrega final.

---

##### Información complementaria del Sprint 4

###### Configuración para ejecutar el proyecto en local

**Requisitos:**

- Java 21.
- MySQL 8 en ejecución.
- Node.js y npm.

**Backend:**

```powershell
# Windows PowerShell, en la carpeta del backend
$env:DB_PASSWORD="tu_clave_mysql"
$env:BREVO_API_KEY="tu_clave_brevo"     # opcional
$env:APP_URL="http://localhost:4200"
.\mvnw.cmd spring-boot:run
```

La API queda disponible en `http://localhost:9090/api/v1`. La base de datos `avisum` se crea automáticamente y las tablas se generan mediante `ddl-auto=update`.

**Frontend:**

```bash
npm install
npm start
```

La aplicación queda disponible en `http://localhost:4200`.

### Seguridad

- Las claves de la base de datos y de Brevo se almacenan mediante variables de entorno en Render.
- Las claves de desarrollo (base de datos y Brevo) se rotarán antes de la entrega final.
- CORS limita los dominios autorizados para realizar peticiones a la API.


### 5.3. Validation Interviews

La entrevista de validación de Avisum se centra en el flujo de atención de alertas de emergencia. Para ello, se planteó una demostración de la aplicación web a un integrante del personal de operaciones de transporte público, con el objetivo de conocer si la información del Centro de Control le permitiría actuar ante un incidente y qué necesitaría cuando la conexión del conductor sea inestable.

#### 5.3.1. Diseño de Entrevistas

**Segmento #1: Conductores (operarios) de transporte público**
**User: Conductores (operarios) de transporte público**

<br>El diseño de la entrevista de validación para este segmento tiene como objetivo evaluar la usabilidad, claridad y utilidad operativa del prototipo funcional de la aplicación Avisum desde la perspectiva de un conductor en ruta. Se busca validar tanto el flujo directo de la interfaz del operario (ingreso, monitoreo de viaje, conteo de pasajeros, emisión de alertas de pánico y cierre de turno) como la comprensión general de la sincronización con el panel de control del administrador.<br>

**Segmento #2: Empresas o consorcios de transporte público**
**User: Personal de operaciones y monitoreo de empresas de transporte público**

La entrevista se diseñó en dos partes. Primero, se presenta la aplicación web de Avisum y se demuestra el flujo desde ambos accesos. En el portal del conductor se inicia un turno de prueba y se activa el botón de pánico. Luego, en el Centro de Control, se muestra cómo identificar la unidad que generó la alerta, consultar la ubicación registrada y marcar el incidente como resuelto. La demostración utiliza dos pestañas del mismo navegador.

Después de la demostración, se formulan las siguientes preguntas abiertas:
1. Si esta alerta llegara durante uno de tus turnos, ¿qué harías primero y qué información necesitarías ver en la pantalla para actuar?
2. Si el conductor presiona el botón en una zona con mala señal, ¿qué debería mostrar la aplicación al conductor y qué necesitarías saber tú desde monitoreo?
3. Si recibieras varias alertas al mismo tiempo, ¿cómo decidirías cuál atender primero y qué necesitarías ver en el Centro de Control para tomar esa decisión?
4. Antes de marcar una alerta como resuelta, ¿qué tendría que confirmar tu equipo y qué datos sería útil guardar para revisar el caso después?
5. Pensando en cómo coordinan actualmente los incidentes, ¿en qué parte de su protocolo usarías Avisum y qué cambiarías para que encaje en el trabajo de tu equipo?

#### 5.3.2. Registro de Entrevistas

**User: Conductores (operarios) de transporte público**

**Entrevistado: Gerico Brisolessi**

- **Edad: 26 años** 
- **Cargo: Conductor de bus** 
- **Empresa:  Consorcio Transporte Arequipa S. A.** 
- **Sector: Cercado de Lima** 
- **Experiencia: 2 años** 
- **Fecha y duración de la entrevista de validación: 15 de noviembre de 2026 | Duración: 14 minutos y 28 segundos** 
- **Link del video: https://youtu.be/a79Cepg2uAw ** 

<img src="imgs/validacionentrevista1.png">

**Resumen de la entrevista:**
Durante la sesión de validación se presentó al entrevistado el prototipo funcional de la aplicación Avisum, mostrando tanto la interfaz del conductor como su interacción en tiempo real con el panel del administrador. El usuario destacó que la plataforma es muy directa, sencilla de entender y cómoda para operar, valorando positivamente el acceso mediante código QR o código de empleado, la visualización de métricas clave (tiempo en servicio, kilometraje, pasajeros a bordo y dinero recaudado), así como el flujo de emisión y resolución de alertas de pánico conectado con la central y la policía. Como oportunidades de mejora, el entrevistado señaló que le gustaría visualizar en el mapa el trazado exacto del camino que debe seguir durante la ruta y recomendó fusionar las pestañas de Gestión de conductores y Asignación de unidades para evitar datos repetitivos y simplificar la navegación. Finalmente, afirmó que la aplicación está muy bien lograda en el apartado de seguridad y que sí la utilizaría en su trabajo diario.

**Entrevistado: Juan Diego Sierra **

- **Edad: 25 años** 
- **Cargo: Conductor de bus** 
- **Sector: San Juan de Lurigancho ** 
- **Experiencia: 1 año** 
- **Fecha y duración de la entrevista de validación: 1 de diciembre de 2026 | Duración: 9 minutos y 48 segundos** 
- **Link del video: https://youtu.be/JX5pXrEP5mU** 

<img src="imgs/validacionentrevista3.png">

**Resumen de la entrevista:**
Durante la validación del prototipo funcional de Avisum, Juan Diego destacó que la plataforma es muy intuitiva, ordenada y fácil de usar para cualquier conductor, valorando especialmente el monitoreo GPS constante, el reporte final de turno y el envío inmediato de alertas de pánico a la policía y la central. Como mejora, sugirió integrar notificaciones hacia servicios de ambulancias o emergencias médicas, y recomendó mantener separadas las secciones de Gestión de conductores y Asignación de unidades para conservar el orden. Finalmente, aprobó la propuesta y señaló que sí la utilizaría en su jornada diaria.

---

**User: Personal de operaciones y monitoreo de empresas de transporte público**

**Entrevistado: Diego Fernández Rojas**

- **Edad: 25 años**
- **Cargo: Asistente de Operaciones**
- **Empresa: Consorcio Transporte Arequipa S. A.**
- **Sector: Transporte público – Corredor Azul**
- **Experiencia: 2 años**
- **Fecha y duración de la entrevista de validación: 15 de noviembre de 2026 | Duración: 6 minutos y 07 segundos** 
- **Link del video: https://youtu.be/ZPFRV3-PZ8I**

<img src="imgs/validacionentrevista2.png">

**Resumen de la entrevista:**
Durante la entrevista de validación se presentó a Diego Fernández Rojas, asistente de operaciones del Corredor Azul, el flujo de atención de alertas en Avisum. La demostración mostró cómo el conductor activa el botón de pánico y cómo el personal de monitoreo recibe la alerta, identifica la unidad, consulta su ubicación y marca el incidente como resuelto desde el Centro de Control. Las respuestas de ejemplo plantean que, para atender una alerta, el operador necesita ver la unidad, la ubicación, la hora y, si se conoce, el tipo de incidente. Si llegan varias alertas a la vez, se priorizarían las de mayor riesgo para el conductor o los pasajeros y, entre las de gravedad similar, las que llevan más tiempo sin atención. En zonas con poca señal, sería útil que el conductor pudiera distinguir si la alerta sigue pendiente o ya llegó a la central, y que el operador viera cuándo se actualizó por última vez la ubicación. Antes de cerrar el caso, el equipo confirmaría con el conductor o el supervisor de ruta que el incidente fue atendido y registraría quién intervino, qué acciones tomó y a qué hora se cerró. Avisum se incorporaría al inicio del protocolo, al recibir el aviso y ubicar la unidad, con la posibilidad de asignar un responsable a cada alerta para evitar duplicar la coordinación.


**Entrevistado: Carlos Ramírez Torres**

- **Edad: 26 años**
- **Cargo: Operador del Centro de Monitoreo**
- **Empresa: Consorcio Transporte Arequipa S. A.**
- **Sector: Transporte público**
- **Experiencia: 3 años**
- **Fecha y duración de la entrevista de validación: 2 de diciembre de 2026 | Duración: 6 minutos y 20 segundos**
- **Link del video: https://youtu.be/Oyynb8U-Gak**

<img src="imgs/validacionentrevista2.png">

**Resumen de la entrevista:**
Durante la presentación de Avisum, Carlos Ramírez Torres consideró que el Centro de Control permite identificar las unidades y consultar las alertas de emergencia. Sugirió resaltar las alertas pendientes con colores y textos claros para reconocerlas rápidamente. Señaló que la unidad y su ubicación permiten iniciar la coordinación, y recomendó incluir la hora del aviso, el contacto del conductor y el tipo de incidente. Respecto al mapa, propuso mostrar una dirección o punto de referencia y la hora de la última actualización. Finalmente, planteó asignar un responsable a cada alerta y registrar las acciones realizadas, confirmando con el conductor o supervisor que la situación fue atendida antes de cerrar el caso.
#### 5.3.3. Evaluaciones según heurísticas

Se realizó una revisión preliminar del flujo documentado de alertas mediante la aplicación de tres heurísticas de usabilidad de Nielsen. La evaluación se centró en los elementos que presenta la interfaz durante la generación, recepción, seguimiento y resolución de una alerta de pánico.

| Heurística | Observación sobre la aplicación | Mejora propuesta |
|---|---|---|
| **Visibilidad del estado del sistema** | Al generar una alerta de pánico, el sistema muestra una confirmación de envío al Centro de Control y cambia el estado visual del conductor de verde a rojo activo en el panel de monitoreo. Sin embargo, en el flujo de alertas pendientes no se evidencia un contador dinámico que permita conocer inmediatamente la cantidad de alertas activas y resueltas. | Incorporar indicadores visuales en tiempo real que permitan al conductor conocer el estado de su alerta y al personal del Centro de Control visualizar el número de alertas activas, pendientes y resueltas. |
| **Correspondencia entre el sistema y el mundo real** | La alerta de pánico se representa mediante un cambio de estado visual y se asocia con la unidad y ubicación del conductor, elementos que corresponden al contexto operativo del sistema de transporte. No obstante, el estado de la alerta podría presentar información más clara sobre su situación durante el proceso de atención. | Utilizar términos y estados comprensibles para el personal operativo, como **"Pendiente"**, **"Recibida"**, **"En atención"** y **"Resuelta"**, acompañados de información como la unidad, hora y ubicación del evento. |
| **Reconocimiento antes que recuerdo** | El Centro de Control permite consultar la unidad y la ubicación asociadas a la alerta, facilitando la identificación del incidente desde la misma interfaz. Sin embargo, el usuario podría necesitar ingresar al detalle para conocer información relevante de la alerta. | Mostrar directamente en la lista de alertas la unidad, hora de generación, ubicación y estado de cada evento, permitiendo acceder al mapa y al detalle de la alerta sin necesidad de recordar información previamente consultada. |
| **Prevención de errores** | La resolución de una alerta modifica su estado. En el flujo documentado no se evidencia de manera explícita una confirmación previa al cierre de una alerta, lo que podría ocasionar que un operador la marque como resuelta accidentalmente. | Incorporar una confirmación antes de cerrar una alerta, mostrando la unidad, el tipo de evento y el estado actual. Además, permitir cancelar la acción antes de confirmar el cierre. |

La primera pregunta permite contrastar si los datos visibles son suficientes para atender un incidente. La segunda permite contrastar qué estados de envío y qué información sobre la ubicación necesita cada rol cuando la conexión es inestable. Las tres preguntas restantes exploran la priorización de alertas, el registro de su cierre y la integración de Avisum en el protocolo de operaciones.
