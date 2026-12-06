# AprendeAndroid2

Repositorio de apuntes del módulo **Programación Multimedia y Dispositivos Móviles** (2º DAM).

## UT02 · Aplicaciones Android. Interfaz de usuario

### Objetivos de aprendizaje

1. Crear aplicaciones móviles con diferentes diseños y elementos de interfaz.
2. Enlazar la interfaz con la lógica de la aplicación.
3. Utilizar clases para el modelado de alertas y notificaciones.
4. Crear aplicaciones con varias actividades que se comuniquen entre ellas.
5. Crear aplicaciones con listas dinámicas.

### Índice de contenidos

| Punto | Contenido | Apuntes |
|------|-----------|---------|
| **1** | **Diseñando interfaces de usuario en Android** | |
| 1.1 | El editor de Layouts de Android Studio | [01-1-editor-de-layouts.md](UT02/01-1-editor-de-layouts.md) |
| 1.2 | Diseño de Layouts | [01-2-diseno-de-layouts.md](UT02/01-2-diseno-de-layouts.md) |
| 1.3 | Elementos de la interfaz | [01-3-elementos-de-la-interfaz.md](UT02/01-3-elementos-de-la-interfaz.md) |
| **2** | **View Binding: Vinculación de vistas** | |
| 2.1 | Qué es View Binding | [02-1-que-es-view-binding.md](UT02/02-1-que-es-view-binding.md) |
| 2.2 | Activación de View Binding | [02-2-activacion-view-binding.md](UT02/02-2-activacion-view-binding.md) |
| 2.3 | Uso de View Binding | [02-3-uso-view-binding.md](UT02/02-3-uso-view-binding.md) |
| **3** | **Notificaciones y diálogos** | |
| 3.1 | Toasts | [03-1-toasts.md](UT02/03-1-toasts.md) |
| 3.2 | Snackbars | [03-2-snackbars.md](UT02/03-2-snackbars.md) |
| 3.3 | Notificaciones: canal de notificaciones · crear y mostrar notificaciones | [03-3-notificaciones.md](UT02/03-3-notificaciones.md) |
| 3.4 | Diálogos: diálogos con DialogFragment · diálogos y callbacks | [03-4-dialogos.md](UT02/03-4-dialogos.md) |
| **4** | **Navegación entre actividades: Intents y Menús** | |
| 4.1 | ¿Cómo definimos un menú? | [04-1-definir-menu.md](UT02/04-1-definir-menu.md) |
| 4.2 | Añadiendo un menú a una actividad · gestionando los clics en el menú | [04-2-menu-en-actividad.md](UT02/04-2-menu-en-actividad.md) |
| 4.3 | Uso de menús comunes a varias actividades · Intents y mejoras en el menú | [04-3-menus-comunes-intents.md](UT02/04-3-menus-comunes-intents.md) |
| 4.4 | Mejorando el comportamiento de las Intents · menús contextuales | [04-4-intents-y-menus-contextuales.md](UT02/04-4-intents-y-menus-contextuales.md) |
| **5** | **El componente RecyclerView** | |
| 5.1 | Listas con RecyclerView | [05-1-listas-recyclerview.md](UT02/05-1-listas-recyclerview.md) |
| 5.2 | Elementos para crear un RecyclerView | [05-2-elementos-recyclerview.md](UT02/05-2-elementos-recyclerview.md) |
| 5.3 | Creación del adaptador: la clase ViewHolder · la clase Adapter · creación del RecyclerView | [05-3-creacion-adaptador.md](UT02/05-3-creacion-adaptador.md) |
| 5.4 | Gestión de eventos en el RecyclerView · mediante callbacks | [05-4-eventos-recyclerview.md](UT02/05-4-eventos-recyclerview.md) |

### Estructura del repositorio

```
AprendeAndroid2/
├── README.md
└── UT02/
    ├── 01-1-editor-de-layouts.md
    ├── 01-2-diseno-de-layouts.md
    ├── 01-3-elementos-de-la-interfaz.md
    ├── 02-1-que-es-view-binding.md
    ├── 02-2-activacion-view-binding.md
    ├── 02-3-uso-view-binding.md
    ├── 03-1-toasts.md
    ├── 03-2-snackbars.md
    ├── 03-3-notificaciones.md
    ├── 03-4-dialogos.md
    ├── 04-1-definir-menu.md
    ├── 04-2-menu-en-actividad.md
    ├── 04-3-menus-comunes-intents.md
    ├── 04-4-intents-y-menus-contextuales.md
    ├── 05-1-listas-recyclerview.md
    ├── 05-2-elementos-recyclerview.md
    ├── 05-3-creacion-adaptador.md
    ├── 05-4-eventos-recyclerview.md
    └── img/
        ├── editor-layout-android-studio.png
        ├── recyclerview-componentes.jpg
        ├── recyclerview-metodos-adaptador.jpg
        └── recyclerview-reciclado.jpg
```

