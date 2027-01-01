# Proyectos públicos

Catálogo de los repositorios públicos de [ReiLennux](https://github.com/ReiLennux). Para cada proyecto se indica qué hace, con qué está construido, cómo ejecutarlo o instalarlo y dónde está su documentación principal.

Actualizado: 1 de enero de 2027.

## Resumen por área

- Android y Kotlin: [ScreenLoop](#screenloop), [SwipeFotos](#swipefotos), [U_life](#u_life)
- Aplicaciones web: [corazon-de-barro](#corazon-de-barro), [ngCrud](#ngcrud), [React-Store](#react-store), [LibraryAstro](#libraryastro)
- Backend y microservicios .NET: [Bookshop](#bookshop), [Store.ms](#store-ms)
- Herramientas y soporte: [goodcopilot](#goodcopilot), [inburro](#inburro)
- Perfil de GitHub: [ReiLennux](#reilennux)

## Android y Kotlin

### ScreenLoop

Repositorio: <https://github.com/ReiLennux/ScreenLoop>

Cartelería digital local para Android TV y Android. La TV reproduce videos en bucle y actúa como servidor HTTP; un teléfono Android vinculado por PIN controla la playlist, los modos de visualización, la subida de videos y las imágenes laterales. No depende de nube, cuentas ni conexión a internet.

- Stack: Kotlin 2.2, Jetpack Compose con Material 3, Media3/ExoPlayer, Ktor CIO, OkHttp, kotlinx.serialization, Hilt, WorkManager, ZXing y GitHub Actions.
- Módulos: `shared` (modelos y protocolo), `player-tv` (reproductor y servidor) y `controller-android` (control remoto).
- Distribución: APK de depuración y release en [GitHub Releases](https://github.com/ReiLennux/ScreenLoop/releases). Requiere Android 7.0 o superior en ambos dispositivos y el puerto TCP 8765 accesible en la red local.
- Compilación: JDK 17, Android SDK con `platforms;android-37.2` y `build-tools;36.0.0`, Gradle 9.6.0. Ejecuta `gradle test` y `gradle :player-tv:assembleDebug :controller-android:assembleDebug`.
- Documentación: [README](https://github.com/ReiLennux/ScreenLoop#readme), [instalación](https://github.com/ReiLennux/ScreenLoop/blob/main/docs/instalacion-android-tv.md), [arquitectura](https://github.com/ReiLennux/ScreenLoop/blob/main/docs/arquitectura.md), [API](https://github.com/ReiLennux/ScreenLoop/blob/main/docs/api.md), [despliegue](https://github.com/ReiLennux/ScreenLoop/blob/main/docs/despliegue.md) y [solución de problemas de red](https://github.com/ReiLennux/ScreenLoop/blob/main/docs/solucion-problemas-red.md).
- Licencia: GNU AGPL v3.0.
- Estado: versión `0.1.0`, desarrollo activo con CI/CD, releases firmados opcionales y política de privacidad publicada en GitHub Pages.

### SwipeFotos

Repositorio: <https://github.com/ReiLennux/SwipeFotos>

App Android para revisar fotos, GIF y videos locales deslizando el dedo. Marcar a la izquierda añade el archivo a la lista de borrado; deslizar a la derecha lo conserva. Los archivos se eliminan solo al confirmar en la vista previa. Guarda el progreso de la revisión y no solicita permiso de internet.

- Stack: Kotlin, Jetpack Compose con Material 3 Expressive, Media3 ExoPlayer, Storage Access Framework y MediaStore.
- Distribución: APK en [GitHub Releases](https://github.com/ReiLennux/SwipeFotos/releases/latest/download/swipe-fotos.apk). Requiere Android 9 o superior.
- Compilación y pruebas: `./gradlew :app:assembleDebug`, `./gradlew :app:testDebugUnitTest`. El workflow de GitHub Actions publica el APK al crear un tag `v*`.
- Documentación: [README](https://github.com/ReiLennux/SwipeFotos#readme) con uso, permisos, comportamiento de borrado y estructura del código.
- Licencia: MIT.

### U_life

Repositorio: <https://github.com/ReiLennux/U_life>

Aplicación Android para buscar vivienda en renta. Incluye autenticación, catálogo de propiedades, publicación de rentas, chat, notificaciones y perfiles por rol. Proyecto desarrollado en equipo; Lenn Monroy participó como desarrollador y diseñador UX/UI.

- Stack: Kotlin, Jetpack Compose, Material 3, Hilt, Retrofit/OkHttp, Firebase Auth, Firestore, Cloud Messaging, DataStore con cifrado AES/GCM y WorkManager.
- Arquitectura: capas `core`, `data`, `domain` y `presentation`, casos de uso con `operator fun invoke`, navegación tipada por rol y modelos sellados para estados de red.
- Compilación: proyecto Gradle con `app/build.gradle.kts`, `compileSdk 35` y `minSdk 26`. Requiere un proyecto de Firebase y el archivo `google-services.json`; el repositorio incluye archivos de configuración de Firebase.
- Documentación: [README](https://github.com/ReiLennux/U_life#readme). El repositorio [inburro](https://github.com/ReiLennux/inburro) incluye un reporte de buenas prácticas basado en este proyecto.
- Licencia: sin licencia declarada.
- Estado: el README describe la app como en construcción y no hay enlace de descarga activo.

## Aplicaciones web

### corazon-de-barro

Repositorio: <https://github.com/ReiLennux/corazon-de-barro> · Demo: <https://corazon-de-barro.azurewebsites.net/home>

Plataforma de comercio electrónico para artesanos mexicanos. Incluye catálogo con filtros, carrito, pagos con Stripe, autenticación con JWT, paneles para artesanos y administradores, y despliegue en Azure con CI/CD. Proyecto universitario desarrollado con metodología Scrum en la Universidad Tecnológica de Tula-Tepeji.

- Stack: React 19, Vite 7, Tailwind CSS 4, Material UI, Stripe, React Router 7, Zustand, React Hook Form, Yup, Axios y GitHub Actions.
- Scripts: `npm install`, `npm run dev`, `npm run build`, `npm run preview` y `npm run lint`.
- Documentación: [README](https://github.com/ReiLennux/corazon-de-barro#readme) con características, stack, estructura, variables de entorno e instrucciones de instalación.
- Licencia: sin licencia declarada.

### ngCrud

Repositorio: <https://github.com/ReiLennux/ngCrud> · Demo: <https://ng-crud-8c4ed.web.app/>

Punto de venta e inventario en tiempo real. Permite gestionar productos, catálogos, usuarios y ventas; calcula totales, genera tickets PDF en el cliente y sube imágenes de productos a Cloudinary.

- Stack: Angular 19, TypeScript, Tailwind CSS, Firebase Auth y Firestore, Cloudinary, RxJS, jsPDF y GitHub Actions.
- Scripts: `npm install`, `npm start` (servidor de desarrollo), `npm run build` y `npm test`.
- Documentación: [README](https://github.com/ReiLennux/ngCrud#readme) con características, arquitectura de carpetas y configuración de Firebase/Cloudinary.
- Licencia: sin licencia declarada.

### React-Store

Repositorio: <https://github.com/ReiLennux/React-Store>

Frontend de tienda en React con arquitectura por features. Incluye autenticación, carrito, componentes de interfaz basados en Radix/shadcn, manejo de sesión con cookies, formularios validados y cliente HTTP.

- Stack: React 19, Vite, TypeScript, Tailwind CSS 4, Radix UI/shadcn, TanStack Query y Table, Zustand, React Router 7, Zod, Axios, js-cookie y jwt-decode.
- Scripts: `npm install`, `npm run dev`, `npm run build`, `npm run lint` y `npm run preview`.
- Documentación: [README](https://github.com/ReiLennux/React-Store#readme) con la estructura de carpetas prevista.
- Licencia: sin licencia declarada.
- Notas: el README describe la organización del proyecto; algunas carpetas de features todavía no existen en el código y el proyecto está en desarrollo.

### LibraryAstro

Repositorio: <https://github.com/ReiLennux/LibraryAstro>

Interfaz web para gestionar una biblioteca: listado y detalle de libros y autores, creación de registros y consumo de una API externa. Usa Astro con islas de Vue, Tailwind CSS y Flowbite.

- Stack: Astro 5, Vue 3, TypeScript, Tailwind CSS 4, Flowbite y adaptador de Deno para el servidor.
- Scripts: `npm install`, `npm run dev`, `npm run build`, `npm run preview`.
- Despliegue: workflow de GitHub Actions y configuración para Deno. El README menciona despliegue con `deno.dev`.
- Documentación: [README](https://github.com/ReiLennux/LibraryAstro#readme).
- Licencia: sin licencia declarada.

## Backend y microservicios .NET

### Bookshop

Repositorio: <https://github.com/ReiLennux/Bookshop>

Ejemplo de microservicios para una librería con el patrón Saga y coordinación por Redis. Separa autores, libros y un orquestador que recibe y publica eventos para completar o compensar operaciones entre servicios.

- Stack: .NET 8, ASP.NET Core, MediatR (CQRS), Entity Framework Core, PostgreSQL, StackExchange.Redis y Swagger.
- Servicios: `Bookshop.Authors`, `Bookshop.Books` y `Booksshop.SagaOrchestrator`.
- Puesta en marcha: requiere instancias de PostgreSQL y Redis configuradas en las cadenas de conexión `PostgreSQL` y `Redis` de cada servicio. Restaura y ejecuta con `dotnet restore Bookshop.sln` y `dotnet run --project <servicio>`. Los archivos `.http` incluyen ejemplos de peticiones.
- Documentación: sin README en el repositorio; la estructura sigue capas Domain, Application, Infrastructure y Presentation con migraciones de EF Core.
- Licencia: sin licencia declarada.

### Store.ms

Repositorio: <https://github.com/ReiLennux/Store.ms>

Ejemplo de tienda en línea como microservicios .NET. Incluye autenticación con Identity y JWT, catálogo de productos, pedidos con mensajería Kafka, carrito, cupones y un gateway Ocelot.

- Stack: ASP.NET Core, Entity Framework Core, SQL Server, Identity, JWT, AutoMapper, Ocelot y Kafka.
- Servicios: `API` (autenticación, puerto 5001), `Products.API`, `Order.API`, `ShoppingCart.API`, `Cupon.API`, `KnowCloud`, `Gateway` (puerto 5006) y `Web`.
- CI/CD: `.github/workflows/compilar_y_desplegar.yml` compila, prueba y publica `Products.API` con .NET 9 ante cambios en ese proyecto o ejecución manual.
- Documentación: [README](https://github.com/ReiLennux/Store.ms#readme) breve; los `.http` de cada servicio documentan endpoints de prueba.
- Licencia: MIT.

## Herramientas y soporte

### goodcopilot

Repositorio: <https://github.com/ReiLennux/goodcopilot>

Kit portable de configuración para GitHub Copilot en VS Code. Aporta instrucciones, agentes, skills, prompts, scripts de PowerShell y el runtime vendorizado de Spec Kit v1.5.1 para revisiones de seguridad, auditoría de cambios y trabajo guiado por especificaciones. Se copia en la raíz de un proyecto, en una carpeta `ARQCONF` o se instala en el perfil de Windows.

- Componentes: `.github/copilot-instructions.md`, instrucciones por patrón `applyTo`, agentes `Auditoria`, `Duda` y `Consejo`, skills de revisión y conversión a Markdown, prompts, scripts `leer_documento.ps1` y `convertir_a_md.ps1`, `.specify/` y `instalar-global.ps1`.
- Requisitos: Windows con PowerShell; no requiere Python ni conexión a red.
- Documentación: [README](https://github.com/ReiLennux/goodcopilot#readme) y [manual de uso](https://github.com/ReiLennux/goodcopilot/blob/main/.github/MANUAL_DE_USO.md).
- Licencia: sin licencia declarada.

### inburro

Repositorio: <https://github.com/ReiLennux/inburro>

Repositorio de apoyo para dependencias .NET y documentación técnica. Almacena manifiestos y paquetes NuGet descargados para restauración offline, junto con reportes de auditoría y guías de trabajo.

- Contenido: manifiestos en `dependabot/manifests/`, paquetes `.nupkg` en `dependabot/packages/`, el comparador HTML `check.html` para contrastar configuraciones OSB entre PROD y QA, la guía `osb.md` sobre archivos de Oracle Service Bus y el reporte `reporte-buenas-practicas-u-life.md` con patrones reutilizables de arquitectura Android.
- Uso: los manifiestos documentan versiones y dependencias transitivas; los paquetes permiten restaurar proyectos .NET sin acceso a NuGet en entornos restringidos. Los documentos HTML y Markdown se abren directamente en el navegador o editor.
- Documentación: [README](https://github.com/ReiLennux/inburro#readme) mínimo; el detalle está en los archivos del repositorio.
- Licencia: sin licencia declarada.

## Perfil de GitHub

### ReiLennux

Repositorio: <https://github.com/ReiLennux/ReiLennux>

Repositorio de configuración del perfil de GitHub. Su `README.md` se muestra en la página principal del usuario y presenta estadísticas, tecnologías, temas de aprendizaje y contacto. Este catálogo de proyectos se mantiene aquí y se enlaza desde el perfil.

- Licencia: sin licencia declarada.
