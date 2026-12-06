# 4.3 Obteniendo una imagen de la cámara

> **Unidad 3 · Desarrollo de aplicaciones para dispositivos móviles. Persistencia, sensores**
> Módulo: Programación multimedia y dispositivos móviles (2º DAM)

## Objetivos

Al terminar este apartado deberías ser capaz de:

- Distinguir entre obtener una miniatura de la cámara y obtener la foto a tamaño completo.
- Configurar un `FileProvider` para compartir un fichero de la app con la app de cámara.
- Explicar qué son los permisos peligrosos y cómo se solicitan en tiempo de ejecución.
- Gestionar todos los casos de un permiso: concedido, denegado, con explicación previa y denegado de forma permanente.
- Hacer una foto con la cámara del dispositivo y mostrarla en la app.

---

Terminamos la unidad con el ejemplo que anunciamos al principio del punto 4: **hacer una foto con la cámara** desde nuestra app. No vamos a programar una cámara (eso exigiría bibliotecas como CameraX): vamos a **pedírsela a la app de cámara del dispositivo** con un Intent, y a recoger el resultado con la API de resultados del apartado 4.1.

---

## 1. Dos formas de obtener una foto

| Contrato | Entrada | Resultado | Calidad |
|----------|---------|-----------|---------|
| `TakePicturePreview` | `null` | `Bitmap?` con la foto | **Miniatura** de baja resolución. Útil solo para previsualizaciones pequeñas. |
| **`TakePicture`** | Un `Uri` donde **guardar** la foto | `Boolean`: si se ha hecho | **Tamaño completo**, guardada en el fichero que indiquemos. |

La forma sencilla:

```kotlin
private val miniatura =
    registerForActivityResult(ActivityResultContracts.TakePicturePreview()) { bitmap ->
        if (bitmap != null) binding.ivFoto.setImageBitmap(bitmap)
    }
// ...
miniatura.launch(null)
```

Funciona, pero la imagen es muy pequeña y no queda guardada. Para una foto de verdad usaremos **`TakePicture`**, que tiene una particularidad: **somos nosotros quienes decidimos dónde se guarda la foto**, y le pasamos a la app de cámara un `Uri` donde escribirla.

Y aquí surge un problema: la app de cámara es **otra app**, y no puede escribir en el almacenamiento interno de la nuestra (`filesDir`). Para darle acceso a **un fichero concreto** necesitamos un **proveedor de almacenamiento**.

---

## 2. Preparando un proveedor de almacenamiento: `FileProvider`

`FileProvider` es un **proveedor de contenidos** de AndroidX que convierte un fichero de nuestra app en un **`Uri` de contenido** (`content://...`) que podemos **compartir temporalmente** con otra app, sin exponer el resto de nuestros ficheros. Es lo contrario de lo que hacíamos en el apartado 4.2: allí otra app nos daba un `Uri`; aquí se lo damos nosotros.

Se configura en tres pasos.

### 2.1 Declarar el proveedor en el manifiesto

Dentro de `<application>`, en `AndroidManifest.xml`:

```xml
<provider
    android:name="androidx.core.content.FileProvider"
    android:authorities="${applicationId}.fileprovider"
    android:exported="false"
    android:grantUriPermissions="true">

    <meta-data
        android:name="android.support.FILE_PROVIDER_PATHS"
        android:resource="@xml/rutas_ficheros" />
</provider>
```

| Atributo | Significado |
|----------|-------------|
| `android:name` | La clase del proveedor: el `FileProvider` de AndroidX. |
| `android:authorities` | Nombre **único** del proveedor en el dispositivo. Se usa el id de la app más `.fileprovider` (`${applicationId}` lo sustituye Gradle por el id real). |
| `android:exported="false"` | Ninguna app puede acceder al proveedor por su cuenta… |
| `android:grantUriPermissions="true"` | …salvo a los `Uri` concretos para los que **nosotros** concedamos permiso temporal. |
| `<meta-data>` | Apunta al fichero XML con las carpetas que se pueden compartir. |

