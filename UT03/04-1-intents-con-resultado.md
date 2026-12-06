# 4.1 Intents a actividades con valor de retorno

> **Unidad 3 · Desarrollo de aplicaciones para dispositivos móviles. Persistencia, sensores**
> Módulo: Programación multimedia y dispositivos móviles (2º DAM)

## Objetivos

Al terminar este apartado deberías ser capaz de:

- Explicar cómo una actividad puede lanzar otra y recibir un resultado de ella.
- Usar la API de resultados de actividad: `registerForActivityResult`, contratos y `ActivityResultLauncher`.
- Devolver un resultado desde una actividad con `setResult()` y `finish()`.
- Conocer los contratos predefinidos más habituales (`StartActivityForResult`, `PickVisualMedia`, `TakePicture`, `RequestPermission`…).
- Explicar por qué el registro del *callback* debe hacerse siempre al crear la actividad o el fragmento.

---

Los dispositivos móviles disponen de recursos hardware como las **cámaras** o los **sensores**, que permiten obtener imágenes, vídeos e información del entorno: las coordenadas GPS, la orientación del dispositivo…

Muchos de estos recursos los gestionan **aplicaciones concretas** (la app de cámara, la galería) o el **propio sistema**, y responden a **Intents genéricos** que cualquier otra actividad puede lanzar. En este punto veremos cómo acceder a ellos desde nuestras apps, con dos ejemplos: **elegir una imagen de la galería** y **hacer una foto con la cámara**.

Pero antes hay que resolver una cuestión: en la UT02 lanzábamos actividades con `startActivity()` y nos olvidábamos de ellas. Ahora necesitamos que la otra actividad **nos devuelva algo**: la imagen elegida, la foto hecha, la respuesta del usuario a un permiso…

---

## 1. Actividades que devuelven un resultado

El esquema es siempre el mismo:

```mermaid
sequenceDiagram
    participant A as Nuestra actividad
    participant B as Otra actividad<br/>(nuestra o de otra app)
    A->>B: 1. lanza un Intent
    Note over B: el usuario hace algo<br/>(escribe, elige, fotografía…)
    B-->>A: 2. devuelve un resultado y se cierra
    A->>A: 3. un callback recibe el resultado
```

### 1.1 La forma antigua: `startActivityForResult`

Durante años se usó `startActivityForResult(intent, codigo)` para lanzar la actividad, y se recogía el resultado sobrescribiendo `onActivityResult(codigo, resultado, datos)`. Todos los resultados de la actividad llegaban al **mismo método**, y había que distinguirlos con un `when` por el código de petición.

Desde la versión **1.2.0** de la biblioteca de actividades de AndroidX (`androidx.activity:activity`, `activity-ktx` en Kotlin), estos métodos están **obsoletos** (*deprecated*) en favor de la nueva **API de resultados de actividad**, que, entre otras cosas, resuelve los problemas que daba el modelo anterior al trabajar con fragmentos. Los verás en tutoriales antiguos; no los uses.

### 1.2 La forma actual: la API de resultados de actividad

La API actual (*Activity Result API*, de AndroidX) se basa en tres piezas:

| Pieza | Qué es |
|-------|--------|
| **Contrato** (`ActivityResultContract<I, O>`) | Define **qué se pide** (el tipo de entrada `I`) y **qué se devuelve** (el tipo de salida `O`). Hay contratos predefinidos para las tareas habituales. |
| **Callback** | Un objeto `ActivityResultCallback<O>`, interfaz con el único método `onActivityResult(resultado)`. En la práctica, gracias a la conversión SAM, es una **lambda** escrita fuera del paréntesis, que recibe el resultado **ya con su tipo** (`O`). |
| **Lanzador** (`ActivityResultLauncher<I>`) | El objeto que devuelve `registerForActivityResult()` y con el que se lanza la petición mediante `launch(entrada)`. |

```kotlin
// 1. Registro: contrato + callback → lanzador
private val lanzador = registerForActivityResult(UnContrato()) { resultado ->
    // 3. Aquí llega el resultado, ya con su tipo
}

// 2. Lanzamiento (por ejemplo, al pulsar un botón)
lanzador.launch(entrada)
```

Ventajas frente a la forma antigua:

- Cada petición tiene **su propio callback**: nada de códigos de petición ni de un `when` gigante.
- Los resultados están **tipados**: el contrato de "elegir imagen" devuelve directamente un `Uri?`; el de "pedir permiso", un `Boolean`.
- Funciona igual en **actividades y fragmentos**.

---

## 2. Registro de callbacks para obtener resultados

### 2.1 Cuándo registrar

> ⚠️ **`registerForActivityResult()` debe llamarse siempre al crear la actividad o el fragmento**: como inicialización de una **propiedad** (lo habitual) o dentro de `onCreate()`. **Nunca** dentro de un `setOnClickListener` ni de forma condicional. Si se registra después de que la actividad haya arrancado, la app se cierra con una `IllegalStateException`.