> **Requisitos:** Android Studio (versión estable actual), Kotlin y el sistema de vistas basado en **XML** (no Jetpack Compose).

---

## 🔗 Enlaces web · UT02

En esta sección encontrarás aquellos enlaces de interés necesarios para ampliar e investigar los contenidos de la unidad.

### 1. Diseñando interfaces de usuario en Android

- **Página oficial Desarrolladores de Android. Cómo desarrollar una UI con views (editor de diseño).** (developer.android.com)
  https://developer.android.com/studio/views/layout-editor?hl=es-419
- **Página oficial Desarrolladores de Android. Diseños en Views.** (developer.android.com)
  https://developer.android.com/guide/topics/ui/declaring-layout?hl=es-419
- **Página oficial Desarrolladores de Android. Cómo compilar una IU responsiva con ConstraintLayout.** (developer.android.com)
  https://developer.android.com/training/constraint-layout?hl=es-419
- **Página oficial Desarrolladores de Android. Diseño responsivo/adaptable con vistas.** (developer.android.com)
  https://developer.android.com/develop/ui/views/layout/responsive-adaptive-design-with-views?hl=es-419
- **Página oficial Desarrolladores de Android. Descripción general de los eventos de entrada.** (developer.android.com)
  https://developer.android.com/guide/topics/ui/ui-events?hl=es-419
- **Página oficial Desarrolladores de Android. Cómo agregar spinners a tu app.** (developer.android.com)
  https://developer.android.com/guide/topics/ui/controls/spinner?hl=es-419
- **Página oficial Desarrolladores de Android. Estilos y temas.** (developer.android.com)
  https://developer.android.com/guide/topics/ui/themes?hl=es-419
- **Página oficial Desarrolladores de Android. Cómo hacer que las apps sean más accesibles.** (developer.android.com)
  https://developer.android.com/guide/topics/ui/accessibility/apps?hl=es-419
- **Material Design. Primeros pasos con Material Components para Android** (en inglés). (material.io)
  https://material.io/develop/android/docs/getting-started

### 2. View Binding: Vinculación de vistas

- **Página oficial Desarrolladores de Android. Vinculación de vistas.** (developer.android.com)
  https://developer.android.com/topic/libraries/view-binding?hl=es-419
- **Página oficial Desarrolladores de Android. Cómo migrar de Kotlin synthetics a la vinculación de vistas de Jetpack.** (developer.android.com)
  https://developer.android.com/topic/libraries/view-binding/migration?hl=es-419
- **Página oficial Desarrolladores de Android. Biblioteca de vinculación de datos (Data Binding).** (developer.android.com)
  https://developer.android.com/topic/libraries/data-binding?hl=es-419

### 3. Notificaciones y diálogos

- **Página oficial Desarrolladores de Android. Descripción general de los avisos (Toast).** (developer.android.com)
  https://developer.android.com/guide/topics/ui/notifiers/toasts?hl=es-419
- **Página oficial Desarrolladores de Android. Cómo crear y mostrar un mensaje emergente (Snackbar).** (developer.android.com)
  https://developer.android.com/develop/ui/views/notifications/snackbar/showing?hl=es-419
- **Página oficial Desarrolladores de Android. Creación de notificaciones.** (developer.android.com)
  https://developer.android.com/develop/ui/views/notifications/build-notification?hl=es-419
- **Página oficial Desarrolladores de Android. Cómo crear y administrar canales de notificaciones.** (developer.android.com)
  https://developer.android.com/develop/ui/views/notifications/channels?hl=es-419
- **Página oficial Desarrolladores de Android. Permiso de tiempo de ejecución para notificaciones.** (developer.android.com)
  https://developer.android.com/develop/ui/views/notifications/notification-permission?hl=es-419
- **Página oficial Desarrolladores de Android. Diálogos.** (developer.android.com)
  https://developer.android.com/develop/ui/views/components/dialogs?hl=es-419