### 2.2 Indicar qué carpetas se comparten

Crea la carpeta `res/xml` (clic derecho en `res` › *New › Android Resource Directory*, tipo `xml`) y dentro el fichero `rutas_ficheros.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<paths>
    <!-- Subcarpeta "fotos" dentro de filesDir -->
    <files-path name="fotos" path="fotos/" />
</paths>
```

Solo se podrán compartir ficheros de la carpeta `filesDir/fotos/`: la misma que usamos para la foto de la galería en el apartado 4.2.

Cada elemento de ruta sigue la sintaxis `<elemento name="nombre" path="carpeta/" />`, donde `name` es el nombre que aparecerá en el `Uri` y `path`, la subcarpeta. Los elementos disponibles son:

| Elemento | Carpeta a la que se refiere | Cómo se obtiene en código |
|----------|-----------------------------|---------------------------|
| `<files-path>` | Almacenamiento **interno** de la app | `filesDir` (`getFilesDir()`) |
| `<cache-path>` | Caché del almacenamiento interno | `cacheDir` (`getCacheDir()`) |
| `<external-files-path>` | Almacenamiento **externo** de la app | `getExternalFilesDir(...)` |
| `<external-cache-path>` | Caché del almacenamiento externo de la app | `externalCacheDir` |
| `<external-media-path>` | Carpetas multimedia externas de la app | `externalMediaDirs` |
| `<external-path>` | Raíz del almacenamiento externo compartido | `Environment.getExternalStorageDirectory()` (obsoleto; con el almacenamiento con ámbito, apenas se usa) |

### 2.3 Crear el fichero y obtener su `Uri`

```kotlin
// Crea un fichero vacío en filesDir/fotos y devuelve su Uri compartible
private fun crearUriFoto(): Uri {
    val carpeta = File(filesDir, "fotos").apply { mkdirs() }
    val fichero = File(carpeta, "camara_${System.currentTimeMillis()}.jpg")
    return FileProvider.getUriForFile(this, "$packageName.fileprovider", fichero)
}
```

- `FileProvider.getUriForFile()` recibe el contexto, la **misma autoridad** que en el manifiesto y el fichero.
- Devuelve un `Uri` como `content://com.example.fotoperfil.fileprovider/fotos/camara_1765028000000.jpg`.
- Usamos un **nombre distinto en cada foto** (con la hora) para no sobrescribir la anterior y evitar que el `ImageView` muestre una versión antigua de la imagen.

> ⚠️ Si la autoridad de `getUriForFile()` no coincide con la del manifiesto, o el fichero está en una carpeta que no figura en `rutas_ficheros.xml`, la app se cierra con una `IllegalArgumentException`.

#### Alternativa: el almacenamiento externo de la app

En otros materiales verás la foto guardada en el **almacenamiento externo de la app**, en su carpeta de imágenes, y con un fichero temporal:

```kotlin
val carpeta = getExternalFilesDir(Environment.DIRECTORY_PICTURES)
val fichero = File.createTempFile("foto_", ".jpg", carpeta)   // nombre único automático
val uri = FileProvider.getUriForFile(this, "$packageName.provider", fichero)
```

con `<external-files-path name="imagenes" path="Pictures/" />` en el XML de rutas y la autoridad terminada en `.provider`. Funciona igual: lo importante es que **la carpeta figure en el XML de rutas** y que **la autoridad coincida** con la del manifiesto (el sufijo, `.provider` o `.fileprovider`, es solo una convención). Como el almacenamiento externo de la app tampoco necesita permisos, elegir uno u otro es cuestión de preferencia; nosotros usamos el interno porque ahí ya guardamos la foto de la galería.

---

## 3. Obteniendo permisos para hacer fotos

### 3.1 Permisos en Android

