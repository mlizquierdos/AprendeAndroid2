# 3.4 Creación de la base de datos

> **Unidad 3 · Desarrollo de aplicaciones para dispositivos móviles. Persistencia, sensores**
> Módulo: Programación multimedia y dispositivos móviles (2º DAM)

## Objetivos

Al terminar este apartado deberías ser capaz de:

- Definir la clase de base de datos de Room con `@Database`, sus entidades y sus DAO.
- Crear una única instancia de la base de datos con el patrón Singleton.
- Dar acceso a la base de datos a toda la app mediante una clase `Application`.
- Explicar por qué Room no permite acceder a la base de datos desde el hilo principal.
- Inspeccionar el contenido de la base de datos con el Inspector de bases de datos de Android Studio.
- Actualizar la versión de la base de datos cuando cambia su estructura.

---

Ya tenemos la **entidad** (`Tarea`) y el **DAO** (`TareaDao`). Falta el tercer componente: la clase que representa la **base de datos** y que las reúne.

---

## 1. La clase de base de datos

```kotlin
// data/TareasDatabase.kt
@Database(
    entities = [Tarea::class],     // tablas de la base de datos
    version = 1,                   // versión de la estructura
    exportSchema = false
)
abstract class TareasDatabase : RoomDatabase() {

    // Un método abstracto por cada DAO
    abstract fun tareaDao(): TareaDao
}
```

Sus elementos:

| Elemento | Significado |
|----------|-------------|
| `@Database` | Marca la clase como base de datos de Room. |
| `entities` | **Lista de entidades**: cada una será una tabla. Si añades una entidad nueva, hay que incluirla aquí. |
| `version` | Número de versión de la **estructura** de la base de datos. Hay que **incrementarlo** cada vez que cambie (sección 5). |
| `exportSchema` | Si es `true`, Room guarda un fichero JSON con la estructura de cada versión (útil para migraciones y pruebas). Para simplificar, lo desactivamos. |
| `abstract class ... : RoomDatabase()` | La clase es **abstracta** y hereda de `RoomDatabase`. Room genera la implementación (`TareasDatabase_Impl`). |
| `abstract fun tareaDao()` | Un método **abstracto** por cada DAO. Es la forma de obtener los DAO desde fuera. |

Si usas convertidores de tipos (apartado 3.2), se registran aquí, con una anotación más sobre la clase:

```kotlin
@Database(entities = [Tarea::class], version = 1, exportSchema = false)
@TypeConverters(Convertidores::class)
abstract class TareasDatabase : RoomDatabase() { ... }
```

---

## 2. Una única instancia: el patrón Singleton

Abrir una base de datos es una operación **costosa**, y tener dos conexiones abiertas a la vez puede causar **inconsistencias**. Por eso la base de datos debe crearse **una sola vez** y compartirse en toda la app: es un caso de libro del patrón **Singleton**.

En el repositorio en memoria usamos `object` para el Singleton. Aquí no podemos, porque la clase es abstracta y para crearla hace falta un `Context`. Así que lo implementamos en su **`companion object`**:

```kotlin
@Database(entities = [Tarea::class], version = 1, exportSchema = false)
abstract class TareasDatabase : RoomDatabase() {

    abstract fun tareaDao(): TareaDao

    companion object {

        // @Volatile: los cambios en esta variable son visibles al instante en todos los hilos
        @Volatile
        private var INSTANCIA: TareasDatabase? = null

        fun obtenerBaseDatos(context: Context): TareasDatabase {
            // Si ya existe, la devolvemos; si no, la creamos (solo un hilo a la vez)
            return INSTANCIA ?: synchronized(this) {
                INSTANCIA ?: Room.databaseBuilder(
                    context.applicationContext,      // contexto de la app, no de una actividad
                    TareasDatabase::class.java,      // clase de la base de datos
                    "tareas_db"                      // nombre del fichero
                ).build().also { INSTANCIA = it }
            }
        }
    }
}
```

Paso a paso:

1. `INSTANCIA` guarda la única instancia. Es `private` para que nadie la cambie desde fuera.
2. Si `INSTANCIA` ya tiene valor, se devuelve directamente (el operador Elvis `?:` solo evalúa su parte derecha si la izquierda es `null`).
3. Si no, se entra en un bloque **`synchronized`**: si dos hilos llegan a la vez, solo uno entra; el otro espera.
4. Dentro se **vuelve a comprobar** `INSTANCIA` (puede que el otro hilo ya la haya creado mientras esperábamos) y, si sigue a `null`, se crea con **`Room.databaseBuilder()`** y se guarda con `also { INSTANCIA = it }`.

