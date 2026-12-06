# 2.1 Componentes de la arquitectura Android

> **Unidad 3 · Desarrollo de aplicaciones para dispositivos móviles. Persistencia, sensores**
> Módulo: Programación multimedia y dispositivos móviles (2º DAM)

## Objetivos

Al terminar este apartado deberías ser capaz de:

- Explicar por qué una app Android necesita una arquitectura que resista la destrucción y recreación de sus pantallas.
- Comparar los patrones MVC y MVP y reconocer sus limitaciones en Android.
- Enunciar los principios de la arquitectura recomendada: separación de responsabilidades, interfaz basada en modelos de datos, fuente única de verdad y flujo unidireccional.
- Usar los componentes Lifecycle, LiveData y ViewModel en actividades y fragmentos.
- Elegir el propietario de un ViewModel con `viewModels()` o `activityViewModels()`.

---

Para afrontar con éxito el desarrollo de una aplicación y facilitar su crecimiento es necesario dar una **organización coherente** a sus diferentes partes o componentes. Los **patrones de diseño arquitectónico** abordan precisamente este problema: describen cómo organizar los componentes de software, cómo interactúan entre ellos y qué restricciones de uso tienen.

En Android, además, hay que tener en cuenta algo que no ocurre en una aplicación de escritorio:

- Una app se compone de **actividades, fragmentos, servicios**, etc., gestionados por un sistema con **recursos limitados**.
- El usuario **alterna constantemente entre aplicaciones**: recibe una llamada, abre la cámara, vuelve…
- El sistema puede **destruir y recrear** una actividad en cualquier momento: al **girar el dispositivo**, al cambiar el idioma o el tema, o al **eliminar el proceso** por falta de memoria.

Por tanto, a la organización de los componentes hay que sumar una exigencia: **la app debe seguir funcionando correctamente aunque el sistema destruya y recree sus pantallas sin avisar**.

---

## 1. De dónde venimos: MVC y MVP

Hasta 2017 no había ninguna recomendación oficial de arquitectura para Android, así que cada desarrollador adoptaba el modelo que prefería. Los más habituales eran estos dos.

### 1.1 MVC · Modelo-Vista-Controlador

```mermaid
flowchart LR
    V[Vista<br/>interfaz de usuario] -- eventos --> C[Controlador<br/>lógica]
    C -- actualiza --> V
    C -- consulta / modifica --> M[Modelo<br/>datos]
```

- **Modelo**: gestiona los datos.
- **Vista**: representa la interfaz de usuario.
- **Controlador**: contiene la lógica, desde la gestión de eventos hasta el cambio de vistas o el acceso a los datos.

En la adaptación a Android, **la vista y el controlador acababan en la misma actividad o fragmento**. Es exactamente lo que hemos hecho hasta ahora: en la UT02, `MainActivity` pintaba la interfaz, respondía a los clics, validaba datos, guardaba el estado… Funciona en apps pequeñas, pero la actividad crece sin control (las llamadas *Massive Activities*) y es muy difícil de probar.

### 1.2 MVP · Modelo-Vista-Presentador

```mermaid
flowchart LR
    V[Vista<br/>Activity / Fragment] -- eventos --> P[Presenter]
    P -- "vista.mostrar(...)" --> V
    P -- consulta / modifica --> M[Modelo]
```

MVP **aligera la actividad**: extrae el trabajo del controlador a una nueva clase, el **Presenter**, que coordina el modelo y la vista. La actividad queda como una vista "tonta" que solo pinta lo que el Presenter le ordena.

Su punto débil: el Presenter tiene una **referencia a la vista** para llamar a sus métodos. Si la actividad se destruye (por ejemplo, al girar la pantalla), el Presenter apunta a una vista que ya no existe, y hay que gestionarlo a mano para evitar errores y fugas de memoria.

### 1.3 Y llegó MVVM

En la conferencia **Google I/O 2017**, Google publicó la **Guía de arquitectura de apps** junto con un conjunto de bibliotecas, los **componentes de arquitectura de Android** (*Android Architecture Components*, AAC), hoy integrados en **Android Jetpack**. Con ellos se recomienda una nueva arquitectura: **MVVM, Modelo-Vista-ViewModel**, que estudiaremos en el apartado 2.2.

Antes de ver los componentes, veamos los **principios** en los que se basa esa recomendación.

