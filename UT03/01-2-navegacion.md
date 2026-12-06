# 1.2 Navegación

> **Unidad 3 · Desarrollo de aplicaciones para dispositivos móviles. Persistencia, sensores**
> Módulo: Programación multimedia y dispositivos móviles (2º DAM)

## Objetivos

Al terminar este apartado deberías ser capaz de:

- Explicar qué es un fragmento y qué ventajas tiene frente a usar varias actividades.
- Describir el ciclo de vida de un fragmento y usar View Binding correctamente en él.
- Identificar los elementos del componente Navigation: grafo de navegación, `NavHostFragment` y `NavController`.
- Crear destinos y acciones en el grafo de navegación y navegar entre fragmentos.
- Controlar la pila de retroceso con `popBackStack()` y `popUpTo`.

---

En el apartado anterior vimos que la actividad de la plantilla solo monta la "carcasa" de la pantalla y deja el contenido a otros. Esos "otros" son los **fragmentos**, y el mecanismo que decide cuál se muestra en cada momento es el componente **Navigation**.

En la UT02, para pasar de una pantalla a otra creábamos **otra actividad** y lanzábamos un **Intent**. Ahora tendremos **una sola actividad** y **varios fragmentos** que se van sustituyendo dentro de ella. Es el enfoque que recomienda hoy Google (*single-activity*).

---

## 1. Fragmentos

### 1.1 ¿Qué es un fragmento?

Un **fragmento** (`Fragment`) es una **porción reutilizable de la interfaz** con su propio layout, su propia lógica y su propio ciclo de vida. Podemos verlo como una "subactividad":

- **No puede existir solo**: siempre vive dentro de una actividad (o de otro fragmento).
- Una actividad puede mostrar **uno o varios** fragmentos a la vez, y cambiarlos mientras se ejecuta.
- Un mismo fragmento puede **reutilizarse** en distintas actividades o en distintas disposiciones de pantalla (por ejemplo, en un móvil se muestran de uno en uno y en una tableta, dos lado a lado).

Ventajas frente a usar solo actividades:

| Con varias actividades (UT02) | Con una actividad y varios fragmentos (UT03) |
|-------------------------------|----------------------------------------------|
| Cada pantalla repite barra, menú, FAB… | La barra, el menú y el FAB se definen una vez, en la actividad. |
| Los datos se pasan con *extras* en el Intent. | Los datos pueden compartirse a través de la actividad (y de un ViewModel, punto 2). |
| Cambiar de pantalla es más costoso para el sistema. | Cambiar de fragmento es más ligero. |
| Difícil adaptar la interfaz a tabletas. | Los fragmentos se combinan según el tamaño de pantalla. |

### 1.2 Ciclo de vida de un fragmento

Como el fragmento vive dentro de una actividad, su ciclo de vida depende del de ella, pero tiene **más estados**, porque el fragmento y **su vista** se crean y se destruyen por separado:

| Método | Cuándo se llama | Uso habitual |
|--------|-----------------|--------------|
| `onAttach()` | El fragmento se asocia a la actividad. | Obtener referencias al contexto. |
| `onCreate()` | Se crea el fragmento (todavía sin vista). | Inicializar datos que no dependen de la vista. |
| **`onCreateView()`** | Hay que crear la vista del fragmento. | **Inflar el layout** y devolver su raíz. |
| **`onViewCreated()`** | La vista ya está creada. | **Configurar las vistas**: listeners, textos, adaptadores… |
| `onStart()` / `onResume()` | El fragmento se hace visible / pasa a primer plano. | Igual que en la actividad. |
| `onPause()` / `onStop()` | Deja el primer plano / deja de ser visible. | Igual que en la actividad. |
| **`onDestroyView()`** | Se destruye la vista (el fragmento puede seguir existiendo). | **Liberar las referencias a la vista** (el *binding*). |
| `onDestroy()` | Se destruye el fragmento. | Liberar recursos. |
| `onDetach()` | El fragmento se separa de la actividad. | — |

> 📌 **Idea clave.** Cuando navegamos a otro fragmento, el anterior se queda en la **pila de retroceso** (*back stack*): su **vista se destruye** (`onDestroyView`), pero el fragmento **sigue vivo**. Al volver, se crea una vista nueva (`onCreateView`). Por eso la vista y el fragmento tienen ciclos separados, y por eso el *binding* se gestiona como veremos a continuación.

