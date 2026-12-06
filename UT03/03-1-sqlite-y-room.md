# 3.1 SQLite y Room

> **Unidad 3 · Desarrollo de aplicaciones para dispositivos móviles. Persistencia, sensores**
> Módulo: Programación multimedia y dispositivos móviles (2º DAM)

## Objetivos

Al terminar este apartado deberías ser capaz de:

- Enumerar las opciones de persistencia de datos que ofrece Android y elegir la más adecuada para cada caso.
- Describir las características de SQLite, la base de datos integrada en Android.
- Explicar qué aporta Room frente al acceso directo a SQLite con `SQLiteOpenHelper` y cursores.
- Identificar los tres componentes de Room (entidad, DAO y base de datos) y su lugar en la arquitectura MVVM.
- Añadir Room a un proyecto Android con KSP.

---

En el punto anterior presentamos los **componentes de la arquitectura de Android** que Google propuso en 2017: **Lifecycle**, **LiveData**, **ViewModel** y **Room**. Ya hemos trabajado con los tres primeros, y terminamos MisTareas con un problema pendiente: **al cerrar la app, las tareas desaparecen**, porque el repositorio las guardaba en memoria.

Ahora abordamos **Room**, la opción que recomienda Google para dar **persistencia** a los datos de nuestras apps usando la base de datos **SQLite** integrada en Android.

---

## 1. Opciones de persistencia en Android

Android ha ofrecido siempre un amplio abanico de posibilidades para que los datos sobrevivan al cierre de la app:

| Opción | Para qué sirve | Ejemplo de uso |
|--------|----------------|----------------|
| **SharedPreferences** (hoy también **DataStore**) | Pocos datos sencillos, en pares clave-valor. | Configuración de la app, el modo oscuro, el último nivel de un juego. |
| **Ficheros de texto** | Mayor cantidad de datos, en el almacenamiento interno o externo. | Un registro (*log*), un texto exportado. |
| **Ficheros XML o JSON** | Datos estructurados. | Importar o exportar datos, copias de seguridad. |
| **Proveedores de contenidos** | Acceder a datos de **otras** apps o compartir los nuestros. | Los contactos, el calendario, la galería de imágenes (punto 4). |
| **Bases de datos** | Grandes cantidades de datos **estructurados** que hay que consultar, filtrar y relacionar. | Tareas, productos, mensajes, una biblioteca. **SQLite** es la base de datos integrada en Android. |
| **En la nube** | Datos compartidos entre dispositivos o usuarios. | Firebase, MongoDB Atlas, un servidor propio. |

> ✅ **Regla práctica:** si los datos son una **colección de registros** del mismo tipo que hay que listar, buscar o modificar, lo adecuado es una **base de datos**. Si son unos pocos ajustes sueltos, `SharedPreferences` o `DataStore`.

En este punto nos centramos en la persistencia sobre **SQLite** mediante la biblioteca **Room**.

---

## 2. SQLite

**SQLite** es un sistema gestor de bases de datos relacionales muy ligero, de código abierto, que viene **integrado en Android** (y en iOS, en los navegadores, en muchas aplicaciones de escritorio…). Sus características principales:

- **No necesita servidor**: la base de datos completa es **un único fichero** dentro de la app, en `/data/data/<paquete>/databases/`.
- **No requiere configuración ni instalación**: ya está en el dispositivo.
- Usa **SQL estándar** (`CREATE TABLE`, `SELECT`, `INSERT`, `UPDATE`, `DELETE`…), con algunas particularidades.
- Tiene **pocos tipos de datos**: `INTEGER`, `REAL`, `TEXT`, `BLOB` y `NULL`. No hay tipo booleano ni de fecha: un `Boolean` se guarda como `INTEGER` (0 o 1) y una fecha, como número o como texto.
- La base de datos es **privada de la app**: ninguna otra app puede acceder a ella.

### 2.1 Cómo se trabajaba antes de Room

Antes de Room, se accedía a SQLite directamente con la clase `SQLiteOpenHelper` y se recorrían los resultados con un `Cursor`. Te resultará familiar si recuerdas **JDBC** de primero (`ResultSet`):

```kotlin
// Crear la base de datos: el SQL va en una cadena de texto
class TareasDbHelper(context: Context) :
    SQLiteOpenHelper(context, "tareas.db", null, 1) {

    override fun onCreate(db: SQLiteDatabase) {
        db.execSQL(
            "CREATE TABLE tareas (" +
            "id INTEGER PRIMARY KEY AUTOINCREMENT, " +
            "titulo TEXT NOT NULL, " +
            "hecha INTEGER NOT NULL DEFAULT 0)"
        )
    }

    override fun onUpgrade(db: SQLiteDatabase, versionAntigua: Int, versionNueva: Int) {
        // Migrar la base de datos a mano...
    }
}

// Leer las tareas: recorrer el cursor y construir los objetos a mano
fun obtenerTareas(db: SQLiteDatabase): List<Tarea> {
    val lista = mutableListOf<Tarea>()
    val cursor = db.rawQuery("SELECT id, titulo, hecha FROM tareas", null)
    while (cursor.moveToNext()) {
        lista.add(
            Tarea(
                id = cursor.getInt(0),
                titulo = cursor.getString(1),
                hecha = cursor.getInt(2) == 1
            )
        )
    }
    cursor.close()
    return lista
}
```