> 📝 **Otras formas de implementar el Singleton.** En otros materiales verás la base de datos creada en un `object` aparte, por ejemplo `DatabaseBuilder.getInstance(context)`, con la misma idea: una variable privada con la instancia y un método que la crea solo si no existe. Es equivalente; aquí lo hacemos en el `companion object` para tener todo en la misma clase. Fíjate en que nuestra versión usa `@Volatile` y **vuelve a comprobar** la instancia dentro de `synchronized`: sin eso, en casos raros, dos hilos podrían crear dos instancias.

`Room.databaseBuilder()` recibe:

- El **contexto de la aplicación** (`applicationContext`). Nunca una actividad: la base de datos vive mientras vive la app y retendría una actividad destruida.
- La **clase** de la base de datos.
- El **nombre del fichero** que se creará en `/data/data/com.example.mistareas/databases/`.

> 📝 La base de datos **no se crea físicamente** al llamar a `build()`, sino la primera vez que se lee o se escribe en ella. Es en ese momento cuando Room ejecuta los `CREATE TABLE`.

---

## 3. Acceso a la base de datos

### 3.1 La clase `Application`

¿Quién llama a `obtenerBaseDatos()`? Lo más limpio es hacerlo en un único sitio que exista durante **toda la vida de la app**: una clase que herede de **`Application`**.

Android crea un objeto `Application` al arrancar la app, **antes que cualquier actividad**, y lo mantiene hasta que el proceso termina. Es el lugar adecuado para los objetos que debe compartir toda la app.

```kotlin
// MisTareasApp.kt (en el paquete raíz)
class MisTareasApp : Application() {

    // by lazy: se crea la primera vez que alguien la usa, no al arrancar
    val baseDatos: TareasDatabase by lazy {
        TareasDatabase.obtenerBaseDatos(this)
    }
}
```

`by lazy { ... }` hace que la propiedad se inicialice **la primera vez que se usa**, no al crear el objeto: la lambda se ejecuta una sola vez y, en los accesos siguientes, devuelve el mismo valor. Es una idea parecida a `lateinit`, pero para propiedades `val`.

Para que Android use nuestra clase en lugar de la `Application` por defecto, hay que indicarlo en el **`AndroidManifest.xml`**, con el atributo `android:name` de la etiqueta `<application>`:

```xml
<application
    android:name=".MisTareasApp"
    android:allowBackup="true"
    android:icon="@mipmap/ic_launcher"
    ... >
```

Desde cualquier actividad o fragmento podemos llegar ahora al DAO:

```kotlin
// En una actividad
val dao = (application as MisTareasApp).baseDatos.tareaDao()

// En un fragmento
val dao = (requireActivity().application as MisTareasApp).baseDatos.tareaDao()
```

> 📝 Normalmente será el **repositorio** quien use los DAO (apartado 3.6), ofreciendo a las capas superiores una API que separa el acceso a los datos del resto de la app. Técnicamente, un ViewModel podría usar directamente la base de datos, pero perderíamos esa separación.

> ⚠️ **Si olvidas `android:name` en el manifiesto**, el *cast* `as MisTareasApp` falla al ejecutar con una `ClassCastException`: Android habrá creado una `Application` normal, no la tuya.

### 3.2 Probando la base de datos… y el hilo principal

Hagamos una prueba rápida en `MainActivity` para comprobar que todo funciona. Al final de `onCreate()`:

```kotlin
// PRUEBA TEMPORAL: insertar una tarea y observar la tabla
val dao = (application as MisTareasApp).baseDatos.tareaDao()

dao.obtenerTodas().observe(this) { tareas ->
    Log.d("BD", "Hay ${tareas.size} tareas: ${tareas.map { it.titulo }}")
}

dao.insertar(Tarea(titulo = "Probar Room"))
```

Ejecuta la app… y se cierra. En el Logcat aparece:

```
java.lang.IllegalStateException: Cannot access database on the main thread since
it may potentially lock the UI for a long period of time.
```

**Room no permite acceder a la base de datos desde el hilo principal.** Y lo hace a propósito.

### 3.3 Por qué no en el hilo principal

