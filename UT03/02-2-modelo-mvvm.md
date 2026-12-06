# 2.2 El modelo MVVM

> **UT03 · Desarrollo de aplicaciones para dispositivos móviles. Persistencia, sensores**
> Punto 2 · Componentes de la arquitectura Android y MVVM

En el apartado anterior vimos los principios de la arquitectura recomendada y los componentes Lifecycle, LiveData y ViewModel. Ahora los juntamos en un patrón completo: **MVVM, Modelo-Vista-ViewModel**, y lo aplicamos a una app construida sobre la plantilla **Basic Activity** del punto 1.

---

## Los tres componentes de MVVM

La siguiente imagen resume el patrón: qué hace cada componente (izquierda) y cómo se relacionan (derecha).

![Componentes del patrón MVVM en Android: View, ViewModel y Model, con Lifecycle, LiveData, Repository y Room](img/mvvm-componentes.jpg)

Fíjate en las flechas del esquema:

- La **interfaz** (actividad o fragmento) obtiene su **ViewModel** y le comunica los eventos (flecha central hacia abajo).
- El ViewModel es **consciente del ciclo de vida** de la interfaz gracias a **Lifecycle**: por eso sobrevive al giro de pantalla y se destruye solo cuando la pantalla termina de verdad.
- El ViewModel expone sus datos en **LiveData**, que **notifica los cambios** a la interfaz (flecha de vuelta hacia arriba). El ViewModel nunca llama a la vista.
- Por debajo, el ViewModel solo habla con el **Repository**, que reúne bajo un único punto de acceso las distintas fuentes de datos: **Room** (punto 3) u otras, como servicios web.


| Componente | Qué es en Android | Responsabilidad | Qué conoce |
|------------|-------------------|-----------------|------------|
| **Modelo** | Clases de datos, **repositorio** y fuentes de datos (memoria, Room, red…) | Contener los datos y la lógica para obtenerlos y modificarlos. | Nada de la interfaz. |
| **Vista** | Actividades, fragmentos y layouts XML | Mostrar el estado y enviar los eventos del usuario al ViewModel. | Al ViewModel. |
| **ViewModel** | Clase que hereda de `ViewModel` | Preparar el estado de la pantalla y procesar los eventos. | Al Modelo. **Nunca a la Vista.** |

La diferencia fundamental con MVP está en la **dirección de las dependencias**:

- En **MVP**, el Presenter tiene una referencia a la vista y le **ordena** qué mostrar (`vista.mostrarTareas(lista)`).
- En **MVVM**, el ViewModel **no sabe que existe una vista**. Solo **publica** su estado en `LiveData`; la vista se **suscribe** y se actualiza sola.

Gracias a eso, cuando el sistema destruye y recrea la vista, el ViewModel no se entera ni le importa: la vista nueva se suscribe de nuevo y recibe el último estado.

### El repositorio

El **repositorio** (patrón *Repository*) es la puerta de entrada a los datos. El ViewModel no sabe si los datos vienen de memoria, de una base de datos o de internet: solo habla con el repositorio.

Esto tiene una consecuencia muy práctica, que aprovecharemos en el punto 3: **podemos cambiar dónde se guardan los datos sin tocar ni el ViewModel ni la vista**. Hoy guardaremos las tareas en memoria; mañana, en Room. Solo cambiará el repositorio.

---

## Ejemplo completo: MisTareas

Vamos a construir una lista de tareas sencilla:

- **Pantalla principal** (`FirstFragment`): muestra la lista de tareas y cuántas quedan pendientes. Al tocar una tarea, se marca o desmarca como hecha.
- **Pantalla de alta** (`SecondFragment`): un campo de texto y un botón para añadir una tarea.
- El **FAB** de la actividad lleva a la pantalla de alta.

Las dos pantallas **comparten los datos** a través de un ViewModel común.

### 0. Preparar el proyecto

1. Crea un proyecto **MisTareas** con la plantilla *Basic Views Activity* (paquete `com.example.mistareas`).
2. Añade las dependencias de ViewModel, LiveData, `activity-ktx` y `fragment-ktx` del apartado 2.1 y sincroniza.
3. Organiza el código en paquetes según su capa:

```
com.example.mistareas
├── MainActivity.kt
├── data/
│   ├── Tarea.kt
│   └── TareaRepository.kt
└── ui/
    ├── FirstFragment.kt
    ├── SecondFragment.kt
    ├── TareaAdapter.kt
    └── TareaViewModel.kt
```

> 💡 Si mueves `FirstFragment` y `SecondFragment` al paquete `ui` con **Refactor › Move**, Android Studio actualiza también el atributo `android:name` del grafo de navegación. Si los mueves arrastrando a mano, revísalo.