---

## 2. Principios de la arquitectura de aplicaciones Android

### 2.1 Separación de responsabilidades

Es el principio más importante: **cada clase debe tener una única responsabilidad**. Las actividades y los fragmentos solo deben contener la lógica de la **interfaz** y de la interacción con el sistema operativo; todo lo demás (lógica, datos) va en otras clases.

Hay una razón práctica, propia de Android: **no controlamos el ciclo de vida de actividades y fragmentos**; lo controla el sistema. Cuanto menos dependa nuestro código de ellos, menos problemas tendremos cuando el sistema los destruya.

### 2.2 Basar la interfaz en modelos de datos

La interfaz debe **construirse a partir de un modelo de datos** que sea independiente de las vistas y de los componentes de la app. Si los datos viven en el modelo (y no en las vistas), no se pierden cuando el sistema destruye la actividad, y la interfaz siempre puede reconstruirse a partir de ellos.

Lo ideal es que ese modelo sea **persistente** (por ejemplo, una base de datos), para que los datos tampoco se pierdan si el sistema elimina el proceso o el usuario cierra la app. Lo conseguiremos con **Room** en el punto 3.

### 2.3 Fuente única de verdad (*Single Source of Truth*)

Cada tipo de dato debe tener **un único propietario**, que es el único que puede modificarlo. El resto de la app solo puede **leerlo** (normalmente, observándolo) y **pedir** al propietario que lo cambie.

Así se evitan incoherencias: no puede pasar que una pantalla muestre un dato y otra pantalla otro distinto.

### 2.4 Flujo de datos unidireccional

Relacionado con lo anterior: **el estado baja y los eventos suben**.

```mermaid
flowchart TB
    D[(Datos)] -- estado --> VM[ViewModel]
    VM -- estado --> UI[Interfaz]
    UI -. eventos del usuario .-> VM
    VM -. modificaciones .-> D
```

- Los **datos** fluyen desde la fuente hacia la interfaz.
- Los **eventos** (un clic, un texto escrito) viajan en sentido contrario, desde la interfaz hacia quien puede modificar los datos.

La interfaz **nunca modifica los datos directamente**: notifica lo que ha pasado y espera a recibir el nuevo estado.

### 2.5 Arquitectura recomendada: capas

Aplicando estos principios, la guía propone organizar la app en **capas**:

| Capa | Contenido | Responsabilidad |
|------|-----------|-----------------|
| **Capa de interfaz** (*UI layer*) | Actividades, fragmentos, vistas y **ViewModels** | Mostrar los datos en pantalla y recoger las acciones del usuario. |
| **Capa de dominio** (*domain layer*, opcional) | Casos de uso | Lógica de negocio compleja o reutilizada por varios ViewModels. En apps sencillas no se usa. |
| **Capa de datos** (*data layer*) | **Repositorios** y fuentes de datos (base de datos, red, ficheros…) | Contener los datos y la lógica de negocio que los gestiona. |

Cada capa **solo conoce a la que tiene debajo**: la interfaz habla con el repositorio, pero el repositorio no sabe nada de la interfaz. Es la misma idea del esquema que vimos en la página de la unidad:

```
Vista (Activity / Fragment)
        ↓
ViewModel (LiveData)
        ↓
Repositorio
        ↓
Room → SQLite
```

---

## 3. Componentes de la arquitectura

Los componentes de arquitectura son **bibliotecas de Jetpack** que nos ayudan a seguir estos principios. Los cuatro iniciales, y los que usaremos en esta unidad, son:

| Componente | Para qué sirve | Dónde lo veremos |
|------------|----------------|------------------|
| **Lifecycle** | Permite que otras clases **conozcan y reaccionen** al ciclo de vida de actividades y fragmentos. | Este apartado |
| **LiveData** | Contenedor de datos **observable** que respeta el ciclo de vida. | Este apartado |
| **ViewModel** | Guarda y gestiona los datos de la interfaz, **sobreviviendo a los cambios de configuración**. | Este apartado y 2.2 |
| **Room** | Capa sobre SQLite para la **persistencia** de datos. | Punto 3 |

### 3.1 Dependencias

Para usarlos hay que añadir sus bibliotecas al proyecto. En el catálogo de versiones `gradle/libs.versions.toml`:

```toml
[versions]
lifecycle = "X.Y.Z"      # versión estable actual de androidx.lifecycle
activityKtx = "X.Y.Z"    # versión estable actual de androidx.activity
fragmentKtx = "X.Y.Z"    # versión estable actual de androidx.fragment

[libraries]
androidx-lifecycle-viewmodel-ktx = { group = "androidx.lifecycle", name = "lifecycle-viewmodel-ktx", version.ref = "lifecycle" }
androidx-lifecycle-livedata-ktx = { group = "androidx.lifecycle", name = "lifecycle-livedata-ktx", version.ref = "lifecycle" }
androidx-activity-ktx = { group = "androidx.activity", name = "activity-ktx", version.ref = "activityKtx" }
androidx-fragment-ktx = { group = "androidx.fragment", name = "fragment-ktx", version.ref = "fragmentKtx" }
```

Y en el `build.gradle.kts` del módulo `app`:

```kotlin
dependencies {
    implementation(libs.androidx.lifecycle.viewmodel.ktx)
    implementation(libs.androidx.lifecycle.livedata.ktx)
    implementation(libs.androidx.activity.ktx)   // viewModels() en actividades
    implementation(libs.androidx.fragment.ktx)   // viewModels() y activityViewModels() en fragmentos
    // ...
}
```

> 💡 Sustituye `X.Y.Z` por la versión estable más reciente de cada biblioteca, que puedes consultar en la página de *versiones de Jetpack* de developer.android.com. Si el catálogo ya contiene alguna de estas entradas (algunas plantillas incluyen `lifecycle`), reutilízala. Tras editar los ficheros, pulsa **Sync Now**. Android Studio subraya las versiones desactualizadas y te ofrece actualizarlas.

### 3.2 Lifecycle

Ya conoces el ciclo de vida de actividades y fragmentos. El componente **Lifecycle** convierte ese ciclo de vida en algo **que otras clases pueden observar**, sin tener que llamarlas a mano desde cada `onStart()`, `onStop()`, etc.

Intervienen dos piezas:

- **`LifecycleOwner`**: un objeto que **tiene** ciclo de vida. `AppCompatActivity` y `Fragment` ya lo son, y exponen su ciclo de vida en la propiedad `lifecycle`.
- **`LifecycleObserver`**: un objeto que **observa** ese ciclo de vida. Lo más cómodo es implementar `DefaultLifecycleObserver` y sobrescribir solo los métodos que nos interesen.

Ejemplo: una clase que registra en el Logcat cuándo se inicia y se detiene la pantalla que la usa.

```kotlin
class ObservadorCiclo(private val nombre: String) : DefaultLifecycleObserver {

    override fun onStart(owner: LifecycleOwner) {
        Log.d("Ciclo", "$nombre -> onStart")
    }

    override fun onStop(owner: LifecycleOwner) {
        Log.d("Ciclo", "$nombre -> onStop")
    }
}
```

```kotlin
// En MainActivity.onCreate()
lifecycle.addObserver(ObservadorCiclo("MainActivity"))
```

La actividad **no llama** a `ObservadorCiclo` en sus métodos del ciclo de vida: basta con registrarlo una vez y él solo se entera. Así, por ejemplo, un reproductor de audio puede pausarse por sí mismo en `onStop()`, sin que la actividad tenga que acordarse de hacerlo.

En el día a día no solemos escribir observadores propios: lo importante es que **LiveData y ViewModel se apoyan en Lifecycle** para hacer su trabajo automáticamente.

### 3.3 LiveData

`LiveData` es una clase que **contiene un dato y avisa a sus observadores cuando cambia**. Su característica clave es que **respeta el ciclo de vida**: solo avisa a los observadores que están activos (en estado `STARTED` o `RESUMED`) y **los elimina solo** cuando su ciclo de vida llega a `DESTROYED`.

> 💡 `LiveData` es una implementación del **patrón Observador**. En el apartado 2.2 veremos en qué consiste este patrón y las distintas formas de implementar `LiveData`.

Ventajas:

- **La interfaz siempre está al día**: en lugar de actualizar las vistas "a mano" cada vez que cambia un dato, las vistas observan el dato y se actualizan solas.
- **Sin fugas de memoria**: al destruirse la actividad, sus observadores desaparecen.
- **Sin errores por actividades detenidas**: si la actividad está en segundo plano, no recibe avisos; cuando vuelve a primer plano, recibe el **último valor**.

