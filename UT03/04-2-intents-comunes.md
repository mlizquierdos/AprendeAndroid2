# 4.2 Intents de uso común

> **Unidad 3 · Desarrollo de aplicaciones para dispositivos móviles. Persistencia, sensores**
> Módulo: Programación multimedia y dispositivos móviles (2º DAM)

## Objetivos

Al terminar este apartado deberías ser capaz de:

- Usar Intents implícitos de uso común: abrir una web, llamar, enviar un correo, compartir o abrir un mapa.
- Evitar que la app se cierre cuando no hay ninguna app que pueda atender un Intent.
- Distinguir los tipos de almacenamiento de un dispositivo Android y saber cuáles requieren permisos.
- Elegir imágenes con el selector de fotos y abrir o crear documentos con el *Storage Access Framework*.
- Leer y escribir el contenido de un `Uri` con `ContentResolver`, y guardar una copia en el almacenamiento de la app.

---

En el apartado anterior aprendimos a recibir un resultado de otra actividad. Muchas de las actividades más útiles **no son nuestras**: son de las apps del sistema (navegador, teléfono, correo, galería, cámara…) y responden a **Intents de uso común** que cualquier app puede lanzar.

---

## 1. Intents de uso común

### 1.1 Recordatorio: Intents implícitos

En la UT02 usamos sobre todo **Intents explícitos**, que indican la clase exacta que se abre (`Intent(this, SegundaActivity::class.java)`). Un **Intent implícito**, en cambio, **no dice qué app** debe abrirse, sino **qué se quiere hacer**:

- una **acción** (`Intent.ACTION_VIEW`, `ACTION_SEND`…),
- y, normalmente, unos **datos** (un `Uri`) y/o un **tipo MIME**.

Android busca las apps que han declarado, en su manifiesto, que saben hacer esa acción (sus *intent filters*). Si hay una, la abre; si hay varias, deja elegir al usuario.

### 1.2 Los más habituales

| Para… | Acción | Datos / extras |
|-------|--------|----------------|
| Abrir una página web | `ACTION_VIEW` | `Uri.parse("https://...")` |
| Abrir el marcador con un número | `ACTION_DIAL` | `Uri.parse("tel:600123456")` |
| Escribir un correo | `ACTION_SENDTO` | `Uri.parse("mailto:")` + `EXTRA_EMAIL`, `EXTRA_SUBJECT`, `EXTRA_TEXT` |
| Compartir un texto | `ACTION_SEND` | tipo `"text/plain"` + `EXTRA_TEXT` |
| Abrir una ubicación en un mapa | `ACTION_VIEW` | `Uri.parse("geo:0,0?q=Puerta+del+Sol,+Madrid")` |
| Hacer una foto / grabar un vídeo | `MediaStore.ACTION_IMAGE_CAPTURE` / `ACTION_VIDEO_CAPTURE` | `EXTRA_OUTPUT` con el `Uri` donde guardarlo (apartado 4.3, contratos `TakePicture` y `CaptureVideo`) |
| Elegir un contacto de la agenda | `ACTION_PICK` | `ContactsContract.Contacts.CONTENT_URI` (contrato `PickContact`) |
| Abrir un fichero de un tipo | `ACTION_OPEN_DOCUMENT` | tipo MIME, por ejemplo `"image/*"` (sección 2.3) |

```kotlin
// Abrir una página web
startActivity(Intent(Intent.ACTION_VIEW, Uri.parse("https://developer.android.com")))

// Marcar un teléfono (el usuario decide si llama)
startActivity(Intent(Intent.ACTION_DIAL, Uri.parse("tel:600123456")))

// Redactar un correo: con mailto: solo se ofrecen apps de correo
val correo = Intent(Intent.ACTION_SENDTO, Uri.parse("mailto:")).apply {
    putExtra(Intent.EXTRA_EMAIL, arrayOf("profesorado@instituto.es"))
    putExtra(Intent.EXTRA_SUBJECT, "Duda sobre la UT03")
    putExtra(Intent.EXTRA_TEXT, "Hola, tengo una duda sobre Room...")
}
startActivity(correo)

// Compartir un texto: createChooser muestra siempre el selector de apps
val compartir = Intent(Intent.ACTION_SEND).apply {
    type = "text/plain"
    putExtra(Intent.EXTRA_TEXT, "Estoy aprendiendo Room en 2º DAM")
}
startActivity(Intent.createChooser(compartir, "Compartir con..."))

// Abrir un mapa
startActivity(Intent(Intent.ACTION_VIEW, Uri.parse("geo:0,0?q=Puerta+del+Sol,+Madrid")))
```