### 1. Modelo: la clase de datos

```kotlin
// data/Tarea.kt
data class Tarea(
    val id: Int,
    val titulo: String,
    val hecha: Boolean = false
)
```

Es una `data class` **inmutable** (todas sus propiedades son `val`). Para "modificar" una tarea crearemos una copia con `copy()`. Trabajar con datos inmutables evita que alguien cambie una tarea sin pasar por su propietario.

### 2. Modelo: el repositorio

```kotlin
// data/TareaRepository.kt
object TareaRepository {

    private var siguienteId = 1

    // Fuente única de verdad: solo el repositorio puede modificar la lista
    private val _tareas = MutableLiveData<List<Tarea>>(emptyList())
    val tareas: LiveData<List<Tarea>> = _tareas

    fun insertar(titulo: String) {
        val nueva = Tarea(id = siguienteId++, titulo = titulo)
        _tareas.value = _tareas.value.orEmpty() + nueva
    }

    fun cambiarEstado(tarea: Tarea) {
        _tareas.value = _tareas.value.orEmpty().map {
            if (it.id == tarea.id) it.copy(hecha = !it.hecha) else it
        }
    }
}
```

Puntos a destacar:

- **`object`**: en Kotlin, declarar una clase con `object` crea un **Singleton**, una clase con una única instancia en toda la app. Tiene sentido: solo debe haber un repositorio de tareas.
- **`_tareas` / `tareas`**: el patrón de la fuente única de verdad del apartado 2.1.
- **Nunca se modifica la lista existente**: se crea una lista nueva (`+ nueva`, `map { ... }`) y se asigna a `value`. Al asignar un valor nuevo, `LiveData` avisa a sus observadores. Si modificáramos la lista "por dentro", `LiveData` no se enteraría.

> 📌 Este repositorio guarda los datos **en memoria**: sobreviven al giro de pantalla, pero se pierden al cerrar la app. En el punto 3 lo cambiaremos por Room **sin tocar el resto de clases**.

### 3. ViewModel

```kotlin
// ui/TareaViewModel.kt
class TareaViewModel : ViewModel() {

    private val repositorio = TareaRepository

    // Estado que la vista puede observar (solo lectura)
    val tareas: LiveData<List<Tarea>> = repositorio.tareas

    // Estado derivado: se recalcula solo cada vez que cambia la lista
    val pendientes: LiveData<Int> = tareas.map { lista ->
        lista.count { !it.hecha }
    }

    // Eventos que la vista puede comunicar
    fun anadirTarea(titulo: String): Boolean {
        if (titulo.isBlank()) return false
        repositorio.insertar(titulo.trim())
        return true
    }

    fun cambiarEstado(tarea: Tarea) {
        repositorio.cambiarEstado(tarea)
    }
}
```

- El ViewModel **no tiene ninguna referencia a vistas ni a `Context`**.
- **`tareas.map { ... }`** (función de `androidx.lifecycle`) crea un **`LiveData` derivado**: cada vez que cambia `tareas`, se recalcula `pendientes`. Así la vista no tiene que contar nada: solo muestra lo que recibe.
- La **validación** (título vacío) está en el ViewModel, no en el fragmento: es lógica, no interfaz. El método devuelve `true` o `false` para que la vista sepa si debe mostrar un error.

### 4. Vista: el layout de cada tarea y el adaptador

`res/layout/item_tarea.xml`:

```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="horizontal"
    android:gravity="center_vertical"
    android:padding="12dp">

    <CheckBox
        android:id="@+id/cbHecha"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:clickable="false"
        android:focusable="false" />

    <TextView
        android:id="@+id/tvTitulo"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_weight="1"
        android:layout_marginStart="8dp"
        android:textSize="18sp" />
</LinearLayout>
```

El `CheckBox` no es pulsable por sí mismo (`clickable="false"`): el clic se recoge en toda la fila y se envía al ViewModel, que es quien decide el nuevo estado.

`ui/TareaAdapter.kt`, con lo que ya sabes de RecyclerView y callbacks (UT02, punto 5):