### 1.3 Un fragmento con View Binding

Este es `FirstFragment.kt` tal como lo genera la plantilla:

```kotlin
class FirstFragment : Fragment() {

    // Referencia al binding: solo es válida entre onCreateView y onDestroyView
    private var _binding: FragmentFirstBinding? = null

    // Propiedad de acceso cómodo: evita escribir _binding!! cada vez
    private val binding get() = _binding!!

    override fun onCreateView(
        inflater: LayoutInflater, container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View {
        _binding = FragmentFirstBinding.inflate(inflater, container, false)
        return binding.root
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)

        binding.buttonFirst.setOnClickListener {
            findNavController().navigate(R.id.action_FirstFragment_to_SecondFragment)
        }
    }

    override fun onDestroyView() {
        super.onDestroyView()
        _binding = null   // la vista ya no existe: soltamos la referencia
    }
}
```

Comparado con View Binding en una actividad (UT02), hay tres diferencias:

1. **Se infla en `onCreateView()`**, no en `onCreate()`, y con tres parámetros: `inflate(inflater, container, false)`. El `false` indica que no añadimos la vista al contenedor nosotros: lo hará el sistema con la vista que devolvemos.
2. **Se configuran las vistas en `onViewCreated()`**, cuando ya existen.
3. **Hay que anular el binding en `onDestroyView()`.** Si no lo hacemos, el fragmento (que sigue vivo en la pila) mantendría en memoria una vista que ya no se muestra: una **fuga de memoria**.

El truco de las dos propiedades (`_binding` anulable y `binding` no anulable) es un patrón habitual: guardamos el valor en `_binding`, que puede ser `null`, pero en el resto del código usamos `binding`, sin `?.` ni `!!`. Eso sí, **solo debe usarse entre `onCreateView` y `onDestroyView`**.

---

## 2. Navegación y fragmentos en la plantilla Basic Activity

Volvamos a la imagen del apartado anterior, ahora fijándonos en su parte derecha:

![Relación entre los ficheros de diseño de la plantilla Basic Activity](img/basic-activity-ficheros.jpg)

El recorrido es este:

1. `activity_main.xml` incluye `content_main.xml`.
2. `content_main.xml` contiene un **contenedor de navegación** (`NavHostFragment`, alojado en un `FragmentContainerView`).
3. Ese contenedor usa el **grafo de navegación** `nav_graph.xml`.
4. El grafo indica qué fragmento se muestra al empezar (`FirstFragment`) y a cuáles se puede ir desde él (`SecondFragment`).

### 2.1 Los tres elementos del componente Navigation

| Elemento | Qué es | Dónde está en la plantilla |
|----------|--------|----------------------------|
| **Grafo de navegación** | Recurso XML con todos los **destinos** (pantallas) y las **acciones** (caminos) entre ellos. | `res/navigation/nav_graph.xml` |
| **NavHost** | Contenedor vacío donde se van mostrando los destinos. Su implementación para fragmentos es `NavHostFragment`. | En `content_main.xml` |
| **NavController** | Objeto que **gestiona la navegación**: cambia el fragmento que se ve en el NavHost y mantiene la pila de retroceso. | En la actividad, a partir del `NavHostFragment`; en un fragmento, con `findNavController()` |

El componente Navigation, que forma parte de **Android Jetpack**, está pensado para apps con **una actividad principal y varios destinos en forma de fragmentos**, asociada a un grafo y a un `NavHostFragment`. Si una app tiene varias actividades, **cada una puede tener su propio grafo**. Además de con botones, Navigation se integra con otros elementos de navegación más complejos, como los **paneles laterales** (*Navigation Drawer*) o la **barra de navegación inferior** (`BottomNavigationView`); y otros componentes, como `ViewPager2` (pantallas que se pasan deslizando), también trabajan con fragmentos.

### 2.2 El contenedor: `content_main.xml`

