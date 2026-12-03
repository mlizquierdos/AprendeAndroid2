# 1.1 La plantilla de actividad básica

> **UT03 · Desarrollo de aplicaciones para dispositivos móviles. Persistencia, sensores**
> Punto 1 · La plantilla Basic Activity

Hasta ahora hemos creado nuestras apps a partir de la plantilla **Empty Views Activity**: una actividad vacía, con su layout, en la que añadíamos nosotros todo lo demás. Cuando la app tenía varias pantallas, creábamos varias actividades y las comunicábamos con **Intents**.

En esta unidad damos un paso más. Empezamos con la plantilla **Basic Activity** (en las versiones recientes de Android Studio aparece como **Basic Views Activity**), que ya trae una estructura más completa y con aspecto de app actual:

- una **barra de la aplicación** (*App Bar*) con título y menú,
- un **botón de acción flotante** (*Floating Action Button*, FAB),
- un **contenido principal** que no está en la actividad, sino en **fragmentos** entre los que se navega.

Lo más interesante de esta plantilla no es su aspecto, sino lo que esconde: nos va a introducir en el uso de **fragmentos** y de la **navegación** entre ellos, que veremos en el apartado 1.2.

---

## Crear un proyecto con la plantilla

1. En Android Studio, **File › New › New Project…**
2. En la pestaña **Phone and Tablet**, elige **Basic Views Activity**.
3. Pon nombre al proyecto (por ejemplo, `MiBasicActivity`), lenguaje **Kotlin** y el SDK mínimo que usamos en el curso.
4. Pulsa **Finish** y espera a que termine la sincronización de Gradle.

> ⚠️ **No confundas** *Basic Views Activity* con *Empty Activity*: esta última crea un proyecto con **Jetpack Compose**, y en el curso trabajamos con el sistema de vistas basado en **XML**.

Si ejecutas la app sin tocar nada verás una pantalla con una barra superior, un texto, un botón **Next** y un botón flotante redondo. Al pulsar **Next** se pasa a otra pantalla con un botón **Previous**; al pulsar el botón flotante aparece una *Snackbar*.

---

## Organización de la Basic Activity

### Ficheros que genera la plantilla

A diferencia de la Empty Views Activity, la plantilla genera bastantes ficheros. Conviene localizarlos todos antes de empezar:

| Tipo | Fichero | Para qué sirve |
|------|---------|----------------|
| Kotlin | `MainActivity.kt` | La actividad principal: configura la barra, el FAB, el menú y la navegación. |
| Kotlin | `FirstFragment.kt` | Lógica del primer fragmento (pantalla inicial). |
| Kotlin | `SecondFragment.kt` | Lógica del segundo fragmento. |
| Layout | `res/layout/activity_main.xml` | Estructura general: barra, contenido y FAB. |
| Layout | `res/layout/content_main.xml` | Contenido principal: el contenedor donde se cargan los fragmentos. |
| Layout | `res/layout/fragment_first.xml` | Diseño del primer fragmento. |
| Layout | `res/layout/fragment_second.xml` | Diseño del segundo fragmento. |
| Navegación | `res/navigation/nav_graph.xml` | El **grafo de navegación**: qué pantallas hay y cómo se pasa de una a otra. |
| Menú | `res/menu/menu_main.xml` | Menú de opciones de la barra (opción *Settings*). |

La siguiente imagen muestra cómo encajan los ficheros de diseño entre sí: `activity_main.xml` **incluye** a `content_main.xml`; este contiene un fragmento contenedor que usa el grafo `nav_graph.xml`; y el grafo, a su vez, decide cuál de los dos fragmentos (`fragment_first.xml` o `fragment_second.xml`) se muestra en cada momento.

![Relación entre los ficheros de diseño de la plantilla Basic Activity](img/basic-activity-ficheros.jpg)

En este apartado nos centramos en la parte izquierda de la imagen (`activity_main.xml`). La parte derecha (contenido, grafo y fragmentos) la estudiaremos en el apartado 1.2.

### El layout `activity_main.xml`

Es el diseño de la actividad, y en él se reconocen los tres componentes de la plantilla:

![Estructura de activity_main.xml: CoordinatorLayout, AppBarLayout, include y FloatingActionButton](img/basic-activity-estructura.jpg)