El **hilo principal** (*main thread* o hilo de la interfaz) es el que dibuja la pantalla y responde a los toques del usuario. Para que la interfaz se vea fluida, debe dibujar un fotograma unas 60 veces por segundo: tiene **unos 16 milisegundos** para cada uno.

Una operación con la base de datos lee o escribe en el almacenamiento del dispositivo, y puede tardar mucho más (con muchos datos, o en un móvil lento). Mientras tanto, el hilo principal está **bloqueado**:

- La interfaz se **congela**: no se dibuja ni responde.
- Si el bloqueo dura unos **5 segundos**, Android muestra el diálogo ***La aplicación no responde*** (**ANR**, *Application Not Responding*) y ofrece al usuario cerrarla.

Por eso Room obliga a hacer las operaciones en **otro hilo**. Fíjate en que la **lectura** con `LiveData` no ha dado problemas: como vimos en el apartado 3.3, Room ya la ejecuta en segundo plano. El error lo provoca `insertar()`, que no devuelve `LiveData`.

### 3.4 Una salida temporal: `allowMainThreadQueries()`

Room permite desactivar esta comprobación al construir la base de datos:

```kotlin
Room.databaseBuilder(context.applicationContext, TareasDatabase::class.java, "tareas_db")
    .allowMainThreadQueries()        // ⚠️ SOLO PARA PRUEBAS
    .build()
```

Con esto, la prueba anterior funciona y en el Logcat vemos aparecer la tarea:

```
D/BD: Hay 1 tareas: [Probar Room]
```

Si vuelves a ejecutar la app, verás que ahora hay **2 tareas**: la de la ejecución anterior **se ha conservado**. ¡Ya tenemos persistencia!

> ⚠️ **`allowMainThreadQueries()` no debe usarse nunca en una app real.** Lo usamos aquí solo para probar la base de datos antes de estudiar las corrutinas. En el apartado 3.6 lo quitaremos y haremos las escrituras correctamente, en segundo plano.

---

## 4. Ver la base de datos: el Inspector de bases de datos

Android Studio permite **ver y consultar** la base de datos de una app mientras se ejecuta:

1. Ejecuta la app en un emulador o dispositivo.
2. Abre **View › Tool Windows › App Inspection** y elige la pestaña **Database Inspector**.
3. Selecciona el proceso de tu app. Aparecerá `tareas_db` con sus tablas.
4. Haz doble clic en la tabla `tareas` para ver sus filas.

Desde el inspector puedes:

- Activar **Live updates** para ver los cambios en la tabla al instante mientras usas la app.
- **Editar** un valor haciendo doble clic en una celda. Como la lista observa un `LiveData`, ¡la app se actualiza sola!
- Abrir una pestaña de consultas (**Open New Query Tab**) y ejecutar SQL directamente.
- Ejecutar las consultas de tus DAO pulsando el icono que aparece junto a cada `@Query` en el editor de código.

Verás también una tabla `room_master_table`: Room la usa internamente para comprobar la versión de la estructura. No la modifiques.

---

## 5. Cambios en la estructura: versiones y migraciones

Supongamos que, con la app ya instalada, añadimos una columna a la entidad:

```kotlin
@ColumnInfo(defaultValue = "0")
val prioridad: Int = 0
```

Al ejecutar, la app se cierra:

```
java.lang.IllegalStateException: Room cannot verify the data integrity. Looks like
you've changed schema but forgot to update the version number.
```

Room ha detectado que la estructura de las entidades **ya no coincide** con la de la base de datos guardada en el dispositivo. Hay que **subir la versión** (`version = 2`) y decirle a Room **qué hacer con los datos existentes**. Hay dos opciones.

### 5.1 Migración destructiva (durante el desarrollo)

Borra la base de datos y la vuelve a crear con la estructura nueva. **Se pierden todos los datos**:

```kotlin
Room.databaseBuilder(context.applicationContext, TareasDatabase::class.java, "tareas_db")
    .fallbackToDestructiveMigration(dropAllTables = true)
    .build()
```

> 📝 En versiones de Room anteriores a la 2.7 el método no tiene parámetro: `.fallbackToDestructiveMigration()`.

Es cómoda mientras desarrollamos. La alternativa equivalente, sin tocar el código, es **desinstalar la app** del emulador antes de volver a ejecutarla.

