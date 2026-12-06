# 3.6 Acceso asíncrono a la base de datos

> **Unidad 3 · Desarrollo de aplicaciones para dispositivos móviles. Persistencia, sensores**
> Módulo: Programación multimedia y dispositivos móviles (2º DAM)

## Objetivos

Al terminar este apartado deberías ser capaz de:

- Declarar los métodos de un DAO como funciones `suspend` o con retorno `LiveData`, según el tipo de operación.
- Implementar un repositorio que acceda a Room y actúe como fuente única de verdad.
- Pasar dependencias a un ViewModel mediante una *factory*.
- Lanzar las operaciones con la base de datos en `viewModelScope`, sin bloquear el hilo principal.
- Completar una app MVVM con persistencia en Room: MisTareas.

---

Ya tenemos todas las piezas: la **entidad**, el **DAO**, la **base de datos** y las **corrutinas**. En este apartado las juntamos para terminar **MisTareas**: sustituiremos el repositorio en memoria del apartado 2.2 por uno que use Room, **sin `allowMainThreadQueries()`** y sin bloquear nunca el hilo principal.

---

## 1. Dos formas de acceso asíncrono

Room ofrece dos mecanismos para no bloquear el hilo principal, y usaremos cada uno para un tipo de operación:

| Operación | Mecanismo | Por qué |
|-----------|-----------|---------|
| **Lectura continua** (la lista que se ve en pantalla) | Método que devuelve **`LiveData`** | Room ejecuta la consulta en segundo plano y **la repite sola** cada vez que cambian los datos. La interfaz siempre está al día. |
| **Escritura** (insertar, actualizar, borrar) y **lecturas puntuales** | Función **`suspend`** | Se llama desde una corrutina; Room la ejecuta en un hilo de fondo y la corrutina se reanuda al terminar. |

---

## 2. El DAO definitivo

Añadimos `suspend` a los métodos de escritura del DAO del apartado 3.3. Las consultas que devuelven `LiveData` **no** llevan `suspend`: ya son asíncronas.

```kotlin
// data/TareaDao.kt
@Dao
interface TareaDao {

    // ── Escritura: funciones suspend ──────────────────────
    @Insert
    suspend fun insertar(tarea: Tarea): Long

    @Update
    suspend fun actualizar(tarea: Tarea)

    @Delete
    suspend fun eliminar(tarea: Tarea)

    @Query("DELETE FROM tareas WHERE hecha = 1")
    suspend fun borrarCompletadas(): Int

    // ── Lectura continua: LiveData (sin suspend) ──────────
    @Query("SELECT * FROM tareas ORDER BY fecha_creacion DESC")
    fun obtenerTodas(): LiveData<List<Tarea>>

    @Query("SELECT * FROM tareas WHERE id = :id")
    fun observarPorId(id: Int): LiveData<Tarea?>

    // ── Lectura puntual: suspend ──────────────────────────
    @Query("SELECT * FROM tareas WHERE id = :id")
    suspend fun buscarPorId(id: Int): Tarea?
}
```

> 📌 Como vimos en el apartado 3.5, los métodos `suspend` de Room **ya son *main-safe***: Room los ejecuta en un hilo de fondo por sí mismo. **No hace falta** usar `withContext(Dispatchers.IO)` para llamarlos.

> 📝 **En código y materiales anteriores** verás las operaciones con la base de datos lanzadas así: `viewModelScope.launch(Dispatchers.IO) { ... }`. Funciona, pero hoy no es necesario con Room. Y ten en cuenta que, si dentro de ese bloque se modifica un `MutableLiveData`, al no estar en el hilo principal hay que usar **`postValue()`** en lugar de `value =` (apartado 2.1).

Y en `TareasDatabase` **eliminamos `allowMainThreadQueries()`**:

```kotlin
INSTANCIA ?: Room.databaseBuilder(
    context.applicationContext,
    TareasDatabase::class.java,
    "tareas_db"
).build().also { INSTANCIA = it }
```

> ⚠️ Si probaste a añadir columnas en el apartado 3.4, vuelve a dejar la entidad `Tarea` como en el apartado 3.2 y **desinstala la app** del emulador antes de ejecutar, para empezar con una base de datos limpia.

---

## 3. El repositorio con Room

Recuerda el repositorio en memoria del apartado 2.2: un `object` con un `MutableLiveData` que modificábamos a mano. Ahora el repositorio es mucho más sencillo, porque **la base de datos es la fuente única de verdad** y Room nos da el `LiveData`:

```kotlin
// data/TareaRepository.kt
class TareaRepository(private val tareaDao: TareaDao) {

    // Lectura continua: el LiveData lo proporciona Room
    val tareas: LiveData<List<Tarea>> = tareaDao.obtenerTodas()

    // Escrituras: funciones suspend que delegan en el DAO
    suspend fun insertar(titulo: String) {
        tareaDao.insertar(Tarea(titulo = titulo))
    }

    suspend fun cambiarEstado(tarea: Tarea) {
        tareaDao.actualizar(tarea.copy(hecha = !tarea.hecha))
    }

    suspend fun eliminar(tarea: Tarea) {
        tareaDao.eliminar(tarea)
    }

    suspend fun borrarCompletadas(): Int = tareaDao.borrarCompletadas()

    suspend fun buscarPorId(id: Int): Tarea? = tareaDao.buscarPorId(id)
}
```

Cambios respecto a la versión en memoria:

- Ya **no es un `object`**, sino una clase que **recibe el DAO** en su constructor. El repositorio no crea sus dependencias: se las dan. Esto se llama **inyección de dependencias** y facilita, por ejemplo, probar el repositorio con un DAO falso.
- Ya **no hay `MutableLiveData`** ni hay que construir listas nuevas: tras cada escritura, Room avisa solo al `LiveData` de `obtenerTodas()`.
- Las escrituras son **`suspend`**.
- El `id` ya no se calcula a mano (`siguienteId++`): lo genera SQLite.

### 3.1 Una única instancia del repositorio

Igual que la base de datos, el repositorio debe ser **único** en toda la app. Lo creamos en la clase `Application` del apartado 3.4:

```kotlin
// MisTareasApp.kt
class MisTareasApp : Application() {

    val baseDatos: TareasDatabase by lazy { TareasDatabase.obtenerBaseDatos(this) }

    val repositorio: TareaRepository by lazy { TareaRepository(baseDatos.tareaDao()) }
}
```

---

## 4. El ViewModel con corrutinas

### 4.1 Las operaciones en `viewModelScope`

```kotlin
// ui/TareaViewModel.kt
class TareaViewModel(private val repositorio: TareaRepository) : ViewModel() {

    // Estado: igual que en el apartado 2.2
    val tareas: LiveData<List<Tarea>> = repositorio.tareas

    val pendientes: LiveData<Int> = tareas.map { lista -> lista.count { !it.hecha } }

    // Eventos: cada escritura se lanza en una corrutina
    fun anadirTarea(titulo: String): Boolean {
        if (titulo.isBlank()) return false
        viewModelScope.launch {
            repositorio.insertar(titulo.trim())
        }
        return true
    }

    fun cambiarEstado(tarea: Tarea) {
        viewModelScope.launch {
            repositorio.cambiarEstado(tarea)
        }
    }

    fun eliminarTarea(tarea: Tarea) {
        viewModelScope.launch {
            repositorio.eliminar(tarea)
        }
    }

    // ... factory: a continuación
}
```

Fíjate en que:

- Las funciones públicas del ViewModel (`anadirTarea`, `cambiarEstado`…) son **normales**, no `suspend`: la vista las llama desde un `setOnClickListener`. Es el ViewModel quien **lanza la corrutina**.
- Usamos **`launch`** porque no esperamos resultado: cuando la escritura termine, Room actualizará `tareas` y la vista se enterará sola.
- La corrutina empieza en el **hilo principal** (el dispatcher de `viewModelScope`), pero no lo bloquea: al llamar a la función `suspend` del DAO, se **suspende** mientras Room trabaja en otro hilo.
- Si el usuario sale de la pantalla en mitad de una operación, `viewModelScope` la cancela.

### 4.2 Pasar el repositorio al ViewModel: la *factory*

Hay un problema. Hasta ahora creábamos el ViewModel con `by activityViewModels()`, y Android lo construía con su **constructor vacío**. Pero `TareaViewModel` necesita ahora un **parámetro** (el repositorio), y Android no sabe de dónde sacarlo.

La solución es una ***factory*** (fábrica): un objeto que le dice a Android **cómo construir** nuestro ViewModel. Se define en su `companion object`:

```kotlin
class TareaViewModel(private val repositorio: TareaRepository) : ViewModel() {

    // ... todo lo anterior

    companion object {
        val Factory: ViewModelProvider.Factory = viewModelFactory {
            initializer {
                // Obtenemos nuestra clase Application...
                val app = this[APPLICATION_KEY] as MisTareasApp
                // ...y con ella construimos el ViewModel
                TareaViewModel(app.repositorio)
            }
        }
    }
}
```