> 📝 **`ACTION_DIAL` frente a `ACTION_CALL`.** `ACTION_DIAL` abre el marcador con el número escrito y el usuario decide si llama: **no necesita permisos**. `ACTION_CALL` llama directamente y exige el permiso `CALL_PHONE`. Salvo que sea imprescindible, usa siempre `ACTION_DIAL`: es más seguro para el usuario.

### 1.3 ¿Y si no hay ninguna app que lo atienda?

Si ninguna app instalada sabe hacer la acción (por ejemplo, un dispositivo sin app de correo configurada), `startActivity()` lanza una **`ActivityNotFoundException`** y la app se cierra. Hay que preverlo:

```kotlin
try {
    startActivity(correo)
} catch (e: ActivityNotFoundException) {
    Snackbar.make(binding.root, R.string.sin_app_correo, Snackbar.LENGTH_LONG).show()
}
```

> 💡 **Visibilidad de paquetes.** En código antiguo verás la comprobación `if (intent.resolveActivity(packageManager) != null)` antes de lanzar. Desde Android 11, por privacidad, una app **no puede ver** qué otras apps hay instaladas salvo que lo declare en su manifiesto con un elemento `<queries>`; sin él, esa comprobación devuelve `null` aunque la app exista. Por eso hoy se recomienda **lanzar el Intent y capturar la excepción**.

> 💡 **Nuestras apps también pueden responder a acciones genéricas.** Igual que la app de mapas declara que sabe hacer `ACTION_VIEW` con `geo:`, una actividad nuestra puede declarar en el manifiesto un `<intent-filter>` con una acción, una categoría y un tipo de datos, y aparecerá como opción cuando otra app lance ese Intent (por ejemplo, para recibir textos compartidos con `ACTION_SEND`). Lo tienes explicado en *Intents comunes* ("Para saber más").

---

## 2. Accediendo a los ficheros del dispositivo

### 2.1 Tipos de almacenamiento

| Almacenamiento | Dónde / cómo | ¿Lo ven otras apps? | ¿Permisos? | Se borra al desinstalar |
|----------------|--------------|---------------------|------------|-------------------------|
| **Interno de la app** | `filesDir`, `cacheDir` | No | **No** | Sí |
| **Externo de la app** | `getExternalFilesDir(...)` | No (en la práctica) | **No** | Sí |
| **Compartido**: fotos, vídeos, audio | Galería (`MediaStore`) | Sí | Depende (ver abajo) | No |
| **Compartido**: documentos y otros ficheros | Carpetas como *Descargas* | Sí | No, con los selectores del sistema | No |
| **Base de datos / preferencias** | Room, DataStore | No | No | Sí |

Desde Android 10, Android aplica el **almacenamiento con ámbito** (*scoped storage*): cada app tiene acceso libre a **sus** ficheros, pero **no** puede recorrer libremente el almacenamiento compartido. Para acceder a un fichero que no es suyo, lo normal es que **el usuario lo elija** con un selector del sistema. Y la gran ventaja: **elegir un fichero con un selector del sistema no requiere ningún permiso**, porque es el propio usuario quien concede el acceso a ese fichero concreto.

### 2.2 Elegir una imagen: el selector de fotos

El **selector de fotos** (*Photo Picker*) es la forma recomendada hoy de elegir imágenes o vídeos. Muestra una interfaz del sistema con las fotos del usuario y devuelve **solo** las que elija. Se usa con el contrato `PickVisualMedia` del apartado 4.1:

```kotlin
private val elegirImagen =
    registerForActivityResult(ActivityResultContracts.PickVisualMedia()) { uri ->
        if (uri != null) {
            binding.ivFoto.setImageURI(uri)
        } else {
            Log.d("Foto", "El usuario no ha elegido ninguna imagen")
        }
    }

// Al pulsar el botón "Galería"
elegirImagen.launch(PickVisualMediaRequest(ActivityResultContracts.PickVisualMedia.ImageOnly))
```

El tipo de contenido se indica en `PickVisualMediaRequest`:

| Valor | Muestra |
|-------|---------|
| `PickVisualMedia.ImageOnly` | Solo imágenes |
| `PickVisualMedia.VideoOnly` | Solo vídeos |
| `PickVisualMedia.ImageAndVideo` | Imágenes y vídeos |
| `PickVisualMedia.SingleMimeType("image/gif")` | Un tipo concreto |

Para elegir **varias** imágenes se usa `PickMultipleVisualMedia(maximo)`, cuyo callback recibe una `List<Uri>`.

> 📝 En dispositivos antiguos donde el selector de fotos no está disponible, la biblioteca recurre automáticamente a la acción `ACTION_OPEN_DOCUMENT`. No tienes que hacer nada.

### 2.3 Abrir y crear documentos: *Storage Access Framework*

Para otros tipos de ficheros (un PDF, un texto…), Android ofrece el ***Storage Access Framework*** (SAF): un explorador de ficheros del sistema en el que el usuario elige un fichero existente o decide dónde crear uno nuevo.

```kotlin
// Abrir un documento de texto existente
private val abrirTexto =
    registerForActivityResult(ActivityResultContracts.OpenDocument()) { uri ->
        if (uri != null) leerTexto(uri)
    }
// ...
abrirTexto.launch(arrayOf("text/plain"))          // tipos MIME admitidos

// Crear un documento nuevo donde elija el usuario
private val crearTexto =
    registerForActivityResult(ActivityResultContracts.CreateDocument("text/plain")) { uri ->
        if (uri != null) escribirTexto(uri, binding.etNotas.text.toString())
    }
// ...
crearTexto.launch("notas.txt")                    // nombre propuesto
```

> 💡 El contrato `GetContent("image/*")` también permite elegir un fichero de un tipo. Es más antiguo y más genérico: para imágenes y vídeos, usa el selector de fotos.

El *Storage Access Framework* no solo muestra el almacenamiento del dispositivo: permite elegir documentos de cualquier **proveedor de documentos** instalado, como una **tarjeta SD** o servicios **en la nube** (Google Drive, por ejemplo). Y, como es el propio usuario quien elige el fichero, **no se requiere ningún permiso**.

#### Lo mismo, con un Intent: `ACTION_OPEN_DOCUMENT` y `ACTION_GET_CONTENT`

Los contratos `OpenDocument` y `GetContent` construyen por dentro un Intent con las acciones `ACTION_OPEN_DOCUMENT` y `ACTION_GET_CONTENT`. En otros materiales verás esos Intents creados a mano y lanzados con el contrato genérico `StartActivityForResult` (apartado 4.1):

```kotlin
private val cargadorImagen =
    registerForActivityResult(ActivityResultContracts.StartActivityForResult()) { resultado ->
        if (resultado.resultCode == RESULT_OK) {
            val uri: Uri? = resultado.data?.data       // el Uri llega en los datos del Intent
            binding.ivFoto.setImageURI(uri)
        }
    }

// ...
val intent = Intent(Intent.ACTION_OPEN_DOCUMENT).apply {
    addCategory(Intent.CATEGORY_OPENABLE)
    type = "image/*"
}
cargadorImagen.launch(intent)
```

Es equivalente a `OpenDocument`, pero más largo: hay que construir el Intent, comprobar el `resultCode` y extraer el `Uri` del `Intent` de respuesta. Con los contratos específicos, todo eso desaparece.

¿Y qué diferencia hay entre las dos acciones?

| Acción (contrato) | Uso recomendado |
|-------------------|-----------------|
| `ACTION_GET_CONTENT` (`GetContent`) | **Leer o importar** datos una vez, por ejemplo, una imagen que vamos a copiar en la app. El acceso al `Uri` es temporal. |
| `ACTION_OPEN_DOCUMENT` (`OpenDocument`) | Acceder a un documento **gestionado por un proveedor** de forma **duradera**: la app puede pedir un permiso persistente (sección 2.5) y seguir abriéndolo, e incluso modificándolo, en otras sesiones. |

### 2.4 Leer y escribir un `Uri`: `ContentResolver`

Los selectores **no devuelven una ruta** de fichero (`/storage/...`), sino un **`Uri` de contenido** como este:

```
content://com.android.providers.media.documents/document/image%3A1000
```

Es una referencia gestionada por un **proveedor de contenidos**, no un fichero al que podamos acceder con `File`. Para leer o escribir su contenido se usa el **`ContentResolver`** de la app, que nos da un *stream* como los de la entrada/salida de ficheros de primero:

```kotlin
// Leer un texto (operación de E/S → fuera del hilo principal)
private fun leerTexto(uri: Uri) {
    lifecycleScope.launch {
        val texto = withContext(Dispatchers.IO) {
            contentResolver.openInputStream(uri)?.bufferedReader()?.use { it.readText() }
        }
        binding.etNotas.setText(texto ?: "")
    }
}

// Escribir un texto
private fun escribirTexto(uri: Uri, texto: String) {
    lifecycleScope.launch {
        withContext(Dispatchers.IO) {
            contentResolver.openOutputStream(uri)?.bufferedWriter()?.use { it.write(texto) }
        }
        Snackbar.make(binding.root, R.string.fichero_guardado, Snackbar.LENGTH_SHORT).show()
    }
}
```

Fíjate en que aplicamos lo aprendido en el apartado 3.5: la lectura y la escritura son operaciones de **entrada/salida**, así que se hacen con `withContext(Dispatchers.IO)`. Y `use { }` cierra el *stream* automáticamente, como el *try-with-resources* de Java.

### 2.5 Conservar la imagen elegida

Hay un detalle importante: el permiso para leer el `Uri` que devuelve el selector de fotos es **temporal**. Dura mientras exista la actividad, pero si guardamos ese `Uri` (en Room, por ejemplo) e intentamos abrirlo días después, puede que ya no tengamos acceso, o que el usuario haya borrado la foto de la galería.

Si la imagen debe conservarse (una foto de perfil, la portada de un libro…), lo más seguro es **hacer una copia** en el almacenamiento interno de la app:

```kotlin
// Copia el contenido del Uri en un fichero de la app y devuelve ese fichero
private suspend fun guardarCopia(uri: Uri, nombre: String): File =
    withContext(Dispatchers.IO) {
        val carpeta = File(filesDir, "fotos").apply { mkdirs() }
        val destino = File(carpeta, nombre)
        contentResolver.openInputStream(uri)?.use { entrada ->
            destino.outputStream().use { salida -> entrada.copyTo(salida) }
        }
        destino
    }
```

> 📝 Con `OpenDocument` existe otra opción: pedir un permiso **persistente** sobre el `Uri` con `contentResolver.takePersistableUriPermission(uri, Intent.FLAG_GRANT_READ_URI_PERMISSION)`. Aun así, si el usuario borra el fichero original, lo perdemos. La copia es más robusta.

---

## 3. Ejemplo: FotoPerfil (primera parte)

Vamos a empezar una app sencilla que permite elegir una **foto de perfil**. En este apartado la elegimos de la **galería**; en el 4.3 añadiremos la **cámara**.

Crea un proyecto **FotoPerfil** con la plantilla *Empty Views Activity* y activa View Binding. Para usar `lifecycleScope` necesitas la biblioteca `androidx.lifecycle:lifecycle-runtime-ktx`; las plantillas recientes ya la incluyen en el catálogo de versiones y, si no, añádela como las de ViewModel y LiveData (apartado 2.1). En `activity_main.xml`, un `ImageView` (`ivFoto`, de 200 × 200 dp, con `scaleType="centerCrop"`) y dos botones: **Galería** (`btnGaleria`) y **Cámara** (`btnCamara`, de momento sin usar).

```kotlin
class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding

    private val ficheroPerfil by lazy { File(File(filesDir, "fotos"), "perfil.jpg") }

    private val elegirImagen =
        registerForActivityResult(ActivityResultContracts.PickVisualMedia()) { uri ->
            if (uri != null) {
                lifecycleScope.launch {
                    guardarCopia(uri, "perfil.jpg")
                    mostrarFotoPerfil()
                }
            }
        }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        mostrarFotoPerfil()           // al abrir la app, si ya había foto, se muestra

        binding.btnGaleria.setOnClickListener {
            elegirImagen.launch(
                PickVisualMediaRequest(ActivityResultContracts.PickVisualMedia.ImageOnly)
            )
        }
    }

    private fun mostrarFotoPerfil() {
        if (ficheroPerfil.exists()) {
            binding.ivFoto.setImageDrawable(null)        // fuerza a recargar la imagen
            binding.ivFoto.setImageURI(Uri.fromFile(ficheroPerfil))
        } else {
            binding.ivFoto.setImageResource(R.drawable.ic_launcher_foreground)
        }
    }

    // guardarCopia(): la función del apartado 2.5
}
```