### 5.2 Migración con conservación de datos (en producción)

En una app publicada no podemos borrar los datos del usuario. Se escribe una **migración** que transforma la estructura antigua en la nueva con SQL:

```kotlin
val MIGRACION_1_2 = object : Migration(1, 2) {
    override fun migrate(db: SupportSQLiteDatabase) {
        db.execSQL("ALTER TABLE tareas ADD COLUMN prioridad INTEGER NOT NULL DEFAULT 0")
    }
}

Room.databaseBuilder(context.applicationContext, TareasDatabase::class.java, "tareas_db")
    .addMigrations(MIGRACION_1_2)
    .build()
```

Fíjate en que el `DEFAULT 0` de la migración coincide con el `@ColumnInfo(defaultValue = "0")` de la entidad: Room comprueba que la tabla resultante sea **exactamente** la que describen las entidades. Si no coincide, la app se cierra con un error que indica qué esperaba (*Expected*) y qué ha encontrado (*Found*).

> 💡 Las migraciones en profundidad quedan fuera de este curso. Consulta *Cómo migrar bases de datos de Room* en "Para saber más".

---

## 6. Practica

Continúa con el proyecto **MiBiblioteca**:

1. Crea la clase `BibliotecaDatabase` con las entidades `Libro` y `Genero` (si hiciste el ejercicio del apartado 3.2) y sus DAO. Usa como nombre de fichero `biblioteca_db`.
2. Implementa el Singleton con `@Volatile` y `synchronized`, y explica en un comentario por qué se vuelve a comprobar `INSTANCIA` dentro del bloque `synchronized`.
3. Crea la clase `MiBibliotecaApp` con la propiedad `baseDatos` y regístrala en el manifiesto.
4. En `MainActivity`, sin `allowMainThreadQueries()`, inserta un libro y comprueba en el Logcat el error de hilo principal. Después añade `allowMainThreadQueries()` (temporalmente) e inserta tres libros de prueba.
5. Observa en el Logcat, con `obtenerTodos().observe(this) { ... }`, cómo cambia la lista. Ejecuta la app dos veces: ¿cuántos libros hay la segunda vez? ¿Por qué?
6. Abre el **Database Inspector**, activa *Live updates*, cambia el título de un libro desde el inspector y ejecuta una consulta SQL que devuelva los libros de un autor.
7. Añade a `Libro` una propiedad `paginas: Int = 0` y ejecuta sin cambiar la versión. Anota el error. Después resuélvelo de las dos formas: con migración destructiva y con una `Migration(1, 2)`.

---

## 7. Autoevaluación

1. ¿Qué indican los parámetros `entities` y `version` de `@Database`?
2. ¿Por qué la clase de base de datos es abstracta? ¿Cómo se obtienen sus DAO?
3. ¿Por qué debe haber una única instancia de la base de datos? ¿Qué patrón de diseño se aplica?
4. En el Singleton, ¿para qué sirven `@Volatile` y `synchronized`?
5. ¿Por qué se pasa `context.applicationContext` a `Room.databaseBuilder()` y no una actividad?
6. ¿Para qué sirve la clase `MisTareasApp`? ¿Qué hay que añadir al manifiesto para que Android la use?
7. ¿Qué ocurre si se accede a la base de datos desde el hilo principal? ¿Por qué lo impide Room? ¿Por qué la lectura con `LiveData` sí funciona?
8. ¿Qué es un ANR?
9. Has añadido una columna a una entidad y la app se cierra al arrancar. ¿Por qué? ¿Qué dos formas hay de resolverlo y cuándo usarías cada una?

---

## 📚 Para saber más (documentación oficial)

- [Biblioteca de persistencia Room](https://developer.android.com/training/data-storage/room?hl=es-419) · Introducción a Room, configuración y sus tres componentes.
- [Cómo depurar tu base de datos con el Inspector de bases de datos](https://developer.android.com/studio/inspect/database?hl=es-419) · Ver, editar y consultar la base de datos de una app en ejecución.
- [Cómo migrar bases de datos de Room](https://developer.android.com/training/data-storage/room/migrating-db-versions?hl=es-419) · Migraciones manuales, automáticas y destructivas.

---

⬅️ [3.3 Objetos de acceso a datos (DAO)](03-3-dao.md) · 🏠 [Índice](../README.md) · ➡️ [3.5 Corrutinas](03-5-corrutinas.md)