- **Página oficial Desarrolladores de Android. Cómo comunicarse con fragmentos (Fragment Result API).** (developer.android.com)
  https://developer.android.com/guide/fragments/communicate?hl=es-419

### 4. Navegación entre actividades: Intents y Menús

- **Página oficial Desarrolladores de Android. Cómo agregar menús.** (developer.android.com)
  https://developer.android.com/guide/topics/ui/menus?hl=es-419
- **Página oficial Desarrolladores de Android. Recurso de menú.** (developer.android.com)
  https://developer.android.com/guide/topics/resources/menu-resource?hl=es-419
- **Página oficial Desarrolladores de Android. Cómo agregar y administrar acciones (barra de la app).** (developer.android.com)
  https://developer.android.com/training/appbar/actions?hl=es-419
- **Página oficial Desarrolladores de Android. Intents y filtros de intents.** (developer.android.com)
  https://developer.android.com/guide/components/intents-filters?hl=es-419
- **Página oficial Desarrolladores de Android. Intents comunes.** (developer.android.com)
  https://developer.android.com/guide/components/intents-common?hl=es-419
- **Página oficial Desarrolladores de Android. Tareas y la pila de actividades.** (developer.android.com)
  https://developer.android.com/guide/components/activities/tasks-and-back-stack?hl=es-419
- **Página oficial Desarrolladores de Android. Cómo obtener el resultado de una actividad.** (developer.android.com)
  https://developer.android.com/training/basics/intents/result?hl=es-419

### 5. El componente RecyclerView

- **Página oficial Desarrolladores de Android. Cómo crear listas dinámicas con RecyclerView.** (developer.android.com)
  https://developer.android.com/develop/ui/views/layout/recyclerview?hl=es-419
- **Página oficial Desarrolladores de Android. Referencia de RecyclerView.Adapter** (en inglés). (developer.android.com)
  https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView.Adapter
- **Página oficial Desarrolladores de Android. ListAdapter y DiffUtil** (en inglés), para ir más allá. (developer.android.com)
  https://developer.android.com/reference/androidx/recyclerview/widget/ListAdapter
- **Kotlin. Funciones de orden superior y lambdas** (en inglés). (kotlinlang.org)
  https://kotlinlang.org/docs/lambdas.html

> 💡 Si alguna página no está disponible en español, cambia `?hl=es-419` por `?hl=es` o elimínalo para ver la versión original en inglés, que suele estar más actualizada.

---

## UT03 · Desarrollo de aplicaciones para dispositivos móviles. Persistencia, sensores

### Objetivos de aprendizaje

1. Utilizar fragmentos en el desarrollo de interfaces de usuario.
2. Conocer los componentes de la arquitectura de Android y aplicar el modelo MVVM a los diseños.
3. Ofrecer persistencia a las aplicaciones mediante el componente de arquitectura Room.
4. Acceder a los recursos del sistema gestionando los permisos de forma adecuada.

### Índice de contenidos

| Punto | Contenido | Apuntes |
|------|-----------|---------|
| **1** | **La plantilla Basic Activity** | |
| 1.1 | La plantilla de actividad básica: organización de la Basic Activity · la actividad principal | [01-1-plantilla-actividad-basica.md](UT03/01-1-plantilla-actividad-basica.md) |
| 1.2 | Navegación: fragmentos · navegación y fragmentos en la plantilla Basic Activity · el grafo de navegación | [01-2-navegacion.md](UT03/01-2-navegacion.md) |
| **2** | **Componentes de la arquitectura Android y MVVM** | |
| 2.1 | Componentes de la arquitectura Android: principios de la arquitectura de aplicaciones Android · componentes de la arquitectura (Lifecycle, LiveData, ViewModel) | [02-1-componentes-arquitectura.md](UT03/02-1-componentes-arquitectura.md) |
| 2.2 | El modelo MVVM: ejemplo completo MisTareas · el patrón observable. Implementación de los LiveData | [02-2-modelo-mvvm.md](UT03/02-2-modelo-mvvm.md) |
| **3** | **El componente Room** | |
| 3.1 | SQLite y Room: opciones de persistencia · SQLite · Room y sus componentes · configuración con KSP | [03-1-sqlite-y-room.md](UT03/03-1-sqlite-y-room.md) |
| 3.2 | Entidades: claves primarias · columnas · tipos y convertidores · relaciones | [03-2-entidades.md](UT03/03-2-entidades.md) |
| 3.3 | Objetos de acceso a datos (DAO): métodos de conveniencia · consultas · tipos de retorno | [03-3-dao.md](UT03/03-3-dao.md) |
| 3.4 | Creación de la base de datos: Singleton · acceso a la base de datos · Database Inspector · migraciones | [03-4-creacion-base-datos.md](UT03/03-4-creacion-base-datos.md) |
| 3.5 | Corrutinas: scope (CoroutineScope) · builders · dispatchers y withContext | [03-5-corrutinas.md](UT03/03-5-corrutinas.md) |
| 3.6 | Acceso asíncrono a la base de datos: MisTareas con Room | [03-6-acceso-asincrono.md](UT03/03-6-acceso-asincrono.md) |
| **4** | **Acceso a recursos del sistema** | |
| 4.1 | Intents a actividades con valor de retorno: registro de callbacks para obtener resultados | [04-1-intents-con-resultado.md](UT03/04-1-intents-con-resultado.md) |
| 4.2 | Intents de uso común: accediendo a los ficheros del dispositivo | [04-2-intents-comunes.md](UT03/04-2-intents-comunes.md) |
| 4.3 | Obteniendo una imagen de la cámara: preparando un proveedor de almacenamiento · obteniendo permisos para hacer fotos · usando la cámara | [04-3-imagen-camara.md](UT03/04-3-imagen-camara.md) |