```xml
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    app:layout_behavior="@string/appbar_scrolling_view_behavior">

    <androidx.fragment.app.FragmentContainerView
        android:id="@+id/nav_host_fragment_content_main"
        android:name="androidx.navigation.fragment.NavHostFragment"
        android:layout_width="0dp"
        android:layout_height="0dp"
        app:defaultNavHost="true"
        app:navGraph="@navigation/nav_graph"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

El contenedor es un **`FragmentContainerView`**, la vista que Android recomienda hoy para alojar fragmentos, porque incluye correcciones específicas para ellos que otros contenedores no tienen. Sus atributos importantes:

- **`android:id`**: el identificador que usa `MainActivity` para localizar el `NavHostFragment` y obtener de él el controlador.
- **`android:name`**: la clase del fragmento. Aquí no es uno nuestro, sino `NavHostFragment`, el contenedor de la biblioteca Navigation.
- **`app:navGraph`**: el grafo de navegación que va a usar.
- **`app:defaultNavHost="true"`**: hace que este contenedor **intercepte el botón Atrás** del sistema. Así, al pulsar Atrás se vuelve al fragmento anterior en lugar de cerrar la app. Si un mismo diseño tuviera varios NavHost (por ejemplo, dos paneles), **solo uno** puede ser el predeterminado.

Fíjate también en `app:layout_behavior="@string/appbar_scrolling_view_behavior"` en la raíz: le dice al `CoordinatorLayout` que este contenido va **debajo** de la barra de la aplicación y que se coordina con ella al hacer scroll.

> ⚠️ **Si tu proyecto muestra `<fragment>` en lugar de `FragmentContainerView`.** Es la forma antigua de declarar el contenedor, y Android Studio la marca con un aviso (*Replace the &lt;fragment&gt; tag with FragmentContainerView*). Cambia el nombre de la etiqueta por `androidx.fragment.app.FragmentContainerView` y deja el resto de atributos igual.
>
> Con `FragmentContainerView`, la actividad **no puede** usar el atajo `findNavController(R.id.nav_host_fragment_content_main)` en `onCreate()`: el fragmento todavía no está listo y la app se cierra con un error. Por eso en `MainActivity` obtenemos el controlador a través del `NavHostFragment`:
>
> ```kotlin
> val navHostFragment = supportFragmentManager
>     .findFragmentById(R.id.nav_host_fragment_content_main) as NavHostFragment
> navController = navHostFragment.navController
> ```
>
> Dentro de los **fragmentos** no hay problema: ahí `findNavController()` funciona siempre.

### 2.3 Navegar desde un fragmento

Dentro de un fragmento, el `NavController` se obtiene con `findNavController()` y se navega con `navigate()`, pasándole el **id de una acción** del grafo:

```kotlin
// FirstFragment: ir al segundo fragmento
binding.buttonFirst.setOnClickListener {
    findNavController().navigate(R.id.action_FirstFragment_to_SecondFragment)
}
```

```kotlin
// SecondFragment: volver al primero
binding.buttonSecond.setOnClickListener {
    findNavController().navigate(R.id.action_SecondFragment_to_FirstFragment)
}
```

Compáralo con lo que hacíamos en la UT02:

```kotlin
// UT02: otra actividad, con un Intent
startActivity(Intent(this, SegundaActivity::class.java))

// UT03: otro fragmento, con el NavController
findNavController().navigate(R.id.action_FirstFragment_to_SecondFragment)
```

Ya no indicamos la clase de destino en el código: solo **qué camino tomar**. El destino lo define el grafo.

### 2.4 La barra se actualiza sola

Recuerda estas líneas de `MainActivity`:

```kotlin
val navHostFragment = supportFragmentManager
    .findFragmentById(R.id.nav_host_fragment_content_main) as NavHostFragment