```kotlin
class TareaAdapter(
    private val alPulsar: (Tarea) -> Unit          // callback hacia el fragmento
) : RecyclerView.Adapter<TareaAdapter.TareaViewHolder>() {

    private var tareas: List<Tarea> = emptyList()

    fun actualizar(nuevas: List<Tarea>) {
        tareas = nuevas
        notifyDataSetChanged()
    }

    class TareaViewHolder(val binding: ItemTareaBinding) :
        RecyclerView.ViewHolder(binding.root)

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): TareaViewHolder {
        val binding = ItemTareaBinding.inflate(
            LayoutInflater.from(parent.context), parent, false
        )
        return TareaViewHolder(binding)
    }

    override fun onBindViewHolder(holder: TareaViewHolder, position: Int) {
        val tarea = tareas[position]
        with(holder.binding) {
            tvTitulo.text = tarea.titulo
            cbHecha.isChecked = tarea.hecha
            root.setOnClickListener { alPulsar(tarea) }
        }
    }

    override fun getItemCount() = tareas.size
}
```

> 💡 `notifyDataSetChanged()` redibuja toda la lista. Es suficiente para este ejemplo; en los enlaces web de la UT02 (punto 5) tienes `ListAdapter` y `DiffUtil`, que solo redibujan los elementos que cambian.

### 5. Vista: la pantalla principal

`res/layout/fragment_first.xml`:

```xml
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="16dp">

    <TextView
        android:id="@+id/tvPendientes"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:textSize="16sp"
        android:textStyle="bold"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/rvTareas"
        android:layout_width="0dp"
        android:layout_height="0dp"
        android:layout_marginTop="8dp"
        app:layout_constraintTop_toBottomOf="@id/tvPendientes"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />
</androidx.constraintlayout.widget.ConstraintLayout>
```

En `strings.xml` añade:

```xml
<string name="pendientes">Tareas pendientes: %1$d</string>
```

`ui/FirstFragment.kt`:

```kotlin
class FirstFragment : Fragment() {

    private var _binding: FragmentFirstBinding? = null
    private val binding get() = _binding!!

    // ViewModel compartido: pertenece a la actividad, no a este fragmento
    private val viewModel: TareaViewModel by activityViewModels()

    override fun onCreateView(
        inflater: LayoutInflater, container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View {
        _binding = FragmentFirstBinding.inflate(inflater, container, false)
        return binding.root
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)

        // Evento: al pulsar una tarea, se lo comunicamos al ViewModel
        val adapter = TareaAdapter { tarea -> viewModel.cambiarEstado(tarea) }
        binding.rvTareas.layoutManager = LinearLayoutManager(requireContext())
        binding.rvTareas.adapter = adapter

        // Estado: la lista y el contador se actualizan solos
        viewModel.tareas.observe(viewLifecycleOwner) { lista ->
            adapter.actualizar(lista)
        }
        viewModel.pendientes.observe(viewLifecycleOwner) { numero ->
            binding.tvPendientes.text = getString(R.string.pendientes, numero)
        }
    }

    override fun onDestroyView() {
        super.onDestroyView()
        _binding = null
    }
}
```

Fíjate en lo que **no** hace este fragmento: no guarda la lista, no cuenta las pendientes, no decide si una tarea está hecha. Solo **conecta** el RecyclerView con el ViewModel en ambos sentidos.

### 6. Vista: la pantalla de alta

`res/layout/fragment_second.xml`: un `EditText` (`etTitulo`, con `android:hint="Título de la tarea"`) y un `Button` (`btnGuardar`) en un `ConstraintLayout` o `LinearLayout` vertical.

En `strings.xml`:

```xml
<string name="error_titulo_vacio">Escribe un título</string>
```

`ui/SecondFragment.kt` (solo cambia `onViewCreated`; el resto es igual que en `FirstFragment`):

```kotlin
class SecondFragment : Fragment() {

    private var _binding: FragmentSecondBinding? = null
    private val binding get() = _binding!!

    // El MISMO ViewModel que usa FirstFragment
    private val viewModel: TareaViewModel by activityViewModels()

    // onCreateView y onDestroyView: igual que en FirstFragment

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)

        binding.btnGuardar.setOnClickListener {
            val titulo = binding.etTitulo.text.toString()
            if (viewModel.anadirTarea(titulo)) {
                findNavController().popBackStack()        // volvemos a la lista
            } else {
                binding.etTitulo.error = getString(R.string.error_titulo_vacio)
            }
        }
    }
}
```

`SecondFragment` **no le pasa la tarea nueva a `FirstFragment`**: la añade al ViewModel compartido, el ViewModel la entrega al repositorio, el repositorio actualiza su `LiveData`… y `FirstFragment`, que está observando, se entera solo al volver. Es el flujo unidireccional en acción.

### 7. La actividad: el FAB

En `MainActivity`, además de lo que ya traía la plantilla (apartado 1.1), el FAB navega a la pantalla de alta y solo se muestra en la lista:

```kotlin
binding.fab.setOnClickListener {
    navController.navigate(R.id.action_FirstFragment_to_SecondFragment)
}

// Mostramos el FAB solo en la pantalla principal
navController.addOnDestinationChangedListener { _, destino, _ ->
    if (destino.id == R.id.FirstFragment) binding.fab.show() else binding.fab.hide()
}
```

`addOnDestinationChangedListener` se ejecuta cada vez que el `NavController` cambia de destino. Así evitamos que el usuario pulse el FAB estando ya en la pantalla de alta.

Por último, en `strings.xml`, cambia los títulos de los destinos (`first_fragment_label` y `second_fragment_label`) por **Mis tareas** y **Nueva tarea**, y elimina de `fragment_first.xml` y `fragment_second.xml` el texto y los botones que traía la plantilla (y su código en los fragmentos).

### 8. Pruébalo

1. Añade tres o cuatro tareas y marca alguna como hecha: el contador de pendientes se actualiza solo.
2. **Gira el dispositivo** en cualquiera de las dos pantallas: no se pierde nada.
3. Cierra la app completamente (desde *Recientes*) y vuelve a abrirla: **las tareas han desaparecido**. Es lo esperado: el repositorio guarda los datos en memoria. Lo resolveremos en el punto 3 con Room.

---

## Recorrido de un evento por las capas

Repasemos qué ocurre cuando el usuario toca una tarea:

```mermaid
sequenceDiagram
    actor U as Usuario
    participant F as FirstFragment
    participant VM as TareaViewModel
    participant R as TareaRepository

    U->>F: toca la tarea "Comprar pan"
    F->>VM: cambiarEstado(tarea)
    VM->>R: cambiarEstado(tarea)
    R->>R: _tareas.value = lista nueva
    R-->>VM: tareas (LiveData) cambia
    VM-->>VM: pendientes se recalcula
    VM-->>F: avisa a los observadores
    F->>F: adapter.actualizar(lista)<br/>tvPendientes.text = ...
```

Los **eventos** bajan por las flechas continuas (Vista → ViewModel → Repositorio) y el **estado** vuelve por las discontinuas (Repositorio → ViewModel → Vista). Nadie se salta una capa y nadie modifica datos que no le pertenecen.

---

## Ventajas de MVVM

| Ventaja | Por qué |
|---------|---------|
| **Resistente a los cambios de configuración** | El estado vive en el ViewModel, no en la actividad. |
| **Sin fugas de memoria** | El ViewModel no conoce la vista, y LiveData elimina los observadores al destruirse esta. |
| **Interfaz siempre coherente** | La vista refleja en todo momento el estado observado; no hay que acordarse de actualizarla. |
| **Código más fácil de mantener** | Cada clase tiene una responsabilidad clara y es más pequeña. |
| **Más fácil de probar** | El ViewModel y el repositorio son clases Kotlin normales que se pueden probar sin emulador. |
| **Fácil de ampliar** | Se puede cambiar la fuente de datos (memoria → Room → red) tocando solo el repositorio. |

> 💡 **¿Y StateFlow?** En la documentación actual de Android verás muchos ejemplos de ViewModel que exponen el estado con `StateFlow` (de las corrutinas de Kotlin) en lugar de `LiveData`. Ambos cumplen la misma función en MVVM. En este curso usamos `LiveData` porque es más sencillo, respeta el ciclo de vida sin código adicional y Room puede devolver directamente consultas como `LiveData`, que es lo que haremos en el punto 3.

---

## ✍️ Para practicar

Amplía el proyecto **MisTareas**:

1. **Borrar tareas.** Añade al repositorio un método `eliminar(tarea: Tarea)` y al ViewModel un método `eliminarTarea(tarea: Tarea)`. Haz que una **pulsación larga** sobre una tarea la elimine (añade al adaptador un segundo callback `alMantenerPulsado`). Pista: `root.setOnLongClickListener { alMantenerPulsado(tarea); true }`.
2. **Confirmación.** Antes de eliminar, muestra un diálogo de confirmación (UT02, punto 3). ¿Dónde debe ir el código del diálogo: en el fragmento o en el ViewModel? Razónalo.
3. **Completadas.** Añade al ViewModel un `LiveData<Int>` derivado `completadas` y muéstralo junto a las pendientes.
4. **Borrar completadas.** Añade al menú de opciones de la actividad la opción **Borrar completadas**. Al pulsarla, la actividad debe llamar al ViewModel compartido (en la actividad se obtiene con `by viewModels()`, que devuelve el mismo que `activityViewModels()` en los fragmentos).
5. **Comprueba la arquitectura.** Busca en tu código: ¿hay alguna referencia a `Context`, `View`, `Fragment` o `Activity` en `TareaViewModel` o `TareaRepository`? Si la hay, refactoriza.
6. **Reto: editar.** Haz que al tocar el **título** de una tarea se navegue a `SecondFragment` para editarla. Pista: pasa el `id` de la tarea como argumento de navegación (consulta *Cómo pasar datos entre destinos* en "Para saber más") y añade al ViewModel `buscarTarea(id)` y `actualizarTitulo(id, titulo)`.

