# 2.2 El modelo MVVM

> **Unidad 3 · Desarrollo de aplicaciones para dispositivos móviles. Persistencia, sensores**
> Módulo: Programación multimedia y dispositivos móviles (2º DAM)

## Objetivos

Al terminar este apartado deberías ser capaz de:

- Identificar los componentes del patrón MVVM y la responsabilidad de cada uno.
- Implementar un repositorio que actúe como fuente única de verdad.
- Crear un ViewModel que exponga estado observable, incluido estado derivado con `map`.
- Compartir un ViewModel entre varios fragmentos de una misma actividad.
- Seguir el recorrido de un evento y del estado a través de las capas de la app.
- Explicar el patrón Observador y cómo lo implementa `LiveData` teniendo en cuenta el ciclo de vida.
- Elegir la forma adecuada de implementar un `LiveData`: `MutableLiveData`, `map`, `switchMap`, `MediatorLiveData` o una subclase propia.

---

En el apartado anterior vimos los principios de la arquitectura recomendada y los componentes Lifecycle, LiveData y ViewModel. Ahora los juntamos en un patrón completo: **MVVM, Modelo-Vista-ViewModel**, y lo aplicamos a una app construida sobre la plantilla **Basic Activity** del punto 1.

---

## 1. Los tres componentes de MVVM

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

### 1.1 El repositorio

El **repositorio** (patrón *Repository*) es la puerta de entrada a los datos. El ViewModel no sabe si los datos vienen de memoria, de una base de datos o de internet: solo habla con el repositorio.

Esto tiene una consecuencia muy práctica, que aprovecharemos en el punto 3: **podemos cambiar dónde se guardan los datos sin tocar ni el ViewModel ni la vista**. Hoy guardaremos las tareas en memoria; mañana, en Room. Solo cambiará el repositorio.

---

## 2. Ejemplo completo: MisTareas

Vamos a construir una lista de tareas sencilla:

- **Pantalla principal** (`FirstFragment`): muestra la lista de tareas y cuántas quedan pendientes. Al tocar una tarea, se marca o desmarca como hecha.
- **Pantalla de alta** (`SecondFragment`): un campo de texto y un botón para añadir una tarea.
- El **FAB** de la actividad lleva a la pantalla de alta.

Las dos pantallas **comparten los datos** a través de un ViewModel común.

### 2.1 Preparar el proyecto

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

### 2.2 Modelo: la clase de datos

```kotlin
// data/Tarea.kt
data class Tarea(
    val id: Int,
    val titulo: String,
    val hecha: Boolean = false
)
```

Es una `data class` **inmutable** (todas sus propiedades son `val`). Para "modificar" una tarea crearemos una copia con `copy()`. Trabajar con datos inmutables evita que alguien cambie una tarea sin pasar por su propietario.

### 2.3 Modelo: el repositorio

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

### 2.4 ViewModel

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

### 2.5 Vista: el layout de cada tarea y el adaptador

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

### 2.6 Vista: la pantalla principal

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

### 2.7 Vista: la pantalla de alta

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

### 2.8 La actividad: el FAB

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

### 2.9 Pruébalo

1. Añade tres o cuatro tareas y marca alguna como hecha: el contador de pendientes se actualiza solo.
2. **Gira el dispositivo** en cualquiera de las dos pantallas: no se pierde nada.
3. Cierra la app completamente (desde *Recientes*) y vuelve a abrirla: **las tareas han desaparecido**. Es lo esperado: el repositorio guarda los datos en memoria. Lo resolveremos en el punto 3 con Room.

---

## 3. Recorrido de un evento por las capas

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

## 4. El patrón observable. Implementación de los LiveData

En el recorrido anterior aparece varias veces la misma idea: **"avisa a los observadores"**. Nadie llama a `FirstFragment` para decirle que pinte la lista: el fragmento se ha **suscrito** al `LiveData` y recibe el aviso cuando cambia. Esa idea tiene nombre: es el **patrón Observador**, y es la pieza que hace funcionar MVVM.

### 4.1 El patrón Observador (*Observer*)

Es un patrón de diseño **de comportamiento** clásico (uno de los 23 del libro *Design Patterns* de Gamma, Helm, Johnson y Vlissides, la "Banda de los Cuatro"). Resuelve este problema:

> Un objeto cambia de estado y otros objetos **necesitan enterarse**, pero no queremos que el primero **conozca** a los demás.

Participan dos papeles:

| Papel | También llamado | Responsabilidad |
|-------|-----------------|-----------------|
| **Observable** | Sujeto (*Subject*) | Guarda el dato y una **lista de observadores**. Permite **suscribirse** y **cancelar la suscripción**, y **notifica** a todos cuando el dato cambia. |
| **Observador** | *Observer*, suscriptor | Se suscribe al observable y **reacciona** cada vez que recibe una notificación. |

```mermaid
classDiagram
    class Observable~T~ {
        -observadores: List~Observador~
        +valor: T
        +suscribir(o: Observador)
        +cancelar(o: Observador)
        -notificar()
    }
    class Observador~T~ {
        <<interface>>
        +alCambiar(valor: T)
    }
    Observable~T~ o-- "0..*" Observador~T~ : notifica a
```

Una analogía: un canal de vídeos (observable) y sus suscriptores (observadores). El canal no sabe quiénes son ni qué harán con el aviso; solo sabe que tiene una lista y que, cuando publica algo, avisa a todos. Cualquiera puede suscribirse o darse de baja sin que el canal cambie.

#### Un observable hecho a mano

Para entender qué hace `LiveData` por dentro, programemos un observable sencillo en Kotlin puro (puedes probarlo en un fichero `.kt` con una función `main`, sin Android):

```kotlin
// El observador: una interfaz con un único método (fun interface → admite lambdas)
fun interface Observador<T> {
    fun alCambiar(valor: T)
}

// El observable: guarda un valor y una lista de observadores
class Observable<T>(valorInicial: T) {

    private val observadores = mutableListOf<Observador<T>>()

    var valor: T = valorInicial
        set(nuevo) {
            field = nuevo
            notificar()                 // cada cambio avisa a todos
        }

    fun suscribir(observador: Observador<T>) {
        observadores.add(observador)
        observador.alCambiar(valor)     // el nuevo suscriptor recibe el valor actual
    }

    fun cancelar(observador: Observador<T>) {
        observadores.remove(observador)
    }

    private fun notificar() {
        observadores.forEach { it.alCambiar(valor) }
    }
}

fun main() {
    val temperatura = Observable(20)

    val pantalla = Observador<Int> { println("Pantalla: $it ºC") }
    temperatura.suscribir(pantalla)
    temperatura.suscribir { if (it > 30) println("¡Alerta de calor!") }

    temperatura.valor = 25
    temperatura.valor = 32

    temperatura.cancelar(pantalla)
    temperatura.valor = 18              // la pantalla ya no se entera
}
```

Salida:

```
Pantalla: 20 ºC
Pantalla: 25 ºC
Pantalla: 32 ºC
¡Alerta de calor!
```

Fíjate en que `Observable` **no sabe nada** de pantallas ni de alertas: solo recorre su lista. Es la misma relación que hay entre el ViewModel y la vista en MVVM.

#### El problema en Android

Imagina que usamos este `Observable` en un fragmento: `FirstFragment` se suscribe en `onViewCreated()` y pinta en `binding.tvPendientes`. Al navegar a otro destino, la vista del fragmento se destruye… pero **el observador sigue en la lista**. En el siguiente cambio:

- intentará escribir en una vista que ya no existe (o en un `binding` nulo → **la app se cierra**), y
- el observable mantiene en memoria al observador, y con él al fragmento (**fuga de memoria**).

La solución sería acordarse de llamar a `cancelar()` en `onDestroyView()` de cada pantalla, sin olvidar ninguna. Es justo el tipo de código repetitivo y propenso a errores que los componentes de arquitectura vienen a eliminar.

### 4.2 LiveData: un observable consciente del ciclo de vida

`LiveData` es una implementación del patrón Observador que, además, **conoce el ciclo de vida** de sus observadores gracias al componente **Lifecycle** (apartado 2.1). Si comparamos con nuestra clase:

| Nuestro `Observable` | `LiveData` | Diferencia |
|----------------------|------------|------------|
| `valor` | `value` | Igual, pero solo se puede modificar en `MutableLiveData`. |
| `Observador<T>` | `Observer<T>` | Interfaz de un solo método; por eso admite lambdas (conversión SAM). |
| `suscribir(o)` | `observe(owner, o)` | Recibe además un **`LifecycleOwner`**: el observador queda **ligado a su ciclo de vida**. |
| `cancelar(o)` | `removeObserver(o)` | **Casi nunca hace falta**: LiveData elimina el observador solo cuando su `owner` llega a `DESTROYED`. |
| `notificar()` a todos | Notifica solo a los **observadores activos** | Un observador es activo si su `owner` está en `STARTED` o `RESUMED`. |