¿Por qué esta norma? Mientras el usuario está en la otra app (la cámara, por ejemplo), Android puede **destruir nuestra actividad, e incluso nuestro proceso**, por falta de memoria. Cuando el usuario vuelve, Android **recrea** la actividad y le entrega el resultado. Para saber a qué callback entregárselo, el callback tiene que estar registrado **otra vez, en el mismo orden**, cada vez que se crea la actividad. Si el registro dependiera de un clic, tras la recreación no existiría.

Por la misma razón, **lanzar** (`launch()`) sí se hace donde queramos, normalmente al pulsar un botón.

### 2.2 Ejemplo con nuestras propias actividades

Vamos a aplicarlo entre dos actividades de una misma app: `MainActivity` muestra un nombre y lanza `EditarNombreActivity` para cambiarlo; esta devuelve el nombre nuevo.

**La actividad que devuelve el resultado** (`EditarNombreActivity`):

```kotlin
class EditarNombreActivity : AppCompatActivity() {

    private lateinit var binding: ActivityEditarNombreBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityEditarNombreBinding.inflate(layoutInflater)
        setContentView(binding.root)

        // Recibimos el nombre actual (como en la UT02)
        binding.etNombre.setText(intent.getStringExtra(EXTRA_NOMBRE))

        binding.btnGuardar.setOnClickListener {
            val datos = Intent().putExtra(EXTRA_NOMBRE, binding.etNombre.text.toString())
            setResult(RESULT_OK, datos)       // resultado: OK + datos
            finish()                          // cerramos y volvemos
        }

        binding.btnCancelar.setOnClickListener {
            setResult(RESULT_CANCELED)        // resultado: cancelado, sin datos
            finish()
        }
    }

    companion object {
        const val EXTRA_NOMBRE = "nombre"
    }
}
```

- **`setResult(código, datos)`** fija el resultado que recibirá quien lanzó la actividad. El código suele ser `RESULT_OK` o `RESULT_CANCELED`; los datos, un `Intent` con *extras*.
- **`finish()`** cierra la actividad y devuelve el control.
- Si el usuario pulsa **Atrás** sin guardar, el resultado es automáticamente `RESULT_CANCELED`.

**La actividad que la lanza** (`MainActivity`):

```kotlin
class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding

    // Registro: como propiedad, al crear la actividad
    private val editarNombre =
        registerForActivityResult(ActivityResultContracts.StartActivityForResult()) { resultado ->
            if (resultado.resultCode == RESULT_OK) {
                val nombre = resultado.data?.getStringExtra(EditarNombreActivity.EXTRA_NOMBRE)
                binding.tvNombre.text = nombre
            } else {
                Snackbar.make(binding.root, R.string.edicion_cancelada, Snackbar.LENGTH_SHORT).show()
            }
        }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        binding.btnEditar.setOnClickListener {
            // Lanzamiento: al pulsar el botón
            val intent = Intent(this, EditarNombreActivity::class.java)
                .putExtra(EditarNombreActivity.EXTRA_NOMBRE, binding.tvNombre.text.toString())
            editarNombre.launch(intent)
        }
    }
}
```

`StartActivityForResult` es el contrato **genérico**: su entrada es un `Intent` y su salida, un `ActivityResult` con dos propiedades:

| Propiedad | Contenido |
|-----------|-----------|
| `resultCode` | `RESULT_OK`, `RESULT_CANCELED`… |
| `data` | El `Intent` con los datos devueltos (puede ser `null`). |

> 📝 Recuerda registrar `EditarNombreActivity` en el `AndroidManifest.xml` (Android Studio lo hace al crearla con *New › Activity*).

---

## 3. Contratos predefinidos

Para las tareas más habituales, AndroidX ofrece contratos ya preparados en la clase `ActivityResultContracts`. Con ellos ni siquiera hay que construir el `Intent`:

| Contrato | Entrada (`launch(...)`) | Salida (callback) | Para qué |
|----------|-------------------------|-------------------|----------|
| `StartActivityForResult` | `Intent` | `ActivityResult` | Genérico: cualquier actividad. |
| **`PickVisualMedia`** | `PickVisualMediaRequest` | `Uri?` | Elegir una imagen o vídeo con el **selector de fotos** (4.2). |
| `GetContent` | Tipo MIME (`"image/*"`) | `Uri?` | Elegir un fichero de un tipo (4.2). |
| `OpenDocument` | `Array<String>` de tipos MIME | `Uri?` | Abrir un documento del almacenamiento (4.2). |
| `CreateDocument` | Nombre del fichero | `Uri?` | Crear un documento donde elija el usuario (4.2). |
| **`TakePicture`** | `Uri` donde guardar la foto | `Boolean` (¿se ha hecho?) | Hacer una foto a tamaño completo (4.3). |
| `TakePicturePreview` | `null` | `Bitmap?` | Hacer una foto en miniatura (4.3). |
| **`RequestPermission`** | Nombre del permiso | `Boolean` (¿concedido?) | Pedir un permiso (4.3). |
| `RequestMultiplePermissions` | `Array<String>` | `Map<String, Boolean>` | Pedir varios permisos a la vez. |