Funciona, pero tiene muchos inconvenientes:

- **Mucho código repetitivo** (*boilerplate*): cada consulta exige recorrer un cursor y convertir cada fila en un objeto.
- **El SQL no se comprueba al compilar**: un error en el nombre de una columna (`"titlo"`) solo se descubre **al ejecutar**, cuando la app se cierra.
- **Las migraciones** entre versiones de la base de datos se hacen a mano.
- Nada impide hacer consultas en el **hilo principal**, lo que bloquea la interfaz.
- No se integra con `LiveData` ni con el resto de componentes de arquitectura.

---

## 3. Room

**Room** es una biblioteca de Jetpack que proporciona una **capa de abstracción sobre SQLite**. Seguimos teniendo una base de datos SQLite, pero no trabajamos con ella directamente: describimos las tablas y las consultas con **clases y anotaciones de Kotlin**, y Room **genera automáticamente** todo el código de acceso.

La misma lectura de tareas con Room:

```kotlin
@Query("SELECT * FROM tareas")
fun obtenerTodas(): LiveData<List<Tarea>>
```

Dos líneas. Y además:

| Ventaja | Qué significa |
|---------|---------------|
| **Comprobación del SQL al compilar** | Si escribes mal una tabla o una columna, el proyecto **no compila** y Android Studio te indica el error. |
| **Sin código repetitivo** | Room convierte automáticamente las filas en objetos y los objetos en filas. |
| **Integración con LiveData y corrutinas** | Una consulta puede devolver un `LiveData` que se actualiza solo cuando cambian los datos; las escrituras pueden ser funciones `suspend`. |
| **Seguridad con los hilos** | Room **no permite** consultar la base de datos desde el hilo principal (salvo que se lo pidamos explícitamente). |
| **Migraciones asistidas** | Facilita la actualización de la base de datos cuando cambia su estructura. |

Room es, por tanto, un **ORM** (*Object Relational Mapping*, mapeo objeto-relacional): una herramienta que traduce entre los **objetos** de nuestro programa y las **tablas** de una base de datos relacional. Antes de que Google publicara sus componentes de arquitectura, lo habitual era trabajar directamente con SQLite o usar ORM de terceros como *SugarORM* o *ActiveAndroid*; desde entonces, la recomendación oficial es **Room**.

Room trabaja con **anotaciones** (`@Entity`, `@Dao`, `@Query`…) que, **al compilar**, se convierten en el código de acceso a la base de datos. Por eso necesita una herramienta que genere código, que configuraremos en la sección 4.

### 3.1 Los tres componentes de Room

```mermaid
flowchart TB
    APP["Repositorio / resto de la app"] -- "obtiene los DAO" --> DB["@Database<br/>Base de datos"]
    APP -- "consulta y modifica" --> DAO["@Dao<br/>Objeto de acceso a datos"]
    DB -- "proporciona" --> DAO
    DAO -- "devuelve / recibe" --> E["@Entity<br/>Entidades (objetos)"]
    DAO <--> SQL[(SQLite)]
```

| Componente | Anotación | Qué es | Equivale en SQL a… | Apartado |
|------------|-----------|--------|--------------------|----------|
| **Entidad** | `@Entity` | Una clase de datos que representa una **tabla**. Cada objeto es una **fila**. | `CREATE TABLE` | 3.2 |
| **DAO** | `@Dao` | Una interfaz con los métodos para **consultar y modificar** los datos. | `SELECT`, `INSERT`, `UPDATE`, `DELETE` | 3.3 |
| **Base de datos** | `@Database` | La clase que **reúne** las entidades y los DAO, y es el punto de acceso a la base de datos. | La base de datos en sí | 3.4 |

### 3.2 Room en la arquitectura MVVM

Room ocupa la parte más baja de la **capa de datos**, justo debajo del **repositorio**:

![Arquitectura MVVM con Room: la interfaz, el ViewModel, el repositorio y, dentro de RoomDatabase, las entidades, el DAO y SQLite](img/room-arquitectura.jpg)

Es el mismo esquema que vimos en el apartado 2.2, pero ahora vemos qué hay dentro de la caja de datos:

- El **repositorio** ya no guarda una lista en memoria: pide los datos al **DAO**.
- El **DAO** traduce cada llamada a una consulta **SQLite** y devuelve **entidades**.
- Todo ello vive dentro de la **`RoomDatabase`**.

Como el ViewModel solo habla con el repositorio, **ni el ViewModel ni la vista tendrán que cambiar** cuando pasemos MisTareas a Room. Es la ventaja de separar en capas que anunciamos en el punto 2.

---

## 4. Añadir Room a un proyecto