Esto da a LiveData tres comportamientos que conviene conocer bien:

1. **Los observadores inactivos no reciben avisos.** Si el fragmento está detenido (la app en segundo plano), los cambios no se le entregan. No se pinta nada que nadie esté viendo.
2. **Al volver a estar activo, recibe el último valor.** Al regresar a la app, el observador recibe **una sola vez** el valor más reciente, aunque mientras tanto haya habido diez cambios.
3. **Un observador nuevo recibe el valor actual nada más suscribirse.** Por eso, al girar el dispositivo, la vista recreada se pinta inmediatamente con el estado que guardaba el ViewModel. Nuestro `Observable` hacía lo mismo en `suscribir()`.

#### `setValue` y `postValue`

Ya los vimos en el apartado 2.1; ahora entendemos mejor la diferencia:

- `value = x` (`setValue`) cambia el valor y **notifica inmediatamente**. Solo puede llamarse desde el **hilo principal**.
- `postValue(x)` **encarga** el cambio al hilo principal para más adelante. Se usa desde hilos secundarios. Si se llama varias veces antes de que se procese, **solo se entrega el último valor**.

#### `observeForever`: la excepción

`observeForever(observer)` suscribe un observador **sin ciclo de vida**: está siempre activo y **nunca se elimina solo**. Es como nuestro `Observable` hecho a mano, así que obliga a llamar a `removeObserver()`. Solo se usa fuera de actividades y fragmentos (por ejemplo, en pruebas). En la vista, usa siempre `observe(viewLifecycleOwner) { ... }`.

> ⚠️ **LiveData guarda estado, no eventos.** Como un observador nuevo recibe siempre el último valor, LiveData no es adecuado para avisos que deben ocurrir **una sola vez** (mostrar una *Snackbar*, navegar a otra pantalla): al girar el dispositivo, el aviso se repetiría. Por eso en MisTareas el resultado de `anadirTarea()` se devuelve como `Boolean` y no en un `LiveData`.

### 4.3 Formas de implementar LiveData en MVVM

#### a) `MutableLiveData` privado y `LiveData` público

Es la forma básica, la que hemos usado en `TareaRepository`: el propietario modifica el `MutableLiveData` privado y expone un `LiveData` de solo lectura.

```kotlin
private val _tareas = MutableLiveData<List<Tarea>>(emptyList())
val tareas: LiveData<List<Tarea>> = _tareas
```

#### b) Transformaciones: `map` y `switchMap`

Crean un `LiveData` **derivado** de otro, que se actualiza solo cuando cambia el original. Ambas funciones son extensiones de `androidx.lifecycle`.

| Función | Qué hace | Ejemplo |
|---------|----------|---------|
| `map { }` | Transforma **cada valor** del origen en otro valor. | De la lista de tareas, obtener el número de pendientes. |
| `switchMap { }` | Para cada valor del origen, **cambia a otro `LiveData`** y emite lo que emita este. | Del id seleccionado, obtener el `LiveData` con esa tarea de la base de datos. |

```kotlin
// map: ya lo usamos en TareaViewModel
val pendientes: LiveData<Int> = tareas.map { lista -> lista.count { !it.hecha } }

// switchMap: cuando cambia el id, se observa otra consulta del repositorio
private val idSeleccionado = MutableLiveData<Int>()
val tareaSeleccionada: LiveData<Tarea> = idSeleccionado.switchMap { id ->
    repositorio.buscarTarea(id)          // devuelve un LiveData<Tarea>
}
```

`switchMap` cobrará todo su sentido en el punto 3, cuando las consultas a **Room** devuelvan directamente un `LiveData`.

> 💡 Un `LiveData` derivado solo calcula sus valores **mientras alguien lo observa**. Si ningún fragmento observa `pendientes`, el recuento no se hace.

#### c) `MediatorLiveData`: combinar varias fuentes

`map` y `switchMap` derivan de **un** origen. Cuando un dato depende de **varios** `LiveData`, se usa `MediatorLiveData`, que puede observar varias fuentes con `addSource()`.

Ejemplo: en MisTareas, mostrar u ocultar las tareas ya hechas. La lista visible depende de **dos** fuentes: las tareas y el filtro.