Compara el código del ejemplo anterior con este, que pide al usuario elegir una imagen:

```kotlin
private val elegirImagen =
    registerForActivityResult(ActivityResultContracts.PickVisualMedia()) { uri ->
        if (uri != null) binding.ivFoto.setImageURI(uri)
    }

// ...
binding.btnGaleria.setOnClickListener {
    elegirImagen.launch(PickVisualMediaRequest(ActivityResultContracts.PickVisualMedia.ImageOnly))
}
```

Ni `Intent`, ni `resultCode`, ni *extras*: el callback recibe directamente el `Uri` de la imagen, o `null` si el usuario ha cancelado. Lo estudiaremos en el apartado 4.2.

---

## 4. Desde un fragmento

En un fragmento se hace exactamente igual: `registerForActivityResult` también es un método de `Fragment`, y la norma es la misma (registrar como propiedad).

```kotlin
class FirstFragment : Fragment() {

    private val elegirImagen =
        registerForActivityResult(ActivityResultContracts.PickVisualMedia()) { uri ->
            // ...
        }
}
```

> 📝 Para pasar resultados **entre fragmentos** de una misma actividad (por ejemplo, entre los destinos de un grafo de navegación) no se usa esta API: lo más sencillo es un **ViewModel compartido** (`activityViewModels()`, punto 2), y también existe la *Fragment Result API* (tienes el enlace en los enlaces web del punto 3 de la UT02).

---

## 5. Practica

Crea un proyecto **ResultadosDemo** con la plantilla *Empty Views Activity* y activa View Binding.

1. Reproduce el ejemplo del apartado 2.2: `MainActivity` con un `TextView` y un botón **Editar**, y `EditarNombreActivity` con un `EditText` y los botones **Guardar** y **Cancelar**.
2. Comprueba los tres casos: guardar, cancelar y pulsar **Atrás**. ¿Qué `resultCode` llega en cada uno?
3. Añade una segunda actividad `ElegirColorActivity` con tres botones (rojo, verde, azul) que devuelva el color elegido como un `Int` en un *extra*. Desde `MainActivity`, regístrala con **otro lanzador** y cambia el color de fondo del `TextView` con el resultado.
4. Prueba a mover el `registerForActivityResult(...)` del ejercicio 3 dentro del `setOnClickListener`. Ejecuta y pulsa el botón. Anota el error y vuelve a dejarlo como propiedad.
5. Añade un botón **Elegir imagen** y un `ImageView` y usa el contrato `PickVisualMedia` del apartado 3 para mostrar una imagen de la galería del emulador. (Si la galería está vacía, abre la app *Cámara* del emulador y haz un par de fotos.)
6. **Reto:** crea tu propio contrato `EditarNombreContrato : ActivityResultContract<String, String?>()` que reciba el nombre actual y devuelva el nuevo (o `null` si se cancela). Implementa sus métodos `createIntent()` y `parseResult()` y úsalo en lugar de `StartActivityForResult`. ¿Qué ventaja tiene?

---

## 6. Autoevaluación

1. ¿Qué diferencia hay entre `startActivity()` y lanzar una actividad con la API de resultados?
2. ¿Por qué ya no se usan `startActivityForResult()` y `onActivityResult()`? ¿Qué inconvenientes tenían?
3. ¿Cuáles son las tres piezas de la API de resultados de actividad y qué papel cumple cada una?
4. ¿Dónde debe llamarse a `registerForActivityResult()` y por qué? ¿Y a `launch()`?
5. ¿Qué dos métodos usa una actividad para devolver un resultado? ¿Qué resultado recibe quien la lanzó si el usuario pulsa Atrás?
6. ¿Qué contiene el `ActivityResult` que recibe el callback del contrato `StartActivityForResult`?
7. ¿Qué contrato usarías para: (a) elegir una imagen de la galería; (b) hacer una foto a tamaño completo; (c) pedir el permiso de la cámara? ¿Qué recibe el callback en cada caso?

---

## 📚 Para saber más (documentación oficial)

- [Cómo obtener resultados de una actividad](https://developer.android.com/training/basics/intents/result?hl=es-419) · La API de resultados de actividad: registro, lanzamiento, contratos predefinidos y personalizados.

---

⬅️ [3.6 Acceso asíncrono a la base de datos](03-6-acceso-asincrono.md) · 🏠 [Índice](../README.md) · ➡️ [4.2 Intents de uso común](04-2-intents-comunes.md)