---

## ✅ Autoevaluación

**1. Indica qué componente de MVVM es cada clase de MisTareas: `Tarea`, `TareaRepository`, `TareaViewModel`, `FirstFragment`, `item_tarea.xml`.**

<details>
<summary>Ver respuesta</summary>

- Modelo: `Tarea` y `TareaRepository`.
- ViewModel: `TareaViewModel`.
- Vista: `FirstFragment` e `item_tarea.xml` (también `TareaAdapter`, que forma parte de la interfaz).
</details>

**2. ¿Cuál es la diferencia fundamental entre un Presenter (MVP) y un ViewModel (MVVM)?**

<details>
<summary>Ver respuesta</summary>

El Presenter tiene una referencia a la vista y le ordena qué mostrar. El ViewModel no conoce la vista: publica su estado en `LiveData` y es la vista la que se suscribe. Por eso el ViewModel no se ve afectado cuando la vista se destruye y se recrea.
</details>

**3. ¿Para qué sirve el repositorio, si el ViewModel podría guardar directamente la lista de tareas?**

<details>
<summary>Ver respuesta</summary>

Separa el origen de los datos del resto de la app. El ViewModel no sabe si los datos están en memoria, en una base de datos o en internet, así que se puede cambiar la fuente (por ejemplo, a Room) modificando solo el repositorio. Además, es la fuente única de verdad de los datos.
</details>

**4. ¿Por qué el repositorio asigna una lista nueva (`_tareas.value = ...`) en lugar de añadir el elemento a la lista existente?**

<details>
<summary>Ver respuesta</summary>

Porque `LiveData` solo avisa a sus observadores cuando se asigna un valor nuevo. Si se modificara la lista por dentro, el valor seguiría siendo el mismo objeto y la interfaz no se actualizaría. Además, trabajar con datos inmutables evita modificaciones fuera del propietario.
</details>

**5. ¿Qué hace `by activityViewModels()` y por qué lo usamos en los dos fragmentos?**

<details>
<summary>Ver respuesta</summary>

Obtiene un ViewModel cuyo propietario es la actividad que contiene el fragmento. Como los dos fragmentos están en la misma actividad, reciben la misma instancia y comparten los datos sin pasárselos entre ellos.
</details>

**6. ¿Qué es `pendientes` en `TareaViewModel` y por qué no se calcula en el fragmento?**

<details>
<summary>Ver respuesta</summary>

Es un `LiveData` derivado de `tareas` mediante `map`: se recalcula automáticamente cada vez que cambia la lista. Se calcula en el ViewModel porque es lógica de la pantalla, no interfaz; el fragmento solo muestra el resultado.
</details>

**7. Tras añadir varias tareas, cierras la app desde *Recientes* y la vuelves a abrir. ¿Qué ocurre y por qué?**

<details>
<summary>Ver respuesta</summary>

Las tareas han desaparecido. El repositorio guarda los datos en memoria, y al cerrar la app el proceso termina. El ViewModel protege frente a cambios de configuración, no frente al cierre de la app. Para conservarlos hace falta persistencia (Room).
</details>

**8. ¿Dónde debe ir la validación de que el título de una tarea no esté vacío? ¿Y el mensaje de error que ve el usuario?**

<details>
<summary>Ver respuesta</summary>

La validación, en el ViewModel, porque es lógica. Mostrar el mensaje de error (`etTitulo.error = ...`) corresponde a la vista, que actúa según el resultado que devuelve el ViewModel.
</details>

---

## 📚 Para saber más

- [Guía de arquitectura de apps](https://developer.android.com/topic/architecture?hl=es-419) (developer.android.com)
- [ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel?hl=es-419) (developer.android.com)
- [Cómo almacenar datos en ViewModel](https://developer.android.com/codelabs/basic-android-kotlin-training-viewmodel?hl=es-419#0) (codelab de developer.android.com)
- [Cómo pasar datos entre destinos](https://developer.android.com/guide/navigation/use-graph/pass-data?hl=es-419) (developer.android.com)

---

[⬅️ 2.1 Componentes de la arquitectura Android](02-1-componentes-arquitectura.md) · [Índice de la unidad](../README.md#ut03--desarrollo-de-aplicaciones-para-dispositivos-móviles-persistencia-sensores)