Una app solo puede acceder a ciertos recursos o datos si tiene **permiso** para ello. Todos los permisos se **declaran** en el manifiesto con `<uses-permission>`, y se dividen en dos grandes tipos:

| Tipo | Ejemplos | ¿Cómo se concede? |
|------|----------|--------------------|
| **Normales** | `INTERNET`, `VIBRATE`, `SET_ALARM` | **Automáticamente** al instalar, por estar declarados. Suponen poco riesgo para la privacidad. |
| **Peligrosos** (*dangerous*) | `CAMERA`, `RECORD_AUDIO`, `ACCESS_FINE_LOCATION`, `READ_CONTACTS`, `POST_NOTIFICATIONS` | Además de declararlos, hay que **pedirlos al usuario mientras la app se ejecuta** (*permisos en tiempo de ejecución*), y el usuario puede **concederlos o denegarlos**, y **revocarlos** después desde los ajustes. |

Ya te encontraste uno en la UT02: `POST_NOTIFICATIONS`, para mostrar notificaciones desde Android 13.

### 3.2 ¿Necesitamos el permiso `CAMERA`?

Aquí hay un matiz importante:

- Si la app **no declara** el permiso `CAMERA`, puede pedir fotos a la app de cámara con un Intent **sin pedir ningún permiso**: es la app de cámara la que usa el hardware.
- Pero si la app **declara** `CAMERA` en el manifiesto (porque, por ejemplo, otra parte de la app usa la cámara directamente con CameraX), Android **exige que el permiso esté concedido** también para lanzar el Intent de la cámara. Si no lo está, la app se cierra con una `SecurityException`.

Como en muchas apps reales se declara, y porque es la forma de aprender a gestionar cualquier permiso peligroso (ubicación, micrófono, contactos…), en FotoPerfil vamos a **declarar el permiso y pedirlo como es debido**.

En `AndroidManifest.xml`, fuera de `<application>`:

```xml
<!-- La app usa la cámara, pero también funciona en dispositivos sin ella -->
<uses-feature
    android:name="android.hardware.camera"
    android:required="false" />

<uses-permission android:name="android.permission.CAMERA" />
```

`<uses-feature ... required="false">` informa a Google Play de que la app usa la cámara, pero que puede instalarse en dispositivos que no la tengan. En ellos, deberemos desactivar el botón de la cámara.

### 3.3 El flujo para pedir un permiso

Antes de usar la cámara hay que seguir siempre este flujo:

```mermaid
flowchart TD
    A[El usuario pulsa Cámara] --> B{¿Permiso ya<br/>concedido?}
    B -- Sí --> F[Hacer la foto]
    B -- No --> C{¿Hay que explicar<br/>por qué se pide?}
    C -- Sí --> D[Diálogo explicativo] --> E
    C -- No --> E[Pedir el permiso<br/>diálogo del sistema]
    E --> G{¿Concedido?}
    G -- Sí --> F
    G -- No --> H[Funcionar sin la cámara<br/>y avisar al usuario]
```

En código, con el contrato `RequestPermission` del apartado 4.1:

```kotlin
// Registro: el callback recibe true si el usuario concede el permiso
private val pedirPermisoCamara =
    registerForActivityResult(ActivityResultContracts.RequestPermission()) { concedido ->
        if (concedido) {
            hacerFoto()
        } else {
            mostrarPermisoDenegado()
        }
    }

private fun comprobarPermisoYHacerFoto() {
    when {
        // 1. Ya tenemos el permiso
        ContextCompat.checkSelfPermission(this, Manifest.permission.CAMERA) ==
                PackageManager.PERMISSION_GRANTED -> hacerFoto()

        // 2. El usuario lo denegó antes: explicamos para qué lo queremos
        shouldShowRequestPermissionRationale(Manifest.permission.CAMERA) ->
            mostrarExplicacion()

        // 3. Primera vez (o denegado permanentemente): lo pedimos
        else -> pedirPermisoCamara.launch(Manifest.permission.CAMERA)
    }
}

private fun mostrarExplicacion() {
    MaterialAlertDialogBuilder(this)
        .setTitle(R.string.permiso_camara_titulo)
        .setMessage(R.string.permiso_camara_explicacion)
        .setPositiveButton(R.string.continuar) { _, _ ->
            pedirPermisoCamara.launch(Manifest.permission.CAMERA)
        }
        .setNegativeButton(R.string.cancelar, null)
        .show()
}
```