#### `MutableLiveData` y `LiveData`

`LiveData` es de **solo lectura**. Para poder modificar el valor se usa su subclase **`MutableLiveData`**, con dos formas de asignarlo:

| Forma | Desde qué hilo |
|-------|----------------|
| `liveData.value = nuevo` (equivale a `setValue`) | Desde el **hilo principal**. Es lo habitual. |
| `liveData.postValue(nuevo)` | Desde un **hilo secundario**. El valor se entrega al hilo principal más tarde. |

Para cumplir el principio de **fuente única de verdad**, se sigue este patrón: el propietario guarda un `MutableLiveData` **privado** y expone hacia fuera un `LiveData` **público** de solo lectura. Así nadie más puede modificarlo.

```kotlin
private val _contador = MutableLiveData(0)    // solo el propietario puede cambiarlo
val contador: LiveData<Int> = _contador       // los demás solo pueden observarlo
```

> 📝 **En otros materiales** verás el `LiveData` declarado así, público y con `by lazy`:
>
> ```kotlin
> val miLiveData: MutableLiveData<String> by lazy { MutableLiveData<String>() }
> ```
>
> `by lazy { ... }` retrasa la creación del objeto hasta la **primera vez que se usa**: la lambda se ejecuta una sola vez y las siguientes devuelve el mismo objeto (una idea parecida a `lateinit`). Funciona, pero al ser un `MutableLiveData` **público**, cualquier actividad o fragmento podría modificarlo directamente (`viewModel.miLiveData.value = ...`), saltándose al ViewModel. Por eso preferimos el patrón privado/público.

> 💡 Es el mismo truco de las dos propiedades que usamos con `_binding` y `binding` en los fragmentos (apartado 1.2): una privada con todo el poder y una pública con acceso limitado.

#### Observar un `LiveData`

```kotlin
viewModel.contador.observe(this) { valor ->
    binding.tvContador.text = valor.toString()
}
```

El método `observe()` recibe dos parámetros:

1. El **`LifecycleOwner`** cuyo ciclo de vida se respeta: `this` en una actividad y **`viewLifecycleOwner`** en un fragmento.
2. El **observador**: el código que se ejecuta cada vez que cambia el valor.

> ⚠️ **En un fragmento, observa siempre con `viewLifecycleOwner`, no con `this`.** Recuerda del apartado 1.2 que la vista de un fragmento puede destruirse mientras el fragmento sigue vivo en la pila. Si observas con `this`, al volver al fragmento se registraría un segundo observador sobre una vista nueva, y el anterior seguiría apuntando a la vista antigua.

#### Por qué podemos pasar una lambda: conversiones SAM

El segundo parámetro de `observe()` es en realidad un objeto `Observer`, una interfaz Java con **un único método abstracto** (*Single Abstract Method*, SAM):

```kotlin
// Forma larga: un objeto que implementa la interfaz Observer
viewModel.contador.observe(this, Observer { valor ->
    binding.tvContador.text = valor.toString()
})

// Forma habitual: Kotlin convierte la lambda en un Observer
viewModel.contador.observe(this) { valor ->
    binding.tvContador.text = valor.toString()
}
```

Kotlin realiza automáticamente esta **conversión SAM**: cuando un método espera una interfaz de un solo método, podemos pasarle una lambda. Y como la lambda es el último parámetro, puede ir fuera de los paréntesis. Es lo mismo que ya hacíamos con `setOnClickListener { ... }`.

El único método de la interfaz `Observer` se llama `onChanged(valor)` y se ejecuta cada vez que cambia el dato observado; con la lambda no hace falta escribir su nombre.

### 3.4 ViewModel

Un **`ViewModel`** es una clase que **guarda y gestiona los datos de una pantalla**. Su gran ventaja es que **sobrevive a los cambios de configuración**: cuando el usuario gira el dispositivo, la actividad se destruye y se vuelve a crear, pero **el ViewModel es el mismo**, con sus datos intactos.

#### El problema: girar la pantalla

Prueba este contador, escrito "a la antigua" (todo en la actividad):

```kotlin
class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding
    private var contador = 0          // el dato vive en la actividad

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        binding.tvContador.text = contador.toString()
        binding.btnSumar.setOnClickListener {
            contador++
            binding.tvContador.text = contador.toString()
        }
    }
}
```