### Estructura del repositorio

```
AprendeAndroid2/
├── README.md
├── UT02/
│   └── ...
└── UT03/
    ├── 01-1-plantilla-actividad-basica.md
    ├── 01-2-navegacion.md
    ├── 02-1-componentes-arquitectura.md
    ├── 02-2-modelo-mvvm.md
    ├── 03-1-sqlite-y-room.md
    ├── 03-2-entidades.md
    ├── 03-3-dao.md
    ├── 03-4-creacion-base-datos.md
    ├── 03-5-corrutinas.md
    ├── 03-6-acceso-asincrono.md
    ├── 04-1-intents-con-resultado.md
    ├── 04-2-intents-comunes.md
    ├── 04-3-imagen-camara.md
    ├── soluciones/
    │   └── (soluciones de las autoevaluaciones de cada apartado)
    └── img/
        ├── basic-activity-estructura.jpg
        ├── basic-activity-ficheros.jpg
        ├── grafo-navegacion.jpg
        ├── mvvm-componentes.jpg
        └── room-arquitectura.jpg
```

> **Requisitos:** Android Studio (versión estable actual), Kotlin y el sistema de vistas basado en **XML** (no Jetpack Compose). Los proyectos de esta unidad parten de la plantilla **Basic Views Activity**.

---

## 🔗 Enlaces web · UT03

En esta sección encontrarás aquellos enlaces de interés necesarios para ampliar e investigar los contenidos de la unidad.

### 1. La plantilla Basic Activity

- **Navigation.** Documentación sobre el componente Navigation. (developer.android.com)
  https://developer.android.com/guide/navigation?hl=es-419
- **Cómo comenzar a usar el componente Navigation.** Guía sobre el uso de este componente. (developer.android.com)
  https://developer.android.com/guide/navigation/get-started?hl=es-419
- **Cómo configurar la barra de la app.** Documentación sobre la configuración de la barra de la aplicación. (developer.android.com)
  https://developer.android.com/develop/ui/views/components/appbar/setting-up?hl=es-419
- **AppBarConfiguration.** Documentación oficial de Android sobre este componente (en inglés). (developer.android.com)
  https://developer.android.com/reference/androidx/navigation/ui/AppBarConfiguration
- **NavigationUI.** Referencia en la documentación de Android sobre el componente NavigationUI (en inglés). (developer.android.com)
  https://developer.android.com/reference/androidx/navigation/ui/NavigationUI
- **Cómo actualizar los componentes de IU con NavigationUI.** Guía sobre la actualización de componentes de la interfaz con el componente NavigationUI. (developer.android.com)
  https://developer.android.com/guide/navigation/integrations/ui?hl=es
- **Fragmentos.** Documentación oficial sobre fragmentos y ciclo de vida. (developer.android.com)
  https://developer.android.com/guide/fragments?hl=es-419
- **Cómo pasar datos entre destinos.** Documentación oficial acerca del paso de argumentos entre diferentes fragmentos. (developer.android.com)
  https://developer.android.com/guide/navigation/use-graph/pass-data?hl=es-419