Las piezas:

| Elemento | Qué hace |
|----------|----------|
| `ContextCompat.checkSelfPermission(contexto, permiso)` | Comprueba si el permiso **ya está concedido** (`PERMISSION_GRANTED`). Hay que comprobarlo **siempre** antes de usar el recurso: el usuario puede haberlo revocado desde los ajustes. |
| `shouldShowRequestPermissionRationale(permiso)` | Devuelve `true` si el usuario **ya denegó** el permiso una vez. Es el momento de **explicarle** para qué lo necesitamos antes de volver a pedirlo. |
| `pedirPermisoCamara.launch(permiso)` | Muestra el **diálogo del sistema** para conceder o denegar. No se puede personalizar. |

### 3.4 Denegado de forma permanente

Si el usuario deniega el permiso **dos veces**, Android deja de mostrar el diálogo del sistema: `launch()` devuelve directamente `false`. La única forma de conceder el permiso es desde los **ajustes de la app**. Lo correcto es explicárselo al usuario y ofrecerle un acceso directo:

```kotlin
private fun mostrarPermisoDenegado() {
    Snackbar.make(binding.root, R.string.permiso_camara_denegado, Snackbar.LENGTH_LONG)
        .setAction(R.string.ajustes) {
            // Abre la pantalla de ajustes de nuestra app
            val intent = Intent(
                Settings.ACTION_APPLICATION_DETAILS_SETTINGS,
                Uri.fromParts("package", packageName, null)
            )
            startActivity(intent)
        }
        .show()
}
```

> 📝 El usuario puede consultar y cambiar en cualquier momento los permisos de una app manteniendo pulsado su icono en el menú de aplicaciones › **Información de la app** › **Permisos**.

> ✅ **Buenas prácticas con los permisos:**
> - Pide **solo** los permisos que necesites, y **en el momento** en que se vayan a usar (al pulsar el botón de la cámara, no al abrir la app).
> - Explica **para qué** los necesitas.
> - Si el usuario los deniega, la app debe **seguir funcionando** sin esa característica.

### 3.5 Pedir varios permisos a la vez

Si una función necesita varios permisos (por ejemplo, grabar un vídeo con sonido: cámara y micrófono), se piden juntos con el contrato `RequestMultiplePermissions`. Su entrada es un **array** con los permisos y su resultado, un **`Map<String, Boolean>`** que indica si se ha concedido cada uno:

```kotlin
private val pedirPermisosVideo =
    registerForActivityResult(ActivityResultContracts.RequestMultiplePermissions()) { permisos ->
        // permisos = {android.permission.CAMERA=true, android.permission.RECORD_AUDIO=false}
        val camara = permisos[Manifest.permission.CAMERA] == true
        val microfono = permisos[Manifest.permission.RECORD_AUDIO] == true
        if (camara && microfono) grabarVideo() else mostrarPermisoDenegado()
    }

// ...
pedirPermisosVideo.launch(arrayOf(Manifest.permission.CAMERA, Manifest.permission.RECORD_AUDIO))
```

> 💡 `permisos[clave] == true` devuelve `false` tanto si el permiso se ha denegado como si no está en el mapa. En otros materiales verás `permisos.getOrDefault(clave, false)`, que hace lo mismo pero exige `minSdk` 24 o superior.

### 3.6 ¿Y el permiso `WRITE_EXTERNAL_STORAGE`?