navController = navHostFragment.navController
appBarConfiguration = AppBarConfiguration(navController.graph)
setupActionBarWithNavController(navController, appBarConfiguration)
```

Gracias a ellas, cada vez que el `NavController` cambia de destino, la barra:

- muestra como **título** el `android:label` de ese destino en el grafo;
- muestra la **flecha *Up*** si no estamos en un destino de nivel superior. Con `AppBarConfiguration(navController.graph)`, el único destino de nivel superior es el inicial, así que la flecha aparece en `SecondFragment` y no en `FirstFragment`.

Ejecuta la app y compruébalo: en la primera pantalla el título es *First Fragment* y no hay flecha; al pulsar **Next**, el título cambia a *Second Fragment* y aparece la flecha.

---

## 3. El grafo de navegación

### 3.1 El editor de navegación

Al abrir `res/navigation/nav_graph.xml`, Android Studio muestra el **editor de navegación**, con las tres vistas habituales (*Code*, *Split* y *Design*). En la vista *Design* se ve el grafo de la plantilla:

![Grafo de navegación de la plantilla: FirstFragment y SecondFragment con acciones en ambos sentidos](img/grafo-navegacion.jpg)

- Cada rectángulo es un **destino**, con la vista previa de su layout.
- El icono de la **casa** junto a *FirstFragment* indica el **destino inicial**.
- Cada **flecha** es una **acción**: un camino posible de un destino a otro. Aquí hay dos, una en cada sentido.

Desde este editor se puede:

- **Añadir un destino**: botón *New Destination* (icono de pantalla con un "+") y elegir un fragmento existente o crear uno nuevo.
- **Crear una acción**: seleccionar un destino y arrastrar desde el círculo de su borde derecho hasta otro destino.
- **Cambiar el destino inicial**: seleccionar un destino y pulsar *Assign start destination* (icono de la casa).
- **Editar atributos** (id, label, animaciones…) en el panel *Attributes*.

### 3.2 El grafo en XML

Esto es lo que hay detrás del diseño anterior:

```xml
<navigation xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/nav_graph"
    app:startDestination="@id/FirstFragment">

    <fragment
        android:id="@+id/FirstFragment"
        android:name="com.example.mibasicactivity.FirstFragment"
        android:label="@string/first_fragment_label"
        tools:layout="@layout/fragment_first">

        <action
            android:id="@+id/action_FirstFragment_to_SecondFragment"
            app:destination="@id/SecondFragment" />
    </fragment>

    <fragment
        android:id="@+id/SecondFragment"
        android:name="com.example.mibasicactivity.SecondFragment"
        android:label="@string/second_fragment_label"
        tools:layout="@layout/fragment_second">

        <action
            android:id="@+id/action_SecondFragment_to_FirstFragment"
            app:destination="@id/FirstFragment" />
    </fragment>
</navigation>
```

| Elemento / atributo | Significado |
|---------------------|-------------|
| `<navigation>` | Raíz del grafo. |
| `app:startDestination` | Destino que se muestra al arrancar (la "casa" del editor). |
| `<fragment>` | Un destino de tipo fragmento. |
| `android:id` | Identificador del destino. |
| `android:name` | Clase Kotlin del fragmento (con su paquete). |
| `android:label` | Texto que se mostrará como título en la barra. |
| `tools:layout` | Layout para la vista previa del editor (no afecta a la ejecución). |
| `<action>` | Un camino desde este destino hacia otro. |
| `app:destination` | Destino al que lleva la acción. |

El id de la acción es justo el que usamos en el código: `findNavController().navigate(R.id.action_FirstFragment_to_SecondFragment)`.

### 3.3 Cuidado con la pila de retroceso

Hay un detalle de la plantilla que conviene entender. Si en `SecondFragment` pulsas **Previous**, se ejecuta la acción `action_SecondFragment_to_FirstFragment`, que **añade otro** `FirstFragment` a la pila. Tras ir y volver varias veces, la pila sería:

```
FirstFragment → SecondFragment → FirstFragment → SecondFragment → FirstFragment
```

y habría que pulsar Atrás muchas veces para salir. Hay dos formas de evitarlo:

**a) Volver en lugar de navegar hacia delante.** En `SecondFragment`, sustituir la acción por:

```kotlin
binding.buttonSecond.setOnClickListener {
    findNavController().popBackStack()   // o navigateUp()
}
```

**b) Configurar la acción para que limpie la pila** con `popUpTo`:

```xml
<action
    android:id="@+id/action_SecondFragment_to_FirstFragment"
    app:destination="@id/FirstFragment"
    app:popUpTo="@id/FirstFragment"
    app:popUpToInclusive="true" />