Pulsa varias veces el botón y **gira el dispositivo**: el contador vuelve a 0. Al girar, Android destruye la actividad y crea una nueva, y con ella una variable `contador` nueva.

#### La solución: ViewModel + LiveData

Movemos el dato a un ViewModel:

```kotlin
class ContadorViewModel : ViewModel() {

    private val _contador = MutableLiveData(0)
    val contador: LiveData<Int> = _contador

    fun incrementar() {
        _contador.value = (_contador.value ?: 0) + 1
    }
}
```

Y la actividad solo **observa** el dato y **comunica** los eventos:

```kotlin
class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding

    // Obtenemos el ViewModel (se crea la primera vez; después se reutiliza)
    private val viewModel: ContadorViewModel by viewModels()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // Estado: baja del ViewModel a la vista
        viewModel.contador.observe(this) { valor ->
            binding.tvContador.text = valor.toString()
        }

        // Eventos: suben de la vista al ViewModel
        binding.btnSumar.setOnClickListener {
            viewModel.incrementar()
        }
    }
}
```

Ahora, al girar el dispositivo:

1. Android destruye la actividad y crea una nueva.
2. La nueva actividad pide su ViewModel con `by viewModels()` y recibe **el mismo** que tenía antes.
3. Al observar `contador`, recibe inmediatamente el **último valor** y lo pinta.

Fíjate en que la actividad ya **no guarda ningún dato** y **no contiene ninguna lógica**: solo conecta vistas con el ViewModel. Hemos aplicado los cuatro principios del apartado anterior en un ejemplo de veinte líneas.

#### Ciclo de vida del ViewModel

| Situación | ¿Qué pasa con el ViewModel? |
|-----------|-----------------------------|
| Se gira el dispositivo (cambio de configuración) | **Sobrevive.** La actividad nueva recibe el mismo ViewModel. |
| El usuario sale de la pantalla (Atrás) o se llama a `finish()` | Se destruye. Antes se ejecuta su método `onCleared()`. |
| El sistema elimina el proceso por falta de memoria | Se pierde, igual que todo lo que esté en memoria. |

> 📌 **Idea clave.** El ViewModel resuelve los **cambios de configuración**, pero **no es persistencia**: si el proceso muere o el usuario cierra la app, sus datos desaparecen. Para eso necesitaremos una base de datos (**Room**, punto 3).

#### Otras formas de obtener un ViewModel: `ViewModelProvider` y `AndroidViewModel`

Los delegados `by viewModels()` y `by activityViewModels()` son la forma abreviada de usar la clase **`ViewModelProvider`**, que es la que realmente crea el ViewModel la primera vez y lo devuelve después. En código y materiales anteriores verás la forma larga:

```kotlin
class MainActivity : AppCompatActivity() {

    private lateinit var viewModel: ContadorViewModel

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        viewModel = ViewModelProvider(this)[ContadorViewModel::class.java]
        // ...
    }
}
```

Hace lo mismo que `private val viewModel: ContadorViewModel by viewModels()`, que es más breve y no necesita `lateinit`.

Por otro lado, si un ViewModel **necesita un `Context`** (por ejemplo, para acceder a recursos o a la base de datos), no puede recibir la actividad (regla 1, a continuación). Para eso existe la subclase **`AndroidViewModel`**, que recibe la `Application`, cuyo contexto vive tanto como la app:

```kotlin
class MiViewModel(application: Application) : AndroidViewModel(application) {
    // getApplication<Application>() devuelve el contexto de la app
}
```

En el apartado 3.6 veremos una alternativa que hoy se prefiere: pasar al ViewModel lo que necesite mediante una *factory*.

#### Reglas de oro del ViewModel

1. **Nunca debe guardar referencias a vistas, actividades, fragmentos o `Context`.** El ViewModel vive más que la actividad: si guardara una referencia a ella, mantendría en memoria una actividad ya destruida (fuga de memoria).
2. **No se crea con su constructor** (`ContadorViewModel()`), sino a través de `by viewModels()` o `by activityViewModels()`, que se encargan de crearlo la primera vez y de reutilizarlo después.
3. **Expone estado de solo lectura** (`LiveData`) y **métodos para los eventos** (`incrementar()`), nunca un `MutableLiveData` público.