En materiales y tutoriales anteriores, para hacer fotos se pedían **dos** permisos: `CAMERA` y `WRITE_EXTERNAL_STORAGE`, para poder guardar la imagen. **Hoy ese segundo permiso no hace falta:**

- Escribir en el almacenamiento **interno** de la app (`filesDir`) o en su almacenamiento **externo** (`getExternalFilesDir()`) **nunca** ha requerido permisos desde Android 4.4.
- Desde Android 10, con el **almacenamiento con ámbito**, el permiso deja de dar acceso libre al almacenamiento compartido, y desde Android 11 **no tiene ningún efecto**: el sistema simplemente lo ignora.

Si una app antigua lo necesitara para versiones anteriores, se declara limitado a ellas, y **no se pide** en las nuevas:

```xml
<uses-permission
    android:name="android.permission.WRITE_EXTERNAL_STORAGE"
    android:maxSdkVersion="28" />
```

---

## 4. Usando la cámara

Con el proveedor y el permiso preparados, hacer la foto es sencillo:

```kotlin
// Uri del fichero donde la cámara está guardando la foto actual
private var uriFotoActual: Uri? = null

private val hacerFotoLauncher =
    registerForActivityResult(ActivityResultContracts.TakePicture()) { fotoHecha ->
        val uri = uriFotoActual
        if (fotoHecha && uri != null) {
            binding.ivFoto.setImageURI(uri)
        }
    }

private fun hacerFoto() {
    val uri = crearUriFoto()          // fichero vacío + Uri compartible
    uriFotoActual = uri
    hacerFotoLauncher.launch(uri)     // abre la app de cámara
}
```

1. `crearUriFoto()` crea el fichero y obtiene su `Uri` mediante el `FileProvider`.
2. `launch(uri)` abre la app de cámara y le **concede permiso temporal** para escribir en ese `Uri`.
3. El usuario hace la foto y la acepta (o cancela).
4. El callback recibe `true` si la foto se ha guardado en el fichero. Entonces la mostramos.

Por dentro, el contrato `TakePicture` lanza un Intent implícito con la acción **`MediaStore.ACTION_IMAGE_CAPTURE`** (`"android.media.action.IMAGE_CAPTURE"`) y el `Uri` en el *extra* `MediaStore.EXTRA_OUTPUT`: es uno de los Intents de uso común del apartado 4.2.

### 4.1 Sobrevivir a la recreación

Recuerda la advertencia del apartado 4.1: mientras el usuario está en la app de cámara, Android puede **destruir nuestra actividad** (es habitual en dispositivos con poca memoria, porque la cámara consume mucha). Al volver, la actividad se recrea y la variable `uriFotoActual` vale `null`: el callback no sabría dónde está la foto.

Hay que guardar el `Uri` en el estado de la actividad:

```kotlin
override fun onSaveInstanceState(outState: Bundle) {
    super.onSaveInstanceState(outState)
    outState.putString(CLAVE_URI_FOTO, uriFotoActual?.toString())
}

override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    // ...
    uriFotoActual = savedInstanceState?.getString(CLAVE_URI_FOTO)?.let { Uri.parse(it) }
}

companion object {
    private const val CLAVE_URI_FOTO = "uri_foto_actual"
}
```

> 💡 En una app con ViewModel, la alternativa es guardar el `Uri` en el ViewModel usando `SavedStateHandle`, que sobrevive tanto a los giros como a la muerte del proceso.

### 4.2 Probar la cámara en el emulador

El emulador de Android tiene una cámara virtual: por defecto, la cámara trasera muestra una **escena 3D** (una habitación por la que se puede mover con el teclado y el ratón), y la delantera puede usar la **webcam** del ordenador. Se configura en *Device Manager › Edit › Show Advanced Settings › Camera*.

---

## 5. Ejemplo: FotoPerfil (versión final)

Juntamos la galería del apartado 4.2 y la cámara. Esta es la `MainActivity` completa:

```kotlin
class MainActivity : AppCompatActivity() {

    private lateinit var binding: ActivityMainBinding
    private var uriFotoActual: Uri? = null

    // ── Lanzadores: registrados como propiedades ──────────
    private val elegirImagen =
        registerForActivityResult(ActivityResultContracts.PickVisualMedia()) { uri ->
            if (uri != null) establecerFotoPerfil(uri)
        }

    private val hacerFotoLauncher =
        registerForActivityResult(ActivityResultContracts.TakePicture()) { fotoHecha ->
            val uri = uriFotoActual
            if (fotoHecha && uri != null) establecerFotoPerfil(uri)
        }

    private val pedirPermisoCamara =
        registerForActivityResult(ActivityResultContracts.RequestPermission()) { concedido ->
            if (concedido) hacerFoto() else mostrarPermisoDenegado()
        }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        uriFotoActual = savedInstanceState?.getString(CLAVE_URI_FOTO)?.let { Uri.parse(it) }
        mostrarFotoPerfil()

        // Sin cámara en el dispositivo, desactivamos el botón
        binding.btnCamara.isEnabled =
            packageManager.hasSystemFeature(PackageManager.FEATURE_CAMERA_ANY)

        binding.btnGaleria.setOnClickListener {
            elegirImagen.launch(
                PickVisualMediaRequest(ActivityResultContracts.PickVisualMedia.ImageOnly)
            )
        }
        binding.btnCamara.setOnClickListener { comprobarPermisoYHacerFoto() }
    }

    override fun onSaveInstanceState(outState: Bundle) {
        super.onSaveInstanceState(outState)
        outState.putString(CLAVE_URI_FOTO, uriFotoActual?.toString())
    }

    // ── Foto de perfil: copia en filesDir/fotos/perfil.jpg ─
    private val ficheroPerfil by lazy { File(File(filesDir, "fotos"), "perfil.jpg") }

    private fun establecerFotoPerfil(origen: Uri) {
        lifecycleScope.launch {
            withContext(Dispatchers.IO) {
                ficheroPerfil.parentFile?.mkdirs()
                contentResolver.openInputStream(origen)?.use { entrada ->
                    ficheroPerfil.outputStream().use { salida -> entrada.copyTo(salida) }
                }
            }
            mostrarFotoPerfil()
        }
    }

    private fun mostrarFotoPerfil() {
        if (ficheroPerfil.exists()) {
            binding.ivFoto.setImageDrawable(null)
            binding.ivFoto.setImageURI(Uri.fromFile(ficheroPerfil))
        }
    }

    // ── Cámara ─────────────────────────────────────────────
    // comprobarPermisoYHacerFoto(), mostrarExplicacion() y mostrarPermisoDenegado(): sección 3
    // crearUriFoto(): sección 2.3

    private fun hacerFoto() {
        val uri = crearUriFoto()
        uriFotoActual = uri
        hacerFotoLauncher.launch(uri)
    }

    companion object {
        private const val CLAVE_URI_FOTO = "uri_foto_actual"
    }
}
```

Fíjate en que la foto de la cámara y la de la galería terminan en el **mismo sitio** (`establecerFotoPerfil()`): las dos se copian a `perfil.jpg`. El código que muestra la foto no sabe ni le importa de dónde vino.

> 📝 Cada foto de la cámara deja además su fichero `camara_<tiempo>.jpg` en la carpeta `fotos`. En una app real convendría borrarlo tras copiarlo (`File(...).delete()`) o hacer la foto directamente sobre el fichero definitivo. Lo dejamos como ejercicio.

---

## 6. Practica