Ejecuta la app, elige una foto, ciérrala y vuelve a abrirla: **la foto de perfil se conserva**, porque está en el almacenamiento interno de la app.

> 📝 `setImageDrawable(null)` antes de `setImageURI` es necesario porque `ImageView` no vuelve a cargar una imagen si recibe el **mismo** `Uri` que ya tenía, aunque el fichero haya cambiado. Para apps con muchas imágenes se usan bibliotecas como **Coil** o **Glide**, que cargan y escalan las imágenes de forma eficiente; quedan fuera de este curso.

---

## 4. Practica

1. Crea un proyecto **IntentsComunes** con una pantalla de botones que: abra la web del instituto, marque un teléfono, prepare un correo a una dirección con asunto y texto, comparta un texto con `createChooser` y abra una dirección en el mapa.
2. Prueba el botón del correo en un emulador **sin** cuenta de correo configurada. Comprueba que la app no se cierra y muestra un mensaje.
3. Completa el ejemplo **FotoPerfil** de la sección 3 con la galería. Cierra la app y comprueba que la foto se conserva. Abre el **Device Explorer** de Android Studio (*View › Tool Windows › Device Explorer*) y localiza el fichero en `/data/data/<paquete>/files/fotos/`.
4. Añade un botón que permita elegir **hasta 3 imágenes** con `PickMultipleVisualMedia(3)` y muestre cuántas se han elegido.
5. Crea un pequeño **bloc de notas**: un `EditText` multilínea y dos botones, **Abrir** (`OpenDocument`) y **Guardar como** (`CreateDocument`). Usa `ContentResolver` y corrutinas para leer y escribir.
6. **Reto (MiBiblioteca):** añade a la entidad `Libro` una columna `portada: String?` con la ruta de la imagen (recuerda subir la versión de la base de datos). En la pantalla de alta, añade un botón para elegir la portada de la galería, guarda una copia con un nombre único (por ejemplo, `portada_<tiempo>.jpg`) y guarda su ruta en el libro. Muéstrala en la lista.

---

## 5. Autoevaluación

1. ¿Qué diferencia hay entre un Intent explícito y uno implícito? ¿Qué elementos suele tener un Intent implícito?
2. Escribe el Intent para abrir el marcador con el número 600 123 456. ¿Por qué es preferible `ACTION_DIAL` a `ACTION_CALL`?
3. ¿Qué ocurre si se lanza un Intent implícito y no hay ninguna app que lo atienda? ¿Cómo se evita que la app se cierre?
4. ¿Qué tipos de almacenamiento tiene una app Android? ¿Cuáles se pueden usar sin pedir permisos?
5. ¿Por qué elegir un fichero con un selector del sistema no requiere permisos?
6. ¿Qué contrato se usa para el selector de fotos? ¿Y para abrir y para crear un documento?
7. ¿Qué es un `Uri` de contenido? ¿Cómo se lee su contenido?
8. ¿Por qué no basta con guardar en la base de datos el `Uri` que devuelve el selector de fotos? ¿Qué alternativa es más robusta?

---

## 📚 Para saber más (documentación oficial)

- [Intents comunes](https://developer.android.com/guide/components/intents-common?hl=es-419) · Catálogo de Intents implícitos para tareas habituales: alarmas, calendario, cámara, contactos, correo, mapas…
- [Selector de fotos](https://developer.android.com/training/data-storage/shared/photopicker?hl=es-419) · Cómo elegir imágenes y vídeos sin permisos con el selector de fotos del sistema.
- [Cómo acceder a documentos y otros archivos desde el almacenamiento compartido](https://developer.android.com/training/data-storage/shared/documents-files?hl=es-419) · El *Storage Access Framework*: abrir, crear y gestionar documentos.
- [Descripción general del almacenamiento de archivos y datos](https://developer.android.com/training/data-storage?hl=es-419) · Todas las opciones de almacenamiento de Android y cuándo usar cada una.

---

⬅️ [4.1 Intents a actividades con valor de retorno](04-1-intents-con-resultado.md) · 🏠 [Índice](../README.md) · ➡️ [4.3 Obteniendo una imagen de la cámara](04-3-imagen-camara.md)