Simplificado y actualizado a la versión actual de Android Studio, su contenido es este:

```xml
<androidx.coordinatorlayout.widget.CoordinatorLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:fitsSystemWindows="true"
    tools:context=".MainActivity">

    <!-- 1. Barra de la aplicación -->
    <com.google.android.material.appbar.AppBarLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:fitsSystemWindows="true">

        <com.google.android.material.appbar.MaterialToolbar
            android:id="@+id/toolbar"
            android:layout_width="match_parent"
            android:layout_height="?attr/actionBarSize" />

    </com.google.android.material.appbar.AppBarLayout>

    <!-- 2. Contenido principal, en otro fichero -->
    <include layout="@layout/content_main" />

    <!-- 3. Botón de acción flotante -->
    <com.google.android.material.floatingactionbutton.FloatingActionButton
        android:id="@+id/fab"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="bottom|end"
        android:layout_marginEnd="@dimen/fab_margin"
        android:layout_marginBottom="16dp"
        app:srcCompat="@android:drawable/ic_dialog_email" />

</androidx.coordinatorlayout.widget.CoordinatorLayout>
```

Veamos cada elemento.

#### `CoordinatorLayout`: el contenedor raíz

Es un `FrameLayout` "con superpoderes": además de apilar sus hijos, **coordina su comportamiento**. Gracias a él, por ejemplo:

- el FAB **se desplaza hacia arriba** cuando aparece una *Snackbar*, en lugar de quedar tapado;
- la barra de la aplicación puede **ocultarse al hacer scroll** en el contenido (si lo configuramos).

Por eso los hijos se colocan con `layout_gravity` (como en un `FrameLayout`) y no con restricciones.

#### `AppBarLayout` y `MaterialToolbar`: la barra de la aplicación

La **barra de la aplicación** (o barra de acción) es la franja horizontal situada bajo la barra de estado. Muestra el **título** de la pantalla, el **menú de opciones** y, cuando corresponde, la **flecha de volver** (botón *Up*).

- `AppBarLayout` es el contenedor (de Material Design) que sabe reaccionar al scroll dentro de un `CoordinatorLayout`.
- `MaterialToolbar` es la barra propiamente dicha. En lugar de usar la barra que pone el tema por defecto, la plantilla usa un tema **sin barra** (`NoActionBar`) y coloca su propia barra, que luego la actividad convierte en su barra de acción con `setSupportActionBar()`. Así tenemos control total sobre ella.

> 💡 `MaterialToolbar` es la versión de Material Design de la clásica `androidx.appcompat.widget.Toolbar` (de la que hereda): se usa exactamente igual, pero aplica automáticamente los colores y estilos del tema Material. Si encuentras ejemplos o proyectos antiguos con `Toolbar`, funcionan igual.

#### `<include>`: el contenido principal en otro fichero

La etiqueta `<include>` **inserta otro layout** en ese punto, como si su contenido estuviera escrito ahí. La plantilla separa así la "carcasa" de la pantalla (barra y FAB, en `activity_main.xml`) del contenido que cambia (en `content_main.xml`). Es una forma de **separar la funcionalidad** y mantener cada fichero pequeño y legible.

#### `FloatingActionButton`: el botón de acción flotante

Es un botón circular que **flota** sobre el contenido. Lo define Material Design para la **acción principal** de la pantalla: redactar un correo, añadir un contacto, crear una nota…

Su icono se indica con `app:srcCompat`. La plantilla usa un icono del *stock* de Android, `@android:drawable/ic_dialog_email` (un sobre), que podemos cambiar por cualquier otro: por ejemplo `@android:drawable/ic_input_add` para un "+", o un icono vectorial propio creado con **File › New › Vector Asset**.

---

## La actividad principal

`MainActivity.kt` es la actividad que carga el layout anterior y pone en marcha sus componentes. Este es su código, actualizado a la forma recomendada hoy:

```kotlin
class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding
    private lateinit var navController: NavController
    private lateinit var appBarConfiguration: AppBarConfiguration

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // 1. View Binding: inflamos el layout y lo asignamos a la actividad
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // 2. La MaterialToolbar del layout pasa a ser la barra de acción
        setSupportActionBar(binding.toolbar)

        // 3. Navegación: obtenemos el controlador a través del NavHostFragment
        //    y enlazamos con él la barra de la aplicación
        val navHostFragment = supportFragmentManager
            .findFragmentById(R.id.nav_host_fragment_content_main) as NavHostFragment
        navController = navHostFragment.navController
        appBarConfiguration = AppBarConfiguration(navController.graph)
        setupActionBarWithNavController(navController, appBarConfiguration)

        // 4. Acción del botón flotante
        binding.fab.setOnClickListener { view ->
            Snackbar.make(view, "Replace with your own action", Snackbar.LENGTH_LONG)
                .setAction("Action", null)
                .setAnchorView(R.id.fab)
                .show()
        }
    }

    // 5. Menú de opciones
    override fun onCreateOptionsMenu(menu: Menu): Boolean {
        menuInflater.inflate(R.menu.menu_main, menu)
        return true
    }

    override fun onOptionsItemSelected(item: MenuItem): Boolean {
        return when (item.itemId) {
            R.id.action_settings -> true
            else -> super.onOptionsItemSelected(item)
        }
    }

    // 6. Botón "Up" (flecha de volver) de la barra
    override fun onSupportNavigateUp(): Boolean {
        return navController.navigateUp(appBarConfiguration)
                || super.onSupportNavigateUp()
    }
}
```

Buena parte de este código ya lo conoces de la UT02. Repasémoslo por bloques:

1. **View Binding.** La plantilla ya lo trae activado (`viewBinding = true` en `build.gradle.kts` del módulo). `ActivityMainBinding` es la clase de vinculación generada para `activity_main.xml`, y nos da acceso directo a `binding.toolbar` y `binding.fab`.

2. **`setSupportActionBar(binding.toolbar)`.** Convierte nuestra `MaterialToolbar` en la barra de acción de la actividad. A partir de aquí, el título, el menú de opciones y la flecha *Up* se muestran en ella.

3. **Navegación.** Estas líneas son nuevas y las explicaremos con detalle en el apartado 1.2. En resumen:
   - `supportFragmentManager.findFragmentById(...)` localiza el **contenedor de fragmentos** (`NavHostFragment`) definido en `content_main.xml`, y de él obtenemos su **controlador de navegación** (`NavController`). Lo guardamos en una propiedad porque lo volvemos a necesitar en `onSupportNavigateUp()`.
   - `AppBarConfiguration(navController.graph)` indica cuáles son las pantallas de **nivel superior** del grafo (por defecto, solo la inicial), en las que **no** debe aparecer la flecha de volver.
   - `setupActionBarWithNavController(...)` hace que la barra **se actualice sola** al navegar: cambia el título según el fragmento que se muestre y muestra u oculta la flecha *Up*.

4. **El FAB.** Al pulsarlo muestra una `Snackbar`, que ya vimos en la UT02. Fíjate en `setAnchorView(R.id.fab)`: hace que la *Snackbar* aparezca **por encima** del botón flotante en vez de taparlo. Este código es solo un ejemplo: aquí pondremos la acción principal de nuestra app.

5. **Menú de opciones.** Exactamente lo que vimos en el punto 4 de la UT02: `onCreateOptionsMenu` infla `menu_main.xml` y `onOptionsItemSelected` gestiona los clics. La opción `action_settings` no hace nada todavía (solo devuelve `true`).

6. **`onSupportNavigateUp()`.** Se ejecuta al pulsar la flecha de volver de la barra. Delega en el `NavController` para que vuelva al fragmento anterior (`navigateUp`). Si no hay nada a lo que volver, se aplica el comportamiento por defecto.

> 📌 **Idea clave.** En la Basic Activity, la actividad apenas tiene lógica propia: monta la "carcasa" (barra, menú, FAB) y **delega el contenido en los fragmentos**. Es justo lo contrario de lo que hacíamos en la UT02, donde cada pantalla era una actividad.

### Dependencias que añade la plantilla

Para que todo esto funcione, la plantilla añade al `build.gradle.kts` del módulo las bibliotecas de **Material Design** y del componente **Navigation**:

```kotlin
dependencies {
    implementation(libs.material)
    implementation(libs.androidx.navigation.fragment.ktx)
    implementation(libs.androidx.navigation.ui.ktx)
    // ...
}
```

Las versiones concretas están en el catálogo `gradle/libs.versions.toml`. No tienes que añadirlas a mano: ya vienen con la plantilla.

---

## ✍️ Para practicar

Crea un proyecto nuevo **MiBasicActivity** con la plantilla *Basic Views Activity* y haz lo siguiente:

1. Localiza en el panel *Project* todos los ficheros de la tabla del principio y abre cada layout en la vista **Split** para ver a la vez el diseño y el XML.
2. Cambia el icono del FAB por `@android:drawable/ic_input_add`.
3. Cambia el mensaje de la *Snackbar* por `"Has pulsado el botón flotante"` y su acción por un botón **Deshacer** que muestre un `Toast` con el texto `"Acción deshecha"`. Lleva los textos a `strings.xml`.
4. Añade a `menu_main.xml` una opción **Acerca de** (`action_about`) y haz que, al pulsarla, muestre un `Toast` con el nombre de la app.
5. Prueba a quitar `.setAnchorView(R.id.fab)` y ejecuta: ¿qué cambia al mostrarse la *Snackbar*? Vuelve a ponerlo.

---

## ✅ Autoevaluación

**1. ¿Qué tres componentes visibles aporta la plantilla Basic Activity respecto a la Empty Views Activity?**

<details>
<summary>Ver respuesta</summary>

Una barra de la aplicación (`AppBarLayout` con una `MaterialToolbar`), un botón de acción flotante (`FloatingActionButton`) y un contenido principal separado en otro fichero (`content_main.xml`) donde se muestran los fragmentos.
</details>

**2. ¿Por qué la raíz de `activity_main.xml` es un `CoordinatorLayout` y no un `ConstraintLayout`?**

<details>
<summary>Ver respuesta</summary>

Porque `CoordinatorLayout` coordina el comportamiento de sus hijos: por ejemplo, desplaza el FAB cuando aparece una *Snackbar* o permite que la barra reaccione al scroll del contenido.
</details>

**3. ¿Qué hace la etiqueta `<include layout="@layout/content_main" />`?**

<details>
<summary>Ver respuesta</summary>

Inserta en ese punto el contenido del layout `content_main.xml`, como si estuviera escrito ahí. Sirve para separar la estructura general de la pantalla del contenido principal.
</details>

**4. ¿Para qué sirve `setSupportActionBar(binding.toolbar)`?**

<details>
<summary>Ver respuesta</summary>

Para que la `MaterialToolbar` definida en el layout actúe como barra de acción de la actividad: en ella se mostrarán el título, el menú de opciones y la flecha *Up*. La plantilla usa un tema sin barra (`NoActionBar`) precisamente para poner la suya propia.
</details>

**5. ¿Qué atributo del `FloatingActionButton` indica su icono, y qué icono trae por defecto?**

<details>
<summary>Ver respuesta</summary>

`app:srcCompat`. Por defecto es `@android:drawable/ic_dialog_email`, un icono de sobre del *stock* de Android.
</details>

**6. ¿Qué método de `MainActivity` se ejecuta al pulsar la flecha de volver de la barra, y qué hace?**

<details>
<summary>Ver respuesta</summary>

`onSupportNavigateUp()`. Pide al `NavController` que vuelva al destino anterior con `navigateUp(appBarConfiguration)`; si no puede, aplica el comportamiento por defecto.
</details>

---

## 📚 Para saber más

- [Cómo configurar la barra de la app](https://developer.android.com/develop/ui/views/components/appbar/setting-up?hl=es-419) (developer.android.com)
- [AppBarConfiguration](https://developer.android.com/reference/androidx/navigation/ui/AppBarConfiguration) (developer.android.com, en inglés)
- [Material Design. Primeros pasos con Material Components para Android](https://material.io/develop/android/docs/getting-started) (material.io, en inglés)

---

[⬅️ Índice de la unidad](../README.md#ut03--desarrollo-de-aplicaciones-para-dispositivos-móviles-persistencia-sensores) · [1.2 Navegación ➡️](01-2-navegacion.md)