con estos *imports*:

```kotlin
import androidx.lifecycle.ViewModelProvider.AndroidViewModelFactory.Companion.APPLICATION_KEY
import androidx.lifecycle.viewmodel.initializer
import androidx.lifecycle.viewmodel.viewModelFactory
```

Y en los fragmentos se indica la *factory* al pedir el ViewModel:

```kotlin
// FirstFragment y SecondFragment
private val viewModel: TareaViewModel by activityViewModels { TareaViewModel.Factory }
```

```kotlin
// MainActivity, si necesita el mismo ViewModel (por ejemplo, para el menú)
private val viewModel: TareaViewModel by viewModels { TareaViewModel.Factory }
```

> 💡 La *factory* solo se usa la **primera vez**, para crear el ViewModel. Las siguientes (al girar el dispositivo, o desde el otro fragmento) Android devuelve la instancia que ya existe. Por eso es importante que todos los que comparten el ViewModel indiquen la misma *factory*: el primero que lo pida será quien lo cree.

> 📝 **¿Por qué no `AndroidViewModel`?** Verás ejemplos en los que el ViewModel hereda de `AndroidViewModel(application)` y crea él mismo el repositorio. Funciona sin *factory*, pero el ViewModel queda atado a la clase `Application` y es más difícil de probar. La opción con *factory* es la que recomienda hoy la documentación oficial.

---

## 5. Las vistas no cambian

`FirstFragment` y `SecondFragment` son **exactamente los mismos** del apartado 2.2. Lo único que cambia es la línea en la que obtienen el ViewModel (con la *factory*). Siguen observando `tareas` y `pendientes` y llamando a `anadirTarea()` y `cambiarEstado()`.

Es la recompensa de haber separado la app en capas en el punto 2: **hemos cambiado por completo la forma de guardar los datos (de memoria a una base de datos) tocando solo la capa de datos y la creación del ViewModel.**

La estructura final de MisTareas:

```
com.example.mistareas
├── MainActivity.kt
├── MisTareasApp.kt              ← nueva: crea la base de datos y el repositorio
├── data/
│   ├── Tarea.kt                 ← ahora es una @Entity
│   ├── TareaDao.kt              ← nuevo
│   ├── TareasDatabase.kt        ← nuevo
│   └── TareaRepository.kt       ← ahora usa el DAO
└── ui/
    ├── FirstFragment.kt         ← solo cambia la obtención del ViewModel
    ├── SecondFragment.kt        ← solo cambia la obtención del ViewModel
    ├── TareaAdapter.kt          ← sin cambios
    └── TareaViewModel.kt        ← corrutinas y factory
```

---

## 6. Recorrido completo de una operación

Veamos qué pasa cuando el usuario añade una tarea en `SecondFragment`:

```mermaid
sequenceDiagram
    actor U as Usuario
    participant S as SecondFragment
    participant VM as TareaViewModel
    participant R as TareaRepository
    participant D as TareaDao (Room)
    participant F as FirstFragment

    U->>S: pulsa Guardar
    S->>VM: anadirTarea("Comprar pan")
    VM->>VM: viewModelScope.launch { ... }
    VM-->>S: true (sin esperar)
    S->>S: popBackStack()
    VM->>R: insertar("Comprar pan")  [suspend]
    R->>D: insertar(Tarea(...))  [suspend]
    Note over D: INSERT en un hilo de fondo
    D-->>D: la tabla tareas ha cambiado:<br/>repite SELECT * FROM tareas
    D-->>F: el LiveData publica la lista nueva
    F->>F: adapter.actualizar(lista)
```

1. La vista comunica el **evento** al ViewModel y **sigue funcionando**: no espera a la base de datos.
2. El ViewModel lanza una **corrutina**; la inserción se hace **en segundo plano**.
3. Room detecta que la tabla ha cambiado y **repite la consulta** de `obtenerTodas()`.
4. El `LiveData` notifica a su **observador** y la lista se redibuja.

### 6.1 Pruébalo

1. Añade varias tareas y marca alguna como hecha.
2. **Cierra la app** desde *Recientes* y vuelve a abrirla: **las tareas siguen ahí**. Este era el problema pendiente desde el apartado 2.2.
3. Abre el **Database Inspector** con *Live updates* activado y comprueba cómo cambian las filas al usar la app.
4. Desde el inspector, ejecuta `UPDATE tareas SET hecha = 1` y observa cómo la app se actualiza sola.