```

`popUpTo` saca de la pila todos los destinos hasta llegar a `FirstFragment` y, con `popUpToInclusive="true"`, también ese, de modo que solo queda el `FirstFragment` nuevo.

> 📌 **Resumen del punto 1.** Una actividad (la carcasa: barra, menú, FAB) + un `NavHostFragment` (el hueco) + un grafo de navegación (el mapa) + varios fragmentos (las pantallas) + un `NavController` (quien conduce). Esta estructura es la base sobre la que construiremos el resto de la unidad.

---

## 4. Practica

Sigue con el proyecto **MiBasicActivity** del apartado anterior:

1. Cambia los `label` de los dos fragmentos (en `strings.xml`) por **Inicio** y **Detalle**, y comprueba que el título de la barra cambia al navegar.
2. Sustituye en `SecondFragment` la navegación del botón **Previous** por `findNavController().popBackStack()`. Navega varias veces adelante y atrás y comprueba que con **una** pulsación de Atrás sales de la app desde *Inicio*.
3. Desde el editor de navegación, crea un tercer destino **ThirdFragment** (*New Destination › Create new destination › Fragment (Blank)*). Simplifica su código siguiendo el patrón de `FirstFragment` (binding en `onCreateView`, `null` en `onDestroyView`) y pon en su layout un `TextView` y un botón **Volver**.
4. Crea en el grafo una acción de *SecondFragment* a *ThirdFragment*, añade un botón **Ir al tercero** en `fragment_second.xml` y programa la navegación.
5. Haz que el FAB lleve directamente a *ThirdFragment* desde cualquier pantalla. Pista: desde la actividad puedes navegar a un **destino** (no solo a una acción) con `navController.navigate(R.id.ThirdFragment)`.
6. **Reto:** consigue que en *ThirdFragment* no aparezca la flecha *Up*, como si fuera también una pantalla principal. Pista: el constructor de `AppBarConfiguration` admite un conjunto de ids: `AppBarConfiguration(setOf(R.id.FirstFragment, R.id.ThirdFragment))`.

---

## 5. Autoevaluación

1. ¿Puede un fragmento ejecutarse sin una actividad?
2. ¿En qué métodos del fragmento se infla el binding, se configuran las vistas y se libera el binding?
3. ¿Por qué hay que poner `_binding = null` en `onDestroyView()`?
4. Relaciona cada elemento con su función: grafo de navegación, NavHostFragment, NavController.
5. ¿Qué hace `app:defaultNavHost="true"`?
6. ¿Qué atributo del grafo indica la pantalla inicial y cuál el título que aparece en la barra?
7. En la plantilla, tras pulsar Next y Previous tres veces, ¿cuántas veces hay que pulsar Atrás para salir de la app? ¿Cómo se evita?
8. Con un `FragmentContainerView` como contenedor, ¿cómo obtiene la actividad el `NavController`? ¿Por qué no usa `findNavController(R.id...)`?

---

## 📚 Para saber más (documentación oficial)

- [Navigation](https://developer.android.com/guide/navigation?hl=es-419) · Visión general del componente Navigation: grafo, NavHost y NavController.
- [Cómo comenzar a usar el componente Navigation](https://developer.android.com/guide/navigation/get-started?hl=es-419) · Paso a paso para añadir Navigation a un proyecto.
- [Fragmentos](https://developer.android.com/guide/fragments?hl=es-419) · Qué es un fragmento, su ciclo de vida y cómo se gestiona.
- [NavigationUI](https://developer.android.com/reference/androidx/navigation/ui/NavigationUI) · Referencia de las funciones que conectan la navegación con la barra y los menús.
- [Cómo actualizar los componentes de IU con NavigationUI](https://developer.android.com/guide/navigation/integrations/ui?hl=es) · Cómo mantener la barra de la app sincronizada con el destino actual.
- [Cómo pasar datos entre destinos](https://developer.android.com/guide/navigation/use-graph/pass-data?hl=es-419) · Argumentos de navegación para enviar datos de un fragmento a otro.

---

⬅️ [1.1 La plantilla de actividad básica](01-1-plantilla-actividad-basica.md) · 🏠 [Índice](../README.md) · ➡️ [2.1 Componentes de la arquitectura Android](02-1-componentes-arquitectura.md)