Room necesita **generar código** a partir de nuestras anotaciones durante la compilación. De eso se encarga un **procesador de anotaciones**. El recomendado hoy es **KSP** (*Kotlin Symbol Processing*), que sustituye a la antigua herramienta `kapt`, más lenta.

### 4.1 Catálogo de versiones

En `gradle/libs.versions.toml`:

```toml
[versions]
room = "X.Y.Z"   # versión estable actual de androidx.room
ksp = "X.Y.Z"    # versión de KSP compatible con la de Kotlin de tu proyecto

[libraries]
androidx-room-runtime = { group = "androidx.room", name = "room-runtime", version.ref = "room" }
androidx-room-ktx = { group = "androidx.room", name = "room-ktx", version.ref = "room" }
androidx-room-compiler = { group = "androidx.room", name = "room-compiler", version.ref = "room" }

[plugins]
ksp = { id = "com.google.devtools.ksp", version.ref = "ksp" }
```

### 4.2 Fichero `build.gradle.kts` del proyecto (raíz)

```kotlin
plugins {
    // ... los que ya hay
    alias(libs.plugins.ksp) apply false
}
```

### 4.3 Fichero `build.gradle.kts` del módulo `app`

```kotlin
plugins {
    // ... los que ya hay
    alias(libs.plugins.ksp)
}

dependencies {
    implementation(libs.androidx.room.runtime)   // Room
    implementation(libs.androidx.room.ktx)       // Soporte de corrutinas
    ksp(libs.androidx.room.compiler)             // Generador de código
    // ...
}
```

Pulsa **Sync Now**. Fíjate en que el compilador de Room no se añade con `implementation`, sino con **`ksp`**: no forma parte de la app, solo se usa al compilar.

> 💡 **Versiones.** Sustituye `X.Y.Z` por las versiones estables actuales (página de *versiones de Jetpack* para Room y repositorio de KSP en GitHub). La versión de KSP debe ser **compatible con la de Kotlin** del proyecto: si no lo es, Gradle mostrará un error al sincronizar indicando qué versión necesitas.

> 📝 En tutoriales antiguos verás `kapt("androidx.room:room-compiler:...")` y el plugin `kotlin-kapt`. Es la forma antigua; hoy se usa KSP.

---

## 5. Practica

A lo largo de este punto, además de seguir el ejemplo de **MisTareas** en los apuntes, construirás tu propio proyecto: **MiBiblioteca**, una app para registrar los libros que tienes, quieres leer o has leído.

1. Crea el proyecto **MiBiblioteca** con la plantilla *Basic Views Activity*.
2. Añade las dependencias de ViewModel y LiveData (apartado 2.1) y las de Room con KSP (apartado 4 de este documento). Sincroniza y comprueba que el proyecto compila.
3. Piensa qué datos quieres guardar de cada libro (título, autor, año, si lo has leído, una valoración…) y escribe en papel el `CREATE TABLE` que usarías en SQL. Lo convertirás en una entidad en el apartado 3.2.
4. Para cada uno de estos casos, indica qué opción de persistencia usarías y por qué: (a) el idioma elegido por el usuario; (b) el historial de 5000 mensajes de un chat; (c) la lista de contactos del teléfono; (d) el progreso de un juego que el usuario quiere continuar en la tableta; (e) un informe que el usuario quiere enviar por correo.
5. Busca en el código fuente de un proyecto tuyo de primero con JDBC un método que lea datos con un `ResultSet` y compáralo con el `Cursor` de este apartado. ¿Qué tienen en común?

---

## 6. Autoevaluación

1. Cita cuatro opciones de persistencia de datos en Android e indica un uso adecuado para cada una.
2. ¿Dónde se guarda físicamente una base de datos SQLite de una app? ¿Puede acceder a ella otra app?
3. ¿Qué tipos de datos tiene SQLite? ¿Cómo se guarda un valor booleano?
4. Indica tres inconvenientes de acceder a SQLite directamente con `SQLiteOpenHelper` y `Cursor`.
5. ¿Qué significa que Room comprueba el SQL "al compilar"? ¿Por qué es una ventaja?
6. Relaciona cada componente de Room con su anotación y con su equivalente en SQL: entidad, DAO, base de datos.
7. ¿Qué es KSP y por qué el compilador de Room se añade con `ksp(...)` y no con `implementation(...)`?
8. Cuando pasemos MisTareas a Room, ¿qué capas de la app tendrán que cambiar y cuáles no? ¿Por qué?

---

## 📚 Para saber más (documentación oficial)

- [Descripción general del almacenamiento de archivos y datos](https://developer.android.com/training/data-storage?hl=es-419) · Todas las opciones de almacenamiento de Android y cuándo usar cada una.
- [Biblioteca de persistencia Room](https://developer.android.com/training/data-storage/room?hl=es-419) · Introducción a Room, configuración y sus tres componentes.

---

⬅️ [2.2 El modelo MVVM](02-2-modelo-mvvm.md) · 🏠 [Índice](../README.md) · ➡️ [3.2 Entidades](03-2-entidades.md)