#### ¿De quién es el ViewModel? `viewModels()` y `activityViewModels()`

El ViewModel se asocia a un **propietario** (su *scope*) y vive mientras viva este:

| Dónde | Delegado | Propietario | Uso |
|-------|----------|-------------|-----|
| Actividad | `by viewModels()` | La actividad | ViewModel de la actividad. |
| Fragmento | `by viewModels()` | El fragmento | ViewModel **solo** de ese fragmento. |
| Fragmento | `by activityViewModels()` | La actividad que contiene el fragmento | ViewModel **compartido** entre todos los fragmentos de la actividad. |

El último caso es especialmente útil con la plantilla Basic Activity: varios fragmentos de la misma actividad pueden **compartir datos a través de un ViewModel común**, sin pasárselos de uno a otro. Lo usaremos en el apartado 2.2.

---

## 4. Practica

Crea un proyecto nuevo **ContadorMVVM** con la plantilla *Empty Views Activity* y activa View Binding.

1. Diseña una pantalla con un `TextView` grande (`tvContador`) y dos botones: **+1** (`btnSumar`) y **Reiniciar** (`btnReiniciar`).
2. Implementa primero la versión "a la antigua" (el contador como variable de la actividad). Ejecuta, suma varias veces y **gira el emulador** (botones de rotación de la barra lateral). Comprueba que se pierde el valor.
3. Añade las dependencias de ViewModel y LiveData y reescribe la app con un `ContadorViewModel` con `_contador`/`contador` y los métodos `incrementar()` y `reiniciar()`. Comprueba que ahora el valor sobrevive al giro.
4. Añade al ViewModel un segundo `LiveData<Boolean>` llamado `esPar`, que se actualice cada vez que cambia el contador, y haz que la vista cambie el color del texto según su valor.
5. Crea la clase `ObservadorCiclo` del ejemplo y regístrala en la actividad. Filtra el Logcat por la etiqueta `Ciclo` y observa qué mensajes aparecen al girar el dispositivo, al pulsar el botón *Inicio* y al volver a la app.
6. Sobrescribe `onCleared()` en el ViewModel con un `Log.d`. ¿Se ejecuta al girar el dispositivo? ¿Y al pulsar Atrás?

---

## 5. Autoevaluación

1. ¿Por qué en Android no basta con organizar bien el código, como en una aplicación de escritorio?
2. ¿Cuál es el principal problema de MVC en Android y cómo intenta resolverlo MVP?
3. Explica con tus palabras "fuente única de verdad" y "flujo de datos unidireccional".
4. ¿Qué capas propone la guía de arquitectura y cuál es opcional?
5. ¿Qué diferencia hay entre `LiveData` y `MutableLiveData`? ¿Por qué se expone uno y se oculta el otro?
6. ¿Con qué `LifecycleOwner` se observa un `LiveData` dentro de un fragmento y por qué?
7. Si giras el dispositivo, ¿se pierden los datos de un ViewModel? ¿Y si el sistema elimina el proceso?
8. ¿Por qué un ViewModel no debe guardar una referencia a una actividad o a una vista?
9. ¿Qué es una conversión SAM y dónde la usamos al trabajar con LiveData?

---

## 📚 Para saber más (documentación oficial)

- [Guía de arquitectura de apps](https://developer.android.com/topic/architecture?hl=es-419) · Principios, capas y prácticas recomendadas por Google.
- [Cómo controlar ciclos de vida con componentes optimizados para ciclos de vida](https://developer.android.com/topic/libraries/architecture/lifecycle?hl=es-419) · `LifecycleOwner`, `LifecycleObserver` y los estados del ciclo de vida.
- [LiveData](https://developer.android.com/topic/libraries/architecture/livedata?hl=es-419) · Cómo crear, observar y actualizar objetos `LiveData`.
- [ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel?hl=es-419) · Ciclo de vida del ViewModel, su propietario y cómo obtenerlo.
- [SAM Conversions](https://kotlinlang.org/docs/java-interop.html#sam-conversions) · Por qué podemos pasar una lambda donde se espera una interfaz Java.

---

⬅️ [1.2 Navegación](01-2-navegacion.md) · 🏠 [Índice](../README.md) · ➡️ [2.2 El modelo MVVM](02-2-modelo-mvvm.md)