### 2. Componentes de la arquitectura Android y MVVM

- **Guía de arquitectura de apps.** Documentación sobre las prácticas y la arquitectura recomendada para aplicaciones Android. (developer.android.com)
  https://developer.android.com/topic/architecture?hl=es-419
- **Cómo controlar ciclos de vida con componentes optimizados para ciclos de vida.** Documentación sobre el componente de arquitectura de Android Lifecycle. (developer.android.com)
  https://developer.android.com/topic/libraries/architecture/lifecycle?hl=es-419
- **LiveData.** Documentación de Android sobre el componente de arquitectura LiveData. (developer.android.com)
  https://developer.android.com/topic/libraries/architecture/livedata?hl=es-419
- **ViewModel.** Documentación de Android sobre el componente de arquitectura ViewModel. (developer.android.com)
  https://developer.android.com/topic/libraries/architecture/viewmodel?hl=es-419
- **Cómo almacenar datos en ViewModel.** Interesante Codelab de Google para profundizar en el almacenamiento y la recuperación de datos en un ViewModel. (developer.android.com)
  https://developer.android.com/codelabs/basic-android-kotlin-training-viewmodel?hl=es-419#0
- **SAM Conversions.** Documentación oficial de Kotlin acerca de las conversiones SAM (en inglés). (kotlinlang.org)
  https://kotlinlang.org/docs/java-interop.html#sam-conversions

### 3. El componente Room

- **Biblioteca de persistencia Room.** Documentación de Android sobre el componente de arquitectura Room. (developer.android.com)
  https://developer.android.com/training/data-storage/room?hl=es-419
- **Cómo definir datos con entidades Room.** Documentación oficial sobre la definición de entidades en Room. (developer.android.com)
  https://developer.android.com/training/data-storage/room/defining-data?hl=es-419
- **Cómo acceder a los datos con DAO de Room.** Documentación oficial de Android sobre los DAO. (developer.android.com)
  https://developer.android.com/training/data-storage/room/accessing-data?hl=es-419#kotlin
- **Cómo migrar bases de datos de Room.** Documentación oficial de Android sobre la migración entre dos versiones de la base de datos de Room. (developer.android.com)
  https://developer.android.com/training/data-storage/room/migrating-db-versions?hl=es-419
- **Corrutinas de Kotlin en Android.** Documentación oficial de Android acerca de las corrutinas. (developer.android.com)
  https://developer.android.com/kotlin/coroutines?hl=es-419
- **Coroutines Basics.** Documentación oficial de Kotlin acerca de las corrutinas (en inglés). (kotlinlang.org)
  https://kotlinlang.org/docs/coroutines-basics.html
- **Cómo depurar tu base de datos con el Inspector de bases de datos.** Documentación sobre depuración de la base de datos mediante el inspector de aplicaciones de Android Studio. (developer.android.com)
  https://developer.android.com/studio/inspect/database?hl=es-419

### 4. Acceso a recursos del sistema

- **Intents comunes.** Documentación sobre Intents de uso general en Android. (developer.android.com)
  https://developer.android.com/guide/components/intents-common?hl=es-419
- **Cómo obtener resultados de una actividad.** Guía de la documentación oficial de Android sobre obtención de resultados de una actividad. (developer.android.com)
  https://developer.android.com/training/basics/intents/result?hl=es-419
- **Cómo acceder a documentos y otros archivos desde el almacenamiento compartido.** Guía oficial de Android sobre el acceso a documentos mediante proveedores de contenidos. (developer.android.com)
  https://developer.android.com/training/data-storage/shared/documents-files?hl=es-419
- **Descripción general del almacenamiento de archivos y datos.** Guía de la documentación oficial de desarrolladores de Android sobre el almacenamiento de información en el dispositivo. (developer.android.com)
  https://developer.android.com/training/data-storage?hl=es-419
- **Selector de fotos.** Cómo elegir imágenes y vídeos sin permisos con el selector de fotos del sistema. (developer.android.com)
  https://developer.android.com/training/data-storage/shared/photopicker?hl=es-419
- **Cómo solicitar permisos de la app.** Flujo recomendado para pedir permisos en tiempo de ejecución. (developer.android.com)
  https://developer.android.com/training/permissions/requesting?hl=es-419

> 💡 Si alguna página no está disponible en español, cambia `?hl=es-419` por `?hl=es` o elimínalo para ver la versión original en inglés, que suele estar más actualizada.