1. Completa **FotoPerfil** con la cámara siguiendo las secciones 2 a 5: `FileProvider`, `rutas_ficheros.xml`, permiso y `TakePicture`.
2. Prueba **todos los casos del permiso** y anota qué ocurre en cada uno: concederlo la primera vez; denegarlo una vez y volver a pulsar **Cámara** (debe aparecer tu explicación); denegarlo una segunda vez (debe aparecer la *Snackbar* con **Ajustes**); concederlo desde los ajustes y volver.
3. Revoca el permiso desde los ajustes del sistema con la app abierta en segundo plano y vuelve a ella. ¿Qué ocurre al pulsar **Cámara**? ¿Por qué hay que comprobar el permiso siempre, aunque ya se concediera antes?
4. Activa en el emulador *Opciones para desarrolladores › No mantener actividades* (*Don't keep activities*). Haz una foto. ¿Funciona sin el código de `onSaveInstanceState`? ¿Y con él?
5. Borra el fichero `camara_<tiempo>.jpg` después de copiarlo a `perfil.jpg`, y también si el usuario cancela la foto. Compruébalo con el *Device Explorer*.
6. Añade un botón **Compartir foto** que comparta `perfil.jpg` con otras apps usando `ACTION_SEND`, tipo `"image/jpeg"`, `EXTRA_STREAM` con el `Uri` del `FileProvider` y el *flag* `Intent.FLAG_GRANT_READ_URI_PERMISSION`. Ten en cuenta que, para eso, `perfil.jpg` debe estar en una carpeta incluida en `rutas_ficheros.xml`.
7. **Reto final (MiBiblioteca):** amplía el reto del apartado 4.2 para que la portada de un libro pueda elegirse de la galería **o** fotografiarse con la cámara, gestionando el permiso como en FotoPerfil. Comprueba que la portada se conserva al cerrar la app, porque su ruta está guardada en Room. Con esto, tu app reúne todo lo visto en la unidad: Basic Activity y navegación, MVVM, Room, corrutinas y acceso a los recursos del sistema.

---

## 7. Autoevaluación

1. ¿Qué diferencia hay entre los contratos `TakePicturePreview` y `TakePicture`?
2. ¿Por qué no se puede pasar a la app de cámara un `Uri` creado con `Uri.fromFile()` de un fichero de `filesDir`? ¿Qué solución ofrece `FileProvider`?
3. ¿Qué significan los atributos `android:exported="false"` y `android:grantUriPermissions="true"` del proveedor?
4. ¿Para qué sirve el fichero `res/xml/rutas_ficheros.xml`? ¿Qué ocurre si se intenta obtener el `Uri` de un fichero de otra carpeta?
5. ¿Qué diferencia hay entre un permiso normal y uno peligroso? Pon dos ejemplos de cada uno.
6. ¿Necesita una app el permiso `CAMERA` para hacer fotos con un Intent a la app de cámara? Explica el matiz.
7. Describe el flujo completo para pedir un permiso: ¿qué hacen `checkSelfPermission`, `shouldShowRequestPermissionRationale` y el contrato `RequestPermission`?
8. ¿Qué ocurre cuando el usuario deniega un permiso dos veces? ¿Qué debe hacer la app?
9. ¿Por qué hay que guardar el `Uri` de la foto en `onSaveInstanceState`?

---

## 📚 Para saber más (documentación oficial)

- [Intents comunes](https://developer.android.com/guide/components/intents-common?hl=es-419) · Catálogo de Intents implícitos para tareas habituales: alarmas, calendario, cámara, contactos, correo, mapas…
- [Cómo obtener resultados de una actividad](https://developer.android.com/training/basics/intents/result?hl=es-419) · La API de resultados de actividad: registro, lanzamiento, contratos predefinidos y personalizados.
- [Cómo solicitar permisos de la app](https://developer.android.com/training/permissions/requesting?hl=es-419) · Flujo recomendado para pedir permisos en tiempo de ejecución y explicar su uso.
- [Descripción general del almacenamiento de archivos y datos](https://developer.android.com/training/data-storage?hl=es-419) · Todas las opciones de almacenamiento de Android y cuándo usar cada una.

---

⬅️ [4.2 Intents de uso común](04-2-intents-comunes.md) · 🏠 [Índice](../README.md)