---

## 7. ¿Y los `Flow`?

En la documentación actual y en muchos ejemplos verás que los DAO devuelven **`Flow`** en lugar de `LiveData`:

```kotlin
@Query("SELECT * FROM tareas ORDER BY fecha_creacion DESC")
fun obtenerTodas(): Flow<List<Tarea>>
```

Un `Flow` es la versión "de corrutinas" de un dato observable: también emite un valor nuevo cada vez que cambia la tabla. Si en algún momento trabajas con un DAO que devuelve `Flow`, puedes convertirlo en `LiveData` en el ViewModel con `asLiveData()`:

```kotlin
val tareas: LiveData<List<Tarea>> = repositorio.tareas.asLiveData()
```

En este curso seguimos con `LiveData`, por las razones que vimos en el apartado 2.2.

---

## 8. Practica

Termina el proyecto **MiBiblioteca**:

1. Añade `suspend` a los métodos de escritura de `LibroDao`, elimina `allowMainThreadQueries()` y la prueba temporal de `MainActivity`.
2. Crea `LibroRepository`, que reciba el DAO en su constructor, y añade la propiedad `repositorio` a `MiBibliotecaApp`.
3. Crea `LibroViewModel` con su *factory*, y los métodos `anadirLibro(titulo, autor, anio)` (con validación: título y autor no vacíos, año razonable), `cambiarLeido(libro)` y `eliminarLibro(libro)`.
4. Adapta la plantilla *Basic Views Activity*: `FirstFragment` muestra la lista de libros en un `RecyclerView` (título, autor y un icono si está leído) y el número de libros leídos; el FAB lleva a `SecondFragment`, un formulario para añadir un libro.
5. Una pulsación sobre un libro cambia su estado de leído; una pulsación larga lo elimina tras un diálogo de confirmación.
6. Añade al menú de opciones **Mostrar solo pendientes** (con `MediatorLiveData` o con una consulta del DAO y `switchMap`: elige una y justifica la elección).
7. Comprueba que los libros se conservan al cerrar la app y que la interfaz nunca se congela.
8. **Reto:** al tocar un libro leído, navega a una pantalla de detalle que reciba el `id` como argumento de navegación, cargue el libro con una función `suspend` del repositorio y permita ponerle una valoración de 1 a 5 (`RatingBar`).

---

## 9. Autoevaluación

1. ¿Qué tipo de métodos del DAO declaramos con `suspend` y cuáles devolviendo `LiveData`? ¿Por qué un método que devuelve `LiveData` no necesita `suspend`?
2. ¿Hay que usar `withContext(Dispatchers.IO)` para llamar a un método `suspend` de un DAO? ¿Por qué?
3. ¿Qué diferencias hay entre el repositorio en memoria del apartado 2.2 y el repositorio con Room?
4. ¿Qué es la inyección de dependencias? ¿Dónde la aplicamos en MisTareas?
5. ¿Por qué las funciones públicas del ViewModel no son `suspend`? ¿Quién lanza la corrutina y en qué ámbito?
6. ¿Para qué sirve la *factory* de un ViewModel? ¿Cuándo se usa?
7. Describe qué ocurre, paso a paso, desde que el usuario pulsa **Guardar** en `SecondFragment` hasta que la tarea aparece en la lista de `FirstFragment`.
8. ¿Qué capas de MisTareas han cambiado al pasar de un repositorio en memoria a Room, y cuáles no? ¿Qué principio de arquitectura lo ha hecho posible?

---

## 📚 Para saber más (documentación oficial)

- [Cómo acceder a los datos con DAO de Room](https://developer.android.com/training/data-storage/room/accessing-data?hl=es-419#kotlin) · Métodos de conveniencia, consultas con parámetros y tipos de retorno.
- [Corrutinas de Kotlin en Android](https://developer.android.com/kotlin/coroutines?hl=es-419) · Uso de corrutinas en Android: ámbitos, dispatchers y buenas prácticas.
- [Guía de arquitectura de apps](https://developer.android.com/topic/architecture?hl=es-419) · Principios, capas y prácticas recomendadas por Google.
- [Cómo depurar tu base de datos con el Inspector de bases de datos](https://developer.android.com/studio/inspect/database?hl=es-419) · Ver, editar y consultar la base de datos de una app en ejecución.

---

⬅️ [3.5 Corrutinas](03-5-corrutinas.md) · 🏠 [Índice](../README.md) · ➡️ [4.1 Intents a actividades con valor de retorno](04-1-intents-con-resultado.md)