```kotlin
// En TareaViewModel
private val _soloPendientes = MutableLiveData(false)
val soloPendientes: LiveData<Boolean> = _soloPendientes

val tareasVisibles: LiveData<List<Tarea>> = MediatorLiveData<List<Tarea>>().apply {
    fun recalcular() {
        val lista = tareas.value.orEmpty()
        value = if (_soloPendientes.value == true) lista.filter { !it.hecha } else lista
    }
    addSource(tareas) { recalcular() }           // cambia la lista → recalcula
    addSource(_soloPendientes) { recalcular() }  // cambia el filtro → recalcula
}

fun alternarFiltro() {
    _soloPendientes.value = !(_soloPendientes.value ?: false)
}
```

La vista pasa a observar `tareasVisibles` en lugar de `tareas`, y no necesita saber nada del filtrado.

#### d) Un `LiveData` propio: `onActive()` y `onInactive()`

También podemos **heredar de `LiveData`** para convertir cualquier fuente de datos en observable. `LiveData` nos avisa con dos métodos:

- `onActive()`: pasa de **ningún** observador activo a **al menos uno**. Momento de **empezar** a obtener datos.
- `onInactive()`: ya **no queda** ningún observador activo. Momento de **dejar** de obtenerlos (y ahorrar batería).

Como ejemplo, y como adelanto de los **sensores** que dan nombre a la unidad, un `LiveData` que publica la luz ambiente medida por el sensor de luz del dispositivo:

```kotlin
class LuzLiveData(context: Context) : LiveData<Float>(), SensorEventListener {

    private val sensorManager =
        context.getSystemService(Context.SENSOR_SERVICE) as SensorManager
    private val sensorLuz: Sensor? = sensorManager.getDefaultSensor(Sensor.TYPE_LIGHT)

    // Hay alguien mirando: empezamos a escuchar el sensor
    override fun onActive() {
        sensorLuz?.let {
            sensorManager.registerListener(this, it, SensorManager.SENSOR_DELAY_NORMAL)
        }
    }

    // Ya nadie mira (la app pasa a segundo plano): dejamos de escuchar
    override fun onInactive() {
        sensorManager.unregisterListener(this)
    }

    // Cada lectura del sensor se publica como nuevo valor
    override fun onSensorChanged(event: SensorEvent) {
        value = event.values[0]          // luz en lux
    }

    override fun onAccuracyChanged(sensor: Sensor?, accuracy: Int) = Unit
}
```

Y en un fragmento:

```kotlin
LuzLiveData(requireContext().applicationContext).observe(viewLifecycleOwner) { lux ->
    binding.tvLuz.text = getString(R.string.luz_lux, lux)
}
```

con este texto en `strings.xml`:

```xml
<string name="luz_lux">Luz ambiente: %1$.1f lx</string>
```

- El sensor solo está encendido **mientras la pantalla está visible**: lo gestiona LiveData con el ciclo de vida, sin que la vista tenga que hacer nada.
- Se le pasa `applicationContext` (y no la actividad) para no retener una actividad destruida.
- En el emulador puedes simular el sensor en *Extended controls (⋯) › Virtual sensors › Additional sensors › Light*.

> 📝 Por simplicidad, aquí la vista crea el `LuzLiveData` directamente. En una app completa, esta fuente de datos se ofrecería a través del repositorio, como cualquier otra.

### 4.4 Resumen

| Necesito… | Uso |
|-----------|-----|
| Un dato que solo modifica su propietario | `MutableLiveData` privado + `LiveData` público |
| Un dato calculado a partir de otro | `map` |
| Un dato que depende de otro `LiveData` que cambia | `switchMap` |
| Un dato que depende de varias fuentes | `MediatorLiveData` |
| Convertir una fuente externa (sensor, ubicación…) en observable | Heredar de `LiveData` con `onActive()` / `onInactive()` |

---

## 5. Ventajas de MVVM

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

## 6. Practica

Amplía el proyecto **MisTareas**:

1. **Borrar tareas.** Añade al repositorio un método `eliminar(tarea: Tarea)` y al ViewModel un método `eliminarTarea(tarea: Tarea)`. Haz que una **pulsación larga** sobre una tarea la elimine (añade al adaptador un segundo callback `alMantenerPulsado`). Pista: `root.setOnLongClickListener { alMantenerPulsado(tarea); true }`.
2. **Confirmación.** Antes de eliminar, muestra un diálogo de confirmación (UT02, punto 3). ¿Dónde debe ir el código del diálogo: en el fragmento o en el ViewModel? Razónalo.
3. **Completadas.** Añade al ViewModel un `LiveData<Int>` derivado `completadas` y muéstralo junto a las pendientes.
4. **Borrar completadas.** Añade al menú de opciones de la actividad la opción **Borrar completadas**. Al pulsarla, la actividad debe llamar al ViewModel compartido (en la actividad se obtiene con `by viewModels()`, que devuelve el mismo que `activityViewModels()` en los fragmentos).
5. **Comprueba la arquitectura.** Busca en tu código: ¿hay alguna referencia a `Context`, `View`, `Fragment` o `Activity` en `TareaViewModel` o `TareaRepository`? Si la hay, refactoriza.
6. **Filtro de pendientes.** Implementa en `TareaViewModel` el filtro `tareasVisibles` con `MediatorLiveData` (apartado 4.3) y añade al menú de opciones la opción **Mostrar solo pendientes / Mostrar todas**, que llame a `alternarFiltro()`. Haz que `FirstFragment` observe `tareasVisibles`.
7. **Observable a mano.** En un fichero Kotlin con `main`, copia la clase `Observable` del apartado 4.1 y añade un método `suscribirUnaVez(o)` que notifique al observador **solo el primer cambio** y después cancele su suscripción.
8. **Sensor de luz.** En un proyecto nuevo, crea `LuzLiveData` y muestra la luz en un `TextView`. Añade un `Log.d` en `onActive()` y `onInactive()` y comprueba en el Logcat cuándo se enciende y se apaga el sensor al pulsar *Inicio* y volver. Simula distintos valores con los sensores virtuales del emulador.
9. **Reto: editar.** Haz que al tocar el **título** de una tarea se navegue a `SecondFragment` para editarla. Pista: pasa el `id` de la tarea como argumento de navegación (consulta *Cómo pasar datos entre destinos* en "Para saber más") y añade al ViewModel `buscarTarea(id)` y `actualizarTitulo(id, titulo)`.

---

## 7. Autoevaluación

1. Indica qué componente de MVVM es cada clase de MisTareas: `Tarea`, `TareaRepository`, `TareaViewModel`, `FirstFragment`, `item_tarea.xml`.
2. ¿Cuál es la diferencia fundamental entre un Presenter (MVP) y un ViewModel (MVVM)?
3. ¿Para qué sirve el repositorio, si el ViewModel podría guardar directamente la lista de tareas?
4. ¿Por qué el repositorio asigna una lista nueva (`_tareas.value = ...`) en lugar de añadir el elemento a la lista existente?
5. ¿Qué hace `by activityViewModels()` y por qué lo usamos en los dos fragmentos?
6. ¿Qué es `pendientes` en `TareaViewModel` y por qué no se calcula en el fragmento?
7. Tras añadir varias tareas, cierras la app desde *Recientes* y la vuelves a abrir. ¿Qué ocurre y por qué?
8. ¿Dónde debe ir la validación de que el título de una tarea no esté vacío? ¿Y el mensaje de error que ve el usuario?
9. ¿Qué dos papeles intervienen en el patrón Observador y qué responsabilidad tiene cada uno?
10. ¿Qué problema tendría en Android un observable "clásico" como el del apartado 4.1, y cómo lo resuelve `LiveData`?
11. ¿Cuándo es activo un observador de `LiveData`? ¿Qué recibe al pasar de inactivo a activo?
12. ¿Por qué `LiveData` no es adecuado para avisos que deben mostrarse una sola vez, como una *Snackbar*?
13. ¿Qué diferencia hay entre `map`, `switchMap` y `MediatorLiveData`? Pon un ejemplo de cada uno.
14. En un `LiveData` propio, ¿para qué sirven `onActive()` y `onInactive()`?

---

## 📚 Para saber más (documentación oficial)

- [Guía de arquitectura de apps](https://developer.android.com/topic/architecture?hl=es-419) · Principios, capas y prácticas recomendadas por Google.
- [LiveData](https://developer.android.com/topic/libraries/architecture/livedata?hl=es-419) · Cómo crear, observar, transformar y combinar objetos `LiveData`, y cómo heredar de él.
- [ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel?hl=es-419) · Ciclo de vida del ViewModel, su propietario y cómo obtenerlo.
- [Cómo almacenar datos en ViewModel](https://developer.android.com/codelabs/basic-android-kotlin-training-viewmodel?hl=es-419#0) · Codelab práctico para guardar y recuperar datos en un ViewModel.
- [Cómo pasar datos entre destinos](https://developer.android.com/guide/navigation/use-graph/pass-data?hl=es-419) · Argumentos de navegación para enviar datos de un fragmento a otro.

---

⬅️ [2.1 Componentes de la arquitectura Android](02-1-componentes-arquitectura.md) · 🏠 [Índice](../README.md) · ➡️ [3.1 SQLite y Room](03-1-sqlite-y-room.md)
